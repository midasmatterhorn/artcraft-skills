# DeckCraft — changes: 2026-11-28 round and earlier rounds

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## 2026-11-28 — v0.19.1 refresh

Re-pinned: v0.18.1 (`7cc73ab`) → **v0.19.1** (`4a980c3`, installed `deckcraft 0.19.1`). 344 files (+18,818 / −74,298).

**No registry moved**: 329 command ids (234/57/38), 52 UI commands, 12 CLI subcommands, 25 control methods (+2 aliases), 25 MCP tools, 49 transitions, 107 animations — all re-measured identical at both tags. The wave is the craft-libs migration: workspace 20 → 15 crates; H.264/HEVC/VP9/AV1 decode via `craft-video` (`010702ee…`), WMF/EMF/EMF+ via `craft-metafile` (`f428c3d3…`), the 183-preset shape gallery and 40 warps via `craft-drawingml` (`8048f8ef…`, re-counted at the pin), with the in-tree crates kept as re-exporting facades.

Behaviour written in: `shape.merge` refuses a shape inside a group; `arrange.ungroup` frees a nested group; `edit.duplicate` copies a grouped shape into its group; Forward Delete removes a whole grapheme cluster; paragraph builds inferred when `bldP` does not disable them; series-level chart `dLbls` delete honoured; Arabic Letter Mark in direction detection; Diagram/Decorative Text naming. The stale-docs list keeps control-protocol (16 vs 256 MiB) and architecture.md (24 crates vs 15, 320 commands vs 329).

CLI asset re-measured: `deckcraft-cli-0.19.1-macos-universal.zip`, 96,186,280 bytes, SHA256SUMS line `1285b148…`.

## Earlier rounds

## 2026-11-15b — CLI availability and install

The launcher installs `DeckCraft.app`, which contains no `deckcraft-cli`
(`find "/Applications/DeckCraft.app" -name 'deckcraft-cli'` returns nothing), and nothing is on
`PATH`. The old *Check what is installed* subsection mixed the app binary's `--version` with
"download/unzip it, build it with `cargo build --release -p deckcraft-cli`". That subsection is
replaced by the uniform **Getting the CLI** block — `command -v` first, the bundle check (verified
empty), then a user-local install of `deckcraft-cli-0.18.1-macos-universal.zip` (94,288,920 bytes /
94.3 MB; `SHA256SUMS.txt` line
`10992f73c88a4c0361dd0fec3a4d7490731ffb3ea9658ee2274b396e3341af00`) with checksum verification,
`install -m 0755` into `~/.local/bin` and the `PATH` export. The app binary's `--version`/`--help`
note moved into *Launch*; cargo is the developer path only. The end-to-end proof (download,
checksum against `SHA256SUMS.txt`, unzip, `install -m 0755`, `--version`) is in *evidence.md*, which
gains a **CLI availability (measured 2026-11-15)** block.

Re-pinned: v0.16.0 (`a3e2254d3de32ed1718f156f070b54a34b949b54`) -> v0.18.1 (`7cc73ab1895ed2e30c8afbcada20c70b9ea0a440`, installed `deckcraft 0.18.1`).

## Corrected / re-measured

