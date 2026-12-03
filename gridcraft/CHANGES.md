# 2026-12-03 — v0.19.1 -> v0.20.0

Re-pinned: v0.19.1 (`476448d7d9f3a5f8e93fcf7d98b47fd52293fe7f`) -> **v0.20.0
(`fc9fd456b70041e7beced6d295085b83349c3ea3`)**, installed `GridCraft 0.20.0`
(`Info.plist` 0.20.0, bundle id `ai.storyteller.gridcraft`). `git diff v0.19.1..HEAD`:
**511 files, +59,871/−13,858 lines** (one release commit per tag, so the diff is the delta).

## Counts and command registry

- **Engine commands: 385 -> 391** (+6, none removed): `analysis.addSparklines`,
  `analysis.addTotal`, `chart.setValuesRange`, `data.validationList`, `insert.wordArt`,
  `wordArt.set`. Verified twice: source extraction from `command_specs()` and the shipped
  0.20.0 CLI's `commands --json` (391).
- **Catalog: 281/296 (94.9%) -> 282/296 (95.3%)**; `insert.wordArt` ("Decorative Text") is the
  one addition. The generated `docs/parity-checklist.md` now also reports headless reach:
  282 yes, 14 no, 0 partial, 0 unknown.
- **Chart kinds: 26 -> 28** (`LineStacked100`, `LineStacked100Markers`).
- **Shape kinds: 10 -> 11** (`WordArt`).
- **Worksheet functions: 513/523 by name, 504 working -> 514/523, 505 working**; `GETPIVOTDATA`
  landed (`crates/calc/src/pivotdata.rs`). 9 names remain absent, 9 are stubs. Live
  `functions --json` lists 516 including USDOLLAR and ECMA.CEILING.
- **Advertised UI-only command ids: 18 -> 23**: `ui.window.minimize`, `ui.window.maximize`,
  `ui.window.close`, `ui.window.beginResize`, `ui.selectionMode`. `ui.quickAnalysis` is a
  UI-only handler that the advertised array still omits (counted separately, not as 24).
- **Unchanged:** 22 MCP tools (same names), 3 resources, protocol `2025-06-18`, 12 CLI
  subcommands, 35 control method names in 30 arms, 72 shortcut bindings (+5 macOS overrides),
  413 key-tips, 19 interface languages, 14 `check` categories, 9 Backstage pages, 3 samples.
- New measured details: 24 paper sizes (`crates/model/src/paper.rs`), 10 WordArt presets,
  2,000-page / 4,000,000-primitive / 512 MiB print budgets.

## Control channel, MCP and CLI

- **Control auth is unchanged**: token required, 16-character minimum, 10 s to authenticate,
  4 KiB first line, 16 waiting connections, 64 MiB later lines. New: a **nightly profile uses
  its own token root** (`set_token_root`, `crates/mcp/src/control_auth.rs:71-105`;
  `apps/gridcraft/src/main.rs:401-409`), so nightly and stable can never authenticate each
  other; the stable token path is unchanged.
- **MCP `--connect` now dials only loopback**: a non-loopback resolved address fails with
  `PermissionDenied` because the token travels in plain TCP (`crates/mcp/src/backend.rs:56-65`).
  Tools, resources, protocol and the 16 MB message cap are unchanged.
  `crates/mcp/src/server.rs` was rewritten onto the shared `craft-mcp-server` crate (behaviour
  verified live).
