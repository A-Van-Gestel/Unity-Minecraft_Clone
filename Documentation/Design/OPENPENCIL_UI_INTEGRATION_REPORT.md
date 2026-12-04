# OpenPencil UI Workflow & Integration Report

**Version:** 1.0  
**Date:** 2026-12-04  
**Status:** Open backlog.  
**Target:** Unity 6.6 (Mono for dev; IL2CPP for production)

> Records the OpenPencil CLI workflow used to recreate every runtime UI screen 1-to-1 in
> [`../UI/VoxelEngine_UI.fig`](../UI/VoxelEngine_UI.fig), the gotchas it surfaced for the global
> `open-pencil` skill, and a ranked backlog of deeper project integrations (`OP-1`–`OP-7`) that
> make a **design-first** UI workflow cheap: every UI change gets a design pass in a `.fig` before
> any code changes, because iterating on a mockup costs less than iterating on prefabs and code.

**Audited:** 2026-12-04, at commit `ce0da832` (branch `main`).
Findings are from executing `@open-pencil/cli` `v0.17.0` against the live OpenPencil app,
capturing `1920x1080` Play-Mode screens via `unity command capture game_view`, and inspecting
`MainMenu.unity`, `World.unity`, `Assets/Prefabs/UI/`, `Assets/Resources/Data/MusicMetadataLibrary.asset`,
`Assets/Scripts/SaveSystem.cs` and `Assets/Scripts/UI/`.

**Relationship to other documents:**

- [`../Architecture/UI_BLUR_BACKDROP_SYSTEM.md`](../Architecture/UI_BLUR_BACKDROP_SYSTEM.md) — defines the four `UIBandId` compositing bands (`Hud`, `Menus`, `Modals`, `Notifications`) and `UIBlur.mat` darkening frost modeled in OpenPencil.
- [`../Architecture/RUNTIME_UI_FACTORY.md`](../Architecture/RUNTIME_UI_FACTORY.md) — owns code-built UI (`ConsoleUI`, `ToastManager`, `BenchmarkUIBuilder`) and per-screen color palettes.
- [`../Architecture/DATA_DRIVEN_SETTINGS_UI.md`](../Architecture/DATA_DRIVEN_SETTINGS_UI.md) — explains `[SettingField]` / `[SettingAction]` generation for the 9-tab `SettingsMenu`.

**Source-of-truth policy:** the `.fig` files under `Documentation/UI/` are the only committed UI
design artifacts. Rendered exports (PNG/SVG/PDF) are produced on demand into a scratch or
`Assets/AgentCaptures~/` folder and never committed: a committed export goes stale the first
time the `.fig` changes, and every refresh adds its full size to the git history.

---

## Legend

| Field       | Values                                                                                                                                          |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Effort**  | 🟢 Low (hours, localized) · 🟡 Medium (days, several files) · 🔴 High (architectural, cross-system)                                             |
| **Risk**    | 🟢 Low (isolated, easy to verify) · 🟡 Medium (touches shared state or visual output) · 🔴 High (touches pipeline invariants or semantics)      |
| **Benefit** | 🟢 Core — high value or unlocks other planned work · 🟡 Situational / polish · ⚪ Minor                                                         |
| **Seed**    | ✅ Safe — cannot change generated terrain for a given seed · ⚠️ Terrain-affecting                                                               |
| **Save**    | ✅ Safe — no on-disk format change · ⚠️ Format — requires a save-format version bump + AOT migration step (see `serialization-migration` skill) |

---

## 1. OpenPencil Usage & Verified Workflow

All runtime screens were authored at `1920x1080` using the `Monocraft` (`Regular`) font across
three pages in [`../UI/VoxelEngine_UI.fig`](../UI/VoxelEngine_UI.fig): `Design System & Components`,
`Main Menu & Flows` (6 screens), and `In-Game HUD & Overlays` (6 screens).

### 1.1 CLI Workflow Used

| Step | Command / Pattern                                                                                    | Purpose                                                               |
|------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| 1    | `openpencil documents list` / `openpencil documents new --path ...`                                  | Attach to or create a tab in the running OpenPencil app               |
| 2    | `openpencil eval --document-id <id> --stdin --json`                                                  | Build/update frames, `BACKGROUND_BLUR` effects, and `Monocraft` nodes |
| 3    | `unity command capture game_view --width 1920 --height 1080 --output-path Assets/AgentCaptures~/...` | Capture live Play-Mode screens for 1-to-1 comparison                  |
| 4    | `openpencil eval` layout/z-order audit + `openpencil tool call analyze_overlaps`                     | Verify zero text clipping, button centering, and band stacking        |
| 5    | `openpencil lint --rule color-contrast` / `openpencil fonts` / `openpencil info`                     | Validate node counts, contrast, and font usage                        |
| 6    | `openpencil export --document-id <id> --page "<name>" -s 0.4 -o <path>`                              | Render pages for visual comparison against the captures (not kept)    |
| 7    | `openpencil documents save --document-id <id>`                                                       | Persist changes from the live app tab to `.fig`                       |

