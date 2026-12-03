# 2026-12-03 — v0.21.1 -> v0.22.0

## Pin and delta

- New pin: **`v0.22.0`** = `84fad67b66816941bd8b35adf86f60ec5155413c` (released 2026-11-28); previous pin `v0.21.1` = `361e3bc0c838ffe5e5cea515b1fe5b71951989c6`. Installed bundle matches: `CFBundleShortVersionString`/`CFBundleVersion` 0.22.0, binary prints `lightcraft 0.22.0`.
- `git diff --stat v0.21.1..HEAD`: **779 files changed, +75,563/−57,314**.

## Changed counts (old -> new, with what moved)

- **Engine command specs 368 -> 383** (+15, zero removed; 40 `specs()` extends, was 39): nine `aiDefringe.*` (`toggle`, `status`, `pump`, `make`, `retry`, `models.inspect`, `models.install`, `models.remove`, `clear`), `photo.moveToBurst`, `print.template.folder.create`, `print.template.folder.delete`, `print.template.folder.rename`, `print.template.move`, `segment.settings` (`crates/engine/src/cmd/{aidefringe,cull,print,masks}.rs`; `crates/engine/src/cmd.rs`).
- **UI commands 195 -> 199** (+`panel.bursts`, `view.allPanels`, `view.colorMixer`, `view.reduceMotion`); language commands **18 unchanged**; UI entries **213 -> 217** and **live commands 581 -> 600** (383 + 199 + 18) (`crates/ui-egui/src/menus/ui_commands.rs`).
- **MCP `tools/list` 385/609 -> 400/628** (headless = 17 helpers + 383 commands; connected = 28 helpers + 600 commands). Helper set and **7 resources unchanged**; wrapper protocol unchanged (`crates/mcp/src/tools.rs`, `crates/mcp/src/server.rs`).
- **Develop controls 125 -> 126 named** (`+optics.aiDefringe`), **10 indexed unchanged**, **sections 17 unchanged** (`crates/develop/src/controls.rs`).
- **Process versions V1–V8 -> V1–V8, V10, V13, V14** (latest **V14**; 9, 11 and 12 name no process and render as V8/V10). V10 checks the Bradford white-balance fallback; V13 eases global Shadows and weakens negative Texture / the global grading wheel; V14 pins Heal/Remove spots to the photo at the spot's edge (`crates/develop/src/settings.rs` `Process::ALL`; `docs/process-versions.md`, `docs/heal-pinned.md`).
- **Catalog format 13 -> 14** (`crates/catalog/src/journal.rs` `VERSION`). A v13 library is upgraded on open and its old files are first kept byte for byte as `catalog.snap.v13-<seq>` / `catalog.log.v13-<seq>`; older builds refuse format 14 safely (`crates/catalog/src/tests_format_version.rs`; `docs/catalog-persistence.md`).
- **Parity summary 83.2% of 546 -> 83.0% of 547** (P0 97.3% of 203, P1 93.9% of 163, P2 56.9% of 180). `ROADMAP.md` still prints 81.6% of 532 and `docs/target-app-parity.md` 83.2% of 543 — both lag.
- **Raw coverage unchanged** at 557 verified / 665 unverified / 187 preview-only / 37 unsupported of 1,446; use-weighted ~94% / ~86% verified (`docs/raw/coverage.tsv`, `docs/raw-parity.md`).

## New or materially changed capabilities

