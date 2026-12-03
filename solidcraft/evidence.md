# SolidCraft — evidence ledger (tag v0.54.1)

Audit basis: the source is tag **`v0.54.1`**, commit **`c8cf30aafdb524964e11f46a48bc2ccd4009da0f`**
("Release 0.54.1: version bump", 2026-12-02), inspected **2026-12-03**. `git rev-parse HEAD` in the
pinned read-only checkout returns it and `git describe --tags` returns `v0.54.1`. The installed
bundle matches: `CFBundleShortVersionString` 0.54.1, `CFBundleIdentifier`
`io.tangencylabs.solidcraft`, notarized Developer ID (`spctl`: "accepted, source=Notarized Developer
ID"); its binaries print `solidcraft 0.54.1` and `solidcraft-cli 0.54.1`, and the MCP `version`
tool reports `commit c8cf30aafdb524964e11f46a48bc2ccd4009da0f`. The GUI was never launched. Every
live count below came from the bundle's own `solidcraft-cli` (`commands`, `commands --schemas`,
`--help`, `mcp --headless` over stdio). The previous round audited v0.53.0
(`3e72c48cab23928618506027d7832d0477d56b56`).

## Round 2026-12-03b (refresh, v0.53.0 -> v0.54.1)

- Re-pinned to **v0.54.1** = `c8cf30aafdb524964e11f46a48bc2ccd4009da0f`; installed bundle 0.54.1
  (binaries print `solidcraft 0.54.1` / `solidcraft-cli 0.54.1`; MCP `version` reports the commit).
- `git diff --shortstat v0.53.0..HEAD`: **2 037 files, +265 380 / −20 091**. The range holds two
  releases (0.54.0 and the 0.54.1 patch), so the tree diff (not `git log`) is the delta.
- Live registry: `commands` = **1 028** ids (1 012 at v0.53.0), **45** with a `planned` field.
- The 16 ids that do not occur as a quoted literal anywhere in the v0.53.0 tree are exactly the
  16 additions (checked id by id). No id was removed: the v0.53.0 registry reconstructed from
  `git show v0.53.0:docs/features.md` (1 002 rows) plus its 10 known missing ids is 1 012 ids, and
  every one of them is in the live 1 028-id set; the live set minus that reconstruction is exactly
  the 16 new ids. Static extraction of literal `CommandSpec::new("…")` ids rises 851 → 862 (+11);
  five new ids register through a `const CMD` (`assembly.stability`, `inspect.sweep_clearance`,
  `inspect.tolerance_stack`, `motion.load_case`, `solid.cam`), so the literal scan alone undercounts
  by 5.
- Live schema sweep: `commands --schemas` = **961 with both** schemas, **65 with neither**, **2 with
  input only** (945/65/2 at v0.53.0). `crates/engine/src/schema/unconverted.txt` still lists **2**
  ids (`solid.hole`, `solid.loft`).
- Live MCP: `tools/list` = **8** core tools; `--all-tools` = **35** (unchanged). `initialize`
  reports `serverInfo {name: "solidcraft", version: "0.54.1"}`. The tool names are unchanged, but
  their schemas grew this round: `body_topology` gained `face_normal` and an `edges` length range;
  `export` gained `expand_linked`, `pose` and `kinematics` (`crates/mcp/src/tools.rs` diff).
- Format: **design 77** (folders `v23..v77`, base 22 + 55 folded = 77; 27 change files in `v77/`,
  no `pending/`), **drawing 14** (`v2..v14`, base 1 + 13 folded; one file in `v14/`).
- Release manifest: `solidcraft-cli-0.54.1-macos-universal.zip` is 214 853 411 bytes (204.9 MB),
  SHA-256 `447eb6fd9fd2a4df44682a64aee8d5ec7191cc817c38e9c2d150d04ace2142c4`; the wheel
  `solidcraft-0.54.1-py3-none-any.whl` is 550 641 bytes (0.5 MB), SHA-256
  `a5fd59382f6609c989549b3d135c5e62bfed4b9948e33df45fbf01308cd1f90d`. The archive was not
  downloaded this round; the counts above are from the installed bundle, whose version and commit
  match the tag.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **1 028** engine commands, **45** marked planned (14 `.planned` placeholders shadowing a real id, so 31 unimplemented), all in drawings | live `commands` (1 028 ids, `planned` on 45, all `drawing.*`, 14 ending `.planned`); `crates/engine/src/cmd/mod.rs` `gather_command_specs`; `crates/engine/src/cmd/drawing_ui.rs` (`planned!` × 45) | implemented |
