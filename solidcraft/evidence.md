# SolidCraft — evidence ledger (tag v0.60.1)

**AGENTS-IMPACT:** the control/auth surface changed in this round. (1) The control channel's
method set grew from **104 to 106**: `ui.describe` (a module's settled UI tree, stable `NodeId`s,
desktop host capabilities, translated strings) and `ui.intent` (posts a node activation
`{node, instance, act, phase}` or a batch to the desktop intent queue and reports per-input
outcomes) — a structured way for an agent to inspect and drive the UI instead of pixel input
(`docs/control-protocol.md` "Described UI"; both extracted from the method tables). (2) Token
authentication itself is unchanged (32 random bytes → 64 hex in `control/<PORT>.token`,
`SOLIDCRAFT_CONTROL_TOKEN` min 32 chars, `SOLIDCRAFT_CONTROL_DIR`, 16 connections, 16 MiB/line,
60 s/3600 s, loopback only, still **off on a new install**), but `control/current.port` is now
written atomically with 0600/0700 permissions (unique temp file, `rename`, no symlink traversal)
and the default Windows data folder skips `icacls`; token files keep their restricted permissions
(`crates/control/src/auth.rs`). (3) The MCP default listing changed from 8 to **9 core tools**
(`screenshot` joined `CORE_TOOLS`) and `--step-mode` / `SOLIDCRAFT_MCP_STEP_MODE=1` adds a `delta`
to `execute`, `call_command` and `batch` (`crates/mcp/src/{tools.rs,options.rs,step_delta.rs}`);
MCP HTTP Bearer-token handling is unchanged. (4) The CLI gained the leading `--kernel`,
`--kernel-route` and `--kernel-fallback` flags (a measurement seam; shipped builds compile only
solidcore) and `--step-mode`; no control flag changed. The repo AGENTS.md line for SolidCraft
("`SOLIDCRAFT_CONTROL_TOKEN` or the app's token file for that port (the token is scoped to the port
the app opened)") still holds unchanged; what needs updating there is the protocol method list and
any "8 core tools" wording (now 9, plus `--step-mode`).

