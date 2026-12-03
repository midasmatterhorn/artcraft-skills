# CADCraft — evidence ledger (tag v0.21.0)

Audit basis: this checkout is tag **`v0.21.0`**, commit
**`8c0f7658a3cadea9c9b303bd1cc80b5108328bc6`** ("Release: CADCraft v0.21.0 (main 66931918cb)",
2026-11-28; shallow clone holding the release tag and the previous one). Inspection date
**2026-12-03**. The installed 0.21.0 bundle (id `ai.storyteller.cadcraft`) prints
`cadcraft 0.21.0 (8c0f7658a3cadea9c9b303bd1cc80b5108328bc6)` for `--version`, so it matches the tag,
and its `--help` supplied the start-flag and environment list. The GUI was never launched;
`--version` and `--help` were the only app-binary runs. The bundle ships no `cadcraft-cli` (its
`Contents/MacOS/` holds only `CADCraft`) and no `cadcraft-cli` is installed on the authoring machine,
so every count below is a source derivation, not a live `commands | jq length`. The previous audit
described **v0.20.1** = `7526dc62c14e71b3c8d46e73bbf1fa29ef506af1`.

## CLI release assets (from the round context, not re-downloaded)

- `cadcraft-cli-0.21.0-macos-universal.zip` — **71,861,325 bytes (68.5 MB)** —
  `https://github.com/storytold/cadcraft/releases/download/v0.21.0/cadcraft-cli-0.21.0-macos-universal.zip`
- `SHA256SUMS.txt` — 5,029 bytes.
- SHA-256 of the zip per `SHA256SUMS.txt`:
  `18419d96cc384c04c1939c35e3e73fd1958f195440a36d67004469122ff4b202`.
- Bundle check: `find "/Applications/CADCraft.app" -name 'cadcraft-cli'` returns nothing, so a
  launcher-only install has no CLI. The CLI version string was not read this round (no CLI
  installed); the release asset name and version come from the release metadata in the round context.

