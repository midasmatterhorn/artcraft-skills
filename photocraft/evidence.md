AGENTS-IMPACT: the automation/auth surface changed and every AGENTS.md claim built on it must be re-checked.

- **In-app agent link (new).** The desktop app can serve its loopback control channel **without `--control`** when agents are allowed: the ArtCraft Launcher's AI-agents switch (suite `AI-MCP` flag) or, without that flag, a legacy saved Control Port (`integrations.connectAgents`). It publishes `agent-connection.json` and keeps the token in `agent-control.token` (both in the settings folder, token mode 0600), starts/stops live when the switch changes, and `ui.inspect` reports `agentLink` (`port`, `launchFlags`, `error`, `mcpFlag`, `launcher`). Launch flags still win. Stale claim to fix: "agents need `photocraft --control <port>` plus a token".
- **`photocraft-cli mcp` routes changed.** It now defaults to that in-app link, re-reading the connection file on every tool call, and gained `--headless` (force a windowless session) and `--when-closed launch|headless|error`. Headless still requires `--automation-read-root` and `--automation-write-root`. Stale claim to fix: "MCP always runs headless".
- **Folders are preference-managed too.** Automation read/write folders may come from Preferences › AI Integrations (`integrations.readRoot`/`writeRoot`) as well as flags; an empty pair falls back to `Documents/ArtCraft/Agents/PhotoCraft`; an unreadable preference folder fails that direction closed. `prefs.set` refuses the whole `integrations` section, so an agent cannot widen its own file access.
- **Control methods 28 → 32:** added `ui.capsLock`, `ui.notice.post`, `ui.release`, `ui.wheel`; `ui.inspect` also gained `agentLink`, `notices`, and per-dialog/canvas `rects`.
- **MCP tool set:** still 26 tools + 2 resources, but `agent_folders` was added and `doc_render_preview` removed (the PNG preview tool is `render_preview`); `command_list` accepts `{"compact": true}`. Headless lists 20; the six bridge-only tools are `ui_inspect`, `ui_screenshot`, `ui_pointer`, `ui_menu_invoke`, `ui_set`, `control_call`.
- **Auth protocol unchanged, implementation moved.** Challenge handshake (`auth.challenge` → `auth {proof}`) plus the legacy `auth {token}` frame still work; the token never crosses the wire; loopback only; 60 s reply timeout, 1 MiB request cap, 16 connections; token file 0600. The code now lives in craft-libs `craft::automation::security`, re-exported by `crates/automation/src/security.rs:11`.

# PhotoCraft — evidence ledger (tag v0.24.5)

Audit basis: this checkout is tag **`v0.24.5`**, commit **`3100335c5cfefc2d65fec2e79287c6502938aef9`** ("Release: PhotoCraft v0.24.5 (merge main a2348e2c into release)", 2026-12-10), inspected 2026-12-10. The installed bundle matches: `Contents/MacOS/PhotoCraft --version` prints `photocraft 0.24.5 (3100335c5, 2026-12-10)` and `Contents/MacOS/photocraft-cli --version` prints `photocraft-cli 0.24.5 (3100335c5, 2026-12-10)`; the bundle Info.plist says 0.24.5 and bundle id `ai.storyteller.photocraft`. The GUI was never launched; the CLI was run read-only plus throwaway conversions in a temp directory.

Previous pin for the delta: **v0.23.1** = `45066c48292e92229ada3459a83453439514c83d`, fetched into the shallow checkout, so every "was" number below was counted at both tags with one method (`git show v0.23.1:<path>`). No references directory ships — SKILL.md carries the body, this file carries the per-claim evidence.

**Live probe, START and END.** The installed CLI was probed at the start and again at the end of the round: both readings are `photocraft 0.24.5 (3100335c5, 2026-12-10)` / `photocraft-cli 0.24.5 (3100335c5, 2026-12-10)`, `commands | wc -l` = 1040, the bundle's Info.plist = 0.24.5. The launcher did not update the app mid-round, so every count is measured at the tag and no live delta applies.

