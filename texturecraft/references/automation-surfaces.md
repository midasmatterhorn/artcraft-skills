# TextureCraft — automation surfaces

Read this when you need the exact method, tool or flag names, or the per-family command split.

Surface summary: **257 engine command ids**, **16 control methods** (+`auth`; the open-window agent
link adds `agent.folders`), **23 MCP tools**, **17 serve methods**, **10 CLI subcommands**, **63/64
live menu items**. Of the 64 menu items, 21 are headless-reachable engine commands, 4 partial, 39 no
(33 window-only, 5 OS-only, 1 engine-gap).

## Control channel (`TextureCraft --control <port>`)

Loopback TCP (`127.0.0.1` only), one JSON object per line, 8 MiB request cap
(`crates/automation/src/security.rs`). The first request on every connection must authenticate:
`{"id":0,"method":"auth","params":{"token":"…"}}`. The token comes from
`TEXTURECRAFT_CONTROL_TOKEN` or from `<temp>/texturecraft-control-<port>.token` (owner-only, also
printed to stderr). One auth attempt, 10 s deadline, 16 concurrent connections, 600 s idle, then the
connection closes (`apps/texturecraft/src/control_server.rs`).

| Method | Params | Result |
|---|---|---|
| `ping` | | `"pong"` |
| `command.run` | `{id, params?}` | the command's JSON result |
| `command.list` | `{filter?}` | `[{id, label, menu, shortcut, params, enabled}]` |
| `session.inspect` | | project, mesh, texture sets, layers, tool, view, `bakePreview`, camera, display, history, memory |
| `ui.inspect` | | UI state, viewport rect, fps, `baking`, `bakeStatus`, `bakePreview`, toasts, `titleBar`, `shaderCompile` |
| `ui.menu.list` | | `{menu, submenu, label, id, shortcut, implemented, enabled, checked}` per item |
| `ui.menu.invoke` | `{id}` (plus `name` for `ui.layout.apply`) | behaves like a menu click (may open a window) |
| `ui.reset` | | resets panels, view settings and interface language without asking |
| `ui.bake.start` | `{ts?: index \| [indices]}` (default: sets ticked in Bake mode) | `bake.preview` state; opens Bake mode and streams maps |
| `ui.bake.cancel` | | `null`; finished sets stay applied, the set being baked keeps its finished maps |
| `ui.set` | fields of the UI state (`layout`, `dock`, `prefs`, `keymap`, `log_channel`) | `null` |
| `viewport.screenshot` | `{view?: "3d" \| "2d"}` | `{width, height, png}` base64 |
| `ui.screenshot` | | whole-window PNG after the next frame |
| `ui.resize` | `{width, height}` points 640–7680 | `null`, leaves maximized |
| `debug.paintTest` | `{from: [x,y], to: [x,y], frames?: 120}` | `null`; paints through the real frame loop |
| `debug.frames` | | frame timing since the last call, with `strokeEnd` |
| `agent.folders` | | `{read_folder, write_folder, confined}` (agent scope only) |

`ui.set` `prefs` fields used in this skill: `language`, `brightness` (`dark`, `mediumDark`,
`mediumLight`, `light`), `accent` (`copper`, `coral`, `blue`, `violet`, `green`, `amber`, `pink`),
`system_title_bar`, `project_open_limit_gib` (1..=u32::MAX, default 8), `reserved_cores`,
`save_ram_percent`, `work_threads`, `undo_history_steps`, `cache_budget_mib`, `rotation_speed`,
`zoom_speed`, `zoom_inverse`, `zoom_axis` (`"vertical"` default or `"horizontal"`),
`wheel_speed`, `gpu_raytracing`, `show_world_axes`, `libraries`, `live_preview_baking`.
The `prefs` value replaces the whole prefs object and omitted fields take their defaults
(`crates/ui-egui/src/state.rs`), so send every pref you need to keep.

Scripted runs can set `TEXTURECRAFT_NO_PREFS` so the app neither reads nor writes the user's saved
layout and settings; the startup update check is skipped whenever `--control` is given.

## MCP server (`texturecraft-cli mcp`)

stdin/stdout MCP. Three routing modes: plain `mcp` drives the **open window** while agents may use
it (found through `agent-connection.json`; no port or token in the client configuration), which
confines file tools to the agent folders; `--headless` runs an in-process session confined to
`--read-root` / `--write-root` and requires both; plain `mcp` also needs them when no window is
usable (the suite AI-MCP flag relaxes only that case); `--bridge <port>` drives an app started with
`--control` but is **deprecated** (`crates/automation/src/{live,bridge,agents}.rs`).