v0.20.1 → v0.21.0 delta (measured with `git diff v0.20.1..HEAD`): **799 files, +99,422/−14,414**;
216 added, 566 modified, 17 deleted. **The engine registry grew from 457 to 483 commands**
(465 unique literal ids + 18 macro ids; 26 ids added, none removed), `UI_COMMANDS` **60 → 61**
(`ui.toggle.ucsicon.origin`), app catalog **517 → 544**. MCP tools stay **15** and resources **2**;
control methods stay **27 app / 12 headless**; CLI verbs stay **8**. Languages **19 → 21**
(Polish, Tamil). Hatch patterns (23), snaps (14), drawing formats (4 read / 6 written) and raster
formats (4) are unchanged. The in-repo DWG and DXF crates were deleted; `craft-dwg`/`craft-dxf` and
the other shared crates come from one `craft-libs` revision, `8fa4db64a9bb943520259ea95331a303ba788f21`.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **483 registered engine commands** = 465 unique literal ids + 18 `gc!`/`dc!` macro ids, zero duplicates (467 `CommandSpec::new(` sites = 465 literal + 2 macro bodies) | `crates/engine/src/cmd.rs` (`command_specs`), `crates/engine/src/cmd/constraints.rs`; derived, no live CLI | implemented (source-derived) |
| 2 | **61 UI-only commands**, including new `ui.toggle.ucsicon.origin`; app catalog 483 + 61 = 544 | `crates/ui-egui/src/menus.rs` (`UI_COMMANDS`) | implemented |
| 3 | **15 MCP tools** (12 headless + 3 app-only) and 2 resources; `find_text` takes `contains` or `query`; headless `--automation-read-root`/`--automation-write-root` confine file access and refuse unclassified commands | `crates/mcp/src/tools.rs`, `crates/mcp/src/server.rs`, `crates/mcp/src/backend.rs`, `crates/engine/src/file_access.rs`, `crates/engine/src/file_access/commands.rs`, `apps/cadcraft-cli/src/args.rs` | implemented (code-read) |
| 4 | **27 app / 12 headless control methods**, same sets as v0.20.1; token required on every request; **64 KiB cap on a line before the connection has carried the token**, `params` not decoded and `id` capped at 4,096 bytes before the check; token file owner-only, exact-peer rule in the bridge | `crates/ui-egui/src/control.rs`, `apps/cadcraft/src/control_server.rs`, `crates/mcp/src/control_token.rs`, `crates/mcp/src/backend.rs` | implemented (code-read; hardened) |
| 5 | **8 CLI verbs** (`info`, `convert`, `run`, `commands`, `mcp`, `perf`, `sample`, `roundtrip`) unchanged; `mcp` gains the two automation-root flags (refused with `--connect`); `info`/`convert`/`run` accept a PDF whose first page opens as vector content | `apps/cadcraft-cli/src/args.rs`, `apps/cadcraft-cli/src/mcp.rs`, `apps/cadcraft-cli/src/lib.rs`, `crates/engine/src/cmd/file.rs`, `crates/engine/src/cmd/exchange.rs` | implemented (code-read) |
| 6 | **PDFIMPORT** (`pdfimport`, alias `pdfi`): one PDF page's stroked paths, solid fills and recoverable text become LINE/LWPOLYLINE/HATCH/TEXT on `PDF_Geometry`/`PDF_Solid Fills`/`PDF_Text`; `page`, `password`, `at`, `scale`, `text`, `fills`, `lineweights`; scanned pages have no vectors; limits on bytes/pages/entities/vertices/text | `crates/io/src/pdf_read.rs`, `crates/engine/src/cmd/exchange.rs`, `docs/pdf-import.md` | implemented (code-read; in-repo tests) |
| 7 | **UCS commands in the drawing plane**: origin, world, previous, named, object, view, z, 3-point, x/y/z axis, face; header + per-layout storage; a UCS tilted out of the world XY plane is saved but input falls back to World; `ucsicon` on/at-origin | `crates/engine/src/ucs.rs`, `crates/engine/src/cmd/ucs.rs` | implemented (code-read; 2D only) |
| 8 | **Blocks palette + libraries**: current-drawing gallery with previews, add/refresh/remove library folders or files, name filter, insertion options; `blocklibrary` lists a folder/file, `blocklibraries` keeps the list, `blocklibimport` defines a block; placement starts INSERT so the command line shows it | `crates/ui-egui/src/blocks_palette.rs`, `crates/engine/src/cmd/blocks/library.rs` | implemented (code-read) |
| 9 | **Dimension Style Manager** (DIMSTYLE): preview, Set Current, New, Modify, Override, Compare, Rename, Delete across seven tabs; `-DIMSTYLE` command line (`save`, `restore`, `status`, `variables`, `apply`, `list`, annotative); `dimstyle.overrides`, `dimstyle.saveas`, `dimoverride.clear` | `crates/ui-egui/src/managers/dimstyle.rs`, `crates/engine/src/cmd/dimstyle_cli.rs`, `crates/engine/src/cmd/dimstyles.rs` | implemented (code-read) |
| 10 | **Dynamic-block reference edits** apply visibility, lookup, distance (linear/polar/XY), angle, position and flip changes, driving stretch, move, rotate, flip, scale and array actions, written as AutoCAD-compatible anonymous blocks; authoring still absent | `crates/doc/src/dynblock/apply.rs`, `docs/gaps.md` F3 | implemented (code-read; real AutoCAD block round trip not run) |
| 11 | **Kept dimensions** read from a file draw from their `*D` block and a save keeps that block | `crates/doc/src/entity/dim.rs`, `crates/io/src/dxf_write/blocks.rs`, `docs/gaps.md` FF1 | implemented (code-read) |
| 12 | **Proxy graphics** read from DXF become read-only drawable entities (PROXYSHOW 1); proxy objects keep their class through a DXF save (group 91 renumbered; class-less proxies dropped) | `crates/doc/src/entity/proxy.rs`, `crates/io/src/dxf_read/entities.rs`, `crates/io/src/dxf_write/proxy.rs` | implemented (code-read; synthetic tests) |
| 13 | **DXF save version**: new drawings `$ACADVER` AC1032 and save as 2018; an opened drawing keeps its supported version (older → 2000, newer → 2018); SAVEAS `version` overrides; DWG at least 2004 unless 2000 asked; DXF 2000–2018 ASCII/binary; saves keep a `.bak` | `crates/doc/src/header.rs`, `crates/io/src/lib.rs`, `crates/engine/src/cmd/file.rs` | implemented (code-read) |
| 14 | **In-place text editing**: TEXTEDIT/double-click on TEXT, MTEXT, ATTDEF and dimension text; MTEXT keeps formats and relative heights; over-cap text refused and handed to the command line | `crates/ui-egui/src/line_editor.rs`, `crates/ui-egui/src/mtext_editor.rs`, `crates/engine/src/mtext_edit.rs`, `crates/engine/src/cmd/modify2/textedit.rs` | implemented (code-read; tests) |
| 15 | **Properties for agents**: `properties.describe` returns palette rows with the `properties.set` key, value/`varies`, display, editable, note and options; `properties.set` applies and reports `ignored`; dimension style variables become per-dimension overrides; locked layers untouched | `crates/engine/src/properties.rs`, `crates/engine/src/cmd/props.rs`, `crates/engine/src/cmd/props/set.rs` | implemented (code-read) |
| 16 | **Tab cycles every snap candidate** within the aperture (specific nearest first, then deferred, then Nearest) | `crates/engine/src/snap.rs` | implemented (code-read; tests) |
| 17 | **Greek keyboard layout**: command names, aliases and prompt keywords typed as Greek letters are read as the Latin keys that produce them (ΛΙΝΕ → LINE) | `crates/engine/src/keyboard.rs` | implemented (code-read; tests) |
| 18 | **macOS file events**: Finder double-click, Open With, Dock drop and `open -a` open as a tab in the running app; bundle claims AutoCAD/LibreOffice DWG/DXF UTIs; no run on a Mac by the landing PR; window not brought forward | `apps/cadcraft/src/apple_events.rs`, `packaging/macos/Info.plist.in`, `docs/gaps.md` U13/P3 | implemented (code-read; unverified at runtime) |
| 19 | **21 interface languages** (English + 20 translations; Polish and Tamil new), live switching, `ta` font needs | `crates/ui-egui/src/i18n.rs` (`LANGUAGES: [Language; 21]`), `crates/ui-egui/src/i18n/pl.tsv`, `crates/ui-egui/src/i18n/ta.tsv`, `docs/localization.md` | implemented |
| 20 | **Windows single instance + portable ZIP**: a file opened while CADCraft runs opens as a tab (`--new-window` overrides); a `portable.txt` marker keeps settings in `CADCraftData`; no 32-bit x86 build since v0.18.0 | `apps/cadcraft/src/single_instance.rs`, `apps/cadcraft/src/portable.rs`, `apps/cadcraft/src/env.rs`, `README.md` | implemented (code-read; Windows only) |

