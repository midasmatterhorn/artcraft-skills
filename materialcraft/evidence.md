# MaterialCraft — evidence map (v0.5.0, re-pinned audit)

**AGENTS-IMPACT: control/auth changed. (1) The CLI now ships inside the app bundle and plain `materialcraft-cli mcp` drives the OPEN WINDOW with no port/token in the client config — the window publishes `agent-connection.json` in its settings folder and the CLI re-reads it per call; agents are gated by Preferences ▸ AI Agents ▸ Let AI agents use this window (or the Launcher's AI-MCP switch) and confined to per-user agent folders (default `Documents/ArtCraft/Agents/MaterialCraft`), named by the new `agent_folders` MCP tool / `agent.folders` control method. (2) `--bridge <port>` is deprecated. (3) The desktop control channel is now the framework transport: it accepts only a 64-hex token (was 16–1024 printable ASCII), supports the `auth.challenge` → `auth` proof handshake (token never sent), refuses token files that are symlinks, non-regular, foreign-owned or group/other readable, caps a request line at 1 MiB (headless `serve` transport: 8 MiB), serves 16 connections, closes idle connections at 30 s and times out an unanswered request at 60 s. (4) Agents in the window are refused host paths in `command.run`, File ▸ Save/Save all/Send to TextureCraft through `ui_menu_invoke`, and `ui.set` of `recent`/`export`/`exportDraft`; reads are capped at 2 GiB. Re-check the repo AGENTS.md claims against these.**

Audit basis: tag `v0.5.0` (published 2026-12-07), commit
`c913d46dd0d04061be13b885212dc366e6a89123`, inspected 2026-12-10. `git rev-parse HEAD` confirms. Supersedes the v0.4.1 map
(`65f7bfd3e5f40d695d03162285879f0f8079ff6c`, 2026-11-12). Every count below names how it was
measured in this checkout and, where a CLI exists, is cross-checked against the installed bundled
`materialcraft-cli 0.5.0 (c913d46 2026-12-07)`.

**Round 2026-12-10.** Delta from `git diff --shortstat v0.4.1 HEAD`: **1 390 files, +106 237 /
−18 037**; the compare API reports 1 113 commits and caps its file list at 300, so the shortstat is
the real size. The release-notes body is the cumulative changelog since v0.1.2, not a v0.4.1→v0.5.0
diff; the summary below comes from the compare commit list plus the new tag's code.

## Live probe (START and END)

- START (before any work, 2026-12-10): `/Applications/MaterialCraft.app` Info.plist `0.5.0`;
  binary prints `MaterialCraft 0.5.0 (c913d46 2026-12-07)`; no `materialcraft-cli` on `PATH`;
  bundle copy exists at `/Applications/MaterialCraft.app/Contents/MacOS/materialcraft-cli` and
  prints `materialcraft-cli 0.5.0 (c913d46 2026-12-07)`.
- END (after writing deliverables, same day): identical readings — the launcher did not install a
  new version mid-round. Counts are based on tag `v0.5.0`; there is no live delta.
- Bundle: `CFBundleShortVersionString 0.5.0`, `CFBundleVersion 0.5.0`,
  `CFBundleIdentifier ai.storyteller.materialcraft`; `codesign` Developer ID (Learning Machines
  LLC, `DJ6XS33FX8`), `spctl` "accepted / Notarized Developer ID"; the bundled CLI is
  `ai.storyteller.materialcraft-cli`, Mach-O universal. Only `--version`/`--help` and headless CLI
  commands were run; the GUI was never launched.

## Headline counts — old vs new

| Count | v0.4.1 | v0.5.0 | Method |
|---|---:|---:|---|
| Engine command ids | 119 | **137** | `cmd!` literals in the modules named by `command_specs()`; live `materialcraft-cli commands` |
| Command registry modules | 37 | **43** | `crate::*::specs()` lines in `crates/engine/src/commands.rs` |
| CLI subcommands | 11 | **12** | `apps/materialcraft-cli/src/main.rs` `SUBCOMMANDS` (`publish` added) |
| MCP tools | 20 | **21** | `#[tool]`-annotated functions in `crates/automation/src/server/material_craft_mcp.rs`; live stdio `tools/list` |
| JSON-lines methods | 12 | **12** | `crates/automation/src/rpc.rs` `METHODS`; live `serve` `methods` |
| App control methods | 8 | **10** | `crates/ui-egui/src/control.rs` `dispatch` + `handle_inner` (framework methods counted separately) |
| Catalog entries | 29 (24 + 5) | **29 (24 + 5)** | `crates/nodes/src/atomic/catalog.rs::defs()` + live `nodes` |
| Function operations | 85 | **85** | `crates/nodes/src/function/catalog.rs::FUNCTIONS` |
| Pattern kinds | 4 | **4** | `crates/nodes/src/pattern/catalog.rs`, `PatternNodeKind::ALL` |
| Bundled function definitions | 171 | **954** (171 in `functions.sbs`) | parse `<function><identifier>` across `assets/sbs/**/*.sbs`; live `library.functions` |
| Bundled SBS packages | not counted | **549** | `assets/sbs/**/*.sbs` |
| Processing graphs | not counted | **1 025** | `<graph>` count across `assets/sbs/**/*.sbs` |
| Addable library entries | not counted | **869** | live `library.tree` on the built-in sample |
| Graph templates | 3 | **3** | `crates/engine/src/samples.rs::TEMPLATES` |
| 3D scenes | 7 | **13** (+ `custom`) | `crates/engine/src/view_cmds.rs::SCENES` |
| 3D environments | 4 | **4** | `view.3d` environment ids |
| 3D shaders | not counted | **9** | `crates/geom/src/view/shader.rs` |
| `.mcmat` version | 2 | **3** | `crates/formats/src/material/archive.rs` (`VERSION` re-exported from `craft-mcmat`) |
| SBS component usages | 9 | **47 named + `any`** | `crates/core/src/component_usage.rs::ALL` |
| Export formats | 7 | **7** | `crates/formats/src/lib.rs` `EXPORT_FORMATS` + `encode` |
| Image extensions (read) | 17 | **17** (16 bitmap + svg) | `BITMAP_EXTENSIONS` + `VECTOR_EXTENSIONS` |
| UI locales | 2 | **2** | `crates/ui-egui/src/i18n.rs` `LANGUAGES` |

Command ids by namespace at v0.5.0: `graph` 66, `view` 20, `file` 14, `edit` 13, `library` 8,
`folder` 5, `package` 3, `explorer` 3, `session` 3, `material` 2. Against v0.4.1 the set gained 18
ids and lost none: `file.saveAll`, `graph.grid.size`, `library.cache.clear`,
`library.cache.configure`, `material.cook`, `material.info`, `view.2d.copyImage`,
`view.3d.exportGeometry`, `view.3d.frame`, `view.3d.loadState`, `view.3d.resetCamera`,
`view.3d.resetEnvironment`, `view.3d.resetLights`, `view.3d.resetMaterial`, `view.3d.saveDefault`,
`view.3d.saveRender`, `view.3d.saveState`, `view.3d.viewpoint`. MCP gained `agent_folders`; CLI
gained `publish`.

## Capability claims and evidence

| # | Claim | Evidence | Tier |
|---:|---|---|---|
| 1 | 137 ids / 43 modules; 18 added, none removed | `crates/engine/src/commands.rs::command_specs()`; `cmd!` literals; live `commands` | implemented |
| 2 | 12 CLI subcommands incl. new `publish`; flags listed in SKILL | `apps/materialcraft-cli/src/main.rs` `SUBCOMMANDS`, `USAGE` | implemented |
| 3 | 21 MCP tools incl. `agent_folders`; live `tools/list` returns 21 | `crates/automation/src/server/material_craft_mcp.rs`; stdio probe | implemented |
| 4 | 12 JSON-lines methods, unchanged; live `methods` returns 12 | `crates/automation/src/rpc.rs` `METHODS`; stdio probe | implemented |
| 5 | Open-window MCP: no port/token in client; `agent-connection.json`; agent folders; setting-gated; `--bridge` deprecated | `crates/automation/src/live.rs`, `crates/automation/src/agents.rs`, `crates/ui-egui/src/agents.rs`, `docs/control-protocol.md` “Set up MCP” | implemented |
| 6 | App control adds 10 methods (command.run/list, session.inspect, ui.inspect/menu.list/menu.invoke/set/input/resize, view.screenshot) | `crates/ui-egui/src/control.rs` `dispatch`/`handle_inner`; framework methods counted separately | implemented |
| 7 | Agent refusals: host paths + every `file.*` in `command.run`; Save/Save all/Send through `ui_menu_invoke`; `recent`/`export`/`exportDraft` through `ui.set`; 2 GiB read cap | `crates/automation/src/workspace.rs::authorize_command`, `crates/ui-egui/src/control.rs` `agent_only`, `MAX_READ_BYTES` | implemented |
| 8 | `.sbs` XML + adjacent `resources/`; `.mcraft` ZIP = one `package.sbs` + `resources/`; `mcraft://` references | `crates/formats/src/project.rs`, `crates/formats/tests/project_packages.rs`; smoke unzip | implemented |
| 9 | Archive limits: 100 000 entries, 256 MiB member, 1 GiB expanded | `crates/formats/src/project.rs` constants | implemented |
| 10 | Multi-package sessions, `file.saveAll`, per-package undo, `session.inspect.documents` | `crates/engine/src/{package_commands,save_all_commands,document_history_commands,inspect}.rs` | implemented |
| 11 | Linked graph instances across packages; cycles rejected; missing source = cook error | `crates/engine/src/{graph_instance_commands,linked_packages}.rs` | implemented |
| 12 | Explorer folders/resources/clipboard; Enter/F2/Delete on hover | `crates/engine/src/{folder_commands,explorer_clipboard_commands}.rs`, `crates/ui-egui/src/explorer/` | implemented |
| 13 | 29 catalog entries = 24 Atomic + 5 Graph items; Dot counted under Graph items | `crates/nodes/src/atomic/catalog.rs`, live `nodes` | implemented |
| 14 | 85 function operations, 4 pattern kinds | `crates/nodes/src/function/catalog.rs`, `…/pattern/catalog.rs` | implemented |
| 15 | 549 packages / 954 functions / 1 025 graphs / 869 entries; bundled PBR material cooks | `assets/sbs` parse; live `library.functions` and `library.tree`; `bricks_001.sbs` cook | implemented |
| 16 | 171 functions / 2 334 nodes in `functions.sbs` | `<function>` / `<paramNode>` parse; `crates/formats/tests/function_library.rs` | implemented |
| 17 | Export: 7 formats, 8/16/32 bit, size powers of two clamped 1..8192, `outputs`/`colorSpaces`/`normalFormat`, collision refusal | `crates/formats/src/lib.rs`, `crates/engine/src/{export_request,export_size,color_space,file_cmds}.rs` | implemented |
| 18 | MaterialX OpenPBR bake writes `material.mtlx` + textures | `crates/engine/src/material_bake.rs`; smoke export | implemented |
| 19 | `.mcmat` v3 procedural archive: `{"version":3}`, `source.sbs`, `resources/`, no maps; v1/v2 rejected | `crates/formats/src/material/{archive,snapshot_builder}.rs`; smoke unzip/info | implemented |
| 20 | 3D view: 13 scenes, 4 environments, 2 point lights + ambient, 9 shaders, AO/shadows/alpha/viewpoints/state; CPU only | `crates/engine/src/{view_cmds,view3d_commands}.rs`, `crates/geom/src/view/{view3d,shader}.rs`, `crates/render/src/preview.rs` | implemented |
| 21 | 2D view channels/histogram/UV/sampler; Levels histogram editor | `crates/engine/src/view_cmds.rs` `view.2d`; `crates/ui-egui/src/levels_editor.rs`, `docs/levels-editor.md` | implemented |
| 22 | Export window tabs From graph/Batch/MaterialX/MCMAT all implemented; DDS planned | `crates/ui-egui/src/export/{export_settings,export_format,material_tab}.rs` | implemented |
| 23 | SBS import not lossless; unsupported parameters/missing nodes warn | `docs/atomic-workflow.md` “Current limits”, `crates/formats/src/sbs/`, `crates/core/src/missing_node.rs` | claimed |
| 24 | Parity: 494/546 roots; full numerical/reference parity unverified | `ROADMAP.md`, `docs/gaps.md`, `docs/node-catalog-parity.md` | claimed |
| 25 | `ui.screenshot` may time out on the window-capture callback | `docs/gaps.md` #7 — not retested this round | claimed |
| 26 | Explorer dependency rows disabled; other rows work | `crates/ui-egui/src/menus.rs` `EXPLORER_*` | implemented |
| 27 | Control auth: 64-hex token, challenge handshake, owner-only token file refused when unsafe, 1 MiB line, 16 conns, 30 s idle, 60 s reply | `apps/materialcraft/src/control_server.rs`, `crates/automation/src/security.rs`, `docs/control-protocol.md` | implemented |

## Release notes summary (v0.4.1 → v0.5.0)

The release body is cumulative since v0.1.2, so this summary is filtered by the compare commits and
checked against code. User-facing themes:

- **Agent surface**: `materialcraft-cli` shipped inside `MaterialCraft.app`; MCP drives the open
  window with no port/token (`agent-connection.json`, `agent_folders`), an AI Agents preferences
  page, and the suite's Launcher switch; `--bridge` deprecated; `--automation-*` root aliases kept.
- **Materials**: MCMAT v3 procedural publishing (`publish`, `material.info`/`material.cook`) and
  MaterialX OpenPBR baking with `material.mtlx`; the Export window's MaterialX/MCMAT tabs moved
  from stubs to working tabs.
- **Library and nodes**: the SBS library grew to 549 packages / 954 functions / 1 025 graphs; graph
  node instancing, SBS resources and `.mcraft` projects, parameter-owned function graphs, standard
  function/library parity, and broader loaded-package function bodies.
- **3D/2D editing**: alpha in the 3D view, select/delete/swap/reroute wires, a Levels histogram
  editor, 2D-view node picking and 4K previews, DirectX normal maps, more scenes, lights, shaders,
  viewpoints, saved view state, Save Render (PNG/EXR/TGA) and OBJ geometry export.
- **Reliability/security**: bounded package/SBS/mesh/PNG parsing and memory, content/addressed
  cache-key fixes (resources, nested instances), stale-cook cancellation and panic capture, export
  collision checks, undo grouping, hardened control token/challenge auth, and a 2 GiB automation
  read cap.
- **Shell**: the UI moved onto the shared Craft framework (docking, menus, dialogs, shortcuts,
  preferences, icons, self-update), with the suite's agents and nightly plumbing.

## Smoke tests (headless, throwaway files)

- `new atomics smoke.sbs --size 256 --name Smoke` → 14 066-byte SBS + empty `resources/`;
  `info` showed one material graph; `cook --size 256` returned a 256² height output;
  `export maps --format png --depth 16 --size 256` wrote `Smoke_height.png`; `render ... --view 3d
  --scene material_ball` wrote a 128² PNG.
- `run smoke.sbs file.save '{"path":"smoke.mcraft"}'` wrote a 2 024-byte ZIP containing exactly
  `package.sbs` (14 066 bytes) and `resources/`.
- `publish smoke.sbs smoke.mcmat --graph Smoke` wrote a 2 043-byte ZIP: `material.json`
  `{"version":3}`, `source.sbs` (14 066 bytes), no maps; `info smoke.mcmat` reported version 3 and
  the published outputs; `cook smoke.mcmat --size 128` cooked; `export smoke.mcmat mx --profile
  materialx --size 128` wrote `mx/material.mtlx` plus a 128² EXR and reported `normalOrientation
  "Y+"`.
- Live library: `library.tree` → 869 entries / 14 top categories / 0 missing; `library.functions`
  → 954; `library.list` → 29 native definitions; `commands` → 137; MCP `tools/list` → 21;
  `serve` `methods` → 12.
- Bundled PBR material `assets/sbs/materials/pbr/bricks_001.sbs` (`info`: 144 nodes, no missing
  definitions) cooked at 128 px in ~1.19 s and returned baseColor, normal, roughness, metallic and
  AO. A mesh-based generator (`mg_edge_wear.sbs`) cooked to an all-zero mask without image inputs,
  as expected for mesh maps it does not generate.

## Drift notes

- `docs/atomic-workflow.md` still says `.mcraft` read/write was removed and that `.mcmat` uses
  manifest version 2. Code (and the smoke test) says `.mcraft` works and `.mcmat` is v3.
- `ROADMAP.md` and `docs/node-catalog-parity.md` count "25 primitives + four input/output items" by
  treating Dot/reroute as a primitive; the registry's category constants and the live CLI split
  24 `Atomic nodes` + 5 `Graph items`.
- Export help/params still say sizes start at 16; `ExportSize::log2_pixels` clamps to 1..8192 and
  `info` lists supported sizes from 1.
- `docs/gaps.md` still says English only, 227 nodes, no signed release and no mesh-based generators;
  Arabic and a signed/notarized build exist, the catalog is 29 native entries, and the library
  lists 43 mesh-based-generator entries (their mesh inputs are still not baked in-app).
- `docs/file-format-parity.md` still describes `.mcmat` as a ZIP with a manifest and cooked maps;
  v3 carries `material.json {"version":3}`, `source.sbs` and `resources/` only.
- `docs/control-protocol.md` is current (updated 2026-12-06) for MCP/open window/v3; its method
  tables were used as a cross-check, not as the primary count.

## Not measured

- Runtime GUI behaviour: cook previews, docking, the Export window, AI Agents page, undo grouping,
  shortcuts remapping, 3D light/shader rendering, the `.mcmat` open path in the GUI and RTL layout
  are code- and doc-verified only; the GUI was never launched.
- Numerical parity, reference-application reopen, arbitrary SBS round trips and TextureCraft's
  consumption of a v3 `.mcmat` were not exercised.
- The installed bundle's CLI was used for every live count; the separate release zip was not
  downloaded this round (its SHA-256 comes from `SHA256SUMS.txt`).
