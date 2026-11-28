# 0001 — Monorepo tool

- **Status:** accepted
- **Date:** 2026-10-20

## Context
Relay is one repo with a NestJS API (`api`), an Angular app (`web`), shared contracts (`shared/contracts`), and later workers, an MCP server and a React/Next app (Phase 8).
Constraints:
- pnpm is already the package manager (corepack, pnpm 11).
- Phase 1 exit criteria need **enforced module boundaries** and CI that runs on **affected** projects.
- Learning project: the tool itself is something worth learning, but it should not hide how things work.
- Solo developer, no budget for paid services.

## Options
| Option | Pros | Cons |
|---|---|---|
| **Nx** (with pnpm) | Project graph from imports; `nx affected`; local cache; `@nx/enforce-module-boundaries` lint rule; first-party plugins and generators for Angular and NestJS; common in large Angular teams (employer bridge) | Heavier: plugins, inferred targets and generators add "magic"; more config files to understand; plugin version upgrades (`nx migrate`) |
| **Turborepo** (with pnpm) | Small and simple: one `turbo.json`, task pipelines + caching; `--filter` with git ranges for affected-like runs; easy to read | No Angular/Nest generators; module boundaries are not a mature built-in feature, so we would need custom ESLint rules (e.g. `eslint-plugin-boundaries`); graph comes from `package.json` only, so every lib needs its own `package.json` |
| **Plain pnpm workspaces** | Zero extra tools; we learn exactly what a workspace is; `pnpm -r` and `--filter "...[origin/main]"` give a basic "changed since" run | No task cache; no task ordering beyond package deps; boundaries and affected CI all built by hand; slower CI as the repo grows |

## Decision
We use **Nx** with pnpm.
Built-in module boundaries and `nx affected` match the Phase 1 exit criteria, and Nx is common in large Angular teams.

Rejected:
- **Plain pnpm workspaces:** we would rebuild the cache, affected runs and boundaries by hand.
- **Turborepo:** no built-in module boundaries and no Angular/Nest generators, so we would also add those by hand.

## Consequences
- Easier: boundaries via `@nx/enforce-module-boundaries`, CI on `nx affected`, generators for `api`, `web` and libs.
- Harder: more config and "magic" to understand (plugins, inferred targets). Rule: inspect what generators create before keeping it.
- Revisit: Nx version upgrades through `nx migrate`; never opt into paid/cloud features without a new ADR.