| Tool | Params | Notes |
|---|---|---|
| `session_inspect` | | the whole session as JSON |
| `command_list` | `{filter?}` | id, label, menu, shortcut, params, enabled |
| `command_run` | `{id, params?}` | refuses `file.*` (except `file.close`, `file.removeUnused`, `file.reimportMesh` without `path`), `resource.status`/`update`/`relink`, `project.autosaves`/`project.autosave.discard`, and any `path`/`dir`, at top level or in `files` |
| `command_batch` | `{steps: [{id, params?}]}` | stops at first error, ≤256 steps; `{completed, results, failed}` |
| `project_new` | `{mesh?, resolution?, name?, template?}` | 9 built-ins incl. `udim_plane`; templates by name or label |
| `project_open` | `{path}` | `.tcraft` or a mesh file, below the read root |
| `project_save` | `{path?}` | `.tcraft` appended if missing; omit to save in place |
| `mesh_import` | `{path, resolution?}` | one texture set per material |
| `mesh_reimport` | `{path?, preserveStrokes?}` | no path = the project's own copy; `preserveStrokes` off by default |
| `mesh_export` | `{path, format?, recomputeNormals?}` | obj, glb, usda, usdc, usdz |
| `bake_mesh_add` | `{path, cage?}` | high poly, or the cage when `cage: true` |
| `resource_import` | `{path}` | image resource; then `layer.add.image`, `tool.stencil`, or `textureSet.meshMap.set` |
| `material_save` | `{path, layer?, name?}` | `.tcmat` |
| `material_load` | `{path}` | `.tcmat`, MaterialCraft `.mcmat`, `.mcraft` |
| `textures_export` | `{dir, preset?, ts?, format?, bitDepth?, dithering?, padding?, dilation?, size?, maps?, shaderParameters?}` | returns the written files |
| `bake` | `{ts?, resolution?, maps?, cpu?}` | all maps in one pass, no preview, no auto-rebake |
| `paint_stroke` | `{points, viewport?, color?, roughness?, metallic?, height?, size?, hardness?}` | viewport pixels, same space as `viewport_render` |
| `viewport_render` | `{view?, width?, height?, yaw?, pitch?, samples?, bounces?, cpu?}` | PNG; `samples` 1–16384 path traces |
| `viewport_screenshot` | `{view?}` | window or bridge only |
| `ui_screenshot` | | window or bridge only |
| `ui_inspect` | | window or bridge only, with `agents` state |
| `ui_menu_invoke` | `{id}` | window or bridge only; a menu click |
| `agent_folders` | | `{read_folder, write_folder, confined}` |

There is no MCP tool for `ui.bake.start`/`ui.bake.cancel`; use the control channel for the live bake
preview. In the open window an agent cannot `ui.set` preferences, invoke library-writing commands or
menu items, or replace/close a project with unsaved changes (`docs/control-protocol.md`).

## Headless JSON-lines server (`texturecraft-cli serve`)

`{"id", "method", "params"}` per line, on stdio or on `127.0.0.1:<port>` with a token (same auth and
limits as the control channel). Methods:

`ping`, `methods`, `session.inspect`, `command.list`, `command.run`, `command.batch`,
`project.open`, `project.save`, `mesh.import`, `mesh.reimport`, `mesh.export`, `bake.mesh.add`,
`resource.import`, `material.save`, `material.load`, `textures.export`, `render`.

`textures.export` accepts `{dir, preset?, ts?, format?, padding?, size?, bitDepth?, dithering?,
dilation?, normalFormat?, maps?}`; `mesh.export` accepts `recomputeNormals`; `render` accepts
`{view?, width?, height?, yaw?, pitch?}`.

## CLI (`texturecraft-cli`)

clap-based (`apps/texturecraft-cli/src/args.rs`); positional order still matters (input first,
`-o` last). Global flags apply to every subcommand: `--no-prefs`, `--data-folder`, `--threads`,
`--reserved-cores`, `--ram-percent`, `--open-limit-gib`, `--cache-budget-mib`, `--undo-steps`,
`--gpu-raytracing <true|false>`.

| Subcommand | Flags | What it does |
|---|---|---|
| `info <input>` | | texture sets, layers, triangles, materials, UV report as JSON |
| `commands` | `--filter`, `--json` | list engine commands |
| `run <input> <command-id> [params-json]` | `-o`, `--in-place` | run one command, print its JSON result |
| `batch <script.json>` | `--in-place` | step list or `{open, steps, save}` |
| `bake <input>` | `-o`, `--resolution`, `--maps`, `--in-place` | bake every texture set (all maps at once) |
| `export <input> <dir>` | `--preset`, `--format`, `--padding`, `--size` | export textures |
| `render <input> <out.png>` | `--size`, `--view 3d\|2d\|uv`, `--camera`, `--yaw`, `--pitch`, `--samples`, `--bounces`, `--cpu` | viewport or path-traced PNG |
| `new <mesh \| builtin:<id>> <out.tcraft>` | `--resolution`, `--sample` | new project; `--sample` bakes and applies a smart material |
| `mcp` | `--headless`, `--when-closed launch\|headless\|error`, `--bridge` (deprecated), `--token`, `--read-root`, `--write-root` | MCP on stdio |
| `serve` | `--port`, `--read-root`, `--write-root` | JSON lines on stdio or TCP |