### 1.2 Operational Gotchas Observed

1. **Home-tab failure on `eval`:** Running `openpencil eval` while OpenPencil is on the Home tab
   exits `1` (`The selected tab is Home, not a document`). Workflows must run `documents list` and
   `new` / `open` before evaluating scripts.
2. **No auto-mkdir on `export`:** `openpencil export -o <dir>/<file>.png` fails with `ENOENT` if
   `<dir>` does not already exist.
3. **Default `clipsContent = true` on new frames:** Placing axis labels or legends outside a chart
   frame (`PerfGraph`, `GCMemoryGraph`) silently clips them unless `clipsContent = false` is set.
4. **Frosted glass requires explicit `BACKGROUND_BLUR`:** Semi-transparent `SOLID` fills alone
   render flat tinted layers. Replicating `UIBlur.mat` (`_MultiplyColor` `0.415`) requires
   `effects: [{ type: "BACKGROUND_BLUR", visible: true, radius: 14..22, blurType: "NORMAL" }]`
   plus strict band layer ordering (`WorldViewport` -> `Toolbar` -> `UIBlur_Overlay` -> `Menus`).
5. **Measured multi-line text centering:** Fixed `y` offsets clip multi-line buttons (e.g.,
   `Save & Quit to\nMain Menu` in `60px` buttons). Setting `textAutoResize = "HEIGHT"` first and
   positioning at `Math.round((btn.height - text.height) / 2)` keeps every label centered.
6. **Dropdown chevron vs centered text boxes:** Giving centered dropdown captions the full frame
   width overlaps right-aligned `"v"` chevrons in `analyze_overlaps`; constraining captions to
   `width - 64` at `x = 32` prevents bounding-box collisions.
7. **Headless vs in-app font resolution:** `figma.listAvailableFontsAsync()` inside the running
   app resolves `Monocraft Regular`, whereas standalone `openpencil fonts` reported
   `status: substituted (substitute: Inter)` against the saved `.fig`.

Gotchas 5 and 6 are symptoms of absolute positioning: an auto-layout frame (`justify`/`items`
centered, `w="fill"` captions beside a fixed-width chevron) centers and separates them without
measurement. Mockups meant to track the real UI should prefer auto layout, which also mirrors
uGUI's `LayoutGroup` components.

---

## 2. Global OpenPencil Skill Improvements

