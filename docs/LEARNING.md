# Concept checklist

States: `heard` → `built` → `broke` (saw it fail on purpose) → `explained` (explained it without notes).
Notes in your own words go to `docs/learning/<concept>.md`.

| Area | Concept | Heard | Built | Broke | Explained |
|---|---|---|---|---|---|
| Monorepo | Nx project graph, affected, module boundaries | x | x | x | |
| Backend | NestJS modules, DI scopes, providers, pipes, guards | | | | |
| Backend | Ports & adapters (hexagonal) | | | | |
| Data | Migrations, transactions, isolation levels, `SKIP LOCKED` | | | | |
| Queues | Producer/consumer, job lifecycle | | | | |
| Queues | Delivery semantics (at-most / at-least / "exactly" once) | | | | |
| Queues | Ack, locks, stalled jobs, visibility timeout | | | | |
| Queues | Retries, exponential backoff, jitter, retryable vs fatal | | | | |
| Queues | Dead-letter queue + replay | | | | |
| Queues | Idempotency key + idempotent consumer | | | | |
| Queues | Concurrency, rate limiting (token bucket), priorities | | | | |
| Queues | Graceful shutdown, poison messages | | | | |
| Queues | Flows / fan-out fan-in | | | | |
| Queues | Saga + compensation | | | | |
| Queues | Transactional outbox (dual-write problem) | | | | |
| Brokers | RabbitMQ exchanges, bindings, routing keys, prefetch, DLX | | | | |
| Brokers | Kafka log, partitions, consumer groups (reading) | | | | |
| Realtime | Polling vs long polling vs SSE vs WebSocket | | | | |
| Realtime | Heartbeat, reconnection, missed-event replay | | | | |
| Realtime | Auth on WebSocket handshake | | | | |
| Realtime | Horizontal scaling with Redis pub/sub adapter | | | | |
| Frontend | Angular zoneless + signals + httpResource | | | | |
| AI | Tokens, streaming, structured output | | | | |
| AI | Tool calling loop, max steps, budgets | | | | |
| AI | Human-in-the-loop approval, audit log | | | | |
| AI | Prompt versioning, evals, LLM-as-judge pitfalls | | | | |
| AI | MCP: tools, resources, transports | | | | |
| AI tooling | CLAUDE.md, subagents, commands, hooks, skills | x | | | |
| Ops | Structured logging + correlation IDs across HTTP → queue → worker | | | | |
| Ops | Logs vs metrics vs traces, OpenTelemetry context propagation | | | | |
| Ops | Load testing with k6, bottleneck analysis | | | | |
| Ops | Multi-stage Docker, CD, HTTPS, backups | | | | |
| Frontend | Web Components, Lit, design tokens | | | | |
| Frontend | React hooks, Next.js App Router, server components | | | | |