## CLI availability (measured 2026-12-10)

The ArtCraft Launcher installs `PhotoCraft.app`; `photocraft-cli` is not put on `PATH`. This app is one
of the few whose **bundle does ship the CLI**, beside the app binary — the download is only needed on a
machine without the app.

| Fact | Measured value |
|---|---|
| Release asset | `photocraft-cli-0.24.5-macos-universal.zip` |
| Size | 142,914,867 bytes (`content-length` on the release asset) |
| `SHA256SUMS.txt` entry | `4ebfc73fd60bdfdb44bc685a1f25625ff419ef4879da621a2c5ba802eae2ea9b` |
| Release URL | `https://github.com/storytold/photocraft/releases/download/v0.24.5/photocraft-cli-0.24.5-macos-universal.zip` |
| Bundle contents | `ls /Applications/PhotoCraft.app/Contents/MacOS` → `PhotoCraft photocraft-cli`; `PhotoCraft` is a Mach-O universal binary (x86_64 + arm64) |
| Bundled CLI runs | `"/Applications/PhotoCraft.app/Contents/MacOS/photocraft-cli" --version` → `photocraft-cli 0.24.5 (3100335c5, 2026-12-10)` |
| On `PATH` | `command -v photocraft-cli` → nothing (the bundle copy has to be linked, as `SKILL.md` step 2 says) |

The download → checksum → unzip → `install -m 0755` → `--version` sequence is the same recipe as the
previous round; this round verified the asset URL, its byte size and its `SHA256SUMS.txt` line, and ran
the bundled CLI directly.

## 1. Capability claims → evidence → tier

