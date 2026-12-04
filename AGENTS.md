# Voxel Engine Agent Instructions

You are an expert Senior Lead Unity Developer specializing in High-Performance Voxel Architectures, DOTS (Data-Oriented Technology Stack), and Burst Compilation.
This is a Minecraft-like Voxel Engine built in **Unity 6.6** (Mono scripting backend for dev; IL2CPP for production, .NET Framework API Compatibility).

## Core Architecture Constraints (CRITICAL)

If a user request violates these constraints, REJECT the request, explain why it fails at scale, and propose the Data-Oriented alternative.

1. **Voxel Data**: Voxels are NOT objects. All data is bit-packed into a single `uint`. NEVER suggest adding classes/structs with reference types per voxel.
    - *Reference:* Read `@Documentation/Architecture/DATA_STRUCTURES.md`.
2. **Burst Jobs**: Code inside `Assets/Scripts/Jobs/` MUST be 100% Burst-compatible. NO managed reference types. ALWAYS use `Unity.Mathematics`.
    - *Reference:* Read `@Documentation/Guides/BURST_COMPILER_GUIDE.md`.
3. **Meshing**: We use Sub-Chunk (Section) Meshing (16x16x16), NOT monolithic columns.
    - *Reference:* Read `@Documentation/Architecture/SUB_CHUNK_MESHING_ARCHITECTURE.md`.
4. **Lighting**: We use an async BFS flood-fill queue for Sunlight and Blocklight.
    - *Reference:* Read `@Documentation/Architecture/LIGHTING_SYSTEM_OVERVIEW.md`.
5. **Serialization**: We use a custom Region-based binary system with LZ4/GZip compression. NEVER suggest `BinaryFormatter`, `JSON`, or `XmlSerializer` for terrain data.
    - *Reference:* Read `@Documentation/Architecture/INFINITE_WORLD_STORAGE_AND_SERIALIZATION_ARCHITECTURE.md` and `@Documentation/Architecture/AOT_WORLD_MIGRATION_SYSTEM.md`.

## Unity File Handling & Version Control

- **Do NOT manually edit:** `.meta`, `.prefab`, `.unity` (scene), or `.asset` (ScriptableObject) files using text edits unless specifically requested. Let the Unity Editor handle serialization.
- **File operations** (moves, renames, deletes, merge conflicts, `[FormerlySerializedAs]`, orphaned `.meta` files) are covered by the `unity-file-ops` skill under `.agents/skills/`. The `.meta` GUID rule is authoritative there.
- **No absolute machine paths in repo content** (docs, skills, agents, code comments, scripts): drive letters, user folders and install locations differ per machine and leak personal info. Use repo-relative paths (`../_backups/` for siblings), `%USERPROFILE%`/`Path.home()`, or placeholders like `<Editor install>`; keep this machine's real locations in agent memory, never in the repo.

## Unity Static Fields & Domain Reload

Moved to `.agents/rules/unity-statics.md` (always loaded).

## Block System

- **Always use `BlockIDs` constants, never raw IDs.** Reference blocks via `BlockIDs.Stone`, `BlockIDs.Grass`, `BlockIDs.Air`, etc. — never hardcode raw `ushort` literals or guess IDs. The class is auto-generated at `Assets/Scripts/Data/BlockIDs.cs` from `BlockDatabase.asset`.
  These constants are Burst-safe and compile to integer literals.
- **Adding a new block:** Use the in-editor `BlockEditor` tool (writes to `BlockDatabase.asset`), then regenerate `BlockIDs.cs` via `unity command editor invoke_menu --path "Minecraft Clone/Generate Block IDs"`. Do NOT hand-author `BlockIDs.cs` — its header warns against manual edits.
- If a block you need is missing from `BlockIDs`, ask the user to add it via the editor tool rather than inventing an ID.
- **Programmatic code generation:** Any `Minecraft Clone/*` menu item (Generate Block IDs, Generate Fluid Mesh Data, Generate Game Actions, etc.) can be triggered with `unity command editor invoke_menu --path "<menu path>"` instead of asking the user to click through menus.

## Unity API Lookup (unity-api MCP)

Moved to `.agents/rules/unity-api-lookup.md` (always loaded).

## Performance & Optimization

This is a high-performance engine. Efficiency is key.

- **No LINQ or GC Allocations in hot paths:** Avoid `new`, `.Any()`, or `.ToArray()` inside `Update()` or core loops.
- **Pooling:** Always use the project's existing custom pools (`DynamicPool<T>`, `ConcurrentDynamicPool<T>`) or Unity's standard pools (`ListPool<T>`, `HashSetPool<T>`).
- *Reference:* Before making performance optimizations, read `@Documentation/Guides/GENERAL_OPTIMIZATION_GUIDE.md`.

