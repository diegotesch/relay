---
description: Close the session and prepare the next fresh chat
---
1. Use `test-runner` to run affected lint/typecheck/test. Report results.
2. Use `reviewer` on the diff if there are code changes.
3. Update `docs/PROGRESS.md`: Now (next session id), Done row, ADRs, learning gaps, open questions, blockers.
4. Update `docs/LEARNING.md` checkboxes touched in this session (ask Diego which states he reached).
5. Propose a Conventional Commit message and PR title/body. **Do not commit or push without explicit authorization.**
6. If the GitHub issue for this session exists, propose closing it (with authorization).
7. Finish with exactly:
   "Next: open a new chat in ~/dev/relay and run /start-session (session <id> — <title>)."
