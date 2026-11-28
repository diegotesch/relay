# Phase 0 — Kickoff (1 session)

## Goal
Toolchain ready, repository on GitHub, backlog created, English baseline recorded. **No application code yet.**

## Session 0.1

1. `[DELEGATE]` Check toolchain on Diego's Mac and report versions (do not install without asking):
   `node` (LTS via nvm), `pnpm` (via corepack), `docker` + `docker compose`, `git`, `gh` (`gh auth status`).
2. `[PAIR]` `git init`, add `.gitignore` (node, env, dist, coverage, .nx), `.editorconfig`, `.nvmrc`.
3. `[PAIR]` Ask Diego: public or private repo? Then, **with authorization**, create `diegotesch/relay` with `gh repo create`.
4. `[DELEGATE]` With authorization, use a subagent to read `docs/phases/*.md` and create on GitHub:
   - one **milestone** per phase,
   - one **issue** per session (title `S<phase>.<n> — <title>`, body = the session's tasks, labels: `phase-N`, `learn`/`drive`/`pair`/`delegate`/`break`).
   Optional: a GitHub Project board with columns Todo / Doing / Done.
5. `[PAIR]` First commit (with authorization): `chore: bootstrap learning plan and agent setup`. Push.
6. English baseline: run skill `english-tutor-dev` for a 10-min conversation ("Tell me about your current job and why you started Relay"). Save level + top 5 mistakes to `docs/english/baseline.md`.
7. `/handoff` → next session is 1.1.

## Exit criteria
- [ ] Repo exists on GitHub with the docs pushed
- [ ] Milestones + issues created
- [ ] `docs/english/baseline.md` exists
- [ ] `docs/PROGRESS.md` points to session 1.1
