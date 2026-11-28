# Phase 3 — Realtime (2 weeks · 6 sessions)

## Goal
Replace polling with a resilient live dashboard that works across 2 API instances.

## Concepts
Polling vs long polling vs SSE vs WebSocket · handshake, frames, ping/pong · rooms · auth on handshake · reconnection with backoff · missed-event replay (event ids, `Last-Event-ID`) · backpressure · horizontal scaling (Redis pub/sub adapter, sticky sessions).

## Sessions

### 3.1 Theory + decision
- `[LEARN]` `/explain realtime-transports`.
- `/adr websocket-library` (Socket.IO vs `ws` vs native Nest gateway).

### 3.2 Gateway
- `[DRIVE]` Nest WebSocket gateway. Worker publishes progress via Redis pub/sub → gateway → room `job:<id>`. JWT auth on handshake (simple dev token is fine).

### 3.3 Angular client
- `[DRIVE]` Realtime service: connect, heartbeat, reconnect with backoff, signal-based store per job. Remove polling. Use skill `portal-front`.

### 3.4 SSE for logs
- `[PAIR]` SSE endpoint streaming job logs, resumable with `Last-Event-ID` (events persisted with sequential ids).
- Update ADR: when SSE, when WebSocket.

### 3.5 Scaling
- `[PAIR]` 2 API instances behind Caddy/nginx in compose. Redis adapter. Prove clients on either instance receive all events.

### 3.6 Chaos + E2E
- `[BREAK]` Kill one API instance mid-job; network drop on client; replay missed events.
- `[PAIR]` E2E with Playwright via skill `qa-gherkin`: "job progress appears live", "reconnects after drop".

## Exit criteria
- [ ] No polling left
- [ ] Reconnect + replay works; 2 instances work
- [ ] E2E green in CI
- [ ] Diego explains SSE vs WS trade-offs and the scaling problem without notes

## English
First Loom video (2 min): live dashboard demo. Devlog ×2.

## Employer bridge
Where would realtime remove polling or refresh buttons at work? Which transport fits?