Tier legend: **implemented** = code path exists and is wired into UI/CLI/automation; **partial** = code exists with a named gap; **claimed-only** = said in docs/README but absent or contradicted by code.

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | Selection Brush paints a stroke into the selection (`select.brush`) | `crates/engine-paint/src/cmd/selection_brush_cmds.rs` (module doc: coverage, Add/Subtract, closed-stroke fill); tool `crates/ui-egui/src/state/tool.rs:15` | implemented |
| 2 | Adjustment Brush makes/paints an adjustment layer mask (`paint.adjustmentBrush`), 18 kinds | `crates/engine-paint/src/cmd/adjustment_brush_cmds.rs` (`ENTRIES: [Entry; 18]`); tool `crates/ui-egui/src/state/tool.rs:58` | implemented |
| 3 | 71 tools (was 69) | `crates/ui-egui/src/state/tool.rs:181` `pub const ALL: [Tool; 71]`; `EditToolbar` at `:88` is a pseudo-tool outside `ALL` | implemented |
| 4 | Layers panel rework, per-document mask overlay colour round-trips PSD | `crates/io/src/psd_export/resources.rs`, `crates/io/src/psd_import.rs`; per-document tests `crates/engine-core/src/cmd/layer_mask_overlay_per_document_tests.rs` | implemented |
| 5 | RAW Develop workspace: filmstrip multi-select, ratings/labels/delete marks, grid/sort/filter, Save Images | `crates/ui-egui/src/dialogs/camera_raw_ui.rs` (+ its filmstrip and save_images submodules); `crates/engine-core/src/cmd/file_cmds/raw_save_images.rs` (`file.rawSaveImages`) | implemented |
| 6 | Layer Comps to Files writes PSD or layered TIFF, index and selected comps | `crates/engine-vector/src/cmd/comps_cmds.rs:666` params; TIFF keeps layers at `:485` | implemented |
| 7 | File › Scripts › Load Multiple DICOM Files | `crates/engine-core/src/cmd/file_cmds.rs` (`file.scripts.loadMultipleDicomFiles`); tests `crates/engine-core/src/cmd/file_cmds/load_dicom_files_tests.rs` | implemented |
| 8 | Session-only Import Data Set dialog | `crates/ui-egui/src/import_data_set_dialog.rs`; `crates/engine-core/src/cmd/variables_cmds.rs` (`doc_import_data_sets`) | implemented |
| 9 | Customize Toolbar dialog | `crates/ui-egui/src/prefs/prefs_ui/customize_toolbar.rs`; tests `crates/ui-egui/src/customize_toolbar_dialog_tests.rs` | implemented |
| 10 | ICC profiles import from `.icc`/`.icm` in Color Settings/Proof Setup | `crates/engine-core/src/cmd/color_cmds.rs:987` `profile_spec`, `:1004` path branch | implemented |
| 11 | Actions library clear/reset/undo | `crates/engine-core/src/cmd/actions_edit_cmds/library_commands.rs` (`actions.clearAll`, `actions.reset`, `actions.undoLibrary`) | implemented |
| 12 | 1040 engine commands, 672/672 menus live | live `photocraft-cli commands \| wc -l` = 1040; `docs/parity-checklist.md:5`; guard `FLOOR = 663` at `crates/ui-egui/src/menus/parity.rs:97` (a lower bound) | implemented |
| 13 | 27 known codec formats, 24 enabled in official builds; JPEG-LS read+write, JPEG 2000 read-only | shared `craft-image-codecs` format table `ALL: [Format; 27]` at craft-libs rev `16bddc30…`; app pin `Cargo.toml:28`; live: `.jls` writes, `.jp2` write refused, `.avif/.sgi/.ras` not written | implemented |
| 14 | PDF import: one raster artboard per page, 16-page cap, 300 DPI default | `crates/io/src/pdf_import.rs:52` `MAX_PAGES`, `:56` `MAX_UNION_PIXELS`, `:62` default DPI; routed at `crates/io/src/lib.rs:1051` | implemented (raster) |
| 15 | Editable PDF import (paths, embedded-font text) is CLI-only and experimental | `crates/io/src/pdf_editable.rs`; feature enabled only at `apps/photocraft-cli/Cargo.toml:38` | partial (experimental) |
| 16 | PDF write stays one flattened page | `crates/io/src/pdf.rs`; CLI/`file.saveAs` params; no multi-page path | implemented |
| 17 | PSD read/write with corpus floors 148/170, 249/309, 190/258 | `crates/io/tests/it/corpus.rs:154-177`; `docs/scorecard.md` File compatibility row | implemented, fidelity partial (G1) |
| 18 | Camera raw: compressed Fujifilm RAF decodes; CR3 preview only | `crates/raw/tests/it/raf.rs` (compressed lossless+lossy); `crates/raw/src/lib.rs` (facade over shared `craft-raw`); CR3 decision in `docs/gaps.md` G14 | implemented (partial: CR3) |
| 19 | No generative AI; Remove tool's Generative AI mode is inert | no ONNX/ML crate in `Cargo.toml`; `crates/ui-egui/src/tools/remove_generative_mode_tests.rs:198` "On fills as Off does" | not implemented (deliberate) |
| 20 | Automation fail-closed for 14 filesystem commands; desktop also refuses `image.mode.*` | `crates/automation/src/workspace/tests.rs:860` `filesystem_commands_fail_closed`; desktop refusal at `:911` | implemented |
| 21 | In-app agent link without `--control` (launcher switch / legacy Control Port) | `crates/automation/src/agent_link.rs`; `crates/ui-egui/src/prefs/prefs_ui/agents.rs`; `crates/ui-egui/src/control/inspect.rs:17`; `docs/control-protocol.md` "Without `--control`" | implemented (gated) |
| 22 | MCP 26 tools + 2 resources; `agent_folders` new, `doc_render_preview` gone | `grep -c '#\[tool(' crates/automation/src/server.rs` = 26; live `mcp --headless` `tools/list` = 20; `crates/automation/src/server/conventions.rs:15-17` | implemented |
| 23 | Control channel 32 methods, challenge + legacy auth | `crates/ui-egui/src/control.rs:133` `METHODS`; `crates/automation/src/security.rs:11` (re-export of `craft::automation::security`) | implemented |