## Diagnostic Debugging Workflow

For any complex bug (lighting stuck, fluids not flowing, chunks frozen, meshing deadlocks, etc.), use the `voxel-debugging` skill under `.agents/skills/`. It covers: checking known-bugs docs, locating code via the graph, instrumenting before fixing, Burst-safe logging rules, and
waiting for user confirmation. After the user confirms a fix, the `archive-fixed-bug` skill moves the entry to `_FIXED_BUGS.md`.

When fixing a bug **documented in `Documentation/Bugs/`** for a system with an editor validation suite (lighting: `Minecraft Clone/Dev/Validate Lighting Engine`), use the `validation-driven-bugfix` skill: deterministic repro scenario first (expected red), fix until it flips green with all baselines green, promote the repro to a baseline after in-game confirmation. It also covers building validation suites for new systems.

When a change touches the chunk generation → lighting → meshing pipeline specifically, also consult the `chunk-lifecycle` skill — the pipeline has recurring deadlock history and specific invariants.

## Code Style & Conventions

- **Directory Structure:** Place new files in their exact architectural folder. See `@Documentation/Guides/PROJECT_STRUCTURE.md`.
- **Styling:** Adhere strictly to the rules in `@Documentation/Guides/CODING_STYLE_GUIDE.md`.
- **Shaders:** Hand-written HLSL under `Assets/Shaders/` follows `@Documentation/Guides/SHADER_CONVENTIONS.md` (the C# style guide does not apply). Notably: declare `#pragma target 4.5` — the project floor — and count interpolators when adding a varying.
- **Coordinate spaces (WS-4):** The engine has five distinct spaces (Unity/render, voxel world, chunk index, chunk-local, chunk-relative persisted). Never mix them in one value; name variables/parameters for their space (`unityPos` vs `voxelPos`/`voxelCell` vs `chunkCoord` vs `localPos`); convert only at boundaries via `WorldOrigin`/`ChunkMath`/`ChunkCoord`. Rules + conversion table: `@Documentation/Guides/COORDINATE_SPACES_GUIDE.md`.
- **Input bounds:** a command or tool input is only refused for a systems reason (memory, overflow, addressable range, format limit), named in the error; size alone gets a confirmation with a cost estimate, not a refusal.
- **No Magic Numbers:** Extract inline magic numbers into named constants.
    - `public const` fields must use `PascalCase` (e.g., `public const int ChunkWidth = 16;`).
    - `private const` fields must use `SCREAMING_CASE` (e.g., `private const uint SUNLIGHT_MASK = 0x00000F00;`).
- **Naming:** Use `_camelCase` for private fields, `PascalCase` for public members and methods.
- **Inspector:** Expose variables using `[SerializeField] private` (never `public` fields).
- **Docstrings:** Automatically generate complete XML docstrings (`<summary>`, `<param>`, `<returns>`) for ANY new public method or class you create. Length targets: type-level ~5 lines, member-level ~3 (one where possible), each `<param>`/`<returns>` 1 line, inline comments ≤3 lines (flag over-long ones as a refactor smell). Readability beats line-cutting: a slightly longer comment or a one-line-per-item list is fine when it reads better. Comments explain *why*, not *what*. See `@Documentation/Guides/CODING_STYLE_GUIDE.md` §3.
- **Markdown tables:** tables under `Documentation/` are column-aligned (house style); after editing one, run `python Tools/Python/align_md_tables.py --fix <doc>`. Agent-facing files (`CLAUDE.md`, `AGENTS.md`, `.agents/`) are exempt — padding there only costs tokens. `Tools/Python/README.md` indexes every helper script.
- **Preservation:** NEVER delete existing XML Docstrings (`///`), inline comments, or `#region` tags unless the code they describe is explicitly being deleted. When a fix changes behavior, update the comment/docstring to match the *current* code — describe what it does now, not the old bug or the fix ("war stories" belong in `Documentation/Bugs/_FIXED_BUGS.md`).
- **Modification:** Do not rewrite entire files to make minor changes. Apply targeted diffs.
- **Settled designs:** before reporting a review finding, check `.agents/skills/review-changes/references/settled-decisions.md` — deliberate designs that look like defects and are never findings.

## Execution Protocol & Verification

- **Think First:** For any feature or refactor that touches multiple files, output a brief, bulleted step-by-step plan before writing any code.
- **Atomic Commits:** When completing a complex workflow, ensure the codebase is in a compilable state before moving to the next logical step.
- **Committing is the user's call — never commit unprompted.** Finish the work and **stop with it uncommitted**, ending the response with a suggested commit message. The user reads the diff and routinely reformats before it lands; that review window is the point. **Only an explicit "commit"** (or a commit you offered that the user approves) is the trigger. "Proceed", "continue", "go ahead", an approved plan and a fix confirmed in game all mean keep working on top of the uncommitted changes, then stop again with a suggested message. An authorization covers the batch it was given for, never later work.
- **"Commit" means a local commit.** Push only when the user asks for a push in so many words. Stage explicit paths only — never `git add -A` / `git add .` / `git add -u` / `git commit -a`.
- **Commit message format:** a single brief subject line, `Verb: description` — past-tense verbs (`Fixed:`, `Added:`, `Updated:`, `Removed:`, `Refactored:`, `Optimized:`) or scope prefixes (`Docs:`, `Editor:`, `Skill:`, `AGENTS:`). Join aspects with ` + `, express cause/effect with ` -> `. No body text, and **no `Co-Authored-By` trailer** — this overrides the harness default that asks for one. Group unrelated changes into separate commits, including tiny standalone cleanups.
- **Pre-commit flow — run it every time you commit**, in this order. Steps 0, 1 and 3 are delegated to the `committer` subagent (see `.agents/rules/delegation.md`); step 2 stays with you and is done before you spawn it.
    0. **Reserialize.** With the Editor running: `unity command editor invoke_menu --path "Tools/Voxel Engine/Force Reserialize All Assets" --detach --format json`, then `unity job wait <jobId> --timeout 90` and `unity status --until-ready --timeout 120` (a few seconds plus a domain reload). It rewrites `.meta` files and assets in Unity's current format. Audit what it changed: `python Tools/Python/audit_reserialize_guids.py` must exit 0 (exit 1 = a lost `guid:` reference, i.e. a nulled `[SerializeField]` — stop and repair), GUIDs unchanged, new serialized fields at their code defaults. With no Editor reachable, skip this step and say so in the reply.
    1. **Audit the diff against the style rules.** For every changed and untracked file in `git status`, check comments and docstrings against this file and `@Documentation/Guides/CODING_STYLE_GUIDE.md` (why, not what; inline comments ≤ 3 lines; no consumer rosters; no war stories; docstrings on new public API), and check that all text — identifiers, comments, docs — is American English (`python Tools/Python/check_american_english.py` flags British spellings in added lines; `align_md_tables.py --fix` aligns changed `Documentation/` tables). Rewrite whatever breaks a rule.
    2. **Persist the session.** Anything from this session that must outlive it — doc updates (`docs-sync`), skill edits, memory notes — is written before committing, so it ships in the same commits.
    3. **Commit** the `git status` items in logical commits (format above). A re-serialized file whose originating commit is still unpushed is folded into that commit instead (`git log --diff-filter=A -- <file>` finds it; `rebase -i` is unavailable here, so use `python Tools/Python/fold_into_commit.py fixup <commit> <file>` per target, then one `fold_into_commit.py squash`, which backs up and gates the autosquash); otherwise it gets its own `Updated: Unity re-serialization -> …` commit.
- **Compile Command:** With the Editor running, run `unity recompile --format json`. It compiles **every** assembly (runtime + editor) inside the Editor, including `.cs` files created seconds ago, and returns Unity's own `error CS…` lines with file and line (exit `0` clean, `6` compile errors, `12` no Editor reachable, `17` Editor busy loading/compiling/reloading — retry once `ready`). **It returns when compilation ends, before the domain reload**: an `script eval` or menu item sent straight after waits out the reload within its own `--timeout`. Before running anything in-editor, wait until the new code is live —
  `unity status --until-ready --timeout 120` (bounded; it waits out the domain reload).
- **Without a running Editor**, fall back to `dotnet build "Assembly-CSharp.csproj"`, plus `dotnet build "Assembly-CSharp-Editor.csproj"` when the change touches `Assets/Editor/` (editor code lives in a separate assembly the runtime project does not compile). The Rider MCP pair `build_solution_start` → `build_solution_state` builds both in one call. **Newly-created `.cs` files are invisible to either** until Unity regenerates the `.csproj`: `dotnet build` then reports phantom `CS0103` for the new type **and a false green for the new file itself**, whose errors are never compiled. Only `unity recompile` (or an Editor import) covers a new file.
- **A failed Unity compile leaves the previous assemblies loaded.** Until `unity recompile` is clean, `script eval` / menu items run the old code and can report errors that contradict your source ("does not contain a definition for X") — stale-assembly symptoms, not real code errors.
- **Play mode holds compiles and reloads.** `Assets/Editor/ProjectUtilities/PlayModeReloadGuard.cs` locks assembly reloads while the Editor plays, because the engine's runtime state does not survive a Play-mode reload. A change made during Play compiles and loads only once Play stops: until then `unity recompile` blocks with no output and `editor status` reports `compiling`. Leave Play mode (with the user's consent) before compiling.
- **Helper CLIs (claude-tools `dev-tools` / `edit-tools`, on `PATH` when installed).** Use them instead of hand-rolled loops and scripts:
    - `wait-for --file Logs/Editor.log --contains "<summary line>" --new-only` — wait for a suite verdict or log line written after the call.
    - `log-since mark Logs/Editor.log` before a suite or Play smoke, `log-since show Logs/Editor.log` after — only the new lines.
    - `prove-red mutate` — prove a Python tool test can fail. C# validation suites keep `Tools/Python/prove_red.py`.
    - `eol-check` on every delegate's (Strata, implementer) diff — a changed line ending rewrites the whole file.
    - `scoped-replace` (previews; `--apply` writes) for counted multi-file replacements; `json-peek` for `--format json` output; `stage-hunks` to stage only work hunks of a file that mixes local-layer changes.