## 2. Counts (same method at both tags unless noted)

| Surface | v0.20.1 (measured) | v0.21.0 (measured) | Change |
|---|---:|---:|---|
| Registered engine commands | **457** | **483** | +26 ids, none removed |
| Static `CommandSpec::new(` sites | 441 | **467** | +26 (465 literal + 2 macro bodies) |
| Unique literal `CommandSpec` ids | 439 | **465** | +26 |
| `gc!` / `dc!` invocations | 12 / 6 | **12 / 6** | unchanged |
| UI-only `UI_COMMANDS` entries | 60 | **61** | +1 (`ui.toggle.ucsicon.origin`) |
| App-level catalog (engine + UI) | 517 | **544** | +27 |
| Parity checklist | 449 commands, 298/491 (2026-11-01) | **482 commands, 306/491 (2026-11-27)** | regenerated, one behind the tag |
| MCP tools | 15 (12 + 3) | **15 (12 + 3)** | unchanged set; `find_text query` |
| MCP resources | 2 | **2** | unchanged |
| Control methods | 27 app / 12 headless | **27 / 12** | unchanged set; auth hardened |
| CLI verbs | 8 | **8** | unchanged; new `mcp` flags + PDF input |
| Drawing formats read / written | 4 / 6 | **4 / 6** | unchanged; PDF is an import source |
| Raster image formats decoded | 4 | **4** | unchanged |
| Interface languages | 19 | **21** | +pl, +ta |
| Built-in hatch patterns | 23 | **23** | unchanged |
| Object snaps | 14 | **14** | unchanged |
| craft-libs pins | `92d392cf…`, web `fd5e2fef…`, update `6e03f65…` | **one rev `8fa4db64…`** | consolidated |
| acadrust | 0.6.6 | **0.6.6** | dev-dependency; bridge in `craft-dwg` |
| egui / eframe | 0.37 | **0.37** | unchanged |