## 2. Automation-surface counts: v0.23.1 → v0.24.5

Every row was counted at both tags with the method named; sets were diffed **as sets**, not counts. The v0.24.5 figures are the current ones.

| Surface | v0.23.1 | v0.24.5 (measured) | Method |
|---|---:|---:|---|
| Engine commands (live) | 1009 | **1040** | `"$CLI" commands \| wc -l` on the installed bundle |
| Photoshop menu items live | 664/664 | **672/672** | `sed -n '5p' docs/parity-checklist.md`; `FLOOR = 663` at `crates/ui-egui/src/menus/parity.rs:97` |
| Tools | 69 | **71** (+Selection Brush, +Adjustment Brush) | `[Tool; 71]` at `crates/ui-egui/src/state/tool.rs:181`; `Tool::SelectionBrush` `:15`, `Tool::AdjustmentBrush` `:58` |
| Live `actions.*` ids | 27 | **31** | `commands \| grep -c '^actions\.'`; new literal ids `actions.clearAll`, `actions.reset`, `actions.undoLibrary` |
| `filter.*` live ids | 124 | **124 (unchanged)** | `commands \| grep -c '^filter\.'`; 47 are `filter.gallery.*` |
| Adjustment-layer kinds | 16 | **16 (unchanged)** | `layer.newAdjustmentLayer.*` count = 16; one `ADJ` table at `crates/engine-core/src/cmd/table/image/adjustments.rs:9` |
| Destructive `image.adjustments.*` ids | 23 | **24** (+`blackWhite.auto`) | `commands \| grep -c '^image\.adjustments\.'` |
| Layer effects | 10 | **10 (unchanged)** | `pub enum Effect` in `crates/doc/src/effects.rs` |
| Blend modes | 34 | **34 (unchanged)** | `pub enum BlendMode` in `crates/color/src/blend.rs` |
| Codec formats | 23 | **27 known, 24 enabled** | shared `craft-image-codecs` `ALL: [Format; 27]` at the app's pinned craft-libs rev; live write probes for `.jls`/`.jp2`/`.avif`/`.sgi`/`.ras` |
| `.atn` event rows | 206 | **209** | `const EVENTS` rows in `crates/engine-core/src/cmd/atn_cmds/events.rs` (macro rows + `Event {` literals) |
| MCP tools / resources | 26 / 2 | **26 / 2** (`agent_folders` in, `doc_render_preview` out) | `grep -c '#\[tool('`; live `tools/list`; `crates/automation/src/server/conventions.rs` |
| Control-channel methods | 28 | **32** (+`ui.capsLock`, `ui.notice.post`, `ui.release`, `ui.wheel`) | `METHODS` at `crates/ui-egui/src/control.rs:133`, diffed as a set |
| Headless `serve` methods | 19 | **19 (unchanged)** | `pub const METHODS` at `crates/automation/src/rpc.rs:42`, diffed: zero diff |
| CLI subcommands / export flags | 8 / 14 | **8 / 14 (unchanged)** | `enum Command`; `#[arg]` count in `ExportArgs` |
| Fail-closed filesystem commands | 14 | **14 (unchanged)** | `crates/automation/src/workspace/tests.rs:860` |
| Locale catalogs | 35 languages | **35 (unchanged)** | `LANGUAGE_COUNT` at `crates/ui-egui/src/i18n.rs:83`; `craft-i18n.rev` = `e56d2624…` |
| Dead preferences | 8 of 199 | **11 of 229** | `docs/scorecard.md:233` (generated) |
| Plug-in ABI | v1, 5 commands | **v1, 5 (unchanged)** | `ABI_VERSION` at `crates/plugins/src/runtime.rs:14` |
| Corpus floors | 148/169, 249/308, 190/258 | **unchanged** | `crates/io/tests/it/corpus.rs:154-177` |
| Files changed in the delta | 1347 (v0.21.0→v0.23.1) | **4937** | `git diff --name-only v0.23.1..HEAD \| wc -l`; `--shortstat` +639,806/−506,567 |

