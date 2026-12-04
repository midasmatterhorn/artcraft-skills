# SolidCraft — evidence ledger (tag v0.55.0)

Audit basis: the source is tag **`v0.55.0`**, commit **`021f71592a29056834e713a49926b41980b15825`**
("Merge main into release for 0.55.0", 2026-12-04), inspected **2026-12-05**. `git rev-parse HEAD`
in the pinned read-only checkout returns it and `git describe --tags` returns `v0.55.0`. The
installed bundle matches: `CFBundleShortVersionString` 0.55.0, `CFBundleIdentifier`
`io.tangencylabs.solidcraft`, notarized Developer ID (`spctl`: "accepted, source=Notarized Developer
ID"), Mach-O universal (x86_64 arm64); its binaries print `solidcraft 0.55.0` and
`solidcraft-cli 0.55.0`, and the MCP `version` tool reports
`{"commit":"021f71592a29056834e713a49926b41980b15825","mode":"headless","version":"0.55.0"}`. The
GUI was never launched. Every live count below came from the bundle's own `solidcraft-cli`
(`commands`, `commands --schemas`, `commands --id`, `--help`, `skill`, `mcp --headless` over stdio),
plus one probe save. The previous round audited v0.54.1
(`c8cf30aafdb524964e11f46a48bc2ccd4009da0f`).

## Round 2026-12-05 (refresh, v0.54.1 -> v0.55.0)

- Re-pinned to **v0.55.0** = `021f71592a29056834e713a49926b41980b15825`; installed bundle 0.55.0
  (binaries print `solidcraft 0.55.0` / `solidcraft-cli 0.55.0`; MCP `version` reports the commit).
- `git diff --shortstat v0.54.1..HEAD`: **7 027 files, +1 473 454 / −1 660 532**, with
  `warning: exhaustive rename detection was skipped due to too many files`. The range is one squashed
  release merge, so the tree diff is the delta, but the line counts treat renames as delete+add and
  overstate the change.
- Live registry: `commands` = **1 062** ids (1 028 at v0.54.1), **45** with a `planned` field.
- The 34 ids that do not occur as a quoted literal anywhere in `crates/engine/src` at v0.54.1 are
  exactly the 34 additions (checked id by id). No id was removed: 1 028 + 34 = 1 062, the planned
  set is still the same 45 `drawing.*` ids, and none of the 34 is in the planned set.
- Live schema sweep: `commands --schemas` = **995 with both** schemas, **65 with neither**, **2 with
  input only** (961/65/2 at v0.54.1). Of the 65 with neither, 53 are `drawing.*` and 12 are file (3),
  solid (2), component (2), assembly (2), view (1), occurrence (1) and inspect (1).
  `crates/engine/src/schema/unconverted.txt` still lists **2** ids (`solid.hole`, `solid.loft`).
- Live MCP: `tools/list` = **8** core tools; `--all-tools` = **35**; `initialize` reports
  `serverInfo {name: "solidcraft", title: "SolidCraft", version: "0.55.0"}`. The 35 names are
  identical to v0.54.1 (`tool("…")` extraction). New behaviour: with a desktop backend and an
  external client, `Tools::list` also keeps `ASSISTANT_TOOLS` unless `in_app_assistant` is set
  (`crates/mcp/src/server.rs`, `crates/mcp/src/options.rs`), so a bridged external client sees 14.
- Control channel: method set unchanged (**104** by the first-column extraction, identical set to
  v0.54.1). `docs/control-protocol.md` gained `control.capabilities.version`, `document.export`
  `document_id`, `design.changed` `changes`, the `allow_paths`/`design_folders` fence and the
  no-thread refusal; code in `crates/control/src/{request.rs,server.rs}` (+189 lines in request.rs).
- CLI: `COMMANDS` holds **29** rows (24 `listed: true`, 5 `listed: false`); the new one is `skill`
  (first in the list). The `--[a-z][a-z0-9-]+` literal set in `apps/solidcraft-cli/src` is identical
  at both tags (103 unique). App flags in `apps/solidcraft/src` are identical too.
- Format: **design 78** (folders `v23..v78` = 56; `HAND_WRITTEN = 22`; 22 + 56 = 78; **29** files in
  `crates/doc/src/format/v78/`), **drawing 15** (`v2..v15` = 14; base 1 + 14 = 15; **7** files in
  `crates/doc/src/drawing/format/v15/`); `crates/doc/src/format/pending/` holds only `README.md`.
- Live probe: `run build.json --save part.sc` wrote a container whose `container.json` is
  `{"format":"solidcraft-container/1"}` and whose `document.json` has `"format":"solidcraft/78"` with
  no `format_pending`; `run build.json --save part.json` wrote a 543-byte plain JSON with the same
  `"format":"solidcraft/78"`. Members: `document.json`, `container.json`, `cache/model.json`,
  `cache/bodies.bin`, `cache/thumbnail.json`, `cache/thumbnail.png`.
- Release manifest (GitHub API `releases/tags/v0.55.0`, `prerelease: false`): CLI
  `solidcraft-cli-0.55.0-macos-universal.zip` 234 425 804 bytes, digest
  `sha256:4b32f57a7cbee6bf2df16e84821ddcb6169077334414fed16a0bf499f75f07d6`; wheel
  `solidcraft-0.55.0-py3-none-any.whl` 576 314 bytes,
  `sha256:3688d062f3c839fc2a816cb1805f71519ef8e68a9a1a792a39bb11fd3780c0b8`; DMG
  `solidcraft-0.55.0-macos-universal.dmg` 248 054 789 bytes, 56 assets in all.

## The 34 new command ids (v0.55.0)

`component.set_color`, `component.set_link_parameters`, `drawing.gdt.choices`,
`drawing.gdt.datum.add`, `drawing.gdt.datum.edit`, `drawing.gdt.datum.inspect`,
`drawing.gdt.datum.remove`, `drawing.gdt.frame.add`, `drawing.gdt.frame.edit`,
`drawing.gdt.frame.inspect`, `drawing.gdt.frame.remove`, `drawing.gdt.standard`,
`drawing.hardware_callout.add`, `drawing.symbol.place`, `drawing.symbol.placed.delete`,
`drawing.symbol.placed.edit`, `drawing.symbol.placed.inspect`, `file.save_all`, `generator.check`,
`generator.code`, `generator.insert`, `generator.list`, `generator.parse`, `generator.template`,
`parameters.name_driven`, `route.check`, `select.parallel_edges`, `sketch.group.close`,
`sketch.group.make`, `sketch.group.open`, `sketch.group.properties`, `sketch.group.ungroup`,
`solid.loft.handles`, `surface.loft.handles`.

Generator surface (live `commands --id`, so these are the shipped contracts):
`generator.insert {generator, code?|parameters?, placement?}` inserts a linked component with the
printed code as part number; `generator.parse {generator, code, options?}` answers
`ok/reason/message/parameters/configuration/description/provenance` and never changes the design;
`generator.list` lists installed generators plus skipped folders with why; `generator.template
{template, code?|parameters?}`; `generator.code {generator, parameters, template?}`;
`generator.check {generator}` runs the package's `[[example]]` codes in a scratch design.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **1 062** engine commands, **45** marked planned (14 `.planned` shadows, so 31 unimplemented), all in drawings | live `commands` (1 062 ids, `planned` on 45, all `drawing.*`, 14 ending `.planned`); `crates/engine/src/cmd/mod.rs` `gather_command_specs`; `crates/engine/src/cmd/drawing_ui.rs` | implemented |
| 2 | **34** ids added since v0.54.1, none removed (the list above) | each is absent as a quoted literal from `git show v0.54.1:crates/engine/src`; registrations in `crates/engine/src/cmd/{drawing_gdt.rs,drawing_symbol.rs,drawing_hardware_callout.rs,generator.rs,sketch_group.rs,loft_handles.rs,link_parameters.rs,component.rs,file.rs,parameters.rs,edit.rs,motion.rs}` (+ `route_check.rs` under `motion.rs`); arithmetic 1 028 + 34 = 1 062 with the planned set unchanged | implemented |
| 3 | **995 of 1 062** commands carry both typed input and output JSON Schemas; 65 neither, 2 input only | live `commands --schemas`, counting non-null `input`/`output`; `crates/engine/src/schema/unconverted.txt` (2); coverage test warns only (`SCHEMA_RULE_STRICT: bool = false`, `crates/engine/src/schema/coverage_tests.rs`) | implemented (partial coverage) |
| 4 | MCP has **35 tools**, lists **8** by default, and **14** when bridged to the desktop for an external client (`CORE_TOOLS` + `ASSISTANT_TOOLS`, the latter failing headless with "Needs the desktop app"); `--all-tools` lists 35 | `crates/mcp/src/tools.rs` (`CORE_TOOLS`, `ASSISTANT_TOOLS`, 35 `tool(...)` names); `crates/mcp/src/server.rs` `Tools::list`; `crates/mcp/src/options.rs` (`core_tools`, `in_app_assistant`); `docs/mcp.md`; `docs/control-protocol.md` "The Assistant bridge"; live `tools/list` 8 and `--all-tools` 35 | implemented (assistant bridge desktop only) |
| 5 | Control channel: **104** documented methods (set identical to v0.54.1), 64-hex token in `control/PORT.token`, `control/current.port`, 16 connections, 16 MiB per line, 60 s / 3600 s; **off on a new install** (port 27878) | unique backticked ids in the first column of the method tables in `docs/control-protocol.md` (before `ui.prefs`); `crates/control/src/auth.rs`; `crates/control/src/server.rs` (`MAX_CONNECTIONS = 16`, `MAX_LINE = 16 << 20`, `Waits {60, 3600}`, `new_token` 32 bytes); `crates/ui-egui/src/prefs/fields/assistant.rs` (`agent_control: bool = false`, `agent_control_port: u16 = 27878`) | implemented |
| 6 | Control channel gained `version`, `document_id`, `changes` and the `allow_paths`/`design_folders` fence; a thread-less connection is refused, not fatal | `docs/control-protocol.md` diff; `crates/control/src/{request.rs,server.rs}`; `crates/mcp/src/backend/remote.rs` | implemented |
| 7 | CLI has **29 verbs** (24 listed + 5 unlisted) and one new verb, `skill`; no flag added or removed | `apps/solidcraft-cli/src/lib.rs` `COMMANDS` (`listed: true` × 24, `listed: false` × 5, `USAGE_SKILL`); flag-literal diff against v0.54.1 (103 = 103, no additions/removals); live `--help` | implemented |
| 8 | **Part generators**: six `generator.*` commands; a folder package (`generator.toml`, a parametric `.sc`, optional `generator.rhai`, `tables/*.csv`); logic is sandboxed Rhai with only `code_template`/`table`/`refuse`; `component.set_link_parameters` edits the result | live `commands --id generator.*`; `crates/engine/src/generator/{mod.rs,package.rs,script.rs,code_template.rs,csv_table.rs,installed.rs}`; `craft-script` (Rhai) is a dependency of `crates/engine/Cargo.toml`; `docs/formats/generator.md` | implemented (new; not exercised) |
| 9 | **GD&T** on drawings: standard, choices, frame and datum add/edit/inspect/remove | live ids; `crates/engine/src/cmd/drawing_gdt.rs`; `docs/drawing-gdt.md`; `drawing.check` reports `feature_frame`/`datum_feature` objects | implemented |
| 10 | **`route.check`** reports length, worst span, bend angles, slack loop and sampled clearance along a motion study | live `commands --id route.check` params; `crates/engine/src/cmd/motion.rs` (`CommandSpec::new("route.check", …)`), implementation `crates/engine/src/cmd/route_check.rs` | implemented (read-only) |
| 11 | Save/export grew `cache_level: 1..9`, `reader`/`writer: solidcraft|cadmpeg` (STEP/IGES), `reuse_import`, IGES + Rhino export through cadmpeg, and `file.save_all` (every dirty tab; `{saved, skipped}`) | live `commands --id {file.save,file.save_as,file.save_all,doc.open,file.export,file.insert_step}`; `crates/engine/src/cmd/file.rs`; `crates/cadmpeg/src/{export_write.rs,export_physics.rs,usd_meshes.rs}`; `docs/step-import.md` | implemented |
| 12 | Native design is a ZIP container (`container.json`, `document.json` format **78**, `blobs/<sha256>.<ext>`, optional `cache/` and `provenance/log.cbor`); drawing format **15**; **29** change files, none pending | live probe save (members and `"format"` above); `crates/format/src/container.rs`; `crates/doc/src/format.rs` (`HAND_WRITTEN = 22`, `crates/doc/build.rs` `base: 22`); `crates/doc/src/format/v78/`; `crates/doc/src/drawing/format/v15/` | implemented |
| 13 | Format registry stays **26** rows, with STEP/IGES/Rhino/FreeCAD/KiCad/STL/3MF/OBJ/glTF/GLB/USD/point clouds/URDF/SDF/MJCF/DXF/SVG | `crates/io/src/formats.rs` (26 `id:` rows); unchanged from v0.54.1 (`git diff` empty for this file) | implemented |
| 14 | Drawings: **154** `drawing.*` ids, **109** without a planned marker; `drawing.export` writes SVG/PNG/PDF/DXF | live `commands` filtered by prefix and `planned`; `crates/engine/src/cmd/{drawing.rs,drawing_export.rs}`, live `commands --id drawing.export` (`format?: svg (default) | png | pdf | dxf`) | implemented (45 planned) |
| 15 | Engineering checks are read-only commands (`inspect.holes`, `inspect.machinability`, `inspect.tolerance_stack`, `inspect.sweep_clearance`, `inspect.free_occurrences`, `assembly.stability`, `motion.load_case`) | `crates/engine/src/cmd/{holes,machinability,tolerance_stack,sweep_clearance,free_occurrences,assembly_stability,motion_load_case}.rs`; live `commands --id …` | implemented |
| 16 | Certify Geometry is a saved design setting (default off) with format-78 persistence | live `commands --id document.certify_geometry`; `crates/doc/src/document.rs` (`certify_geometry: false`); `crates/doc/src/format/v78/certify-geometry.rs` | implemented |
| 17 | Plugins stay at **15** commands and WIT `craft:plugin@0.2.0` (unchanged diff); screens desktop only | live `commands plugin.` (15); `git diff v0.54.1..HEAD -- crates/craft-plugin/wit/plugin.wit` is empty; `crates/craft-plugin/src/screen.rs` | implemented (experimental) |
| 18 | 7 in-repo agent skills, 6 embedded, served by `skill_reference` and now by `solidcraft-cli skill` | `skills/*/` (7 folders); `crates/mcp/src/skill_reference.rs` (`SKILLS`, new `skills()`/`skill_file()` used by the CLI); live `skill` lists 6 | implemented |
| 19 | Oracle **90/90** (69 analytic, 21 FreeCAD); README still says "75 of 76" | `docs/oracle.md` "**90 / 90 cases pass**; sources: 69 analytic, 21 freecad"; `README.md` | implemented (doc drift) |
| 20 | Platform extras: a Mac App Store build (sandboxed, no self-updater, security-scoped bookmarks) and SpaceMouse Enterprise LCD support (`space-mouse` decodes HID multi-axis devices) | `packaging/macos/{mas.sh,mas-signing.sh,mas-entitlements.plist,mas_profiles.py}`; `crates/bookmarks/src/lib.rs`; `apps/solidcraft/Cargo.toml` (`mas = ["solidcraft-ui-egui/mas", "solidcraft-bookmarks/mas"]`); `crates/space-mouse/src/`; `docs/3d-mouse.md` | implemented (packaging/GUI; not built here) |

## 2. Counts, with the method used

| Surface | v0.55.0 (measured) | v0.54.1 | Method |
|---|---:|---:|---|
| Engine commands | **1 062** (45 planned) | 1 028 (45 planned) | `solidcraft-cli commands` parsed as JSON, length; `planned` field |
| Typed contracts | **995 both / 65 neither / 2 input only** | 961 / 65 / 2 | `solidcraft-cli commands --schemas`; both `input` and `output` non-null |
| Schema exemptions | **2** (`solid.hole`, `solid.loft`) | 2 | non-comment lines in `crates/engine/src/schema/unconverted.txt` |
| MCP tools | **35 total, 8 listed (14 bridged)** | 35, 8 | `tool(...)` names in `crates/mcp/src/tools.rs`; live `tools/list` with/without `--all-tools`; `CORE_TOOLS`/`ASSISTANT_TOOLS` |
| CLI verbs | **29** (24 + 5) | 28 (23 + 5) | `COMMANDS` rows in `apps/solidcraft-cli/src/lib.rs`; `--help` |
| CLI flags | **103** literals, unchanged | 103 | `--[a-z][a-z0-9-]+` literals in `apps/solidcraft-cli/src`, diffed against v0.54.1 |
| Control methods | **104** | 104 | unique backticked ids in the first column of the method tables in `docs/control-protocol.md` |
| Format-registry rows | **26** | 26 | `id:` entries inside `pub static FORMATS` in `crates/io/src/formats.rs` |
| Workspace crates | **58** (+14, −1) | 45 | `git ls-tree -d --name-only v0.54.1 crates/` vs `ls -d crates/*/` |
| Top-level docs pages | **167** | 166 | `ls docs/*.md` |
| In-repo agent skills | **7** | 7 | `ls -d skills/*/` |
| Embedded skills | **6** | 6 | `Skill { name: … }` in `crates/mcp/src/skill_reference.rs`; live `skill` |
| Oracle cases | **90/90** (69 analytic / 21 FreeCAD) | 90/90 | `docs/oracle.md` summary line and per-case Source column |
| Design format | **78** | 77 | `crates/doc/src/format.rs` + `v78/` (29 files); 22 base + 56 folders |
| Drawing format | **15** | 14 | `crates/doc/src/drawing/format/v15/` (7 files); 1 base + 14 folders |
| Drawing ids | **154** (109 live) | 139 (94) | live `commands` filtered by `drawing.` and `planned` |
| Plugin commands | **15** | 15 | live `commands plugin.` |
| `docs/features.md` rows | **1 002 of 1 062** (60 missing) | 1 002 of 1 028 (26 missing) | Id column parsed per table row, compared to the live registry |
| Parameters per design | **100 000** (`MAX_PARAMS`) | 10 000 | `crates/doc/src/document.rs` |
| Control port | **27878**, next free to 27893 | same | `docs/control-protocol.md` "What listens"; `crates/ui-egui/src/prefs.rs` |
| CLI zip | **234 425 804 bytes** | 214 853 411 | GitHub release API asset list |
| Python wheel | **576 314 bytes** | 550 641 | GitHub release API asset list |

**Corrections to the previous skill.**
1. `docs/features.md` held **1 002** ids at v0.54.1, not 1 004. Parsing the id column per table row
   gives 1 002 unique ids at both tags; the page's id set is identical between v0.54.1 and v0.55.0.
   The baseline's "24 missing / eight older omissions" was therefore 26 missing / ten older
   omissions (the extra two: `ui.appBarCustomize`, `ui.appBarReset`, beside the eight named).
2. "Rhai … nothing depends on `crates/script`" is no longer true: `crates/engine/Cargo.toml` now
   depends on `craft-script` (`crates/script`), used by `crates/engine/src/generator/script.rs`.
   General design scripting is still the JSON command list (`docs/scripts.md`).
3. The previous skill's "`screenshot`/`ui.render`" is wrong: there is no `ui.render` id (the `ui.*`
   registry is `ui.assistant`, `ui.palette`, `ui.toggle_visibility`, `ui.dialog_ok`, `ui.appBarCustomize`,
   `ui.appBarReset`). Visual evidence comes from MCP `screenshot`, the CLI's `snapshot`/`render`, or
   `compare_picture`.
