# Phase 6 — MCP + evals (2 weeks · 6 sessions)

## Goal
Let AI agents use Relay **safely** through MCP, and gate prompt changes with evals.

## Concepts
MCP protocol (tools, resources, prompts; stdio vs HTTP transports) · tool design for agents · scoped auth · eval datasets · rubric scoring · LLM-as-judge pitfalls · regression tracking · Claude Code skills.

## Sessions

### 6.1 Theory
- `[LEARN]` `/explain mcp` — read the official spec overview.

### 6.2 MCP server
- `[DRIVE]` Nx lib/app `relay-mcp` (stdio): tools `create_job`, `get_job`, `list_jobs`; resource: job logs. Connect it to Claude Code locally.

### 6.3 Safety
- `[PAIR]` Jobs created via MCP always require human approval. Scoped tokens. Audit source = `mcp`.

### 6.4 Evals
- `/spec evals`
- `[DRIVE]` Job type `eval.run`: YAML dataset (input + expected properties), rubric scoring, results table, compare prompt versions.

### 6.5 Eval dashboard + CI gate
- `[PAIR]` Angular page: score per prompt version over time.
- `[PAIR]` CI: changing `prompts/*` runs evals; fails below threshold.

### 6.6 Repo skill
- `[PAIR]` Use skill `skill-creator` to build `relay-job-author` (how to add a new job type end-to-end). Evaluate it on a fresh job type.

## Exit criteria
- [ ] Claude Code creates a Relay job via MCP and it waits for approval
- [ ] Prompt changes are gated by eval score in CI
- [ ] Repo skill works in a fresh chat
- [ ] Article #2 drafted (MCP + human in the loop)

## English
Article #2. Speaking: demo the MCP flow live.

## Employer bridge
An MCP server for the team's design system or internal APIs.