The global skill lives at `%USERPROFILE%\.claude\skills\open-pencil\` (`SKILL.md` +
`references/cli.md`, `scripting.md`, `design-authoring.md`, `mcp-setup.md`). It is the upstream
skill from [`open-pencil/open-pencil`](https://github.com/open-pencil/open-pencil) (MIT, its own
`LICENSE.txt`). Its update path, `npx skills add open-pencil/open-pencil -g -a claude-code`,
replaces the whole folder (verified with `skills` 1.10.1: an extra reference file was deleted and
an edited `SKILL.md` reverted). The rules below therefore live in a sibling user-owned skill,
`%USERPROFILE%\.claude\skills\open-pencil-field-notes\`, which the same update leaves untouched.

| Area                 | Recommended rule                                                                                                                             | Upstream coverage                                                                    |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| **Session guard**    | CLI `eval`: run `documents list` first; on Home or empty, `open` / `new --path`, then pass `--document-id` explicitly.                       | MCP path only (`SKILL.md` workflow step 1); nothing for CLI `eval`                   |
| **Export safety**    | Create the output directory before `export`; prefer `--node <id>` when verifying one screen.                                                 | `--node` yes (`SKILL.md` working rules); mkdir no                                    |
| **Layout first**     | Center and separate with auto layout (`justify`/`items`, `w="fill"`), not measured `x`/`y`; reserve absolute positions for overlays.         | Partial: `design-authoring.md` prefers Hug / `w="fill"` / `textAutoResize="height"`  |
| **Auto-audit**       | A reusable `eval` snippet: `TEXT` bounds vs `clipsContent`, text covered by a sibling, ignoring full-screen backdrops in `analyze_overlaps`. | No                                                                                   |
| **Glass & charts**   | `BACKGROUND_BLUR` effect syntax for frosted surfaces; `clipsContent = false` for labels outside a frame.                                     | No (`export_svg` warns that SVG drops glass)                                         |
| **Font policy**      | Check fonts in the mode that renders: `getFontStatus()` in the app, `openpencil fonts` headless; they resolve differently.                   | Partial: `scripting.md` `getFontStatus()`, `design-authoring.md` "verify fonts load" |
| **Token discipline** | Bind document variables (`create_collection` / `create_variable` / `bind_variable`) before bulk component generation.                        | API documented (`scripting.md` variables); no ordering rule                          |

---

## 3. Direct VoxelEngine Project Integration Improvements

### Master Summary Table

| ID   | Finding                                                      | Effort | Risk | Benefit | Seed | Save |
|------|--------------------------------------------------------------|:------:|:----:|:-------:|:----:|:----:|
| OP-6 | Design-first UI rule + `.fig` seam in the `game-ui` skill    |   🟢   |  🟢  |   🟢    |  ✅  |  ✅  |
| OP-1 | Unity Play-Mode capture vs OpenPencil visual diff            |   🟡   |  🟢  |   🟢    |  ✅  |  ✅  |
| OP-4 | Live `RectTransform` / `UIBandId` exporter script            |   🟡   |  🟢  |   🟢    |  ✅  |  ✅  |
| OP-2 | Shared color tokens (`RuntimeUIFactory` / `ToastStyles`)     |   🟢   |  🟡  |   🟡    |  ✅  |  ✅  |
| OP-3 | `SettingsUIGenerator` JSON manifest for Settings mockup      |   🟢   |  🟢  |   🟡    |  ✅  |  ✅  |
| OP-7 | Editor-tool designs in their own `.fig` + `editor-tool` seam |   🟡   |  🟢  |   🟡    |  ✅  |  ✅  |
| OP-5 | Headless `Monocraft.ttc` font config for CLI exports         |   🟢   |  🟢  |   🟡    |  ✅  |  ✅  |

### Item Details

- **`OP-6` — Design-First Rule in `game-ui`:** Add a step before construction in
  `.agents/skills/game-ui/SKILL.md`: a new or changed screen is first designed (or updated) in
  [`../UI/VoxelEngine_UI.fig`](../UI/VoxelEngine_UI.fig) and agreed with the user, then built; a
  shipped UI change that skipped the pass updates the `.fig` in the same commit. This is the policy
  the rest of the backlog serves, so it ranks first.
- **`OP-1` — Automated Capture Comparison (`Tools/Python/`):** Add a helper script that drives
  `unity command capture game_view` for key screens (`MainMenu`, `Settings`, `PauseMenu`,
  `ConsoleUI`, `DebugScreen`) and `openpencil export --node` for matching frames in
  [`../UI/VoxelEngine_UI.fig`](../UI/VoxelEngine_UI.fig), outputting side-by-side contact sheets or
  structural diff reports when UI prefabs or `RuntimeUIFactory` change. It is what keeps the `.fig`
  from drifting once code changes land.
- **`OP-4` — Live Layout Exporter (`Tools/UnityCli/`):** Add a read-only `script run` helper that
  serializes active `RectTransform` rects, `TMP_Text` strings/sizes, and `UIBandId` assignments
  from `MainMenu` and `World`, eliminating manual YAML inspection when updating mockups.
- **`OP-2` — Design Token Alignment:** Export OpenPencil color variables (`openpencil tokens`) for
  `UIBlur` tint (`0.415`), `ConsoleTextFormatter` severities (`#E8E8E8`, `#FFC24B`, `#FF6060`,
  `#8A8A8A`), and `Button.prefab` states. Under design-first the `.fig` is upstream of the code
  palettes, so a token export is the handoff point rather than a second copy.
- **`OP-3` — `[SettingField]` Manifest Export:** Emit a lightweight JSON dump of `SettingsTab`
  groups, `[SubHeader]` labels, and control types (`Dropdown`, `Slider`, `Toggle`, `Button`) from
  `SettingsUIGenerator`. The settings screen is generated from attributes, not designed per field,
  so this keeps OpenPencil's `05 Settings Menu` synchronized when new settings are added.
- **`OP-7` — Editor-Tool Designs:** Give the custom editor tools (`BlockEditor`, the world tools,
  validation windows) their own file, e.g. `Documentation/UI/VoxelEngine_EditorTools.fig`, built
  from an IMGUI-styled component page, and add the matching design-first seam to
  `.agents/skills/editor-tool/SKILL.md`.
- **`OP-5` — Headless `Monocraft` Font Resolution:** Document or configure `@open-pencil/cli`
  headless export to resolve `Assets/Fonts/Monocraft/Monocraft.ttc` directly so editor-free
  renders never substitute `Inter`.

---

## Document History

* **v1.0** - Initial OpenPencil workflow, global skill gaps, and project integration backlog report

---

**Last Updated:** 2026-12-04  
**Next Review:** When `OP-6` lands, when `OP-1` or `OP-4` begins, or when the global `open-pencil` addendum is written
