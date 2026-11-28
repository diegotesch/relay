# Phase 5 — Advanced queues & architecture (3 weeks · 9 sessions)

## Goal
Master distributed-workflow patterns and prove the architecture is broker-agnostic.

## Concepts
Dual-write problem · transactional outbox · flows (fan-out / fan-in) · saga + compensation · cron/scheduled jobs · priorities · token-bucket rate limiting per provider · hexagonal architecture · RabbitMQ (exchanges, bindings, routing keys, ack/nack, prefetch, DLX) · contract tests · Kafka (reading only).

## Sessions

### 5.1 Dual-write
- `[LEARN]` `/explain transactional-outbox`.
- `/adr outbox`.

### 5.2 Outbox
- `[DRIVE]` `outbox` table written in the same transaction as the job; publisher process moves events to the broker. Prove no lost/phantom jobs when Redis is down.

### 5.3 Flows
- `[DRIVE]` Job type `repo.audit`: parent fans out one child per file, aggregates results (fan-in).

### 5.4 Saga
- `[LEARN]` Orchestration vs choreography.
- `[PAIR]` Multi-step job with compensation on failure.

### 5.5 Scheduling & fairness
- `[PAIR]` Cron jobs (nightly cleanup, DLQ report). Priorities. Token-bucket rate limit per LLM provider.

### 5.6 RabbitMQ theory
- `[LEARN]` `/explain rabbitmq-model`. Run the management UI and play with exchanges/bindings by hand.

### 5.7 RabbitMQ adapter
- `[DRIVE]` RabbitMQ adapter for the `JobQueue` port. Broker chosen by env.
- `[PAIR]` **Contract test suite** that runs against both adapters.

### 5.8 Compare + publish
- `[PAIR]` DLX in RabbitMQ.
- `[LEARN]` Kafka reading session (log, partitions, consumer groups).
- Diego writes `docs/learning/brokers-compared.md` → publish as article #1.

### 5.9 Chaos day
- `[BREAK]` Broker down with outbox · child job fails in flow · compensation fails · consumer prefetch too high.

## Exit criteria
- [ ] Contract tests green on BullMQ and RabbitMQ
- [ ] Outbox proven under broker failure
- [ ] Article #1 published
- [ ] Diego explains outbox, saga and BullMQ vs RabbitMQ vs Kafka without notes

## English
Article #1 (dev.to / LinkedIn). Speaking: explain the outbox to a "junior dev".

## Employer bridge
Any dual-write risk in current systems (DB + queue/email/webhook)?