- **AI Defringe** (Optics ▸ Defringe): a per-photo switch with Amount 0–100, driven by a user-installed ONNX defringe model. LightCraft ships **no** model; without one the section says where to install it and an export with it on fails with an explanation. The correction is computed once per photo on the CPU and cached as `<library>/ai-defringe/<key>.lcadf`; Auto Sync does not copy the switch/amount (`crates/engine/src/aidefringe.rs`, `crates/engine/src/cmd/aidefringe.rs`, `crates/denoise/src/defringe.rs`, `docs/ai-defringe.md`).
- **Bursts**: new **Bursts** panel (`panel.bursts`, Window) and `photo.moveToBurst` to arrange Assisted Culling's bursts by hand; the arrangement is stored in `Analysis.rank` (catalog format 14) and survives later culls unless `resetBursts` (`crates/engine/src/cmd/cull.rs`, `crates/ui-egui/src/panels/bursts.rs`).
- **AVIF decoding** is now on by default in native builds: the codecs' default features include `avif`, which pulls `craft-image-codecs/avif-decode` (pure-Rust AV1); the engine probe accepts AVIF when the format is decodable, and the installed 0.22.0 binary contains `craft_image_codecs::decode_avif_with_depth`. This **corrects the previous skill**, which said AVIF never decodes (export only). The web build (wasm32) still cannot decode AVIF and hides `.avif` in its picker; in-repo docs still say AVIF import is missing (`crates/codecs/src/avif_decode.rs`, `crates/codecs/Cargo.toml`, `crates/engine/src/files/probe.rs`).
- **Print Template Browser folders**: `print.template.folder.create|rename|delete` and `print.template.move` (`crates/engine/src/cmd/print.rs`).
- **SAM 3 run-on setting**: `segment.settings {runOn: "auto"|"cpu"}`; the image encoder now uses the GPU on Linux/Windows (wgpu) as well as macOS (Metal), with CPU fallback (`crates/engine/src/cmd/masks.rs`, `docs/ai-masks.md`).
- **Library folder identity**: before every save the app checks the library path still leads to the folder it opened (device + inode, or the lock note this session wrote); a share mounted over the folder or a folder swapped underneath gets no writes, and Import ▸ Move keeps the originals until the catalog is on disk (`crates/catalog/src/lock.rs`, `crates/catalog/src/opened_folder.rs`, `crates/engine/src/library.rs`, `docs/whats-new.md`, parity row `LRC-LIB-CATALOG-LOCK`).
- **Import/export reporting**: `library.import` now returns `skipped: {unreadable, unsupported}` like `library.importPreview`; Export subfolder templates expand `{album}`, `{date}` (YYYYMMDD) and `{hour}` (HHMM), cleaned to stay inside the destination (`crates/engine/src/cmd/library/specs.rs`, `crates/engine/src/export/place.rs`).
- **UI/behaviour**: ⇧Tab hides all panels and restores exactly those that were showing (`view.allPanels`); Space in a grid opens the active photo in Detail; ↑/↓ step Survey/Compare like ←/→; the Edit menu's 18-row Language submenu is gone (Settings carries it); faces are matched as-is and mirrored then averaged, so more of a person's photos match (`crates/ui-egui/src/shortcuts.rs`, `crates/ui-egui/src/menus/menubar.rs`, `docs/faces.md`).
- **Rendering**: raw demosaic now excludes blown-out samples before white balance, removing yellow/green/magenta edge rims on raw exports and 1:1 views; smart previews of out-of-date raws are rebuilt once in the background (`docs/whats-new.md`).
- **Web embedding**: `?host=parent` frames LightCraft and talks over `postMessage`; `data-host="page"` runs it in the page's own document with `CustomEvent`s (`docs/web.md`).

## craft-libs and crate layout

- Every craft-libs dependency now pins **one rev**, `b2d2a1e948c43d95aa769d4f0a06fe6b869edc39` (previously several per-crate revs; egui and winit have their own forks and revs, unchanged policy). Newly delegated at this tag: `craft-gainmap`, `craft-psd` (PSD header/resources), `craft-pdf` (multi-image print PDF), `craft-cms` (Cube LUTs, ICC normalization, camera colour), `craft-raw` (raw containers, DCP profiles, lens metadata), `craft-heif`, `craft-metadata` (EXIF/IPTC/XMP/GPX), `craft-jpeg`, `craft-gif`, `craft-jxl`, `craft-image-codecs` (AVIF), `craft-sqlite`, `craft-zip`, `craft-plist`, `craft-xml`, `craft-media`/`craft-video`. `craft-tiff` and `craft-crw` were already delegated at v0.21.1.
- The local **HEIF crate was removed** (its decoder is now the shared `craft-heif`); the TIFF crate was already gone at the previous pin. No other workspace crate was added or removed (`Cargo.toml`).

## Control channel, MCP, CLI