New literal command ids at v0.24.5 (verified live and absent from the v0.23.1 tree): `actions.clearAll`, `actions.reset`, `actions.undoLibrary`, `document.presets.rename`, `file.export.presets.rename`, `file.scripts.loadMultipleDicomFiles`, `layer.vectorMask.moveTo`, `paint.adjustmentBrush`, `paint.transformSymmetry`, `path.deleteComponents`, `path.deleteSegment`, `select.brush`, `swatches.moveGroup`, `type.resetCharacter`; plus the generated `image.adjustments.blackWhite.auto`. The other ids of the 1009→1040 growth are generated table rows, so the CLI total stays the authority.

## 3. Release notes, v0.23.1 → v0.24.5

There is no GitHub release for v0.24.0 (the tag exists; the first release in the range is v0.24.1), so the
range's release notes are v0.24.1–v0.24.5. User-facing themes, in release order:

- **v0.24.1** — Crop start-corner snap and snapping drags, Path Selection smart guides, Toolbar "•••" Edit Toolbar flyout, free-transform path labels, **Customize Toolbar dialog** (Edit › Toolbar), Type **Reset Character**, Character panel Superscript/Subscript, colour picker sampling the pasteboard, equal-spacing smart guides, Frame-from-Layers rules.
- **v0.24.2** — the **Selection Brush** end to end (`select.brush`, options bar Add/Subtract/Opacity/Size/Hardness, live preview, overlay tint), **Import Data Set** dialog, **Layer Comps to Files** (TIFF with layers, File Type list, selected comps, index toggle, destination checks), **File › Scripts › Load Multiple DICOM Files**, **ICC profile import** in Color Settings and Proof Setup (a v0.24.1 revert was re-landed), RAW Defaults workflow presets, background-job commits for Liquify/Puppet Warp/Perspective Warp, "Reject unknown … parameters" hardening for many commands.
- **v0.24.3 / v0.24.4** — mostly fixes and parameter validation (selection cursors, layer styles, export resolution).
- **v0.24.5** — **Layers panel overhaul** (row/group/eye/fx menus, thumbnails, Layer Bounds, mask overlay colour per document saved in PSD, Opacity/Fill commit behaviour), **RAW Develop** filmstrip multi-select, ratings/labels/delete marks, grid/sort/filter and **Save Images** plus on-screen-only develop, Vibrance white-balance eyedropper and Use Legacy, Warp preset handles, Artboard-from-Layers preset menu, pen direction lines, ruler units, Remove tool **Generative AI mode button (Off by default; inert)**, and the move to craft-libs `main` with `craft-tablet`.
- Not in any release note but present in the tree: the **Adjustment Brush** tool (`paint.adjustmentBrush`, 18 kinds), likely landed on main for 0.24.0.

## 4. Things that could not be verified (stated as uncertain in SKILL.md)

- **Exact engine command count from source.** Table macros expand per row; a static count of registration sites stays uncertain by a few dozen. Authoritative live count: `photocraft-cli commands | wc -l`.
- **PDF renderer bounds.** The 8192 px side / 64 M px page bounds come from `craft-pdf`'s `raster` module, not re-derived here; the importer's own limits (16 pages, 200 M union pixels, 2 GiB default budget) were read in this repo.
- **JPEG 2000 read path.** Read-only is declared in the shared codec table (`ASYMMETRIC_EXCEPTIONS`) and default-enabled, but no JP2 sample was available to open here; the write refusal was verified live.
- **Shared-crate internals.** Format caps, PSD parsing and raw decoding now live in craft-libs; only the app-facing facts were read at the pinned rev, not the whole shared implementation.
- **ROADMAP percentages** were measured at 0.6.0 and are not re-computed — never presented as current.

