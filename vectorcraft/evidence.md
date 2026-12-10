# VectorCraft — evidence ledger (tag v0.25.3)

**AGENTS-IMPACT: the control/auth surface changed.** Plain `vectorcraft-cli mcp` no longer needs `--connect`, a port or a token: while the ArtCraft Launcher's *Settings › AI agents* switch names VectorCraft, the open window listens on a loopback port of its own, writes `agent-connection.json` (version, pid, port, token file, app version) and an owner-only `agent-control.token` in its settings folder, and the CLI reads that file before every tool call and authenticates with the `auth.challenge` handshake (`crates/control/src/agents/{connection,live}.rs`; `crates/ui-egui/src/agents.rs`; `crates/mcp/src/agents.rs`). Agent requests are confined to the agent folders (`Documents/ArtCraft/Agents/VectorCraft` by default) and the new `agent_folders` MCP tool / `agent.folders` control method report them. `--when-closed launch|headless|error` is new; `--connect` still works but is deprecated and prints a notice. The explicit `--control` channel keeps its 64-hex token requirement and its `--control-token`/`--control-token-file`/env flags unchanged. Control methods went from 34 canonical / 35 accepted to **35 / 36** (added `agent.folders`); MCP tools went from 33 to **34** (added `agent_folders`). `prefs.agents` can be read but not changed through a control request.

Audit basis: this checkout is tag **`v0.25.3`**, commit **`c390b247d77ec5ee50ac5e2bde6acb41c7fa8b9d`**
(2026-12-07); the tracked tree is clean (the only untracked entry is a scratch copy of the old tag), and the
`v0.25.2` ref is present with its tree extracted for set diffs. Inspection date **2026-12-10**. The installed
VectorCraft.app on this Mac reports `0.25.3` (`CFBundleIdentifier ai.storyteller.vectorcraft`); its binary
prints `vectorcraft 0.25.3`; the GUI was never launched. Previous release described by the skill: v0.25.2
(`b8e28a9f71e78638233896dab6fd709b423c83e5`).

## Live probe readings (CLI is authoritative)

| When | Probe | Reading |
|---|---|---|
| START (2026-12-10) | `/usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' /Applications/VectorCraft.app/Contents/Info.plist` | `0.25.3` |
| START | `/Applications/VectorCraft.app/Contents/MacOS/VectorCraft --version` | `vectorcraft 0.25.3` |
| START | `/Applications/VectorCraft.app/Contents/MacOS/vectorcraft-cli --version` | `vectorcraft-cli 0.25.3` (new: the bundle ships the CLI) |
| START | `ls /Applications/VectorCraft.app/Contents/MacOS` | `VectorCraft`, `vectorcraft-cli` |
| END (after deliverables) | same three commands | see the END line below |

END: `VectorCraft --version` → `vectorcraft 0.25.3`; `vectorcraft-cli --version` → `vectorcraft-cli 0.25.3`;
`CFBundleShortVersionString` → `0.25.3`. No launcher update happened mid-round, so every count is based on
the tag and matches the installed binary.

Live count probes run against the installed CLI (headless, no GUI): `vectorcraft-cli commands` →
1,686 entries (540 `ui: true`, 1,146 non-UI); `vectorcraft-cli run --cmd document.formats` → 38 formats
(36 readable, 24 writable); `vectorcraft-cli run --cmd effect.list` → 134 effects; a stdio MCP handshake
(`initialize` → `tools/list` / `prompts/list` / `resources/list` / `resources/templates/list`) → **34 tools**
(including `agent_folders`), **8 prompts**, **4 resources** and **4 resource templates**. Outputs were parsed
from the process's JSON, not from docs.

## Release notes (old → new)

`gh api repos/storytold/vectorcraft/releases/tags/v0.25.3` returns a body that aggregates changes since
**v0.21.0** ("Full Changelog: v0.21.0...v0.25.3"), so it is intent, not a per-release inventory. The
user-facing themes that match code at this tag:

- **DWG read/write, CGM read, PICT write** (new CAD/metafile interchange).
- **Cutting output**: Cut… dialog, Dry Run, 21 cutter/plotter machines, HP-GL/GP-GL/Silhouette programs.
- **Concept to Vector**: side-by-side vector styles from an image with an offline Image Trace provider.
- **3D materials**: base Roughness/Metallic on the live 3D effects, written to glTF.
- **Scripting**: layers, artboards, images, tracing, save/open/close, ScriptUI palettes, per-script grants.
- **MCP/agents**: plain `mcp` finds the open window (no port/token config), `agent_folders`, `--when-closed`,
  agent-folder confinement; `--connect` deprecated.