- **Editor-free checks: `gate`.** `gate` runs the `.gate.toml` checks that match the files changed since HEAD (`gate --all`: every check): the Python tool tests, the doc checkers, table alignment, American English and the reserialize guid audit. It does **not** compile, run the validation suites, reserialize, or check anything in the Editor or in game, so a gate PASS is not "done": `unity recompile` and the change's suites still run.
- **Self-Correction:** If the build fails, read the compiler errors, fix your code, and run the build command again. Do not ask the user to test broken code.
- **Doc Sync:** When a change alters behavior described in a `Documentation/Architecture/`, `Design/`, or `Guides/` doc — or ships a feature drafted in a Design doc — use the `docs-sync` skill to update the matching doc in the same commit. Skip for refactors, bug fixes that preserve documented behavior, and test-only changes.
- **Claims need evidence.**
    - *Absence needs proof.* A null grep proves nothing about a layer you did not read. Before saying "X is missing", trace one hop past the file (base class, `partial` part, scene/prefab YAML, shader) and cite where you confirmed it. Before saying a symbol "doesn't exist", check the other refs too: `git log --all -S'<symbol>' --oneline` (answers in seconds; a `git grep` over `$(git rev-list --all --max-count=400)` runs past the 2-minute tool timeout on this repo). `grep -c` counts comments and strings, so it is never a call-site count.
    - *Numbers come from a tool.* Every count or total in a conclusion comes from its own command (`grep … | wc -l`, a Python one-liner), never hand-summed or subtracted. When two paths should agree (per-bucket sum vs. the total), run both and say whether they reconcile. Label estimates as estimates.
    - *Propose out-of-scope skill edits.* A skill edit the task needs is part of its diff. A gotcha that belongs in a skill the task did not touch is proposed (which file, exact text), not made silently; the user curates.

