# DeckCraft — evidence ledger (tag v0.20.0)

Audit basis: this checkout is tag **`v0.20.0`**, commit **`99f845c691382f9d6e38d224cd19b617ac49096d`**
— `git rev-parse HEAD` in the pinned checkout confirms it, and the tag `v0.20.0` points at it.
Inspection date **2026-12-03**. The previous release this skill described was **v0.19.1**
(`4a980c33ddf37eb64157777fcaeab6d19baa5878`). The clone is shallow and squashed at each tag (only
`v0.19.1` and `v0.20.0` are present here), so the tag-to-tag diff is the evidence, not a commit list.
The installed DeckCraft bundle is version **0.20.0**, bundle `ai.storyteller.deckcraft`, universal
x86_64+arm64, Developer ID signed and notarized; its binary prints `deckcraft 0.20.0`. The GUI was never
launched; only `--version`/`--help` were run, and both exit before eframe starts
(`apps/deckcraft/src/main.rs`).

v0.19.1 → v0.20.0: **129 files changed, +4 286/−1 072** (`git diff --shortstat v0.19.1..HEAD`).
No id set moved: 329 command ids, 57 shortcuts, 52 UI commands, 12 CLI subcommands, 25 control methods
(+2 aliases), 25 MCP tools, 49 transition rows, 107 animation entries, 8 themes, 11 layouts + `Custom`,
183 shape presets, 28 chart types, 45/9/17 SmartArt, 6 starters, 70 icons, 40 warps, 48/54 patterns,
28/62–12/12/15 3-D presets and 13 date formats are identical at both tags. The delta is the framework
runtime, one craft-libs pin for every crate, and behaviour fixes (text tab stops, chart legend keys,
hidden media, nightly profile hardening).

## CLI availability (from the round's release probe)

The ArtCraft Launcher installs `DeckCraft.app` only; `deckcraft-cli` is a separate release asset, so a
launcher-only install has no `deckcraft-cli` on `PATH`. Measured for this round:

| Fact | Measured value |
|---|---|
| Release asset | `deckcraft-cli-0.20.0-macos-universal.zip` |
| Size | 91.8 MB — 96,301,900 bytes |
| `SHA256SUMS.txt` entry | `bf4bbf5e44cc6f764c6ef8b6c1aad1479e7ea10871177b0aee752aeeec567dc0  deckcraft-cli-0.20.0-macos-universal.zip` |
| Release URL | `https://github.com/storytold/deckcraft/releases/download/v0.20.0/deckcraft-cli-0.20.0-macos-universal.zip` |
| Bundle `find` result | `ls /Applications/DeckCraft.app/Contents/MacOS` → `DeckCraft`; `find "/Applications/DeckCraft.app" -name 'deckcraft-cli'` → no output (the bundle ships no CLI) |
| On `PATH` | `command -v deckcraft-cli` → nothing |

