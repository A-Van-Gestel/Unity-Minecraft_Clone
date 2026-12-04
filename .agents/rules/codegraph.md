---
name: codegraph
description: Project specifics for CodeGraph: what is and is not indexed, CLI usage, staleness.
trigger: always_on
---

# MCP Tools: CodeGraph

**This project uses CodeGraph for semantic code intelligence: reach for it BEFORE Grep/Glob/Read when exploring the codebase.** `codegraph_explore` is the only MCP tool (usage rules ship in the server's own instructions); narrower structural queries run through the `codegraph` **CLI via Bash**, which costs no context until you read the output.

**Project specifics the server does not tell you:**

- **Dynamic dispatch is followed**: Unity event callbacks, `Action<T>` delegates and job-scheduling chains. Callback *registration* creates reference edges, so a handler wired up but never called directly still shows its wiring site.
- **Constants are indexed**: C# `const` / `static readonly` readers count as dependents — `codegraph impact BlockIDs` answers "what reads this constant", which grep only approximates.
- **Shaders are NOT indexed** (no HLSL support: every `.shader` / `.hlsl` / `.compute` / `.cginc` under `Assets/Shaders/`). Shader work is Grep/Read-only — see `@Documentation/Guides/SHADER_CONVENTIONS.md`.
- **`Documentation/` and `.agents/skills/` are not indexed** (markdown). Finding a doc is a Glob/Grep job.
- **Diff-based work** (reviews, targeted fixes) starts from `git diff` + `Read`; CodeGraph serves the tracing phase. Multi-file tasks: spend explore calls on the highest-value questions first, then switch to Grep/Read.
- **Exhaustive call-site audits** use the CLI (`callers` / `impact`), cross-checked with Grep — `codegraph_explore` caps its results.
- **Staleness banner**: a response naming a still-syncing file (~300 ms, up to the 2 s debounce) → `Read` that file directly.
- **Do not run `codegraph index` / `init` / `sync` unprompted** — the watcher keeps the graph current; `codegraph status` reports `reindexRecommended`.

**CLI:** `codegraph impact <sym>` (exhaustive blast radius) · `callers <sym>` (every call site, `file:line`) · `callees <sym>` · `query <name>` (symbol search) · `node <sym|file>` (source + callers) · `status` (index health). Task workflows: the `voxel-debugging`, `refactor-safely` and `review-changes` skills.

<!-- Unity Editor via the Unity CLI -->
