# FigCraft automation surfaces — operational detail

Load this when a job is bigger than a couple of command calls. Re-checked at tag **v0.20.0**
(commit `7caa0f2a188a0ce83e7d50562dfff50d81705d20`, 2026-12-10): **716 registered command specs**
(live `commands --json`; the generated checklist says 715), **11** CLI subcommands, **25** MCP
tools, **3 resources + 2 templates + 8 prompts**, **19** app control methods, **27** locales, plugin
API **9**. Repo-relative paths only; no machine paths are named.

## 1. Four ways in, one command registry

Every user-visible behaviour is a command in `crates/engine/src/cmd/*` (plus the area modules) with
an id, label, parameter docs and an undo flag (`spec!` macro in `crates/engine/src/cmd.rs`). The
menus, shortcuts, Actions palette, CLI, control channel, agents channel, MCP server, in-app agent
and WASM plugins all dispatch the same ids (`docs/architecture.md` › Commands). This tag registers
**716 specs** (717 textual `spec!(` sites; one is the macro's doc comment) across 61 files, **529**
of them under `crates/engine/src/cmd/`. The generated checklist (`docs/parity-checklist.md`,
2026-12-04) reports **715 commands** and **217 / 217 menu items**; `docs/target-app-parity.md` ›
Headline still carries the stale 212/212.

New at this tag (46 ids, none removed): `motion.*` (10), `icons.*` (4), `image.data`,
`image.editInPhotoCraft`, `image.syncEdits`, `image.vectorize`, `board.link`, `board.linkPreview`,
`board.openLink`, `board.mindMapLayout`, `board.mindMapMove`, `board.mindMapOutline`,
`file.exportPrototypeHtml`, `file.refresh`, `edit.duplicateAsInstances`, `inspect.contrast`,
`layout.detachAbsolutes`, `layout.fixSweep`, `library.relink`, `object.unlockAll`, `pref.agents`,
`pref.liveDrag`, `pref.shortcut`, `pref.shortcutsReset`, `pref.wheelStepsFields`, `session.restore`,
`text.calculate`, `text.usedFonts`, `text.wordBreak`, `tool.inkLasso`, `tool.pens`,
`variable.sortCollections`, `view.autoHideNavBar`, `collab.serverFiles`.

Discovery, in order of usefulness to an agent:

```sh
figcraft-cli commands --filter component      # id, label, params, shortcut, * = undoable
figcraft-cli commands --json --filter style   # {id, label, params, menu, shortcut, undoable}
figcraft-cli commands --json | jq length      # the live count of your build (716 here)
```

MCP equivalents: `list_commands {filter, brief}` (brief leaves the parameter docs out) and the
resource `figcraft://command/<id>`.

## 2. `figcraft-cli`

The macOS release **ships the CLI inside the app bundle**, beside the app binary (241 MB); the
separate universal zip (`figcraft-cli-0.20.0-macos-universal.zip`, 102.0 MB, SHA-256
`18afa7cce8e246f7c4e243cb190f4238d6cf29cb74e49a9e9dde4afad6e589bd`) is still published for a
`PATH` install. The Linux AppImage bundles it as `FigCraft.AppImage cli …`. `cargo build --release
-p figcraft-cli` is a developer path only.

Eleven subcommands plus `help` / `--help` / `-h` and `--version` / `-V`
(`apps/figcraft-cli/src/{main,lib,args,diff}.rs`, `docs/cli.md`):

| Subcommand | Notes |
|---|---|
| `info <file> [--json]` | Pages, node counts, top-level frames, styles/variables/images. Repairs and import warnings go to stderr as `note:` lines (`notes` in JSON). `missingFonts: [{family, layers}]`. |
| `diff <a> <b> [--json]` | **New.** Compares counts by kind: layers (and by type), fills, strokes, effects, layout grids, auto layout frames, export settings, prototype interactions/flows, variable bindings, style links, styles (and by kind), variables, collections, modes, images, comments. Prints differing counts or `same counts`; exits **1** when a count differs, so CI can check a round trip. `--json` gives both files' counts, loader notes, `same` and `changed`. Equal counts do not prove identical content. |
| `export <file> -o <out> [--format png\|jpg\|svg\|webp\|pdf\|xml\|fig\|penpot] [--scale N] [--page NAME] [--node ID\|NAME] [--bleed LENGTH] [--crop-marks] [--bleed-marks] [--cmyk] [--vd-compat bestEffort\|exact\|ignore] [--strict] [--layout flat\|flutter\|ios\|android]` | `-o` directory → one file per top-level frame; an image extension or `--node` → one file. Format = `--format`, else extension, else png. `--scale` max 64. PDF bleed ≤2 in. `--strict` refuses `.fig`/`.penpot`/XML output that would omit or change content (exit 1, nothing written). `--layout` writes PNGs for an app project (`flutter`: `name.png`, `2.0x/`, `3.0x/`; `ios`: `name.imageset/` + `Contents.json`; `android`: `drawable-mdpi` … `-xxxhdpi`), takes a folder, conflicts with `--format`/`--scale`, and writes at most 1,000 files. **No `--color-profile`/`--quality` flag.** |
| `convert <in> <out> [--in-place] [--strict]` | Format by extension, both ways. In: `.figcraft`, `.penpot`, `.json` (FigCraft or REST), `.fig`, `.jam` (content-sniffed; not in CLI help), `.sketch`, **`.xd`**, `.svg`, `.png/.jpg/.jpeg/.webp/.gif/.tif/.tiff/.bmp`, **`.heic/.heif/.avif`**, camera raw. Out: `.figcraft`, `.json`, `.svg`, `.png/.jpg/.webp`, `.pdf`, `.fig`, `.penpot`. `--in-place` allows OUT = IN. |
| `render <file> -o <out> [--scale N] [--page NAME]` | Whole page with background, as png/jpg/webp; large pages scale down to fit 16384 px. |
| `run <script.json\|script.jsonl> [--in <file>] [--out <file>] [--in-place] [--strict]` | Headless command script; one JSON result line per step; all-or-nothing, one undo step. No network: cannot host or join live sessions. |
| `commands [--json] [--filter TEXT]` | The command catalog (no `--brief`; that is MCP only). |
| `mcp [--attach PORT\|HOST:PORT] [--headless] [--when-closed launch\|headless\|error] [--timeout SECONDS] [--automation-allow-server URL]… [--automation-read-root DIR]… [--automation-write-root DIR]…` | MCP on stdio. Without flags, routes to the open app while the ArtCraft Launcher's agents switch allows it, else headless. `--when-closed` decides the closed-app behaviour for this run (default: the app preference). `--headless` forbids `--attach`/`--when-closed` and needs both roots. `--attach` is **deprecated**. `--timeout` 1–600 s applies to `--attach`. `--automation-allow-server` lets a confined session join, publish, share and reconnect on that server. |
| `connect publish <file> [--mappings figcraft.connect.json] [--dry-run]` | Applies a code repository's component mappings to a design file and saves it in place; `--dry-run` reports only. |
| `plugin publish <folder> --server ws://host:port/[?key=KEY] [--key]` | Publishes a plugin folder to a `figcraft-server` directory; the key comes from the address or `FIGCRAFT_SERVER_KEY` (never printed). |
| `perf [--layers N[,N…]] [--instances N[,N…]]` | Synthetic benchmark tables; layer sizes clamp to 10–2,000,000. |

Flags, exhaustively: `--json` (info, diff, commands), `--format`/`--scale`/`--page`/`--node`/`-o`/
`--out`/`--bleed`/`--crop-marks`/`--bleed-marks`/`--cmyk`/`--vd-compat`/`--strict`/`--layout`
(export), `--in-place`/`--strict` (convert, run), `-o`/`--out`/`--scale`/`--page` (render),
`--in`/`--out` (run), `--filter` (commands), `--attach`/`--headless`/`--when-closed`/`--timeout`/
`--automation-allow-server` (mcp), `--server`/`--key` (plugin publish), `--mappings`/`--dry-run`
(connect publish), `--layers`/`--instances` (perf), the two automation roots
(info/diff/export/convert/render/run/mcp), `--no-system-fonts` everywhere, and global
`--help`/`-h` and `--version`/`-V`.

Every subcommand accepts `--no-system-fonts` (or `FIGCRAFT_NO_SYSTEM_FONTS=1`) for
machine-identical text layout. Exit code 2 = bad arguments (usage printed), 1 = failure, 0 =
success. `--help` / `-h` may appear anywhere among a subcommand's options and exits 0.

`info`, `diff`, `export`, `convert`, `render`, `run` and `mcp` also take `--automation-read-root
DIR` / `--automation-write-root DIR` (repeatable; folders must exist) and confine every file that
subcommand touches — a run given only a read root cannot write at all (`docs/cli.md`).

Script shapes accepted by `run`: a JSON array of `{"command": id, "params": {…}}`, an object
`{"commands": […]}` (as `command.batch` takes), or JSON lines (blank lines and `//` comments
skipped). Ids are assigned in order — a new document's first page is id 1, so the first created
layer is 2 — and `{"$step": n}` (zero-based) resolves to the `id` from step *n*'s result, with
`{"$step": n, "field": "…"}` for another field. Steps can be named with `as` and referenced with
`$ref`, and `field` accepts slash paths (`children/1/id`). A script can start from a starter
template: `file.newFromTemplate {template}` as its first step. A failing step prints
`{"step":i,"command":…,"ok":false,"error":…,"rolledBack":true}` and exits 1; earlier steps are taken
back and `--out` is not written. `command.batch` takes `onError: "abort"|"continue"` (default abort).

## 3. Control channel (`figcraft --control PORT`)

Loopback only (`127.0.0.1`), newline-delimited JSON, one reply per request, in order. The port can
also come from `FIGCRAFT_CONTROL_PORT`. Implementation: `crates/ui-egui/src/control.rs` (methods),
`crates/ui-egui/src/control_async.rs` (off-thread state reads),
`apps/figcraft/src/control_server.rs` (socket: `MAX_LINE` 32 MiB, `MAX_IN_FLIGHT` 64 MiB,
`MAX_CONNECTIONS` 8, `MAX_QUEUED_REQUESTS` 8, 60 s default wait, 600 s maximum). Documented in
`docs/control-protocol.md`. **19 methods**, matching the 19 sections the protocol doc lists:
`events.poll` is answered by the socket layer itself (no UI thread, no request slot, works while
minimised), `ui.screenshot` is routed in `route_queued`, and **`agent.folders`** is new.

**Authentication for `--control`.** Each launch makes a random token and writes it to a file only
the user can read: `<settings folder>/control/<port>.token` (`FIGCRAFT_CONTROL_DIR` names another
folder). `FIGCRAFT_CONTROL_TOKEN` (at least 32 characters) sets it instead. A connection's **first
request must carry `"token"`**; later requests may. A wrong or missing token, or a connection that
sends nothing for 5 s, gets an error and is closed before anything is queued. The port is bound
before the file is written, so a second launch on a taken port leaves the running app's token alone.

Limits that matter to a client:
- request line ≤ 32 MiB before the newline; all connections together hold ≤ 64 MiB of request
  lines; a line past either is refused and its connection closed;
- at most 8 connections and 8 queued requests per queue; a full queue answers
  `control request queue is full`;
- default wait 60 s; a request may set `timeoutMs` beside `id`/`method` (up to 600,000). A timed-out
  request says whether it was dropped unrun or is still running;
- methods that need a **drawn** frame (`ui.screenshot`, `ui.input`) wait for one, while every state
  method (`engine.execute`, `document.inspect`, `node.get`, `ui.inspect`, `ui.pointer`, `ui.key`,
  `ui.type`, `ui.set`, `ui.render`, `window.list`, `events.poll`, `agent.folders`) keeps working
  while minimised. `window.new` on a minimised or hidden window is refused at once; `ui.render`
  draws without it.

Every method takes optional `window` (0 = main; `window.list` enumerates). `engine.execute`,
`document.inspect`, `node.get` and `ui.render` also take `document` (an open file's id or path), and
`engine.execute` takes `agent` (an agent name; `doc.list` then hides paths). Coordinates are page
units, y down; `x`/`y` in `node.create`/`node.set` are relative to the parent frame.

| Method | Params / result |
|---|---|
| `engine.execute` | `{command, params?, document?, agent?}` → the command's result. Same ids as menus/CLI/MCP. |
| `engine.commands` | `{}` → the command catalog. |
| `events.poll` | `{after?, timeoutMs?, topics?, limit?}` → new comment events from the shared log; waits up to 25 s, returns at once with pending events. Answered by the socket layer, so it needs no frame. |
| `document.inspect` | `{depth? (default 8, max 64), allPages?, fields?, outline?, document?}` → document JSON. |
| `node.get` | `{id, depth?, fields?, outline?, document?}` → one layer, including `pluginData` and Developer Mode fields. |
| `ui.inspect` | `{}` → panels, tool, canvas work/latency, presenter/preview (`previewWindow`, `viewOnly`), import report, focus region + control name, `uiScale`, windows, notices, session, annotations/codeLinks/measurements. |
| `ui.pointer` | `{kind, x, y \| sx, sy, to?, steps?, shift?, alt?, cmd?, ctrl?, pressure?, pressureTo?}` — mouse/pen gesture with the current tool. |
| `ui.key` | `{key, shift?, alt?, cmd?, ctrl?}` — a key or shortcut as if typed on the canvas (custom bindings apply). |
| `ui.type` | `{text}` — type into the text editor. |
| `ui.input` | `{events}` — raw window events: move/down/up/key/text/scroll/leave/touch, holds, gamepad. Needs a drawn frame. |
| `ui.menu.invoke` | `{id}` — invoke a menu item by command id. |
| `ui.set` | Panel/mode switches: tabs, theme, home, Actions palette, variables editor, layer filter, style picker, prototype editor/preview window, context menu, comments, Developer Mode compare, plugins, export preview, colour-profile dialog, icon gallery, notices, and more. Returns the new `ui.inspect`. |
| `ui.screenshot` | `{path?}` → PNG of the whole window with UI chrome; without `path`, base64 `{format,width,height,data}`. Needs a visible window. |
| `ui.render` | `{path?, scale?, ids?, document?}` → PNG of the document without UI chrome; works without a visible window. |
| `window.new` | `{path?, index?}` → `{window}`; moves an open file or opens a path/new file. Browser builds keep one window. |
| `window.list` | `{}` → every window with tabs, active file, focus, rect, maximized/fullscreen and monitor. |
| `window.focus` | `{id}` → bring a window forward; later requests go there. |
| `agent.folders` | `{}` → `{read_folder, write_folder, confined}`: the folders this connection may open/save from. On the agents channel these are the agent folders; on `--control` the app's automation roots, or `confined: false` and `null` folders. |
| `app.quit` | `{}` — close the app without asking about unsaved changes. |

```
token=$(cat "<settings folder>/control/7979.token")
{"id":1,"method":"engine.execute","params":{"command":"shape.rectangle","params":{"x":10,"y":10,"width":100,"height":50}},"token":"…"}
{"id":1,"ok":true,"result":{"id":2}}
{"id":2,"method":"engine.execute","params":{"command":"node.set","params":{"ids":[2],"props":{"fill":"#FF6B6B","cornerRadius":8}}}}
{"id":3,"method":"ui.screenshot","params":{"path":"shot.png"}}
{"id":4,"method":"document.inspect","params":{"depth":4}}
```

Without a `path`, `ui.screenshot` / `ui.render` return the PNG as base64, so an attached agent writes
no temporary files.

**`file.refresh {automatic?}`** reloads externally changed native files that have no local edits,
gestures, previews, live session or open branch tabs; it keeps tab identity, view and any selection
still present, and returns `{refreshed, errors}`. The desktop file watcher calls it with
`automatic: true`; conflicting local edits stay unsaved, and Save refuses to overwrite a file
another process changed (`apps/figcraft/src/file_watch.rs`).

**Session restore.** The desktop app saves windows/tabs/page/view with the preferences and reopens
them; `--fresh` starts without them. `session.restore {session?}` restores the saved session (or a
given one), returning `{windows, opened, joining, missing}`. `ui.inspect` reports `session.saved`,
`startOnHome`, `offered`, `joining` and `monitors` (`crates/engine/src/restore.rs`).

**In the browser.** `window.figcraft` is installed with `?control` or a `data-control` canvas and
offers the shared `craft-web-api` functions — `request`, `execute`, `commands`, `docInspect`,
`uiInspect`, `screenshot` — plus FigCraft's `inspect`, `openFile(name, bytes)`,
`captureDownloads(on)`, `files()` and `readFile(name)`. Replies settle promises; a call the app does
not answer within 30 s rejects (`apps/figcraft-web/src/{api,host}.rs`, `docs/control-protocol.md`).

## 4. Agents channel and the ArtCraft Launcher

This is the surface external agents use when the person has allowed them in the launcher. It is
**new at v0.20.0** and is *not* the `--control` channel.

- While the launcher's **Settings › AI agents › Let AI agents use Craft apps** switch names FigCraft
  (and the suite's `AI-MCP` flag is on), the window serves an agents channel on loopback — any free
  port, or the Control Port set in Preferences — through the suite's
  `craft_automation::agents::AgentLink` (`apps/figcraft/src/agents.rs`,
  `crates/ui-egui/src/agents.rs`).
- Its token is kept in an owner-only file, `<settings folder>/agent-control.token`, **across
  launches**; the port and token file are named in `<settings folder>/agent-connection.json`, which
  `figcraft-cli mcp` reads before every call. The MCP client config therefore holds no port and no
  token, and the app may start, quit or move ports while the client stays connected.
- A connection signs in first, within 10 s: with the **challenge handshake**
  (`auth.challenge {clientNonce}` → `{serverNonce, serverProof}`, then `auth {proof}`; the token is
  never sent, and the client checks the window's proof before it sends its own), or with
  `auth {token}`. Requests are the control lines above **without** `"token"`; requests ≤1 MiB,
  replies ≤8 MiB. Put large images in a file in an agent folder and open it by path.
- Every request is confined to the **agent folders**: those set in **Preferences › AI agents**, or
  Documents/ArtCraft/Agents/FigCraft (created when missing), unless the app was started with its
  own automation roots, which then apply. `pref.agents` reports/changes
  `{controlPort, readRoot, writeRoot, whenAppClosed, allowedServers}`; a request confined to
  automation roots may not change it.
- Agents in the open window reach **no collaboration server** unless the person allows one under
  *Servers agents can reach* (`pref.agents {allowedServers: [...]}`, empty by default). An allowed
  server is a `ws://`/`wss://` address with no query or key; it permits join, publish, share and
  reconnect exactly as `--automation-allow-server` does for a headless session.
- **A window started with `--control` has no agents channel** (that channel is for scripts), and a
  Nightly never listens. Turning the launcher switch off stops the channel, cancels waiting
  requests and removes `agent-connection.json`, with no restart.

`figcraft-cli mcp` without flags is the client: it reads the connection file, signs in, and follows
*When FigCraft is closed* (start it and wait, run a headless session, or fail) — overridable with
`--when-closed launch|headless|error`. Without the launcher switch, plain `mcp` runs headless and
**requires both automation roots**; a 0.19-era config with only `["mcp"]` now stops with
`headless mcp requires both --automation-read-root and --automation-write-root`.

## 5. MCP server

Speaks newline-delimited JSON-RPC 2.0 over stdio (protocol `2025-06-18`; `2025-03-26` and
`2024-11-05` accepted). Incoming lines are capped at 32 MiB. **25 tools**, three resources plus two
templates, eight prompts (`crates/mcp/src/tools.rs` `TOOL_NAMES`,
`crates/mcp/src/{resources,prompts,server}.rs`; `docs/mcp.md`).

Routing:
- `figcraft-cli mcp` — while the launcher's agents switch names FigCraft, each call goes to the open
  window (started when closed, per *When FigCraft is closed*) through `agent-connection.json` and
  the challenge handshake; otherwise headless.
- `figcraft-cli mcp --headless` — in-process session, no window, both automation roots required.
- `figcraft-cli mcp --attach <port|host:port>` — **deprecated**; drives an app started with
  `--control`, reading that port's per-launch token file (or `FIGCRAFT_CONTROL_TOKEN`).

Client config (substitute your own absolute path):

```json
{"mcpServers": {"figcraft": {"command": "<path to figcraft-cli>", "args": ["mcp"]}}}
```

That is enough while the launcher switch is on. For a windowless setup add
`"--headless", "--automation-read-root", "<in>", "--automation-write-root", "<out>"`. The deprecated
attached form is `["mcp", "--attach", "7979"]`.

| Tool | What it does |
|---|---|
| `list_commands {filter?, brief?}` | Every command: id, label, menu, shortcut, undoable, params doc. `brief: true` drops the params docs and matches `filter` against id/label/menu only. |
| `run_command {command, params}` | Run any command. One undo step for a mutation; failure leaves the document unchanged. No dialogs. |
| `batch {commands:[{command,params,as?}], label?, onError?}` | Several commands as one undo step; `{"$step": n}` or `{"$ref": name}` references earlier results. |
| `create_node {type, x?, y?, width?, height?, parent?, index?, name?, text?, path?, props?, children?}` | Create a frame, rectangle, ellipse, polygon, star, line, arrow, text, vector, section, component or slice; nested `children` in the same undo step. `warnings` names an uninstalled font family and where to get it. |
| `set_properties {ids?, props, fields?, outline?}` | `node.set` on layers: geometry, fills, strokes, effects, radius, auto layout, sizing, constraints, masks, `devStatus`, text, `pluginData`. |
| `inspect_document {depth?, allPages?, fields?, outline?, maxBytes?, document?}` | The document as JSON; `maxBytes` caps the message (default 8 MiB), large trees report `truncated`. |
| `get_node {id, depth?, offset?, fields?, outline?, maxBytes?}` | One layer as JSON; `offset` reads children that did not fit. |
| `design_context {ids?, scope?, depth?, maxNodes?, maxBytes?}` | Everything needed to build a design in one read — explicit/derived values, tokens, unsupported properties, code, assets, stated responsive versions. |
| `export_assets {ids?, dir?, dryRun?}` | Write the selection's original images (PNG/JPEG/GIF/WebP/TIFF/BMP; HEIC/AVIF/video are listed in `skipped`), SVG vectors and export-setting renders into `dir`, named by content hash. |
| `compare_design {image, id?, density?, tolerance?}` | Compare a capture of the built page with a frame/component/instance. |
| `component_mappings {ids?, unmapped?, root?}` | Which code component each design component maps to; snippet, properties, values needing translation. |
| `sync_mappings {direction: import\|export, path?}` | Apply a code repository's `figcraft.connect.json` or write the design's mappings to it. |
| `select {ids}` | Replace the selection (`[]` deselects). |
| `export {ids?, format?, scale?\|size?, path?, bleed?, cropMarks?, bleedMarks?, cmyk?, contentsOnly?, includeBoundingBox?, svgOutlineText?, svgIdAttribute?, svgSimplifyStroke?, vdCompat?, colorProfile?, quality?}` | png/jpg/svg/webp/pdf/xml, or `fig` (whole file, experimental). `colorProfile` sameAsFile/srgb/displayP3; `quality` JPG 1–100 (default 90); SVG/PDF/XML always sRGB. Penpot export is `file.export {format: "penpot"}`. **Not read-only** (it writes files). |
| `screenshot {ids?, scale?, maxSize?, window?}` | PNG of the page/layers scaled to fit `maxSize` (default 1600). `window: true` captures the attached app window. |
| `open_file {path, variables?, reload?}` | Open `.figcraft`, `.penpot`, `.json`, `.fig`/`.jam`, `.sketch`, `.xd`, `.svg` or an image (HEIC/AVIF included). Returns `summary`, `warnings`/`repairs`, or `index`/`stale`/`reload`. A video is placed with `file.placeImage`/`image.place` or an image fill, not opened as a document. |
| `save_file {path?}` | Save as `.figcraft`; a `.fig` path writes an experimental export copy and leaves the native path alone. |
| `undo` / `redo` | Step through history. |
| `pointer {kind, x, y, to?, steps?, tool?, shift?, alt?, cmd?, pressure?, pressureTo?}` | Mouse/pen gesture in page coordinates: click, double, drag, down, move, up, hover. |
| `key {key, shift?, alt?, cmd?}` | A shortcut or key as if typed on the canvas (custom bindings apply). |
| `type_text {text, id?}` | Type into the edit, or replace text layer `id`'s contents. |
| `inspect_ui {}` | Tool, view, status, panels, timings, windows. |
| `wait_for_changes {after?, timeoutMs?, topics?, limit?}` | Wait for new comment events; default 20 s, max 25 s. Headless returns immediately. |
| `agent_folders {}` | `{read_folder, write_folder, confined}`: where FigCraft opens/saves files for agents. The window's answer while open, otherwise the headless session's; `null` for a direction it may not use, `confined: false` for an `--attach` window with no roots. |

Resources: `figcraft://document`, `figcraft://commands`, `figcraft://comments`,
`figcraft://node/{id}`, `figcraft://command/{id}`. A copied layer link (`figcraft://node/12`) works
as an `id`/`ids` value. Prompts: `mobile_screen`, `design_system`, `landing_page`, `design_review`,
`prototype_flow`, `fix_comments`, `watch_comments`, `implement_design` — unchanged this tag.

Semantics an agent must respect:
- one mutation = one undo step; `batch` makes several steps one, all-or-nothing unless
  `onError: "continue"`;
- programmatic calls never open dialogs;
- attached calls are never auto-replayed after a transport failure — inspect before retrying;
- `screenshot {window: true}` needs a visible window; without `window` it renders the document;
- responses are bounded by `maxBytes` (default 8 MiB), 1 KiB reserved for `truncated`;
- headless text uses built-in plus system fonts; `--no-system-fonts` pins the built-ins.

## 6. The in-app agent

`docs/harness.md` is the contract; `crates/agent` is the crate.

- **Opening it:** the far-left rail's **Agent** tab (`LeftTab::Agent`); the window remembers the tab.
  The browser build has no Agent tab and stores no keys.
- **Connections:** *Use a subscription* runs an installed, signed-in `claude`, `codex` or `opencode`
  non-interactively and attaches FigCraft's MCP tools over a loopback HTTP endpoint
  (`crates/agent/src/mcp_http.rs`, bearer token, loopback only). *Use an API key* supports
  Anthropic Messages and OpenAI Completions dialects — OpenAI, OpenCode Zen/Go, OpenRouter,
  DeepSeek, Ollama, LM Studio. Connections live in `<settings folder>/agents.json`, mode **0600**
  on Unix because the file holds keys; env vars are not read.
- **Permissions:** **Ask** (default) runs canvas edits at once but asks before file, network,
  plugin, font and share actions; **Auto** runs everything. A denial returns a tool error. A confined
  app still confines writes. Every call runs with `agent: "FigCraft Agent"`, so comments are signed
  and the canvas shows the agent's avatar/outline.
- **Context:** the selection's `inspect.designContext` (or the page), the file's design system
  (`style.list`, `variable.list`, components) and pages/frames, each sent once per conversation and
  refreshed only when it changes. `@` names a layer; selection chips attach layers; images attach
  (≤6, scaled to 1568 px).
- **Skills:** five built-ins — Mobile app screen, Landing page, Design review, Design system setup,
  Dark mode — plus the person's Markdown skills in an `agent-skills` folder beside `agents.json`
  (`crates/agent/src/skills.rs`). The model loads one with `load_skill`.
- **Behaviour:** self-review screenshot after a canvas-changing turn (default on), ×1/×2/×3 variants,
  queued requests, Stop, token usage and optional cost estimate, chat history under
  `agent-chats` (`<slug>.ui.json` and `<slug>.context.json`), and an "Undo the answer" action.
- **Not a second tool set:** it implements `figcraft_mcp::Backend` over a channel to the UI thread,
  so tool calls become the same control requests the external MCP server sends. Window routing,
  screenshot admission, automation roots and command behaviour are identical.

## 7. File-access confinement

```sh
figcraft-cli mcp --headless --automation-read-root WORK/project --automation-write-root WORK/project/out
figcraft --control 7979 --automation-read-root WORK/project --automation-write-root WORK/project/out
figcraft-cli render in/doc.figcraft -o out/ok.png --automation-read-root in --automation-write-root out
figcraft --control 7979 --automation-read-root WORK/project --automation-write-root WORK/project/out \
    --automation-allow-server wss://figcraft.example.com/
```

- reads must be inside a read **or** write root; writes only inside a write root; everything else
  is refused and nothing is written (a `run` script file is a read too, so keep it inside a root);
- roots must be existing folders or the server/app stops at startup (as does any unknown app
  option, or an allowed server without a root / with a query);
- every engine file access goes through `crates/engine/src/automation/file_access.rs` (clippy
  forbids `std::fs` elsewhere in the engine);
- `--attach` plus roots is a usage error: the app does the confining;
- a confined headless MCP session needs both roots; `--automation-allow-server ws://…|wss://…`
  (repeatable) lets it **join, publish, share and reconnect** only on servers matching scheme, host,
  port and path prefix; hosting on this computer or the LAN, team libraries and plugin directories
  stay blocked. A server key goes in the publish address (`?key=…`) or `key`, never in the allowlist;
- the desktop app takes the same flag with its roots, and its window/control channel then reach
  only those servers; the in-app agent's allowed servers are the Preferences list instead;
- not confined: files named on the app's own command line at startup, and the app's own folders
  (preferences, recovery copies, installed plugins, system fonts).

## 8. Design context, asset handoff, visual compare

`design_context` (`inspect.designContext`) returns one object: `version`, `document`, `target`,
`nodes` (each with `explicit`, `derived`, `tokens`, `unsupported`, `code`, `children`/`childCount`),
`variables`, `styles`, `components`, `fonts`, `assets`, `responsive`, `missing`, `truncated`. Use it
before building so bound tokens and unsupported properties are known; do not convert values to CSS
yourself.

`export_assets` (`file.exportAssets`) writes to `dir` (or lists with `dryRun`): images as the bytes
the file holds (`source: "original"`; PNG, JPEG, GIF, WebP, TIFF and BMP are recognised, while
HEIC/AVIF and video fills are reported in `skipped`), vectors through SVG (`vector`), layers with
export settings through those settings (`rendered`). Names are the first 16 hex digits of SHA-256
plus extension. `adjustments` lists what the bytes do not include (filters, crop, rotation,
opacity). Up to 200 layers per call; fonts are never exported.

`compare_design` (`inspect.compare`) takes `image` (path), the target frame/component/instance,
optional `density` and `tolerance` (0–255, default 24), and returns viewport/capture sizes,
`changedPercent`, `differences` (at most 100, largest change first) and `truncated`.

## 9. Design review and contrast

| Command | What it does |
|---|---|
| `design.audit {scope?, ids?, rules?, minSeverity?, preset?, modes?, limit?}` | Read-only report: score, counts by severity, findings (`rule`, `severity`, `node`, `path`, `message`, `fixable`, `suggestion?`), `unchecked`, `truncated`. |
| `design.fix {scope?, ids?, rules?, preset?, exact?, limit?, dryRun?}` | Repairs `fixable` findings in one undo step; returns before/after score and counts. |
| `design.assert {scope?, ids?, rules?, preset?, modes?, failOn?, minScore?, limit?, allowSkipped?}` | Read-only CI gate: fails on a finding at/above `failOn` (default high), score below `minScore`, or an unchecked requested rule. |
| `design.configure {preset?, grid?, radii?, brand?, disabled?, reset?}` | Stores the file's review settings in one undo step. |
| `design.rules {}` | Lists the **26 rules** and **3 presets**. |
| `inspect.contrast {id, at?}` | WCAG ratio of a layer's fills against the nearest solid colour behind it; returns `{ratio, color, backdrop, text, needed: {AA, AAA}, passes}`; fails when no single colour can be compared. |

Presets: `recommended` (default; all rules except strict-only `color.accents` and
`layout.no-auto-layout`), `strict` (all), `accessibility` (contrast, gradient text, type floor,
text overflow, clipped content).

## 10. Documents, formats and media

`.figcraft` (zip) members, from `crates/format/src/lib.rs` and craft-libs `craft-figcraft-format`:

| Member | Content |
|---|---|
| `document.json` | `{format:"figcraft", version, kind?: "board", imageIndex:[…], …document}` — default-valued fields omitted. Mirrored layers and repeated vectors may be written as compact `mirror`/`vectorRef` records with a `vectors` table; legacy documents read unchanged. |
| `images/<sha256>` | Raw encoded image bytes (or a video file), stored, not deflated; read lazily with a bounded cache. |
| `thumbnail.png` | Optional |
| `versions/index.json`, `versions/<id>.json` | Version history, oldest first; snapshots may be kept as compressed single-entry zips and copied through on save. |
| `branches/index.json`, `branches/<id>/{base,head}.json`, `branches/<id>/versions/` | Branches |
| `library/manifest.json`, `library/document.json`, `library/images/<sha256>` | Present when published as a library |

Reading: a bare `document.json` also opens; structural problems are repaired and reported; a newer
`version` is refused; damaged version/library entries are skipped with a note. Writing: staging
file + one atomic rename, streaming save; images are copied from the old archive when untouched.
**The numeric caps** (versions, branches, member/document/unpack budget) are imported from
`craft-figcraft-format` at the pinned rev, so re-measure them there.

Format notes:
- `.fig`/`.jam` decode and REST mapping go through craft-libs `craft-fig`; import warnings surface
  in MCP `open_file`, CLI `note:` lines and the app's Import report.
- `.sketch`/`.penpot` containers go through craft-libs; the browser substitutes stub modules, so
  those two formats are desktop-only. **`.xd`** maps onto the REST importer and also works in the
  browser; components and prototype links are not read yet.
- SVG import goes through `crates/svg`/`craft-svg`; imported SVG layers use Scale constraints, so
  the drawing follows a frame resize. SVG export stays in this repo.
- **Images:** PNG, JPEG, WebP, GIF, TIFF, BMP, HEIC/HEIF (upright, via craft-heif), AVIF (via
  craft-video's AV1 decoder), plus 21 camera-raw extensions. HEIC/AVIF are desktop-only; raws are
  developed once to JPEG q95 and the raw is not kept.
- **Video fills:** MP4/MOV/M4V with an H.264 track (≤8192 px a side), kept as the file under `images/<sha256>`,
  painted as an image fill whose picture is the first frame; the presenter/preview plays it muted,
  looping, one frame at a time. GIF fills already played the same way. No WebM/HEVC/audio, no
  transport controls, no `.fig` video fills.
- `variable.export {format: "dtcg"}` writes DTCG 2025.10 groups/tokens with `$extensions` for modes,
  strings, booleans and scopes; `variable.import` reads DTCG and merges by collection/mode/name.
  `format: "uno"` writes a C# `ResourceDictionary` with Light/Dark theme dictionaries.
- **HTML prototype export:** `file.exportPrototypeHtml {path?, page?}` embeds each visible top-level
  frame as an image and click interactions as fragment links; other triggers, overlays, scrolling,
  variables and transitions are returned as `warnings`. It opens offline; the browser's own
  back/forward buttons work.

Export surfaces: `file.export` (png, jpg, svg, pdf, webp, xml, fig, penpot),
`file.exportLayers` (per export setting, Inspect assets, or `layout: flutter|ios|android`),
`file.exportFramesPdf`, `file.exportAssets`, `file.exportPrototypeHtml`. `convert` adds `.json`,
`.figcraft` and `.penpot` output; Save always writes the native archive.

## 11. Motion and animation

Ten `motion.*` commands edit a document's animation; the timeline UI is
`crates/ui-egui/src/motion/` (timeline, inspector, easing, clip popover), the model
`crates/doc/src/anim/motion/`, and the commands `crates/engine/src/cmd/animation.rs`.

| Command | Params |
|---|---|
| `motion.timeline {page?, duration?, fps?, loop?}` | A page's timeline; setting the defaults removes the page entry. |
| `motion.keyframe {ids?, property?, time?, value?, all?}` | Add a keyframe: the property's value at `time`, an explicit `value`, or `all` for every animated track. |
| `motion.keyframeMove {node, property, time, to}` | Move a key between its neighbours; returns the time it landed on. |
| `motion.keyframeDelete {node, property, time}` | Remove one key. |
| `motion.keyframeEase {node, property, time, ease}` | Set the easing of the segment starting at that key. |
| `motion.clip {ids?, kind, mode?, time?}` | Add a clip: kinds `Position`, `Scale`, `Rotation`, `Size`, `Opacity`; modes `In`, `Out`, `Custom`. |
| `motion.clipUpdate {node, id, clip}` / `motion.clipDelete {node, id}` | Replace/remove a clip. |
| `motion.track {node, property, visible?}` | Show/hide a track; hidden tracks keep keys but are ignored. |
| `motion.replace {node, motion}` | Replace a layer's whole motion (what a timeline drag computes). |

Values: `{"Scalar": n}`, `{"Vec2": [x, y]}` or a colour; properties are `Position`, `Scale`,
`Rotation`, `Width`, `Height`, `Opacity`, `Corner radius`, `Fill`, `Stroke`, `Stroke weight`,
`Shadow X`, `Shadow Y`, `Shadow blur`, `Shadow color`, `Layer blur` (15). Easings: 12 presets
(`Hold`, `Linear`, `Ease in/out/in and out`, back variants, `Gentle`, `Quick`, `Bouncy`, `Slow`)
plus custom bezier and custom spring (`elasticity`). Clips carry delay, duration, repeat and yoyo.
Playback is over the canvas preview only: no export, no prototype-player playback, no Smart Animate
from two states, no effects/gradient/text animation (`docs/target-app-parity.md` › 10).

## 12. Boards, code blocks, mind maps and link cards

A board is created with `file.newBoard`; `inspect_document` reports `kind: "board"`. Board commands
refuse on a design file (`board::NEEDS_BOARD`); prototyping/Developer Mode refuse on a board
(`board::NOT_ON_BOARDS`). **31 `board.*` commands.**

| Command | Params → result |
|---|---|
| `board.sticky {x, y, text?, color?, author?, parent?}` | → `{id, text}`; a 200-wide sticky whose height grows with its text. |
| `board.nextSticky {id?, side?, edit?}` | → `{id, text, connector?}`; same colour, placed beside the selected note or after a mind-map node. |
| `board.addConnected {id?, side?, at?, shape?, edit?}` | Next sticky/shape 80 units away, joined; `at: [x,y]` centres it there; `shape` picks the kind (the app's "+"-drop picker). |
| `board.shape {shape, x, y, width?, height?, text?, color?, parent?}` | → `{id, text}`; 23 shape kinds. |
| `board.connector {from, to, fromSide?, toSide?, fromAt?, toAt?, style?: straight\|elbow\|curved, startCap?, endCap?, label?}` | → `{id, label?}`; ends are layer ids or `{x, y}` points; elbows route around obstacles. |
| `board.codeBlock {x?, y?, language?, text?, width?, parent?, edit?}` | → block; 16 languages, 576 wide, height grows by lines, line-number gutter. |
| `board.setLanguage {id?, ids?, language}` | Change a block's language; syntax colouring follows. |
| `board.mindMap {x?, y?, text?, children?, parent?, edit?}` | Root + up to 20 children on curved branches. |
| `board.mindMapAdd {id?, relation?: child\|sibling, text?, edit?}` | Add a node; the map relayouts. |
| `board.mindMapLayout {id?, layout: right\|left\|both\|down}` | Sides of the first node the map grows on, or a top-down org chart. |
| `board.mindMapOutline {id?}` | → `{rows: [{id, depth, text}]}`: the map as an indented list. |
| `board.mindMapMove {id, parent?, index?}` | Reparent/reorder a node; the map relayouts in outline order. |
| `board.link {url, x?, y?, parent?}` | A link card; `board.linkPreview {id?}` reads title/site/picture (desktop, ≤10 s, ≤4 MB, no cookies); `board.openLink {id?}` asks the app to open it. |
| `board.ink`, `tool.pens`, `tool.inkLasso`, `tool.eraser {mode?: stroke\|point, size?}`, `board.label`, `board.stamp`, `board.table`/`tableEdit` (row/column resize), `board.grid`, `board.setColor`/`setStyle`, `board.reattach`/`reshape`, `board.template(s)`, `board.timer`/`vote` | Board tools and facilitation. |

Mind-map layout (`crates/doc/src/board_mindmap.rs`): children stand in one column 88 units right of
the widest node of the parent's column, 48 apart, centred; `both` splits the first node's children
half right/half left (ties go right); `down` is an org chart with right-angled lines. Caps: 2,000
nodes, depth 64. Still missing: `+` handles on nodes, drag-to-detach, board music/audio, `.jam`
export (`docs/boards-parity.md`).

Board keys: Q sticky, B shapes, X connector, M marker, U highlighter, E eraser, W stamp,
`` ` `` code block, Cmd/Ctrl+Enter mind-map child, Shift+Cmd/Ctrl+Enter sibling/next sticky,
Tab/Shift+Tab siblings.

```json
[
  {"command": "file.newBoard", "params": {"name": "Retro"}},
  {"command": "board.sticky", "params": {"x": 0, "y": 0, "text": "Went well", "color": "green"}},
  {"command": "board.sticky", "params": {"x": 240, "y": 0, "text": "To improve", "color": "pink"}},
  {"command": "board.connector", "params": {"from": {"$step": 1}, "to": {"$step": 2}, "style": "elbow"}}
]
```

## 13. Data fill, text fitting and icons

`data.fill {id, rows, gap?, formats?, dir?, format?, scale?}` repeats a frame once per row in one
undo step; each key of a row names a layer in the copy, a string sets its text, and
`{text?, fill?, visible?}` sets more. `formats: [{name?, width, height}]` makes every row once per
size; `dir` exports each copy after the edits land. Returns `{ids, missing, files?, errors?}`
(`crates/engine/src/content/datafill.rs`).

`text.fit {ids?, maxLines?, minSize?, orphans?}` gives fixed-width text the largest font size that
stays within `maxLines` and its box; it avoids one-word last lines and never grows text
(`crates/engine/src/content/textfit.rs`). `text.calculate {ids?}` replaces expression text with its
value (variables read in the layer's modes); `text.usedFonts` compares the file's recorded fonts
with the faces on this machine.

**Icon libraries** (desktop): `icons.libraries` lists the openly licensed sets FigCraft can
download (Phosphor Icons and Bootstrap Icons, MIT), whether each is downloaded and whether
downloading is allowed. `icons.download {library}` fetches a pinned, checksum-verified npm archive
(only after the person allowed it in the Icons tab). `icons.search {query?, library?, variant?,
limit?}` finds icons; `icons.insert {library, name, variant?, size?, color?, x?, y?}` places one as
a frame of vector layers (`crates/engine/src/icons.rs`, `docs/mcp.md` › Icon libraries).

## 14. Live sessions and the server (preview)

**23 `collab.*` commands.** The headless MCP session and the attached app can host, join and
publish; the one-shot `run` cannot (no network link). The web build can join and publish, but not
host on the local network.

| Group | Commands |
|---|---|
| Host/join/share | `collab.host` (port 47900 default, `bind: local\|lan\|IP`), `collab.share {via?, access?, server?, name?, port?, bind?}` (`access`: edit/comment/view), `collab.join {code\|link}`, `collab.reconnect`, `collab.stop`, `collab.leave` |
| Publishing/managing | `collab.publish`, `collab.serverInfo`, `collab.serverFiles {server, key?}`, `collab.manageFile`, `collab.files`, `collab.openFile`, `collab.forgetFile`, `collab.recoverFile`, `collab.report` |
| Presence/inspection | `collab.peers`, `collab.diff`, `collab.follow`, `collab.spotlight`, `collab.removePerson`, `collab.cursor`, `collab.cursorChat` |
| App-level | `collab.registerLinks {on?}` |

Shared branches sync to peers that announce the `branches` capability. A host others reach
off-loopback serves pinned TLS with a per-session Ed25519 certificate, and join links carry its
SHA-256; a join-code share on the local network stays plain `ws://`. **Caution:** `collab.share`
with `via: "online"` (its default) publishes the document to a server other people run.

`figcraft-server` (a Linux release asset; developer builds with `cargo build --release -p
figcraft-server`) has `serve` (default), `key [--rotate]`, `check`, `healthcheck`, `files
[list|add|remove]`, `links list|create|revoke`, `plugins [list|remove]`, `reports`,
`block-ip`/`unblock-ip`/`blocked` (`apps/figcraft-server/src/cli.rs`, `docs/server.md`). Every
setting can also come from a `FIGCRAFT_SERVER_*` environment variable; `packaging/server/` ships a
Caddyfile, `docker-compose.yml` and an install script. Config includes `listen`, `data`,
`public_url`, storage/connection/people/plugin limits, `open_publish`, `team_files`
(`view`/`comment`/`edit`) and `team_publish` for a team workspace, plus per-address limits
(`apps/figcraft-server/src/config.rs`). Files on the default public server are kept 14 days
unopened; the desktop app connects over `wss://` with verified certificates (`FIGCRAFT_CA_FILE` for
a private authority).

## 15. Recipes that match the semantics

Build a screen headlessly, audit it, then check the round trip:

```json
[
  {"command": "file.newFromTemplate", "params": {"template": "mobile-app"}},
  {"command": "frame.create", "params": {"preset": "iPhone 16", "x": 0, "y": 0, "name": "Home"}},
  {"command": "node.create", "params": {"type": "text", "parent": {"$step": 1}, "x": 24, "y": 64,
    "text": "Welcome", "props": {"fontSize": 32, "fontStyle": "Bold"}}}
]
```

```sh
figcraft-cli run build.json --out home.figcraft
figcraft-cli run audit.json --in home.figcraft --out checked.figcraft   # design.audit then design.fix
figcraft-cli export checked.figcraft -o out/ --format png --scale 2
figcraft-cli diff home.figcraft checked.figcraft                        # exit 1 on a count change
figcraft-cli export checked.figcraft -o icons/ --layout ios
figcraft-cli info checked.figcraft --json
```

Read a design once, hand off assets and verify a browser capture:

```json
{"id":1,"method":"engine.execute","params":{"command":"inspect.designContext","params":{"scope":"page"}}}
{"id":2,"method":"engine.execute","params":{"command":"file.exportAssets","params":{"dir":"out/assets"}}}
{"id":3,"method":"engine.execute","params":{"command":"inspect.compare","params":{"id":2,"path":"out/build.png","tolerance":24}}}
{"id":4,"method":"document.inspect","params":{"depth":3}}
```

Animate a card, then export the prototype:

```json
[
  {"command": "motion.timeline", "params": {"duration": 1200, "fps": 60, "loop": false}},
  {"command": "motion.keyframe", "params": {"ids": [12], "property": "Opacity", "time": 0, "value": {"Scalar": 0}}},
  {"command": "motion.keyframe", "params": {"ids": [12], "property": "Opacity", "time": 400, "value": {"Scalar": 1}}},
  {"command": "motion.keyframeEase", "params": {"node": 12, "property": "Opacity", "time": 0, "ease": "Bounce"}},
  {"command": "file.exportPrototypeHtml", "params": {"path": "out/prototype.html"}}
]
```

Use `document.inspect`/`get_node` after every batch, and `screenshot`/`ui.render` before declaring
a design done. A failed command is not a partial success: check `ok`, then inspect the document.
`.fig`/`.penpot`/XML exports: add `--strict` when an omission must fail the run.