Every v0.20.1 figure was re-run this round with the same `git show v0.20.1:<path>` and
grep/perl commands, not carried from the old ledger. The only new headline counts are 483, 465,
467, 61 and 544; the checklist row is a file read, not a derivation.

## 3. Uncertain / not verified

- **No live catalog.** No `cadcraft-cli` is installed and the bundle ships none, so
  `cadcraft-cli commands | jq length` and headless runs were not possible. 483 is a source
  derivation; the generated checklist's 482 is one behind and was not reconciled further (the repo
  history is a single release commit on the previous tag, so the command that landed between the
  checklist and the tag cannot be dated from `git log`).
- **No GUI launch**, so the Blocks palette, Dimension Style Manager, Array window, Write Block
  dialog, in-place text editor, UCS icon, macOS Apple-event path and portable mode are code-read,
  not observed. Their in-repo tests were not run.
- **No browser run**, so `window.cadcraft` is code-read (app wiring plus the shared crate's API
  description).
- **No real third-party DWG was opened or saved.** The DWG read/write path is now `craft-dwg` at
  the pinned `craft-libs` revision, which is not in this checkout; proxy/DWG loss claims come from
  `docs/gaps.md` FF1 and the repo's DXF-side proxy code and tests, not from the bridge's source.
- **PDF import** was not run; the limits and mapping are code-read from `crates/io/src/pdf_read.rs`
  and its tests.
- **Menu breadth 306/491** is the 2026-11-27 generated checklist; it was not regenerated here.
- **macOS Finder opening** landed but its PR records no build or run on a Mac.
- **SpaceMouse** behaviour on Windows/Linux was not tested on a device.
- **Nightly channel** packaging and profile isolation were read, not built.

## 4. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `README.md`: SHX fonts "aren't read yet" | `crates/fonts/src/shx/` reads shape, big and unifont files through `craft-shx` |
| `README.md` tagline "2D and 3D" | no 3D (`docs/gaps.md` F24); the UCS works in the drawing plane only |
| `README.md` language row: 18 translations, no Polish | 21 `LANGUAGES` rows (English + 20 translations, Polish included) |
| `README.md` automation row: "cadcraft-cli (info, convert, run, commands, mcp)" | 8 CLI verbs (`perf`, `sample`, `roundtrip` omitted) |
| `README.md`: "Export to SVG and PNG today" | PDF export and plotting exist too |
| `docs/parity-checklist.md`: 482 commands, 306/491 | generated 2026-11-27, before the tag; the registry derives 483 |
| `docs/file-format-parity.md`: cites the DXF crate's `version.rs` | that crate was removed; the reader/writer are `craft-dxf` |
| `apps/cadcraft-cli/src/args.rs` help for `--view current`: "extents plus a 10% margin" | `crates/engine/src/session/files.rs` opens on the saved view (`$VIEWCTR`/`$VIEWSIZE`) |
| `docs/gaps.md`: alpha gate "four of five" in older text | `ROADMAP.md` (2026-11-19 revision) now has six rows, five failing |

## 5. Verification commands (read-only, run at the tag)

