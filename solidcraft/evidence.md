# SolidCraft — evidence ledger (tag v0.53.0)

Audit basis: the source is tag **`v0.53.0`**, commit **`3e72c48cab23928618506027d7832d0477d56b56`**
("Merge main into release for 0.53.0", 2026-11-30), inspected **2026-12-03**. `git rev-parse HEAD`
in the pinned read-only checkout returns it and `git describe --tags` returns `v0.53.0`. The
installed bundle matches: `CFBundleShortVersionString` 0.53.0, `CFBundleIdentifier`
`io.tangencylabs.solidcraft`, notarized Developer ID (`spctl`: "accepted, source=Notarized Developer
ID"); its binaries print `solidcraft 0.53.0` and `solidcraft-cli 0.53.0`, and the MCP `version`
tool reports `commit 3e72c48cab23928618506027d7832d0477d56b56`. The GUI was never
launched. Every live count below came from the bundle's own `solidcraft-cli` (`commands`,
`commands --schemas`, `--help`, `mcp --headless` over stdio) plus one saved probe design. The
previous round audited v0.51.2 (`23e6bdd82ca01af9eef4c38c78473ea1e7b0b1d2`).

## Round 2026-12-03 (refresh, v0.51.2 -> v0.53.0)

- Re-pinned to **v0.53.0** = `3e72c48cab23928618506027d7832d0477d56b56`; installed bundle 0.53.0
  (binaries print `solidcraft 0.53.0` / `solidcraft-cli 0.53.0`).
- `git diff --shortstat v0.51.2..HEAD`: **3 521 files, +514 239 / −57 525**. The range is one
  squashed release merge, so the tree diff (not `git log`) is the delta.
- Live registry: `commands` = **1012** ids (952 at v0.51.2), **45** with a `planned` field.
  Static extraction of `CommandSpec::new("…")` gives 849 ids at HEAD vs 789 at v0.51.2 — the same
  +60 delta, none removed, which cross-checks the live counts (the absolute static number is lower
  because macro-generated commands are not `CommandSpec::new` literals).
- Live MCP: `tools/list` = **8** tools by default; `tools/list` with `--all-tools` = **35**.
  `initialize` reports `serverInfo {name: "solidcraft", version: "0.53.0"}` and negotiates
  `2025-06-18`.
- Live schema sweep: `commands --schemas` = **945 with both** schemas, **65 with neither**, 2 with
  input only. `crates/engine/src/schema/unconverted.txt` lists **2** ids (`solid.hole`, `solid.loft`).
- Live save probe: `exec solid.box '{"length":40,"width":30,"height":20}' --save box.sc`, then
  `unzip -p box.sc document.json` → `"format": "solidcraft/76"`, no `format_pending`.
  `commands surface.fillet` shows no `planned` field.
- Release manifest: `solidcraft-cli-0.53.0-macos-universal.zip` is 210 749 555 bytes (201.0 MB),
  SHA-256 `8d3fa145a293f96ba8fd6a7220b97d41a1924cb4bea50bf5465f94409a67ab5d`; the wheel
  `solidcraft-0.53.0-py3-none-any.whl` is 520 375 bytes, SHA-256
  `26a645032db6b6854ffc905a399a6ee54137472f384970cb0009eb0f14c013cb`. The archive was not
  downloaded this round; the counts above are from the installed bundle, whose version and commit
  match the tag.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **1012** engine commands, **45** marked planned (14 `.planned` placeholders shadowing a real id, so 31 unimplemented), all in drawings | live `commands` (1012 ids, `planned` field on 45); `crates/engine/src/cmd/mod.rs` `gather_command_specs`; `crates/engine/src/cmd/drawing_ui.rs` (`planned!` × 45) | implemented |
