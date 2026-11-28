# Phase 2 — Queues fundamentals (3 weeks · 9 sessions)

## Goal
Understand queues from the inside out: build one by hand, then use BullMQ, then break everything on purpose.

## Concepts
Why queues (decoupling, load leveling, retries) · producer/consumer · job lifecycle · delivery semantics · ack, locks, stalled jobs · retries + exponential backoff + jitter · retryable vs fatal errors · DLQ + replay · idempotency · concurrency · graceful shutdown · poison messages.

## Sessions

### 2.1 Theory (no code)
- `[LEARN]` `/explain queues-101` — analogies, diagrams, failure modes, quiz.
- Diego writes `docs/learning/queues-101.md` **in his own words**.

### 2.2 Build a queue by hand
- `[LEARN]` `SELECT ... FOR UPDATE SKIP LOCKED` and transactions.
- `[DRIVE]` ~100-line worker that polls `jobs` in Postgres, locks one row, processes, updates status. Run 3 workers in parallel and prove no job runs twice.

### 2.3 BullMQ
- `/adr queue-broker-v1` (Postgres queue vs BullMQ vs pg-boss).
- `[PAIR]` Redis in compose. New Nx app `worker`. `JobQueue` port + BullMQ adapter. Postgres stays the source of truth for status.

### 2.4 First job types
- `[DRIVE]` `sleep` (simulated work with progress) and `http.fetch` job types. Worker → DB status sync.
- `[DRIVE]` Carry the `requestId` into job data so every worker log line links back to the HTTP request that created the job (a hand-rolled "trace" — Phase 7 replaces it with OpenTelemetry).

### 2.5 Retries
- `[DRIVE]` Attempts, exponential backoff with jitter. Classify errors: retryable (timeouts, 5xx) vs fatal (validation, 4xx) → `UnrecoverableError`.

### 2.6 Dead-letter queue
- `[PAIR]` Final failures → DLQ. API to list/replay. UI page "Dead letters".

### 2.7 Idempotency
- `[LEARN]` "Exactly-once" is a myth: at-least-once + idempotency.
- `[DRIVE]` `Idempotency-Key` header (unique constraint) on the API + idempotent consumer. Demonstrate duplicate delivery and prove no side effect runs twice.

### 2.8 Production concerns
- `[PAIR]` Concurrency per worker, global rate limit, stalled job detection, graceful shutdown (SIGTERM → stop taking jobs → finish current → exit).

### 2.9 Chaos day
- `[BREAK]` `/break-it` each: kill worker mid-job · restart Redis · duplicate submit · poison message · DB down while worker runs.
- Write `docs/learning/queues-chaos-report.md` (prediction vs reality), quoting the log lines that proved each failure. One integration test per scenario.

## Exit criteria
- [ ] Hand-made Postgres queue works with 3 parallel workers
- [ ] BullMQ adapter with retries, DLQ, idempotency, graceful shutdown
- [ ] Chaos report + tests for all scenarios
- [ ] Diego explains at-least-once + idempotency and stalled jobs without notes

## English
`docs/learning/queues-101.md` in English. Devlog ×3. Speaking: explain the chaos report.

## Employer bridge
Pick one slow/synchronous process at work (exports, notifications, reports) and sketch how a queue would change it.