```sh
git -C <checkout> rev-parse HEAD                                   # 8c0f7658a3cadea9c9b303bd1cc80b5108328bc6
git -C <checkout> diff --shortstat v0.20.1..HEAD                   # 799 files, 99422 insertions(+), 14414 deletions(-)
git -C <checkout> diff --name-status v0.20.1..HEAD | cut -f1 | sort | uniq -c   # 216 A, 566 M, 17 D
git grep -o 'CommandSpec::new(' HEAD -- '*.rs' | wc -l             # 467 sites (2 are macro bodies)
perl -0777 -ne 'while (/CommandSpec::new\(\s*"([^"]+)"/g) { print lc "$1\n"; }' \
  $(find crates apps -name '*.rs') | sort -u | wc -l               # 465 literal ids
grep -cE '^\s+gc!\("' crates/engine/src/cmd/constraints.rs         # 12
grep -cE '^\s+dc!\("' crates/engine/src/cmd/constraints.rs         # 6
awk '/pub const UI_COMMANDS/,/^];/' crates/ui-egui/src/menus.rs | grep -cE '^\s+\("ui\.'   # 61
grep -c '"name": "' crates/mcp/src/tools.rs                        # 15
sed -n '/^const METHODS: &\[(&str/,/^\];/p' crates/ui-egui/src/control.rs | grep -cE '^\s+\("[a-z_.]+"'   # 27
sed -n '/^const HEADLESS_METHODS/,/^\];/p' crates/mcp/src/backend.rs | grep -cE '^\s+\("[a-z_.]+"'       # 12
sed -n '/pub(crate) enum Command/,/^}/p' apps/cadcraft-cli/src/args.rs | grep -cE '^\s+[A-Z][A-Za-z]+\(' # 8
grep -n 'pub static LANGUAGES: \[Language; 21\]' crates/ui-egui/src/i18n.rs   # 21
sed -n '/pub fn standard_patterns/,/^}/p' crates/doc/src/library.rs | grep -c 'name: "'  # 23
grep -n 'ALL: \[(u32, &str); 14\]' crates/engine/src/snap.rs        # 14 object snaps
grep -n 'pub const READ\|pub const WRITE' crates/doc/src/format.rs  # 4 read / 6 written
head -12 docs/parity-checklist.md                                  # 482 commands, 306/491 (2026-11-27)
grep -n 'rev = "8fa4db64a9bb943520259ea95331a303ba788f21"' Cargo.toml | head   # craft-libs pin
# id sets at both tags (multiline-aware; re-wrapped registrations defeat single-line greps):
for t in v0.20.1 HEAD; do git ls-tree -r --name-only $t | grep '\.rs$' | \
  while read -r f; do git show "$t:$f"; done | \
  perl -0777 -ne 'while (/CommandSpec::new\(\s*"([^"]+)"/g) { print lc "$1\n"; }' | sort -u; done
# installed bundle, read-only:
#   <installed CADCraft bundle>/Contents/MacOS/CADCraft --version
#   <installed CADCraft bundle>/Contents/MacOS/CADCraft --help
```

## Round 2026-12-03 (refresh)

- Re-pinned to **v0.21.0** = `8c0f7658a3cadea9c9b303bd1cc80b5108328bc6` (installed
  `cadcraft 0.21.0 (8c0f7658a3cadea9c9b303bd1cc80b5108328bc6)`, bundle id
  `ai.storyteller.cadcraft`). Previous audit v0.20.1 = `7526dc62c14e71b3c8d46e73bbf1fa29ef506af1`.
- Re-derived: **483 engine commands** (465 literal + 18 macro; 26 added), **61 UI-only**
  (app catalog 544), 15 MCP tools, 27/12 control methods, 8 CLI verbs, 21 languages, 23 hatch
  patterns, 14 snaps, 4/6 drawing formats, 4 raster formats. Unchanged except the additions.
- New behaviour documented from the diff: PDFIMPORT/PDF-as-input, the Blocks palette and block
  libraries, the Dimension Style Manager and `-DIMSTYLE` family, 2D-plane UCS commands, EXTRIM,
  QLEADER, HATCHGENERATEBOUNDARY, LAYOUT NEWAREA, PASTETABLE, MENUBAR/TOOLBAR, the live Array
  window, the Write Block dialog, dynamic-block reference actions, proxy graphics, kept dimensions,
  in-place TEXT/ATTDEF/dimension text editing, `properties.describe`/`properties.set`, Tab through
  every snap, Greek keyboard input, the headless MCP automation roots, the control-channel
  pre-authentication line cap, macOS Apple-event file opening, Windows single instance and portable
  ZIP, the nightly channel/profile, and Polish + Tamil.
- Removed stale claims: no more `crates/dwg`/`crates/dxf` citations (the crates were deleted and
  the bridge is `craft-dwg`/`craft-dxf` from `craft-libs`); no more "macOS Finder association is
  broken #158" (it landed, unverified at runtime); the DWG proxy-preservation wording is narrowed
  to what the repo still shows, because the bridge's source is no longer in this checkout.
- Every repo-relative path cited in `SKILL.md` and this ledger was re-resolved against v0.21.0.
  There are no `references/*.md` files to preserve; `agents/openai.yaml` is unchanged because the
  display name and one-line description still fit.
- Carried forward, not re-measured: the menu-breadth 306/491 row (generated file) and the "in-repo
  file tests use synthetic data" admission (`docs/gaps.md`), which requires test execution.