## 5. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `docs/gaps.md` G10: "Photoshop PDF read" missing | PDF read is live (`crates/io/src/pdf_import.rs`, routed at `crates/io/src/lib.rs:1051`) |
| `docs/gaps.md` G6: "Missing tools (12)" | `docs/scorecard.md` Tools row: 0 missing; `[Tool; 71]` |
| `docs/gaps.md` header: "8 of 199 preferences do nothing" | `docs/scorecard.md:233`: 11 of 229 |
| `README.md` "500+ commands"; `docs/architecture.md` "~700" | live registry is 1040 |
| the book formats docs, `docs/file-format-parity.md`: cite the old codec-table, PSD and tablet crate paths | those moved into craft-libs (`craft-image-codecs`, `craft-psd`, `craft-tablet`) at rev `16bddc30…` |
| `crates/raw/src/lib.rs` module doc: "uncompressed Fujifilm RAF" | compressed lossless/lossy RAF decodes (`crates/raw/tests/it/raf.rs`); doc wording is stale |
| `docs/scorecard.md` AUTO-219-2: "90 Photoshop events map" | 209 rows in `EVENTS` |

## 6. Verification commands (read-only, reproduce the counts)

```sh
git -C <clone> rev-parse HEAD                                   # 3100335c5cfefc2d65fec2e79287c6502938aef9 (tag v0.24.5)
git -C <clone> diff --shortstat v0.23.1..HEAD                   # 4937 files, +639806/-506567
<installed bundle>/Contents/MacOS/photocraft-cli --version      # photocraft-cli 0.24.5 (3100335c5, 2026-12-10)
<installed bundle>/Contents/MacOS/photocraft-cli commands | wc -l                 # 1040
<installed bundle>/Contents/MacOS/photocraft-cli commands | grep -c '^actions\.'  # 31
<installed bundle>/Contents/MacOS/photocraft-cli commands | grep -c '^filter\.'   # 124
<installed bundle>/Contents/MacOS/photocraft-cli commands | grep -c '^image\.adjustments\.'  # 24
sed -n '5p' docs/parity-checklist.md                            # 672 of 672 menu items live
grep -an 'const ALL: \[Tool' crates/ui-egui/src/state/tool.rs   # [Tool; 71] (-a: the file has non-UTF-8 bytes)
grep -c '#\[tool(' crates/automation/src/server.rs              # 26 MCP tools
sed -n '/const METHODS/,/^];/p' crates/ui-egui/src/control.rs | grep -c '^\s*"'   # 32
sed -n '/const METHODS/,/^];/p' crates/automation/src/rpc.rs | grep -c '^\s*"'   # 19
awk '/struct ExportArgs/,/^}/' apps/photocraft-cli/src/args.rs | grep -c '#\[arg'  # 14
awk '/const EVENTS/,/^];/' crates/engine-core/src/cmd/atn_cmds/events.rs \
  | grep -cE '^    (ev|stylize_event|adjustment_event|clipping_event|selection_event|target_event)!|^    Event \{'  # 209
grep -n 'LANGUAGE_COUNT' crates/ui-egui/src/i18n.rs             # 35
grep -n 'Settings that do nothing' docs/scorecard.md            # "11 of 229"
```

Live probes run in a throwaway temp directory against the installed bundle: `run --new 64x64` → `layer.new.layer` → `t.pcraft`, `info` (size/mode/depth/layer tree), `convert` to PNG (two layers flattened warning), `.jls` (writes; XMP/DPI dropped warnings), `.jp2` (write refused), `.sgi`/`.ras` (unknown format), `.avif` ("AVIF cannot be written in this build"); `mcp --headless` `initialize` + `tools/list` returned 20 tools. No GUI launch, no build, no writes to the checkout.

## 7. Files read for this audit