Read-root flags alias `--automation-read-root` / `--automation-write-root`. `bake` on a `.tcraft`
without `-o` requires `--in-place`; a mesh input requires `-o`. `--version` prints
`texturecraft-cli <version> (<sha> <date>)`.

## Engine command families (257 ids)

`camera` 36, `layer` 34, `effect` 26, `tool` 23, `textureSet` 18, `bake` 18, `mask` 16, `file` 14,
`viewport` 14, `material` 10, `resource` 9, `brush` 8, `project` 8, `export` 6, `swatch` 3, `path` 3,
`folder` 3, `edit` 3, `view` 1, `text` 1, `filter` 1, `display` 1, `alpha` 1. Discover the live set
with `texturecraft-cli commands --filter <text>` rather than hard-coding ids.

## Command ids by area (74 highlighted)

| Area | Ids |
|---|---|
| Bake | `bake.autoRebake`, `bake.log`, `bake.sync`, `bake.copy` |
| Camera | `camera.next`, `camera.previous`, `camera.orthographic`, `camera.perspective`, `camera.rotation`, `camera.rotation.constrained`, `camera.rotation.free`, `camera.snapRotate`, `camera.snapRotate.up`, `camera.snapRotate.down`, `camera.snapRotate.left`, `camera.snapRotate.right`, `camera.view`, `camera.view.front`, `camera.view.back`, `camera.view.left`, `camera.view.right`, `camera.view.top`, `camera.view.bottom` |
| Channels / sets | `textureSet.channels`, `textureSet.channel.format` |
| Effects / layers | `effect.add.colorSelection`, `effect.blending.copy`, `effect.blending.paste`, `effect.blending.modeToEveryChannel`, `effect.blending.opacityToEveryChannel`, `effect.blending.bothToEveryChannel`, `effect.filter.restoreDefaults`, `effect.generator.pickPoint`, `effect.moveUp`, `effect.moveDown`, `layer.blending.set`, `layer.fill.copyChannel`, `layer.fill.material`, `layer.fill.resetFrame`, `layer.fill.resetProjection`, `layer.flattenInstances`, `layer.layersAt`, `layer.pickAt`, `view.solo`, `viewport.frameSelection` |
| Material links | `material.link.map`, `material.link.resolution` |
| Masks / folders | `mask.add.bitmap`, `mask.add.heightCombination`, `mask.copy`, `mask.paste`, `mask.export`, `mask.smart.create`, `folder.contents.set`, `folder.contents.reset`, `folder.randomizeSeeds` |
| Brushes / swatches | `brush.preset.store`, `brush.preset.rename`, `brush.preset.delete`, `brush.preset.export`, `swatch.add`, `swatch.list`, `swatch.remove` |
| Files / projects / resources | `file.changeMesh`, `file.importPbrFolder`, `file.scanPbrFolder`, `project.rename`, `project.autosaves`, `project.autosave.discard`, `resource.export`, `resource.relink`, `resource.rename`, `resource.status`, `resource.update` |
| Clone / quick mask | `tool.clone.relative`, `tool.clone.absolute`, `viewport.quickMask.toggleEdit`, `viewport.quickMask.clear` |
| Export / path | `export.preview`, `path.corner` |

## Behaviour notes

| Id / method | Behaviour |
|---|---|
| `bake.autoRebake` | Records one auto-rebake map per set; the app re-bakes it in Bake mode, headless runs never do. |
| `bake.settings` / `bake.run` | Settings can be grouped with `bake.sync` and copied with `bake.copy`; bent normals are tangent-space (format 3+). |
| `bake.settings` multi-set | `ts` takes `[indices]`; `exactTargets: true` skips sync propagation and clamps omitted distances per set after a unit change; `outputSizeLinked`, `positionOneAxis` and `invertMaps` are booleans. |
| `bake.preview` | Fed by `ui.bake.start`/`ui.bake.cancel`; app/control-channel only. |
| `file.reimportMesh` | `preserveStrokes` defaults to false; `file.changeMesh` defaults to true. |
| `project.autosaves` / `project.autosave.discard` | List/discard autosave copies (`{dir?}` / `{path, dir?, ifVersion?}`), no project needed; refused through automation, usable in the app or a trusted local CLI `run`. |
| `tool.clone.relative` / `.absolute` | Relative keeps a source offset across strokes; absolute starts each stroke at the selected source. |
| `viewport.quickMask.*` | `toggleEdit` starts a quick mask if needed and toggles editing; `clear` stops editing, discards coverage and disables the mask. |
| `textureSet.meshMap.import` | Desktop-only and refused through `command_run` (host paths). |
| `mcp` | Plain `mcp` follows the open window by `agent-connection.json`; `--headless` and `--when-closed` select a windowless session; `agent_folders` reports the confinement roots; `--bridge` is deprecated. |
| Control channel | `ui.reset` resets the interface; `agent.folders` exists in agent scope; `ui.inspect` reports `titleBar` and `shaderCompile`. |
| CLI | `--in-place`, `--json` and the global preference flags are supported; `--version` prints the CLI name. |
