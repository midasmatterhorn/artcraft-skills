# DesignCraft agent surfaces at a glance

All paths are repo-relative to https://github.com/storytold/designcraft.

Verified at tag **v0.22.0**, commit `d1cedf0989c950dabd1204e6e343b40510f42feb`, 2026-12-03; the
previous pin was v0.21.1 (`7470feae`). The installed app bundle is 0.22.0 and its bundled CLI prints
`designcraft-cli 0.22.0`.

At v0.22.0 the registry is **570 engine ids** (568) and **198 UI rows** (196); MCP stays 26 tools,
the control channel 28 arms / 31 method strings, the CLI 11 subcommands, the native format version 5
(craft-libs pin unchanged), and hyphenation now covers 11 languages. New under existing surfaces:
save-as-IDML with its loss guard (§1, §7), `links.relinkFiles`, `file.new {binding}` plus the
`rtlFeatures` interface preference (§10), and `ui.set {linkBadge}` (§4).

## 1. CLI (`designcraft-cli`)

Source: `apps/designcraft-cli/src/main.rs` (module doc; the `USAGE` const; subcommand dispatch in
`main`). The macOS DMG installs it **inside the bundle** at
`Contents/MacOS/designcraft-cli` (`docs/mcp.md` §Where the CLI is), and the same binary is the release
asset `designcraft-cli-0.22.0-macos-universal.zip` (124,500,957 bytes; SHA-256
`f960151bfabac87b6aa413a7ebe92722127db3c9ce2d02b2b6353627ef0e5680`) — checksum-verified against
`SHA256SUMS.txt`, installed into `~/.local/bin`, exactly as `Getting the CLI (the launcher installs
the app, not the CLI)` in `SKILL.md` lays out.
`cargo install --path apps/designcraft-cli --locked` / `cargo build --release -p designcraft-cli` is a
developer path only (full Rust toolchain and a source checkout), never the agent's first route — the
release asset above is the portable copy.

```text
designcraft-cli run [--in FILE | --sample] [--cmd ID[=JSON]]... [--page N] [--scale S]
                    [--pdf-options JSON] [--export OUT] [--all-pages DIR]
designcraft-cli commands [FILTER]        # engine commands as JSON
designcraft-cli describe COMMAND         # label, menu, shortcut, params for one command
designcraft-cli script [FILE|-] [--in FILE | --sample] [--connect PORT]
                       [--save OUT] [--export OUT] [--keep-going]
designcraft-cli app [--port PORT] COMMAND [JSON]
designcraft-cli app [--port PORT] --method METHOD [JSON]
designcraft-cli mcp [--connect PORT] [--sample]
                    [--automation-read-root DIR]... [--automation-write-root DIR]...
designcraft-cli perf [--pages N] [--frames N] [--chars N] [--images N] [--runs N] [--strict]
designcraft-cli bench FILE [--runs N]
designcraft-cli validate-pdf FILE.pdf [--standard x4|x1a]   # default: the file's own GTS_PDFXVersion
designcraft-cli thumbnail FILE.designcraft OUT.png [SIZE]   # the saved first-page preview
designcraft-cli links
designcraft-cli --version
```

- `run`: `--page`, `--scale` and `--pdf-options` apply to the exports that follow them; one after
  the last export is an error, and a bad export extension fails before anything runs.
  `--export` writes the type its extension names: `.png` or no extension (a page; `.jpg`/`.jpeg` →
  JPEG), `.pdf`, `.designcraft` (Save As), `.idml`, `.epub`, `.pptx`, `.html`/`.htm`, and
  `.rtf`/`.txt` (the story being edited or of the selected frame); any other extension is an error.
  `--cmd id={"json"}` runs commands with `$N.path` result references; results print as JSON, and a
  params key the command's description doesn't name is an error. `--all-pages DIR` writes
  `page-001.png`… at the current scale.
- `app` defaults to port 7979 (`--port`/`--connect`); `--method` calls any control-channel method.
- `mcp`: the automation roots confine every file the agent's commands read (open, placed images,
  data sources, libraries) and write (save, export, package), links followed. **Each flag may be
  given more than once**, in `--flag DIR` and `--flag=DIR` spelling; a path inside any root of its
  kind passes, and the roots' common parent, `..`, a link out of them or the other kind's roots
  stay refused. A kind left out grants none of its access; combining the roots with `--connect` is
  an error (`apps/designcraft-cli/src/automation_args.rs`, `docs/mcp.md`).
- `script --save` is Save As after the script succeeds; `--export` routes like `run` but
  `.designcraft` writes a copy (`file.saveACopy`). Since v0.22.0 a `--save` to a `.idml` name
  writes IDML and **fails** when that would lose editorial notes or endnotes (the CLI passes no
  `allowLoss`). `--export out.idml` is different: it calls `file.exportIdml`, which does not run
  the loss guard, so check `file.idmlLosses` yourself before exporting IDML for handoff.
- Exit status is non-zero on failure; `script --keep-going` records errors per step instead.
- **Launcher-only flags are refused.** `--launch-profile` and `--profile-root` belong to the
  ArtCraft Launcher's nightly-v1 protocol. The CLI answers
  `designcraft-cli: nightly-v1 is supported only by the DesignCraft desktop launcher protocol` and
  exits 2 before any subcommand parses them; a file name after `--` is still a file
  (`apps/designcraft-cli/src/main.rs`).