- **CLI: still 12 subcommands**, but `--help`/`-h`/`help` now prints usage (not a subcommand),
  and `--launch-profile`/`--profile-root` are refused with **exit 2** because they belong to the
  desktop app (`apps/gridcraft-cli/src/main.rs`). `run`/`--script` JSON lines now reject unknown
  keys (`{"command": …, "args": …}` used to run with no params and exit 0, #2256); `id` is an
  accepted alias for `command`.

## Automation and features added

- **WordArt**: `insert.wordArt` / `wordArt.set` (10 presets, 1,000-character text cap); saved as
  a text box with Excel's `textNoShape` marker and read back as `ShapeKind::WordArt`.
- **Quick Analysis**: `analysis.addTotal` and `analysis.addSparklines`, plus the Ctrl+Q
  (Control+Q on macOS) 5-tab popup and the `ui.quickAnalysis` handler.
- **Chart data editing**: a selected chart outlines its names/categories/values; dragging the
  values block's corners runs `chart.setValuesRange` (one undo step, series formatting kept).
- **`data.validationList`**: a cell's list-validation entries, searched like the in-cell
  dropdown (10,000 matches from 200,000 source cells).
- **UI-only window/selection commands**: `ui.window.minimize|maximize|close|beginResize` and
  `ui.selectionMode` (F8 extend, Shift+F8 add).
- **PDF Arabic**: harfrust shaping + Unicode bidi + embedded subset Type3 fonts with `ToUnicode`
  and logical `ActualText` (`crates/pdf/src/arabic.rs`); RTL sheet geometry mirrors in print.
  Verified by exporting a workbook with Arabic through the 0.20.0 CLI and finding a Type3 font
  object and the UTF-16BE `ActualText` string in the PDF. Devanagari/Thai still cannot export;
  CJK remains a non-embedded CID font.
- **Chart XML preservation**: an unedited embedded chart keeps its source chart part, style,
  colour and user-shape parts (`PreservedChart`, `crates/model/src/preserved.rs`;
  `crates/xlsx/src/passthrough.rs`), so options GridCraft does not model survive a save.
- **Print**: output bounded at 2,000 pages, 4,000,000 chart primitives and 512 MiB of image
  data; a page past the image budget prints without its pictures rather than failing.

## Formats and craft-libs

- File-format work moved onto shared craft-libs crates at **`8fa4db64a9bb943520259ea95331a303ba788f21`**:
  `craft-xls` (`.xls`), `craft-csv` (CSV/TSV, SYLK), `craft-opc` (OPC packages),
  `craft-offcrypto` + `craft-cfb` (encrypted workbooks), `craft-ods` (ODS), `craft-mcp-server`,
  `craft-xlsx`/`craft-xml`/`craft-drawingml`, `craft-math`, and **`craft-gridcraft-format`** for
  the native JSON workbook. `craft-behavior`/`craft-host`/`craft-keymap`/`craft-theme` joined
  `craft-print`, `craft-window` and `craft-update` at the same rev. egui 0.37 fork moved to
  `b9770908e0f304896f9658d239a7b29cf8af1564`, winit to `a517b3846ee8457d84ee4975110bfda6797c44dc`.
- **`.xls` import is deeper**: cell formatting (fonts, fills, borders, alignment), data
  validation, widths/heights, print areas/titles and display settings now map onto the model;
  conditional formats are read then dropped with a warning. Charts, pictures, comments,
  hyperlinks and freeze panes are still not imported. (No `.xls` corpus was available to
  exercise this.)
- **ODS import** now includes displayed text; cached formula results still become constants.
- **Native JSON** (`.json`/`.scjson`) is a real read/write format through
  `craft-gridcraft-format`, with byte-for-byte golden tests and macros kept — no longer a debug
  serde dump.
- Save refusals, encryption read-only, macro non-execution, hard caps and the `check` contracts
  are unchanged.

## Corrected from the previous skill

- **`insert.pivotChart` exists — and already existed at v0.19.1.** The previous SKILL said
  "there is no Insert ▸ PivotChart command" in two places. The command, its catalog entry and
  its key-tip are present at both tags. Corrected in *Capabilities* and removed from the
  PivotTable limitation.
- **PDF Arabic** was described as impossible ("no glyphs … no bidi"). It is now shaped,
  embedded and mirrored; the limitation text was rewritten and the Devanagari/Thai limitation
  kept.
- **`.json`/`.scjson`** was described as a "debug serde dump"; it is a first-class native
  workbook format with golden tests.
- **`.xls` formatting** was described as not imported; fonts/fills/borders/alignment and
  validation now are.
- **PivotTable filter wording** kept: `pivot.filter` still selects labels only, while sheet
  AutoFilter supports Top-N/custom/above-average (as before).

## Carried forward unchanged (re-verified paths)

- Token authentication and its limits; control method name/arm counts; command-id passthrough;
  72 shortcut bindings and 413 key-tips; 19 languages; 22 MCP tools/3 resources/protocol; the
  16 MB MCP cap and 30 s remote timeout; the 30 s `window.gridcraft` promise budget.
- 14 `check` categories, 9 Backstage pages, 3 samples, 100,001-row HTML cap, 512 MiB CSV cap,
  64 MiB per-page SVG budget, chart point budgets (100,000/series, 2,000,000/chart, 16
  trendlines), XLSX package caps (512 MB part, 1 GB total, 2 GB read).
- Python cells storage-only, macros never executed, encryption read-only, slicers/timelines not
  saved, no Power Query/data model, regional formats unwired, single-threaded recalc, chart and
  PivotTable depth gaps, accessibility coverage.
- Stale-doc list refreshed: README still 89%, `docs/target-app-parity.md` still 281/296 and
  "321 command ids", `docs/gaps.md`/`docs/ui-parity.md` still 59 shortcuts, `docs/cli.md` still
  says `.xls` imports no fonts/fills/borders, `docs/feature-names.md` still calls WordArt
  pending, and the control-protocol method table omits the new UI-only commands.

## Method

- Read-only audit: `git show`/`git diff`/`git grep`, file reads, and the installed bundle's
  `--version`. No build, no GUI launch, no checkout modification.
- One count script (in `evidence.md` §5) run at `HEAD` and `v0.19.1`; id sets compared as sets.
- The released `gridcraft-cli-0.20.0-macos-universal.zip` (21,049,868 bytes,
  SHA-256 `bc35bdc767ee4e058688d4c96b70946163bfb2ed5aea009af6d9521d2b14f9cd`) was
  checksum-verified and used headlessly for live counts (`commands --json` 391, `functions
  --json` 516, MCP `tools/list` 22, `resources/list` 3, `prompts/list` empty), a WordArt +
  Quick Analysis + Arabic-PDF + JSON round-trip, a PivotTable + `GETPIVOTDATA` evaluation, and
  `sandbox-check` (exit 0 on this Mac).
- Every repo-relative path cited in `SKILL.md` was resolved against `HEAD`.

## Known gaps in this round

- No GUI launch: dialog/visual behaviour and the new UI-only commands are code-derived.
- No `.xls`/`.xlsb`/`.ods` corpus: import depth is adapter-read, not exercised.
- No Excel run: the COM harness result (24/25 synthetic) is project-reported.
- Arabic PDF verified by PDF object inspection (Type3 + ActualText), not by viewing pages.
- Chart outline dragging and RTL PDF mirroring rest on code and repo tests, not observation.
- Nightly channel and `window.gridcraft` were not run.

---

# GridCraft — changes: 2026-11-12 round and 2026-11-15b CLI round

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## 2026-11-15b — CLI availability and install

`gridcraft-cli` used to be introduced with "The bundle ships no CLI. Install with `cargo install
--path apps/gridcraft-cli` from a source checkout, or the release zip" — a cargo-first instruction
for a machine with no Rust toolchain. The bundle finding is confirmed: the `.app` holds only
`GridCraft` (`find "/Applications/GridCraft.app" -name 'gridcraft-cli'` returns nothing), nothing is
on `PATH`, and the CLI is published as `gridcraft-cli-0.19.1-macos-universal.zip` (16,006,487 bytes
/ 16.0 MB; `SHA256SUMS.txt` line
`7c2895ebad0bbd92b65c622ba7e22ada56e0498065dfdbd433111ba1e225eb8a`). *How to operate* now carries
the uniform **Getting the CLI** block (PATH check, bundle check, then the
download/checksum/unzip/`install -m 0755`/`--version` recipe), and cargo appears only as the
developer path. Proved end to end on this asset — checksum matched, the installed binary printed
`gridcraft-cli 0.19.1`, and `commands --search chart` listed 16 commands; the full output is in
*evidence.md*, which gains a **CLI availability (measured 2026-11-15)** block.

Re-pinned: v0.17.0 (`a6a6a49`) -> v0.19.1 (`476448d`, installed `GridCraft 0.19.1`).

## Corrected / re-measured

- **CLI subcommands: 11 -> 12.** `sandbox-check` is new (`apps/gridcraft-cli/src/sandbox_check.rs`, dispatch in `apps/gridcraft-cli/src/main.rs`). The previous count listed the eleven known names inside the regex; it could not see a new subcommand. The count is now taken from the `Some(…)` dispatch arms of `main()` (12: `info`, `convert`, `eval`, `cat`, `run`, `check`, `sandbox-check`, `commands`, `functions`, `mcp`, `send`, `version`), and the script prints the names so the set is auditable.
- **Every other headline count re-measured and unchanged at v0.19.1:** 385 engine commands (id sets compared between tags: +0/−0), 281/296 catalog ids, 22 MCP tools (same 22 names), 35 control method names in 30 arms, 18 UI-only ids, 72 shortcut bindings (+5 macOS overrides), 413 key-tip sequences, 19 languages, 26 chart kinds, 513/523 worksheet functions (504 working), 3 MCP resources, 14 `check` categories, 9 Backstage pages, 3 samples, 10 shape kinds. Each sentence in `SKILL.md` now says "unchanged at v0.19.1" rather than leaving the v0.17.0 figure undated.
- **Text section rewritten.** The previous "no complex shaping (Arabic, Devanagari, Thai) and no bidi; text stays LTR inside its box" is now false for Arabic and other right-to-left text: cells carry a per-cell reading direction (`ReadingOrder`), egui shapes with harfrust and lays out with `unicode-bidi`, and Arabic faces joined the fallbacks. New text distinguishes what landed (Arabic bidi/shaping, editing navigation, cell direction, CJK baseline) from what did not (no Arabic UI catalog or mirrored shell, Devanagari/Thai unverified, PDF still has no Arabic glyphs and no bidi).
- **New surfaces added to the skill:** `crates/sandbox` and `gridcraft-cli sandbox-check` (Landlock ABI 3 + seccomp on Linux, `sandbox-exec` on macOS, canary check, exit 0/1/2, launcher exit 97); `window.gridcraft` page API in the web build (`request`/`execute`/`commands`/`docInspect`/`uiInspect`/`screenshot`, 30 s timeout); cell reading direction via `home.formatCells`; `B1`/`B2` calendar prefixes (Hijri) and Excel-exact 15-significant-digit rounding; legacy array formulas read with implicit `@`; lookup onto a blank target kept blank (#374); chart budgets (100,000 points/series, 2,000,000 per chart, 16 trendlines); MCP 16 MB message cap; 64 MiB SVG budget for one HTML page's charts; equations' input caps.
- **Regional formats deliberately not claimed.** `crates/core/src/region.rs` (CLDR separators, month names, date order, currency) and `Workbook::region` exist, but no Options page, command or format path reads them; the skill lists this as groundwork and warns against promising localized typing/display. Its `(Options › Region)` comments describe a page that does not exist.
- **Catalog labels corrected in the model:** pending SmartArt and WordArt entries are labelled **Diagram** and **Decorative Text** while keeping the ids `insert.smartArt`/`insert.wordArt` (`docs/feature-names.md`). No count changes.
- **`.xls` import re-read:** every `.xls` formula is legacy and now goes through the implicit-`@` reading; duplicate sheet names are refused; a shared formula whose text exceeds the text budget stops shared-formula expansion for the workbook. The documented import depth (values, formulas, formats, merges, sizes, names, display settings; no fonts/fills/borders/charts/pictures/comments/CF/validation/hyperlinks/freeze panes) is unchanged.
- **Stale-prose list refreshed:** README still says 89%, `docs/target-app-parity.md:58` still says 321 command ids, `docs/gaps.md` still says 59 shortcuts, and `docs/gaps.md` §5 now carries both an updated and an obsolete "Missing/Evidence" pair after the Arabic merge; `docs/control-protocol.md` still documents token authentication correctly.
- **`--version` example updated** from `GridCraft 0.17.0` to **`GridCraft 0.19.1`**; the audit basis, Sources section and shared-code pins were re-pinned (craft-libs `6e03f65b…`, `craft-web-host`/`craft-web-api` `fd5e2feff…`, egui fork unchanged at `6d518fc7…`).
- **Two older delta paragraphs kept, one folded.** `SKILL.md` now carries v0.17.0 → v0.19.1 plus the v0.16.0 → v0.17.0 and v0.15.0 → v0.16.0 history; the v0.14.2 → v0.15.0 paragraph moved to the folded history below.

## Method

- `git diff v0.17.0..HEAD` in the read-only checkout: **238 files changed, +18,427/−1,483 lines** (the checkout keeps one release commit per tag, so the diff — not a commit count — is the delta evidence). HEAD verified as `476448d7d9f3a5f8e93fcf7d98b47fd52293fe7f` = tag `v0.19.1`; the installed bundle's `Contents/Info.plist` and `--version` output match 0.19.1.
- One count script (embedded in `evidence.md` §5) run at `HEAD` and at `v0.17.0` via `git show <ref>:<path>`: engine `cmd!` ids plus explicit `CommandSpec` ids, catalog ids ∩ registered ids, `tool(` calls, the `main()` dispatch arms, `handle()` arms, the "ui" array, non-`None` shortcut arguments, `keytips.json`, `Language::ALL`, `ChartKind`, and the `f!` ∪ `SPECIAL_FUNCTIONS` name set. Its output is reproduced verbatim in `evidence.md`.
- Command id sets were compared between the tags with the same extraction, so "+0/−0" is a set operation, not an impression. MCP tool names were compared the same way (22 identical names).
- New claims were traced into the delta, not taken from release notes: the sandbox (`crates/sandbox/`, `docs/sandbox.md`, `xtask/src/layers.rs`), `window.gridcraft` (`apps/gridcraft-web/src/api.rs`, `packaging/web/README.md`), reading direction (`crates/model/src/style.rs`, `crates/xlsx/src/styles.rs`, `crates/ui-egui/src/text_direction.rs`), Hijri and rounding (`crates/numfmt/src/{calendar,decimal}.rs`), legacy arrays (`crates/xlsx/src/array_formula.rs`), chart budgets (`crates/chart/src/resolve.rs`), MCP cap (`crates/mcp/src/server.rs`), SVG budget (`crates/engine/src/chart_svg.rs`).
- Every repo-relative path cited in `SKILL.md` was resolved against the checkout; one malformed reference (`:xls.rs:253`) was fixed to `crates/xlsx/src/xls.rs:253`. The regional-format claim was demoted after a grep found no consumer of `Workbook::region`.
- Read-only discipline: `git show`/`git diff`/`git grep`, file reads, and the installed binary's `--version`. No build, no GUI launch, no checkout modification.

## Unchanged

- **385 engine commands**, **281/296 catalog ids**, **22 MCP tools**, **3 MCP resources**, `prompts/list` empty, protocol `2025-06-18`, 30 s remote timeout.
- **35 control method names / 30 arms**, the token requirement (≥16 characters, 10 s, 4 KiB first line, 16 waiting, 64 MiB lines) and the queue/UI limits.
- **18 UI-only ids**, **72 shortcut bindings** (+5 macOS overrides), **413 key-tips**, **19 interface languages**, **26 chart kinds**, **513/523 functions (504 working)**, 9 error stubs, 9 Backstage pages, 3 samples, 10 shape kinds, 14 `check` categories.
- Hard caps (512 MB part, 1 GB package, 2 GB read, 100,001 HTML rows, 512 MiB CSV, 16M array cells) and save semantics (only `.xlsx`/`.json` clear the dirty flag; `.xls/.xlsb/.ods/.slk` writes refused).
- Import depth for `.xls`/`.xlsb`/`.ods`/`.slk`, encryption read-only, macros never executed, Python cells storage-only, slicers/timelines not saved, no Power Query/data model, chart/pivot gaps, accessibility coverage.
- Sections whose code path and counts did not move were path-verified at this tag and carried forward; no claim was silently re-dated.

## Known gap in this round

- No GUI was launched, so dialog/visual behaviour is code-derived, not observed. No Excel run and no real-world corpus: "opens in Excel without a repair prompt" remains unproven.
- `gridcraft-cli` is not installed on this machine, so `sandbox-check`, `check` and `run` were not executed; the sandbox claims rest on `crates/sandbox` and `docs/sandbox.md`, and the CLI claims on the dispatch code.
- `window.gridcraft` was not exercised in a browser; the shared `craft-web-api` default (30 s timeout) was read in craft-libs, not observed.
- Arabic shaping/bidi was not observed on screen; it rests on the renderer, the bidi/editing tests and `docs/localization-parity.md`. Screen-reader behaviour in bidi text is unverified by the project itself.
- The checkout carries only the v0.17.0 and v0.19.1 tags, so the intermediate v0.18.0/v0.19.0 boundaries cannot be attributed; the diff is the aggregate delta.
- Accessibility-tree coverage, PDF glyph coverage beyond the new Arabic note, and `.xlsb`/`.ods` import depth were carried from the previous audit rather than re-exercised.
- Formats are enumerated from `FileKind` and the save/export paths rather than counted as a headline number; UI-only ids are counted from the advertised list, not from every handler in `crates/ui-egui/src/app/commands.rs`.

## Folded history

### v0.14.2 → v0.15.0 (folded out of `SKILL.md` this round)

A compatibility wave with no command-registry change: `.xls` files give up cell formatting but keep font family and charset; xlsx writes `_xlfn.` prefixes for STOCKHISTORY/TRANSLATE/DETECTLANGUAGE; workbook view settings survive an open + save; a Google Sheets `_xlfn._xlws.DUMMYFUNCTION` wrapper opens as the original formula; CSV/text detect each column's date order; formula edges match Excel (YEARFRAC basis 0, MOD, NUMBERVALUE, PERCENTRANK); `range.setValues` takes `parse: false` with a `converted` report; a locked cell's edit is refused before a draft can block Save.

### v0.14.0 → v0.14.2 (folded in the previous round)

A macro system landed: Automate ▸ Record Macro (name, one-letter shortcut alone or after Ctrl+Shift, description), a Macros dialog with Trust Scripts for file-loaded scripts, a macro step editor with a debug bar and grid overlays, the `macro.*` engine commands, macros persisted into `.xlsx`, a save that refuses a macro that skipped the check, dry-run journaling and undo-group rollback. Also in that wave: CSV export `values: true` writes raw values, password-protected workbooks open again (hash-size integrity key), Ctrl+Arrow data-edge jumps during formula pointing, print outputs checkbox cells as boxes, structured references print as `@`-prefixed columns in double brackets, a status-bar statistic copies its value on click, the control channel enforces its 10 s token deadline and caps waiting connections, and a large function-parity wave (YEARFRAC basis 0, MOD, NUMBERVALUE, PERCENTRANK, IMSQRT, HYPERLINK, UNICHAR, base conversions, F/T/BINOM/BETA edges).
