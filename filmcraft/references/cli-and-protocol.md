# FilmCraft CLI, control channel and MCP — reference

Transcribed from the **v0.21.1** source, commit `b2853f13f27f3bafdaf96666f9c5f121bf98f7df` (inspected
2026-12-10). Every flag, tool and method below exists in the code; where a value comes from a doc rather
than code, the path is given. The v0.21.0 wave adds **29 `script.*` commands** and the `timeline.slipPreview`
query, moves the control wire format to craft-libs' `craft-control-protocol`, reports a build's control
listener state in `ui.inspect`, adds export `encoder` / `warnings`, and refuses the desktop Launcher's
`--launch-profile` / `--profile-root` in the CLI. The v0.21.1 patch (#5568) touches none of this surface:
no CLI option, control method, auth rule or MCP tool was added or removed.

## 1. `filmcraft-cli`

Source of truth for the flags: the `HELP` const in `apps/filmcraft-cli/src/main.rs`; dispatch below it.
Parser: `apps/filmcraft-cli/src/args.rs` (options may appear anywhere; `--` ends options;
`-V` in the subcommand position is a version query). `filmcraft-cli --version` prints `filmcraft-cli 0.21.1`.

Count unchanged at **12 functional subcommands**, i.e. **13 subcommand words** counting `help` (`-h`;
`--version` in the subcommand position and the `version` word also work):

```
filmcraft-cli [OPTIONS] <SUBCOMMAND> [ARGS]

SUBCOMMANDS
  exec <id> [key=value ...]     run one command; prints its result as JSON
  exec <id> '<json params>'     same, params as one JSON object
  run <script.jsonl | ->        commands, one {"id","params"} per line (# comments ok), in order:
                                file.exportMedia waits for its file before the next line and before
                                exit unless its params say "wait": false
  commands [filter] [--json]    list commands (id, label, shortcut, params)
  describe <id>                 one command as JSON (menu, shortcut, params, enabled now)
  inspect [project|sequence]    project tree or active sequence as JSON (default: both)
  import <file>...              import media into the project
  export <out> [--preset name] [--format f] [--range r] [--start s --end s] [--settings json]
         [--gpu-rendering auto|off] [--scale f] [--quality 0-100] [--no-audio] [--queue] [--allow-offline]
  export --list-presets [query] list export presets (name, category, format) as JSON
  render --seconds S --out f.png [--scale 0.5] [--allow-offline]
  probe <media> [--image-sequence]      media info as JSON (MXF/Ogg/BWF/image-sequence details)
  bench-decode <media> [--frames N]
  mcp                                   MCP server on stdio (headless, or --bridge)
  version                               print the version
  help | --version

OPTIONS
  --project <cut.fcproj>   open this project first (headless)
  --demo                   open the built-in demo project (headless)
  --save                   save the project back to --project when done
  --save-as <cut.fcproj>   save to this path when done
  --bridge <127.0.0.1:PORT>  send commands to the running app (`filmcraft --control PORT`)
  --data-dir <dir>         FilmCraft data directory for user export presets (headless)
  --keep-going             `run`: report failing lines and continue
  --compact                one-line JSON output
```

`filmcraft-cli commands --json` on the v0.21.1 release binary lists **748 unique command ids** (the
v0.21.0 binary lists the identical set). Quote that runtime number, not a source-scan approximation:
a plain `cmd!`/`query!`/`spec` scan sees 573 because it misses per-module helper functions (named
`query`, `q`, `cmd`, …) and id macros such as `label_cmd!`.

Notes (all verified in code):

- **The desktop Launcher's private flags are refused before parsing**: `--launch-profile` and
  `--profile-root` (bare or `=value`) print "belongs to the FilmCraft desktop app's Launcher profile;
  the CLI has no launch profile" and exit 2 (`desktop_launch_profile_argument`, `apps/filmcraft-cli/src/main.rs`).
- `export` writes through `file.exportMedia` with `wait: true` (or `export.queue.add` with
  `start: true, wait: true` for `--queue`), then prints the result and a stderr line
  `exported <paths> in <s>s`. **Export `warnings` are printed on stderr** for a direct export and for
  each item this call queued (`export_warnings`).
- An image sequence is numbered from `basePath`: `a.png` writes `a000.png`, `a001.png`…; the result's
  `path` is the **first** still, `lastPath` the last and `basePath` the name they are numbered from, and
  the CLI prints "first to last".
- The local backend forces `wait: true` on the long commands (`LONG_COMMANDS = ["file.exportMedia"]`,
  `crates/automation/src/long_job.rs`) — for `exec` and for every line of `run` — unless the params
  contain exactly `"wait": false`. A one-shot process exits after the command, so a background export
  would never be written.
- `--format` resolves through `Format::from_name` (`crates/export/src/format.rs`):
  `h264|hevc|av1|prores|dnxhr|apv|mjpeg|mxf-op1a|mxf-opatom|png|tiff|bmp|jpg|tga|dpx|exr|gif|wav|aiff|aac|mp3|flac`
  plus aliases (`mp4`, `mov`, `dnx`, `mxf`, `opatom`, `jpeg`, `targa`, `openexr`, `mp3audio`, `mpeg3`…).
  Without `--format`, `--preset` wins; otherwise the format is guessed from the extension (`format_for`):
  `mp4|m4v`→h264, `mov`→prores, `mxf`→mxf-op1a, `png`, `gif`, `wav`, `tif|tiff`→tiff, `bmp`,
  `aif|aiff`→aiff, `m4a|aac`→aac, `mp3`→mp3. An unknown extension without `--format` is a usage error.
  **The `HELP` text abbreviates the list** — the enum is authoritative.
- `--start`/`--end` imply `range: "custom"` and are forwarded as `startSeconds`/`endSeconds`;
  `--range entire|inOut|workArea`. `workArea` works as soon as the sequence has a work area
  (`sequence.workAreaBar`, `sequence.setWorkArea*`), and errors with "the sequence has no work area"
  otherwise.
- `--no-audio` sets `audio: false`; `--settings` is ExportSettings JSON merged over the preset;
  `--gpu-rendering` sets `gpuRendering` (`off|auto`).
- Values in `key=value` parse as JSON when possible (`3.5`, `true`, `[1,2]`, `{"a":1}`), else strings;
  dotted keys nest (capped at 64 levels). Numeric options (`--seconds`, `--scale`) must be finite.
- Exit status: `0` success; `1` a command failed, saving failed, or an export/render drew offline media
  without `--allow-offline`; `2` usage error. A closed stdout (`| head`) is not an error.
- `--bridge` refuses `--project`/`--demo`: open projects in the app instead (`exec file.open path=…`).
  The bridge sends `FILMCRAFT_CONTROL_TOKEN` (inherited from the environment) as the `token` on every
  request; without it the desktop refuses the connection (`crates/automation/src/bridge.rs`).
- `render` is headless-only; with `--bridge` use the MCP `render_frame` tool or `exec ui.*` commands.
- `mcp` accepts only `--bridge`, `--project`, `--demo`, `--data-dir`; any other option is a usage error.
- `probe` needs `--image-sequence` to treat its argument as the first numbered still of a sequence.

## 2. Desktop control channel

`filmcraft --control 9886` (or `FILMCRAFT_CONTROL_PORT=9886`) — loopback only, one JSON object per line
in, one JSON reply per line out. Transport `apps/filmcraft/src/control_server.rs`; handlers
`crates/ui-egui/src/control.rs`; the wire protocol itself (line parsing, token comparison, reply shape)
is `craft-control-protocol` in craft-libs; full table `docs/control-protocol.md`.

**Authentication is mandatory.** The listener stays closed unless `FILMCRAFT_CONTROL_TOKEN` is exactly
64 hex characters; every request must carry the same value as a top-level `token` string, compared in
constant time upstream. A missing or wrong token answers
`{"ok": false, "error": "control authentication failed; closing the connection"}` and closes the
connection *before* any request is dispatched.

```sh
export FILMCRAFT_CONTROL_TOKEN="$(python3 -c 'import secrets; print(secrets.token_hex(32))')"
filmcraft --control 9886 &
filmcraft-cli mcp --bridge 127.0.0.1:9886
```

Port 9886 is the documented example (PhotoCraft 7878, GridCraft 7979, WordCraft 7981, EffectCraft 9877);
Blender's MCP add-ons default to 9876, a frequent neighbour. If the port cannot be bound or the token is
missing, the app still starts but says so on stderr, in the log and in the status bar, and `ui.inspect`
reports `control: {port, listening, error}`. A bridge that reaches another program's server reports
"not a FilmCraft control server: something else is listening on this port".

Limits: 4 MiB per request line, 16 concurrent connections (further ones get an error line), 120 s
read/write timeout per connection (expiry closes silently, so pooled clients must reconnect), 60 s wait
for a UI reply (`MAX_LINE`/`MAX_CONNECTIONS`/`CONNECTION_TIMEOUT` in `apps/filmcraft/src/control_server.rs`;
`recv_timeout` of 60 s in the handler).

**24 methods** (handler ids in `crates/ui-egui/src/control.rs`; unchanged at v0.21.1 — set diff empty against v0.21.0):

| Method | Params | Notes |
|---|---|---|
| `engine.execute` / `ui.menu.invoke` | `{command, params}` | any engine or UI command id |
| `engine.commands` / `ui.menu.list` | – | command registry / UI menu tree |
| `ui.inspect` | – | tool, workspace, dock, timeline view, playback, fps, settings draft, panels, `keyboardFocus`, `input`, and **`control: {port, listening, error}`** |
| `ui.docking` | – | dock layout, focused panel, maximized panel and the dock hit rectangles (`{layout, focused, maximized, hitRects}`) |
| `ui.elements` | `{prefix?}` | every on-screen interactive element: id, label, rect |
| `ui.set` | `{tool, workspace, mode, theme, focused, playbackRes, timeline:{pps,scroll,fit,thumbnails}, program:{…}, source:{…}, clipDialog:{…}, menuDialog:{…}, panels:{…}, export:{…}, keyframeSelection:[…], projectPanel:{…}, mediaBrowser:{…}, settings, gfxTemplates, tts}` | merges into UI state |
| `ui.panel.show` / `ui.panel.close` | `{panel}` | accepts the current and the retired panel names ("Color Grading"/"Lumetri Color", "Video Scopes"/"Lumetri Scopes"); the Script panel is `Script` (`Lined Script` is its menu label only; `from_name` does not resolve it) |
| `ui.click` / `ui.move` | `{id}` or `{x,y}`, `button`, `count`, `modifiers` | synthetic pointer input; click `count` is an integer 0–10 (default 1; 0 queues no click); `ui.move` ignores it |
| `ui.drag` | `{from, to, steps, modifiers}` | press–move–release; `steps` 0–1024 (default 12). Out-of-range or non-integer values return an error before any input is queued |
| `ui.scroll` | `{id|x,y, dx, dy, modifiers}` | wheel/trackpad |
| `ui.key` / `ui.type` | `{key}` (`Cmd+K`, `Space`) / `{text}` | keyboard; a chord matches only with **exactly** its modifiers |
| `ui.timeline.hit` / `ui.timeline.locate` | `{x,y,modifiers?}` / `{clip, edge?}` | hit-testing; on the ruler it reports `ruler`, or `workArea` with the bar's `edge` |
| `ui.playback` | `{action: play\|stop\|toggle, speed?}` | |
| `ui.screenshot` | `{path?, panel?}` | PNG of the window or one panel; without `path` it is written into the owner-only `private_temp_dir`; fails after 10 s with no presented frame |
| `ui.resize`, `app.quit` | `{width,height}` / `{}` | `app.quit` (control method) quits without the save prompt; the **command** `app.quit` asks first |
| `ui.focus` | `{}` / `{id}` | `{}` activates the OS window; `{id}` focuses a widget (`ui.inspect.keyboardFocus` reports the actual focus) |
| `perf.stats` | – | decode/playback/frames/monitor/ui/process counters (cumulative — diff two readings) |

Rules of thumb (`docs/control-protocol.md`):

- A line that is not a JSON object with a string `method` gets one error reply and the connection is
  closed (also for invalid UTF-8 and lines over 4 MiB).
- Commands that act on a selection are disabled until something is selected, unless you name targets
  (`clips`/`clip`, `items`/`item`); naming targets leaves the selection alone, and the command spec
  declares which keys it accepts (`crates/engine/src/commands.rs`).
- Tracks are ids or names (`"V1"`, `"A2"`); naming a missing track is an error, never a fallback track.
- `timeline.move` entries take `time` as ticks or a time object at the sequence rate; an entry missing
  `clip`, `track` or `time` is refused by its index.
- `ui.elements` describes the last rendered frame; after a layout change, retry on the next frame.
- Started with `--control`, the app opens without activating itself; only `ui.focus {}` activates it.
  `--control-input-only` (needs `--control`) ignores real keyboard, pointer, file drops and menu commands
  except window close/quit, and **the app exits with an error if the control server cannot start**.
- `engine.execute` never opens a parameter dialog: the command runs with the parameters given.

## 3. MCP server

`filmcraft-cli mcp` (stdio). Headless: `--demo` or `--project cut.fcproj` (neither = empty project), plus
`--data-dir`. Bridge: `--bridge 127.0.0.1:9886` to the running app (requires the token in the environment).
`.mcp.json` registers both, pointing at `filmcraft-cli` on `PATH` (install it per `Getting the CLI
(the launcher installs the app, not the CLI)` in `SKILL.md`), or at `target/release/filmcraft-cli` from a
source build.

Tools — **17, unchanged at v0.21.1** (`crates/automation/src/server.rs`, `#[tool_router]` impl; names are
the handler names):

| Tool | Mode | Purpose |
|---|---|---|
| `command_list` | both | every command: id, label, menu, shortcut, params, enabled now (`filter`, `enabled_only`) |
| `command_run` | both | run one command `{id, params}`; edits are undoable |
| `command_batch` | both | `{steps:[{id,params?}], stop_on_error?}` → `{completed, failed, results}` |
| `doc_inspect` | both | project tree + active sequence in one call |
| `render_preview` | both | same as `render_frame` |
| `project_inspect` | both | bins and items with ids, types, durations; active sequence |
| `sequence_inspect` | both | tracks, clips, effects, transitions, markers, playhead, selection |
| `media_import` | both | import files by absolute path (`paths`, optional `bin`, `image_sequence`) |
| `render_frame` | both | PNG of the program frame at `seconds` (headless renders; bridge screenshots the Program monitor); read-only |
| `ui_inspect` | bridge | UI state: tool, workspace, panels, zoom, playback, fps, control listener state |
| `ui_elements` | bridge | on-screen interactive elements with id, label, rect (`prefix` filter) |
| `ui_click` | bridge | click by `id` or `x`,`y`; `button`, `count` (0–10), `modifiers` |
| `ui_drag` | bridge | press–move–release between points or element ids; `steps` 0–1024 |
| `ui_key` | bridge | key or shortcut: `Space`, `Cmd+K`, `Shift+Delete` |
| `ui_type` | bridge | type text into the focused field |
| `ui_screenshot` | bridge | PNG of the window or one `panel` |
| `ui_control` | bridge | call any control-channel method directly (`ui.set`, `ui.scroll`, `ui.timeline.locate`, …) |

Resources: `filmcraft://document`, `filmcraft://commands` (both `application/json`; MCP 2026-07-28 clients
also get `ttlMs`/`cacheScope` on list/read results). The v0.21.1 release binary's
`initialize` → `tools/list` → `resources/list` handshake returns exactly these **17 tools and 2
resources**.

Mode split: `command_*`, `doc_inspect`, `project_inspect`, `sequence_inspect`, `media_import`,
`render_preview`, `render_frame` work headless and bridged; `ui_*` need the bridge (a live window).

Behaviour worth relying on:

- Every tool carries `title` + `readOnlyHint`/`destructiveHint`/`idempotentHint`/`openWorldHint`.
- Unknown tool arguments are `-32602` errors naming the accepted ones; unknown lines are `-32700` and the
  server keeps serving; a panicking command is reported as `internal error: …` and the session stays usable.
- `command_batch` returns `{completed, failed, results}`; each edit is its own undo step.
- `doc_inspect` pins `sequence.inspect` to the `activeSequence` id it just reported.
- Long exports: `command_run {"id":"file.exportMedia","params":{…,"wait":true}}` runs as a background job,
  reports `notifications/progress` when the request carried `_meta.progressToken`, and
  `notifications/cancelled` stops the encode. Without `wait`, the result is `{job, path, poll: "jobs.list",
  cancel: "jobs.cancel"}`. `jobs.list` carries `progress`, `etaSeconds`, `finished`, `result`.
- The stdio transport is craft-jsonrpc's bounded line adapter with a 2 GiB cap each way (a 268-megapixel
  RGBA PNG in base64 can exceed 1 GiB), replacing the old 1 MiB duplex pipe.