| 2 | `surface.fillet` is implemented, not planned: a rolling-ball blend between two surface bodies or a surface and a solid face, `trim: both\|first\|none` | `crates/engine/src/cmd/surface.rs` (`CommandSpec::new("surface.fillet", …, surface_fillet)`, no `planned`); live `commands surface.fillet` has no `planned` field | implemented |
| 3 | **945 of 1012** commands carry both typed input and output JSON Schemas; 65 neither, 2 input only | live `commands --schemas`, counting non-null `input`/`output`; `crates/engine/src/schema/unconverted.txt` (2 ids); coverage test warns only (`SCHEMA_RULE_STRICT: bool = false`, `crates/engine/src/schema/coverage_tests.rs`) | implemented (partial coverage) |
| 4 | MCP has **35 tools** and lists **8 core** ones by default; the rest answer by name; `--all-tools` lists all | `crates/mcp/src/tools.rs` (`CORE_TOOLS`, 35 `tool(...)` names); `crates/mcp/src/options.rs` (`ALL_TOOLS_FLAG`, `core_tools`); live `tools/list` 8 and `--all-tools` 35 | implemented |
| 5 | MCP over loopback Streamable HTTP: `--http`, Bearer token from file/env/OS entropy, `--http-info-file` writes `{url, token, pid}` | `crates/mcp/src/http.rs`; `crates/mcp-server/src/http.rs`; `apps/solidcraft-cli/src/lib.rs` `USAGE_MCP` | implemented |
| 6 | Six `assistant_*` tools drive the desktop Assistant and fail headless | `crates/mcp/src/tools.rs` (`assistant_list` … "Needs the desktop app: headless returns an error"); `docs/control-protocol.md` "The Assistant bridge" | implemented (desktop only) |
| 7 | Control channel: **104** documented methods, 256-bit token in `control/PORT.token`, `control/current.port`, 16 connections, 16 MiB per line, 60 s / 3600 s | unique backticked dotted ids in the first column of the method tables in `docs/control-protocol.md` (before the `ui.prefs` settings table); `crates/control/src/auth.rs`; same page "Limits" | implemented |
| 8 | The 16 MiB request-line cap is enforced for newline-terminated lines too (a line over the cap is refused, not buffered) | `crates/control/src/server.rs` `read_line` + test `newline_terminated_lines_obey_the_cap` | implemented |
| 9 | CLI has **28 verbs** (23 listed + 5 unlisted) and a new `export-snapshot` verb | `apps/solidcraft-cli/src/lib.rs` `COMMANDS` (`listed: true` × 23, `listed: false` × 5); `--help` lists the 23 | implemented |
| 10 | New CLI flags this range: `--all-tools`, `--http`, `--http-token-file`, `--http-info-file`, `--tolerance`, `--relative-tolerance`, `--suppress`, `--edits`, `--record`, `--chord` (and `--compact`/`--structured` predate it) | `--[a-z-]+` literals in `apps/solidcraft-cli/src/*.rs`, diffed against the same extraction at v0.51.2 | implemented |
| 11 | **Exchange snapshot**: `export-snapshot` writes parameters, materials, a welded mesh per body with named typed faces/edges/corners, and the timeline; `--param`, `--tolerance`, `--body`, `--suppress`, `--edits`, `--record`; deterministic bytes | `crates/exchange/src/lib.rs`; `apps/solidcraft-cli/src/lib.rs` `USAGE_EXPORT_SNAPSHOT`; `docs/formats/exchange-snapshot.md` (schema 1) | implemented |
| 12 | A Rhai scripting runtime is planned, not built (`crates/script` exists, nothing depends on it) | `docs/design/scripting.md` ("nothing in it is built yet"); `crates/script/Cargo.toml` (`name = "craft-script"`); no other `Cargo.toml` depends on it | not implemented (roadmap) |
| 13 | Forms (SubD) is a real 36-command workbench (quad cage, Catmull–Clark, fit CAD patches) and is experimental | live `commands` (`form.*` × 36); `crates/engine/src/cmd/forms_prototype.rs`; `docs/forms.md` ("This implementation is experimental") | implemented (experimental) |
| 14 | `weld.create` covers 9 weld types with process/position/quality/NDT/symbol fields and pass layout | `crates/engine/src/cmd/weld.rs` `params` (`weld_type: fillet\|butt\|edge\|plug\|spot\|seam\|stud\|surfacing\|tack`) | implemented |
| 15 | `solid.tab_slot` joins two plates with tabs and matching slots; sheet-metal plates wait for the sheet-metal route | `crates/engine/src/cmd/tab_slot.rs` (`CommandSpec::new("solid.tab_slot", …)`; params say a sheet-metal pair reports `sheet_route_not_built`) | implemented |
| 16 | Linked assemblies: `component.link_mode` (linked subassembly, rigid/flexible occurrences), `component.break_link` brings the linked history in, `occurrence.enable` disables a placement without removing it from mass/BOM/joints | `crates/engine/src/cmd/component_link.rs`, `crates/engine/src/cmd/component_link_tree.rs`, `crates/engine/src/cmd/browser.rs` (`occurrence.enable`); live command params; `crates/doc/src/format/v76/{link-component-tree,flexible-subassembly-occurrences,disabled-placements}.rs` | implemented |
| 17 | STEP Open/Insert can write each part and subassembly as its own linked `.sc` (`split_to_files`, `split_folder`, `overwrite`) | `crates/io/src/formats.rs` (`STEP_IMPORT`, `SPLIT_TO_FILES`); `crates/engine/src/cmd/file.rs` params for `file.insert_step` and `doc.open` | implemented |
| 18 | Where Used / Propagate Changes / design file locks / fastener rationalization exist as commands | `crates/engine/src/cmd/where_used.rs`, `crates/engine/src/cmd/file_locks.rs`, live `inspect.where_used`, `assembly.propagate`, `file.locks`, `inspect.fastener_rationalize` params | implemented |
| 19 | Drawings: **139** `drawing.*` ids, **94** implemented; `drawing.check` and `drawing.export` (SVG/PNG/PDF/DXF); templates `.scdwg` | live `commands` filtered by prefix; `crates/engine/src/cmd/drawing.rs`, `crates/engine/src/cmd/drawing_export.rs`; `drawing.export` params; `crates/io/src/lib.rs` `DRAWING_EXT` | implemented (45 planned) |
| 20 | Plugins: **12** `plugin.*` commands, WIT `craft:plugin@0.2.0` with `commands@0.2`, `formats@0.2` (importer/exporter slots), `evaluate@0.2`, `storage@0.1`, `user-storage@0.1`, `design@0.1`, `ui@0.1`, `forms@0.1`, `dialog@0.1`; no browser execution | live `commands plugin.` (12); `crates/craft-plugin/wit/plugin.wit` header; `docs/plugins.md` ("the browser Plugins page remains desktop-only") and `apps/solidcraft-web/Cargo.toml` (no `craft-plugin` dependency); `crates/craft-plugin/src/ui_controls.rs` | implemented (experimental) |
| 21 | Native design is a ZIP container with `container.json`, `document.json` (format **76**) and `blobs/<sha256>.<ext>`; drawing format **13**; 26 format rows | live save probe (`"format": "solidcraft/76"`, no `format_pending`); `crates/format/src/container.rs`; `crates/doc/src/format.rs` (`HAND_WRITTEN = 22`, 54 folded `v23..v76`); `crates/doc/src/drawing/format/v13/`; `crates/io/src/formats.rs` (26 `id:`) | implemented |
| 22 | Signed provenance is unchanged: COSE_Sign1/OpenPGP chain, `file.verify`, `file.gpg_keys`, `doc.open {verify}`, and `file.save {sign}` refused for scripts/agents | `crates/io/src/design/provenance.rs`; `crates/engine/src/cmd/file.rs` (refusal text "a script or agent cannot sign"); `docs/formats/cose-provenance.md` | implemented |
| 23 | Oracle **90/90** (69 analytic, 21 FreeCAD); README still says "75 of 76" | `docs/oracle.md` summary line and per-case Source column; `tests/oracle/` case folders; `README.md` "What works" | implemented (doc drift) |
| 24 | 7 in-repo agent skills, 6 embedded; `skill_reference` takes `skill` (as at v0.51.2) | `skills/*/` (7 folders, including the new `solidcraft-plugins`); `crates/mcp/src/skill_reference.rs` (`SKILLS` × 6, same six as v0.51.2); `crates/mcp/src/tools.rs` (`skill_reference` schema requires `skill`) | implemented |

