# 2026-12-03 — v0.20.1 -> v0.21.0

Re-pinned: v0.20.1 (`7526dc62c14e71b3c8d46e73bbf1fa29ef506af1`) -> **v0.21.0**
(`8c0f7658a3cadea9c9b303bd1cc80b5108328bc6`, "Release: CADCraft v0.21.0 (main 66931918cb)",
2026-11-28). Installed bundle `CADCraft.app` reports 0.21.0, id `ai.storyteller.cadcraft`, and its
binary prints `cadcraft 0.21.0 (8c0f7658a3cadea9c9b303bd1cc80b5108328bc6)`. Delta measured with
`git diff v0.20.1..HEAD`: **799 files, +99,422/−14,414** (216 added, 566 modified, 17 deleted).

## Counts that changed

- **Engine command registry: 457 -> 483** (465 unique literal `CommandSpec::new` ids + 18 `gc!`/`dc!`
  macro ids; 467 sites = 465 literal + 2 macro bodies; zero duplicate ids). **26 ids added, none
  removed**: `ucs`, `ucs.world`, `ucs.origin`, `ucs.3point`, `ucs.view`, `ucs.z`, `ucsicon`,
  `qleader`, `extrim`, `pdfimport`, `pastetable`, `properties.describe`, `hatchgenerateboundary`,
  `layout.newarea`, `blocklibrary`, `blocklibraries`, `blocklibimport`, `blockspalette`,
  `dimstyle.overrides`, `dimstyle.saveas`, `dimoverride.clear`, `-dimstyle`, `-pan`, `menubar`,
  `toolbar`, `wblockpick`.
- **UI-only commands: 60 -> 61** — `ui.toggle.ucsicon.origin` (View ▸ UCS Icon ▸ Origin) added.
  **App-level catalog: 517 -> 544.**
- **Interface languages: 19 -> 21** — Polish (`pl`) and Tamil (`ta`) added; Tamil needs an installed
  Tamil font or the craft-fonts `Taml` face.
- Unchanged, re-derived at the tag: **15 MCP tools** (12 headless + 3 app-only) and **2 resources**;
  **27 app / 12 headless control methods** (same sets); **8 CLI verbs**; **23 built-in hatch
  patterns**; **14 object snaps**; **4 drawing formats read / 6 written** plus **4 raster image
  formats**; egui/eframe **0.37**.
- The generated `docs/parity-checklist.md` now says **482 commands, menu breadth 306/491**
  (2026-11-27) — one command and one day behind the tag; the code derives 483.

## Automation surface

- **Control channel authentication hardened, method set unchanged.** A request line is capped at
  **64 KiB until a request on that connection has carried the token**; `params` are kept as raw text
  and `id` is capped at 4,096 bytes until the token check passes, so an unauthenticated peer cannot
  make the app build JSON values or many map nodes. The token file location (`$XDG_RUNTIME_DIR`, else
  the home cache; `%LOCALAPPDATA%` on Windows), owner-only permissions, the exact-peer
  `127.0.0.1:<port>` rule in the bridge and the other limits (16 connections, 64 queued, 256 MiB per
  authenticated line, 512 MiB total, 60 s reply, 10 min idle, 30 s write) are unchanged. The bridge
  now sends a short `ping` with the token before a longer request on a new connection.
- **MCP: same 15 tools, new file confinement.** `cadcraft-cli mcp --automation-read-root DIR
  --automation-write-root DIR` confines a **headless** server: reads under either root, writes only
  under the write root (never the root itself), links followed, UNC/device paths refused, and only
  commands listed in `crates/engine/src/file_access/commands.rs` may run under the roots. The flags
  are refused with `--connect` (the app does not take them yet). `find_text` gained `query` as an
  alias of `contains`.
- **CLI: same 8 verbs, new input and flags.** `info`, `convert` and `run` accept a PDF whose first
  page opens as editable vector content (`convert plan.pdf plan.dxf`); `mcp` takes the two automation
  roots. Exports now report "undrawn" notes (for example dashed runs past a limit drawn continuous),
  and proxy entities with graphics are not counted as undrawn.
