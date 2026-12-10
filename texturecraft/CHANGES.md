# TextureCraft — round 2026-12-10 changes (skills v2.2.0)

## 2026-12-10 — v0.6.1 → v0.7.3 (three-minor jump)

Re-pinned: v0.6.1 (`34a196190fe2daa2f43017a0f32b254cca4836f2`) → **v0.7.3**
(`ba453860ff28cca2a571b95cebbe19753a8713e5`, published 2026-12-10; installed bundle and bundled CLI
both report 0.7.3/`ba45386`). Every count was re-measured from code and cross-checked with the bundled
CLI — nothing carried over from the previous skill.

### Corrected / re-measured

- Engine registry **177 → 251** ids (+74, none removed). The previous skill's 177 was right for
  v0.6.1; the live `commands --json` list and the source extractor both say 251 now.
- Menu parity **59/59 → 63/64 live**. The one missing item is File › More Save Options › Save and
  Reduce File Size (`ui.saveReduced`), an engine-gap; the previous skill's 59/59 was correct for
  v0.6.1.
- Control methods **15 → 16** documented (`ui.reset` added) **+ `agent.folders`** in agent scope.
  `ui.inspect` also gained `titleBar` and `shaderCompile`.
- MCP **22 → 23** tools: `agent_folders` added. Plain `mcp` now follows the open window via
  `agent-connection.json` and a challenge handshake; `--headless` needs both roots; `--when-closed`
  is new; `--bridge` is **deprecated**.
- CLI stays at **10 subcommands** but moved from a hand-rolled parser to clap, gained `--in-place`
  and `--json`, gained global preference flags (`--no-prefs`, `--data-folder`, `--threads`,
  `--reserved-cores`, `--ram-percent`, `--open-limit-gib`, `--cache-budget-mib`, `--undo-steps`,
  `--gpu-raytracing`), and `--version` now prints `texturecraft-cli <ver> (<sha> <date>)`.
- Channels **21 → 72**: 21 shaded, 19 stored/exported material channels, and User0–User31
  (`Channel::ALL` / `SHADED_COUNT`).
- Generator kinds **7 → 16**; procedurals **23 → 43**; library filters **31 → 47**; export presets
  **10 → 17**; texture formats **8 → 11** (JNG, PGM, PSD); UI languages **10 → 11** (Russian);
  brush presets **18 → 17**; project `format_version` **2 → 4**.
- Everything else re-measured and unchanged at v0.7.3: serve 17 methods, 24 smart masks, 72
  procedural + 21 smart materials, 6 environments, 67 brush alphas (31 shapes + 36 glyphs), 32 blend
  modes, 10 baked maps, 12 mesh import / 5 mesh export formats, 9 built-in meshes.

### New capabilities documented from the diff

- **Automation rework:** open-window agent link (challenge handshake, settings-folder discovery,
  agent-folder confinement, no prefs/library writes, unsaved-project protection), `agent_folders`,
  `ui.reset`, `--when-closed`, deprecated bridge.
- **Bake:** auto-rebake returned (`bake.autoRebake`, app-side only), `bake.log`, out-of-date map
  tracking, `bake.sync` / `bake.copy`, automatic fitted cages, tangent-space bent normals.
- **Channels and library:** 72 channels with add/remove/format commands; expanded generator catalog;
  43 procedurals; 47 filters; 17 export presets; JNG/PGM/PSD export; user brush presets.
- **Layers:** solo layer, pick-under-cursor, multi-row selection, flatten folder/all instances, mask
  copy/paste/export, bitmap and height-combination masks, effect blending copy/paste, fill material.
- **Files and interchange:** `file.changeMesh`, project templates, rebuilt/ persisted UVs, resource
  updater (`resource.status`/`update`/`relink`/`export`/`rename`), PBR folder/ZIP import, companion
  USD asset and OpenPBR MaterialX export.
- **Viewport/UI:** free vs constrained rotation, fixed views, next/previous camera, frame selection,
  GPU cache readout, seam-padded GPU compositing, pen pressure on macOS/Linux through craft-tablet.

### Method

- `git diff --shortstat v0.6.1 HEAD`: **1,894 files changed, +291,325/−25,853** (shallow clone holds
  both trees but not the intermediate tags, so the range is measured as one).
- Id and count sets were extracted from code at both tags with one extractor per set: `cmd!`/`query!`
  ids, `FILTERS` `def(` rows, `SMART_MASKS`, `m(`/`sm(` materials, `ProceduralKind::ALL`,
  `GeneratorKind::ALL`, `ENVIRONMENTS`, alpha shapes + glyphs, `PRESETS`, `Channel::ALL`/
  `SHADED_COUNT`, `BlendMode` variants, `BakedMap::ALL`, `#[tool(` entries, `METHODS`, `Command`
  variants, `builtin_presets`, `FileFormat::ALL`, `MESH_EXTENSIONS`, `MESH_EXPORT_FORMATS`,
  `BUILTINS`, `LANGUAGES`, `FORMAT_VERSION`; never README/ROADMAP numbers.
- Live cross-checks with the bundled CLI: `commands --json` (251), MCP `tools/list` (23), serve
  `methods` (17), `--help` (10), `--version` (0.7.3/ba45386).
- Every repo-relative path cited in `SKILL.md` and `references/automation-surfaces.md` was re-resolved
  against this checkout; all v0.6.1 citations still exist unless replaced, and new citations were
  checked file by file.
- Installed bundle inspected read-only: `Info.plist` (0.7.3), `Contents/MacOS` (both `TextureCraft`
  and `texturecraft-cli`), `--version`/`--help` and headless CLI only. The GUI was never launched; no
  build and no test run happened in the checkout.

### Unchanged operational cautions

- Always trust `texturecraft-cli commands` / `session.inspect` over any static number.
- `textureSet.meshMap.import` remains desktop-only and refused through `command_run`.
- The live bake preview remains app/control-channel only; headless bakes show nothing and never
  auto-rebake.
- Opening is bounded by `prefs.project_open_limit_gib` (8 GiB default); saving uses the
  cores/RAM budget.
- Imported maps are verified through `assigned`/`unmatched`; a silent export is still not trusted.

## Older history

- **2026-11-28b — description trim.** Frontmatter descriptions were tightened below the 1,024-char
  parser cap; compiler detail moved into the body.
- **2026-11-15b — CLI install.** The launcher installed the app without a CLI, so the skill carried a
  download/checksum/install recipe for `texturecraft-cli-0.6.1-macos-universal.zip`. At v0.7.3 the
  bundle ships the CLI, so that recipe is replaced by a bundle-path link plus the standalone zip as a
  fallback.
- **v0.6.1 round.** Live bake preview, bake-setup visualization, curvature defaults/detail sizes,
  batch mesh-map import, symmetry plane, path/polygon-fill/2D painting, mask-value swap, filter swap,
  ID-colour picking, async thumbnails, UI-state storage, project open/save budgets.