The checksum line comes from the release's `SHA256SUMS.txt` (5,076 bytes); the DMG asset is
`deckcraft-0.20.0-macos-universal.dmg` (`e820ee8f0d4cf938de1e759607a45e6361111c938eca1491c796d5825d6ead86`).
`deckcraft-cli` itself was not downloaded or executed here, so every count below is parsed from code at
the tag, not read back from `deckcraft-cli commands`; only the app binary's `--version`/`--help` were run.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 329 engine commands, ids unique, 329 `cmd!` sites (identical set at v0.19.1) | `cmd!(` extraction under `crates/engine/src/cmd/`; id sets diffed between tags = 0 added, 0 removed | implemented |
| 2 | Kind split 234 ordinary / 57 `noundo` / 38 `query` | kind prefix of each `cmd!` site | implemented |
| 3 | 57 commands carry a shortcut; 56 distinct strings; one collision (`Cmd+Shift+V`) | shortcut argument of each `cmd!`; `edit.pasteText` and `format.painterApply` both declare it | implemented |
| 4 | 52 `UI_COMMANDS` rows, 15 with shortcuts | `crates/ui-egui/src/lib.rs::UI_COMMANDS` (block byte-identical at both tags) | implemented |
| 5 | 25 MCP tools, same names at both tags | `tool(` name arguments in `crates/mcp/src/tools.rs` (file unchanged) | implemented |
| 6 | 25 control methods + aliases `ui.menu.invoke`, `command`; loopback only, no auth | top-level arms of `match req.method.as_str()` in `crates/ui-egui/src/control.rs` (unchanged file); `TcpListener::bind(("127.0.0.1", port))` in `apps/deckcraft/src/control_server.rs` | implemented |
| 7 | 12 CLI subcommands | `SUBCOMMANDS` in `apps/deckcraft-cli/src/help.rs` (unchanged file) | implemented |
| 8 | Workspace is 15 crates + 3 apps + `xtask` | `crates/` directories + `Cargo.toml` members; 15 crate directories | implemented |
| 9 | Every craft-libs dependency pins one revision, `8fa4db64…`; adds `craft-host`, `craft-keymap`, `craft-theme`, `craft-window` | `Cargo.toml` `[workspace.dependencies]` (was eight revisions at v0.19.1) | implemented |
| 10 | UI runs on craft-ui's framework runtime; document canvas is a Tab stop | `crates/ui-egui/src/framework.rs` (`install`, `install_headless`, `before_ui`), `crates/ui-egui/src/app/document_focus.rs`, `apps/deckcraft/src/main.rs`, `apps/deckcraft-web/src/web.rs` | implemented |
| 11 | 183 preset shapes / 40 warps, catalog in craft-libs and re-exported | craft-libs `8fa4db64…` `crates/drawingml/src/{preset/catalog,warp}.rs`; `crates/geom/src/lib.rs` re-exports `preset`/`warp` | implemented |
| 12 | A tab stop past the right margin clamps to the margin; a hanging indent's indent position is the first line's implicit stop (LTR only) | `crates/text/src/breaking.rs::tab_advance` + tests; `crates/text/src/layout.rs` (`hang`) | implemented |
| 13 | Audio with Hide During Show stays hidden while playing; hidden video shows its poster only while playing | `crates/model/src/lib.rs::MediaClip::hidden_during_show`; `crates/ui-egui/src/show/ui.rs::begin_slide` | implemented |
| 14 | Pie legend keys take each slice's `c:dPt` colour; line/radar legend keys draw a line with marker | `crates/render/src/chart.rs::{pie_slice_color, build_legend_items, Paint::Line}` | implemented |
| 15 | `.ppt`/`.pot`/`.pps` (97–2003) import leniently; no `.ppt` writer; encrypted refused | `crates/ppt/src/lib.rs::{sniff, import_checked}`, `crates/engine/src/cmd/file.rs::open_other`, `crates/ppt/src/convert.rs` | implemented (import only) |
| 16 | PPTX/POTX/PPSX read and write; `.potx`/`.ppsx` get their own main content types | `crates/pptx/src/lib.rs` (`export_as`) | implemented |
| 17 | `file.save`/`file.saveAs`/`run --save` refuse `.png`/`.jpg`/`.jpeg`; an unmapped extension still writes native bytes | `crates/engine/src/cmd/file.rs::save_bytes`, `format_for_path` | implemented |
| 18 | Handout `perPage` is exactly 1/2/3/4/6/9; PDF artwork is a raster image with a selectable text layer | `crates/engine/src/cmd/file.rs::pdf_options`; `crates/pdf/src/lib.rs` | implemented |
| 19 | Native `presentation.json` 256 MiB, 2 GiB a member, 4 GiB total, 100 000 items | `crates/format/src/lib.rs`; craft-libs `crates/deckcraft-format/src/lib.rs` (`MAX_MANIFEST`, `MAX_ENTRY`, `MAX_TOTAL_MEDIA`, `MAX_MEDIA_ITEMS`) | implemented |
| 20 | Save writes a hidden `.deckcraft.<pid>.<n>.saving`, checked against the write root | `crates/engine/src/io.rs::write_file` | implemented |
| 21 | A chart over the presentation budgets is kept verbatim and written back whole, shown empty | `crates/model/src/chart.rs::Chart.verbatim`; `crates/pptx/src/convert.rs`; craft-libs `crates/pptx/src/read/chart.rs::frame_chart` (4 000 000 points, 256 MiB decode), `crates/pptx/src/write/chart.rs` | partial (kept, not editable) |
| 22 | MCP `batch` and JSON-RPC batches cap at 1 000 entries and 64 MiB; MCP 2025-06-18 (+ 2025-03-26, 2024-11-05) | `crates/mcp/src/{server,tools}.rs`; craft-libs `crates/mcp-server/src/server.rs` | implemented |
| 23 | UI holds at most 16 live video decoders; a refused video plays sound only and retries | `crates/ui-egui/src/media.rs` (`MAX_VIDEO_FEEDS`, `new_feed`) | implemented |
| 24 | Photo-album editor caps at 48 items / 32 MiB per picture / 64 MiB total and refuses to replace a bigger album | `crates/engine/src/cmd/insert/album.rs` (`ALBUM_MAX_*`) | implemented |
| 25 | Web build installs `window.deckcraft` with 6 promise functions over the control methods | `apps/deckcraft-web/src/api.rs`; `packaging/web/README.md`; unchanged at this tag | implemented |
| 26 | 49 transitions / 107 animations (24/17/23/40/3); 8 themes × 4 variants; 11 layouts + `Custom`; 28 chart types; 45/9/17 SmartArt; 6 starters; 70 icons; 48/54 patterns; 28/62–12/12/15 3-D; 13 date formats | `crates/model/src/{anim,theme}.rs`, `crates/model/src/lib.rs::LayoutType`, `crates/model/src/chart.rs::ChartType`, `crates/engine/src/cmd/smartart.rs`, `crates/engine/src/templates.rs`, `crates/engine/src/icon_data.rs`, `crates/ui-egui/src/panels/fillui.rs`, `crates/engine/src/cmd/three_d.rs`, `crates/engine/src/cmd/insert/text_fields.rs` | implemented |
| 27 | English only, no string catalogue | no `locales/` directory, no i18n crate or dependency in `Cargo.toml` | not implemented (verified absent) |
| 28 | `.odp` not read; no `.ppt` writer; macros never run; password-protected decks refused; SVG/HEIC not drawn; PDF raster; no MP4/MOV export | `crates/engine/src/cmd/file.rs::open_other`, `crates/ppt/src/lib.rs::PptError`, `crates/engine/src/cmd/insert/picture.rs`, `crates/pdf/src/lib.rs` | not implemented (verified absent) |