- Bridge screenshots are written to a freshly created owner-only temporary directory, and a headless
  `ui.screenshot` without `path` uses the engine's `private_temp_dir`.
- Headless MCP is **not** confined to a folder; any option other than the four above is rejected (exit 2).

Typical agent loop (`docs/agents.md`): `project_inspect` / `sequence_inspect` → ids → `command_run` →
`render_frame` or `ui_screenshot` → inspect → `edit.undo` if wrong.

## 4. Commands worth memorising

Project/media: `file.newProject`, `file.open`, `file.save`/`file.saveAs`/`file.saveCopy`/`file.revert`,
`file.newSequence`, `file.newSequenceFromClip`, `file.import`, `file.importImageSequence`,
`file.listAutoSaves`, `file.recoveryList`, `file.recover`, `file.projectManager`,
`media.status`, `media.findMissing`, **`media.relink`** (`{item, path, force?, confirmScriptSameFootage?,
relinkOthers?, alignTimecode?, match?}`), `media.autoRelink`, `media.search`, `media.makeOffline`,
`media.linkMedia`, `media.refreshChanged`, `media.createProxies`/`attachProxies`/`toggleProxies`,
`project.ingestSettings`, `project.notes`/`project.setNotes`.

v0.21.1 adds no command for its relocation fix: `prefs.set {"key":"media.findMedia","value":"relativeFirst"|"savedLocationFirst"}`
chooses which saved path a project tries first on open (default `relativeFirst`; the other is the file's
recorded absolute location, `project.saved_media_paths`). `docs/project-files.md` § Stored paths.