## 2. Counts, with the method used

| Surface | v0.53.0 (measured) | v0.51.2 | Method |
|---|---:|---:|---|
| Engine commands | **1012** (45 planned) | 952 (46 planned) | `solidcraft-cli commands` parsed as JSON, length; `planned` field |
| Typed contracts | **945 both / 65 neither / 2 input only** | 882 / 950, 68 neither | `solidcraft-cli commands --schemas`; both `input` and `output` non-null |
| Schema exemptions | **2** (`solid.hole`, `solid.loft`) | 2 (the previous skill said 6 — stale) | non-comment lines in `crates/engine/src/schema/unconverted.txt` |
| MCP tools | **35 total, 8 listed** | 27, all listed | first string of each `tool(...)` in `crates/mcp/src/tools.rs`; live `tools/list` |
| CLI verbs | **28** (23 listed + 5 unlisted) | 27 (22 + 5) | `COMMANDS` rows in `apps/solidcraft-cli/src/lib.rs`; `--help` |
| Control methods | **104** | 96 reported (98 by the same recipe) | unique backticked dotted ids in the first column of the method tables in `docs/control-protocol.md` |
| Format-registry rows | **26** | 26 | `id:` entries inside `pub static FORMATS` in `crates/io/src/formats.rs` |
| Workspace crates | **43** | 39 | `ls -d crates/*/` (each has `Cargo.toml`) |
| docs pages | **164** | 161 | `ls docs/*.md` |
| In-repo agent skills | **7** | 6 | `ls -d skills/*/` |
| Embedded skills | **6** | 6 | `Skill { name: … }` in `crates/mcp/src/skill_reference.rs` |
| Oracle cases | **90/90** (69 analytic / 21 FreeCAD) | 90/90 | summary line and per-case Source column in `docs/oracle.md` |
| Design format | **76** (drawing **13**) | 74 (11) | live save probe; `crates/doc/src/format/v76/`, `crates/doc/src/drawing/format/v13/` |
| Control port | **27878**, next free to 27893 | same | `docs/control-protocol.md` "What listens"; `crates/ui-egui/src/prefs.rs` test |
| `docs/features.md` rows | **1002 of 1012 ids** | not measured | registry ids minus the ids a `\| \`id\` \|` scan of the page finds |

