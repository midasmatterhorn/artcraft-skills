# 2026-12-10 — v0.25.2 -> v0.25.3

New pin: **v0.25.3** (`c390b247d77ec5ee50ac5e2bde6acb41c7fa8b9d`, 2026-12-07). Previous pin: v0.25.2
(`b8e28a9f71e78638233896dab6fd709b423c83e5`). Delta: **1,382 files changed, +234,190 / -14,594**
(`git diff --shortstat v0.25.2 v0.25.3`). A patch number over a large feature release; the GitHub release
body aggregates changes since v0.21.0, so it is not a per-release inventory. Installed bundle checked:
`0.25.3`, `ai.storyteller.vectorcraft`, binary prints `vectorcraft 0.25.3`, and **the bundle now ships
`Contents/MacOS/vectorcraft-cli`** (`vectorcraft-cli 0.25.3`).

## Headline counts — every value re-measured

| Surface | v0.25.2 | v0.25.3 |
|---|---:|---:|
| Engine command ids | 1,081 | **1,116** (+35) |
| UI commands (app / MCP catalogue) | 538 / 538 | **548 / 548** (+10) |
| MCP tools | 33 | **34** (+`agent_folders`) |
| MCP prompts / resources | 8 / 4 + 4 | **8 / 4 + 4** |
| Control methods (canonical / accepted) | 34 / 35 | **35 / 36** (+`agent.folders`) |
| CLI subcommands | 8 | **8** (flags changed) |
| Browser API calls | 11 | **11** |
| Open / place extensions | 57 / 61 | **62 / 66** (+`.dwg/.dws/.dwt/.cgm/.jpe`) |
| Format catalogue (read / write) | 35 (33 / 22) | **38 (36 / 24)** (+CGM, +DWT, +DWG; PICT now writable) |
| Save formats | 7 | **7** |
| Photoshop-style filters | 57 | **57** |
| Effect catalogue | 134 | **134** (same ids) |
| Tools | 111 | **111** |
| Panels | 54 | **56** (+Concept to Vector, Swatch Strip) |
| Interface languages | 29 | **31** (+Arabic, +Persian) |
| Native file version / document model | 4 / 3 | **4 / 3** |

Measured by set-diffing definitions, then cross-checked with the installed CLI: `vectorcraft-cli commands`
1,686 entries (540 UI, 1,146 non-UI), `document.formats` 38 (36/24), `effect.list` 134.

## What changed (verified against code)

- **AGENTS-IMPACT — agent connection model.** Plain `vectorcraft-cli mcp` finds the open window through
  `agent-connection.json` + `agent-control.token` in the settings folder and authenticates with
  `auth.challenge`; no port or token in client config. `--when-closed launch|headless|error` is new;
  `--connect` is deprecated. `agent_folders` (MCP) / `agent.folders` (control) report the confined folders.
  Explicit `--control` keeps its 64-hex token requirement.
- **DWG read/write (new).** `.dwg`/`.dws` read and `.dwt` templates open through a child-process DXF
  conversion; export writes DWG 2000–2018. Absent on web and FreeBSD aarch64 (`crates/cad/src/dwg.rs`).
- **CGM read (new)** and **PICT write (new)** (`crates/metafile/src/pict.rs`; `formats.rs`).
- **Cutting (new).** `cut.machines/preview/dryRun/export`, Cut… and Dry Run UI; 21 machines, HP-GL/GP-GL/
  Silhouette; no device I/O (`crates/cut/`, `crates/engine/src/cmd/cutjob.rs`).
- **Concept to Vector (new).** Offline Image Trace provider, five styles; no prompt, raster output, network
  or model (`crates/engine/src/concept_vector.rs`, `crates/engine/src/cmd/conceptvector.rs`).
- **3D base material.** Live 3D effects take `material {roughness, metallic}` with a glTF metallic-roughness
  BRDF; still no Substance/material library or ray tracing (`crates/three-d/src/material.rs`).
- **Scripting.** Layers, artboards, groups, compound paths, images, tracing, save/open and ScriptUI palettes
  now work; gradient stops and `#engine` remain missing (`crates/engine/src/script/`).
- **Plug-in panels.** New `panel` kind with events and allowlisted commands; API levels 1–4
  (`crates/plugins/src/{panel,events}.rs`).
