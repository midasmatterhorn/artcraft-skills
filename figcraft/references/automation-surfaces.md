# FigCraft automation surfaces — operational detail

Load this when a job is bigger than a couple of command calls. Re-checked at tag **v0.19.0**
(commit `929ccc1e7596bedc6f93b7b1496ec045648ecfc7`, 2026-12-03): **670 registered command specs**,
**10** CLI subcommands, **24** MCP tools, **3 resources + 2 templates + 8 prompts**, **18** app
control methods (now token-authenticated), **27** locales, plugin API **7**. Repo-relative paths
only; no machine paths are named.

## 1. Three ways in, one command registry

Every user-visible behaviour is a command in `crates/engine/src/cmd/*` (plus the area modules) with
an id, label, parameter docs and an undo flag (`spec!` macro in `crates/engine/src/cmd.rs`). The
menus, shortcuts, Actions palette, CLI, control channel, MCP server and WASM plugins all dispatch
the same ids (`docs/architecture.md` › Commands). This tag registers **670 specs** (671 textual
`spec!(` sites; one is the macro's doc comment) in **501** sites under `crates/engine/src/cmd/`.
The generated checklist (`docs/parity-checklist.md`, 2026-11-29) reports **670 commands** and
**215 / 215 menu items**; `docs/target-app-parity.md` › Headline still carries the stale 212/212.

New at this tag: `design.*` (5), `inspect.compare`,
`inspect.designContext`, `file.exportAssets`, `responsive.*` (3), `board.codeBlock`,
`board.setLanguage`, `tool.codeBlock`, `tool.ink`, `tool.mindMap`, `tool.annotation`,
`layers.reparent`, `page.setOpening`, `proto.link`, `variable.move`, `variable.sort`,
`component.createSet`, `codeConnect.list`, `pref.invertZoom`.

The Dev Mode code generators live in `crates/engine/src/dev/` (`codegen.rs`,
`codegen/{arkui,compose,css,flutter,html,swift,uno}.rs`, `{tailwind,component_codegen}.rs`).

Discovery, in order of usefulness to an agent:

```sh
figcraft-cli commands --filter component      # id, label, params, shortcut, * = undoable
figcraft-cli commands --json --filter style   # {id, label, params, menu, shortcut, undoable}
figcraft-cli commands --json | wc -l          # the live count of your build
```

MCP equivalents: `list_commands {filter}` and the resource `figcraft://command/<id>`.

## 2. `figcraft-cli`

Not inside the macOS `.app` (only the Linux AppImage bundles it as `FigCraft.AppImage cli …`); macOS
releases ship the universal `figcraft-cli-0.19.0-macos-universal.zip` (97.0 MB, 101,751,434 bytes,
SHA-256 `435a282994cbcdb35d6dfbf9d52e303fce7b3ab47ed21b8759723704d1a546e7`), which the *Getting the
CLI* section in `SKILL.md` fetches, checksum-verifies against `SHA256SUMS.txt` and installs into
`~/.local/bin`. `cargo build --release -p figcraft-cli` → `target/release/figcraft-cli` is a
developer path only.

Ten subcommands plus `help` / `--help` / `-h` and `--version` / `-V` / `version`
(`apps/figcraft-cli/src/main.rs`, `lib.rs`, `args.rs`):

| Subcommand | Notes |
|---|---|
| `info <file> [--json]` | Pages, node counts, top-level frames, styles/variables/images. Repairs and import warnings go to stderr as `note:` lines (`notes` in JSON). `missingFonts: [{family, layers}]`. |
| `export <file> -o <out> [--format png\|jpg\|svg\|webp\|pdf\|xml\|fig\|penpot] [--scale N] [--page NAME] [--node ID\|NAME] [--bleed LENGTH] [--crop-marks] [--bleed-marks] [--cmyk] [--vd-compat bestEffort\|exact\|ignore] [--strict]` | `-o` directory → one file per top-level frame; an image extension or `--node` → one file. Format = `--format`, else extension, else png. `--scale` max 64. PDF bleed ≤2 in. `--strict` refuses `.fig`/`.penpot`/XML output that would omit or change content (exit 1, nothing written). **No `--color-profile`/`--quality` flag.** |
| `convert <in> <out> [--in-place] [--strict]` | Format by extension, both ways. In: `.figcraft`, `.penpot`, `.json` (FigCraft or REST), `.fig`, `.jam` (content-sniffed; not in CLI help), `.sketch`, `.svg`, `.png/.jpg/.jpeg/.webp/.gif/.tif/.tiff/.bmp`, camera raw. Out: `.figcraft`, `.json`, `.svg`, `.png/.jpg/.webp`, `.pdf`, `.fig`, `.penpot`. `--in-place` allows OUT = IN. |
| `render <file> -o <out> [--scale N] [--page NAME]` | Whole page with background, as png/jpg/webp; large pages scale down to fit 16384 px. |
| `run <script.json\|script.jsonl> [--in <file>] [--out <file>] [--in-place] [--strict]` | Headless command script; one JSON result line per step; all-or-nothing, one undo step. No network: cannot host or join live sessions. |
| `commands [--json] [--filter TEXT]` | The command catalog. |
| `mcp [--attach PORT\|HOST:PORT] [--headless] [--timeout SECONDS] [--automation-allow-server URL]… [--automation-read-root DIR]… [--automation-write-root DIR]…` | MCP on stdio. Without `--attach`/`--headless`, routes to the open app through the ArtCraft Launcher's agents switch, else headless. `--attach` refuses the automation roots (the app confines itself) and reads the port's token file; `--timeout` 1–600 s; `--headless` forbids `--attach`. |
| `connect publish <file> [--mappings figcraft.connect.json] [--dry-run]` | Applies a code repository's component mappings to a design file and saves it in place; `--dry-run` reports only. |
| `plugin publish <folder> --server ws://host:port/[?key=KEY] [--key]` | Publishes a plugin folder to a `figcraft-server` directory; the key comes from the address or `FIGCRAFT_SERVER_KEY` (never printed). |
| `perf [--layers N[,N…]] [--instances N[,N…]]` | Synthetic benchmark tables; layer sizes clamp to 10–2,000,000. |

Flags, exhaustively: `--json` (info, commands), `--format`/`--scale`/`--page`/`--node`/`-o`/`--out`/
`--bleed`/`--crop-marks`/`--bleed-marks`/`--cmyk`/`--vd-compat`/`--strict` (export), `--in-place`/
`--strict` (convert, run), `-o`/`--out`/`--scale`/`--page` (render), `--in`/`--out` (run),
`--filter` (commands), `--attach`/`--headless`/`--timeout`/`--automation-allow-server` (mcp),
`--server`/`--key` (plugin publish), `--mappings`/`--dry-run` (connect publish),
`--layers`/`--instances` (perf), the two automation roots (info/export/convert/render/run/mcp),
`--no-system-fonts` everywhere, and global `--help`/`-h` and `--version`/`-V`.

Every subcommand accepts `--no-system-fonts` (or `FIGCRAFT_NO_SYSTEM_FONTS=1`) for machine-identical
text layout. Exit code 2 = bad arguments (usage printed), 1 = failure, 0 = success. `--help` / `-h`
may appear anywhere among a subcommand's options and exits 0, even after a bad option.

`info`, `export`, `convert`, `render`, `run` and `mcp` also take `--automation-read-root DIR` /
`--automation-write-root DIR` (repeatable; folders must exist) and confine every file that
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
`apps/figcraft/src/control_server.rs` (socket: `MAX_LINE` 32 MiB, `MAX_IN_FLIGHT` 64 MiB,
`MAX_CONNECTIONS` 8, `MAX_QUEUED_REQUESTS` 8, 60 s default wait, 600 s maximum). Documented in
`docs/control-protocol.md`. **18 methods** in the app, matching the 18 sections the protocol doc
lists: `events.poll` is answered by the socket layer itself (no UI thread, no request slot, works
while minimised), not only by the MCP bridge as it was before v0.19.0.

**Authentication (new at v0.19.0).** Each launch makes a random token and writes it to a file only
the user can read: `<settings folder>/control/<port>.token` for `--control PORT`
(`FIGCRAFT_CONTROL_DIR` names another folder), `<settings folder>/agent-control.token` for the port
the ArtCraft Launcher's agents switch opens (named, with the port, in `agent-connection.json`).
`FIGCRAFT_CONTROL_TOKEN` sets it instead. A connection's **first request must carry `"token"`**;
later requests may. A wrong or missing token, or a connection that sends nothing for 5 s, gets an
error and is closed before anything is queued. The port is bound before the file is written, so a
second launch on a taken port leaves the running app's token alone.

Limits that matter to a client:
- request line ≤ 32 MiB before the newline; all connections together hold ≤ 64 MiB of request
  lines; a line past either is refused and its connection closed;
- at most 8 connections and 8 queued requests per queue; a full queue answers
  `control request queue is full`;
- default wait 60 s; a request may set `timeoutMs` beside `id`/`method` (up to 600,000). A timed-out
  request says whether it was dropped unrun or is still running;
- methods that need a **drawn** frame (`ui.screenshot`, `ui.input`) wait for one, while every state
  method (`engine.execute`, `document.inspect`, `node.get`, `ui.inspect`, `ui.pointer`, `ui.key`,
  `ui.type`, `ui.set`, `ui.render`, `window.list`, `events.poll`) keeps working while minimised.
  `window.new` on a minimised or hidden window is refused at once; `ui.render` draws without it.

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
| `ui.inspect` | `{}` → panels, tool, canvas work/latency, presenter/preview, import report, focus region + control name, `uiScale`, windows, annotations/codeLinks/measurements. |
| `ui.pointer` | `{kind, x, y \| sx, sy, to?, steps?, shift?, alt?, cmd?, ctrl?, pressure?, pressureTo?}` — mouse/pen gesture with the current tool. |
| `ui.key` | `{key, shift?, alt?, cmd?, ctrl?}` — a key or shortcut as if typed on the canvas. |
| `ui.type` | `{text}` — type into the text editor. |
| `ui.input` | `{events}` — raw window events: move/down/up/key/text/scroll/leave, holds, gamepad. Needs a drawn frame. |
| `ui.menu.invoke` | `{id}` — invoke a menu item by command id. |
| `ui.set` | Panel/mode switches: tabs, theme, home, Actions palette, variables editor, layer filter, style picker, prototype editor, context menu, comments, Developer Mode compare, plugins, export preview, colour-profile dialog, and more. Returns the new `ui.inspect`. |
| `ui.screenshot` | `{path?}` → PNG of the whole window with UI chrome; without `path`, base64 `{format,width,height,data}`. Needs a visible window. |
| `ui.render` | `{path?, scale?, ids?, document?}` → PNG of the document without UI chrome; works without a visible window. |
| `window.new` | `{path?, index?}` → `{window}`; moves an open file or opens a path/new file. Browser builds keep one window. |
| `window.list` | `{}` → every window with tabs, active file and focus. |
| `window.focus` | `{id}` → bring a window forward; later requests go there. |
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

**In the browser.** `window.figcraft` is installed only with `?control` and offers the shared
`craft-web-api` functions — `request`, `execute`, `commands`, `docInspect`, `uiInspect`,
`screenshot` — plus FigCraft's `inspect` (alias of `docInspect`), `openFile(name, bytes)`,
`captureDownloads(on)`, `files()` and `readFile(name)`. Replies settle promises; a call the app does
not answer within 30 s rejects and is cancelled if it had not started
(`apps/figcraft-web/src/api.rs`, `docs/control-protocol.md`).

## 4. MCP server

Speaks newline-delimited JSON-RPC 2.0 over stdio (protocol `2025-06-18`; `2025-03-26` and
`2024-11-05` accepted). Incoming lines are capped at 32 MiB. **24 tools**, three resources plus two
templates, eight prompts (`crates/mcp/src/tools.rs` `TOOL_NAMES`,
`crates/mcp/src/{resources,prompts,server}.rs`; `docs/mcp.md`).

Routing:
- `figcraft-cli mcp` — while the ArtCraft Launcher's *Settings › AI agents* switch names FigCraft,
  each call goes to the open window (started when closed) through `agent-connection.json`; otherwise
  headless.
- `figcraft-cli mcp --headless` — in-process session, no window, both automation roots required.
- `figcraft-cli mcp --attach <port|host:port>` — drives the running app; reads the token file for a
  loopback port (or `FIGCRAFT_CONTROL_TOKEN`).

Client config (substitute your own absolute path):

```json
{"mcpServers": {"figcraft": {"command": "<path to figcraft-cli>", "args": ["mcp"]},
                "figcraft-app": {"command": "<path to figcraft-cli>", "args": ["mcp", "--attach", "7979"]}}}
```

| Tool | What it does |
|---|---|
| `list_commands {filter?}` | Every command: id, label, menu, shortcut, undoable, params doc. |
| `run_command {command, params}` | Run any command. One undo step for a mutation; failure leaves the document unchanged. No dialogs. |
| `batch {commands:[{command,params,as?}], label?, onError?}` | Several commands as one undo step; `{"$step": n}` or `{"$ref": name}` references earlier results. |
| `create_node {type, x?, y?, width?, height?, parent?, index?, name?, text?, path?, props?, children?}` | Create a frame, rectangle, ellipse, polygon, star, line, arrow, text, vector, section, component or slice; nested `children` in the same undo step. |
| `set_properties {ids?, props}` | `node.set` on layers: geometry, fills, strokes, effects, radius, auto layout, sizing, constraints, masks, `devStatus`, `textDirection`, text, `pluginData`. |
| `inspect_document {depth?, allPages?, fields?, outline?, maxBytes?, document?}` | The document as JSON; `maxBytes` caps the message (default 8 MiB), large trees report `truncated`. |
| `get_node {id, depth?, offset?, fields?, outline?, maxBytes?}` | One layer as JSON; `offset` reads children that did not fit. |
| `design_context {ids?, scope?, depth?, maxNodes?, maxBytes?}` | Everything needed to build a design in one read — explicit/derived values, tokens, unsupported properties, code, assets, stated responsive versions. |
| `export_assets {ids?, dir?, dryRun?}` | Write the selection's original images, SVG vectors and export-setting renders into `dir`, named by content hash. |
| `compare_design {image, id?, density?, tolerance?}` | Compare a capture of the built page with a frame/component/instance. |
| `component_mappings {ids?, unmapped?, root?}` | Which code component each design component maps to; snippet, properties, values needing translation. |
| `sync_mappings {direction: import\|export, path?}` | Apply a code repository's `figcraft.connect.json` or write the design's mappings to it. |
| `select {ids}` | Replace the selection (`[]` deselects). |
| `export {ids?, format?, scale?\|size?, path?, bleed?, cropMarks?, bleedMarks?, cmyk?, contentsOnly?, includeBoundingBox?, svgOutlineText?, svgIdAttribute?, svgSimplifyStroke?, vdCompat?, colorProfile?, quality?}` | png/jpg/svg/webp/pdf/xml, or `fig` (whole file, experimental). `colorProfile` sameAsFile/srgb/displayP3; `quality` JPG 1–100 (default 90); SVG/PDF/XML always sRGB. Penpot export is `file.export {format: "penpot"}`. |
| `screenshot {ids?, scale?, maxSize?, window?}` | PNG of the page/layers scaled to fit `maxSize` (default 1600). `window: true` captures the attached app window. |
| `open_file {path, variables?, reload?}` | Open `.figcraft`, `.penpot`, `.json`, `.fig`/`.jam`, `.sketch`, `.svg` or an image (including camera raw). Returns `summary`, `warnings`/`repairs`, or `index`/`stale`/`reload`. |
| `save_file {path?}` | Save as `.figcraft`; a `.fig` path writes an experimental export copy and leaves the native path alone. |
| `undo` / `redo` | Step through history. |
| `pointer {kind, x, y, to?, steps?, tool?, shift?, alt?, cmd?, pressure?, pressureTo?}` | Mouse/pen gesture in page coordinates: click, double, drag, down, move, up, hover. |
| `key {key, shift?, alt?, cmd?}` | A shortcut or key as if typed on the canvas. |
| `type_text {text, id?}` | Type into the edit, or replace text layer `id`'s contents. |
| `inspect_ui {}` | Tool, view, status, panels, timings, windows. |
| `wait_for_changes {after?, timeoutMs?, topics?, limit?}` | Wait for new comment events; default 20 s, max 25 s. Headless returns immediately. |

Resources: `figcraft://document`, `figcraft://commands`, `figcraft://comments`,
`figcraft://node/{id}`, `figcraft://command/{id}`. Prompts: `mobile_screen`, `design_system`,
`landing_page`, `design_review`, `prototype_flow`, `fix_comments`, `watch_comments`,
`implement_design` — each returns a step-by-step plan naming tools and verification; most now end
with a `design.audit` pass and a `screenshot`.

Semantics an agent must respect:
- one mutation = one undo step; `batch` makes several steps one, all-or-nothing unless
  `onError: "continue"`;
- programmatic calls never open dialogs;
- attached calls are never auto-replayed after a transport failure — the error says the operation
  may already have completed, so inspect before retrying;
- `screenshot {window: true}` needs a visible window; without `window` it renders the document;
- responses are bounded by `maxBytes` (default 8 MiB), 1 KiB reserved for `truncated`;
- headless text uses built-in plus system fonts; `--no-system-fonts` pins the built-ins.

## 5. File-access confinement

```sh
figcraft-cli mcp --automation-read-root WORK/project --automation-write-root WORK/project/out
figcraft --control 7979 --automation-read-root WORK/project --automation-write-root WORK/project/out
figcraft-cli render in/doc.figcraft -o out/ok.png --automation-read-root in --automation-write-root out
```

- reads must be inside a read **or** write root; writes only inside a write root; everything else
  is refused and nothing is written;
- roots must be existing folders or the server/app stops at startup (as does any unknown app
  option);
- every engine file access goes through `crates/engine/src/automation/file_access.rs` (clippy
  forbids `std::fs` elsewhere in the engine);
- `--attach` plus roots is a usage error: the app does the confining;
- a confined headless MCP session needs both roots; `--automation-allow-server ws://…|wss://…` lets
  it join collaboration links only from those servers;
- not confined: files named on the app's own command line at startup, and the app's own folders.

## 6. Design context, asset handoff, visual compare

`design_context` (`inspect.designContext`) returns one object: `version`, `document`, `target`,
`nodes` (each with `explicit`, `derived`, `tokens`, `unsupported`, `code`, `children`/`childCount`),
`variables`, `styles`, `components`, `fonts`, `assets`, `responsive`, `missing`, `truncated`. Use it
before building so bound tokens and unsupported properties are known; do not convert values to CSS
yourself.

`export_assets` (`file.exportAssets`) writes to `dir` (or lists with `dryRun`): images as the bytes
the file holds (`source: "original"`), vectors through SVG (`vector`), layers with export settings
through those settings (`rendered`). Names are the first 16 hex digits of SHA-256 plus extension;
each file is reused unless its bytes differ. `adjustments` lists what the bytes do not include
(filters, crop, rotation, opacity). Up to 200 layers per call; fonts are never exported.

`compare_design` (`inspect.compare`) takes `image` (path), the target frame/component/instance,
optional `density` and `tolerance` (0–255, default 24), and returns viewport/capture sizes,
`changedPercent`, `differences` (at most 100, largest change first) and `truncated`.

## 7. Design review

| Command | What it does |
|---|---|
| `design.audit {scope?, ids?, rules?, minSeverity?, preset?, modes?, limit?}` | Read-only report: score, counts by severity, findings (`rule`, `severity`, `node`, `path`, `message`, `fixable`, `suggestion?`), `unchecked`, `truncated`. |
| `design.fix {scope?, ids?, rules?, preset?, exact?, limit?, dryRun?}` | Repairs `fixable` findings in one undo step; returns before/after score and counts. Content, naming and gradients are left alone. |
| `design.assert {scope?, ids?, rules?, preset?, modes?, failOn?, minScore?, limit?, allowSkipped?}` | Read-only CI gate: fails on a finding at/above `failOn` (default high), score below `minScore`, or an unchecked rule it asked for. |
| `design.configure {preset?, grid?, radii?, brand?, disabled?, reset?}` | Stores the file's review settings in one undo step. |
| `design.rules {}` | Lists the 26 rules (id, severity, fixable, description, presets) and 3 presets. |

Presets: `recommended` (default; all rules except strict-only `color.accents` and
`layout.no-auto-layout`), `strict` (all), `accessibility` (contrast, gradient text, type floor,
text overflow, clipped content).

## 8. Documents and formats

`.figcraft` (zip) members, from `crates/format/src/lib.rs` and craft-libs `craft-figcraft-format`:

| Member | Content |
|---|---|
| `document.json` | `{format:"figcraft", version, kind?: "board", imageIndex:[{hash,width,height}], …document}` — default-valued fields omitted |
| `images/<sha256>` | Raw encoded image bytes (stored, not deflated) |
| `thumbnail.png` | Optional |
| `versions/index.json`, `versions/<id>.json` | Version history, oldest first |
| `branches/index.json`, `branches/<id>/{base,head}.json`, `branches/<id>/versions/` | Branches |
| `library/manifest.json`, `library/document.json`, `library/images/<sha256>` | Present when published as a library |

Reading: a bare `document.json` also opens; structural problems are repaired and reported; a newer
`version` is refused; damaged version/library entries are skipped with a note. Writing: staging file
+ one atomic rename. **The numeric caps** (versions, branches, member/document/unpack budget) are
now imported from `craft-figcraft-format` at the pinned rev, so re-measure them there.

Format notes:
- `.fig`/`.jam` decode and REST mapping go through craft-libs `craft-fig`; import warnings surface
  in MCP `open_file`, CLI `note:` lines and the app's Import report.
- `.sketch`/`.penpot` containers go through craft-libs; the browser substitutes stub modules, so
  those two formats are desktop-only.
- SVG import goes through `crates/svg`/`craft-svg`; SVG export stays in this repo.
- Camera raw (21 extensions) is developed once on desktop; the browser only recognises it.
- `variable.export {format: "dtcg"}` writes DTCG 2025.10 groups/tokens with `$extensions` for modes,
  strings, booleans and scopes; `variable.import` reads DTCG and merges by collection/mode/name.

Export surfaces: `file.export` (png, jpg, svg, pdf, webp, xml, fig, penpot),
`file.exportLayers` (per export setting or Inspect assets), `file.exportFramesPdf`,
`file.exportAssets` (content-hashed handoff). `convert` adds `.json`, `.figcraft` and `.penpot`
output; Save always writes the native archive.

## 9. Boards, code blocks and mind maps

A board is created with `file.newBoard`; `inspect_document` reports `kind: "board"`. Board commands
refuse on a design file (`board::NEEDS_BOARD`); prototyping/Developer Mode refuse on a board
(`board::NOT_ON_BOARDS`).

| Command | Params → result |
|---|---|
| `board.sticky {x, y, text?, color?, author?, parent?}` | → `{id, text}`; a 200-wide sticky whose height grows with its text. |
| `board.nextSticky {id?, side?, edit?}` | → `{id, text, connector?}`; same colour, placed beside the selected note or after a mind-map node. |
| `board.shape {shape, x, y, width?, height?, text?, color?, parent?}` | → `{id, text}`; 23 shape kinds. |
| `board.connector {from, to, fromSide?, toSide?, style?: straight\|elbow\|curved, startCap?, endCap?, label?}` | → `{id, label?}`; ends are layer ids or `{x, y}` points. |
| `board.addConnected {id?, side?, edit?, at?}` | Next sticky/shape 80 units away, joined. |
| `board.codeBlock {x?, y?, language?, text?, width?}` | → block; 16 languages, 576 wide, height grows by lines, minimum four. |
| `board.setLanguage {id?, language}` | Change a block's language; syntax colouring follows. |
| `board.mindMap {x?, y?, text?, children?, parent?, edit?}` | Root + up to 20 children on curved branches. |
| `board.mindMapAdd {id?, relation?: child\|sibling, text?, edit?}` | Add a node; the map relayouts. |
| `board.ink`, `board.label`, `board.stamp`, `board.table`/`tableEdit`, `board.grid`, `board.setColor`/`setStyle`, `board.reattach`/`reshape`, `board.template(s)`, `board.timer`/`vote` | Board tools and facilitation. |

Mind-map layout (`crates/doc/src/board_mindmap.rs`): children stand in one column 88 units right of
the widest node of the parent's column, 48 apart, centred; a touched map relayouts from its first
node. Caps: 2,000 nodes, depth 64. Missing: `+` handles, detaching by drag, left-side creation, map
outline, `.jam` import.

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

## 10. Data fill and text fitting

`data.fill {id, rows, gap?, formats?, dir?, format?, scale?}` repeats a frame once per row in one
undo step; each key of a row names a layer in the copy, a string sets its text, and
`{text?, fill?, visible?}` sets more. `formats: [{name?, width, height}]` makes every row once per
size; `dir` exports each copy after the edits land. Returns `{ids, missing, files?, errors?}`
(`crates/engine/src/content/datafill.rs`).

`text.fit {ids?, maxLines?, minSize?, orphans?}` gives fixed-width text the largest font size that
stays within `maxLines` and its box; it avoids one-word last lines and never grows text
(`crates/engine/src/content/textfit.rs`).

```json
{"command": "data.fill", "params": {"id": 80, "dir": "out/carousel", "rows": [
  {"name": "01-cover", "Headline": "Your site in 7 days", "Badge": {"visible": true}},
  {"name": "02-proof", "Headline": "Lighthouse 100, under a second", "Badge": {"visible": false}}
]}}
```

## 11. Live sessions from a script (`collab.*`)

**22 `collab.*` commands.** The headless MCP session and the attached app can host, join and
publish; the one-shot `run` cannot (no network link). The web build can join and publish, but not
host on the local network.

| Group | Commands |
|---|---|
| Host/join/share | `collab.host` (port 47900 default, `bind: local\|lan\|IP`), `collab.share {via?, access?, server?, name?, port?, bind?}` (`access`: edit/comment/view), `collab.join {code\|link}`, `collab.reconnect`, `collab.stop`, `collab.leave` |
| Publishing | `collab.publish`, `collab.serverInfo`, `collab.manageFile`, `collab.files`, `collab.openFile`, `collab.forgetFile`, `collab.recoverFile`, `collab.report` |
| Presence/inspection | `collab.peers`, `collab.diff`, `collab.follow`, `collab.spotlight`, `collab.removePerson`, `collab.cursor`, `collab.cursorChat` |
| App-level | `collab.registerLinks {on?}` |

Shared branches sync to peers that announce the `branches` capability; a merge goes out as one
ordinary batch on main. A host others reach off-loopback serves pinned TLS with a per-session
Ed25519 certificate, and join links carry its SHA-256; a join-code share on the local network stays
plain `ws://`. Sessions reconnect until leave, and offline edits merge on rejoin.

**Caution:** `collab.share` with `via: "online"` (its default) publishes the document to a server
other people run. Only call it when sharing is the request; prefer `collab.host` for a demo. Codes
and links are the only access; there are no accounts, and the server stores files unencrypted.

## 12. Server (preview)

`figcraft-server` (built with `cargo build --release -p figcraft-server`, a developer path only;
releases ship a Linux build) has subcommands `serve` (default), `key [--rotate]`, `check`,
`files`/`remove`, `links`/`create`/`revoke`, `plugins`, `reports`, `block-ip`/`unblock-ip`/`blocked`
(`apps/figcraft-server/src/cli.rs`, `docs/server.md`). The repo also ships
`packaging/server/{Caddyfile,caddy-test.sh}` for a TLS reverse proxy.

Config keys include `listen`, `data`, `public_url`, `max_files`, `max_file_mb`, `max_links`,
`max_connections`, `max_people`, `compact_after`/`compact_mb`, `max_plugins`/`max_plugin_mb`,
`max_log_mb`, `open_publish`, `operator_contact`, `terms_url`, `trusted_proxy`, `idle_days`,
`max_total_mb`, and per-address limits (`max_files_per_ip`, `max_mb_per_ip`,
`max_connections_per_ip`, `connects_per_minute`, `publishes_per_hour`, `messages_per_second`)
(`apps/figcraft-server/src/config.rs`). `GET /healthz` answers `ok`. The desktop app connects over
`wss://` with verified certificates (`FIGCRAFT_CA_FILE` for a private authority).

## 13. Recipes that match the semantics

Build a screen headlessly, then audit and export it:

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
figcraft-cli info checked.figcraft --json
```

Read a design once, hand off assets and verify a browser capture:

```json
{"id":1,"method":"engine.execute","params":{"command":"inspect.designContext","params":{"scope":"page"}}}
{"id":2,"method":"engine.execute","params":{"command":"file.exportAssets","params":{"dir":"out/assets"}}}
{"id":3,"method":"engine.execute","params":{"command":"inspect.compare","params":{"id":2,"path":"out/build.png","tolerance":24}}}
{"id":4,"method":"document.inspect","params":{"depth":3}}
```

Use `document.inspect`/`get_node` after every batch, and `screenshot`/`ui.render` before declaring a
design done. A failed command is not a partial success: check `ok`, then inspect the document.
`.fig`/`.penpot`/XML exports: add `--strict` when an omission must fail the run.
