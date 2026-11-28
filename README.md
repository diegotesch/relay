# Relay

[![CI](https://github.com/diegotesch/relay/actions/workflows/ci.yml/badge.svg)](https://github.com/diegotesch/relay/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

**An AI-task orchestrator with a human in the loop, built step by step as a learning project, so that every layer (queues, realtime, AI workers) is something I understand and can explain.**

> **Status: early, Phase 1 of 9.** The repo is a typed Nx monorepo: a NestJS API, an Angular app and a shared contracts library, with module boundaries enforced by lint. The orchestrator itself (jobs, queue, workers, approvals) is **planned, not built yet**. See [Status & roadmap](#status--roadmap).

<!--
Screenshot / GIF goes here once the jobs dashboard exists (Phase 1, session 1.4).
Today the web app only renders the "Relay" title, so a screenshot would add nothing.
How to make one later:
  1. pnpm exec nx serve api   and   pnpm exec nx serve web
  2. open http://localhost:4200, record with Peek / Kap / ScreenToGif (≤ 10 s, ≤ 3 MB)
  3. save as docs/assets/dashboard.gif and add:  ![Relay dashboard](docs/assets/dashboard.gif)
-->

## What exists today

- **Nx + pnpm monorepo** with three projects: `web` (Angular), `api` (NestJS) and `contracts` (shared TypeScript library, imported as `@relay/contracts`).
- **Enforced module boundaries.** Every project has `scope:*` and `type:*` tags. ESLint fails if `web` imports `api` code, or if `contracts` imports Angular, NestJS or RxJS (see [`eslint.config.mjs`](eslint.config.mjs)).
- **Angular app** (`apps/web`): standalone root component, zoneless (no `zone.js` dependency), router, a dev proxy from `/api` to the API, and production bundle budgets (500 kB warning, 1 MB error).
- **NestJS API** (`apps/api`): global `/api` prefix, port from `PORT`, one hello-world `GET /api` endpoint.
- **Tests with Vitest:** an Angular `TestBed` component test (`@angular/build:unit-test`) and a unit test for `contracts`.
- **CI** on GitHub Actions: install, typecheck, lint, test and build.
- **Decision records:** [ADR 0001](docs/adr/0001-monorepo-tool.md) compares Nx, Turborepo and plain pnpm workspaces and says why Nx won.

## Architecture

The target flow. Only the **Web**, **API** and **Contracts** boxes exist today.

```mermaid
flowchart LR
  H([Human]) -->|creates job, approves steps| W[Web dashboard<br/>Angular]
  A([Agent / MCP client]) -->|creates job| API
  W -->|HTTP| API[API<br/>NestJS]
  API --> DB[(Postgres)]
  API -->|enqueue| Q[[Queue]]
  Q --> WK[Workers<br/>LLM · HTTP · codemod]
  WK -->|progress events| RT[WebSocket / SSE]
  RT -->|live status| W
  WK -->|needs approval| P{{Paused}}
  P -->|approve / reject| W
  C[["@relay/contracts<br/>shared types"]] -.-> W
  C -.-> API
  C -.-> WK
```

Repository layout:

```
apps/
  web/                  Angular app (dashboard)
  api/                  NestJS API
libs/
  shared/contracts/     framework-free types shared by web, api and (later) workers
docs/
  adr/                  architecture decision records
  phases/               plan for each phase
  ROADMAP.md, PROGRESS.md
```

## Tech stack

| Area | Today | Planned |
|---|---|---|
| Language | TypeScript (`strict`) | |
| Monorepo | Nx 23, pnpm 11 | |
| Frontend | Angular 22 (standalone, zoneless), SCSS | signals store, typed forms, Lit design system, Next.js status page |
| Backend | NestJS 11 (webpack build) | Postgres, Redis + BullMQ, WebSocket / SSE |
| Tests | Vitest 4, Angular TestBed | Testcontainers, Playwright |
| Tooling | ESLint 9 (flat config), Prettier, GitHub Actions | OpenTelemetry, Docker Compose |

## Getting started

**Prerequisites:** Node 24 (see [`.nvmrc`](.nvmrc)) and pnpm 11 through Corepack.

```bash
nvm use            # or install Node 24 another way
corepack enable    # provides the pnpm version from package.json
pnpm install
cp .env.example .env
```

**Environment variables** ([`.env.example`](.env.example)):

| Variable | Used by | Default |
|---|---|---|
| `PORT` | `api` HTTP port | `3000` |

**Run** (two terminals):

```bash
pnpm exec nx serve api   # http://localhost:3000/api
pnpm exec nx serve web   # http://localhost:4200, proxies /api → :3000
```

**Check everything** (the same commands CI runs):

```bash
pnpm exec nx run-many -t lint test build
pnpm exec nx graph       # see the project graph and boundaries
```

## Frontend decisions

- **Zoneless from day one.** The app has no `zone.js`, so change detection will rely on signals and explicit events. This keeps the realtime dashboard planned for Phase 3 predictable when many updates arrive.
- **Contracts are framework-free.** `@relay/contracts` may not import `@angular/*`, `@nestjs/*` or `rxjs`, and lint enforces it. The same types can then be used by the Angular app, the API and future workers, and the frontend never depends on backend code.
- **Boundaries live in lint, not in the build.** A forbidden import compiles fine with `tsc`. Only `@nx/enforce-module-boundaries` catches it, so CI runs lint on every project.
- **Tests run on the real Angular builder.** Component tests use `@angular/build:unit-test` with Vitest and `TestBed`, not a separate Jest setup, so tests and production use the same compiler.

## Design decisions and trade-offs

- **Nx over Turborepo or plain pnpm workspaces** ([ADR 0001](docs/adr/0001-monorepo-tool.md)). Nx gives built-in boundaries, `affected` runs and Angular/Nest generators. The cost is more configuration and "magic" to understand.
- **`contracts` is a non-buildable library.** Each consumer compiles it from source through a TS path alias. This means one less build step, but each app's bundler must handle it.
- **Production bundle budgets on the Angular app**, so bundle size regressions fail the build instead of slipping through.

## Working with AI coding agents

The repo is also an experiment in staying in control of AI coding agents. [`CLAUDE.md`](CLAUDE.md) and [`.claude/`](.claude) define the rules: spec first, ADR for every decision, small diffs, and a tag on each task (`[DRIVE]`, `[PAIR]`, `[DELEGATE]`…) that says who writes the code.

## Status & roadmap

This is a **learning project**: understanding every line matters more than speed. Full plan in [`docs/ROADMAP.md`](docs/ROADMAP.md), current state in [`docs/PROGRESS.md`](docs/PROGRESS.md).

- [x] Phase 0: kickoff (repo, plan, tooling)
- [ ] **Phase 1: foundation** (in progress): monorepo ✅, first endpoints, Postgres, jobs list + create form, CI
- [ ] Phase 2: queues (retries, dead-letter queue, idempotency)
- [ ] Phase 3: realtime dashboard (WebSocket / SSE)
- [ ] Phase 4: AI workers with human approval of tool calls
- [ ] Phases 5–8: advanced queues, MCP + evals, observability + deploy, React / design system

## License

[MIT](LICENSE)