- **New commands/UI.** 35 engine ids including `object.stepAndRepeat`, `addon.arrange.*`,
  `addon.cleanup.releaseAll`, `addon.color.randomFill/screenMarks`, `proof.*` language packs,
  `script.palettes`, `plugin.panelEvent`, `links.marked`, `document.setSaved`; 10 net UI rows including
  `prefs.agents`, `ui.cutDialog`, `ui.conceptVector*`, `view.curvatureComb`, `window.pluginPanel`.
- **CLI packaging.** `packaging/macos/package.sh` copies and signs the CLI into the app bundle; the separate
  `vectorcraft-cli-0.25.3-macos-universal.zip` remains a fallback.

# 2026-12-03c — v0.25.1 -> v0.25.2

New pin: **v0.25.2** (`b8e28a9f71e78638233896dab6fd709b423c83e5`, 2026-12-03). Previous pin: v0.25.1
(`89be1ce0f3f7a5c8bda5c024457295dd5c496261`). Delta: **129 files changed, +3,451 / -542**
(`git diff --shortstat v0.25.1..HEAD`). This is a **bug-fix release**: no new automation surface, no
removed one. Installed bundle checked: `0.25.2`, `ai.storyteller.vectorcraft`, binary prints
`vectorcraft 0.25.2`, no CLI in the bundle; a launcher elsewhere may still be on 0.25.1.

## Headline counts — all unchanged, each re-measured

| Surface | v0.25.1 | v0.25.2 |
|---|---:|---:|
| Engine command ids | 1,081 | **1,081** |
| UI commands (app / MCP catalogue) | 538 / 538 | **538 / 538** |
| MCP tools | 33 | **33** |
| MCP prompts / resources | 8 / 4 + 4 | **8 / 4 + 4** |
| Control methods (canonical / accepted) | 34 / 35 | **34 / 35** |
| CLI subcommands | 8 | **8** |
| Browser API calls | 11 | **11** |
| Open / place extensions | 57 / 61 | **57 / 61** |
| Format catalogue (read / write) | 35 (33 / 22) | **35 (33 / 22)** |
| Save formats | 7 | **7** |
| Photoshop-style filters | 57 | **57** |
| Effect catalogue | 134 | **134** |
| Tools | 111 | **111** |
| Panels | 54 | **54** |
| Interface languages | 29 | **29** |
| Native file version / document model | 4 / 3 | **4 / 3** |

Measured by set-diffing definitions, not by reading the notes: the diff over `crates/engine/src` has no
added or removed `cmd!` line; `ui_commands.rs`, `crates/tools/src`, `crates/effects/src`,
`crates/mcp/src`, `crates/ui-egui/src/state.rs` and `crates/engine/src/cmd/fileio/formats.rs` show no
definition change; `apps/vectorcraft-cli/src/main.rs` and `apps/vectorcraft-web/src/api.rs` are untouched.

## What changed (verified against code)

- **Layered TIFF import (new).** A TIFF carrying Photoshop layer data now opens with the layer's straight
  alpha recovered when the stored RGB composite is exactly that layer over white. `decode_tiff_with_photoshop_layers`
  (`crates/doc/src/decode.rs`), `psdread::tiff_layer_transparency` (`crates/engine/src/cmd/fileio/psdread.rs`)
  and the TIFF branch of `crates/engine/src/cmd/fileio/load.rs`. It recovers **one** plain normal-blend layer;
  a multi-layer TIFF still opens flattened. TIFF is already in `OPEN_EXTS`/`PLACE_EXTS`, so the extension
  lists did not move.
- **PDF / `.ai` import.** Opening a PDF-compatible `.ai`, or a PDF saved with editing data, now defaults
  `cropTo` to its **trim boxes** when the caller gives none (`document.open` param doc in
  `crates/engine/src/cmd/fileio/commands.rs`). A text variable named by a story (`AI11_StoryUID`) binds its
  type, and a text variable inside a live envelope stays bound after import and `.ai` save
  (`crates/eps/src/import/ai/`, `crates/eps/src/ai_editing/writer/variables.rs`); joined meshes and large
  embedded editing data were repaired (`crates/eps/src/import/native/build.rs`, `crates/eps/src/ai_editing/writer.rs`).
- **`.ai` export.** Dashed strokes are written as a line-style dash list instead of only as outlines:
  `ai_ops::plain_stroke`/`dash_fits`/`dash_pattern` feed `crates/eps/src/ai_editing/writer/paints.rs`
  (`crates/eps/src/ai_ops.rs`).