- **Control channel authentication: unchanged — still none.** `apps/lightcraft/src/control_server.rs` is byte-for-byte unchanged since v0.21.1: loopback `127.0.0.1` only, 16 connections, 4 MiB line cap, 60 s reply timeout, 5 s no-frame give-up, 5-minute idle close, and **29 callable methods** (`docs/control-protocol.md:51`: "The port has no authentication").
- **MCP unchanged** in surface: 17 headless / 28 connected helpers, 7 resources, one generated `cmd_*` per command. Only the count grew with the registry (400/628).
- **CLI: 11 subcommands unchanged** (`run`, `mcp`, `render`, `snapshot`, `merge`, `synth-merge`, `denoise-serve`, `commands`, `controls`, `calibrate`, `bench-cull`). `apps/lightcraft-cli/src/main.rs` gained a launch-profile refusal for `--launch-profile`/`--profile-root` (nightly-channel plumbing), not a new subcommand or user-facing flag.
- New env var relevant to agents: `LIGHTCRAFT_DEFRINGE_MODELS`; `LIGHTCRAFT_LENSFUN_URL` also documented.

## Carried forward unchanged (re-verified)

- Import extensions **39**, export formats **10**, built-in presets **41**, develop profiles **22**, bundled camera profiles **10**, spectral matrices **52**, interface languages **18**, develop sections **17**, indexed controls **10** — all re-measured at v0.22.0.
- The library/journal/lock model (except the new folder-identity and format-14 behaviour), import modes, XMP sidecars, `.lcprint` templates, contact sheet limits, slideshow PDF/JPEG/AV1 export, merge (HDR/pano), Apple Photos, face/focus models and the web automation entry point were carried forward after path and id checks.
- No `references/` directory (the skill is one file); `agents/openai.yaml` display name and short description still accurate.

## Method

- Engine ids: for every `crates/engine/src/cmd/**/*.rs` file at each tag, cut at the first `#[cfg(test)]`, extract `cmd!(` ids, sort and `comm` the sets. 368 -> 383, only the 15 ids above added (none removed). 40 `specs()` extends.
- UI ids: rows of `UI_COMMANDS` and `LANGUAGE_COMMANDS` in `crates/ui-egui/src/menus/ui_commands.rs`; 195 -> 199 and 18.
- MCP helpers: `helper_tools` in `crates/mcp/src/tools.rs` — 17 before `if has_ui`, 11 inside; resources from the seven `lightcraft://` constants in `crates/mcp/src/server.rs`.
- CLI: dispatch arms in `apps/lightcraft-cli/src/main.rs` (11).
- Other counts: import extensions from `EXTENSIONS` (39), export formats from `enum ExportFormat` (10), named controls from `controls!` rows (126), indexed from `INDEXED` (10), sections from `enum Section` (17), presets from `p(` rows (41), profiles from `ProfileInfo` rows (22), camera profiles from `BUNDLED` (10), spectral matrices from `Camera {` (52), catalog version from `journal::VERSION` (14), raw coverage from column-5 sums of `docs/raw/coverage.tsv`, parity from the generated `<!-- /parity:summary -->` line.
- Installed bundle read-only: `Info.plist` 0.22.0 / `ai.storyteller.lightcraft`, binary `--version` -> `lightcraft 0.22.0`, `nm -gU` symbols for `craft_heif` (19) and `craft_image_codecs::decode_avif_with_depth`; no `lightcraft-cli` inside the bundle or on `PATH`. The GUI was never launched.

## Known gap in this round

- This is a pin-and-verify refresh, not a fresh deep audit: untouched claims were carried forward after path and id checks.
- AVIF import is verified from the decode path and the installed binary's symbols, not by importing an AVIF file; AI Defringe and process V14 were not rendered.
- MCP totals are derived statically, not captured from a running `tools/list`.

# 2026-11-15b — CLI availability and install

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## Corrected / re-measured