- **New engine surface for agents:** `pdfimport` (one PDF page to geometry), `properties.describe`
  and the expanded `properties.set` (the Properties palette's rows and keys, dimension style
  variables as per-dimension overrides), `ucs`/`ucsicon`, `blocklibrary`/`blocklibraries`/
  `blocklibimport`, `-dimstyle`/`dimstyle.overrides`/`dimstyle.saveas`/`dimoverride.clear`,
  `hatchgenerateboundary`, `layout.newarea`, `pastetable`, `qleader`, `extrim`, `menubar`, `toolbar`,
  `-pan`, `wblockpick`.

## Formats and files

- **PDF is a new import source, not a drawing format:** `open`, `import` and `pdfimport` read one
  page's vector content (lines, polylines, solid hatches, recoverable text) into editable objects;
  scanned pages have no vectors. `Format::READ`/`WRITE` are unchanged (4 read / 6 written).
- **DXF save default clarified and changed for new drawings:** new drawings carry `$ACADVER` AC1032
  and save as **2018** by default; an opened drawing keeps its supported version (older maps to
  2000, newer to 2018); SAVEAS `version` overrides and is remembered; DWG writes 2000–2018 and is at
  least 2004 unless 2000 is asked. A save keeps the previous file as `.bak`.
- **DXF/format work now runs on shared crates:** `craft-dxf`, `craft-dwg`, `craft-svg`,
  `craft-shx`, `craft-image-codecs`, `craft-mcp`, `craft-jsonrpc`, `craft-pdf`, `craft-csv` and the
  UI/update crates, all pinned at `storytold/craft-libs`
  **`8fa4db64a9bb943520259ea95331a303ba788f21`** (previously three different revisions for
  craft-libs, web and update). The in-repo DWG and DXF crates were deleted; acadrust stays **0.6.6**
  behind `craft-dwg`, now a dev-dependency only.
- **Proxy graphics**: DXF proxy entities are drawn from their proxy graphics as read-only entities,
  and proxy objects keep their class through a DXF save (group 91 renumbered; class-less proxies
  dropped). A dimension kept as read draws from its `*D` block and a save keeps it.

## New user-facing features documented