- **PDF export image limits.** Images over 2^27 px (134 million) or a 65,535-px edge are scaled down with a
  warning naming both sizes, or left out with a size warning, instead of only the generic "couldn't be decoded" warning
  (`crates/pdf/src/images.rs`, `crates/pdf/src/export/images.rs`).
- **Path complexity guards.** Shape Builder, Divide and Live Paint Make/Merge/Gap Options stop with an error
  and change nothing when the sweep would take more than 65,536 input segments, cut more than 131,072
  pieces, or exceed the work budget (`crates/pathops/src/planar/{map,live_paint,shape_builder}.rs`,
  `crates/pathops/src/budget.rs`).
- **Canvas and panels.** Zoom anchors under the pointer even off the document; Ctrl+wheel sideways is a
  preference; wheel zoom eases with Animated Zoom; **⌘0 now runs Fit Artboard in Window**
  (`crates/ui-egui/src/app/view.rs`, `crates/ui-egui/src/menus/model.rs`). Flicker during Open/Save, panel
  scrolling, floating panels, Tools after Home and native-Wayland docking were repaired.
- **FreeBSD:** no aarch64 build in v0.25.2; x86_64 and all other platforms ship.
- **Dependencies:** craft-libs rev `149eb2fab…` -> **`052344f6f86bbcbf44d97259a5720bf7049b2637`**; the
  storied egui fork `14c39fed…` -> `8358d9ab…`.

## Control channel — re-verified, unchanged

Authentication remains mandatory: a 64-hex token from `--control-token`, `--control-token-file`,
`VECTORCRAFT_CONTROL_TOKEN`/`_FILE`, or generated and printed to stderr. Verified at the new
craft-libs rev: the token file must be **owner-only** — the app creates a missing one at mode `0600` and
**refuses** an existing one readable by group or others, with a `chmod 600` hint. The handshake is
`{"method":"auth","params":{"token":"…"}}` or `auth.challenge {clientNonce}` -> `{serverNonce, serverProof}`
-> `auth {proof}` (HMAC-SHA256, token never sent). Transport at that rev: 1 MiB request lines, 16
connections, 10 s to authenticate, 30 s read/write timeout (`crates/automation/src/security.rs`).

## CLI

The launcher still installs only `VectorCraft.app`, which ships no CLI. The 0.25.2 asset is
`vectorcraft-cli-0.25.2-macos-universal.zip` — 157,830,782 bytes (150.5 MB), SHA-256
`8961ff1b74fe508cd115a860e48d1697167eeb8e3b8e66e477c37d09837a5607`. `SKILL.md` › Getting the CLI carries
the updated install recipe; its eight subcommands are unchanged.

## Docs

Fixed in this release: `docs/control-protocol.md` and `docs/mcp.md` now document the control token and the
live-session setup; `docs/effects-parity.md`'s 3D summary row now reads 4 (+3 Classic). Still drifting:
`README.md` lists scripting as missing; `docs/file-format-parity.md` says "formats opened or placed 34"
against 57/61; `docs/control-protocol.md` omits `ui.find`/`ui.type`/`ui.release`/`ui.ime`/`ui.capsLock` and
still quotes a 4 MiB line and a 5-minute idle wait that the pinned transport constants (1 MiB / 30 s) do not
show.

## Known gaps in this round

- The control handshake and transport were read at the pinned craft-libs rev (public mirror), not exercised
  against a running server; the app was never launched.
- Layered-TIFF recovery is documented from its guards and tests, not run against a real multi-layer TIFF.
- Older drawing/paint/type prose was path-checked and carried forward, not re-derived.
- Release-asset size/SHA-256 come from the orchestrator's probe; the bundle checks ran locally.

# 2026-12-03 — v0.24.1 -> v0.25.1

New pin: **v0.25.1** (`89be1ce0f3f7a5c8bda5c024457295dd5c496261`, 2026-11-30). Previous pin: v0.24.1
(`f4922aa7ac99a4f6d56fc68a83a44945207ec610`). Delta: **2,676 files changed, +929,798 / -213,520**
(`git diff --shortstat v0.24.1..HEAD`). Installed bundle verified: `0.25.1`, `ai.storyteller.vectorcraft`,
binary prints `vectorcraft 0.25.1`, no CLI in the bundle.

## New and changed automation surfaces