Audit basis: the source is tag **`v0.60.1`**, commit **`17e13cd392b799721afaeaba5286c18bff01d9ea`**
("Merge main into release for 0.60.1", 2026-12-10), inspected **2026-12-10**. `git rev-parse HEAD`
in the pinned read-only checkout returns it and `git describe --tags` returns `v0.60.1`. The
installed bundle matches: `CFBundleShortVersionString` 0.60.1, `CFBundleIdentifier`
`io.tangencylabs.solidcraft`, notarized Developer ID (`spctl`: "accepted, source=Notarized Developer
ID"), Mach-O universal (x86_64 arm64); its binaries print `solidcraft 0.60.1` and
`solidcraft-cli 0.60.1`, and the MCP `version` tool reports
`{"commit":"17e13cd392b799721afaeaba5286c18bff01d9ea","mode":"headless","version":"0.60.1"}`. The
GUI was never launched. Every live count below came from the bundle's own `solidcraft-cli`
(`commands`, `commands --schemas`, `commands --id`, `--help`, `skill`, `mcp --headless` over stdio),
plus probe saves and builds. The previous round audited v0.55.0
(`021f71592a29056834e713a49926b41980b15825`).

## Live probe readings (START and END)

| When | Command | Output |
|---|---|---|
| START (2026-12-10, before any measurement) | `/Applications/SolidCraft.app/Contents/MacOS/SolidCraft --version` (30 s timeout) | `solidcraft 0.60.1` |
| START | `/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli --version` | `solidcraft-cli 0.60.1` |
| END (after all measurement) | same two commands | `solidcraft 0.60.1` / `solidcraft-cli 0.60.1` |

No launcher update landed mid-round: the installed bundle was 0.60.1 at both readings and the MCP
`version` tool reports the tag's commit, so every count below is the tag's own.

## Round 2026-12-10 (refresh, v0.55.0 -> v0.60.1)

- Re-pinned to **v0.60.1** = `17e13cd392b799721afaeaba5286c18bff01d9ea`; installed bundle 0.60.1
  (binaries print `solidcraft 0.60.1` / `solidcraft-cli 0.60.1`; MCP `version` reports the commit).
- Range: six releases, five minor — v0.56.0 (2026-12-05), v0.57.0 (12-06), v0.58.0 (12-07),
  v0.59.0 (12-08), v0.60.0 (12-10T01:31Z), v0.60.1 (12-10T07:18Z). All non-prerelease except the
  nightlies and the `.1`/`.2`/`.3` prereleases, which are not audited here.
- `git diff --shortstat v0.55.0..HEAD`: **5 292 files changed, 689 358 insertions(+), 678 962
  deletions(−)**. The range is a squashed release merge per release; treat the id deltas as the
  meaningful size.
- Live registry: `commands` = **1 141** ids (1 062 at v0.55.0), **44** with a `planned` field.
- The 79 ids that do not occur as a quoted literal anywhere in `crates/engine/src` at v0.55.0 are
  exactly the 79 additions (checked id by id against the live registry). No id was removed:
  1 062 + 79 = 1 141, and the one literal "removal" (`solid.cam`) is a false positive — the id is
  still live at v0.60.1 but built dynamically rather than as a quoted literal.
- Live schema sweep: `commands --schemas` = **1 075 with both** schemas, **64 with neither**, **2
  with input only** (`drawing.create`, `drawing.set`); 995/65/2 at v0.55.0. Of the 64 with neither,
  52 are `drawing.*` and 12 are file (3), solid (2), component (2), assembly (2), occurrence (1),
  inspect (1) and view (1). `crates/engine/src/schema/unconverted.txt` still lists **2** ids
  (`solid.hole`, `solid.loft`).
- Planned ids: **45 -> 44**, all `drawing.*`; 14 are `.planned` placeholders, so **30** are
  genuinely unimplemented (31 at v0.55.0). The one removed from the planned list is
  **`drawing.view.break`**, now implemented (Break View, 0.59.0).
- Live MCP: `tools/list` = **9** core tools (`find_commands`, `call_command`, `batch`,
  `inspect_design`, `measure`, `body_topology`, **`screenshot`**, `pending`, `skill_reference`);
  `--all-tools` = **35** (same 35 names as v0.55.0); `initialize` reports
  `serverInfo {name: "solidcraft", title: "SolidCraft", version: "0.60.1"}`. With a desktop backend
  and an external client, `Tools::list` adds `ASSISTANT_TOOLS`, so a bridged external client sees
  **15** (`crates/mcp/src/server.rs`, `crates/mcp/src/options.rs`).
- Control channel: **106** methods (104 at v0.55.0; the two additions are `ui.describe` and
  `ui.intent`). Token, port, limits and the off-by-default setting are unchanged; the
  `current.port` write is hardened as described in the AGENTS-IMPACT line
  (`crates/control/src/auth.rs`, `crates/control/src/server.rs`, `docs/control-protocol.md`).
- CLI: `COMMANDS` holds **29** rows (24 `listed: true`, 5 `listed: false`) — same verbs and names as
  v0.55.0. Flag literals (`--[a-z][a-z0-9-]+` in `apps/solidcraft-cli/src`) went **103 -> 108**:
  `--kernel`, `--kernel-route`, `--kernel-fallback`, `--step-mode` are real; `--strict` occurs only
  in a source comment, so the real additions are four. App flags in `apps/solidcraft/src` are
  identical (18).
- Format: **design 86** (folders `v23..v86` = 64; `HAND_WRITTEN = 22`; 22 + 64 = 86; **3** files in
  `crates/doc/src/format/v86/`), **drawing 22** (`v2..v22` = 21; base 1 + 21 = 22; **3** files in
  `crates/doc/src/drawing/format/v22/`); `crates/doc/src/format/pending/` holds only `README.md`.
- Formats registry: **26 -> 27** rows (`crates/io/src/formats.rs`); the new row is `drawing`
  (`.scdwg`). New extension constants: `PART_EXT = "scprt"`, `ASSEMBLY_EXT = "scasm"`,
  `DRAWING_EXT = "scdwg"`, `TEMPLATE_EXT = "scdwgt"`; `DESIGN_EXTS = ["sc", "scprt", "scasm",
  "solidcraft"]` (`crates/io/src/lib.rs`).
- Crates: **58 -> 65** workspace crates (depth-1 `crates/*/` with `Cargo.toml`); the seven new ones
  are `engine-app`, `engine-cam`, `feature-contact`, `feature-forms`, `image-orientation`,
  `kernel-solidcore` and `ui-intent`. Top-level docs pages: **167 -> 171** (`docs/*.md`).
- Live probe saves (`solidcraft-cli run box.json --save …`, a 40×30×20 box):
  - `probe.sc`: members `document.json`, `container.json`, `cache/model.json`, `cache/bodies.bin`,
    `cache/thumbnail.json`, `cache/thumbnail.png`; `container.json` is
    `{"format":"solidcraft-container/1"}`; `document.json` has `"format":"solidcraft/86"` and no
    `format_pending`.
  - `probe.scprt`: same container, same `solidcraft/86` document — the part-file label changes
    nothing about the content.
  - `probe.json`: 544-byte plain JSON, `"format":"solidcraft/86"`.
  - `textconv probe.sc` prints the container line, then `document.json`, then one line per other
    member with its size and SHA-256.
  - `eval probe.sc`: `volume_mm3 24000.0`, `area_mm2 5200.0`, bbox 40×30×20, `closed: true`,
    `kernel.face_types {plane: 6}`, `measured_by: "smlib"`, mass 30.96 g (default 1.29 g/cm³).
- Live build probe for new modelling commands (`run feat.json --results`): `solid.wedge` built
  `Body1` (40×20×20 wedge, 51 ms); `gear.insert {module: 2, teeth: 20, face_width: 10}` returned
  `pitch_diameter 40.0`, `tip_diameter 44.0`, `root_diameter 35.0`, `base_diameter 37.5877` and a
  new component/occurrence. `named_selection.save` with no selection was refused with
  "nothing to keep: select something first, or give `items`" — the headless contract needs `items`.
- Release manifest (GitHub API): v0.60.1 has **62 assets**. CLI zips are arch-specific since
  0.58.0: `solidcraft-cli-0.60.1-macos-aarch64.zip` 119 554 852 bytes
  (`sha256:7eafd4ea93be6920497f84e976d86292bbb1b65d2f43421ffb6c7cd4737af5ec`) and
  `solidcraft-cli-0.60.1-macos-x86_64.zip` 133 641 492 bytes
  (`sha256:fc629dd18e4c3f8b29d3bd068599fdf41b81eb3b6af3ff174d5207bf2d39032e`); wheel
  `solidcraft-0.60.1-py3-none-any.whl` 634 896 bytes
  (`sha256:a505d8863a53d83ebbf987a39df401d5ccde4ced1a45149c127dd4d88f310f55`); DMGs
  `solidcraft-0.60.1-macos-universal.dmg` 267 429 101 bytes,
  `-macos-aarch64.dmg` 124 699 215 bytes, `-macos-x86_64.dmg` 144 975 908 bytes. The universal DMG
  is kept for updating 0.56-and-older installs; the launcher-installed bundle here is universal.

## The 79 new command ids (v0.55.0 -> v0.60.1)

All are present in the live registry and absent as quoted literals from `crates/engine/src` at
v0.55.0; none is planned.

- **Model-based definition (19):** `annotation.begin`, `annotation.cancel`, `annotation.check`,
  `annotation.choices`, `annotation.datum.add|delete|edit|inspect`, `annotation.finish`,
  `annotation.frame.add|delete|edit|inspect`, `annotation.list`, `annotation.plane.add|delete|edit|list`,
  `annotation.standard` (`crates/engine/src/cmd/{annotation.rs,annotation_mode.rs,annotation_check.rs}`;
  `docs/rfcs/0025-model-based-definition.md`, `docs/formats/step-pmi.md`).
- **Review markups (9):** `markup.add|delete|edit|image|list|reject|reopen|reply|resolve`
  (`crates/engine/src/cmd/markups.rs`; `docs/review-markups.md`).
- **Named selections (6):** `named_selection.apply|delete|list|rename|save|update`
  (`crates/engine/src/cmd/named_selection.rs`).
- **Cable routes (6 new, beside `route.check`):** `route.accept`, `route.body`, `route.create`,
  `route.delete`, `route.edit`, `route.list` (`crates/engine/src/cmd/routes.rs`, `route_check.rs`).
- **Part/assembly/drawing files (7):** `component.mirror`, `component.save_part`,
  `component.split_all`, `drawing.open_file`, `drawing.save_file`, `drawing.template.import`,
  `drawing.object.move` (`crates/engine/src/cmd/{component_mirror.rs,drawing_file.rs,drawing_object.rs}`).
- **Send to App / export check (3):** `file.apps`, `file.send_to_app`, `file.verify_export`
  (`crates/engine/src/cmd/file.rs`, `export_stamp.rs`).
- **Weldments (6):** `weld.execution_class`, `weld.export`, `weld.import_points`, `weld.size_up_to`,
  `weld.status`, `weld.symbol.place` (`crates/engine/src/cmd/weld.rs`).
- **Sheet metal / welds (3):** `sheet.jog`, `sheet.bend_notes.add`, `frame.end_plate`,
  plus `frame.end_plate.inspect` (`crates/engine/src/cmd/{sheet.rs,frame_end_plate.rs}`).
- **Inspection and model (7):** `inspect.thickness`, `inspect.overhang`, `inspect.overhang.report`,
  `inspect.control_net`, `inspect.control_net_check`, `model.control_net`, `body.triangle_edges`
  (`crates/engine/src/cmd/{surface_analysis.rs,control_net.rs}`).
- **Sketch and view (4):** `sketch.dimension_tolerance`, `sketch.set_color`, `view.review`,
  `solid.wedge` (`crates/engine/src/cmd/{sketch.rs,view_navigation.rs,features.rs}`).
- **Assemble mode (3):** `assemble.begin`, `assemble.cancel`, `assemble.finish`
  (`crates/engine/src/cmd/assemble_mode.rs`).
- **Gears (2):** `gear.insert`, `gear.edit` (`crates/engine/src/cmd/{gears.rs,gear_profile.rs}`).
- **Bend notes (3):** `bend_note.delete`, `bend_note.list`, `bend_note.place`.

## 1. Capability claims -> evidence -> tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **1 141** engine commands, **44** marked planned (14 `.planned` shadows, so 30 unimplemented), all in drawings | live `commands` (1 141 ids; 44 with `planned`; 14 ending `.planned`); `crates/engine/src/cmd/mod.rs` `gather_command_specs`; `crates/engine/src/cmd/drawing_ui.rs` | implemented |
| 2 | **79** ids added since v0.55.0, none removed (the list above) | each is absent as a quoted literal from `git grep v0.55.0 -- crates/engine/src`; arithmetic 1 062 + 79 = 1 141 with the planned set shrinking by one (implemented `drawing.view.break`) | implemented |
| 3 | **1 075 of 1 141** commands carry both typed input and output JSON Schemas; 64 neither, 2 input only | live `commands --schemas`, counting non-null `input`/`output`; `crates/engine/src/schema/unconverted.txt` (2); coverage test warns only (`SCHEMA_RULE_STRICT: bool = false`, `crates/engine/tests/unit/schema/coverage_tests.rs`) | implemented (partial coverage) |
| 4 | MCP has **35 tools**, lists **9** by default and **15** when bridged to the desktop for an external client; `--all-tools` lists 35; `--step-mode` adds `delta` | `crates/mcp/src/tools.rs` (`CORE_TOOLS` with `screenshot`, `ASSISTANT_TOOLS`); `crates/mcp/src/server.rs` `Tools::list`; `crates/mcp/src/options.rs` (`core_tools`, `step_mode`); `crates/mcp/src/step_delta.rs`; `docs/mcp.md`; live `tools/list` 9 and `--all-tools` 35 | implemented (assistant bridge desktop only) |
| 5 | Control channel: **106** documented methods, 64-hex token in `control/PORT.token`, `control/current.port`, 16 connections, 16 MiB per line, 60 s / 3600 s; **off on a new install** (port 27878) | unique backticked ids in the first column of the method tables in `docs/control-protocol.md`; `crates/control/src/auth.rs` (`MIN_TOKEN_LEN = 32`, atomic port write); `crates/control/src/server.rs` (`MAX_CONNECTIONS = 16`, `MAX_LINE = 16 << 20`, `Waits {60, 3600}`, `new_token` 32 bytes); `crates/ui-egui/src/prefs/fields/assistant.rs` (`agent_control: bool = false`, `agent_control_port: u16 = 27878`) | implemented |
| 6 | Control channel gained **`ui.describe`** (UI tree, NodeIds, host caps, strings) and **`ui.intent`** (intent queue with per-input outcomes) | `docs/control-protocol.md` "Described UI" and the UI method table; `crates/control/src/request.rs`; `crates/ui-egui` intent module; live count 106 | implemented |
| 7 | CLI has **29 verbs** (24 listed + 5 unlisted), same set as v0.55.0; four new real flags (`--kernel`, `--kernel-route`, `--kernel-fallback`, `--step-mode`) | `apps/solidcraft-cli/src/lib.rs` `COMMANDS` (24 `listed: true`, 5 `listed: false`), `kernel_flags`, `USAGE_MCP`; flag-literal diff 103 -> 108 with `--strict` a comment false positive; live `--help` | implemented |
| 8 | Design files can be split into **`.scprt`** parts, **`.scasm`** assemblies, **`.scdwg`** drawings and **`.scdwgt`** templates; the extension is only a label | `crates/io/src/lib.rs` (`PART_EXT`, `ASSEMBLY_EXT`, `DRAWING_EXT`, `TEMPLATE_EXT`, `DESIGN_EXTS`); live `commands --id {component.save_part,component.split_all,drawing.save_file,drawing.template.import}`; live `.scprt` probe save; release notes v0.57.0 | implemented |
| 9 | Native design is a ZIP container (`container.json`, `document.json` format **86**, content-addressed `blobs/`, optional `cache/` and `provenance/log.cbor`); drawing format **22** | live probe save (6 members, `"format":"solidcraft/86"`); `crates/format/src/container.rs`; `crates/doc/src/format.rs` (`HAND_WRITTEN = 22`; v23..v86 = 64); `crates/doc/src/drawing/format/v22/` (v2..v22 = 21) | implemented |
| 10 | Format registry is **27** rows; the `drawing` row (`.scdwg`) is the addition | `crates/io/src/formats.rs` (`FormatSpec` rows); `git show v0.55.0:crates/io/src/formats.rs` (26) | implemented |
| 11 | **Model-based definition**: 19 `annotation.*` commands place datums, feature control frames, toleranced dimensions and notes on annotation planes; `annotation.choices` gates what a pick allows; `annotation.check` reports problems; `file.export_step {pmi: true}` writes AP242 semantic PMI and names what it did not write | live `commands --id annotation.*`; `crates/engine/src/cmd/{annotation.rs,annotation_mode.rs,annotation_check.rs}`; `docs/rfcs/0025-model-based-definition.md`; `docs/formats/step-pmi.md` | implemented (bounded subset; see `not_written`) |
| 12 | **Review markups** are a sidecar JSON set (`<design>.sc.markups.json`, format 1, locked folder) with threads, pictures stored in the design container, and per-anchor `found` state; the 9 `markup.*` commands need no window | `docs/review-markups.md`; `crates/engine/src/cmd/markups.rs`; live `commands --id markup.*` | implemented |
| 13 | **Cable routes**: create/edit/list/delete/accept, build the cable body, and `route.check` reports length/bends/slack/clearance along a motion study | live `commands --id route.*`; `crates/engine/src/cmd/{routes.rs,route_check.rs}` | implemented |
| 14 | **New modelling**: Wedge, Insert/Edit Gear, sheet Jog, Endplate Connector, mirrored components, named selections, thickness and overhang analysis, control-net analysis; weld status/export/import and bend notes | live `commands --id` for each; probe build of `solid.wedge` and `gear.insert`; `crates/engine/src/cmd/{features.rs,gears.rs,sheet.rs,frame_end_plate.rs,component_mirror.rs,named_selection.rs,surface_analysis.rs,control_net.rs,weld.rs}` | implemented (probe-built: wedge, gear) |
| 15 | Drawings: **158** `drawing.*` ids, **114** without a planned marker; `drawing.export` writes SVG/PNG/PDF/DXF; Break View implemented | live `commands` filtered by prefix and `planned`; `crates/engine/src/cmd/{drawing.rs,drawing_export.rs}`; planned diff removes `drawing.view.break` | implemented (44 planned) |
| 16 | Engineering checks are read-only commands (`inspect.holes`, `inspect.machinability`, `inspect.tolerance_stack`, `inspect.sweep_clearance`, `inspect.free_occurrences`, `assembly.stability`, `motion.load_case`, `inspect.thickness`, `inspect.overhang`, `route.check`) | `crates/engine/src/cmd/{holes,machinability,tolerance_stack,sweep_clearance,free_occurrences,assembly_stability,motion_load_case,surface_analysis,route_check}.rs`; live `commands --id …` | implemented |
| 17 | Plugins stay at **15** commands, WIT `craft:plugin@0.2.0`, with `storage@0.1` design data (≤1024 files) and file-scoped native calls | live `commands plugin.` (15); `crates/craft-plugin/wit/plugin.wit`; `README.md` plugin data rules; `docs/plugins.md` | implemented (experimental) |
| 18 | 7 in-repo agent skills, 6 embedded, served by `skill_reference` and `solidcraft-cli skill` | `skills/*/` (7 folders); `crates/mcp/src/skill_reference.rs` (`SKILLS` with 6); live `skill` | implemented |
| 19 | Oracle **90/90** in the generated report (69 analytic, 21 FreeCAD), but **91** case directories now (`96-frame-tower` is not in the report) | `docs/oracle.md` "**90 / 90 cases pass**"; `tests/oracle/` (91 directories, 90 table rows); `README.md` still says "75 of 76" | implemented (doc drift) |
| 20 | Platform extras: a Mac App Store build (sandboxed, no self-updater, security-scoped bookmarks), SpaceMouse support, and a kernel seam that ships only solidcore | `packaging/macos/{mas.sh,mas-signing.sh,mas-entitlements.plist,mas_profiles.py}`; `crates/bookmarks`; `crates/space-mouse`; `crates/kernel/Cargo.toml` (`backend-occt`/`backend-loopback` off by default, "no build we ship turns it on"); `crates/kernel-api` | implemented (packaging/GUI; not built here) |

## 2. Counts, with the method used

| Surface | v0.60.1 (measured) | v0.55.0 | Method |
|---|---:|---:|---|
| Engine commands | **1 141** (44 planned) | 1 062 (45 planned) | `solidcraft-cli commands` parsed as JSON, length; `planned` field |
| Typed contracts | **1 075 both / 64 neither / 2 input only** | 995 / 65 / 2 | `solidcraft-cli commands --schemas`; both `input` and `output` non-null |
| Schema exemptions | **2** (`solid.hole`, `solid.loft`) | 2 | non-comment lines in `crates/engine/src/schema/unconverted.txt` |
| MCP tools | **35 total, 9 listed (15 bridged)** | 35, 8 (14) | live `tools/list` with/without `--all-tools`; `CORE_TOOLS`/`ASSISTANT_TOOLS` in `crates/mcp/src/tools.rs` |
| MCP step mode | **`--step-mode`, `delta` on execute/call_command/batch** | absent | `crates/mcp/src/options.rs` (`STEP_MODE_FLAG`), `crates/mcp/src/step_delta.rs`, `docs/mcp.md` |
| CLI verbs | **29** (24 + 5) | 29 (24 + 5) | `COMMANDS` rows in `apps/solidcraft-cli/src/lib.rs`; live `--help` |
| CLI flags | **108** literals (4 real additions) | 103 | `--[a-z][a-z0-9-]+` literals in `apps/solidcraft-cli/src`, diffed against v0.55.0 |
| Control methods | **106** | 104 | unique backticked ids in the first column of the method tables in `docs/control-protocol.md` |
| Format-registry rows | **27** | 26 | `id:` entries inside `pub static FORMATS` in `crates/io/src/formats.rs` |
| Workspace crates | **65** | 58 | depth-1 `crates/*/` with a `Cargo.toml`; `git ls-tree` at each tag |
| Top-level docs pages | **171** | 167 | `ls docs/*.md` |
| In-repo agent skills | **7** | 7 | `ls -d skills/*/` |
| Embedded skills | **6** | 6 | `Skill { name: … }` in `crates/mcp/src/skill_reference.rs`; live `skill` |
| Oracle cases | **90/90 in the report; 91 case dirs** | 90/90 | `docs/oracle.md` summary line; `ls -d tests/oracle/*/` |
| Design format | **86** | 78 | `crates/doc/src/format.rs` + `v86/` (3 files); 22 base + 64 folders |
| Drawing format | **22** | 15 | `crates/doc/src/drawing/format/v22/` (3 files); 1 base + 21 folders |
| Drawing ids | **158** (114 live) | 154 (109) | live `commands` filtered by `drawing.` and `planned` |
| Annotation ids | **19** | 0 | live `commands annotation.` |
| Markup ids | **9** | 0 | live `commands markup.` |
| Plugin commands | **15** | 15 | live `commands plugin.` |
| `docs/features.md` coverage | **1 002 of 1 141** (139 missing) | 1 002 of 1 062 (60 missing) | id column parsed per table row, compared to the live registry |
| Parameters per design | **100 000** (`MAX_PARAMS`) | 100 000 | `crates/doc/src/document.rs` |
| Control port | **27878**, next free to 27893 | same | `docs/control-protocol.md` "What listens"; `crates/ui-egui/src/prefs.rs` |
| CLI zip (per arch) | **119 554 852 (aarch64) / 133 641 492 (x86_64)** | 234 425 804 (universal) | GitHub release API asset list |
| Python wheel | **634 896 bytes** | 576 314 | GitHub release API asset list |

**Corrections to the previous skill.**
1. The CLI is no longer published as one universal zip: since 0.58.0 the macOS CLI archives are
   `-macos-aarch64.zip` and `-macos-x86_64.zip`. The previous skill's single universal asset name
   and SHA-256 do not exist for 0.60.1. The universal **DMG** still exists, for updating 0.56-and-
   older installs.
2. MCP's default list is **9**, not 8: `screenshot` moved into `CORE_TOOLS`. The 35-tool total and
   the six `assistant_*` bridge tools are unchanged, so the bridged count is 15, not 14.
3. "1 002 of 1 062" in `docs/features.md` did not grow: the page is unchanged between v0.55.0 and
   v0.60.1, so the missing set is now 139 (the 60 older omissions plus all 79 new ids), not 60.
4. The previous skill's "the control channel gained version/document_id/changes" wording is now
   superseded: this round adds `ui.describe`/`ui.intent` and hardens `current.port`; the earlier
   fields remain.
5. The previous skill's reading of `docs/oracle.md` as the live oracle result is now stale in one
   respect: a 91st case directory (`96-frame-tower`) exists and is not in the generated report, so
   the page's "90/90" is a historical replay, not a current one. Replay with
   `solidcraft-cli oracle tests/oracle/*`.

## 3. Drift between docs and code (code wins)

| Doc statement | Code / measured truth |
|---|---|
| `README.md`, `docs/capabilities.md`: "75 of 76" reference parts | `docs/oracle.md`: 90/90 (69 analytic, 21 FreeCAD), and it predates `tests/oracle/96-frame-tower` |
| `ROADMAP.md`: drawings "not in the app yet"; CAM "There is no CAM in SolidCraft yet" | Drawings: 158 ids, 114 live, a workspace with ANNOTATE/LAYOUT/REVIEW/PARTS tabs, GD&T, `drawing.check`, `drawing.export`, `.scdwg` files. CAM: the roadmap is right — `solid.cam` is a cam-profile part feature, no toolpaths |
| `docs/control-protocol.md` launch table: "Let AI agents connect" on "(the default)" | the same file's prose says "off by default", and `crates/ui-egui/src/prefs/fields/assistant.rs` sets `agent_control: bool = false`; the table row is stale |
| `docs/features.md` lists every command (generated by `cargo xtask features`) | 1 002 of 1 141 ids: the 60 older omissions and all 79 new ids |
| `skills/README.md`: `solidcraft-reporting` "not embedded" | `crates/mcp/src/skill_reference.rs` embeds reporting (and not `solidcraft-plugins`); live `skill` lists 6 |
| Release notes v0.60.1: "designs saved in 0.60.1 use design format 86 and drawing format 22" | matches code and the live probe save (`solidcraft/86`) |
| README "macOS: the disk image (Apple silicon and Intel)" | two arch DMGs plus a universal DMG kept for updating 0.56-and-older; the installed bundle is universal |
| README plugin text (previous round): "plugins cannot read or write design data until `storage` arrives" | `storage@0.1` is implemented, with `plugins/<plugin-id>/` in the container (≤1024 files) and file-scoped native calls |

## 4. Release notes summary (v0.55.0 -> v0.60.1)

Summarised from the GitHub release bodies (highlights only; the bodies also carry long fix lists).

- **v0.56.0 (2025-12-05).** Speed: a Join onto a rounded edge 3–7× faster; fillet previews up to
  3× faster; unbuildable fillet corners refused in ~9 s instead of 16 min. Long designs: a
  5 484-feature design opens in 34 s instead of 198 s; undo takes results back instead of rebuilding;
  a design saved with its model keeps failing features' errors. Extrude joins preview live. New
  tools: sheet-metal **Jog**, weldment **Endplate Connector**, **Named Selections**, **Thickness
  Analysis**, overhang highlight, **Insert Gear**, Thicken of a closed sheet to a hollow solid, a
  value number pad for pen/touch, Blender and FreeCAD keyboard/navigation presets. Drawings: drag
  GD&T frames, datums, balloons, tables, revision tags and view labels; fractional-inch dimensions;
  a provenance stamp on exports checked by **Verify Export**; section views draw their cutting line;
  large-assembly views are drawn instead of refused. Also: sketch dimensions in muted lavender,
  mass in kg to two decimals, security fixes.
- **v0.57.0 (12-06).** **Parts, assemblies and drawings as their own files** (`.scprt`, `.scasm`,
  `.scdwg`, template `.scdwgt`; unified `.sc` still default; `component.save_part`,
  `component.split_all`, New Part/Assembly/Drawing File). **3D Notes** pinned to model points.
  Faster fillet editing (preview reused for OK). Tray/tube/box rim fillets mitre inside corners in
  Auto mode. Designs reopen as saved: when a rebuild differs, the saved body wins and the open says
  which body differed. Fixes (Join/Press Pull flicker, Thickness Analysis off-thread, self-folding
  lofts).
- **v0.58.0 (12-07).** First open after an update rebuilds once and caches (7.9 s every open →
  66 ms from the second). New **Annotate tab**: datums, feature control frames, toleranced
  dimensions, notes and weld symbols on annotation planes, with a Browser Annotations folder. Review
  markups as pins beside the design. **Continuity chose per end (G0–G3)** for Loft/Surface Loft,
  fillet Tangent/Curvature, Patch/Extend/Match/Form Surface/Blend Curve. Splines stay one wall/face
  in sweep and surface features. Welds: tapered/rounded ends, any-angle and round-bend joints,
  ISO 10042 aluminium limits, `weld.status`. Wedge primitive, New Component in primitive operations,
  live component patterns, sketch fillet/chamfer across every corner, rigid-connection solving.
  Drawings: settings window, title block from the design, centre lines, placed symbols, delete a
  drawing. Speed/memory work.
- **v0.59.0 (12-08).** Sketch: tap a single line/arc/circle's size to type a new value; pen strokes
  draw one segment each; Sketch Fillet on line/arc ends and crossings; Project a revolved spline's
  exact profile; conflict red. **Pen & Touch**: reorder the pen wheel; "find my pen" in the browser.
  Drawings: **Break View**, and Check Drawing reports record counts and undrawn tables. Modelling: a
  point loft follows up to 16 guide rails; chamfer on a threaded hole rim trims the thread; variable
  rounds on drafted bosses; clearer "no radius can round this edge"; crossing-cylinder joins/cuts
  that were refused now build; weld size checks against the standard.
- **v0.60.0 (12-10T01:31Z).** Joints capture position themselves (Capture position on by default;
  Joint/Rigid Group/Ground no longer ask first). **Assemble mode**: drag parts, geometry commands
  wait, Cancel restores, Finish is one undo step. Speed: slow fillets 37–48% faster, shells of hard
  inner walls up to 32% faster, largest-fit search under 1 s, motion-study steps start from the
  previous one, mass properties 2–3.4× faster. Modelling: Extrude **To Next**, and further fillet,
  shell, STEP-import and parameter work.
- **v0.60.1 (12-10T07:18Z).** Patch release. **Creative Mode reverted** (it shipped in 0.60.0 before
  review; it was off by default and designs are unaffected — a repo grep finds no trace). Boolean,
  fillet and shell fixes (coaxial bore recut, imports that only fail SMLib warning tests, long G2
  rounds, shells of spline extrusions with a blind bore, Offset Face over an overhanging boss; vase
  shells 29% faster). Parameters/expressions/configurations keep values through more edits. A
  refused system thread no longer closes the app or ends an MCP session. Windows Open/Save dialogs
  stay in front. SVG and Gerber import, STEP export checks and material-library export handle more
  files. **Design format 86, drawing format 22**; 0.60.0 designs rebuild booleans/fillets/shells
  once, beside the window, on first open.

## 5. Re-measured, carried forward, unverified

**Re-measured at v0.60.1:** command ids (1 141) and planned ids (44), the 79-id delta against
v0.55.0, typed-contract coverage (1 075/64/2 and the 52/12 split), MCP tool names (35) and both
default listings (9 headless, 15 bridged) plus `--step-mode`, control methods (106) and the
`ui.describe`/`ui.intent` rows, CLI verbs (29) and the flag diff, format rows (27), the new file
extensions, crates (65), docs pages (171), in-repo and embedded skills (7/6), design format (86),
drawing format (22), the live save formats (`.sc`, `.scprt`, `.json`), the oracle report and case
count, the control-channel default (off, port 27878), the schema exemptions (2), plugin command
count (15), `MAX_PARAMS` (100 000), and the release assets.

**Carried forward from earlier audits after re-resolution:** the design-container layout
(`container.json` + `document.json` + `blobs/`), the provenance envelope and its limits, the MCP
file-scope rules (including the design fence), the control token and limits, the sketch `created:`
contract, the KiCad import options, the plugin sandbox (no WASI, no network, one call one undo
step) and the licensing/clean-room statements. Each was checked against this tree; none
contradicted v0.60.1.

- GUI appearance, dialogs, menu labels, Assemble-mode dragging, the Annotate tab's interactive
  behaviour and the Mac App Store build were not exercised; claims about them come from
  `README.md`, `docs/control-protocol.md`, `docs/agent-chat.md`, `docs/rfcs/0025-model-based-definition.md`,
  `docs/plugins.md`, `docs/forms.md`, `docs/3d-mouse.md`, `packaging/macos/mas*.sh` and
  `crates/bookmarks`.
- **Signing was verified only from the refusing side.** No signed design was produced:
  `file.save {sign: true}` is refused for scripts and agents, and the app's Save was not run.
- **PMI export was not exercised end to end**: no annotation was placed (that needs a model face
  pick and an annotation plane) and no STEP file with `pmi: true` was written. The claim rests on
  `docs/formats/step-pmi.md`, the command contracts and `file.export_step`'s `pmi` parameter.
- **Markups were not exercised**: the sidecar format, lock and `found` states are from
  `docs/review-markups.md` and `crates/engine/src/cmd/markups.rs`.
- **Cable routes, thickness/overhang analysis, sheet Jog, Endplate Connector and Assemble mode were
  not run**; their contracts were read live (`commands --id`) and in the named modules.
- **Gears and Wedge were probe-built** (`gear.insert` returned pitch/tip/root/base diameters; the
  wedge built a body in 51 ms); no gear was measured or exported.
- **KiCad/Gerber import was not exercised**: this tree carries no `.kicad_pcb` or Gerber fixture in
  the audited paths.
- **No generator package was installed or run**, and **no plugin package** was installed or run, so
  neither sandbox was exercised this round (both unchanged from v0.55.0).
- The browser build (`apps/solidcraft-web`) was read at doc level: same engine, no plugin execution.

## 6. Read-only verification commands (exact recipes)

```sh
# from the pinned v0.60.1 checkout; CLI from the installed bundle
git rev-parse HEAD                                    # 17e13cd392b799721afaeaba5286c18bff01d9ea
git describe --tags                                   # v0.60.1
"/Applications/SolidCraft.app/Contents/MacOS/SolidCraft" --version        # solidcraft 0.60.1
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" --version    # solidcraft-cli 0.60.1

# headline counts
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands | jq length          # 1141
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands \
  | jq '[.[] | select(.planned)] | length'                                                # 44
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands --schemas \
  | jq '[.[] | select(.input != null and .output != null)] | length'                      # 1075
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands --schemas \
  | jq '[.[] | select(.input == null and .output == null)] | length'                      # 64

# MCP: 9 by default, 35 with --all-tools (one initialize, then tools/list)
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"p","version":"0"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
| "/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" mcp --headless \
| jq -r 'select(.id==2) | .result.tools | length'                                         # 9

# the 79-id delta: every live id that is not a quoted literal in the old tree
for id in $(jq -r '.[].id' <( "/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands )); do
  git grep -q -F "\"$id\"" v0.55.0 -- crates/engine/src || echo "$id"
done | wc -l                                                                              # 79

# static counts
grep -c 'listed: true'  apps/solidcraft-cli/src/lib.rs                                   # 24
grep -c 'listed: false' apps/solidcraft-cli/src/lib.rs                                   # 5
grep -cE '^        id: "' crates/io/src/formats.rs                                       # 27
ls -d crates/*/Cargo.toml | wc -l                                                        # 65
ls docs/*.md | wc -l                                                                     # 171
ls -d skills/*/ | wc -l                                                                  # 7
ls crates/doc/src/format/v86/ | wc -l                                                    # 3
ls crates/doc/src/drawing/format/v22/ | wc -l                                            # 3
ls -d crates/doc/src/format/v*/ | wc -l                                                  # 64
ls -d crates/doc/src/drawing/format/v*/ | wc -l                                          # 21
grep -c 'planned!' crates/engine/src/cmd/drawing_ui.rs                                   # 44
ls -d tests/oracle/*/ | wc -l                                                            # 91
grep -n 'MAX_PARAMS' crates/doc/src/document.rs                                          # 100_000
```

A live probe save confirms the number from the file itself:

```sh
printf '%s\n' '[{"command":"solid.box","params":{"length":40,"width":30,"height":20}}]' > box.json
solidcraft-cli run box.json --save probe.sc      && unzip -p probe.sc document.json | jq -r .format  # solidcraft/86
solidcraft-cli run box.json --save probe.scprt   && unzip -p probe.scprt document.json | jq -r .format # solidcraft/86
solidcraft-cli run box.json --save probe.json    && jq -r .format probe.json                          # solidcraft/86
solidcraft-cli eval probe.sc                     # 24 000 mm3, 5 200 mm2, bbox 40x30x20, measured_by: smlib
```

## 7. CLI availability (measured 2026-12-10)

- Release assets, v0.60.1: `solidcraft-cli-0.60.1-macos-aarch64.zip`, 119 554 852 bytes,
  `sha256:7eafd4ea93be6920497f84e976d86292bbb1b65d2f43421ffb6c7cd4737af5ec`; and
  `solidcraft-cli-0.60.1-macos-x86_64.zip`, 133 641 492 bytes,
  `sha256:fc629dd18e4c3f8b29d3bd068599fdf41b81eb3b6af3ff174d5207bf2d39032e`
  (`https://github.com/tangency-labs/solidcraft/releases/download/v0.60.1/`). The universal DMG
  (`solidcraft-0.60.1-macos-universal.dmg`, 267 429 101 bytes) exists to update 0.56-and-older
  installs; the arch DMGs are 124 699 215 / 144 975 908 bytes.
- Wheel: `solidcraft-0.60.1-py3-none-any.whl`, 634 896 bytes,
  `sha256:a505d8863a53d83ebbf987a39df401d5ccde4ced1a45149c127dd4d88f310f55`; one pure-Python wheel
  for every platform that fetches the matching CLI on first run, so `uvx solidcraft mcp` works.
  The version is dynamic (`python/pyproject.toml` `[tool.hatch.version]`), so the wheel is the
  authority.
- Bundle: `/Applications/SolidCraft.app/Contents/MacOS/` holds `SolidCraft` and `solidcraft-cli`;
  the latter prints `solidcraft-cli 0.60.1`, so a launcher install can use the bundle copy directly.
  `apps/solidcraft-cli/src/lib.rs` explains why the bundle copy is a launcher for the app's own
  executable with `--cli` (`invoked_as_cli`, `program()`); the release zip's top folder is
  `solidcraft-cli-0.60.1-macos-<arch>/` (`packaging/macos/package.sh`).
- The release API reports `prerelease: false` for v0.60.1, and the tag and installed bundle agree,
  which is what matters for the pin.
