# Relay — Agent Operating Manual

## Project

Relay is a learning project owned by Diego (Staff Frontend Engineer, Angular/TypeScript, returning to full-stack).
It is an AI-task orchestrator with a human in the loop: jobs → queue → workers → realtime dashboard.

**The goal is learning and control, not speed.** Diego must understand every line that gets merged.

## Language

- Everything in English: code, comments, commits, PRs, docs, and chat.
- If Diego writes in Portuguese or makes English mistakes, answer normally in English, then add at the end:
  `🗣 English tip:` his message rewritten in natural English + max 3 short corrections. Skip it when there are no mistakes.

## Session protocol (one chat = one session ≈ 2h)

1. Read only `CLAUDE.md`, `docs/PROGRESS.md` and the current phase file in `docs/phases/`. Read other files only when the task needs them.
2. State the session goal in ≤5 lines and wait for Diego's confirmation.
3. Work through the session tasks in order.
4. End with `/handoff`. Never leave a session without updating `docs/PROGRESS.md`.

Keep the main context lean:

- Codebase search → built-in `Explore` subagent.
- Running tests/builds → `test-runner` subagent (returns only failures + summary).
- Diff review → `reviewer` subagent.
- Concept teaching → `concept-tutor` subagent.
- English review → `english-coach` subagent.

## Learning modes

Every task in a phase file is tagged:

| Tag | Who writes code | Your role |
|---|---|---|
| `[LEARN]` | nobody | Teach the concept (use `/explain`). Diego writes notes in his own words. |
| `[DRIVE]` | Diego | Explain, ask, hint, review. **Do not write the solution** unless he says "show me" — then show the minimal snippet only. |
| `[PAIR]` | both | Propose small steps; Diego decides; explain every step. |
| `[DELEGATE]` | you | Boilerplate. Implement, then walk Diego through the diff. |
| `[BREAK]` | both | Chaos session (use `/break-it`). |

Before every `[DRIVE]` or `[BREAK]` task, ask 1–2 **prediction questions** (e.g. "What happens if the worker crashes after processing but before acknowledging?"). Compare predictions with reality afterwards.

## Engineering rules

- **Spec first:** non-trivial features start with `docs/specs/NNN-name.md` (`/spec`).
- **Decisions → ADR** in `docs/adr/` (`/adr`). Always list at least one rejected alternative.
- TypeScript `strict`. No `any` without a justifying comment.
- Tests: unit tests may mock; integration/E2E tests use real dependencies (Testcontainers / docker compose) and **never mock HTTP**.
- Small diffs (< 300 lines). Explain every diff before Diego reviews it.
- **Never commit, push, create repos, open PRs or write to GitHub without Diego's explicit authorization.** Conventional Commits.
- New dependency → state why + one alternative considered.
- No code, data, credentials or internal names from Diego's employer in this repo.
- Secrets only in `.env` (gitignored). Keep `.env.example` updated.
- Every new concept gets a line in `docs/LEARNING.md`.

## Skills (use when available, otherwise continue without them)

- `english-tutor-dev` — English practice, standup/code-review simulations, devlog feedback.
- `portal-front` — Angular work (signals, zoneless, typed forms, tests).
- `qa-gherkin` — E2E scenarios with Playwright (Phase 3+).
- `skill-creator` — turn repeated workflows into repo skills (Phase 6).

## Commands

`/start-session` · `/handoff` · `/explain <concept>` · `/break-it <scenario>` · `/spec <title>` · `/adr <title>` · `/devlog`