Corrections to the previous skill, with the reason:

- **Planned commands were never "one".** At v0.51.2 the tree already held 46 `planned!` entries
  (45 drawing + `surface.fillet`); the previous skill counted only `crates/engine/src/cmd/surface.rs`.
  At HEAD it is 45 (drawing only), and `surface.fillet` is implemented.
- **Control methods were 98, not 96**, at v0.51.2 by the same extraction used here (the previous
  count treated multi-id rows such as `panel.focus.next`, `panel.focus.previous` and
  `panel.sash.*` as one id). HEAD adds exactly the 6 `assistant.*` methods.
- **MCP "27 tools" was a total, not the listing.** From 0.53.0 `tools/list` returns 8 core tools;
  35 exist. Both numbers are stated in the skill.
- **`view.pick` is a registry command**, and was already at v0.51.2
  (`crates/engine/src/cmd/view_pick.rs` `CommandSpec::new("view.pick", …)`); the previous skill's
  "not a registry command" was stale. Headless it answers `rays`; connected to the app it also
  answers `pixels`.
- **`unconverted.txt` never held 6 ids at v0.51.2**: `git show v0.51.2:crates/engine/src/schema/unconverted.txt`
  has the same 2 (`solid.hole`, `solid.loft`); the previous skill's "6" was stale.
- **Plugins were never "four commands"** at v0.51.2: 11 `plugin.*` ids existed; HEAD adds
  `plugin.precompile` (12). The WIT package was already `craft:plugin@0.2.0` (not `0.1.0`).
- **Drawings were not "groundwork only"** at v0.51.2: the `drawing.*` namespace and `drawing.check`
  already existed; HEAD has 139 ids, 94 implemented.

## 3. Drift between docs and code (code wins)