- **Workspace 24 -> 20 crates.** `crates/opus`, `crates/ogg`, `crates/isobmff` and `crates/matroska` are deleted; the Opus decoder and the Ogg, MP4/MOV and Matroska demuxers now come from craft-libs (`craft-audio`, `craft-media`), pinned at `75895c0321d8cb6e175a42466cba050352b117c5`. The video decoders (`h264`, `hevc`, `vp9`, `av1`) and `bitstream` stay in-tree. `docs/architecture.md` still says "24 crates" — new doc drift, recorded in `evidence.md`.
- **Every automation count re-measured and unchanged at v0.18.1:** 329 engine command ids on 329 `cmd!` sites (234 ordinary / 57 `noundo` / 38 `query`; the id sets diffed between `v0.16.0` and `HEAD` are identical, 0 added and 0 removed), 57 engine shortcuts (56 distinct strings; `Cmd+Shift+V` is still the one collision), 52 UI commands (15 with shortcuts), 12 CLI subcommands, 25 control methods plus the aliases `ui.menu.invoke` and `command`, 25 MCP tools (same names at both tags), 49 transitions, 107 animations (24/17/23/40/3), 28 chart types, 45/9/17 SmartArt, 8 themes x 4 variants, 11 layouts + `Custom`, 183 shape presets, 6 starters, 70 Lucide icons, 40 warps, 48/54 pattern fills, 28/62 cameras with 12 bevels, 12 materials and 15 light rigs, 13 date/time formats, 1 UI language.
- **New web automation surface.** The web build installs `window.deckcraft` (craft-web-api): `request`, `execute`, `commands`, `docInspect`, `uiInspect` and `screenshot`, each a Promise over the same control-channel methods (`apps/deckcraft-web/src/api.rs`; `packaging/web/README.md`). Calls reject after 30 s; the shared crate also caps calls waiting at once at 64 (the craft-libs `web-api` crate, not audited here). The skill now names this as a fourth automation surface, scoped to the page.
- **Validation corrected/tightened.** `shape.adjust` and `shape.quickStyle` now reject a negative or fractional `index` instead of silently using 0/1 (`crates/engine/src/cmd/shape/appearance.rs`); `format.paragraph` now rejects an unknown `align` name instead of silently left-aligning, and accepts `centre` and `justifyLow` as synonyms (`crates/engine/src/cmd/format/paragraph.rs`). `shape.lock` no longer toggles a child twice when its group is also in the same `ids` list (`crates/engine/src/cmd/shape.rs`).
- **PPTX round-trip gains.** `a:scene3d`, `a:sp3d` and `a:flatTx` on a text body and a group's `p:grpSpPr` are kept as raw XML (64 KiB cap, element-name validated on write: `crates/model/src/text.rs`, `crates/pptx/src/read/{dml,shapes}.rs`, `crates/pptx/src/write/{dml,shapes}.rs`). SmartArt whose `dgm:dataModel` has no parent-child `cxn` now keeps its node text in `ptLst` order instead of dropping it (`crates/pptx/src/dgm.rs`). A chart past the presentation budgets is kept as its original part (`Chart.verbatim`) and written back whole rather than dropped (`crates/pptx/src/read/chart.rs`, `crates/pptx/src/write/chart.rs`).
- **Updater and Flatpak (the v0.18.1 headline fix).** A ready update installs at exit (`apps/deckcraft/src/main.rs::on_exit` → `start_pending_update`), and both Flatpak manifests add `--talk-name=org.freedesktop.Flatpak` so the shared updater can inspect and update the installation (`packaging/linux/flatpak/`).
- **New budgets that change behaviour:** presentation-wide chart limits of 4 000 000 points and 256 MiB of chart decode bytes (per chart 1 000 000 points); MCP `batch` and JSON-RPC batches cap at 1 000 entries and 64 MiB of gathered results (`crates/mcp/src/{tools,server}.rs`); the UI holds at most 16 live video decoders, more videos play sound only (`crates/ui-egui/src/media.rs`); the photo-album editor seeds at most 48 items / 32 MiB per picture / 64 MiB total and refuses to replace an album larger than that instead of deleting the rest (`crates/engine/src/cmd/insert/album.rs`).
- **Doc drift refreshed.** `docs/architecture.md` says 320 commands and 24 crates (code: 329 and 20); `docs/mcp.md` does not mention the new batch caps; `docs/control-protocol.md` still says 16 MiB per request line (code: 256 MiB); `docs/animation-parity.md` still says 14 exits (code: 23); `docs/target-app-parity.md` still says 328 commands; `ROADMAP.md` still cites 226; the `format.align` parameter doc still omits `thaiDist`, and `format.paragraph`'s omits its align values entirely.

## Method