| 2 | Exactly **16** command ids added since v0.53.0, none removed: `assembly.stability`, `document.certify_geometry`, `file.package`, `inspect.free_occurrences`, `inspect.holes`, `inspect.machinability`, `inspect.sweep_clearance`, `inspect.tolerance_stack`, `motion.load_case`, `plugin.screen`, `plugin.screen_run`, `plugin.screens`, `sketch.blend_curve3d`, `solid.cam`, `solid.vertex_chamfer`, `view.timeline` | each id is absent from tag v0.53.0 as a literal and present at HEAD: `crates/engine/src/cmd/{assembly_stability,holes,machinability,tolerance_stack,sweep_clearance,free_occurrences,motion_load_case,package_flatten,plugin,sketch_3d,vertex_chamfer,cam}.rs`, `browser.rs`, `file.rs`, `view_navigation.rs`; the v0.53.0 registry rebuilt from `git show v0.53.0:docs/features.md` (1 002 rows) + its 10 known misses = 1 012 ids, all in the live 1 028-id set, and the live set minus it is exactly these 16 | implemented |
| 3 | **961 of 1 028** commands carry both typed input and output JSON Schemas; 65 neither, 2 input only | live `commands --schemas`, counting non-null `input`/`output`; `crates/engine/src/schema/unconverted.txt` (2 ids); coverage test warns only (`SCHEMA_RULE_STRICT: bool = false`, `crates/engine/src/schema/coverage_tests.rs`) | implemented (partial coverage) |
| 4 | MCP has **35 tools**, lists **8 core** ones by default, and still answers the other 27 by name. The name set is unchanged since v0.53.0, but schemas grew: `body_topology` gained `face_normal` + `edges`, `export` gained `expand_linked`, `pose`, `kinematics`; `--http` serves Streamable HTTP with a Bearer token | `crates/mcp/src/tools.rs` (`CORE_TOOLS`, 35 `tool(...)` names, v0.53.0..HEAD schema diff); `crates/mcp/src/options.rs`; `crates/mcp/src/http.rs`; live `tools/list` 8 and `--all-tools` 35 | implemented |
| 5 | Six `assistant_*` tools drive the desktop Assistant and fail headless | `crates/mcp/src/tools.rs` ("Needs the desktop app: headless returns an error"); `docs/control-protocol.md` "The Assistant bridge" | implemented (desktop only) |
| 6 | Control channel: **104** documented methods (set identical to v0.53.0), 256-bit token in `control/PORT.token`, `control/current.port`, 16 connections, 16 MiB per line, 60 s / 3600 s | unique backticked dotted ids in the first column of the method tables in `docs/control-protocol.md` (before the `ui.prefs` settings table); `crates/control/src/auth.rs`; same page "Limits" | implemented |
| 7 | CLI has **28 verbs** (23 listed + 5 unlisted); this range adds only `--certify on|off` (kernel-cases) | `apps/solidcraft-cli/src/lib.rs` `COMMANDS` (`listed: true` × 23, `listed: false` × 5); flag diff of `apps/solidcraft-cli/src` against v0.53.0; `--help` | implemented |
| 8 | **Engineering checks** are read-only commands: `inspect.holes` (centre, axis, diameter, depth, through, thread, counterbore/countersink, source feature), `inspect.machinability` (3axis/3plus2/5axis setups, sharp corners, small radii, L/D, undercuts, thin walls, tool rationalisation), `inspect.tolerance_stack` (RSS or Monte Carlo), `inspect.sweep_clearance`, `inspect.free_occurrences`, `assembly.stability` (support polygon, margin, tip, study samples), `motion.load_case` (interface wrenches, bolt splitting) | `crates/engine/src/cmd/{holes,machinability,tolerance_stack,sweep_clearance,free_occurrences,assembly_stability,motion_load_case}.rs`; live `commands --id …` params; `docs/motion-load-case.md` | implemented |
| 9 | `solid.cam` generates a parametric multi-stage radial lift cam profile (dwell/linear/harmonic/cycloidal, roller offset, optional extruded body and coaxial bore, undercut check) — not CAM toolpaths | `crates/engine/src/cmd/cam.rs` module note and params; `ROADMAP.md` "There is no CAM in SolidCraft yet" | implemented |
| 10 | New modelling commands: `solid.vertex_chamfer` (plane through three points cuts a three-edge corner; 1..1 000 corners) and `sketch.blend_curve3d` (one G1 tangent curve between two 3D curve ends, kept as a four-point control-point spline) | `crates/engine/src/cmd/vertex_chamfer.rs`; `crates/engine/src/cmd/sketch_3d.rs`; live params | implemented |
| 11 | Certify Geometry is a saved design setting (default off): off samples blends/corner patches/offset sheets, on proves their bounds; unchecked faces are kept and proved on demand | `crates/engine/src/cmd/browser.rs` (`document.certify_geometry`); `crates/doc/src/document.rs` (`certify_geometry: false`); `crates/doc/src/format/v77/certify-geometry.rs` | implemented |
| 12 | `file.package` writes one self-contained design file from a linked graph (`keep_history: false` flattens to bodies; leftovers named in `not_included`) | `crates/engine/src/cmd/package_flatten.rs`; live `commands --id file.package` | implemented |
| 13 | Plugin screens: **15** `plugin.*` commands; WIT `craft:plugin@0.2.0` adds capability `screen@0.1` (world `screen-plugin`); `plugin.screen`/`plugin.screen_run` need the desktop app | live `commands plugin.` (15); `crates/craft-plugin/wit/plugin.wit`; `crates/craft-plugin/src/screen.rs`; `docs/plugins.md` "Live screens on a face" | implemented (experimental, desktop only) |
| 14 | Native design is a ZIP container with `container.json`, `document.json` (format **77**) and `blobs/<sha256>.<ext>`; drawing format **14**; format 77 folds **27** changes with none pending; a 0.53 Custom thread opens as a Custom-series thread | `crates/format/src/container.rs`; `crates/doc/src/format.rs` (`HAND_WRITTEN = 22`, `Family` bases design 22 / drawing 1); `crates/doc/src/format/v77/`; `crates/doc/src/format/v77/thread-series.rs`; `crates/doc/src/drawing/format/v14/`; `crates/io/src/formats.rs` (26 `id:` rows) | implemented |
| 15 | STEP Open/Insert can write each part and subassembly as its own linked `.sc` (`split_to_files`, `split_folder`, `overwrite`) | `crates/io/src/formats.rs` (`STEP_IMPORT`, `SPLIT_TO_FILES`); `crates/engine/src/cmd/file.rs` params for `file.insert_step` and `doc.open` | implemented |
| 16 | Drawings: **139** `drawing.*` ids, **94** without a planned marker; `drawing.check` and `drawing.export` (SVG/PNG/PDF/DXF) | live `commands` filtered by prefix; `crates/engine/src/cmd/drawing.rs`, `crates/engine/src/cmd/drawing_export.rs`; `crates/io/src/lib.rs` `DRAWING_EXT` | implemented (45 planned) |
| 17 | Signed provenance unchanged: COSE_Sign1/OpenPGP chain, `file.verify`, `file.gpg_keys`, `doc.open {verify}`, and `file.save {sign}` refused for scripts/agents | `crates/io/src/design/provenance.rs`; `crates/engine/src/cmd/file.rs` (refusal text "a script or agent cannot sign"); `docs/formats/cose-provenance.md` | implemented |
| 18 | Oracle **90/90** (69 analytic, 21 FreeCAD); README still says "75 of 76" | `docs/oracle.md` summary and per-case Source column; `tests/oracle/`; `README.md` "What works" | implemented (doc drift) |
| 19 | The control channel is off on a new install (port 27878) | `crates/ui-egui/src/prefs/fields/assistant.rs` (`agent_control: bool = false`, `agent_control_port: u16 = 27878`); tests `agent_control_is_off_unless_saved_on`, `Prefs::default()` | implemented |
| 20 | 7 in-repo agent skills, 6 embedded; `skill_reference` still defaults `file` | `skills/*/` (7 folders); `crates/mcp/src/skill_reference.rs` (6 `Skill` entries, `reference.md`/`SKILL.md` defaults) | implemented |