- **Control-channel authentication (new, breaking for unauthenticated clients).** Every control connection
  now authenticates first, with `{"method":"auth","params":{"token":"<64 hex>"}}` or the HMAC-SHA256
  `auth.challenge` handshake; no method is answered before it. The app takes `--control-token <64hex>` /
  `--control-token-file <file>` (or `VECTORCRAFT_CONTROL_TOKEN` / `_FILE`); neither supplied means a token
  is generated and printed to stderr, and a missing token file is created `0600`. `--control 0` picks a
  free port. The MCP client reads the same token from the environment/file, so live bridging needs it.
  Evidence: `apps/vectorcraft/src/{main,automation_args}.rs`, `crates/mcp/src/backend.rs`, craft-libs rev
  `149eb2fab` `crates/automation/src/{args,security}.rs`. Docs still say "no authentication" (drift).
- **Control methods 29 -> 34 canonical (30 -> 35 accepted strings):** `ui.find` (find a control by
  accessible name/role/within/index and return its rect/state/value), `ui.type`, `ui.release`, `ui.ime`,
  `ui.capsLock`. `ui.inspect`/`ui.find` now read the window's accessibility tree.
- **CLI subcommands 7 -> 8:** `thumbnail [--size N] IN OUT` writes a PNG preview of the first artboard for
  Linux file managers and the Windows Explorer handler (`apps/vectorcraft-cli/src/main.rs`,
  `apps/vectorcraft-thumbnail-handler/`). `mcp --connect` now requires a control token.
- **Engine commands 955 -> 1,081 (+126, zero removed)** and **UI commands 453 -> 538 (+85)**. Named
  additions by family: `script.grants`, `script.grants.revoke`, `script.startup.run`; `document.preflight`,
  `document.psdInfo`, `document.exportForWeb.saveColorTable`; `file.info.*`, `file.newProfiles*`;
  `addon.cutting.{banner,nest,bridges,weed}`, `addon.packaging.{check,fold,roles,setFoldAngle,setRole,setRoleSwatch}`,
  `addon.pathtools.*` (bounding/inscribed/tangent circles, bounding rectangle, bridge, commonTangents, trim),
  `addon.units.convert`/`selectionSize`, `addon.image.removeBackground`/`colorMask`/`applyColorMask`/`removeColorMask`;
  `threeD.mapArt`, `threeD.mapGraphic`, `threeD.addGraphic`, `threeD.bevels.*`; `type.retype`, `type.retypeFonts`,
  `type.kinsokuSets.*`, `type.dynamicTextPreset`, `type.pathCenter.*`; `object.tags`, `object.tag.*`,
  `artboard.align/distribute/distributeSpacing`, `select.byNote`, `select.similar`, `variable.import`,
  `variable.setBinding`, `variable.sort`, `webExport.optimizeToFileSize`, `color.parse/format/contrast/used`,
  `stroke.arrowheads.*`, `symbol.setDensity`, `imageTrace.presets.*`, `view.proofSetup.*`, and more.
- **MCP unchanged:** 33 tools, 8 prompts, 4 fixed resources + 4 URI templates; protocol still
  `2025-06-18` (accepts `2026-07-28`). **Browser API unchanged:** 11 calls.
- **Open/place extensions 46/50 -> 57/61:** new readers `.cdr`/`.cdt` (CorelDRAW v1–27, read-only),
  `.cmx` (read **and write**), `.pct/.pic/.pict`, `.plt/.hpgl/.hgl/.hpg` (read **and write**), `.pcraft`
  (layered raster read as one image). `FORMATS` 29 -> 35 entries (33 read, 22 write). `SAVE_FORMATS` stays 7.
- **Scripting:** `.js` files read ES2015 syntax and `?.`/`??`; `.mjs` runs as a module; ScriptUI dialogs,
  XMP `ExternalObject`, XPath, startup scripts, `app.doScript`, and **file writes** in `Folder.temp`,
  `Folder.userData` and person-granted paths (previously read-only). A partial Illustrator DOM now exists
  (app, documents, page items, text frames/ranges, styles, fonts, variables); layers/artboards/gradient
  stops and `#engine` remain missing. Limits unchanged (8 MiB source, 1e9 fuel, 256 MiB heap, 8 engines).
- **3D:** Revolve (Classic) and Rotate (Classic) join Extrude & Bevel (Classic); Map Art on numbered
  surfaces, mapped Graphics, first-light shadows and wireframe rendering. Still no base/Substance materials,
  no ray tracing, no Turntable, no 3D import.