- `git diff --shortstat v0.16.0..HEAD` = **121 files changed, +2 939 / −7 950**. The checkout is shallow and squashed at each tag (only `v0.16.0` and `v0.18.1` exist), so the tag-to-tag diff — not a commit list — is the evidence for the delta.
- Command ids and kinds were parsed from every `cmd!(` literal under `crates/engine/src/cmd/` at both tags with the same regex, then set-diffed (0 added, 0 removed). MCP tool names were parsed from `tool(` lines in `crates/mcp/src/tools.rs` at both tags and diffed. The remaining registries were re-read at `HEAD` in the modules named in `evidence.md`; all were byte-identical between the tags (their files are unchanged).
- The installed bundle was inspected read-only: `Info.plist` (version 0.18.1, `ai.storyteller.deckcraft`), a universal x86_64+arm64 Mach-O, Developer ID signed and notarized, `spctl` accepted it. Only `--version` and `--help` were executed; both exit before any window. No GUI, build, test run or commit.
- All 84 repo-relative paths cited by the previous `SKILL.md` and `references/commands-and-formats.md` were re-resolved against this checkout: none is missing. Symbols named in the text were spot-checked (`save_bytes`, `pdf_options`, `cell_param`, `neighbour`, `scale_shapes`, `slides_to_outline`, `write_file`, `UI_COMMANDS`, `start_transition_preview`).

## Unchanged

- The id sets are identical at both tags: 329 commands, 57 shortcuts, 52 UI commands, 12 CLI subcommands, 25 control methods, 25 MCP tools, 49 transitions, 107 animations, 28 chart types, 45/9/17 SmartArt, 8 themes x 4 variants, 11 layouts + `Custom`, 183 presets, 6 starters, 70 icons, 40 warps, 48/54 patterns, 28/62/12/12/15 3-D presets and 13 date formats; UI language count stays 1 (English only).
- File-format rules and bounds carried forward after re-reading the code: `file.save` still refuses `.png`/`.jpg`/`.jpeg` and still writes native bytes for an unmapped extension; handout `perPage` is exactly 1/2/3/4/6/9; native `presentation.json` 256 MiB, 2 GiB per entry, 4 GiB total, 100 000 items; every read is a regular file of at most 2 GiB; the save sibling is still `.deckcraft.<pid>.<n>.saving`; PDF artwork stays raster with an invisible text layer; GIF export stays one frame per slide; no MP4/MOV export.
- Media formats stay the same set — MP3, AAC/M4A, ALAC, WAV, AIFF, CAF, FLAC, Ogg Vorbis, Opus; H.264, HEVC, VP9 and AV1 in MP4/MOV and WebM/Matroska — only the code that implements the Opus/Ogg/MP4/Matroska parts moved to craft-libs.
- The craft-libs pin is no longer one revision: `craft-media`/`craft-audio` at `75895c03…`, `craft-pdf`/`craft-update`/`craft-ui` at `6e03f65b…`, and the web app's `craft-web-api`/`craft-web-host` at `fd5e2fef…`.
- Folded out of `SKILL.md` (older than the two kept historical delta paragraphs): the **v0.13.1→v0.15.0** round added `slide.actions` (read-only action inspection, 328 → 329 commands), optional `x`/`y`/`w`/`h` on MCP `insert_chart`, custom motion-path points on `animation.add`/`animation.set`, and changed slideshow click targets, transition-index rejection, `format.highlight` validation, bullet Follow Text, layout/master placeholder formatting and word wrapping after `?`/`!`/`}`/`+`. Before that, the **v0.13.0–v0.13.1** fix/UX wave covered slide-background fill in Format ▸ Fill, drawn preset tiles, PowerPoint preset ids for Darken/Desaturate, the scrolling Add Animation menu, cursor-visible show setup, off-thread presenter preview, the PDF transparent-pixel backdrop, spelling bounds, variable-font Windows family names, `tickLblPos: none` and invalid-slide-index rejections in `file.export`/`file.render`/`slide.colorAt`/`animation.clear`/`design.applyIdea`/transition commands. Older still, the **v0.11.1-era** wave added `format.languageAll`, `slide.selectRange`, the Reuse Slides chooser, a units preference, Ctrl+wheel zoom, RTF fixes and PDF link/media hardening. All of these remain history, not current behaviour claims.

## Known gap in this round

- `deckcraft-cli` is not installed on this machine and is not inside the `.app`, so the live registry (`deckcraft-cli commands`) could not be read back: every count is parsed from code at the tag, and only the app binary's `--version`/`--help` were executed. No GUI was launched, so presenter, slide-show, clipboard, updater and web-page behaviour is code and documentation evidence, not observed behaviour. The web page API was not exercised in a browser, and the shared `craft-web-api`/`craft-web-host` crates were read only as contracts (not audited). PPTX fidelity on real corporate decks remains unmeasured by the project.