## 2. Counts, with the method used

| Surface | v0.54.1 (measured) | v0.53.0 | Method |
|---|---:|---:|---|
| Engine commands | **1 028** (45 planned) | 1 012 (45 planned) | `solidcraft-cli commands` parsed as JSON, length; `planned` field |
| Typed contracts | **961 both / 65 neither / 2 input only** | 945 / 65 / 2 | `solidcraft-cli commands --schemas`; both `input` and `output` non-null |
| Schema exemptions | **2** (`solid.hole`, `solid.loft`) | 2 | non-comment lines in `crates/engine/src/schema/unconverted.txt` |
| MCP tools | **35 total, 8 listed** | 35, 8 | `tool(...)` names in `crates/mcp/src/tools.rs`; live `tools/list` with/without `--all-tools` |
| CLI verbs | **28** (23 + 5) | 28 (23 + 5) | `COMMANDS` rows in `apps/solidcraft-cli/src/lib.rs`; `--help` |
| CLI flags (new) | **1** (`--certify`) | — | `--[a-z-]+` literals in `apps/solidcraft-cli/src`, diffed against v0.53.0 |
| Control methods | **104** | 104 | unique backticked dotted ids in the first column of the method tables in `docs/control-protocol.md` |
| Format-registry rows | **26** | 26 | `id:` entries inside `pub static FORMATS` in `crates/io/src/formats.rs` |
| Workspace crates | **45** (`+cadmpeg`, `+kernel-probe`) | 43 | `git ls-tree -d v0.53.0 crates/` vs `ls -d crates/*/` |
| Top-level docs pages | **166** (`+input-sources.md`, `+motion-load-case.md`) | 164 | `ls docs/*.md` |
| In-repo agent skills | **7** | 7 | `ls -d skills/*/` |
| Embedded skills | **6** | 6 | `Skill { name: … }` in `crates/mcp/src/skill_reference.rs` |
| Oracle cases | **90/90** (69 analytic / 21 FreeCAD) | 90/90 | `docs/oracle.md` summary line and per-case Source column |
| Design format | **77** (drawing **14**) | 76 (13) | `crates/doc/src/format.rs` + `v77/` (27 files); `crates/doc/src/drawing/format/v14/` |
| Plugin commands | **15** | 12 | live `commands plugin.` |
| `docs/features.md` rows | **1 004 of 1 028 ids** (24 missing: 8 older + all 16 new) | 1 002 of 1 012 | registry ids minus a `` `id` `` scan of the page |
| Control port | **27878**, next free to 27893 | same | `docs/control-protocol.md` "What listens"; `crates/ui-egui/src/prefs.rs` test |