- **Effects:** Effect Gallery now has per-filter thumbnails and an in-dialog preview (G2 estimate 0). The
  catalogue is **134** entries, including 14 add-on entries (4 Color Effects, Vector Halftone, 9 Path effects).
- **Tools 103 -> 111**, **panels 47 -> 54** (Production Preflight, Learn, VectorCraft Help, Retype, Fold
  Lines, Fold Preview, Unit Converter), **languages 28 -> 29** (Gujarati). **craft-libs** moved from rev
  `9be9a637…` to `149eb2fabd1c73d17ed78f399439f9d2ea2a0380`.
- **Desktop flags:** new `--control-token`, `--control-token-file`, `--present-mode`, `--frame-latency`;
  automation-root flags and `--safe-mode` unchanged.

## Counts corrected against the previous skill

- **Effect catalogue:** the previous 118 counted 91 direct + 15 warps + 12 Pathfinder and missed the
  add-on entries `effect_catalog()` already appended at v0.24.1 (4 + 1 + 9 = 14). Same recipe at both tags:
  v0.24.1 **132**, v0.25.1 **134**.
- **Tools:** the previous 94 counted only quoted `t("…")` entries. Full `TOOL_GROUPS` + `addons::GROUPS`:
  v0.24.1 **103**, v0.25.1 **111**.
- **Control methods:** 29 -> **34** canonical (not a recount; five methods were added).

## Carried forward unchanged

- MCP tools **33**, prompts **8**, resources **4 + 4**; browser API **11**; save formats **7**;
  Photoshop-style filters **57**; native file `VERSION` **4**, document `FORMAT_VERSION` **3**;
  package/project hygiene rules, verification protocol and the clean-room cautions.

## Known gaps in this round

- The control handshake and transport limits were read at the pinned craft-libs rev, not exercised against
  a running server; `ui.find`, `ui.type`, `ui.release`, `ui.ime` and `ui.capsLock` have no doc entries.
- The JavaScript engine's ES2015/module/ScriptUI behaviour is documented from code and `docs/mcp.md`, not run.
- Release-asset size/SHA-256 come from the orchestrator's probe; the bundle checks ran locally.
- Older drawing/paint/type prose was path-checked and carried forward, not re-derived.

# 2026-11-15b — CLI availability and install

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## Corrected / re-measured

- Engine command specs **908 -> 955 ids** (+47, zero removed): `script.run`/`stop`/`engines`/`engine.drop`/`console`/`console.clear`/`listInstalled`, `svgFilter.apply`/`define`/`delete`/`import`/`list`, the eight `text.spelling.*` commands, four `type.compositeFonts.*`, `type.dynamicText`, `text.setPathHandle`, `assets.add3D`/`export3D`/`set3DFormat`, `plugin.clearCache`/`safeMode`/`setEnabled`, `prefs.export`/`import`, `document.compare`, `edit.newDocumentFromState`, `engine.apiReference`, `actionSet.read`, `artboard.rename`/`switchOrientation`, `object.setPixelAligned`/`select.object.notAlignedToPixelGrid`, `effect.deferredStatus`/`refreshDeferred`, `symbol.instance.resetTransform`/`selectPart`/`sortByName`.
- UI commands **427 -> 453**; panels (`ICON_PANELS`) **44 -> 47** (Color Wheel, 3D and Materials, Script Console).
- Browser API **9 -> 11** calls: the shared `PageApi` now installs `docInspect` and `uiInspect` beside `request`, `execute`, `commands` and `screenshot`; the app adds `inspect`, `openFile`, `captureDownloads`, `files`, `readFile`.
- MCP fixed resources **3 -> 4** (`vectorcraft://commands/reference`, Markdown from `engine.apiReference`); URI templates stay **4**. Prompts **5 -> 8** (+`check-spelling`, `variables-bind`, `path-tools`). The previous list (`poster, brief, palette, text, subject`) was wrong: `brief`, `palette`, `text` and `subject` are arguments of the `poster` prompt. The five that carried over are `poster`, `icon-set`, `recolor`, `trace-and-style`, `export-set`.
- Open extensions **43 -> 46**, place extensions **47 -> 50**: `.heic`, `.heif` (HEVC stills) and `.jxl` (JPEG XL first frame) are now read.
- Format catalogue restated: `FORMATS` holds **29 entries** at this tag — 21 `Format { … }` blocks plus 8 read-only one-line `reader(…)` entries — of which **27 read and 20 write**, plus `plugin.<id>` importers/exporters. The old row "21 (19 read, 20 write)" counted the blocks only and omitted the six `reader()` entries that already existed at v0.22.0; measured the same way, v0.22.0 is 27 (25 read, 20 write).
- Effect catalogue **116 -> 118**: 91 direct entries (82 quoted ids + 9 shared constants: the four 3D types, `CLASSIC_EXTRUDE`, Trap, Crop Marks, Rasterize and `SVG_FILTER`) + 15 warp styles + 12 Pathfinder effects. Illustrator effects are now **50/50** (`docs/effects-parity.md`) because the SVG Filters submenu is implemented, not a stub.
- Feature claims the code contradicts, corrected: reference-app scripting is still not supported, but **JavaScript scripts do run** through a new ES5.1/E4X engine (`crates/js`, `crates/engine/src/script/`, `script.run`); PSD/PSB now **open with layers** (place stays merged); HEIC/HEIF and JPEG XL are read; **3D assets export** as OBJ/glTF/USDA/USDZ; **spell check**, Auto Spell Check and the custom dictionary ship (the Check Spelling dialog is still a stub); plug-ins gained **API level 2** host imports, permissions/grants, importers and command calls. The previous "artboard background colours are left out of exports" limitation was stale: exports draw them behind the art by default (`includeArtboardFill`, `crates/engine/src/cmd/fileio/export.rs`).
- Doc/code drift found: `docs/mcp.md` still advertises "Three fixed resources" (code: 4); `docs/file-format-parity.md` still has a summary row saying HEIC/HEIF and PS are missing while its detail rows say they are read; `docs/effects-parity.md`'s header says 49/50 while its table says 50/50; `README.md` "What's missing" still lists scripting; `ROADMAP.md` and `docs/target-app-parity.md` lag the code at 348/353 menu items, 89/92 tools and 46/50 effects.

