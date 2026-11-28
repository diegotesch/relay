# Progress

> Single source of truth between chats. Updated by `/handoff` at the end of every session.

## Now

- **Phase:** 1 — Foundation
- **Next session:** 1.2 — First endpoints (issue #3)
- **Branch:** `s1-1-workspace` (merge into `main` first, then branch `s1-2-first-endpoints`)
- **Blockers:** none. Before 1.3: start Docker Desktop (the daemon wasn't running at kickoff).
- **Shell note:** run `nvm use` first. The default shell Node is 20, and the repo needs 24 (`.nvmrc`).

## Done

| Date | Session | Summary | PR/Commit |
|---|---|---|---|
| 2026-10-19 | 0.1 — Kickoff | Toolchain checked (Node 24.22 LTS via nvm, pnpm 11.8 via corepack, Docker 29.6, gh 2.95). `git init -b main` with a repo-local noreply identity; `.gitignore`, `.editorconfig`, `.nvmrc` added. Private repo `diegotesch/relay` created; 14 labels, 9 milestones and 58 session issues created. | (squashed into the initial public commit) |
| 2026-10-20 | 1.1 — Workspace | Taught Nx graph / affected / module boundaries (quiz 1/3). ADR 0001: Nx. `nx init` in place (no Cloud, no AI agents, analytics off). Generated `apps/api` (NestJS, webpack), `apps/web` (Angular 22 zoneless, esbuild, Vitest, proxy → :3000), `libs/shared/contracts` (`@relay/contracts`, non-buildable, zod 4). Tags `scope:*`/`type:*` + depConstraints with `bannedExternalImports` on contracts; 5 experiments proved the rules (and that `tsc` ignores them). Fixed: root `"type": "module"` broke the graph; base `strict: true`; proxy port; deprecated lint executor; contracts `types: []`. | branch `s1-1-workspace` |

## Decisions (ADRs)

| ADR | Title | Status |
|---|---|---|
| [0001](adr/0001-monorepo-tool.md) | Monorepo tool: Nx (with pnpm) | accepted |

## Learning gaps (revisit)

- **Nx:** quiz Q2 (only *lint* catches a forbidden import; `tsc`/build don't) and Q3 (`bannedExternalImports` covers npm packages, scope rules don't). Learning note still reads like the docs → rewrite `docs/learning/nx-module-boundaries.md` in your own words.
- Reviewer questions to answer in 1.2 / 1.5:
  1. `contracts` is non-buildable. Who compiles it for `api` (webpack + tsc) and for `web` (esbuild), and which `module` setting applies?
  2. If `contracts` imports `fs`, what catches it today? (`types: []` makes tsc fail; lint doesn't ban Node built-ins.)
  3. `nx affected` in CI: what is the base commit, and why must `lint` be in the target list?

## Open questions

- LLM provider → decide in Phase 4 (ADR).
- GitHub Project board (Todo / Doing / Done) skipped. Needs `gh auth refresh -s project`; revisit if milestones + issues aren't enough.
- Repo is private → switch to public around Phase 7 (`gh repo edit --visibility public`).
- Deferred from 1.1 review:
  - `api` has no test runner → choose Jest vs Vitest in 1.2 (`web` and `contracts` use Vitest).
  - `apps/api/src/main.ts`: `bootstrap()` has no `.catch` → fix with the logging task in 1.2.
  - `api` targets `prune*` + `generatePackageJson` are unused → kept for the Phase 7 Docker image.
  - `nx.json` `testMode: "watch"` vs `watch: false` in the contracts Vitest config → settle in 1.5 CI.
  - No `type:*` rules for apps yet → add when feature / data-access libs arrive.
  - `devEngines.onFail: "download"` vs `"error"`, and a written reason for each `allowBuilds: false` (prebuilt binaries come as optional deps) → decide in 1.5.
  - `nxViteTsPaths` / `nxCopyAssetsPlugin` are deprecated (removed in Nx 24) → swap for `vite-tsconfig-paths` on the Nx 24 upgrade.
  - Peer warning: `schema-utils` wants webpack ^5.112 (we have 5.110).
- nvm default is still Node 20; the repo uses Node 24 through `.nvmrc`. Consider `nvm alias default 24`.