No count from the previous skill was found wrong at v0.53.0; the corrections below are additions
this round (drift that grew, and a delta method that needs the const-registered ids).

## 3. Drift between docs and code (code wins)

| Doc statement | Code / measured truth |
|---|---|
| `README.md`, `docs/capabilities.md`: "75 of 76" reference parts | `docs/oracle.md`: 90/90 (69 analytic, 21 FreeCAD); the same page still notes case 95's centre-of-mass reference needs a replay |
| `ROADMAP.md`: drawings "not in the app yet"; CAM "There is no CAM in SolidCraft yet" | Drawings: 139 `drawing.*` ids, 94 without a planned marker, a workspace, `drawing.check`, `drawing.export` (SVG/PNG/PDF/DXF). CAM: the roadmap is right — `solid.cam` is a cam-profile part feature, no toolpaths |
| `docs/control-protocol.md` launch table: "Let AI agents connect" on "(the default)" | `crates/ui-egui/src/prefs/fields/assistant.rs` `agent_control: bool = false`; test `agent_control_is_off_unless_saved_on`; no migration turns it on |
| `docs/features.md` lists every command (generated by `cargo xtask features`) | 1 004 of 1 028 ids; the 8 older omissions plus all 16 new ids |
| `skills/README.md`: `solidcraft-reporting` "not embedded" | `crates/mcp/src/skill_reference.rs` embeds reporting (and not `solidcraft-plugins`) |
| `docs/drawing-sketch-fills.md`: `drawing.export` "currently writes SVG" | `drawing.export` takes `format: svg`, `png`, `pdf` or `dxf` (`crates/engine/src/cmd/drawing_export.rs`) |
| `docs/roadmap-detail.md` "Known limitations": mass properties from fine tessellation | `crates/kernel/src/measure.rs` uses SMLib mass properties for B-rep bodies (`measured_by: "smlib"`) |
| `docs/design/scripting.md` describes a Rhai runtime | the note says "nothing in it is built yet"; no crate depends on `crates/script` |