Script (new at v0.21.0, `crates/engine/src/script_commands.rs`): `script.create`, `script.importText`,
`script.inspect`, `script.editLine`, `script.splitLine`, `script.mergeWithPrevious`, `script.insertLine`,
`script.deleteLine`, `script.pasteText`, `script.pasteSection`, `script.copySection`, `script.setLabel`,
`script.addSlate`, `script.deleteSlate`, `script.shiftSlate`, `script.moveThumbnail`, `script.addTake`,
`script.deleteTake`, `script.moveTake`, `script.setCoverage`, `script.setThumbnailTime`,
`script.setTakeStyle`, `script.rebindTake`, `script.addMark`, `script.setMarkTime`, `script.moveMark`,
`script.deleteMark`, `script.cueMark`, `script.cueLine`.

Editing: `source.insert`, `source.overwrite`, `sequence.lift`, `sequence.extract`, `sequence.addEdit`,
`timeline.move`, `timeline.razor`, `timeline.place`, `timeline.setTrack`, **`timeline.slipPreview`
(read-only four-up slip)**, `edit.undo`, `edit.redo`, `edit.pasteInsert`, `edit.copy`/`edit.cut`/`edit.paste`,
`trim.selectEditPoint`, `trim.shuttle`, `trim.tick`, `trim.shuttleStop`, `trim.playAround`,
`clip.replaceFromBin`, `clip.audioGain`, `clip.makeSubclip`, `clip.synchronize`, `clip.mergeClips`,
`clip.sceneEditDetection`, `markers.*`, `markers.exportCsv`. `edit.selectAll` selects clips **and**
captions.