- **Method correction — engine command count.** The previous skill's **388** engine commands (and the derived **600** live commands / 628 MCP tools) came from `grep -rho 'cmd!'`, which also counts 23 `cmd!` fixtures inside `#[cfg(test)]` modules. Recounted from non-test code at both tags: **365 at v0.19.0 → 368 at v0.21.1** (+3, zero removed). The live total is **581** (368 engine + 195 UI + 18 language), not 600.
- Engine registry gains `lensBlur.brushReset`, `lensBlur.brushStroke`, `lensBlur.findSubject` (`crates/engine/src/cmd/develop.rs`); zero ids removed.
- `UI_COMMANDS` **194 → 195**, the one addition `section.lensBlur` (⌘6) (`crates/ui-egui/src/menus/ui_commands.rs`); language commands **18 unchanged**.
- MCP `tools/list` **405/628 → 385 headless / 609 connected** (17/28 helper tools + 368/581 commands; 7 resources unchanged). The helper set did not change.
- Develop controls **122 → 125 named** (`+lensBlur.amount`, `+lensBlur.boost`, `+lensBlur.transition`), **10 indexed unchanged** (8 Point Color + 2 Red Eye); sections **16 → 17** (Lens Blur) (`crates/develop/src/controls.rs`).
- Process versions **V1–V6 → V1–V8**: V7 draws film grain from crystal layers, V8 takes the Highlights/Shadows base from a detail-free log-luminance filter (`crates/develop/src/settings.rs`; `crates/pipeline/src/crystal.rs`, `crates/pipeline/src/local.rs`; `docs/process-versions.md`, `docs/grain.md`). The previous skill called V6 "current".
- Raw coverage **559 / 721 / 129 / 37 → 557 verified / 665 unverified / 187 preview-only / 37 unsupported** of 1,446, and use-weighted **~97% → ~94%** fully decode (**~86%** on a verified body unchanged). Cause: compressed Olympus/OM ORF sensor support was withdrawn pending provenance review, so those files are preview-only again (`docs/orf-compression.md`, `crates/engine/tests/it/orf_withdrawal.rs`, `docs/raw/coverage.tsv`).
- Parity summary **83.5% of 543 → 83.2% of 546 in-scope rows** (P0 97.5% of 203, P1 94.2% of 163, P2 57.0% of 179) (`docs/parity-checklist.md:58`). `ROADMAP.md` still prints 81.6% of 532 and `docs/target-app-parity.md` 83.2% of 543 — both lag the generated block.
- **Lens Blur documented as partial**, not as Lightroom parity: Apply / Amount / Boost / Transition, subject-or-mask focus, Shape, Focus/Blur brush refinement, per-mask lens blur; missing an AI depth map (Focal Range, focus picker, Visualize Depth), bokeh shapes and `crs:` XMP mapping (`docs/parity-checklist.md` LR-EDIT-LENSBLUR, 🟡 P2).
- **Lightroom catalog backup zips now import** directly (`.zip`, unpacked to a temporary folder and removed) (`crates/engine/src/lightroom_backup.rs`, `crates/engine/src/lightroom_folder.rs`, `docs/lightroom-catalog-import.md`).
- **Compressed ORF claims deleted** from the skill: the decoder file `crates/raw/src/vendor/orfc.rs` no longer exists; the raw paragraph now says compressed ORF is preview-only and that existing ORF records are rechecked in the background.
- **HEIC evidence corrected:** the installed 0.21.1 binary's Rust symbols are mangled, so `strings` alone finds no `lightcraft_heif::*` names; `nm -gU | grep -i heif` finds 10 `lightcraft_heif` symbols (e.g. `decode_thumbnail`), so HEIC is enabled in the installed build. `packaging/macos/package.sh:65` builds with `lightcraft/heif`.
- **Safety behaviour changes** noted: `mask.exportEffects` refuses a photo original or XMP sidecar and writes atomically (`crates/engine/src/cmd/mask_effect_files.rs`); user-named files are read through an opened regular file under a byte cap (`crates/engine/src/read_file.rs`); raw/HEIF read budgets were tightened (`crates/raw`, `crates/heif`).
- **Survey and grid UI:** survey tiles fit the photos' shapes, centre an incomplete row and glide to new places (`crates/ui-egui/src/panels/compare/survey.rs`); the grid header shows "N selected" and cuts rather than clips an over-wide count (`crates/ui-egui/src/panels/grid.rs`).
- Shared libraries: TIFF/IFD moved out of the repo to `craft-tiff` in craft-libs (`Cargo.toml`, rev `3b310498…`); `craft-update` moved to rev `6e03f65bf…`; `crates/tiff` is gone.