| Doc statement | Code / measured truth |
|---|---|
| `README.md`, `docs/capabilities.md`: "75 of 76" reference parts | `docs/oracle.md`: 90/90 (69 analytic, 21 FreeCAD); the same page still notes case 95's centre-of-mass reference needs a replay |
| `ROADMAP.md`: drawings "not in the app yet … lands when the `drawings` branch merges" | 139 `drawing.*` ids, 94 implemented, a drawing workspace, `drawing.check`, `drawing.export` (SVG/PNG/PDF/DXF) |
| `docs/control-protocol.md` launch table: "Let AI agents connect" on "(the default)", and "Old preference files … load with it on" | `crates/ui-egui/src/prefs/fields/assistant.rs` `agent_control: bool = false`; test `agent_control_is_off_unless_saved_on`; no migration turns it on |
| `docs/features.md` lists every command (generated by `cargo xtask features`) | 1002 of 1012 ids; missing `assembly.propagate`, `file.locks`, `inspect.where_used`, `component.link_mode`, `occurrence.enable`, `inspect.fastener_rationalize`, `sketch.constraint.pierce`, `browser.show_hidden_at`, `ui.appBarCustomize`, `ui.appBarReset` |
| `skills/README.md`: `solidcraft-reporting` "is checked against the same tools but not embedded" | `crates/mcp/src/skill_reference.rs` embeds reporting (and not `solidcraft-plugins`) |
| `docs/drawing-sketch-fills.md`: `drawing.export` "currently writes SVG" | `drawing.export` takes `format: svg` (default), `png`, `pdf` or `dxf` (`crates/engine/src/cmd/drawing_export.rs`) |
| `docs/roadmap-detail.md` "Known limitations": mass properties come from fine tessellation | `crates/kernel/src/measure.rs` uses SMLib mass properties for B-rep bodies (`measured_by: "smlib"`); the live box probe replies `measured_by: "smlib"` |
| `docs/design/scripting.md` describes a Rhai runtime | the note says "nothing in it is built yet"; no crate depends on `crates/script` |
| `docs/design/plugin-ui.md` describes a kit-generated panel vocabulary | the note is a plan; `crates/craft-plugin/src/ui_controls.rs` is the first wiring — treat plugin panels as experimental |

## 4. Re-measured, carried forward, unverified

**Re-measured at v0.53.0:** command ids (1012) and planned ids (45), typed-contract coverage
(945/1012), MCP tool names (35) and the default listing (8), control methods (104), CLI verbs
(28) and the new flags, format rows (26), crates (43), docs pages (164), in-repo and embedded
skills (7 / 6), design format (76, by saving a probe and reading `document.json`), drawing format
(13, by the `drawing/format/v13` folder), oracle summary (90/90), the control-channel default
(off, port 27878), `agent_off_thread` (true), and the schema exemption list (2).

**Carried forward from earlier audits after re-resolution:** the design-container layout
(`container.json` + `document.json` + `blobs/`), the provenance envelope and its limits, the MCP
file-scope rules, the control token and limits, the sketch `created:` contract, the KiCad import
options, the plugin sandbox (no WASI, no network, one call one undo step) and the
licensing/clean-room statements. Each was checked against this tree; none contradicted v0.53.0.

- GUI appearance, dialogs and menu labels were not exercised; claims about them come from
  `README.md`, `docs/control-protocol.md`, `docs/agent-chat.md`, `docs/plugins.md`,
  `docs/forms.md`, `docs/drawing-workspace-ui.md` and the registry's toolbar placement.
- **Signing was verified only from the refusing side.** No signed design was produced:
  `file.save {sign: true}` is refused for scripts and agents, and the app's Save was not run.
  The verification statuses are read from `crates/io/src/design/provenance.rs` and
  `docs/formats/cose-provenance.md`; only the `unsigned` path was exercised in an earlier round.
- **KiCad import was not exercised**: this tree carries no `.kicad_pcb` fixture. The behaviour is
  read from `crates/io/src/kicad_in.rs` and `docs/kicad-import.md`.
- **No part was built beyond a box probe.** Geometric capability lists (fillet/chamfer/boolean
  extents, Forms behaviour, weld symbols, sheet-metal options) are the project's own docs, the
  registry's command contracts and `docs/roadmap-detail.md`.
- **No plugin package was installed or run**, and no `form.*` command was executed; those sections
  rest on the WIT contract, the engine modules and `docs/plugins.md` / `docs/forms.md`.
- **The exchange snapshot was not generated**; the contract is read from
  `crates/exchange/src/lib.rs`, the CLI usage text and `docs/formats/exchange-snapshot.md`.
- The browser build (`apps/solidcraft-web`, `docs/browser-api.md`) was read at doc level: same
  engine, no plugin execution.

## 5. Read-only verification commands (exact recipes)

