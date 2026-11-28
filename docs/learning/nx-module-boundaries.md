# Nx module boundaries

_Session 1.1 · 2026-10-20 · status: heard_

## In my own words

Nx module boundaries are a powerful mechanism provided by Nx to make sure projects can only depend on each other according to the organization's rules.
The module offers lint rule integration and language-agnostic conformance for any project type.
Nx uses tags as the mechanism for expressing constraints on project dependencies. We define them in `project.json` or `package.json`.

The project graph provided by Nx can be used to understand and explore how your code is structured and how Nx behaves.
We can use the `--affected` flag with `nx graph` to visualize only the affected projects.
`nx affected` determines the minimum set of projects affected by a change and only runs tasks on those projects.

## Open gaps (revisit)

- How Nx **builds** the graph: from `import` statements and `package.json` workspace dependencies (`implicitDependencies` for what it can't see).
- Boundaries are checked **only by lint**: `tsc` / `nx build` ignore tags, so CI must run lint. Prove it in session 1.1.
- "Conformance" is a separate Nx feature (Powerpack/Enterprise), not part of `@nx/enforce-module-boundaries`.
- Quiz misses: Q2 (which tool catches a forbidden import) and Q3 (why `bannedExternalImports` on top of scope rules).

## Sources

- [Explore your Workspace](https://nx.dev/docs/features/explore-graph)
- [Run Only Tasks Affected by a PR](https://nx.dev/docs/features/ci-features/affected)
- [Enforce Module Boundaries](https://nx.dev/docs/features/enforce-module-boundaries)
- [Enforce Module Boundaries Rule](https://nx.dev/docs/kb/enforce-module-boundaries)
- [Project Configuration](https://nx.dev/docs/reference/project-configuration)
