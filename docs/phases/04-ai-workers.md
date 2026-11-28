# Phase 4 — AI workers + human in the loop (3 weeks · 9 sessions)

## Goal
LLM-powered job types where **Diego stays in control**: every risky tool call waits for approval, every call has cost, prompt version and audit trail.

## Concepts
Messages, tokens, temperature · streaming · structured output (schema-validated) · tool calling loop · max steps / budgets · provider port & adapter · cost accounting · prompt versioning · human-in-the-loop states · audit log · safety (tool allowlist).

## Sessions

### 4.1 Theory + provider decision
- `[LEARN]` `/explain llm-api-basics` and `/explain tool-calling`.
- `/adr llm-provider` — compare hosted APIs vs local (e.g. Ollama) on cost, quality, privacy. Decide dev vs demo setup.

### 4.2 Provider port + streaming
- `[PAIR]` `LlmProvider` port + adapter(s). Job type `llm.prompt`; stream tokens to the SSE log stream from Phase 3.

### 4.3 Structured output
- `[DRIVE]` Job type `text.summary`: output validated by a zod schema. Invalid output → retry with the validation error in context (reuse Phase 2 retries).

### 4.4 Tool calling loop
- `[DRIVE]` Tools: `fetch_url`, `read_github_file` (public repos only). Loop with `maxSteps` and token budget.

### 4.5 Human in the loop
- `/spec approval-gates`
- `[DRIVE]` Tools flagged `requiresApproval` move the job to `awaiting_approval` (persist state, release the worker, re-enqueue on decision). Approve/reject UI with live updates. Timeout → auto-reject.
- `[PAIR]` `audit_log` table: who approved what, when, with which input.

### 4.6 Cost
- `[PAIR]` Tokens + cost per job and per step. Budget limit per job. Chart on dashboard.

### 4.7 Prompt versioning
- `[PAIR]` `prompts/*.md` with front-matter version; each job stores the prompt version used.

### 4.8 Code review job
- `[DELEGATE]` + review: job type `code.review` reads a **public** PR diff via GitHub API and produces a structured review. Posting a comment requires approval (and is off by default).

### 4.9 Chaos day
- `[BREAK]` Provider down · 429 rate limit · malformed JSON · runaway tool loop · approval never arrives.

## Exit criteria
- [ ] Diego approves/rejects tool calls live from the dashboard
- [ ] Every LLM call: cost, prompt version, audit entry
- [ ] Chaos scenarios handled + tested
- [ ] Diego explains the tool-calling loop and where control points live

## English
Speaking: defend the approval-gate design. Devlog ×3.

## Employer bridge
Where could a human-approved AI step help the team (PR triage, QA scenarios, migrations)?