- **Plug-in panels**: a new plug-in kind with events and allowlisted commands.
- Performance/UI work throughout (command palette, panels, canvas, i18n, accessibility).

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 1,116 engine command ids; 35 added, none removed since v0.25.2 | every `cmd!` / `query cmd!` literal under `crates/engine/src/`, set-diffed across tags; live `vectorcraft-cli commands` lists 1,146 non-UI ids (30 are UI-hosted engine commands) | implemented |
| 2 | 548 UI commands; MCP mirror also 548 | `crates/ui-egui/src/menus/ui_commands.rs` `UI_COMMANDS`; `crates/mcp/src/ui_catalog.rs` | implemented |
| 3 | 34 MCP tools, adding `agent_folders` | `crates/mcp/src/tools/definitions.rs`: 33 `tool("…")` calls + `tool(craft::control::agents::FOLDERS_TOOL, …)` | implemented |
| 4 | 8 prompts, 4 fixed resources + 4 URI templates | `crates/mcp/src/prompts.rs` `PromptDef`; `crates/mcp/src/resources.rs` `list()`/`TEMPLATES` | implemented |
| 5 | 35 canonical control methods / 36 accepted strings; added `agent.folders` | `crates/ui-egui/src/control.rs` `dispatch()` arms; `command` alias of `engine.execute`; `agent.folders` arm returns the request's roots | implemented |
| 6 | Control connections authenticate with a 64-hex token (`auth` or HMAC-SHA256 `auth.challenge`); token file must be owner-only | `apps/vectorcraft/src/{main,automation_args}.rs`; craft-libs rev `22334cf0` `crates/automation/src/security.rs` (`TOKEN_HEX_LEN=64`, `read_token_file`, `AUTH_DEADLINE`, `IO_TIMEOUT`); `crates/control/src/auth.rs` | implemented |
| 7 | Agent mode publishes a connection file and token, no port/token in MCP config; `--when-closed`; `--connect` deprecated | `crates/control/src/agents/{connection,live,folders}.rs`; `crates/ui-egui/src/agents.rs`; `apps/vectorcraft/src/agent_settings.rs`; `crates/mcp/src/agents.rs`; `apps/vectorcraft-cli/src/main.rs` (`CONNECT_DEPRECATED`) | implemented (new) |
| 8 | 8 CLI subcommands; CLI now ships in the macOS bundle | `apps/vectorcraft-cli/src/main.rs` `USAGE`; `packaging/macos/package.sh` copies and signs `Contents/MacOS/vectorcraft-cli`; live bundle probe | implemented (new packaging) |
| 9 | 62 open / 66 place extensions; +5 (`.dwg/.dws/.dwt/.cgm/.jpe`) | `crates/engine/src/cmd/fileio/formats.rs` `OPEN_EXTS`, `PLACE_EXTS` | implemented |
| 10 | 38 format entries: 36 readable, 24 writable; +PICT write, +CGM read, +DWG read/write | `formats.rs` 25 `Format` blocks + 13 `reader(…)`; live `document.formats` returns the same 38/36/24 | implemented |
| 11 | `SAVE_FORMATS` = vectorcraft, template, pdf, svg, svgz, ai, eps (7) | `crates/engine/src/cmd/fileio/save.rs` line 24 | implemented |
| 12 | 57 Photoshop-style filters = 56 `PIXEL_EFFECTS` + `blur.gaussian` | `crates/effects/src/pixel.rs` `PIXEL_EFFECTS: [&str; 56]`; `blur.gaussian` in `catalog.rs` | implemented |
| 13 | Effect catalogue 134 = 93 direct + 15 warps + 12 Pathfinder + 14 add-ons; live `effect.list` returns 134 | `crates/effects/src/catalog.rs`, `crates/effects/src/group.rs`, `crates/effects/src/addons/{color,halftone,path}.rs` | implemented |
| 14 | 111 tool ids (101 toolbar + 10 add-on), unchanged | `crates/tools/src/catalog.rs` `TOOL_GROUPS`; `crates/tools/src/addons.rs` | implemented |
| 15 | 56 `ICON_PANELS`; +Concept to Vector, +Swatch Strip | `crates/ui-egui/src/state.rs`; `crates/ui-egui/src/panels/{concept_vector,swatch_strip}.rs` | implemented |
| 16 | 31 interface languages = 30 `.tsv` + English; +Arabic, +Persian | `crates/ui-egui/src/i18n/*.tsv` (`ar.tsv`, `fa.tsv` new) | implemented |
| 17 | Native file `VERSION = 4`, document model `FORMAT_VERSION = 3` | `crates/engine/src/cmd/fileio/save.rs` `version?: 4 (3, 2 or 1)`; `crates/doc/src/limits.rs` line 20; `crates/format/src/lib.rs` | implemented |
| 18 | DWG: read via child-process DXF conversion; write versions 2000–2018; `.dws`/`.dwt` read-only; absent on web and FreeBSD aarch64 | `crates/cad/src/dwg.rs` (`DECODES`, `serve_if_asked`, `use_own_worker`); `formats.rs` `dwg`/`dwt`; `crates/engine/src/cmd/fileio/dxf.rs` `DWG_OPTIONS` | implemented (new; hardware/CAD fidelity unverified) |
| 19 | CGM read into paths/type/images; PICT now written | `crates/metafile/src/{pict.rs,tests/cgm.rs}`; `formats.rs` `reader("cgm", …)` | implemented (new) |
| 20 | Cutting: `cut.machines/preview/dryRun/export`, 21 machines, 5 languages, no device I/O | `crates/cut/src/{lib,machines,collect,layout,order}.rs`; `crates/engine/src/cmd/cutjob.rs`; `ui.cutDialog`/`ui.cutDryRun` | implemented (new; machine compatibility unverified) |
| 21 | Concept to Vector: offline Image Trace provider, 5 styles, detail 0–100, no prompt/raster/network | `crates/engine/src/concept_vector.rs`; `crates/engine/src/concept_vector/offline.rs`; `crates/engine/src/cmd/conceptvector.rs`; `crates/ui-egui/src/panels/concept_vector.rs` | implemented (new; provider model, no generative AI) |
| 22 | 3D base material Roughness/Metallic on live 3D effects; glTF factors; no Substance/ray tracing | `crates/three-d/src/material.rs`; `crates/effects/src/solids/material.rs`; `effect.list` defaults include `material`; `docs/three-d.md` | implemented (new base material; materials library still missing) |
| 23 | Scripting DOM now includes layers, artboards, groups, compound paths, images, tracing, save/open; ScriptUI palettes; gradient stops and `#engine` still missing | `crates/engine/src/script/dom/{layers,images,save_open,transform}.rs`; `crates/engine/src/script/palettes.rs`; `docs/gaps.md` G6 | implemented / partial |
| 24 | Plug-in panels (kind `panel`, events, allowlisted commands); API levels 1–4 | `crates/plugins/src/{panel,events}.rs`; `docs/plugins.md`; `plugin.panelEvent`; `window.pluginPanel` | implemented (new) |
| 25 | Shape Builder/Divide/Live Paint refuse art past 65,536 segments / 131,072 pieces / budget, before changing art | `crates/pathops/src/planar/{map,live_paint,shape_builder}.rs`; `crates/pathops/src/budget.rs` | implemented |
| 26 | PDF export scales an image over 2^27 px / 65,535-px edge and warns, or omits it with a size warning | `crates/pdf/src/images.rs` (`MAX_EMBED_PIXELS`); `crates/pdf/src/export/images.rs` | implemented |
| 27 | Layered TIFF import recovers one plain Photoshop layer's alpha; multi-layer TIFF stays flat | `crates/doc/src/decode.rs` `decode_tiff_with_photoshop_layers`; `crates/engine/src/cmd/fileio/psdread.rs` `tiff_layer_transparency` | implemented |
| 28 | MCP is stdio-only; no HTTP/SSE/subscribe/sampling/elicitation | `crates/mcp/src/server.rs`; `docs/mcp.md` › Not implemented | implemented (limits) |
| 29 | No generative/model-based AI; Concept to Vector is offline Image Trace | `crates/engine/src/concept_vector.rs` (`offline` provider; no network imports); `docs/target-app-parity.md` generative row | implemented (verified absent) |

