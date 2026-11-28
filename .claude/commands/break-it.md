---
description: Chaos session — predict, break, observe, fix, test
argument-hint: <scenario>
---
Scenario: $ARGUMENTS
1. Ask Diego to **predict** exactly what will happen (data, user-visible behavior, logs).
2. Run the failure for real (kill process, stop container, inject latency/duplicate/bad payload).
3. Observe: logs, DB state, queue state, UI. Compare with the prediction.
4. If behavior is wrong: `/spec` the fix if non-trivial, fix it ([DRIVE] by default).
5. Add an automated test that reproduces the scenario.
6. Append to the phase chaos report in `docs/learning/` (prediction vs reality, fix, test).
7. Mark the concept as `broke` in `docs/LEARNING.md`.
