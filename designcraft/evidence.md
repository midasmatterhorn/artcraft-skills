# DesignCraft — evidence ledger (tag v0.22.0)

Audit basis: this checkout is tag **`v0.22.0`**, commit
**`d1cedf0989c950dabd1204e6e343b40510f42feb`**. Inspection date **2026-12-03**. The installed
`DesignCraft.app` bundle reports `CFBundleShortVersionString 0.22.0`,
`DesignCraftBuildCommit d1cedf0989c950dabd1204e6e343b40510f42feb` and `CFBundleIdentifier
ai.storyteller.designcraft`; its bundled CLI prints `designcraft-cli 0.22.0`, the desktop binary
`designcraft 0.22.0`. The GUI was never launched. The previous pin was v0.21.1 =
`7470feae15b824534c842b7888952e63f6493003`; that ref is present in the same checkout and is the diff
base for every set comparison below.

v0.21.1 → v0.22.0 delta (from `git diff`, not release notes; **185 files, +13 745/−697**): registry
moves to **570 engine ids** (568; +2, none removed — `file.idmlLosses`, `links.relinkFiles`) and
**198 UI rows** (196; +2 — `view.linkBadge`, `view.storyEditorParagraphMarks`). The craft-libs pin is
unchanged (`33be35625e252cc4f06aa375b3b428521faea37d`), so format version **5** and the shared
`craft-designcraft-format` / `craft-mcp-server` / `craft-prepress` behaviour are unchanged. MCP stays
26 tools (name set identical) with two schema additions (`new_document.binding`, `ui_set.linkBadge`);
control stays 28 arms / 31 strings (`ui.set` gained `linkBadge`); the CLI stays 11 subcommands but
rejects the launcher's `--launch-profile`/`--profile-root`; hyphenation goes **10 → 11** languages
(Croatian); non-English interface languages stay 15.

## CLI availability (measured 2026-12-03)

The ArtCraft Launcher installs `DesignCraft.app`; `designcraft-cli` is not put on `PATH`. This app's
**bundle does ship the CLI**, beside the app binary — the download is only needed on a machine
without the app. Measured this round:

| Fact | Measured value |
|---|---|
| Release asset | `designcraft-cli-0.22.0-macos-universal.zip` |
| Size | 124,500,957 bytes (118.7 MiB) |
| `SHA256SUMS.txt` entry | `f960151bfabac87b6aa413a7ebe92722127db3c9ce2d02b2b6353627ef0e5680  designcraft-cli-0.22.0-macos-universal.zip` |
| Release URL | `https://github.com/storytold/designcraft/releases/download/v0.22.0/designcraft-cli-0.22.0-macos-universal.zip` |
| Bundle `ls` result | `ls /Applications/DesignCraft.app/Contents/MacOS` → `DesignCraft designcraft-cli` |
| Bundled CLI runs | `"/Applications/DesignCraft.app/Contents/MacOS/designcraft-cli" --version` → `designcraft-cli 0.22.0` |
| On `PATH` | `command -v designcraft-cli` → nothing (the bundle copy has to be linked, as `SKILL.md` step 2 says) |
| Live registry | `designcraft-cli commands` → **570** entries; both new ids present |