## 2. Automation-surface counts: v0.19.1 → v0.20.0

| Surface | v0.19.1 | v0.20.0 | Change |
|---|---:|---:|---|
| Engine commands | 329 | **329** | unchanged (0 added, 0 removed) |
| `cmd!` sites | 329 | **329** | unchanged |
| Command kinds (ordinary/noundo/query) | 234/57/38 | **234/57/38** | unchanged |
| Engine shortcuts | 57 | **57** | unchanged (56 distinct; `Cmd+Shift+V` twice) |
| UI commands | 52 | **52** | unchanged (15 with shortcuts) |
| Control methods | 25 (+2 aliases) | **25 (+2)** | unchanged (27 accepted strings) |
| MCP tools | 25 | **25** | unchanged names |
| CLI subcommands | 12 | **12** | unchanged |
| Transitions | 49 | **49** | unchanged |
| Animations | 107 | **107** | unchanged |
| Chart types | 28 | **28** | unchanged |
| SmartArt / starters / icons / warps / patterns | 45-9-17 / 6 / 70 / 40 / 48-54 | same | unchanged |
| Themes × variants / layouts | 8×4 / 11+`Custom` | same | unchanged |
| Shape presets (9 categories) | 183 | **183** | unchanged (re-counted at the new craft-libs pin) |
| 3-D presets | 28-62 / 12 / 12 / 15 | same | unchanged |
| Date/time formats | 13 | **13** | unchanged |
| UI languages | 1 | **1** | unchanged |
| Workspace crates | 15 | **15** | unchanged |
| craft-libs pins | 8 revisions | **1 revision, `8fa4db64…`** | unified; adds host/keymap/theme/window |

## 3. Re-measured vs carried forward

- **Re-measured at v0.20.0 (2026-12-03):** every row of §2. Command ids and kinds were extracted at
  both tags with the same parser and diffed; MCP tool names were extracted at both tags and diffed; the
  `UI_COMMANDS` block was compared byte-for-byte. `crates/engine/src/cmd/`, `apps/deckcraft-cli/`,
  `crates/ui-egui/src/control.rs`, `crates/mcp/src/tools.rs`, `crates/model/src/anim.rs`,
  `crates/model/src/theme.rs`, `crates/ui-egui/src/panels/fillui.rs` (except one `ComboBox` line),
  `crates/engine/src/icon_data.rs`, `crates/engine/src/templates.rs` and
  `crates/engine/src/cmd/smartart.rs` are otherwise unchanged, so those counts cannot have moved.
  The 183/40 shape catalogues were re-counted in the cached craft-libs checkout at the pinned revision.
- **Carried forward after re-reading the code:** file-format bounds (PNG scale clamp 0.01–16, GIF
  16–3840 px / 0.1–600 s / ≤500 frames / ≤200M pixels, PDF dpi clamped 36–600 and 64M-pixel raster cap,
  native 256 MiB manifest / 2 GiB per member / 4 GiB total / 100 000 items), the media codec lists,
  MCP protocol revisions and 16 MiB frame/reply caps, the control-channel limits (256 MiB request line,
  16 clients, 64 queued, 600 s idle), and the slide-show key map. All were checked at `HEAD`.