Sequence: `sequence.settings` (`videoDisplay: timecode|feet35|feet16|frames`), `sequence.workAreaBar`,
`sequence.setWorkAreaIn`, `sequence.setWorkAreaOut`, `sequence.setWorkArea`,
`sequence.showDuplicateFrameMarkers`, `sequence.duplicateFrames`, `history.deleteRedoable`, `history.clear`,
`captions.duplicate`, plus the UI-only ids `mixer.showHideTracks`, `mixer.meterInputOnly`,
`view.transparencyGrid`.

Look/audio/text: `effects.list`, `effects.apply`, `effects.setParam`, `lumetri.*`, **`lumetri.exportCube`**,
`lut.*`, `mixer.*`, `clipMixer.set`, `essentialSound.*`, `captions.*`, `transcript.*`, `tts.*`
(incl. `tts.downloadVoices` and `tts.voices`), `graphics.*`, and the effect-preset group `presets.list` /
`save` / `apply` / `delete` / `rename` / `export` / `import` / `scan`.

Output: `file.exportMedia`, `file.exportFrame`, `export.queue.*`, `export.quick`, `export.presets.*`,
`export.formats`, `export.resolve`, `jobs.list`, `jobs.cancel`, `perf.stats`, `file.exportEdl`,
`file.exportFcp7Xml`, `file.exportFcpxml`, `file.exportOtio`, `file.exportAaf`, `file.exportOmf`,
`file.exportAle`, `file.importAaf`.