- `validate-pdf FILE.pdf [--standard x4|x1a]` prints `{path, standard, valid, issues, warnings}` and
  exits non-zero when a check fails; without `--standard` it picks PDF/X-1a:2003 when the file's own
  `GTS_PDFXVersion` says so, else PDF/X-4. Checks: PDF version, output intent and profile, Info and
  XMP identification, image interpolation, encryption, trim boxes, Type 3 fonts, device RGB under a
  CMYK output intent, and **fonts that draw visible text without an embedded font program**
  (including inside placed PDF forms) — with font names and pages. Render mode 3 (invisible OCR
  text) is exempt (`crates/pdf/src/pdfx.rs`, `crates/pdf/src/pdfx/fonts.rs`, `crates/pdf/src/pdfx1a.rs`,
  `docs/agents.md`).
- `thumbnail FILE.designcraft OUT.png [SIZE]` writes the document's **saved** first-page preview
  (fitted to SIZE px; nothing is rendered) and refuses an output that names the input document.
- `perf`/`bench` measure budgets on a synthetic stress document or a real file
  (`apps/designcraft-cli/src/perf.rs`); `--strict` exits non-zero when a budget is exceeded.
- **Unknown parameter keys**: `run --cmd`, `script` steps (through the backend), MCP and the control
  channel reject a key the command's params description doesn't name (`crates/engine/src/cmd/
  params.rs`, `check_params`; `apps/designcraft-cli/src/main.rs`; `crates/ui-egui/src/control.rs`).
  `Session::execute` itself only checks in `#[cfg(test)]` builds, so the in-app Scripts panel is the
  one path that may ignore an unknown key. `docs/agents.md`'s and `SCRIPT_HELP`'s "most commands
  ignore parameters they don't know" is stale for the CLI/MCP/control path.

## 2. Script syntax and limits (`designcraft-cli script`, `script.run`, MCP `batch`)

Source: `apps/designcraft-cli/src/main.rs` `SCRIPT_HELP`; `crates/engine/src/script.rs`;
`docs/agents.md`.

```text
command.id {"param": 1}            # one step per line; also command.id={json} or bare id
{"command": "command.id", "params": {...}}    # JSON-lines form, or a JSON array
# comment / // comment             # blank lines skipped; UTF-8 ± BOM; LF or CRLF
```

- `"$N.path"` = value at `path` of step N's result (0-based; comments/blank lines are not steps);
  `"$last.path"` = previous step; `"${N.path}"` interpolates inside a longer string; `"$$"` writes a
  literal `$`; any other string starting with `$` stays as written.
- Text parameters: `\n` = new paragraph, `\u2028` = forced line break (`\u000b`, Word's line
  break, is read as one too), `\t` = tab.
- Result: `{"completed": n, "results": [...]}`, plus `failedIndex`/`failedCommand`/`error` on
  failure; `--keep-going` converts failures to `{"error": …, "command": …}` results.
- `script.run` (the Scripts panel) runs the same text as one undo step and restores the document,
  selection and history when a step fails (`crates/engine/src/cmd/scripts.rs`).
- **Limits** (`crates/engine/src/script.rs`): nesting depth 8
  (`MAX_SCRIPT_DEPTH`); 100,000 steps for one outermost script including the scripts it runs
  (`MAX_SCRIPT_STEPS`); 16 MiB for one `${…}` interpolation (`MAX_INTERPOLATED_BYTES`); 64 MiB for
  one `$N.path` string copy (`MAX_REFERENCED_BYTES`); 256 MiB of strings in one step's resolved
  parameter tree (`MAX_STEP_PARAM_BYTES`). A script that reads a story and pastes it back stops at
  these limits with an error instead of doubling until memory runs out.

## 3. MCP tools (`designcraft-cli mcp`) — 26, unchanged at v0.22.0

Source: `crates/mcp` (`tools.rs` — `tool_definitions`, `dispatch`; `server.rs`, `headless.rs`,
`backend.rs`); `docs/mcp.md`. Every input schema is closed (`additionalProperties: false`) and the
server checks keys at every level it lists (a misspelt key in a `batch` step, a `pointer` event or
`mods` is a `-32602` naming its path); every tool carries all four MCP hints — `readOnlyHint`,
`destructiveHint`, `idempotentHint`, `openWorldHint`. Protocol: newline-delimited JSON-RPC 2.0 on
stdin/stdout through the shared `craft-mcp-server`; logs on stderr. An argument a tool
doesn't take, and a command `params` key the command doesn't name, are invalid-params errors;
`execute` and `batch` check every step before the first runs.

| Group | Tools |
|---|---|
| commands (3) | `list_commands` (filter, enabledOnly; returns `{count, commands}`), `execute`, `batch` |
| document (7) | `inspect_document`, `get_story`, `set_story_text`, `new_document`, `open_document`, `save_document`, `place_image` |
| render (3) | `render_page`, `export_png`, `screenshot` |
| input (5) | `select_tool`, `pointer`, `key`, `type_text`, `ime` |
| window (8) | `click`, `drag`, `menu_list`, `ui_inspect`, `ui_set`, `dialog_set`, `dialog_confirm`, `dialog_cancel` |

- Headless: in-process `designcraft_engine::Session`, starts with an empty Letter document;
  `--sample` opens the sample magazine. `--automation-read-root`/`--automation-write-root` confine
  file access (in-process only, repeatable).
- Connected: `--connect PORT` (or `HOST:PORT`) proxies to the running app; window tools
  (`screenshot`, `click`, `drag`, `menu_list`, `ui_inspect`, `ui_set`, `dialog_*`) return an
  error in headless mode, and UI-only commands (`view.*`, `window.*`, `help.*`,
  `edit.dynamicSpelling`, `app.*` except `app.links`) error too (`docs/mcp.md` "Modes"). This is
  how `window.importShortcuts`, `view.goBack`/`view.goForward`, `view.linkBadge` and the paragraph
  dialogs are reached from MCP.