Tier labels: implemented = code path exists and is wired; partial/stub = code exists but visibly incomplete;
not implemented = claimed but absent. Every claim here was checked against this tag or, for shared-library
behaviour, against the pinned craft-libs rev.

## 2. Automation-surface counts: v0.25.2 → v0.25.3

| Surface | v0.25.2 | v0.25.3 (measured) | Change | Method |
|---|---:|---:|---|---|
| Engine command ids | 1,081 | **1,116** | **+35, none removed** | set of `cmd!`/`query cmd!` ids under `crates/engine/src` at both tags |
| UI commands (app / MCP) | 538 / 538 | **548 / 548** | **+10 / +10** | `^    (` rows inside `UI_COMMANDS` in both files |
| MCP tools | 33 | **34** | **+1** (`agent_folders`) | `tool("…")` calls + `FOLDERS_TOOL` |
| MCP prompts | 8 | **8** | none | `PromptDef {` entries |
| MCP resources | 4 + 4 templates | **4 + 4** | none | `resources/list` entries + `TEMPLATES` |
| Control methods | 34 canonical / 35 accepted | **35 / 36** | **+1** (`agent.folders`) | dispatch-arm strings, minus test methods |
| Control authentication | required token | **required token; agent connection file** | changed | app args, security.rs, control/auth.rs, agents/* |
| CLI subcommands | 8 | **8** | none (flags changed) | `USAGE` block; live `--help` |
| Browser API | 11 | **11** | none | PageApi 6 (`request/execute/commands/docInspect/uiInspect/screenshot`) + install 5 (`inspect/openFile/captureDownloads/files/readFile`) |
| Open / place extensions | 57 / 61 | **62 / 66** | **+5 / +5** | `OPEN_EXTS`, `PLACE_EXTS` |
| Save formats | 7 | **7** | none | `SAVE_FORMATS` |
| Format catalogue | 35 (33 read / 22 write) | **38 (36 / 24)** | **+3 entries** (CGM, DWT, DWG); PICT now writable | `Format {}` blocks (25) + `reader()` (13); live `document.formats` |
| Photoshop-style filters | 57 | **57** | none | `PIXEL_EFFECTS` 56 + `blur.gaussian` |
| Effect catalogue | 134 | **134** | none (same ids) | 93 direct + 15 + 12 + 14; live `effect.list` 134 |
| Tools | 111 | **111** | none | `TOOL_GROUPS` 101 + addon `ToolInfo` 10 |
| Panels (`ICON_PANELS`) | 54 | **56** | **+2** (Concept to Vector, Swatch Strip) | tuple rows in `state.rs`; labels diffed |
| Languages (tsv + English) | 29 | **31** | **+2** (`ar`, `fa`) | `crates/ui-egui/src/i18n/*.tsv` |
| Native file version / model | 4 / 3 | **4 / 3** | none | save param doc, `FORMAT_VERSION` |

**Exact added engine ids (35):** `addon.arrange.artboardGuides`, `addon.arrange.groupRows`,
`addon.arrange.markBounds`, `addon.arrange.match`, `addon.arrange.offset`, `addon.cleanup.releaseAll`,
`addon.color.randomFill`, `addon.color.screenMarks`, `addon.document.floodFillArtboards`,
`addon.select.editPointsOnly`, `addon.type.fontSheet`, `addon.type.numbers`, `clipboard.importCad`,
`conceptVector.cancel`, `conceptVector.generate`, `conceptVector.insert`, `conceptVector.providers`,
`conceptVector.results`, `cut.dryRun`, `cut.export`, `cut.machines`, `cut.preview`, `document.setSaved`,
`links.marked`, `object.newGroup`, `object.stepAndRepeat`, `plugin.panelEvent`, `proof.installPack`,
`proof.packs`, `proof.removePack`, `script.palette.event`, `script.palettes`,
`stroke.widthProfile.move`, `stroke.widthProfile.rename`, `view.showMissingLinks`.

**Exactly ten net new UI command rows:** `prefs.agents`, `tool.quickPen.arcLarger`,
`tool.quickPen.arcSmaller`, `ui.conceptVector`, `ui.conceptVector.cancel`, `ui.conceptVector.generate`,
`ui.cutDialog`, `ui.cutDryRun`, `view.curvatureComb`, `window.pluginPanel` (the `ui.findAndReplace` row
changed its description only). **Control:** `agent.folders`. **Formats:** `cgm` (reader), `dwt` (reader),
`dwg` (read/write); `pict` moves from a reader to a read/write block; extensions `cgm`, `dwg`, `dws`, `dwt`,
`jpe`.

## 3. Exact count recipes (read-only)

```sh
git -C <clone> rev-parse HEAD                                   # c390b247d77ec5ee50ac5e2bde6acb41c7fa8b9d
git -C <clone> diff --shortstat v0.25.2 v0.25.3                 # 1382 files, +234190/-14594

# Engine command ids: every cmd! literal, both plain and query forms, set-diffed across tags
python3 -c 'import re,pathlib;print(len({m for p in pathlib.Path("crates/engine/src").rglob("*.rs") for m in re.findall(r"cmd!\(\s*(?:query\s+)?\"([a-z0-9][a-zA-Z0-9.]*)\"",p.read_text(errors="ignore"))}))'   # 1116

# UI commands: 4-tuple rows in UI_COMMANDS (app and MCP copies)
awk '/pub const UI_COMMANDS/,/^\];/' crates/ui-egui/src/menus/ui_commands.rs | grep -cE '^    \('   # 548
awk '/pub const UI_COMMANDS/,/^\];/' crates/mcp/src/ui_catalog.rs | grep -cE '^    \('              # 548

# MCP tools: 33 literal tool("…") calls + FOLDERS_TOOL = 34
grep -cE 'tool\(\s*"' crates/mcp/src/tools/definitions.rs                                          # 33
grep -n 'FOLDERS_TOOL' crates/mcp/src/tools/definitions.rs                                          # +1

# Control methods: string patterns of dispatch() arms, plus the `command` alias
python3 - <<'EOF'
import re
t=open("crates/ui-egui/src/control.rs").read();i=t.index("fn dispatch(");j=t.index("\n}\n",i);b=t[i:j]
m=set()
for x in re.finditer(r'(?m)^        ((?:"[a-zA-Z.]+"\s*\|\s*)*"[a-zA-Z.]+")\s*=>',b): m|=set(re.findall(r'"([a-zA-Z.]+)"',x.group(1)))
m-={"test.panic","test.status"};print(len(m), "incl. command ->", len(m)-1, "canonical")   # 36 / 35
EOF

awk '/pub const OPEN_EXTS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -c '^\s*"'   # 62
awk '/pub const PLACE_EXTS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -c '^\s*"'  # 66
awk '/pub const FORMATS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -cE '^\s+Format \{'   # 25
awk '/pub const FORMATS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -cE '^\s+reader\('   # 13
grep 'pub const SAVE_FORMATS' crates/engine/src/cmd/fileio/save.rs                                  # 7 ids

# Effects: constants + live call
grep -n 'PIXEL_EFFECTS: \[&str; 56\]' crates/effects/src/pixel.rs
grep -n 'WARP_STYLES: \[(&str, &str); 15\]' crates/effects/src/catalog.rs
grep -n 'PATHFINDER_EFFECTS: \[(&str, &str, PathfinderOp); 12\]' crates/effects/src/group.rs
# add-ons: color 4 + halftone 1 + path 9 = 14 (catalog() functions in addons/{color,halftone,path}.rs)

# Tools / panels / languages / versions
python3 -c 'import re;t=open("crates/tools/src/catalog.rs").read();i=t.index("pub const TOOL_GROUPS");j=t.index("\n];",i);print(len(re.findall(r"\bt\(",t[i:j])))'   # 101 (+10 add-on = 111)
grep -c 'ToolInfo {' crates/tools/src/addons.rs                                                   # 10
awk '/pub const ICON_PANELS/,/^\];/' crates/ui-egui/src/state.rs | grep -cE '^    \('              # 56
ls crates/ui-egui/src/i18n/*.tsv | wc -l                                                          # 30 (+English = 31)
grep -n 'FORMAT_VERSION' crates/doc/src/limits.rs                                                 # 3
grep -o 'version?: 4 (3, 2 or 1' crates/engine/src/cmd/fileio/save.rs                              # native VERSION 4

# Live cross-checks (installed 0.25.3 CLI; headless, no GUI)
/Applications/VectorCraft.app/Contents/MacOS/vectorcraft-cli commands | jq 'length'                # 1686
/Applications/VectorCraft.app/Contents/MacOS/vectorcraft-cli run --cmd document.formats            # 38 formats (36/24)
/Applications/VectorCraft.app/Contents/MacOS/vectorcraft-cli run --cmd effect.list                 # 134 in catalog
```

## 4. Re-measured vs carried forward

- **Re-measured at this tag:** every row in §2; the agent connection/token claims (app + CLI + craft-libs
  rev `22334cf0`); DWG/CGM/PICT format flags and options; cutting commands and machine/language sets; Concept
  to Vector providers and limits; 3D material defaults; scripting DOM/palette changes; the panel, language,
  format and effect sets.
- **Carried forward after a path check (not re-derived):** older drawing/paint/type prose, the v0.25.1 add-on
  families, Affinity/PDF/`.ai` internals, and the v0.25.2 bug-fix details (layered TIFF, trim boxes, PDF image
  limits, path complexity guards). Their evidence paths still exist; behaviour was not exercised in this pass.
- **Corrections made this round:** the baseline said the bundle ships no CLI (now it does); said MCP live mode
  needed `--connect` + token (now plain `mcp` discovers the window); said the DOM lacked layers/artboards and
  ScriptUI palettes (both now ship); said 3D had no base material (Roughness/Metallic now exist); said there
  were no generative-AI-adjacent features (Concept to Vector exists, offline only); listed DWG as unsupported
  (now read/write on desktop).
- **Not measured:** parity percentages, localization scores, hour estimates, real-world `.ai`/DWG/CAD
  fidelity, GUI behaviour, cutting-machine compatibility and performance numbers. Those remain project
  self-assessments.

## 5. Uncertain / not verified

- The agent connection flow was read from craft-libs at rev `22334cf0` and the app's `agents` module, not
  exercised by opening the GUI or an MCP client. The file names (`agent-connection.json`,
  `agent-control.token`), fields (`version`, `pid`, `port`, `tokenFile`, `app`) and the challenge handshake are
  code facts at that rev.
- The explicit `--control` transport was not run. `docs/control-protocol.md` still quotes a 4 MiB request line
  and a 5-minute idle wait; `crates/automation/src/security.rs` at the pin has 1 MiB, 16 connections, 10 s auth
  deadline and a 30 s I/O timeout. Code and pin win.
- DWG conversion runs through `craft-dwg`/acadrust in a child process; no real drawing was converted in this
  pass. Version support (2000–2018) and `.dws`/`.dwt` read-only behaviour are from the format table and module
  docs.
- Cutting output was not sent to hardware. The machine list says `verified: false`; treat machine parameters
  and media sizes as untested for a specific cutter.
- Concept to Vector was not run; the provider registry documents only the offline Image Trace provider. No
  network/model provider ships in this repo.
- The layered-TIFF recovery, trim-box default and PDF image limits remain code-derived from v0.25.2; they were
  not re-run.
- The release asset size/SHA-256 are from the GitHub API; the bundle's CLI and version were checked locally.

## 6. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `docs/control-protocol.md` opening: "The port has no authentication" | every connection must authenticate (`crates/automation/src/security.rs`, `crates/control/src/server.rs`) |
| `docs/control-protocol.md`: 4 MiB request line, 5-minute idle wait | `MAX_REQUEST_BYTES = 1 MiB`, `IO_TIMEOUT = 30 s` at rev `22334cf0` |
| `docs/control-protocol.md` method table omits `ui.find`, `ui.type`, `ui.release`, `ui.ime`, `ui.capsLock`, `agent.folders` | all are dispatch arms in `crates/ui-egui/src/control.rs` |
| `README.md` "What's missing": scripting | `script.run`, a broad DOM (layers, artboards, images, tracing, palettes) ships; only gradient stops/#engine remain (G6) |
| `docs/file-format-parity.md` summary: "Formats opened or placed" `~30 \| 37` | `OPEN_EXTS` 62, `PLACE_EXTS` 66; 38 format entries |
| `ROADMAP.md` headline: 3D has "no base materials" | `crates/three-d/src/material.rs` ships Roughness/Metallic |
| `docs/gaps.md` history: "33 tools" | `crates/mcp/src/tools/definitions.rs` defines 34 |
| `docs/effects-parity.md` / `docs/target-app-parity.md` percentage rows | lag the code; treat as self-assessments |

## 7. Verification commands (environment)

```sh
git -C <clone> rev-parse HEAD
git -C <clone> diff --shortstat v0.25.2 v0.25.3
defaults read /Applications/VectorCraft.app/Contents/Info.plist CFBundleShortVersionString   # 0.25.3
/Applications/VectorCraft.app/Contents/MacOS/VectorCraft --version                            # vectorcraft 0.25.3
/Applications/VectorCraft.app/Contents/MacOS/vectorcraft-cli --version                        # vectorcraft-cli 0.25.3
ls /Applications/VectorCraft.app/Contents/MacOS                                               # VectorCraft, vectorcraft-cli
```