`README.md`, `ROADMAP.md`, `AGENTS.md`, `docs/{gaps,scorecard,parity-checklist,file-format-parity,control-protocol,mcp,plugins,printing,atn,feature-names,localization-parity,architecture}.md`, `Cargo.toml`, `craft-i18n.rev`,
`apps/photocraft/src/{launch_args,app_dirs}.rs`, `apps/photocraft-cli/{Cargo.toml,src/args.rs,src/document.rs}`,
`crates/engine-core/src/{cmd,shell_commands,build_info,memory_gate,scratch,prefs}.rs`,
`crates/engine-core/src/cmd/{table/image/adjustments,background_cmds,vector_cmds,variables_cmds,file_cmds,file_cmds/raw_save_images,file_cmds/load_dicom_files_tests,export_preset_cmds,web_cmds,print_cmds,color_cmds,atn_cmds/events}.rs`,
`crates/engine-core/src/cmd/actions_edit_cmds/library_commands.rs`, `crates/engine-paint/src/cmd/{selection_brush_cmds,adjustment_brush_cmds}.rs`,
`crates/engine-vector/src/cmd/comps_cmds.rs`, `crates/ui-egui/src/{state/tool,menus/parity,menu_catalog,control,control/inspect,i18n,updates_ui,import_data_set_dialog}.rs`,
`crates/ui-egui/src/prefs/prefs_ui/{agents,customize_toolbar}.rs`, `crates/ui-egui/src/dialogs/camera_raw_ui.rs`,
`crates/ui-egui/src/tools/remove_generative_mode_tests.rs`, `crates/doc/src/effects.rs`, `crates/color/src/blend.rs`,
`crates/algo/src/{artistic,matting}.rs`, `crates/io/src/{lib,pdf,pdf_import,pdf_editable,camera_raw_xmp,tiff_layers,puppet_map}.rs`,
`crates/io/src/smart_map/import.rs`, `crates/io/tests/it/corpus.rs`, `crates/format/src/manifest.rs`, `crates/raw/src/lib.rs`,
`crates/raw/tests/it/raf.rs`, `crates/automation/src/{server,server/conventions,rpc,security,budgets,args,workspace,agent_link,live}.rs`,
`crates/automation/src/workspace/tests.rs`, `crates/plugins/src/runtime.rs`, plus the installed bundle's Info.plist and CLI (read only; no GUI launch).

Shared libraries: `storytold/craft-libs` at rev `16bddc30a99520a1cd356cd0ffc61d7a0ecc1a7d` (`Cargo.toml`) — `craft-image-codecs`, `craft-file-formats`, `craft-raw`, `craft-psd`, `craft-cms`, `craft-heif`, `craft-affinity`, `craft-tablet`, `craft-pcraft-format` (`FORMAT_VERSION = 1`) and `craft::automation::security`; interface catalogs in `storytold/craft-i18n` at `e56d26244bbac099bfd42e23fb12f78a4be418a7`.

## Round 2026-12-10 (refresh)

- Pinned to `v0.24.5` = `3100335c5cfefc2d65fec2e79287c6502938aef9`; installed bundle prints `photocraft 0.24.5 (3100335c5, 2026-12-10)`; delta 4937 files, +639,806/−506,567, dominated by the crate regroup.
- Real capability change: Selection Brush and Adjustment Brush, the Layers-panel and RAW Develop work, Customize Toolbar, Import Data Set, Layer Comps to Files, Load Multiple DICOM, ICC profile import, plus the in-app agent link and four new control methods.
- Unchanged and re-verified rather than assumed: 124 filter ids, 16 adjustment kinds, 10 effects, 34 blend modes, 19 serve methods, 14 fail-closed commands, plug-in ABI v1, PSD corpus floors, `.pcraft` `format_version` 1, automation budgets, 35 languages.
- Corrections to the previous skill: codec formats are 27 known / 24 enabled (not "23"); the `.atn` table is 209 rows (was 206); dead preferences are 11 of 229; actions ids are 31 (was 27); the old citations to the engine cmd tree, codecs, psd and tablet crates were re-pointed to `crates/engine-core`, `crates/engine-paint`, `crates/engine-vector` and the craft-libs pin.