4. The release notes' "new app ID" is not new at this tag: v0.54.1 already set
   `MACOS_BUNDLE_ID=io.tangencylabs.solidcraft` in `packaging/macos/package.sh` and shipped
   `crates/io/src/legacy_dir.rs` with `PREVIOUS_APP_IDS = ["ai.storyteller.solidcraft"]`. The notes
   cover 0.54.0 → 0.55.0, including the 0.54.1 patch.

## 3. Drift between docs and code (code wins)

| Doc statement | Code / measured truth |
|---|---|
| `README.md`, `docs/capabilities.md`: "75 of 76" reference parts | `docs/oracle.md`: 90/90 (69 analytic, 21 FreeCAD) |
| `ROADMAP.md`: drawings "not in the app yet"; CAM "There is no CAM in SolidCraft yet" | Drawings: 154 ids, 109 live, a workspace, GD&T, `drawing.check`, `drawing.export` (SVG/PNG/PDF/DXF). CAM: the roadmap is right — `solid.cam` is a cam-profile part feature, no toolpaths |
| `docs/control-protocol.md` launch table: "Let AI agents connect" on "(the default)" | `crates/ui-egui/src/prefs/fields/assistant.rs` `agent_control: bool = false`; no migration turns it on |
| `docs/features.md` lists every command (generated by `cargo xtask features`) | 1 002 of 1 062 ids: the ten older omissions, the 16 from 0.54, and all 34 new ids |
| `docs/design/scripting.md`: "the plan; nothing in it is built yet" | `craft-script` is built and the engine depends on it for generators |
| `skills/README.md`: `solidcraft-reporting` "not embedded" | `crates/mcp/src/skill_reference.rs` embeds reporting (and not `solidcraft-plugins`); live `skill` lists 6 |
| Release notes: shell per-face wall thickness (#19715) | `solid.shell` params are `faces`, `thickness`, `direction`, `tangent_chain`, `body` only (`crates/engine/src/cmd/features.rs`); not in this tag's contract |
| `docs/drawing-sketch-fills.md`: `drawing.export` "currently writes SVG" | it takes `format: svg` (default), `png`, `pdf`, `dxf` |
| Release page (notes): "The builds aren't signed yet" | the installed macOS bundle is notarized (`spctl` accepted, Developer ID); `README.md` says macOS is signed+notarized and Windows is unsigned |

## 4. Re-measured, carried forward, unverified

**Re-measured at v0.55.0:** command ids (1 062) and planned ids (45), the 34-id delta against
v0.54.1, typed-contract coverage (995/65/2 and the 53/12 split), MCP tool names (35) and both default
listings (8 headless, 14 bridged), control methods (104) and the new request fields, CLI verbs (29)
and the unchanged flag set, format rows (26), crates (58), docs pages (167), in-repo and embedded
skills (7 / 6), design format (78, from base + folded folders and 29 change files), drawing format
(15), the live save format, the oracle summary (90/90), the control-channel default (off, port
27878), the schema exemption list (2), plugin command count (15), `MAX_PARAMS` (100 000), and the
release assets.

**Carried forward from earlier audits after re-resolution:** the design-container layout
(`container.json` + `document.json` + `blobs/`), the provenance envelope and its limits, the MCP
file-scope rules (now including the design fence), the control token and limits, the sketch
`created:` contract, the KiCad import options, the plugin sandbox (no WASI, no network, one call one
undo step) and the licensing/clean-room statements. Each was checked against this tree; none
contradicted v0.55.0.

- GUI appearance, dialogs, menu labels and the Mac App Store build were not exercised; claims about
  them come from `README.md`, `docs/control-protocol.md`, `docs/agent-chat.md`, `docs/plugins.md`,
  `docs/forms.md`, `docs/3d-mouse.md`, `packaging/macos/mas*.sh`, `crates/bookmarks/src/lib.rs` and
  the registry's toolbar placement.
- **Signing was verified only from the refusing side.** No signed design was produced:
  `file.save {sign: true}` is refused for scripts and agents, and the app's Save was not run.
- **KiCad import was not exercised**: this tree carries no `.kicad_pcb` fixture.
- **No part was built beyond the CLI probe** (one 40×30×20 box saved as container and JSON).
  Geometric capability lists (fillet/chamfer/boolean extents, Forms behaviour, weld symbols,
  sheet-metal options, the checks' numeric verdicts) are the project's own docs, the registry's
  command contracts and `docs/roadmap-detail.md`.
- **No generator package was installed or run.** The six `generator.*` contracts were read live
  (`commands --id`) and from `crates/engine/src/generator/` and `docs/formats/generator.md`; the Rhai
  sandbox limits are read from code, not exercised.
- **No plugin package was installed or run**, and no live screen was started.
- **The exchange snapshot was not generated** this round; the contract is unchanged from v0.54.1
  (`crates/exchange/src/lib.rs`, `docs/formats/exchange-snapshot.md`).
- The browser build (`apps/solidcraft-web`) was read at doc level: same engine, no plugin execution.
- The 34-id delta is established by literal absence at v0.54.1 plus the arithmetic; the per-id
  modules named in claim 2 were spot-checked (drawing GD&T, generators, sketch groups, route check),
  not all 34.

## 5. Read-only verification commands (exact recipes)

```sh
# from the pinned v0.55.0 checkout; CLI from the installed bundle
git rev-parse HEAD                                    # 021f71592a29056834e713a49926b41980b15825
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" --version   # solidcraft-cli 0.55.0

# headline counts
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands | jq length          # 1062
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands \
  | jq '[.[] | select(.planned)] | length'                                                # 45
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands --schemas \
  | jq '[.[] | select(.input != null and .output != null)] | length'                      # 995
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands --schemas \
  | jq '[.[] | select(.input == null and .output == null)] | length'                      # 65
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands --schemas \
  | jq '[.[] | select(.input != null and .output == null)] | length'                      # 2

# MCP: 8 by default, 35 with --all-tools (one initialize, then tools/list)
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"p","version":"0"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
| "/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" mcp --headless \
| jq -r 'select(.id==2) | .result.tools | length'                                         # 8
# add --all-tools to the mcp call for 35

# the 34-id delta: every live id that is not a quoted literal in the old tree
for id in $(jq -r '.[].id' <( "/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands )); do
  git grep -q -F "\"$id\"" v0.54.1 -- crates/engine/src || echo "$id"
done                                                                                      # 34 lines

# zero-removal cross-check in one python pass
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands > live.json
git show v0.54.1:docs/features.md > features-0.54.md
python3 - <<'PY'
import json, re
live = {c["id"] for c in json.load(open("live.json"))}
rows = set()
for l in open("features-0.54.md"):
    if l.startswith("|"):
        cells=[c.strip() for c in l.strip().strip("|").split("|")]
        if len(cells) >= 2 and re.fullmatch(r"`([a-z0-9_.]+)`", cells[1]):
            rows.add(cells[1].strip("`"))
print(len(rows), len(rows - live), len(live - rows))   # 1002 0 60
PY

# static counts
perl -0777 -ne 'while (/\btool\(\s*\n?\s*"([a-z_0-9]+)"/g) { print "$1\n" }' \
  crates/mcp/src/tools.rs | sort -u | wc -l                                              # 35
grep -c 'listed: true'  apps/solidcraft-cli/src/lib.rs                                   # 24
grep -c 'listed: false' apps/solidcraft-cli/src/lib.rs                                   # 5
grep -cE '^\s+id: "' crates/io/src/formats.rs                                            # 26
ls -d crates/*/ | wc -l                                                                  # 58
ls docs/*.md | wc -l                                                                     # 167
ls -d skills/*/ | wc -l                                                                  # 7
ls crates/doc/src/format/v78/ | wc -l                                                    # 29
ls crates/doc/src/drawing/format/v15/ | wc -l                                            # 7
grep -c 'planned!' crates/engine/src/cmd/drawing_ui.rs                                   # 45
grep -c '| analytic |' docs/oracle.md                                                    # 69
grep -c '| freecad' docs/oracle.md                                                       # 21
grep -n 'MAX_PARAMS' crates/doc/src/document.rs                                          # 100_000

# format numbers: base + folded folders
# designs: 22 + (v23..v78 = 56) = 78 ; drawings: 1 + (v2..v15 = 14) = 15
ls -d crates/doc/src/format/v*/ | wc -l                                                  # 56
ls -d crates/doc/src/drawing/format/v*/ | wc -l                                          # 14
```

A live probe save confirms the number from the file itself:

```sh
printf '%s\n' '{"commands":[{"command":"solid.box","params":{"length":40,"width":30,"height":20}}]}' > build.json
solidcraft-cli run build.json --save part.sc     && unzip -p part.sc document.json | jq -r .format  # solidcraft/78
solidcraft-cli run build.json --save part.json   && jq -r .format part.json                          # solidcraft/78
solidcraft-cli eval part.sc                      # 24 000 mm3, 5 200 mm2, bbox 40x30x20, measured_by: smlib
```

The `eval` reply on that box confirms the measurement provenance the skill relies on: `volume_mm3:
24000.0`, `area_mm2: 5200.0`, `closed: true`, `kernel.face_types {plane: 6}` and
`measured_by: "smlib"` — exact B-rep mass properties, not a tessellation.

## 6. CLI availability (measured 2026-12-05)

- Release asset: `solidcraft-cli-0.55.0-macos-universal.zip`, 234 425 804 bytes (223.6 MB),
  `https://github.com/tangency-labs/solidcraft/releases/download/v0.55.0/`,
  `sha256:4b32f57a7cbee6bf2df16e84821ddcb6169077334414fed16a0bf499f75f07d6` (GitHub asset digest;
  the DMG has `821bba7df3a24f9fc2ea2e03914d0a86c89720d4203813fa5e079045b24f4274` — do not confuse the
  two).
- Wheel: `solidcraft-0.55.0-py3-none-any.whl`, 576 314 bytes,
  `sha256:3688d062f3c839fc2a816cb1805f71519ef8e68a9a1a792a39bb11fd3780c0b8`; one pure-Python wheel for
  every platform that fetches the matching CLI on first run, so `uvx solidcraft mcp` works. The
  version is dynamic (`python/pyproject.toml` `[tool.hatch.version]` reads
  `src/solidcraft/_generated/__init__.py`, generated at build), so the wheel is the authority.
- Bundle: `/Applications/SolidCraft.app/Contents/MacOS/` holds `SolidCraft` and `solidcraft-cli`;
  the latter prints `solidcraft-cli 0.55.0`, so a launcher install can use the bundle copy directly.
  `apps/solidcraft-cli/src/lib.rs` explains why the bundle copy is a launcher for the app's own
  executable with `--cli` (`invoked_as_cli`, `program()`), and the zip's top folder is
  `solidcraft-cli-0.55.0-macos-universal/` (`packaging/macos/package.sh`).
- The release API reports `prerelease: false` for v0.55.0 even though the notes say "ships as a
  prerelease"; the tag and the installed bundle agree, which is what matters for the pin.