```sh
# from the pinned v0.53.0 checkout; CLI from the installed bundle
git rev-parse HEAD                                    # 3e72c48cab23928618506027d7832d0477d56b56
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" --version   # solidcraft-cli 0.53.0

# headline counts
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands | jq length          # 1012
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands \
  | jq '[.[] | select(.planned)] | length'                                                # 45
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands --schemas \
  | jq '[.[] | select(.input != null and .output != null)] | length'                      # 945
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands --schemas \
  | jq '[.[] | select(.input == null and .output == null)] | length'                      # 65

# MCP: 8 by default, 35 with --all-tools (one initialize, then tools/list)
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"p","version":"0"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
| "/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" mcp --headless \
| jq -r 'select(.id==2) | .result.tools | length'                                         # 8
# add --all-tools to the mcp call for 35

# static counts
perl -0777 -ne 'while (/\btool\(\s*\n?\s*"([a-z_0-9]+)"/g) { print "$1\n" }' \
  crates/mcp/src/tools.rs | sort -u | wc -l                                              # 35
grep -c 'listed: true'  apps/solidcraft-cli/src/lib.rs                                   # 23
grep -c 'listed: false' apps/solidcraft-cli/src/lib.rs                                   # 5
grep -cE '^\s+id: "' crates/io/src/formats.rs                                            # 26
ls -d crates/*/ | wc -l                                                                  # 43
ls docs/*.md | wc -l                                                                     # 164
ls -d skills/*/ | wc -l                                                                  # 7
grep -c 'Skill {' crates/mcp/src/skill_reference.rs                                      # 7 (struct + 6 skills)
grep -vc '^#' crates/engine/src/schema/unconverted.txt                                   # 2
grep -c '| analytic |' docs/oracle.md                                                    # 69
grep -c '| freecad' docs/oracle.md                                                       # 21

# registry delta against the old tag (no checkout needed)
grep -rhoE 'CommandSpec::new\("[a-z0-9_.]+"' crates/engine/src | sed 's/.*("//;s/"//' | sort -u > new.ids
git grep -hoE 'CommandSpec::new\("[a-z0-9_.]+"' v0.51.2 -- crates/engine/src \
  | sed 's/.*("//;s/"//' | sort -u > old.ids
comm -13 old.ids new.ids | wc -l                                                         # 60 added
comm -23 old.ids new.ids | wc -l                                                         # 0 removed
```

Probes (a scratch folder; nothing written into the checkout, no GUI):

```sh
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" \
  exec solid.box '{"length":40,"width":30,"height":20}' --save box.sc
unzip -p box.sc document.json | jq -r '.format'          # solidcraft/76
unzip -p box.sc document.json | jq -r '.format_pending'  # null (no pending changes)
"/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli" commands surface.fillet \
  | jq '[.[] | {id, planned}]'                           # [{"id":"surface.fillet","planned":null}]
```

## 6. CLI availability (measured 2026-12-03)

- Release asset: `solidcraft-cli-0.53.0-macos-universal.zip`, 210 749 555 bytes (201.0 MB),
  `https://github.com/tangency-labs/solidcraft/releases/download/v0.53.0/`.
- `SHA256SUMS.txt` line:
  `8d3fa145a293f96ba8fd6a7220b97d41a1924cb4bea50bf5465f94409a67ab5d  solidcraft-cli-0.53.0-macos-universal.zip`
  (the DMG has its own line, `f00be7dec2ece4381f319177c9574fba7bed1ccefa5d876ba63d26f689dbedaa`;
  do not confuse the two).
- Wheel: `solidcraft-0.53.0-py3-none-any.whl`, 520 375 bytes,
  `26a645032db6b6854ffc905a399a6ee54137472f384970cb0009eb0f14c013cb`; one pure-Python wheel for
  every platform that fetches the matching CLI on first run, so `uvx solidcraft mcp` works.
- Bundle `find`: `/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli` exists (the bundle's
  `Contents/MacOS` holds `SolidCraft` and `solidcraft-cli`) and prints `solidcraft-cli 0.53.0`, so a
  launcher install can use the bundle copy directly. The zip's top folder is
  `solidcraft-cli-0.53.0-macos-universal/` with `solidcraft-cli` inside it
  (`packaging/macos/package.sh`).