- Connected `list_commands` returns engine **and** UI commands (UI entries carry `"ui": true`);
  headless `list_commands` returns engine commands only.
- Resources: `designcraft://document`, `designcraft://commands` (`resources/list` / `resources/read`
  since v0.21.1). `app.links` works everywhere; `help.about {tab?}` opens the About window in the
  running app.
- **New schema keys at v0.22.0:** `new_document` takes `binding: leftToRight|rightToLeft`;
  `ui_set` takes `linkBadge` (View › Extras › Show/Hide Link Badge). The tool names are unchanged.
- **Tables without a selection:** a table command whose params list `story?`/`table?` can be
  driven by `table` (the id `table.insert`/`table.get` return) and optionally `story`, even with
  nothing in a table selected; a range is optional and the whole table is the default. A missing
  table, or one not in the given story, is an error (`docs/mcp.md` §Tables without a selection;
  `crates/engine/src/cmd/table/target.rs`).

## 4. Control channel (`designcraft --control PORT`)

Source: `apps/designcraft/src/control_server.rs` (`MAX_LINE` = 4 MiB, `MAX_CONNECTIONS` = 16);
`crates/ui-egui/src/control.rs` (`handle_request`); `docs/control-protocol.md`. Start with
`designcraft --control PORT` or `DESIGNCRAFT_CONTROL_PORT`. JSON lines on `127.0.0.1`; one
request/one reply per line (the reply echoes the request's `id`). **28 unique dispatch arms and 31
accepted method strings** (30 dotted names plus the legacy `command` alias) — unchanged at v0.22.0;
the only surface change is the `linkBadge` key in `ui.set`. Earlier notes said 26 or 27 arms; those
were undercounts of the same file.

Rules that matter: only requests are read; a line that is not a JSON object with a string `method`
gets one error reply and the connection is closed, so anything after it on that connection never
runs; an HTTP request line (a browser's cross-origin `fetch`, `GET /`) is rejected and the
connection closed **before** the body runs, so a web page cannot drive the channel; max 16
connections; lines are capped at 4 MiB; **no authentication** (enable only while in use); the web
build has no control channel. Clients that get an error reply should reconnect
(`docs/control-protocol.md`).

| Method | Params / purpose |
|---|---|
| `engine.execute` / `ui.menu.invoke` / `command` | `{command, params}`; without `params`, `ui.menu.invoke` acts like choosing the menu item (opens dialogs); an unknown params key is an error |
| `engine.commands` | every engine command plus UI commands (`"ui": true`) in the running app |
| `document.inspect` | pages (incl. `gutter`, `customColumns`, `columnRects`), spreads, items, stories (overset), styles, swatches, selection (incl. `guides`), `canUndo` |
| `ui.inspect` | tool, UI state, view, canvas rect, window, documents, dialog, perf |
| `ui.menu.list` / `ui.tool.list` / `ui.tool.select` | menus / tools / select a tool |
| `ui.pointer` | `{events:[{kind: down\|drag\|up\|move\|doubleclick, x, y, space? ("screen"\|"canvas"; default doc points), clicks?, mods?}], mods?}` through the active tool; returns selection, tool, cursor |
| `ui.key` / `ui.text` | `{key, shift?, alt?, cmd?, ctrl?}` synthetic key / `{text}` inserts at the explicit caret, or types into a focused field or dialog |
| `ui.ime` | `{preedit?, active?: [start, end], commit?}` input-method events as the system IME sends them |
| `ui.paste` | `{text}` (what Ctrl/Cmd+V delivers: text, or SVG markup as editable paths) or `{image}` (an image file as base64 into the selected empty frame); the system clipboard is never read |
| `ui.move` / `ui.click` / `ui.drag` | real egui pointer input in screen points (reaches widgets/menus/dialogs); `button?`, `count?` (1–255), `steps?` (drag, default 8) |
| `ui.set` | `brightness`, `panel`, `status`, `rulers`, `frameEdges`, `guides`, `baselineGrid`, `documentGrid`, `textThreads`, `linkBadge`, `screenMode`, `zoom`, `page` (1-based), `fit`, `controlBar`, `closePanel`, `dockExpanded` |
| `ui.dialog.open` / `.set` / `.confirm` / `.cancel` | open a dialog by id (`{id, fields?}`) and fill/close it |
| `ui.resize` / `ui.focus` | window size / focus |
| `ui.screenshot` / `ui.render` | window PNG / headless page render (page 0-based, scale, bleed; PNG, or base64 without a path) |
| `app.open` / `app.save` / `app.export` | files (export = PNG of a page) |
| `app.quit` | quits **without** asking about unsaved changes (the `app.quit` command / ⌘Q asks) |

Notes: default shortcuts owned by the macOS native menu (incl. Command-Z) are skipped by the
egui shortcut handler; after a drag wait for both the expected document state and
`document.inspect.canUndo` before testing undo; `ui.key` does not synthesize Cocoa menu events —
use `ui.menu.invoke` to test a menu command (`docs/control-protocol.md`). `ui.click`/`ui.drag`
validate the whole gesture before queuing input: at most 10,003 pending events
(`MAX_PENDING_POINTER_EVENTS`, `crates/ui-egui/src/control.rs`); a click uses
1 + 2×`count`, a drag 1 + `steps` + 2×`count`; over-budget requests return `ok: false` and leave
the queue unchanged.

Panel docking is driven by UI commands through `engine.execute` (`docs/control-protocol.md` §Shared
panel docking): `window.panel.move {panel, anchor, zone?: tab|center|left|right|top|bottom, before?}`,
`window.panel.float {panel, x?, y?, width?, height?}`, `window.panel.dock {panel, anchor?, zone?,
before?}`, `window.panel.activate {panel}`, `window.panel.close {panel}`, and
`window.panel.layout {action}` with the shared MoveFloating/ResizeSplit/Move/SetStackOpen schema.

Headless window screenshots with no visible window:
`cargo run -p designcraft-ui-egui --example ui_shot -- script.jsonl`
(`crates/ui-egui/examples/ui_shot.rs`): each line is a control request, `{"shot": "out.png"}` or
`{"steps": n}`; a first line `{"empty": true}` skips the sample document.

## 5. Coordinates, text offsets and page indices

- Points (1/72 in), y down, spread space; page indices for `render_page`/`export_png` are
  0-based; commands that create items take `spread` (body index,
  `{"kind":"parent","index":0}`, or `{"kind":"doc","index":n}`) (`docs/mcp.md`). `pointer`
  events may use `"space": "screen"` (egui points, see `ui_inspect` → `canvasRect`).
- **Binding changes what a spread means:** with `binding: rightToLeft` page 1 is the left page and
  the spread order runs right to left, so on a facing spread the first page starts at `x = 0` and
  the second at `x = page width`. Read `document.inspect` spreads rather than assuming left to right
  (`crates/doc/src/lib.rs` `right_to_left_binding`).
- `guide.*` and `layout.moveColumnGuide` take `page` as the page's index **within its spread**;
  `document.inspect` page `index` is absolute and each spread lists its own `pages` array — map
  between them by position.
- Story text positions are UTF-8 byte offsets (é = 2 bytes; — and は = 3): `anchor`/`focus`,
  `start`/`end`, `pos`, story `length`, overset position; an offset inside a character snaps to
  its start — except in `story.replaceRange`, where it, an `end` past the story, or a crossed
  range is an error that leaves the story unchanged (`docs/mcp.md` "Text offsets").
- `layout.pages.insert` takes `count` 1–9999 and `after` as a 0-based page index (default: the last
  page) (`crates/engine/src/cmd/layout.rs`).
- `layout.pages.delete` and `layout.pages.applyParent` take `pages: [0-based indices]`; an index
  at or past `page_count`, or a list entry that is not a whole number, is an error naming the page
  count. Their replies are `{deleted}` and `{applied}`, counting a repeated index once
  (`crates/engine/src/cmd/layout/registry.rs` `page_indices`, `distinct_pages`).
- **Hyperlink page destinations are 1-based and validated** (`crates/engine/src/cmd/interactive.rs`
  `dest_param`): `page 0`, a page past the end, and a value that would truncate where `usize` is
  32 bits are refused with the page count in the message, instead of becoming page 1 or being
  dropped from the export.

## 6. Guides and custom column guides

### Ruler guides

| Command | Params / result |
|---|---|
| `guide.add` | `{orientation: horizontal\|vertical\|both, position, point?: [x,y], spread?, page?, at?, spreadGuide?, liquid?}` → `{page, index}` or `{guides: [...]}` for `both` |
| `guide.move` | `{spread?, page, index, position}` → null |
| `guide.moveBy` | `{dx?, dy?, guides?: [{spread?, page, index}]}` (default: selected) → `{moved}` |
| `guide.list` | `{spread?}` → `[{page, index, orientation, position, spread, selected}]` |
| `guide.select` | `{page, index}` or `{guides: [...]}`, `add?`, `toggle?` → `{selected}` |
| `guide.selectAll` | `{spread?}` (menu Edit, `Cmd+Alt+G`) → `{selected}`; skips locked/hidden layers |
| `guide.deselect` | `{}` |
| `guide.delete` | `{page, index}` or `{}` for the selection → `{deleted}` |
| `guide.deleteAll` | `{spread?}` → `{deleted}` |
| `layout.createGuides` | `{rows?, columns?, rowGutter?, columnGutter?, fitTo?: margins\|page, removeExisting?, spread?, page?}`; rows/columns 0–1000 |

- Positions are spread coordinates and must be finite, within ±1,000,000 pt. At most 10,000 guides
  per `guide.add`/`layout.createGuides` (`crates/engine/src/cmd/guides.rs`).
- Guides live on a page, on the active layer (`guide.add`). `spreadGuide: true` makes a guide cross
  the pasteboard; `liquid: true` makes a Page-tool liquid guide (page guides only).
- `view.lockGuides {on?: bool}` (UI command, `Cmd+Alt+;`) only blocks pointer dragging and persists
  in `ui.json`; commands still move a guide unless the guide or its layer is locked/hidden
  (`Guide::editable_in`, `crates/doc/src/page.rs`). Put guides on a layer and lock the layer to
  protect them from commands.
- Dragging snaps along the guide's axis to other guides, margins, columns, bleed, page and object
  edges/centres, and the document grid; Shift snaps to ruler ticks, Cmd suspends snapping
  (`crates/ui-egui/src/canvas.rs` `guide_spot`, `crates/tools/src/snap.rs` `Gesture::Guide`).

### Column guides

Column positions are stored per page (`Columns.positions`: 2 × count offsets from the margin box's
left edge) and validated: finite, ascending, first 0, last margin width, ≤ 216 columns
(`crates/doc/src/page.rs` `valid_column_positions`, `MAX_COLUMNS`).

| Command | Params / result |
|---|---|
| `view.lockColumnGuides` | `{on?: bool}` (default: toggle) → `{locked}`; document setting, default **true**, saved in the document and IDML `ColumnGuideLocked` |
| `layout.moveColumnGuide` | `{spread?, parent?, page, gutter, position}` → `{positions, left}`; refuses while column guides are locked |
| `document.inspect` | each page has `columns` (count), `gutter`, `customColumns`, `columnRects` |
| `layout.marginsAndColumns` | keeps custom positions unless `columns` or `gutter` changes; margin-width changes scale them |
| `file.place {autoflow}`, `layout.pages.insert`, `layout.parents.new` | carry custom positions to new pages/parents; pages that cross the spine mirror them |

- `gutter` 0 is the gutter between the first two columns. `position` is the new left edge of that
  gutter in spread x. Both edges move together, keeping the gutter width, clamped to neighbouring
  gutters/margins. The reply's `positions` are offsets from the margin-box left edge; `left` is in
  spread x.

## 7. Placed graphics, placed PDFs, layer options and Save as IDML

### Placed-PDF layer visibility

| Command | Params / result |
|---|---|
| `object.pdfLayers` | `{id?}` → `[{name, visible, default, overridden}]`; with no explicit id, the first placed PDF anywhere in the selection |
| `object.layerOptions` | `{ids?, hidden: [layer name], useDefaults?: bool}` → `{hidden, useDefaults}` |

- `useDefaults: false` with an empty `hidden` list means **explicitly all on**; legacy `hidden: []`
  (no `useDefaults`) resets to the file defaults; `useDefaults: true` cannot be combined with a
  non-empty `hidden` (`crates/engine/src/cmd/pdflayers.rs`). `object.pdfLayers` with an explicit
  non-PDF `id` is an error; `object.layerOptions` filters its targets down to placed PDFs and
  errors only when none of them is one.
- Every explicit choice is validated by one real visibility rewrite per distinct source **before**
  any item is edited or an undo step recorded, so a mixed selection stays atomic; a layerless or
  unrewritable PDF is refused with a message telling you to use the file defaults or replace it.
  Resetting to defaults needs no rewrite and is always allowed.
- Output: plain and PDF/X-4 export keep vector artwork and optional content with the file defaults
  or per-placement overrides, including independent states for repeated placements, booklet output
  and book merging. PDF/A-2b prepares an export-only 300 ppi raster copy with the choices applied.
  Embedded IDML export stores a separate PDF variant per placement; external-only IDML export is
  rejected when a choice would be lost, and `file.package`'s report names a placement whose choice
  the packaged IDML copy cannot carry (`docs/pdf-layer-visibility.md`,
  `crates/pdf/src/optional_content.rs`).

### Retained IDML graphic-layer options (not rendered)

- IDML `GraphicLayerOption`/`GraphicLayer` settings are kept on each `Graphic.layer_options`, per
  placement, not on the shared asset; scalar attributes, layer order, parent/child links, IDs,
  names, original/current visibility, link-update policy and view/export/print flags survive import,
  native save/reopen and IDML export. Native files that hold them require **format version 4**, so
  older readers refuse them instead of silently dropping the field (`crates/doc/src/assets.rs`,
  `docs/graphic-layer-options.md`).
- This is preservation, **not layer-aware rendering**: the renderer and PDF exporter use the asset's
  composite/default appearance. Changed visibility or explicit view/export/print states produce an
  import warning, a persistent `unsupportedGraphicLayers` preflight issue and a PDF export warning.
  Do not promise appearance fidelity from a retained IDML layer choice.

### Save as IDML

| Command | Params / result |
|---|---|
| `file.save` | `{path?, allowLoss?}` → `{path, bytes, warnings}`; a `.idml` path writes IDML with images embedded, anything else gets `.designcraft` added |
| `file.saveAs` | `{path, allowLoss?}` → `{path, bytes, warnings}`; same routing |
| `file.saveACopy` | `{path, embedLinks?, allowLoss?}` → `{path, bytes, warnings}`; leaves the open document and its unsaved state alone |
| `file.idmlLosses` | `{}` → `{editorialNotes, endnotes}`; what an IDML save would lose |
| `prefs.set` | `{saveFormat?: designcraft\|idml}` — "Save documents as"; also `rtlFeatures?: bool\|null` |

- IDML holds no editorial notes and only flattened endnotes, so a save is refused while either
  count is non-zero unless `allowLoss: true`; the error starts
  `saving as IDML would lose content` and names both counts
  (`crates/engine/src/cmd/file/bytes.rs` `LOSSY_IDML_SAVE`, `bytes_for_path`).
- The save route is by extension, case-insensitively (`crates/engine/src/lib.rs`
  `SaveFormat::of_path`); a name with neither extension gets the chosen save format's extension.
- Under `saveFormat: idml`, opening an `.idml` makes it the document's file, so Save writes IDML
  back; a converted `.indd` or any other name still opens unsaved
  (`crates/engine/src/cmd/interchange.rs`).
- During a data-merge preview, Save and Export IDML write the unfilled template — the preview's
  fill is session state (`crates/engine/src/cmd/interchange.rs` `export_idml`, `preview_stash`).
- The UI asks before a lossy IDML save with Save Anyway / Save in DesignCraft's format / Cancel and
  a session-only Don't Ask Again; a headless caller must opt in with `allowLoss`
  (`crates/ui-egui/src/menus/run.rs` `guard_idml_loss`).

## 8. Earlier engine/UI surfaces (v0.13–v0.21) still current

### EPUB Split Document

| Command | Params / result |
|---|---|
| `document.epubSplit` | `{split?: "off"\|"exportTags"\|{style: name}}` → `{split}` (query with no `split`); stored with the document, survives rename and IDML (`EPubExportPreference`) |
| `file.exportEpub` | adds `split?: "off"\|"exportTags"\|{style: name}` for one export (document setting by default) |
| `style.exportTag` | adds `split?: bool` (paragraph styles only; EPUB-only Export Tagging flag) |

- `off` (default) writes one content file; `exportTags` splits before each paragraph whose style has
  Split Document on; `{style}` splits before each paragraph of that style. Navigation and note links
  point across the files (`crates/epub/src/lib.rs`; `crates/engine/src/cmd/export.rs`).

### Type, notes and variables

| Command | Params / result |
|---|---|
| `story.options` | `{story?, frame?, opticalMargin?: bool, opticalMarginSize?: pt (0.1–1296, default 12)}` → `{stories}`; Story panel; `type.selectionAttrs.storyOptions` mirrors it (`null` where stories differ) |
| `type.para` / paragraph styles | `ignoreOpticalMargin?` opts a paragraph out of the story's hanging punctuation |
| `list.bullets` / `list.numbers` | `{on?: bool}` (default: off when every selected paragraph has the list, else on); applies/strips the default hanging indent (18 pt / −18 pt) |
| `note.convertFromText` | `{author?}` → `{story, id}`; selected text becomes a new note |
| `note.next` / `note.previous` | `{}` → `{story, id, pos}`; caret after the neighbouring note's anchor; unavailable in table cells/footnotes |
| `variables.convertToText` | `{}` — selected variable instances become the text they show on their page |
| `variables.convertAllToText` | `{name}` — every instance of one variable in the document becomes text; the variable stays defined |
| `app.hyphenationDialog` | `{}` — Hyphenation Settings of the selected paragraphs (UI command; connected app only) |
| `app.keepOptionsDialog` / `app.nestedStylesDialog` / `app.grepStylesDialog` | `{}` — the matching Paragraph Style Options sections for the selected paragraphs (UI commands) |

- `anchored.insert {ids, story?, pos?, position?, yOffset?, align?, …}` also takes **text frames**:
  the frame keeps its story, text, styles, corners and appearance, and a cycle in the resulting
  threads is refused before the edit (`crates/engine/src/cmd/anchored.rs` `check_anchored`).
- Document-wide list/footnote/endnote numbering is built once per document version
  (`crates/doc/src/numbering.rs` `NumberStarts`, `Document::number_starts`); use it instead of
  asking per story when creating many stories.

### Alignment, navigation and recent files

| Command | Params / result |
|---|---|
| `selection.key` | `{id}` — makes a selected item (≥ 2 selected) the Align key object; toggling clears it |
| `object.align` | `{edge, to?: selection\|keyObject\|margins\|page\|spread, ids?}`; `to` defaults to `keyObject` while a key object is set |
| `view.goBack` / `view.goForward` | `{}` (UI, `Cmd+PageUp`/`Cmd+PageDown`) — retrace page jumps at the current zoom (`crates/ui-egui/src/page_history.rs`) |
| `view.linkBadge` | `{}` (UI) — Show/Hide Link Badge in View › Extras; control `ui.set {linkBadge}`, MCP `ui_set` |
| `view.storyEditorParagraphMarks` | `{}` (UI) — Show/Hide Paragraph Break Marks in the Story Editor |
| `file.openRecent` | `{index}` (engine) — open an entry from File › Open Recent |
| `app.openRecent` | `{index}` (UI) — the same with an alert when the file can't be opened |
| `prefs.set` | `recentFilesMax?: 0–100` (default 20) trims/extends the recent list; `saveFormat?`, `rtlFeatures?` |

### Export and print changes

- `file.exportPdf` adds `created?: int (Unix seconds)` for reproducible output (default: now).
- `file.print` adds `created?: int` too.
- `file.exportPdf` with `standard: "x4"` and `designcraft-cli validate-pdf` report fonts that
  draw visible text without an embedded font program, including inside placed PDF forms; invisible
  (render mode 3) text is exempt. Nothing embeds, substitutes or outlines those fonts automatically
  (`docs/gaps.md` §28).
- Hyperlink rectangles for text inside anchored frames are found as well
  (`crates/pdf/src/links.rs` `source_rects`).
- Compress Images also compresses greyscale images coloured by a swatch, as a grey JPEG
  (`crates/pdf/src/export/graphics.rs`, `crates/pdf/src/export.rs` `CoverageImage::jpeg`).
- The Export PDF dialog keeps live transparency for a non-X-1a preset until a flattener is chosen
  explicitly; a saved preset that predates that flag is migrated on load
  (`crates/ui-egui/src/state.rs` `PdfExportSettings`, `crates/ui-egui/src/prefs.rs`).

## 9. Shortcut import (`window.importShortcuts`)

Source: `crates/ui-egui/src/shortcut_import.rs`; UI command entry in
`crates/ui-egui/src/menus.rs`; `docs/file-format-parity.md` keyboard row.

```text
window.importShortcuts {path | text}
  → {set, imported, changed, conflictsCleared, skipped, unmatched,
     unmatchedWithoutShortcut, unreadable}
```

- Input is a set saved by InDesign's Keyboard Shortcuts ▸ **Show Set**: `.txt`, UTF-8 (BOM
  accepted) or UTF-16 (BOM or zero-byte pattern), Windows (`Shift+Ctrl+S`) or Mac (`⇧⌘S`) key names,
  at most 8 MiB (`MAX_BYTES`). Lines are `<item> --- <context>: <keys>, <context>: <keys>` or
  `[none defined]`.
- Matching: menu path + label first, then engine menu placement, then a unique label. Only the
  **Default** context applies; a type/text command with no Default entry takes its **Text** entry.
  A matched command takes the set's shortcut (or loses its own when the set says `[none defined]`);
  commands holding a key the set takes lose theirs and appear in `conflictsCleared`. When two items
  want the same keys, the later one wins and the earlier is listed in `skipped` with `takenBy`.
- `changed` lists `{id, label, item, from, to}`. `unmatched` lists `{item, keys, reason?}`; tool
  items that cannot change are marked `reason: "tool keys are fixed"`. `unreadable` lists
  unreadable key strings with a reason. `imported` counts applied decisions.
- Limitations: no `.indk` files, no non-Default contexts, no Control-key chords (macOS Control is
  not a command modifier here), no writing/exporting a set. It is a UI command: headless MCP errors;
  use the connected app (`designcraft-cli app window.importShortcuts …` or MCP connected `execute`).
- Reset everything with `window.resetShortcuts {}`; set one command with
  `window.setShortcut {id, shortcut: "Cmd+Alt+J" | "" | null}` → `{shortcut, conflicts}`.

## 10. Sample commands that create or change content

| Command | Params (from the command registry) |
|---|---|
| `file.new` | `{preset?, intent?, units?, width?, height?, pages?, startPage?, facingPages?, binding?: leftToRight\|rightToLeft, columns?, gutter?, margins?, bleed?, slug?, title?, primaryTextFrame?}` — new documents get `[Basic Paragraph]` hyphenation defaults (capitalized/last word/across column off); a negative gutter is clamped to 0; a misspelt binding is refused |
| `file.newSample` | `{}` — multi-page magazine (`crates/engine/src/sample.rs`) |
| `frame.create` | `{spread?, rect: [x0,y0,x1,y1], shape?, content?, sides?, starInset?, text?, caret?, vertical?}` → `{id, story?}` |
| `text.thread` | `{from?, to?, rect?, spread?, autoflow?}` → `{story, from, to, overset, pagesAdded}`; autoflow fills the following pages before adding pages |
| `file.place` | `{path\|base64, name?, frame?, spread?, x?, y?, width?, height?, pdfPage?, pdfCrop?, loadCursor?, layoutPage?, page?, rect?, autoflow?, removeStyles?, styleMap?, styleConflicts?, link?}` — text files and `.xlsx` flow into frames/tables; with a line or open path selected it creates its own graphic frame and leaves the line alone |
| `object.layerOptions` / `object.pdfLayers` | see §7 |
| `document.epubSplit` / `file.exportEpub` | see §8 |
| `file.exportPdf` | `{path?, pages?, flatten?, spreads?, fullScreen?, bookmarksPanel?, pageLayout?, view?, advanceSeconds?, bleed?, marks?, standard?: "none"\|"x4"\|"x1a"\|"a2b", compressImages?, tagged?, media?, title?, author?, created?}` → `{path, bytes, pages, warnings}` |
| `file.exportEpub` / `file.exportFixedEpub` | `{path?, title?, author?, language?, identifier?, coverImage?, tocTitle?, cover?, embedFonts?, split?, fixedLayout?}` / `{path?, title?, author?, language?}` |
| `file.exportPptx` / `file.exportHtml` | `{path?, pages?, lineBreaks?: keep\|reflow, rasterize?, embedFonts?, title?, author?}` / `{path?, title?, language?}` |
| `file.exportIdml` | `{path?, embedImages? (default true)}` — also `file.exportText`, `file.exportXml`, `file.printBooklet`, `file.print` |
| `file.save` / `file.saveAs` / `file.saveACopy` | `{path?, allowLoss?}` / `{path, allowLoss?}` / `{path, embedLinks?, allowLoss?}` — `.idml` paths write IDML (§7) |
| `file.idmlLosses` | `{}` → `{editorialNotes, endnotes}` |
| `links.relink` / `links.relinkFolder` / `links.relinkFiles` | `{asset\|story, path}` / `{dir?, extension?, assets?, missingOnly?}` → `{relinked, notFound}` / `{files: [{name, base64, path?}], asset?}` → `{relinked, notFound, ambiguous, failed, unused}` |
| `object.qrCode` | `{type?: url\|text\|sms\|email\|vcard, content, …, color?, rect?, spread?}` → `{id, content}` |
| `math.insert` / `math.svg` | `{latex, size?, x?, y?, spread?}` / `{latex, size?}` → `{svg, width, height}` |
| `color.extractTheme` → `swatch.addColorTheme` | `{id?}` → up to five colours from a placed raster / `{colors, name?}` |
| `data.source.select` → `data.merge` | link CSV/TSV/xlsx, then merge into a new document; a merge is capped at 1,000,000 pages (`crates/engine/src/cmd/datamerge.rs`) |
| `font.reload` | `{}` — re-read fonts installed, edited or removed while running |
| `file.package` | `{dir, idml?: true, pdf?: false, instructions?}` → `{dir, files, report}`; copies the loaded bytes and reports a lost placed-PDF layer choice |
| `layout.pages.delete` | `{pages: [0-based indices]}` → `{deleted}`; refuses every page and an index past the end |
| `layout.pages.applyParent` | `{pages: [0-based indices], parent: id\|"A-Parent"\|"A"\|null}` → `{applied}` |
| `preflight.run` | `{minPpi?}` → `{issues: [{severity, kind, message, item?, page?}]}`; kinds include `overset`, `unplacedStory`, `missingFont`, `missingFontStyle`, `missingGlyphs`, `missingLink`, `lowResolution`, `rgbColor`, `emptyText`, `unsupportedGraphicLayers`, `unsupportedTypography`, `whiteOverprint` |
| `links.list` | `{}` → placed graphics then linked text files; the panel's worker keeps the statuses current, the command reads them now |
| `file.close` | `{index?}` — closes **without asking** and discards recovery data; the UI's Close asks |

Ground truth for params: `designcraft-cli describe <command-id>` — the `params` field is the
command's own documentation string (`crates/engine/src/cmd.rs` `CommandSpec.params`); the
automation boundaries validate keys against it (`crates/engine/src/cmd/params.rs`).

## 11. Live discovery and pitfalls

- `designcraft-cli commands` lists the **570 engine commands** at this tag and does not list the
  **198** UI commands. In a running app, `engine.commands` (control) / `list_commands` (MCP
  connected) returns both, with UI entries marked `"ui": true`. `describe` works for engine
  commands.
- Counts are code-derived: 570 unique `cmd!` registrations across the `specs()` lists (571 sites
  including the `#[cfg(test)]` `test.nestedFailure`), plus 198 `UI_COMMANDS`. MCP stays 26; the
  control surface stays 28 arms / 31 method strings.
- UI-only commands (`view.*`, `window.*`, `help.*`, `edit.dynamicSpelling`, `app.*` except
  `app.links`) work only in the desktop app; headless MCP errors. This includes
  `window.importShortcuts`, `view.lockGuides`, `view.linkBadge`,
  `view.storyEditorParagraphMarks`, `view.goBack`/`view.goForward`, `app.openRecent`, the paragraph
  dialogs and panel docking.
- `file.close` and control `app.quit` do not ask; the UI Close/Quit and the `app.quit` command do.
  Save first when driving either from an agent.
- A `.designcraft` package's `meta.json` version above 5 is refused. Prefer open → edit → save
  through commands over hand-editing `document.json` and re-zipping.
- Save as IDML is refused while `file.idmlLosses` reports editorial notes or endnotes; pass
  `allowLoss` only after the client accepts the loss, and re-open the written file.
- Placed-PDF layer choices are validated before editing: a rejection leaves the document and undo
  state untouched. Retained IDML graphic-layer options warn instead of rendering — check
  `preflight.run` for `unsupportedGraphicLayers`.
- The control channel has no authentication and only binds loopback; HTTP request lines are
  rejected before running, but do not expose the port.
- Whole-file reads (open, place, import) accept **regular files only, at most 4 GiB**
  (`crates/engine/src/io.rs`); a FIFO or device is an error, not a hang.

## 12. New and changed surfaces at v0.22.0 (v0.21.1 → v0.22.0)

| Area | Change | Evidence |
|---|---|---|
| Save | A `.idml` path writes IDML with images embedded; refused while editorial notes/endnotes would be lost unless `allowLoss` | `crates/engine/src/cmd/file/bytes.rs`, `file/save.rs`, `crates/engine/src/lib.rs` `SaveFormat` |
| Save | `file.idmlLosses` → `{editorialNotes, endnotes}`; the UI asks before a lossy IDML save | `crates/engine/src/cmd/file/registry.rs`, `crates/ui-egui/src/menus/run.rs` |
| Preferences | `saveFormat: designcraft\|idml`; an opened `.idml` becomes the document file under the IDML default | `crates/engine/src/cmd/prefs.rs`, `crates/engine/src/cmd/interchange.rs` |
| Layout | `file.new {binding: leftToRight\|rightToLeft}` (validated); presets report it; `rtlFeatures` shows the RTL controls | `crates/engine/src/cmd/file/new.rs`, `crates/engine/src/cmd/prefs.rs`, `docs/arabic-typography.md` |
| Links | `links.relinkFiles` for named/base64 files; Relink to Folder opens a folder picker and relinks missing graphics, defaulting to each link's own folder | `crates/engine/src/cmd/links.rs`, `crates/ui-egui/src/panels/properties/links.rs`, `docs/linked-artwork.md` |
| Text | Croatian hyphenation (11 languages); `anchored.insert` takes text frames and refuses cycles; one-pass numbering | `crates/compose/src/hyphen.rs`, `crates/engine/src/cmd/anchored.rs`, `crates/doc/src/numbering.rs` |
| Validation | Hyperlink page destinations outside 1..page_count refused; a stroke that has a colour but 0 pt gets a weight | `crates/engine/src/cmd/interactive.rs`, `crates/engine/src/cmd/object.rs` |
| PDF | Link rectangles in anchored frames; greyscale swatch images compress; non-X-1a presets keep live transparency | `crates/pdf/src/links.rs`, `crates/pdf/src/export/graphics.rs`, `crates/ui-egui/src/state.rs` |
| MCP | `new_document.binding`, `ui_set.linkBadge`; still 26 tools | `crates/mcp/src/tools.rs` |
| Control | `ui.set {linkBadge}`; 28 arms / 31 strings unchanged; HTTP request lines still rejected | `crates/ui-egui/src/control.rs`, `apps/designcraft/src/control_server.rs` |
| CLI | `--launch-profile`/`--profile-root` refused with exit 2; still 11 subcommands | `apps/designcraft-cli/src/main.rs` |
| UI | `view.linkBadge`, `view.storyEditorParagraphMarks`; Story Editor ¶ marks | `crates/ui-egui/src/menus/ui_commands.rs`, `crates/ui-egui/src/story_editor.rs` |
