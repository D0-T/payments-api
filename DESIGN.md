# payments-api: Design

A small payments-style REST API in Go, built to learn the core ideas behind
payment infrastructure: safe money handling, idempotent retries, refunds that
can't go wrong under concurrency, and signed webhooks with retry. It is a
learning project, not a payment processor (see [Limitations](#10-limitations)).

## 1. Goals and non-goals

**Goals**
- A correct, well-tested API for creating, fetching and refunding payments.
- Retries are always safe: a client can resend any `POST` and nothing is
  created twice.
- Every state change produces a signed webhook event that is eventually
  delivered, even if the receiver is down for a while.
- Code small enough that every line can be explained.

**Non-goals**
- Moving real money, talking to card networks, or storing card data.
- Authentication, multiple merchants/accounts, or rate limiting.
- High availability or running more than one server instance.

## 2. Decisions (and why)

| Question | Decision | Why |
|---|---|---|
| Database | **SQLite** via `modernc.org/sqlite` (pure Go) | No server to install, CI stays one `go test` command, and the same SQL ideas (transactions, unique constraints) apply to Postgres. The `Store` interface means Postgres can be added later without touching business logic. |
| Webhook registration | **Config** (`WEBHOOK_URL`, `WEBHOOK_SECRET` env vars), one endpoint | The interesting parts are signing and retry, not CRUD for endpoints. Keeps scope on the hard problems. A `/webhook_endpoints` API is listed as a future extension. |
| Refunds | **Multiple partial refunds allowed**; their total can never exceed the payment amount | Matches how real processors work. "No double refund" is enforced two ways: the amount check (business rule) and idempotency keys (retry safety). |
| Payment lifecycle | **Succeeds on creation** (no authorize → capture step) | There is no card network to authorize against, so a two-step flow would be fake complexity. "Captured amount" = `amount`. |
| Same idempotency key while the first request is still running | **409 `idempotency_key_in_use`** | Simple, never blocks a goroutine, and it is what Stripe does. The client just retries a moment later. |

## 3. API

| Method | Path | Purpose | Success |
|---|---|---|---|
| `POST` | `/payments` | Create a payment | `201` + payment |
| `GET` | `/payments/{id}` | Fetch a payment | `200` + payment |
| `POST` | `/payments/{id}/refund` | Refund all or part of a payment | `201` + refund |
| `GET` | `/healthz` | Liveness check | `200` |

Request bodies are JSON, limited to 64 KB, and unknown fields are rejected.
`POST /payments/{id}/refund` takes an optional `amount`; if omitted, the
remaining refundable amount is refunded.

**Errors** always have one shape, so clients can branch on `code`:

```json
{
  "error": {
    "type": "invalid_request_error",
    "code": "amount_too_large",
    "param": "amount",
    "message": "amount must be at most 99999999"
  }
}
```

| Status | When |
|---|---|
| `400` | Validation failed, or the refund is more than what's refundable |
| `404` | Payment not found |
| `409` | Idempotency key reused with a different body, or still in progress |
| `415` | Body isn't `application/json` |
| `500` | Bug or storage failure (message is generic; details only in logs) |

## 4. Data model

```
Payment
  id               string   "pay_" + 16 random bytes (hex)
  amount           int64    minor units, e.g. 1050 = $10.50
  currency         string   lowercase ISO 4217, from an allowlist
  description      string   ≤ 500 chars, optional
  status           string   succeeded | partially_refunded | refunded
  amount_refunded  int64    sum of all refunds, 0 ≤ x ≤ amount
  created_at       time     UTC

Refund
  id               string   "re_" + random
  payment_id       string
  amount           int64    > 0
  created_at       time

IdempotencyRecord
  key              string   client-supplied, ≤ 255 chars
  fingerprint      string   SHA-256 of method + path + body
  state            string   in_progress | completed
  response_status  int
  response_body    bytes
  expires_at       time     created + 24h

Event
  id               string   "evt_" + random  (receivers dedupe on this)
  type             string   payment.created | payment.refunded
  payload          bytes    JSON snapshot of the object at that moment
  created_at       time

Delivery
  event_id         string
  attempts         int
  next_attempt_at  time
  status           string   pending | succeeded | dead
  last_error       string
```

`status` is derived from `amount_refunded` (0 → `succeeded`, between →
`partially_refunded`, equal → `refunded`), so it can never disagree with the
numbers.

IDs come from `crypto/rand`, not sequential integers, so they can't be guessed
or enumerated.

## 5. Money handling

- Amounts are `int64` minor units everywhere: in JSON, Go and SQL. No floats
  anywhere, because `0.1 + 0.2 != 0.3` in binary floating point.
- `1 ≤ amount ≤ 99_999_999`. The upper bound keeps sums of refunds far away
  from `int64` overflow and catches typos like an extra few zeros.
- Currency must be in an allowlist (`usd`, `eur`, `gbp`, `inr`, `jpy`).
  `jpy` is a zero-decimal currency, so `500` means ¥500, not ¥5.00. The API
  never converts, it only stores minor units.
- Refund amount checks compare integers only: `amount_refunded + new ≤ amount`.

## 6. Refunds and concurrency

Two refund requests can arrive at the same moment for the same payment. If
both read `amount_refunded = 0`, both pass the check, and both write, the
payment is refunded twice. This is a classic *check-then-act* race.

The fix is to make "check + write" one atomic step:

- **In-memory store:** a single `sync.Mutex` held across read → check → write.
- **SQLite:** one transaction that does the check *in the `UPDATE` itself*:

  ```sql
  UPDATE payments
     SET amount_refunded = amount_refunded + :amt
   WHERE id = :id AND amount_refunded + :amt <= amount;
  ```

  If zero rows change, the refund was too large. The refund row and its event
  are inserted in the same transaction, so they all commit together or not at
  all.

A test fires many concurrent refunds at one payment and asserts the total never
exceeds the amount (run with `-race`).

## 7. Idempotency

Clients send `Idempotency-Key: <unique string>` on any `POST`. It is
implemented as HTTP middleware so handlers don't need to know about it.

```
request arrives with key K and body B
  fingerprint F = sha256(method + path + B)
  atomically: if K doesn't exist → insert {K, F, in_progress}, run handler
              else look at the existing record:
    F differs            → 409 idempotency_key_reused
    in_progress          → 409 idempotency_key_in_use (retry later)
    completed            → replay stored status + body, handler NOT run
handler finishes → store status + body, mark completed
```

- **Atomic reserve** is the key to concurrency safety: a mutex for memory, an
  `INSERT` on a `PRIMARY KEY` for SQLite (the second insert fails, so only one
  request wins).
- **Only some responses are saved.** `2xx` and `4xx` are stored and replayed:
  sending the same bad request again gives the same answer. On `5xx` the
  record is deleted so the client can try again.
- Records expire after 24 hours, and a background sweep deletes them.
- Without a key, requests work normally but aren't protected from retries.

## 8. Webhooks

### Signing

```
Payments-Signature: t=1734567890,v1=5257a869e7...
v1 = hex( HMAC-SHA256( secret, t + "." + raw_body ) )
```

Putting the timestamp inside the signed data means an attacker can't take an
old valid message and change its time. The receiver:

1. Parses `t` and `v1` from the header.
2. Rejects if `|now − t| > 5 minutes` (blocks replay of old messages).
3. Recomputes the HMAC over the **raw** body bytes (not re-encoded JSON).
4. Compares with `hmac.Equal` (constant time, so timing doesn't leak bytes).

`examples/webhook-receiver` is a tiny server that does exactly this.

### Delivery and retry

```
state change ──(same txn)──▶ Event + Delivery rows   ("outbox")
                                   │
                          after commit: event ID sent on a channel
                                   ▼
                     ┌─────── queue (buffered chan) ────────┐
                     ▼                 ▼                    ▼
                 worker 1          worker 2     ...     worker N
                     │  POST with 10 s timeout
          2xx ───────┴─▶ mark succeeded
          else ─────────▶ attempts++, next_attempt_at = now + backoff
                          attempts ≥ 8 → mark dead
scheduler goroutine: every second, enqueue deliveries whose time has come
```

- **Backoff:** `min(1s × 2^attempt, 1h)` with *full jitter* (a random wait
  between 0 and that value), so many failed deliveries don't all retry at the
  same instant. Eight attempts covers roughly an hour and a half.
- **Outbox pattern:** the event is saved in the same transaction as the
  payment. If the process crashes right after the commit, the event is still
  in the table, and on startup every `pending` delivery is put back in the
  queue. Without this, a crash could lose an event forever.
- **At-least-once:** a receiver may see the same event twice (e.g. it handled
  the event but its `200` got lost). Receivers dedupe on `event.id`.
- **Graceful shutdown:** on `SIGINT`/`SIGTERM` the HTTP server stops taking
  requests, workers finish their current delivery, and undelivered events stay
  `pending` in storage.
- **Testable time:** backoff and scheduling take an injected clock so retry
  tests run in milliseconds, not minutes.

## 9. Storage

```go
// package payment, defined where it is used
type Store interface {
    CreatePayment(ctx, Payment, Event) error
    GetPayment(ctx, id) (Payment, error)
    RefundPayment(ctx, paymentID string, Refund, Event) (Payment, error)
    // idempotency + delivery methods ...
}
```

- `store/memory`: maps guarded by one mutex. Fast and good for unit tests.
- `store/sqlite`: `database/sql` with embedded migration SQL files.
- `store/storetest`: **one** contract test suite (create, get, not found,
  over-refund, concurrent refunds, idempotency reserve race). Both stores run
  it, which proves they behave the same.

## 10. Observability

- `log/slog` JSON handler.
- Middleware reads `X-Request-Id` or generates one, puts it in the request
  `context`, and sends it back in the response header.
- One log line per request: method, path, status, duration, request ID.
  Webhook attempts log event ID, attempt number and result.
- Never logged: the webhook secret, or full request bodies.

## 11. What can go wrong

| Failure | What happens | How it's handled |
|---|---|---|
| Client retries after a timeout | Could create a second payment | Idempotency key replays the first response |
| Two identical requests at the same moment | Both could run | Atomic reserve: one wins, the other gets `409 in_use` |
| Same key, different body (client bug) | Ambiguous intent | `409 idempotency_key_reused`, never guess |
| Concurrent refunds | Total could exceed amount | Check and write in one atomic step (§6) |
| Over-refund request | Money out > money in | `400 amount_exceeds_refundable` |
| Amount overflow / huge number | Wrong totals | Upper bound on amounts, int64 only |
| Malformed or huge JSON | Crash or memory blowup | 64 KB limit, strict decoding, `400` |
| Webhook receiver down | Event not delivered | Exponential backoff retries, then `dead` |
| Receiver slow / hangs | Worker stuck forever | 10 s per-attempt timeout |
| Crash after commit, before webhook send | Event lost | Outbox: `pending` deliveries are re-queued on startup |
| Receiver gets the event twice | Double processing | At-least-once is documented; dedupe on `event.id` |
| Forged webhook | Fake event accepted | HMAC signature with a shared secret |
| Replayed old webhook | Old event re-processed | 5-minute timestamp tolerance |
| Clock skew between servers | Valid events rejected | Tolerance window; logged clearly when rejected |
| Crash while a key is `in_progress` | Key stuck, retries get `409` | Known gap: record expires after 24 h. A real system would add a lease timeout and recovery points (see Limitations) |

## 12. Limitations

Being honest about what this project does **not** do:

- No real card processing, card data, or PCI concerns. Payments always succeed.
- No authentication or API keys, so idempotency keys are global rather than
  per-account.
- Single process only. The in-memory store and the mutex-based locking don't
  work across multiple instances. SQLite also allows only one writer at a time.
- One webhook endpoint, set by config, with no API to manage it.
- A crash during an `in_progress` idempotent request leaves that key unusable
  until it expires.
- No pagination or listing endpoints, no currency conversion, no disputes.

## 13. Package layout

```
cmd/payments-api/        main: config, wiring, graceful shutdown
internal/money/          Amount, Currency, validation
internal/payment/        domain types, Service (business rules), Store interface
internal/store/memory/   in-memory Store
internal/store/sqlite/   SQLite Store + migrations
internal/store/storetest shared contract tests for any Store
internal/idempotency/    middleware + fingerprinting
internal/webhook/        signer, verifier, dispatcher
internal/httpapi/        routes, handlers, JSON errors, middleware
examples/webhook-receiver/
```

## 14. Build plan (one PR each)

0. **Scaffold:** `go.mod`, Makefile (`run`, `test`, `lint`), CI, `/healthz`
1. **Money + domain:** `money` and `payment` packages, in-memory store, unit tests
2. **Payments API:** `POST /payments`, `GET /payments/{id}`, errors, request ID, `slog`
3. **Refunds:** endpoint, rules, concurrent-refund test
4. **Idempotency:** middleware, conflict and concurrency tests
5. **Webhook signing:** signer, verifier, receiver example
6. **Webhook delivery:** outbox, queue, workers, backoff, retry tests
7. **SQLite store:** migrations and the shared `storetest` suite for both stores
8. **Docs:** README with quick start, `curl` examples, API table
