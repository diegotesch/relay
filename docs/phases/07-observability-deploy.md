# Phase 7 — Observability & deploy (2 weeks · 6 sessions)

## Goal
See everything (logs, metrics, traces across the queue) and run Relay publicly.

## Concepts
Logs vs metrics vs traces · OpenTelemetry SDK · context propagation through queues · Prometheus metrics (queue depth, latency, failure rate) · Grafana dashboards + alerts · k6 load testing · multi-stage Docker · CD · HTTPS · backups.

## Sessions

### 7.1 Local stack
- `[LEARN]` `/explain observability-pillars`.
- `[DELEGATE]` Compose: OTel collector, Jaeger/Tempo, Prometheus, Grafana, Loki. Ship the existing pino JSON logs (Phase 1) to Loki.

### 7.2 Traces
- `[DRIVE]` Replace the hand-rolled `requestId` (Phase 1–2) with OpenTelemetry trace context: API → queue (inject into job data) → worker → LLM call. View one end-to-end trace. Write down what the standard gives you that `requestId` didn't (spans, timing, parent/child).

### 7.3 Metrics
- `[PAIR]` Custom metrics + Grafana dashboard + 1 alert (DLQ growth).

### 7.4 Load test
- `[PAIR]` k6: 1,000 jobs. Find the bottleneck using traces/metrics. Write `docs/learning/perf-report.md`.

### 7.5 Deploy
- `/adr hosting` (cheap VPS + compose/Coolify vs Fly.io vs Railway).
- `[DELEGATE]` + review: multi-stage Dockerfiles, CD from `main`, Caddy HTTPS, DB backups, secrets.

### 7.6 Chaos in prod-like
- `[BREAK]` Kill a worker in the deployed env; confirm alert fires; recover.

## Exit criteria
- [ ] Public demo URL (with auth / demo mode)
- [ ] One trace from UI click to LLM response
- [ ] Perf report with one bottleneck fixed

## English
Speaking: incident review ("postmortem") of the chaos session.

## Employer bridge
Tracing across async boundaries — where does visibility stop today?