- **PDFIMPORT / File ▸ Import PDF...** and opening a PDF as a new drawing (first page).
- **Blocks palette** with previews, block-library folders/files and placement; the **Write Block**
  dialog and `wblockpick`; **Extended Trim** (`extrim`); **Quick Leader** (`qleader`); **Generate
  Boundary** (`hatchgenerateboundary`); **New Layout from Area** (`layout.newarea`); **Paste
  Table** (`pastetable`); **Menu Bar**/**Tool Bar** commands.
- **Dimension Style Manager** (`DIMSTYLE`) with preview and seven tabs, plus `-DIMSTYLE`,
  `dimstyle.overrides`, `dimstyle.saveas` and `dimoverride.clear`.
- **2D-plane UCS** commands and the UCS icon toggle (origin and Z rotation in full; a tilted UCS is
  stored but input falls back to World — still no 3D).
- **Array window** editing the running ARRAYRECT/ARRAYPOLAR counts, spacing, fill, rotation and
  centre; **dynamic-block reference actions** (visibility, lookups, distances, angles, positions,
  flips) driving stretch/move/rotate/flip/scale/array actions.
- **In-place editing of TEXT, ATTDEF and dimension text** (double-click/TEXTEDIT), alongside the
  existing formatted MTEXT editor; **Edit Attributes dialog at ATTDIA 1**; **Tab cycles every snap
  candidate**; **Greek keyboard layout** input for commands, aliases and prompt keywords.
- **macOS file events** (Finder/Dock/`open -a`, AutoCAD/LibreOffice UTIs claimed; not yet run on a
  Mac by its PR); **Windows single instance** (files open as tabs) and the **portable ZIP**
  (`portable.txt` -> `CADCraftData`), with no 32-bit x86 build since v0.18.0; **Arch Linux** package
  and **FreeBSD aarch64** tar; a **nightly channel** with its own bundle identity and launcher-owned
  profile root.

## Corrected / narrowed from the previous skill

- **DWG proxy preservation is no longer claimed from repo code.** The bridge moved to `craft-dwg`,
  which is not in this checkout; the skill now says DWG saves still drop custom-class entities and
  objects, xdata on table records and blocks, colour books and reactors (`docs/gaps.md` FF1), while
  DXF proxy graphics/classes are preserved and drawn.
- **The macOS Finder `.dxf` association is no longer described as broken (#158).** Apple-event
  opening landed; it is documented as implemented but not run on a Mac, with the window not brought
  forward, and the control channel/MCP/scripts still opening a second copy.
- **The old `crates/dwg`/`crates/dxf` citations were replaced**; `docs/file-format-parity.md` still
  cites the removed DXF crate's version module — noted as doc drift.
- README drift refreshed: SHX fonts "aren't read yet", "2D and 3D", 18 translations without Polish,
  five CLI verbs and "SVG and PNG" export all lag the code.

## Carried forward unchanged

- The draw/modify/annotation/hatch/layout/inquiry/parametric/AutoLISP surfaces apart from the
  additions above; the MCP tool set and control method set; the CLI verbs; drawing and raster
  formats; the web host mode and `window.cadcraft`; native packaging targets; the control token
  rules and resource limits.
- No `references/` directory existed, so none was created. `agents/openai.yaml` is unchanged: the
  display name and one-line description still match the app and its MCP/CLI automation surface.
- Not re-measured: menu breadth 306/491 (generated file), the synthetic-file-test admission in
  `docs/gaps.md` (needs test execution), and any runtime behaviour of the GUI, browser or a real
  third-party DWG.

## Known gaps in this round (v0.21.0)

- No live catalog, no GUI, no browser and no real DWG save: the Blocks palette, Dimension Style Manager, Array window, Write Block dialog, in-place text editor, UCS icon, PDF import, macOS Apple events, Windows single instance/portable mode and the control pre-authentication cap are **code-read** (their in-repo tests exist but were not run). The DWG bridge itself is no longer in this checkout.
- Menu breadth **306 / 491** is the 2026-11-27 generated checklist; it cannot be regenerated without a build, and it says 482 commands (the tag derives 483).
- v0.21.0 is a release commit on top of v0.20.1 (one commit), so per-command landing dates cannot be recovered from `git log -S`.
- With no CLI on the machine, the 483-command figure and the 61 UI-only entries are source derivations. The 0.21.0 bundle's `Contents/MacOS/` holds only `CADCraft`.

# CADCraft — round 2026-11-12 changes

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## 2026-11-15b — CLI availability and install

Round **2026-11-15b** (skills release v2.1.0) closes the launcher/CLI gap: the ArtCraft Launcher installs `CADCraft.app` only, and the bundle holds no `cadcraft-cli`, so `## How to operate` now carries one canonical *Getting the CLI* block — `command -v cadcraft-cli` → bundle check (`find` finds nothing) → download `cadcraft-cli-0.20.1-macos-universal.zip` (63.0 MB) from `storytold/cadcraft` v0.20.1, compare it against `SHA256SUMS.txt`, `unzip`, `install -m 0755` into `~/.local/bin`, put that on `PATH`. It replaces the old one-line "install `cadcraft-cli` from the CLI zip" sentence in the launch paragraph. Measured 2026-11-15: the `SHA256SUMS.txt` entry `2754055a…8fb3b` matches the download, `find "/Applications/CADCraft.app" -name 'cadcraft-cli'` returns nothing, and the downloaded CLI prints `cadcraft-cli 0.20.1 (7526dc6…)` and lists 457 commands.

Re-pinned: v0.18.0 (`32238e8`) -> v0.20.1 (`7526dc6`, installed `cadcraft 0.20.1 (7526dc62c14e71b3c8d46e73bbf1fa29ef506af1)`, bundle id `ai.storyteller.cadcraft`).

## Corrected / re-measured

- **The engine command registry is unchanged**: 457 commands (439 unique literal `CommandSpec::new` ids + 18 `gc!`/`dc!` macro ids), 441 static `CommandSpec::new(` sites, zero ids added or removed; the literal id set is identical at v0.18.0 and v0.20.1. The one new catalog id is **UI-only**: `ui.shortcuts` (Tools ▸ Customize ▸ Keyboard Shortcuts...), taking `UI_COMMANDS` from **59 to 60** and the app-level catalog from 516 to 517.
- Re-measured at both tags and unchanged: **15 MCP tools** (12 headless + 3 app-only), **27 app / 12 headless control methods**, **8 CLI verbs**, **19 interface languages**, **23 built-in hatch patterns**, **14 object snaps**, **4 drawing formats read / 6 written** plus **4 raster image formats** (PNG/JPEG/BMP/TIFF), **acadrust 0.6.6**, **egui/eframe 0.37**. The MCP and control *sets* did not change; their descriptions and some behaviour did (token handling, web `ui.screenshot`).
- New or changed behaviour now documented: the **Keyboard Shortcuts dialog** and user shortcut store; **ALIASEDIT aliases persist** across restarts and the Command Aliases dialog **imports a `.pgp`**; **Right-Click Customization** (duration 100–2000 ms, Default/Edit/Command modes); **TEXTEDIT and double-click on an existing MTEXT open the in-place editor with its contents and formats**, and **multileader text is editable** (#842, #1081); the **Properties palette shows one type's properties for several selected objects** (`*VARIES*` where they differ); **DWG saves keep other applications' registered entities and objects as proxies** of their own classes; the browser build exposes **`window.cadcraft`** (`request`, `execute`, `commands`, `docInspect`, `uiInspect`, `screenshot`); **control-token hardening** in the MCP bridge; **macOS file dialogs as sheets** (the #1527 crash); and the **Flatpak update permission** fixed in 0.20.1.
- Corrections to the previous text: `docs/localization.md` now lists all 19 languages including Vietnamese, so the old “omits `vi`” drift is **resolved**; `docs/file-format-parity.md` now says acadrust **0.6.6** in its main text (a historical “measured with 0.6.3” note remains); `ROADMAP.md` (2026-10-24) no longer claims “no XCLIP” or “no REFEDIT” — it now says dynamic-block authoring and in-place xref editing are missing, which the code supports; polyline offsets **do** recompute arc bulges (no loop cleanup), so “ignore bulges” was removed; `docs/plotters.md` no longer claims model-space PDF plots ignore the paper margins — `crates/io/src/pdf.rs` applied them at both tags, so this was doc drift, not a code change. `README.md` still says SHX fonts “aren't read yet” and advertises “2D and 3D”; both remain doc drift.
- The previous ledger's v0.18.0 counts all held when re-run with the same method (457 / 59 / 15 / 27 / 12 / 8 / 19 / 23 / 14 / 4 read / 6 written / 4 raster). No stale-count correction was needed this round.

## Method

- Diffed `v0.18.0..HEAD`: **146 files, +8,144/−856**, 14 added, 132 modified, 0 deleted. The checkout is a shallow clone with both tag trees; the compare API in the context file lists 134 commits, but no claim here uses that count.
- Command ids: multiline-aware `CommandSpec::new("id")` extraction over every `*.rs` at both tags, plus the 12 `gc!` and 6 `dc!` invocations; the id diff is +0/−0. UI-only ids: `UI_COMMANDS` rows in `crates/ui-egui/src/menus.rs`. Counts otherwise from source, not docs: `crates/mcp/src/tools.rs`, `crates/ui-egui/src/control.rs`, `crates/mcp/src/backend.rs`, `apps/cadcraft-cli/src/args.rs`, `crates/ui-egui/src/i18n.rs`, `crates/doc/src/library.rs`, `crates/engine/src/snap.rs`, `crates/doc/src/format.rs`, `crates/dwg/Cargo.toml`.
- Read the new code paths and their tests: `crates/ui-egui/src/keys.rs`, `crates/engine/src/cmd/file/pgp.rs`, `crates/ui-egui/src/aliasdlg.rs`, `crates/ui-egui/src/options.rs`, `crates/ui-egui/src/options/dialog.rs`, `crates/ui-egui/src/context_menu.rs`, `crates/engine/src/cmd/modify2/textedit.rs`, `crates/engine/src/mtext_edit.rs`, `crates/ui-egui/src/mtext_editor.rs`, `crates/ui-egui/src/palettes.rs`, `crates/dwg/src/proxy_transport.rs`, `crates/dwg/src/lib.rs`, `crates/io/src/dxf_raw.rs`, `apps/cadcraft-web/src/api.rs`, `apps/cadcraft/src/sheet.rs`, `crates/mcp/src/backend.rs`, `crates/mcp/src/control_token.rs`.
- `git diff` supplied every delta claim; release notes were used only as an index, never as fact. The app binary was only run with `--version` and `--help`; no build, no GUI launch, no test run, no drawing modified.
- No `cadcraft-cli` is installed and the bundle ships none, so the command catalog is a source derivation, not a live `commands | jq length`.

## Unchanged

- The draw, modify, annotation, hatch, block/xref, layout/plot, inquiry, parametric, AutoLISP and file-command surfaces apart from the edits above; the MCP tool set; the control method set; the CLI verbs and flags; drawing formats read/written; the web host mode; native packaging targets (macOS universal DMG, Windows MSI, Linux AppImage/deb/rpm/tar/Flatpak, FreeBSD tar); the token location and 16-connection/64-queued/256 MiB-line/512 MiB-total/60 s-reply/10 min-idle/30 s-write limits.
- `agents/openai.yaml` is kept as is: “CADCraft” and the one-line description still match the app and its MCP/CLI automation surface.

## Earlier history (folded out of SKILL.md)

- **v0.17.0 → v0.18.0** (previous release, now the second delta paragraph in `SKILL.md`): XCLIP/XCLIPFRAME, raster IMAGEATTACH/IMAGE, SHX shape/big/unifont fonts, DVIEW and view twist, MINSERT, the round-trip harness, the DWG worker process on acadrust 0.6.6, autosave locks/recovery and the UI panic guard, Find and Replace and Edit Text windows, PLOT format from the path extension, Georgian, and web page-host mode.
- **v0.16.0 → v0.17.0:** `-WBLOCK` and `OOPS`; command-line parity (`-ATTDEF` modes, `-INSERT` ATTREQ/Preset/Verify, `CHANGE`, `-ARRAY`, `-UNITS`); Thai text and MTEXT word wrap; RECTANG/POLYGON vertex order; SCALE text heights while OFFSET keeps them; DXF code-page and escape fixes; staged CLI writes; a `.bak` kept when a DWG is overwritten.
- **v0.15.x and earlier:** `CHPROP`, `SOLID`, PEDIT Multiple, BEDIT block switching, Vietnamese, and MCP/control buffer bounds.

## Known gap in this round

- No live catalog, no GUI, no browser and no real DWG save: the Keyboard Shortcuts dialog, alias Import, Right-Click Customization, the in-place MTEXT/multileader editors, the Properties palette multi-selection, the web page API, the macOS sheet dialogs and the DWG proxy preservation are **code-read** (their in-repo tests exist but were not run). The proxy path was not exercised on a real third-party DWG.
- Menu breadth **298 / 491** is still the 2026-11-01 `docs/parity-checklist.md` snapshot; it cannot be regenerated without a build, and it still says 449 commands.
- v0.20.1 itself is the Flatpak update patch; most of the delta landed between v0.18.0 and v0.20.1, so the delta paragraph describes the tag range, not a single release note.
- With no CLI on the machine, the 457-command figure and the 60 UI-only entries are source derivations. The 0.20.1 bundle's `Contents/MacOS/` holds only `CADCraft`.