- **Corrected in this round:** the previous skill said legacy `.ppt`/`.pot`/`.pps` were not read. They
  **are** read (`crates/ppt`, `open_other` dispatches on `deckcraft_ppt::sniff`), and that code exists at
  v0.19.1 too — this was a wrong carry-over, not a new capability. The old note that `docs/animation-parity.md`
  says 14 exits while the code has 23 remains true.
- **Confirmed rather than corrected:** animations stay **107**, shape presets stay **183** — a naive line
  count still reports 106 and 182 because `customPath` and `accentBorderCallout3` span several lines.

## 4. Uncertain / not verified

- No live command registry: `deckcraft-cli` is not installed on this machine and is not inside the `.app`,
  so every count is parsed from code, not read back from `deckcraft-cli commands`. Only the app binary's
  `--version`/`--help` were executed.
- GUI behaviour was not exercised (no window was opened). Presenter, slide-show, clipboard, updater,
  framework focus/Tab behaviour and web-page behaviour are code and documentation evidence.
- The web `window.deckcraft` API and the new framework runtime were not exercised in a browser or by hand;
  the 30 s timeout and 64 in-flight cap come from `packaging/web/README.md` and the shared craft-libs
  `web-api` contract, which was not audited in depth.
- `.ppt` import was not run on a real legacy deck; the claim is the crate's code and its test suite
  (`crates/ppt/src/tests.rs`), including the "opens a .ppt and Save asks for a new name" test.
- Whether PowerPoint opens a macro-enabled `.pptm` package through this reader was not tested; the
  statement in `SKILL.md` is limited to the sniffing rule and to the saved package being a plain
  `.pptx`.
- PPTX fidelity on real corporate decks remains unmeasured by the project (`docs/gaps.md`).
- External image paste on Windows (#1414) is still open and was not tested here.

## 5. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `docs/architecture.md` "202k lines of Rust in 24 crates" and "320 commands" | 15 crates and 329 commands |
| `docs/control-protocol.md` "16 MiB per request line" | 256 MiB (`apps/deckcraft/src/control_server.rs::Limits::default`) |
| `docs/animation-parity.md` "14 exit effects" | 23 (`crates/model/src/anim.rs::ANIMATIONS`) |
| `docs/target-app-parity.md` "the registry is 328"; `ROADMAP.md` "226 commands" | 329 |
| `docs/mcp.md` `batch` description | omits the 1 000-command / 64 MiB caps (`crates/mcp/src/{tools,server}.rs`) |
| `format.align` parameter doc "left\|center\|right\|justify\|justifyLow\|distributed" | also accepts `thaiDist`; `format.paragraph` accepts `centre`/`justifyLow` too |
| `docs/parity-checklist.md` new RFC-0052 `Headless` column | all rows `unknown` (0 yes, 0 no, 0 partial) — a work queue, not a capability claim (`xtask/src/parity.rs`) |

## 6. Count recipes (read-only)

```sh
git -C <clone> rev-parse HEAD                                   # 99f845c691382f9d6e38d224cd19b617ac49096d
git -C <clone> diff --shortstat v0.19.1..HEAD                   # 129 files changed, 4286 insertions(+), 1072 deletions(-)
grep -rho 'cmd!' crates/engine/src/cmd/ --include='*.rs' | wc -l  # 329
grep -rho 'noundo "' crates/engine/src/cmd/ | wc -l                # 57 noundo
grep -rho 'query "'  crates/engine/src/cmd/ | wc -l                # 38 query
awk '/pub const UI_COMMANDS/,/^\];/' crates/ui-egui/src/lib.rs | grep -cE '^    (\(|")'  # 52
grep -cE '^\s+tool\(' crates/mcp/src/tools.rs                   # 25
grep -oE 'name: "[a-z-]+"' apps/deckcraft-cli/src/help.rs | sort -u | wc -l  # 12
awk '/pub static TRANSITIONS/,/^\];/' crates/model/src/anim.rs | grep -cE '^\s+\("'   # 49
awk '/pub static ANIMATIONS/,/^\];/' crates/model/src/anim.rs | grep -c 'AnimClass::'  # 107
grep -c 'Icon {' crates/engine/src/icon_data.rs                  # 70
ls -d crates/*/ | wc -l                                          # 15 crates
/Applications/DeckCraft.app/Contents/MacOS/DeckCraft --version   # deckcraft 0.20.0
```

Command ids and kinds were parsed from every `cmd!(` call with a bracket-aware parser at both tags and
set-diffed; the shortcut count uses each call's fourth argument when it is `Some("…")`; MCP tool names
use the first string literal of each `tool(` call. The catalogue counts are in the pinned craft-libs
craft-libs checkout (`crates/drawingml/src/preset/catalog.rs`, `crates/drawingml/src/warp.rs`), not in this repo.
