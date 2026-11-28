# Phase 1 — Foundation (2 weeks · 6 sessions)

## Goal
Monorepo with API, database, Angular shell and CI guardrails. Create a job from the UI and see it persisted.

## Concepts
Nx workspace / project graph / affected / module boundaries · NestJS modules, DI, providers, pipes · Postgres migrations · ports & adapters · Docker Compose · CI guardrails · Claude Code hooks · structured logging + correlation IDs.

## Sessions

### 1.1 Workspace
- `[LEARN]` Nx concepts (project graph, tags, affected). `/explain nx-module-boundaries`.
- `/adr monorepo-tool` (Nx vs Turborepo vs plain pnpm workspaces).
- `[PAIR]` Create Nx workspace (pnpm). Apps: `api` (NestJS), `web` (Angular, zoneless, standalone). Lib: `shared/contracts` (types + zod schemas).
- `[PAIR]` Tags + `@nx/enforce-module-boundaries` rules.

### 1.2 First endpoints
- `[LEARN]` NestJS module/DI model compared to Angular DI.
- `/spec jobs-api-v0`
- `[DRIVE]` `JobsModule`: `POST /jobs`, `GET /jobs/:id`, `GET /jobs` with an **in-memory** repository behind a `JobRepository` port.
- `[DRIVE]` Request validation with the zod schemas from `shared/contracts`.
- `[PAIR]` Structured JSON logging (e.g. `nestjs-pino`; compare with Nest's built-in `Logger`) + a `requestId` on every request, returned as `X-Request-Id` and present on every log line.

### 1.3 Database
- `/adr orm` (Drizzle vs Prisma vs raw SQL).
- `[PAIR]` Postgres in `docker-compose.yml`. Table `jobs` (id, type, status, payload, result, error, attempts, idempotency_key, created_at, updated_at).
- `[DRIVE]` Postgres adapter for `JobRepository`; swap via DI. Migrations.
- `[PAIR]` Integration test with Testcontainers (real Postgres, no mocks).

### 1.4 Angular shell
- `[DRIVE]` Jobs list + create form (typed forms, signals, `httpResource`). Use skill `portal-front`.
- `[DRIVE]` Status update via **polling** on purpose (you'll replace it in Phase 3 — feel the pain first).

### 1.5 CI guardrails
- `[DELEGATE]` GitHub Actions: lint, typecheck, test, build on `affected`. Bundle budget. Testcontainers in CI.
- `[PAIR]` Branch protection on `main` (requires green CI).

### 1.6 AI tooling + health
- `[PAIR]` Add a Claude Code **hook** (e.g. PostToolUse → run eslint/prettier on edited files). Learn how hooks work.
- `[BREAK]` Database down during `POST /jobs` → proper error + `GET /health` (DB check). Diagnose the failure **only from the logs**, filtering by `requestId`.
- `[DELEGATE]` OpenAPI docs generated from the API.
- `/devlog`

## Exit criteria
- [ ] `docker compose up` + serve → create a job in the UI → row in Postgres
- [ ] CI green; module boundaries enforced
- [ ] ADRs: monorepo tool, ORM
- [ ] Diego explains without notes: Nest DI scopes, why a repository port, how `affected` works

## English
README "Getting started" written by Diego. Devlog ×2.

## Employer bridge
Module boundaries + CI guardrails pattern for a large Angular app.