## Method

- `git diff --stat v0.19.0..HEAD`: **235 files changed, +9,525/−3,929** (the shallow checkout still carries the v0.19.0 tree, so the tree diff is authoritative; the compare-API summary in the context file said 235 files).
- Engine ids: for every `crates/engine/src/cmd/**/*.rs` file at each tag, cut the content at the first `#[cfg(test)]`, then extract `cmd!(` ids with `perl -0777 -ne 'while(/cmd!\(\s*(?:query\s*)?"([^"]+)"/g)'`; sort and `comm` the two sets. 365 -> 368, only the three `lensBlur.*` ids added. 39 `specs()` extend calls.
- UI ids: `UI_COMMANDS` rows in `crates/ui-egui/src/menus/ui_commands.rs` extracted with `^\s+\("([^"]+)"`; 194 -> 195. Language rows counted the same way (18).
- MCP helpers: `crates/mcp/src/tools.rs` `helper_tools` — 17 `tool(` calls before `if has_ui`, 11 inside; resources counted from the seven `lightcraft://` constants in `crates/mcp/src/server.rs`.
- CLI: 11 dispatch arms (excluding `--version`/`--help`) in `apps/lightcraft-cli/src/main.rs`; `git diff` shows the file unchanged since v0.19.0.
- Other counts: import extensions from `EXTENSIONS` (39), export formats from `enum ExportFormat` (10), named controls from `controls!` rows including the three one-line `lensBlur` rows (125), indexed controls from `INDEXED` ids (10), presets from `p(` rows (41), develop profiles from `ProfileInfo` rows (22), camera profiles from `BUNDLED` (10), spectral matrices from `Camera {` (52), sections from `enum Section` (17), raw coverage from sums of `docs/raw/coverage.tsv` column 5 (557/665/187/37 = 1,446), parity from the generated `<!-- /parity:summary -->` line.
- Every path cited by the previous SKILL.md was existence-checked against HEAD (129 backtick tokens): only `crates/raw/src/vendor/orfc.rs` was really gone. Line anchors that moved were re-grepped.
- Installed bundle read-only: `Info.plist` `CFBundleShortVersionString`/`CFBundleVersion` 0.21.1, bundle id `ai.storyteller.lightcraft`, no `CFBundleDocumentTypes`; `--version` prints `lightcraft 0.21.1`; no `lightcraft-cli` inside the bundle or on `PATH`. The GUI was never launched.

## Unchanged

- Import extensions **39**, export formats **10**, built-in presets **41**, develop profiles **22**, bundled camera profiles **10**, spectral matrices **52**, interface languages **18** — all explicitly re-measured at v0.21.1 (`git diff` shows those source files unchanged since v0.19.0).
- MCP helper tools **17 headless / 28 connected**, resources **7**; control channel **29 callable method names**, loopback/no-auth, 16 connections, 4 MiB lines; CLI subcommands **11** (`run`, `mcp`, `render`, `snapshot`, `commands`, `merge`, `synth-merge`, `controls`, `denoise-serve`, `calibrate`, `bench-cull`).
- The catalog/journal/lock model, import modes, XMP sidecars, print `.lcprint` templates, contact sheet, slideshow PDF/JPEG/AV1 export, merge (HDR/pano), Apple Photos, face/focus models and the web build's automation surface were not changed by this delta and were carried forward after path checks.
- No `references/` directory (the skill is one file); `agents/openai.yaml` display name and short description remain accurate.

## Known gap in this round

- This is a pin-and-verify refresh, not a fresh deep audit: untouched claims were carried forward after path and id checks. The GUI was not launched (round rule).
- Lens Blur, crystal grain, process V8 and the Lightroom backup import were read from code and the project's own docs, not exercised on files or pixels. Lens Blur is P2 partial by the project's own checklist; do not present it as a depth-map bokeh tool.
- MCP totals are derived statically from `helper_tools` and the measured command counts, not captured from a running `tools/list`.
- Whether a specific raw decodes can only be settled file-by-file; the per-model table is evidence, not a guarantee. Compressed ORF is now preview-only, and the withdrawal note says edits may look different when the camera JPEG replaces sensor data.
