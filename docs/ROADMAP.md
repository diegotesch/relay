# Roadmap

Pace: ~6h/week = 3 sessions × 2h. One session = one new chat.
Total: ~19 weeks + kickoff.

| # | Phase | Weeks | Sessions | Core concept | Exit criteria (summary) |
|---|---|---|---|---|---|
| 0 | [Kickoff](phases/00-kickoff.md) | 0.5 | 1 | tooling, repo | Repo on GitHub, issues/milestones created, English baseline |
| 1 | [Foundation](phases/01-foundation.md) | 2 | 6 | monorepo, Nest, Postgres, CI | Create a job from the UI, persisted; CI green |
| 2 | [Queues fundamentals](phases/02-queues.md) | 3 | 9 | producer/consumer, retries, DLQ, idempotency | Every chaos scenario documented + tested |
| 3 | [Realtime](phases/03-realtime.md) | 2 | 6 | WebSocket, SSE, scaling | Live dashboard on 2 API instances; E2E green |
| 4 | [AI workers + human in the loop](phases/04-ai-workers.md) | 3 | 9 | LLM, tool calling, approval gates | Approve/reject tool calls live; cost + audit per job |
| 5 | [Advanced queues & architecture](phases/05-advanced-queues.md) | 3 | 9 | outbox, saga, flows, RabbitMQ | Same contract tests pass on BullMQ and RabbitMQ |
| 6 | [MCP + evals](phases/06-mcp-evals.md) | 2 | 6 | MCP server, evals, skills | Claude Code creates jobs via MCP; evals gate prompts in CI |
| 7 | [Observability & deploy](phases/07-observability-deploy.md) | 2 | 6 | OpenTelemetry, metrics, k6, deploy | Public demo; one trace from click to LLM |
| 8 | [React, design system & portfolio](phases/08-react-ds-portfolio.md) | 2 | 6 | Web Components, Next.js | Status page in Next; DS shared; final demo |

## Target stack (decisions confirmed by ADR during each phase)

- Monorepo: Nx + pnpm
- API / workers: NestJS, PostgreSQL, Drizzle or Prisma (ADR in Phase 1)
- Queues: Redis + BullMQ → RabbitMQ adapter (Phase 5)
- Realtime: WebSocket gateway + SSE, Redis pub/sub
- Frontend: Angular (zoneless, signals) · Next.js status page · Lit design system
- AI: provider port/adapter — provider decided in Phase 4 (ADR)
- Tests: Vitest/Jest, Testcontainers, Playwright
- Ops: Docker Compose, GitHub Actions, OpenTelemetry, Prometheus, Grafana, k6

## Side quests (optional, any time after Phase 2)

- `codemod.migrate` job type: run ts-morph codemods (NgModule → standalone, `@Input` → signal input) on a public sample repo, with an eval comparing codemod vs. LLM-only.
- Kafka reading session: log, partitions, consumer groups — compare with what you built.

## Employer bridge (applied outside this repo)

At the end of each phase, write a short note (in your own work tools, not in this repo) on how the pattern applies at work. Ideas per phase are listed in each phase file.

## Parallel tracks

- English: [`docs/ENGLISH.md`](ENGLISH.md)
- Concept checklist: [`docs/LEARNING.md`](LEARNING.md)