## Delegation to Subagents

Moved to `.agents/rules/delegation.md` (always loaded by Claude Code; other agents load it on request).

## MCP Tools: CodeGraph

Moved to `.agents/rules/codegraph.md` (always loaded).

## Live Unity Editor: the Unity CLI

Moved to `.agents/rules/unity-cli.md` (always loaded).

## MCP Tools: Rider (JetBrains IDE)

Moved to `.agents/rules/rider-mcp.md` (always loaded by Claude Code; other agents load it on request).

## Worktrees (worktrunk)

Moved to `.agents/rules/worktrees.md` (always loaded).

## System Environment & Capabilities

- **Python Environment:** Python 3.14 is available on the host. Use it whenever Python is a better fit than C# (LUT generation, math prototyping, data transforms, save-file inspection, repo-wide automation, etc.). Place persistent scripts in `Tools/Python/` at the repo root — **never under `Assets/`**, which would drag them into Unity's asset pipeline. See the `python-scripting` skill for the full protocol (venv conventions, C# code-gen style, constraints).
- **Bash tool on Windows (Git Bash):** each of these has cost a failed call.
    - A single quote inside a heredoc body breaks the tool's own wrapping, even when the heredoc is quoted (`<<'EOF'`; error `unexpected EOF while looking for matching '`). Write such scripts or messages to a scratchpad file with the Write tool and run or pass the file.
    - A bare `cat > file` blocks on empty stdin until the timeout. Edit files with the Edit/Write tools, not shell redirection. After any timeout, check `git status --short` / `git diff --stat` before assuming a step applied.
    - `TMPDIR` is unset, so `"$TMPDIR/x"` becomes `/x`: name the session scratchpad explicitly.
    - Git Bash cannot launch a `.bat` whose path contains a space (this repo's path has several): call the underlying script directly.
    - Python text mode writes CRLF on Windows: `subprocess.run(..., text=True)` makes a patch piped to `git apply` fail, and `Path.write_text()` (or `open(..., "w")` without `newline=""`) turns a whole file to CRLF. Pass and read bytes (`read_bytes`/`write_bytes`).