The install recipe (download, checksum compare, unzip, `install -m 0755`, `--version`) is the one in
`SKILL.md` › *Getting the CLI*; it was proven end-to-end in an earlier round on a smaller asset and
is unchanged apart from name, version and size. The 0.22.0 asset facts above come from the release
listing and `SHA256SUMS.txt`; the checksum was not re-downloaded this round (the bundle copy is the
one in use and it matches the tag).

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **570** engine command ids (568 at v0.21.1; +2, none removed) | Python scan of `cmd!(` in `crates/engine/src` (skipping the optional `query`/`noundo` keyword, first string literal): 571 sites at HEAD, one of them `test.nestedFailure` behind `#[cfg(test)]` in `crates/engine/src/cmd.rs:414`; live `designcraft-cli commands` = 570 | implemented |
| 2 | **198** UI command rows (196; +2) | `crates/ui-egui/src/menus/ui_commands.rs` `UI_COMMANDS`; added `view.linkBadge`, `view.storyEditorParagraphMarks` | implemented |
| 3 | **26** MCP tools, name set unchanged; `new_document` gained `binding`, `ui_set` gained `linkBadge` | `crates/mcp/src/tools.rs` `tool_definitions` (26 `tool(` calls) and dispatch; `crates/mcp/src/server.rs` (resources, `MAX_BATCH = 1000`) | implemented |
| 4 | **28** control dispatch arms / **31** accepted method strings; `ui.set` gained `linkBadge`; HTTP request lines are rejected before the body runs | `crates/ui-egui/src/control.rs` `handle_request` (29 pattern lines, one guarded duplicate of `ui.menu.invoke`; 30 dotted methods + the `command` alias); `apps/designcraft/src/control_server.rs` (`MAX_LINE` 4 MiB, `MAX_CONNECTIONS` 16, loopback only; test `http_request_closes_before_the_body_runs`) | implemented |
| 5 | **11** CLI subcommands; CLI refuses `--launch-profile`/`--profile-root` with exit 2 | `apps/designcraft-cli/src/main.rs` `USAGE` and dispatch; the guard sits before subcommand parsing | implemented |
| 6 | Native format **version 5**, unchanged; craft-libs pin unchanged | `crates/format/src/lib.rs` re-exports `craft_designcraft_format::{VERSION,…}`; `craft-libs` rev `33be3562…` in `Cargo.toml`; in craft-libs, `designcraft-format/src/lib.rs` at that rev declares `pub const VERSION: u32 = 5` | implemented |
| 7 | Save writes IDML for a `.idml` path; refused when IDML cannot keep editorial notes/endnotes unless `allowLoss`; a data-merge preview saves the unfilled template | `crates/engine/src/cmd/file/bytes.rs` `bytes_for_path`, `with_save_extension`, `LOSSY_IDML_SAVE`; `crates/engine/src/cmd/file/save.rs`; `crates/engine/src/lib.rs` `SaveFormat::of_path`; `crates/engine/src/cmd/interchange.rs` `export_idml` (`preview_stash`) | implemented |
| 8 | `file.idmlLosses` → `{editorialNotes, endnotes}`; the UI asks before a lossy IDML save | `crates/engine/src/cmd/file/registry.rs` (spec at the `file.idmlLosses` entry); `crates/ui-egui/src/menus/run.rs` `guard_idml_loss` | implemented |
| 9 | `prefs.set {saveFormat: designcraft|idml}`; an opened `.idml` becomes the document file under the IDML default | `crates/engine/src/cmd/prefs.rs`; `crates/engine/src/cmd/interchange.rs` `import_interchange` path assignment | implemented |
| 10 | `file.new {binding: leftToRight|rightToLeft}`, misspelt value refused; presets report binding | `crates/engine/src/cmd/file/new.rs` `check_binding`, `apply_settings`; `crates/engine/src/cmd/file/registry.rs` `file.presets` | implemented |
| 11 | `prefs.set {rtlFeatures}` shows RTL interface controls only | `crates/engine/src/cmd/prefs.rs`; `docs/arabic-typography.md` §Interface | implemented (interface) |
| 12 | `links.relinkFiles` relinks from named/base64 files in one undo step with `relinked/notFound/ambiguous/failed/unused` | `crates/engine/src/cmd/links.rs` spec and `relink_files`; `docs/linked-artwork.md` §Web builds | implemented |
| 13 | `links.relinkFolder {dir?, extension?, assets?, missingOnly?}` defaults to each link's own folder; the panel's Relink to Folder opens a folder picker | `crates/engine/src/cmd/links.rs` `links.relinkFolder` spec; `crates/ui-egui/src/panels/properties/links.rs` (`links.relinkFolder {dir}`), test at `crates/ui-egui/src/panels/properties/tests.rs:1787` (#2543) | implemented |
| 14 | Croatian hyphenation; **11** bundled hyphenation languages | `crates/compose/src/hyphen.rs` module doc and `Lang::for_language`; `docs/typography-parity.md`; `docs/gaps.md` §13 line "so eleven languages do" | implemented |
| 15 | `anchored.insert` accepts text frames and keeps story/text/styles/corners/appearance; cycles refused | `crates/engine/src/cmd/anchored.rs` `check_anchored`, `insert`; tests `anchoring_keeps_the_text_frames_story_text_styles_corners_and_appearance` | implemented |
| 16 | Story list/footnote/endnote numbering built once per document version | `crates/doc/src/numbering.rs` `NumberStarts`, `Document::number_starts`; `crates/doc/src/{notes,endnotes}.rs` use it; `docs/gaps.md` §19 measurement | implemented |
| 17 | Hyperlink page destination outside 1..page_count (incl. 0) is refused | `crates/engine/src/cmd/interactive.rs` `dest_param`, tests under `anchor_dest_tests` | implemented |
| 18 | PDF hyperlink rectangles are found in anchored text frames | `crates/pdf/src/links.rs` `source_rects` (`anchored_item`, `frame_placement_with`) | implemented |
| 19 | Compress Images compresses greyscale images coloured by a swatch | `crates/pdf/src/export/graphics.rs` `colorized`, `CoverageImage::jpeg` in `crates/pdf/src/export.rs` | implemented |
| 20 | No ExtendScript/UXP, no plug-in model, no media playback, no `.joboptions`, no PDF font repair | `docs/gaps.md` §§9, 10, 17, 22, 23, 28 | not implemented (verified absent) |

## 2. Automation-surface counts: v0.21.1 → v0.22.0

| Surface | v0.21.1 | v0.22.0 (measured) | Change |
|---|---:|---:|---|
| Engine command ids | 568 | **570** | +2: `file.idmlLosses`, `links.relinkFiles`; none removed; live registry 570 |
| UI `UI_COMMANDS` rows | 196 | **198** | +2: `view.linkBadge`, `view.storyEditorParagraphMarks` |
| MCP tools | 26 | **26** | name set identical; `new_document` + `binding`, `ui_set` + `linkBadge` |
| Control dispatch arms / method strings | 28 / 31 | **28 / 31** | `ui.set` gained `linkBadge` |
| CLI subcommands | 11 | **11** | `--launch-profile`/`--profile-root` refused (exit 2) |
| Format version | 5 | **5** | craft-libs pin unchanged (`33be3562…`) |
| Hyphenation languages | 10 | **11** | +Croatian (`hyph-hr`) |
| Non-English UI languages | 15 | **15** | none |

Carried from the v0.20.1 → v0.21.1 round: 568 / 196 / 26 / 28-31 / 11 / format 5 / 10, each
reproduced at v0.21.1 before this round moved two of them.

## 3. Count recipes (exact)

- **Engine ids (570 live, 571 sites).** Scan every `.rs` under `crates/engine/src` for
  `cmd!(` followed by an optional `query`/`noundo` keyword and a first string literal; collect the
  unique ids. At HEAD that yields 571 sites / 571 unique, of which `test.nestedFailure`
  (`crates/engine/src/cmd.rs:414`) is a `#[cfg(test)]` scaffolding registration, so the shipped
  registry is 570. Cross-check: `"$CLI" commands | python3 -c 'import json,sys;print(len(json.load(sys.stdin)))'`
  (installed 0.22.0 → 570).
- **UI rows (198).** `awk '/pub const UI_COMMANDS/,/^\];/' crates/ui-egui/src/menus/ui_commands.rs | grep -cE '^\s*\('`
  — counts one `(` per tuple whether it is on one line or five. (A grep for `^\s+\("` undercounts
  multi-line tuples to 151; do not use it.)
- **MCP tools (26).** `grep -cE '^\s+tool\(' crates/mcp/src/tools.rs`, or parse the `tool("name"`
  literals — 26 names, identical to v0.21.1.
- **Control (28 arms / 31 strings).** In `handle_request` (`crates/ui-egui/src/control.rs`) count the
  top-level match lines whose pattern begins with a quoted method: 29 lines, one of which is a
  guarded duplicate of `ui.menu.invoke`, hence 28 distinct arms; the quoted strings before `=>`
  (and before any `if` guard) are 30 dotted methods plus the `command` alias = 31.
- **CLI subcommands (11).** Read the `USAGE` const in `apps/designcraft-cli/src/main.rs` and the
  subcommand dispatch in `main`; cross-check the installed `--help`.
- **Format version (5).** `crates/format/src/lib.rs` re-exports `craft_designcraft_format::VERSION`;
  at craft-libs rev `33be3562…` (`Cargo.toml`) it is `pub const VERSION: u32 = 5`.
- **Hyphenation (11).** `crates/compose/src/hyphen.rs` module doc lists each bundled set and
  `Lang::for_language` maps locale codes onto `hypher::Lang`; count English + Spanish, Portuguese,
  Norwegian, Danish, Dutch, Greek, French, Italian, German 2006, Croatian.
- **Interface languages (15).** `crates/ui-egui/src/i18n.rs` `LANGUAGES` — English plus 15 codes
  (de, fr, es, ja, zh, ar, pt-br, it, uk, ru, cs, pl, ka, hu, sv).

## 4. Uncertain / not verified

- No GUI launch and no builds: the IDML-loss dialog, the Link Badge, the paragraph-break marks, the
  RTL interface toggles, the Separations image-plate cache and the PDF export preset migration were
  read from code and unit tests, not seen on screen.
- The IDML save path was read from code and tests (`save_format_tests.rs`); no IDML file was written
  and re-opened against InDesign 2026 this round.
- Croatian hyphenation was verified from the module doc and its unit tests
  (`croatian_uses_the_hyph_hr_patterns`), not by composing a real Croatian document.
- `links.relinkFiles` was verified from its spec, implementation and tests; the web picker flow was
  not exercised in a browser.
- Localization percentages come from the maintainers' 2026-11-04 `i18n-report` (2,939 strings);
  `cargo xtask i18n-report` was not run.
- INDD/INDT and IDML fidelity on real files remains unmeasured by the project (`docs/gaps.md`
  §§2–4).
- Control-method counts are source-derived; no control session was opened. The 0.22.0 CLI release
  asset was not re-downloaded to re-verify its SHA-256 this round.

## 5. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `docs/target-app-parity.md` "446 engine commands … + 99 UI commands", "~200 commands" | 570 engine ids + 198 UI rows measured here |
| `docs/agents.md` and `apps/designcraft-cli/src/main.rs` (`SCRIPT_HELP`) "most commands ignore parameters they don't know" | CLI, MCP and control channel reject unknown params (`crates/engine/src/cmd/params.rs`, `crates/mcp/src/server.rs`) |
| `docs/localization-parity.md` "Other shipped languages" still prints Czech 99%, Polish 99%, Georgian ~100% | `ROADMAP.md`'s 2026-11-04 report over 2,939 strings gives Czech 69%, Polish 64%, Georgian 98% |
| `ROADMAP.md:276` "alpha, ~0% and ~15–25 h away" | `ROADMAP.md:10` and `docs/gaps.md` §0 still say ~5–7 h; the two lines disagree |

## 6. Verification commands (read-only)

```sh
git -C <clone> rev-parse HEAD                       # d1cedf0989c950dabd1204e6e343b40510f42feb
git -C <clone> diff --shortstat v0.21.1..HEAD       # 185 files changed, 13745 insertions(+), 697 deletions(-)
# engine ids: scan cmd!( [query|noundo] "id" over crates/engine/src (method in §3)
<app>/Contents/MacOS/designcraft-cli --version      # designcraft-cli 0.22.0
<app>/Contents/MacOS/designcraft-cli commands | python3 -c 'import json,sys;print(len(json.load(sys.stdin)))'  # 570
awk '/pub const UI_COMMANDS/,/^\];/' crates/ui-egui/src/menus/ui_commands.rs | grep -cE '^\s*\('   # 198
grep -cE '^\s+tool\(' crates/mcp/src/tools.rs       # 26
plutil -p <app>/Contents/Info.plist | grep -E 'Version|BuildCommit'
```

## Round 2026-12-03 (this refresh)

- Re-pinned to `v0.22.0` = `d1cedf09…`; installed `designcraft 0.22.0`, bundled CLI `0.22.0`
  (bundle `DesignCraftBuildCommit` matches the tag).
- Re-measured: engine ids 568 → **570** (+2, none removed; 571 `cmd!(` sites including the
  `#[cfg(test)]` `test.nestedFailure`), UI rows 196 → **198** (+2), MCP 26 → 26 (name set identical;
  `new_document.binding`, `ui_set.linkBadge`), control 28/31 → 28/31 (`ui.set` gained `linkBadge`),
  CLI 11 → 11 (launcher flags refused), format 5 → 5 (craft-libs pin unchanged), hyphenation
  10 → **11** (Croatian), interface languages 15 → 15.
- Verified in code: `file.idmlLosses` and `links.relinkFiles`
  (`crates/engine/src/cmd/{file/registry,links}.rs`), save-as-IDML and its loss guard
  (`crates/engine/src/cmd/file/{bytes,save}.rs`, `crates/engine/src/lib.rs` `SaveFormat`),
  `file.new {binding}` (`crates/engine/src/cmd/file/new.rs`), RTL interface preference
  (`crates/engine/src/cmd/prefs.rs`), anchored text-frame insertion and cycle check
  (`crates/engine/src/cmd/anchored.rs`), numbering pass (`crates/doc/src/numbering.rs`), hyperlink
  page validation (`crates/engine/src/cmd/interactive.rs`), Croatian patterns
  (`crates/compose/src/hyphen.rs`), PDF links in anchored frames (`crates/pdf/src/links.rs`).
- CLI availability re-measured for 0.22.0 (table above; SHA entry from the release's
  `SHA256SUMS.txt`, size 124,500,957 bytes).
- Paths: every repo-relative path newly cited was expanded against this checkout and exists.

## Round 2026-11-28 (superseded)

- Re-pinned to `v0.21.1` = `7470feae…`; installed `designcraft 0.21.1`, bundled CLI `0.21.1`
  (bundle `DesignCraftBuildCommit` matched the tag).
- Re-measured: engine ids 555 → 568 (+13; the 14th added `cmd!(` site was the `#[cfg(test)]`
  `test.nestedFailure`), UI rows 190 → 196 (+6), MCP 26 → 26 (`resources/list`+`resources/read`,
  `MAX_BATCH = 1000`), control 28/31 → 28/31 (`ui.paste` gained `image`), CLI 11 → 11 (`perf`
  bounds flags), format 4 → 5, hyphenation 10 → 10, interface languages 15 → 15.

## Round 2026-11-12 (superseded)

- Re-pinned to `v0.20.1` = `33a4678…`; installed `designcraft 0.20.1`, bundled CLI `0.20.1`.
- Re-measured: 555 engine ids, 190 UI rows, 26 MCP tools, 11 CLI subcommands, format 4,
  hyphenation 10, control 28 arms / 31 strings (corrected from 27), non-English UI languages 15.
