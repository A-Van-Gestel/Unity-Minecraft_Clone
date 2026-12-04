---
name: rider-mcp
description: Claude Code only: the curated Rider MCP tools for inspections, refactorings and builds.
trigger: manual
---

# MCP Tools: Rider (JetBrains IDE)

The `rider` MCP server exposes Rider's inspection, refactoring and build engines. Only a curated subset is enabled — the rest (Unreal/database/debugger tools, duplicates of built-in file tools, `analyze_calls`, which cannot resolve C# symbols) are permission-denied in `.claude/settings.json`; do not go looking for them. **Every tool takes `rootFolder` — always pass the repo root.**

- **Inspect:** `lint_files` / `get_file_problems` (dead code, impure-struct-copy, UDR domain-reload hits `dotnet build` cannot report) · `get_project_problems` (solution-wide; build first).
- **Refactor:** `rename_refactoring` (incl. `nameof` + `<see cref>`; ALWAYS `preview: true` first) · `safe_delete` (`preview: true` is the dead-code check; applied, it can report success without writing — delete by hand, see `refactor-safely`) · `extract_method` / `extract_interface` / `extract_base_class` / `change_api_signature` / `move_type_to_namespace` / `reorganize_namespaces`.
- **Build & format:** `build_solution_start` + `build_solution_state` (runtime + editor in one shot; poll with the `sessionId`) · `reformat_file` · `post_edit_quality_check` (hook-oriented; prefer `reformat_file` + `lint_files`).
- **Navigate:** `get_all_open_file_paths` / `open_file_in_editor`.

**Rules:**

- Requires Rider running with the solution open. If calls fail, ask the user to open Rider and run `/mcp`; otherwise fall back to the file-based workflow and say so.
- Rider refactorings do NOT handle Unity-side concerns (`.meta` sibling renames, serialized-key renames, prefab/scene GUID references): the `refactor-safely` and `unity-file-ops` guardrails still apply.
- A Rider build is MSBuild against Unity-generated `.csproj` files — the "new `.cs` file not yet in the project" gotcha applies exactly as to `dotnet build`.