## 4. Re-measured, carried forward, unverified

**Re-measured at v0.54.1:** command ids (1 028) and planned ids (45), the 16-id delta against
v0.53.0, typed-contract coverage (961/65/2), MCP tool names (35) and the default listing (8),
control methods (104), CLI verbs (28) and the flag delta (`--certify`), format rows (26), crates
(45), top-level docs pages (166), in-repo and embedded skills (7 / 6), design format (77, from the
base + folded folders and the 27 change files), drawing format (14), oracle summary (90/90), the
control-channel default (off, port 27878), the schema exemption list (2), plugin command count (15)
and the WIT `screen@0.1` capability.

**Carried forward from earlier audits after re-resolution:** the design-container layout
(`container.json` + `document.json` + `blobs/`), the provenance envelope and its limits, the MCP
file-scope rules, the control token and limits, the sketch `created:` contract, the KiCad import
options, the plugin sandbox (no WASI, no network, one call one undo step) and the
licensing/clean-room statements. Each was checked against this tree; none contradicted v0.54.1.

- GUI appearance, dialogs and menu labels were not exercised; claims about them come from
  `README.md`, `docs/control-protocol.md`, `docs/agent-chat.md`, `docs/plugins.md`,
  `docs/forms.md`, `docs/input-sources.md` and the registry's toolbar placement.
- **Signing was verified only from the refusing side.** No signed design was produced:
  `file.save {sign: true}` is refused for scripts and agents, and the app's Save was not run.
  The verification statuses are read from `crates/io/src/design/provenance.rs` and
  `docs/formats/cose-provenance.md`.
- **KiCad import was not exercised**: this tree carries no `.kicad_pcb` fixture. The behaviour is
  read from `crates/io/src/kicad_in.rs` and `docs/kicad-import.md`.
