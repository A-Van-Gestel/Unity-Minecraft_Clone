---
name: unity-cli
description: Driving the running Unity Editor with the unity CLI: commands, detached jobs, captures, play-mode rules.
trigger: always_on
---

# Live Unity Editor: the Unity CLI

The running Editor is driven from the shell with the **Unity CLI** (`unity`), which talks to the `com.unity.pipeline` package: running C# in the Editor, runtime state, `[SerializeField]` values on scene objects, compiling, the console, menu items, captures and profiler data. `.claude/settings.json` sets `UNITY_PROJECT_PATH`; from anywhere but the repo root, pass `--project-path`. Recipes, argument shapes and the full gotcha list: the `unity-editor` skill.

**Commands:** `unity recompile --format json` (compile, see Execution Protocol) · `unity command script eval "<C#>" --result-only` · `script run --file <path> --entry <Type.Method> --args '[...]'` (in-memory, no reload; profiler: `Tools/UnityCli/Profiler/ProfilerQueries.cs`) · `console get --level error --tail 20` · `editor invoke_menu --path "<menu path>"` · `editor status` · `scene get_hierarchy` / `gameobject find` / `component get_fields` · `asset find` / `package list` · `capture scene_view` / `capture game_view` · `editor.playmode start` / `editor.playmode pause` / `editor.playmode stop`. Any command's schema: `unity command --query <term> --detail full --format json` — look parameters up rather than guessing.

**Rules:**

- **Long operations run detached, every wait bounded:** `--detach`, then `unity job wait <id> --timeout 90`; exit `6` ("The job keeps running") → run it again as a separate call. `Validate All` (≈ 3.5 min) is the standard case.
- **A call during a domain reload waits for it** within its `--timeout` (exit `6` `EDITOR_NOT_READY` if the server is not back in time) — retry once `ready`; not a hang.
- **`unity recompile` waits out the reload's own `400`/`503` replies**; one that still surfaces → retry after a few seconds.
- **Captures go to `Assets/AgentCaptures~/` only** (gitignored, never imported); any other `Assets/` folder gets a `.meta`.
- **Play/Pause/Stop affect the user's Editor** — always confirm first.
- `AssetDatabase.ImportAsset(..., ForceUpdate)` bumps **mtime without recompiling**, so the validation runner's STALE-CODE warning fires falsely; confirm with `Type.GetType("Ns.Type, Assembly-CSharp")`.