## Method

- `git rev-parse HEAD` = `f4922aa7ac99a4f6d56fc68a83a44945207ec610` (tag `v0.24.1`, 2026-11-11); `git diff --shortstat v0.22.0..HEAD` = 1,304 files changed, +242,142 / -11,521. The shallow checkout has only the two release snapshots, so the local diff — not the compare API's commit count — is the evidence.
- Command ids parsed from every `cmd!(…)` and `query cmd!(…)` literal under `crates/engine/src/` at both tags and set-diffed; UI commands from the 453 four-tuples in `UI_COMMANDS`; MCP tools from 31 multi-line `tool(` blocks plus `undo`/`redo`; prompts from the 8 top-level `PromptDef` entries; resources/templates from `list()`/`TEMPLATES`; control methods from the `match` arms; formats from `FORMATS`, `OPEN_EXTS`, `PLACE_EXTS`, `SAVE_FORMATS`; effects from `effect_catalog()`, `WARP_STYLES`, `PATHFINDER_EFFECTS`, `PIXEL_EFFECTS`; panels, tools and languages from their source arrays.
- No build, no test run, no GUI launch; the installed bundle was only read (`Info.plist`, `--version`). Every path cited in `SKILL.md` was re-resolved against this checkout.
- The older v0.19.0 -> v0.21.0 delta paragraph was folded out of `SKILL.md` (at most the two most recent historical deltas stay there); its gist is the Add-ons Arrange/Cleanup wave, nearest-swatch snapping, dash expansion, symbol lifecycle commands, DXF ellipse/line fixes and the opacity-mask/gradient-mesh fixes.

## Unchanged

- MCP tools **33**, control methods **29 canonical / 30 accepted strings**, CLI subcommands **7**, save formats **7**, Photoshop-style filters **57**, tool ids **94**, interface languages **28** (27 `.tsv` + English), native file `VERSION` **4** and document `FORMAT_VERSION` **3**. Each is dated "unchanged at v0.24.1" in the skill.

## Known gap in this round

- This is a pin-and-verify refresh, not a fresh deep audit: feature sentences outside the delta were path-checked and carried forward, not re-derived from scratch; parity percentages and localization scores remain project self-assessments.
- The JavaScript engine is documented from its command/limits code and CLI test, not exercised against a live app. Reference-app `.jsx` scripts still lack the Illustrator document object model, so most will fail even though the static checker understands them.
- The block-only "21 formats" figure was corrected here; other rounds may still quote it.