- **No part was built beyond the CLI probes.** Geometric capability lists (fillet/chamfer/boolean
  extents, Forms behaviour, weld symbols, sheet-metal options, the new checks' numeric verdicts) are
  the project's own docs, the registry's command contracts and `docs/roadmap-detail.md`. The new
  engineering commands were read from their params/reply schemas, not run on a real part.
- **No plugin package was installed or run**, and no live screen was started; the screen section
  rests on the WIT contract, the engine modules and `docs/plugins.md`.
- **The exchange snapshot was not generated** this round; the contract is unchanged from v0.53.0
  (`crates/exchange/src/lib.rs`, `docs/formats/exchange-snapshot.md`).
- The browser build (`apps/solidcraft-web`, `docs/browser-api.md`) was read at doc level: same
  engine, no plugin execution.

## 5. Read-only verification commands (exact recipes)

```sh
# from the pinned v0.54.1 checkout; CLI from the installed bundle
git rev-parse HEAD                                    # c8cf30aafdb524964e11f46a48bc2ccd4009da0f
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" --version   # solidcraft-cli 0.54.1

# headline counts
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands | jq length          # 1028
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands \
  | jq '[.[] | select(.planned)] | length'                                                # 45
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands --schemas \
  | jq '[.[] | select(.input != null and .output != null)] | length'                      # 961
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

# the 16-id delta: every live id that is not a quoted literal in the old tree
for id in $(jq -r '.[].id' <( "/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands )); do
  git grep -q -F "\"$id\"" v0.53.0 -- crates/engine/src || echo "$id"
done                                                                                      # 16 lines

# zero-removal cross-check: v0.53.0's 1 002 page rows + its 10 known misses = 1 012 ids,
# every one of them in the live 1 028-id list; live minus old = the same 16 ids
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands > live.json
git show v0.53.0:docs/features.md > features-0.53.md
python3 - <<'PY'
import json, re
live = {c["id"] for c in json.load(open("live.json"))}
old = set(re.findall(r'^\| .*?\| `([a-z0-9_.]+)` \|', open("features-0.53.md").read(), re.M))
old |= {"assembly.propagate", "file.locks", "inspect.where_used", "component.link_mode",
        "occurrence.enable", "inspect.fastener_rationalize", "sketch.constraint.pierce",
        "browser.show_hidden_at", "ui.appBarCustomize", "ui.appBarReset"}
print(len(old), len(old - live), len(live - old))   # 1012 0 16
PY

# static counts
perl -0777 -ne 'while (/\btool\(\s*\n?\s*"([a-z_0-9]+)"/g) { print "$1\n" }' \
  crates/mcp/src/tools.rs | sort -u | wc -l                                              # 35
grep -c 'listed: true'  apps/solidcraft-cli/src/lib.rs                                   # 23
grep -c 'listed: false' apps/solidcraft-cli/src/lib.rs                                   # 5
grep -cE '^\s+id: "' crates/io/src/formats.rs                                            # 26
ls -d crates/*/ | wc -l                                                                  # 45
ls docs/*.md | wc -l                                                                     # 166
ls -d skills/*/ | wc -l                                                                  # 7
grep -c 'Skill {' crates/mcp/src/skill_reference.rs                                      # 7 (struct + 6 skills)
grep -vc '^#' crates/engine/src/schema/unconverted.txt                                   # 2
ls crates/doc/src/format/v77/ | wc -l                                                    # 27
grep -c 'planned!' crates/engine/src/cmd/drawing_ui.rs                                   # 45
grep -c '| analytic |' docs/oracle.md                                                    # 69
grep -c '| freecad' docs/oracle.md                                                       # 21

# format numbers: base + folded folders
# designs: 22 + (v23..v77 = 55) = 77 ; drawings: 1 + (v2..v14 = 13) = 14
ls -d crates/doc/src/format/v*/ | wc -l                                                  # 55
ls -d crates/doc/src/drawing/format/v*/ | wc -l                                          # 13
```

The design-format number is also readable from the source that assembles the lists: `HAND_WRITTEN:
u32 = 22` and `Family { folder: "src/format", base: 22 }` in `crates/doc/src/format.rs` /
`crates/doc/build.rs`, with one folder per folded format. No probe save was needed this round; the
installer's MCP `version` tool already reports the tag's commit, so the bundle is this source.

## 6. CLI availability (measured 2026-12-03)

- Release asset: `solidcraft-cli-0.54.1-macos-universal.zip`, 214 853 411 bytes (204.9 MB),
  `https://github.com/tangency-labs/solidcraft/releases/download/v0.54.1/`.
- `SHA256SUMS.txt` line:
  `447eb6fd9fd2a4df44682a64aee8d5ec7191cc817c38e9c2d150d04ace2142c4  solidcraft-cli-0.54.1-macos-universal.zip`
  (the DMG has its own line, `913d96d0c3de2d4ad7b6994c4c7c7c41fb2eea3209c9a464c8bf20ef5ae450d5`;
  do not confuse the two).
- Wheel: `solidcraft-0.54.1-py3-none-any.whl`, 550 641 bytes, SHA-256
  `a5fd59382f6609c989549b3d135c5e62bfed4b9948e33df45fbf01308cd1f90d`; one pure-Python wheel for
  every platform that fetches the matching CLI on first run, so `uvx solidcraft mcp` works.
- Bundle `find`: `/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli` exists (the bundle's
  `Contents/MacOS` holds `SolidCraft` and `solidcraft-cli`) and prints `solidcraft-cli 0.54.1`, so a
  launcher install can use the bundle copy directly. The zip's top folder is
  `solidcraft-cli-0.54.1-macos-universal/` with `solidcraft-cli` inside it
  (`packaging/macos/package.sh`).
