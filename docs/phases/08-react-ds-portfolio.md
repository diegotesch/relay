# Phase 8 — React, design system & portfolio (2 weeks · 6 sessions)

## Goal
Framework-agnostic design system, a Next.js app, and a polished portfolio.

## Concepts
Web Components (custom elements, shadow DOM, slots, events) · Lit · design tokens (Style Dictionary) · custom-elements manifest · React hooks · Next.js App Router · server components · Angular signals vs React state.

## Sessions

### 8.1 Theory + decision
- `[LEARN]` `/explain web-components` and `/explain react-for-angular-devs`.
- `/adr design-system-tech`.

### 8.2 Design system
- `[DRIVE]` `libs/ds`: tokens + 5 Lit components (button, status badge, card, progress, toast).

### 8.3 Use in Angular
- `[PAIR]` Replace dashboard primitives with DS components.

### 8.4 Next.js status page
- `[DRIVE]` App `status` (Next.js): public live stats via SSE, built with the DS.

### 8.5 DS for agents
- `[PAIR]` Generate `custom-elements.json`; expose it as an MCP resource in `relay-mcp` so agents generate UI that follows the DS. Test it.

### 8.6 Portfolio + retro
- `[PAIR]` README polish, architecture diagram, `docs/RETRO.md`.
- 5-min demo video in English.
- Mock technical interview about Relay's architecture with `english-tutor-dev`.
- Summary of evidence for the next PDI (outside the repo).

## Exit criteria
- [ ] DS used by Angular and Next.js
- [ ] Agents use the DS via MCP
- [ ] Final video + retro published