UI/app: `tool.*`, `playback.*`, `view.*`, `window.workspace.*` (11 built-ins incl. **Lined Script**, plus
reset/saveChanges/saveAs/edit), `window.panel.*`, `window.dockPanel`, `window.floatPanel`,
`window.dockAction`, `app.settings.<category>`, `prefs.get`/`prefs.set`/`prefs.reset`/`prefs.schema`,
`shortcuts.*`, `command.list`, and the UI-only `export.preview.toggle|seek|first|last|stepBack|stepForward`
and `script.openPanel|findInScript|addMarkAtSelection|toggleOffscreen|thumbnailBack|thumbnailForward`.

`file.exportMedia` parameters (registry, `crates/engine/src/commands.rs`):
`path` (required), `preset`, `settings`, `format`, `audioCodec: auto|aac|pcm|flac` (the enum also accepts
`mp3`, though the doc string is stale), `flacLevel` 0–8, `width`, `height`, `fps`, `bitrateKbps`,
`bitrateMode: cbr|vbr1Pass|vbr2Pass|crf`, `crf` 0–51, `hardwareEncoding: off|auto`, `scale`, `audio`,
`quality` 0–100, `burnCaptions`, `alpha`, `exrCompression: none|rle|zips|zip`, `captionSidecar: srt|vtt`,
`loudnessLufs`, `proresProfile`, `dnxProfile`, `apvProfile`, `h264Profile: baseline|main|high|high10`,
`h264IntraOnly`, `mxfVideoCodec`, `sequence`, `range: entire|inOut|workArea|custom`, `startSeconds`,
`endSeconds`, `sdr`, `wait` (default **false** at the engine; the local CLI forces true).

## 5. Building (developers)

```sh
cargo build --release -p filmcraft -p filmcraft-cli   # app + CLI (packaging/macos/package.sh)
cargo run --release -p filmcraft -- --control 9886
cargo xtask ci        # fmt, lints, tests, layering, asset attribution, wasm check, i18n report
cargo xtask web       # WebAssembly site into target/web/dist
cargo xtask parity    # menu/effects parity against a local plan/premiere reference
```

Official packages build with `--features filmcraft/neural-voices` (Kokoro TTS), so a plain `cargo build`
differs from what the Launcher installs. `whisper` is not enabled by any packaging script.
