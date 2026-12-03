# VectorCraft — evidence ledger (tag v0.25.2)

Audit basis: this checkout is tag **`v0.25.2`**, commit **`b8e28a9f71e78638233896dab6fd709b423c83e5`**
(2026-12-03), clean tree; the `v0.25.1` ref is present for set diffs. Inspection date **2026-12-03**.
The installed VectorCraft.app on this Mac has updated to the tag (`CFBundleShortVersionString 0.25.2`,
`CFBundleIdentifier ai.storyteller.vectorcraft`); its binary prints `vectorcraft 0.25.2`; the GUI was
never launched. A launcher elsewhere may still be on 0.25.1. Previous release described by the skill:
v0.25.1 (`89be1ce0f3f7a5c8bda5c024457295dd5c496261`).

v0.25.1 -> v0.25.2 delta: **129 files changed, +3,451 / -542** (local `git diff --shortstat`). This is a
**bug-fix release**; every headline count is unchanged (see §2). Workspace craft-libs moved from rev
`149eb2fab…` to **`052344f6f86bbcbf44d97259a5720bf7049b2637`** and the storied egui fork from
`14c39fed…` to `8358d9ab…` (`Cargo.toml`). No FreeBSD aarch64 build ships.

## CLI availability (release v0.25.2, from the round context + bundle check)

The ArtCraft Launcher installs `VectorCraft.app` only; `vectorcraft-cli` is a separate release asset, so a
launcher-only install has no `vectorcraft-cli` on `PATH`.

| Fact | Measured value |
|---|---|
| Release asset | `vectorcraft-cli-0.25.2-macos-universal.zip` |
| Size | 150.5 MB — 157,830,782 bytes |
| `SHA256SUMS.txt` entry | `8961ff1b74fe508cd115a860e48d1697167eeb8e3b8e66e477c37d09837a5607  vectorcraft-cli-0.25.2-macos-universal.zip` |
| Release URL | `https://github.com/storytold/vectorcraft/releases/download/v0.25.2/vectorcraft-cli-0.25.2-macos-universal.zip` |
| Bundle `find` result | `ls /Applications/VectorCraft.app/Contents/MacOS` -> `VectorCraft`; `find "/Applications/VectorCraft.app" -name 'vectorcraft-cli'` -> no output |
| Bundle version | `CFBundleShortVersionString` -> `0.25.2`; `CFBundleIdentifier` -> `ai.storyteller.vectorcraft` |

What was run: the bundle `ls`/`find`/`defaults read`/`--version` above. The asset name, size and SHA-256
are the orchestrator's release-asset probe recorded in the round context; they were not re-downloaded in
this pass. `SKILL.md` › How to operate › Getting the CLI is the shipped install recipe.

## 1. Capability claims -> evidence -> tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 1,081 engine command ids, unchanged from v0.25.1 (none added or removed) | every `cmd!(…)` / `query cmd!(…)` literal under `crates/engine/src/`, set-diffed at both tags; `git diff v0.25.1..HEAD -- crates/engine/src` has no added/removed `cmd!` line | implemented |
| 2 | 538 UI commands, unchanged | `crates/ui-egui/src/menus/ui_commands.rs` `UI_COMMANDS`; MCP's copy `crates/mcp/src/ui_catalog.rs` is also 538 | implemented |
| 3 | 33 MCP tools, unchanged | `crates/mcp/src/tools/definitions.rs`: 31 multi-line `tool(` blocks + `tool("undo"…)` / `tool("redo"…)` | implemented |
| 4 | 8 prompts, 4 fixed resources + 4 URI templates, unchanged | `crates/mcp/src/prompts.rs` `PromptDef` entries; `crates/mcp/src/resources.rs` `list()` and `TEMPLATES` | implemented |
| 5 | 34 canonical control methods / 35 accepted strings, unchanged | `crates/ui-egui/src/control.rs` `dispatch()` arms; `command` is an alias of `engine.execute`; `crates/ui-egui/src/control.rs` is unchanged v0.25.1..HEAD | implemented |
| 6 | Control connections must authenticate with a 64-hex token (`auth` or HMAC-SHA256 `auth.challenge`); token file must be owner-only | `apps/vectorcraft/src/{main,automation_args}.rs`; `crates/mcp/src/backend.rs` `control_token()`; `docs/control-protocol.md`; craft-libs rev `052344f6f` `crates/automation/src/security.rs` (`AUTH_METHOD`, `CHALLENGE_METHOD`, `TOKEN_HEX_LEN = 64`, `read_token_file`) | implemented |
| 7 | 8 CLI subcommands incl. `thumbnail`, unchanged | `apps/vectorcraft-cli/src/main.rs` `USAGE`: mcp, run, commands, convert, info, thumbnail, bench, perf; file unchanged v0.25.1..HEAD | implemented |
| 8 | Layered TIFF import: one plain Photoshop layer's straight alpha recovered, verified against the composite over white | `crates/doc/src/decode.rs` `decode_tiff_with_photoshop_layers`, `TiffPhotoshopLayers`; `crates/engine/src/cmd/fileio/load.rs` (TIFF branch); `crates/engine/src/cmd/fileio/psdread.rs` `tiff_layer_transparency` | implemented (new) |
| 9 | 57 open / 61 place extensions, unchanged | `crates/engine/src/cmd/fileio/formats.rs` `OPEN_EXTS`, `PLACE_EXTS`; file unchanged v0.25.1..HEAD | implemented |
| 10 | 35 `FORMATS` entries: 33 readable, 22 writable + `plugin.<id>` | `crates/engine/src/cmd/fileio/formats.rs`: 23 `Format { … }` blocks (21 `read: true`, 22 `write: true`) + 12 `reader(…)` entries | implemented |
| 11 | `SAVE_FORMATS` = vectorcraft, template, pdf, svg, svgz, ai, eps (7) | `crates/engine/src/cmd/fileio/save.rs` (`SAVE_FORMATS`, line 24) | implemented |
| 12 | 57 Photoshop-style filters = 56 `PIXEL_EFFECTS` + `blur.gaussian` | `crates/effects/src/pixel.rs` `PIXEL_EFFECTS: [&str; 56]` (line 49) | implemented |
| 13 | Effect catalogue 134 = 93 direct + 15 warps + 12 Pathfinder + 14 add-on | `crates/effects/src/catalog.rs` `effect_catalog()` (93) and `WARP_STYLES` (15); `crates/effects/src/group.rs` `PATHFINDER_EFFECTS` (12); `crates/effects/src/addons/{color,halftone,path}.rs` (4+1+9) | implemented |
| 14 | 111 tool ids (101 toolbar + 10 add-on) | `crates/tools/src/catalog.rs` `TOOL_GROUPS` (101) + `crates/tools/src/addons.rs` (10 `ToolInfo`) | implemented |
| 15 | 54 `ICON_PANELS` entries, unchanged | `crates/ui-egui/src/state.rs` `ICON_PANELS` | implemented |
| 16 | 29 interface languages = 28 `.tsv` + English | `crates/ui-egui/src/i18n/*.tsv` (28) | implemented |
| 17 | Native file `VERSION = 4`, document `FORMAT_VERSION = 3` | `crates/format/src/lib.rs` re-exports `VERSION` from pinned `craft-vectorcraft-format`; `crates/engine/src/cmd/fileio/save.rs` documents `version?: 4`; `crates/doc/src/limits.rs` `FORMAT_VERSION: u32 = 3` (line 20) | implemented |
| 18 | Scripts run `.js`/`.mjs`/`.jsx`; `.js` reads ES2015 + `?.`/`??`; `.mjs` is a module | `crates/js/src/{lib,module,generator}.rs`; `crates/engine/src/cmd/scripts.rs` `RUN_EXTS`; `docs/mcp.md` › Scripts | implemented |
| 19 | ScriptUI dialogs, XMP `ExternalObject`, XPath | `crates/js/src/{scriptui,xmp,xmp_classes,xpath}.rs`; `crates/engine/src/script/scriptui.rs` | implemented |
| 20 | Partial Illustrator DOM (app, documents, page items, text frames/ranges, styles, fonts, variables); layers/artboards/gradient stops missing; `#engine` refused | `crates/engine/src/script/dom/`; `docs/gaps.md` G6 | partial |
| 21 | File/Folder write only in `Folder.temp`, `Folder.userData` and person-granted paths; grants keyed by SHA-256 | `crates/engine/src/script/{files,folder}.rs`; `crates/engine/src/cmd/scripts.rs` (`script.grants`, `script.grants.revoke`, `Script Grants.json`) | implemented |
| 22 | Startup scripts run from the Startup Scripts folder | `crates/engine/src/script/startup.rs`; `crates/engine/src/cmd/scripts.rs` `script.startup.run` | implemented |
| 23 | Script run transaction: one undo step, rollback, fuel/heap limits | `crates/engine/src/script/mod.rs` (`DEFAULT_FUEL`, `MAX_FUEL`, `HEAP_BYTES`, `MAX_ENGINES`, `ENGINE_HEAP_BYTES`) and the `script.run` param doc | implemented |
| 24 | `.jsx` is still ES5.1 syntax; object rest/spread is a syntax error; no full DOM | `docs/mcp.md` › Scripts; `docs/gaps.md` G6 | partial |
| 25 | 3D: 4 live + 3 Classic effects, Map Art, Graphics, first-light shadows, wireframe; no materials/ray tracing | `crates/effects/src/catalog.rs` (`CLASSIC_REVOLVE`, `CLASSIC_ROTATE`, `threeD.mapArt`, `threeD.mapGraphic`); `crates/effects/src/{solids,revolve}/`; `docs/three-d.md` | implemented (export only for meshes; materials missing) |
| 26 | CDR/CDT read-only; CMX read+write; HP-GL read+write; PICT read; `.pcraft` read as image | `crates/engine/src/cmd/fileio/formats.rs`; `crates/cad/src/hpgl.rs`; `Cargo.toml` `craft-cdr` | implemented |
| 27 | Shape Builder / Divide / Live Paint refuse art past 65,536 segments, 131,072 mapped pieces or the sweep work budget, before changing art | `crates/pathops/src/planar/map.rs` (`map_within`, `TooManyPieces`), `crates/pathops/src/planar/live_paint.rs` (`try_live_paint`), `crates/pathops/src/planar/shape_builder.rs` (`SHAPE_BUILDER_MAX_SEGMENTS`), `crates/pathops/src/budget.rs` `sweep_fits`; `docs/target-app-parity.md` Divide row | implemented (new guard) |
| 28 | PDF export scales an image over 2^27 px / 65,535-px edge and warns, or leaves it out with a size warning | `crates/pdf/src/images.rs` (`MAX_EMBED_PIXELS = 1 << 27`, `MAX_SCALED_EDGE`, `oversize`); `crates/pdf/src/export/images.rs` (`scaled_down`, `too_large`) | implemented (new) |
| 29 | `.ai` export writes dashed strokes in the editing copy; a PDF-compatible `.ai`/PDF-with-editing-data opens on trim boxes by default | `crates/eps/src/ai_ops.rs` (`plain_stroke`, `dash_fits`, `dash_pattern`, `line_style`), used in `crates/eps/src/ai_editing/writer/paints.rs`; `crates/engine/src/cmd/fileio/commands.rs` `document.open` param doc | implemented (new) |
| 30 | Zoom anchors under the pointer off-document, Ctrl+wheel sideways pref, eased wheel zoom, ⌘0 = Fit Artboard in Window | `crates/ui-egui/src/app/view.rs` (`zoom_at_pointer_off_document`, `ctrl_wheel_sideways`, `eased_wheel_zoom`); `crates/ui-egui/src/menus/model.rs` (`replace_defaults(fit_on_screen.id, …)`) | implemented (new) |
| 31 | MCP is stdio-only; no HTTP/SSE/subscribe/sampling/elicitation; live mode needs a control token | `crates/mcp/src/server.rs`; `crates/mcp/src/backend.rs`; `docs/mcp.md` › Not implemented | implemented (limits) |
| 32 | No generative-AI features | `docs/gaps.md` G18; no such command or crate found | not implemented (verified absent) |
| 33 | Desktop `--control` is loopback-only; `--control-token`/`-file`/env or a generated token | `apps/vectorcraft/src/{main,automation_args}.rs`; craft-libs rev `052344f6f` `crates/automation/src/security.rs` | implemented |

Tier labels: implemented = code path exists and is wired; partial/stub = code exists but visibly incomplete;
not implemented = claimed but absent. Every claim here was checked against this tag or, for shared-library
behaviour, against the pinned craft-libs rev.

## 2. Automation-surface counts: v0.25.1 -> v0.25.2

Columns: the previous skill's measured value at v0.25.1 and the value re-measured at v0.25.2 with the same
recipe. **Nothing changed in this release**; the far column is the v0.24.1 reference for context.

| Surface | v0.25.1 | v0.25.2 (measured) | Change | v0.24.1 ref |
|---|---:|---:|---|---:|
| Engine command ids | 1,081 | **1,081** | none | 955 |
| UI commands | 538 | **538** | none | 453 |
| MCP tools | 33 | **33** | none | 33 |
| MCP prompts | 8 | **8** | none | 8 |
| MCP resources | 4 + 4 templates | **4 + 4** | none | 4 + 4 |
| Control methods | 34 canonical / 35 accepted | **34 / 35** | none | 29 / 30 |
| Control authentication | required token | **required token** | none (token file must now be owner-only) | none |
| CLI subcommands | 8 | **8** | none | 7 |
| Browser API | 11 | **11** | none | 11 |
| Open / place extensions | 57 / 61 | **57 / 61** | none | 46 / 50 |
| Save formats | 7 | **7** | none | 7 |
| Format catalogue | 35 (33 read, 22 write) | **35 (33 / 22)** | none | 29 (27/20) |
| Photoshop-style filters | 57 | **57** | none | 57 |
| Effect catalogue | 134 | **134** | none | 132 |
| Tools | 111 | **111** | none | 103 |
| Panels (`ICON_PANELS`) | 54 | **54** | none | 47 |
| Languages (tsv + English) | 29 | **29** | none | 28 |
| Native file version | 4 | **4** | none | 4 |

**Why "unchanged" is a measurement, not an assumption.** Only 129 files changed, and none of the definition
sites did: `git diff v0.25.1..HEAD -U0 -- crates/engine/src | grep 'cmd!('` is empty; `ui_commands.rs`,
`crates/tools/src`, `crates/effects/src`, `crates/mcp/src`, `crates/ui-egui/src/state.rs` and
`crates/engine/src/cmd/fileio/formats.rs` show no added/removed definition lines; `apps/vectorcraft-cli/src/main.rs`
and `apps/vectorcraft-web/src/api.rs` are untouched. The one MCP change is a longer description string for
`ui.livePaintGapOptions` in `crates/mcp/src/ui_catalog.rs` (same 538 entries).

## 3. Exact count recipes (read-only)

```sh
git -C <clone> rev-parse HEAD                                   # b8e28a9f71e78638233896dab6fd709b423c83e5
git -C <clone> diff --shortstat v0.25.1..HEAD                   # 129 files, +3451/-542

# Engine command ids: every cmd! literal, both plain and query forms, set-diffed across tags
python3 -c 'import re,pathlib;print(len({m for p in pathlib.Path("crates/engine/src").rglob("*.rs") for m in re.findall(r"cmd!\(\s*(?:query\s+)?\"([a-z0-9][a-zA-Z0-9.]*)\"",p.read_text(errors="ignore"))}))'   # 1081

# UI commands: four-tuples in UI_COMMANDS (app and MCP copies)
python3 - <<'EOF'
import re
for f in ("crates/ui-egui/src/menus/ui_commands.rs","crates/mcp/src/ui_catalog.rs"):
    t=open(f).read();i=t.index("public const UI_COMMANDS") if "public const" in t else t.index("pub const UI_COMMANDS")
    b=t[i:t.index("\n];",i)];print(f,len(re.findall(r"(?m)^    \(",b)))   # 538, 538
EOF

grep -cE '^\s+tool\($' crates/mcp/src/tools/definitions.rs          # 31 (+2 single-line = 33)
grep -cE '^\s{4}PromptDef \{' crates/mcp/src/prompts.rs             # 8
grep -cE '^\s{4}Template \{' crates/mcp/src/resources.rs             # 4

# Control methods: string patterns of dispatch() arms, plus the `command` alias
python3 - <<'EOF'
import re
t=open("crates/ui-egui/src/control.rs").read();i=t.index("fn dispatch(");j=t.index("\n}\n",i);b=t[i:j]
m=set()
for x in re.finditer(r'(?m)^        ((?:"[a-zA-Z.]+"\s*\|\s*)*"[a-zA-Z.]+")\s*=>',b): m|=set(re.findall(r'"([a-zA-Z.]+)"',x.group(1)))
m-={"test.panic","test.status"};print(len(m), "incl. command ->", len(m)-1, "canonical")   # 35 / 34
EOF

awk '/pub const OPEN_EXTS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -c '^\s*"'   # 57
awk '/pub const PLACE_EXTS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -c '^\s*"'  # 61
awk '/pub const FORMATS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -cE '^\s+Format \{'   # 23
awk '/pub const FORMATS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -cE '^\s+reader\('   # 12 -> 35
grep 'pub const SAVE_FORMATS' crates/engine/src/cmd/fileio/save.rs     # 7 ids incl. eps
grep -n 'PIXEL_EFFECTS: \[' crates/effects/src/pixel.rs               # [&str; 56]

# Effect catalogue = 93 direct calls + 15 warps + 12 Pathfinder + 14 add-ons
python3 - <<'EOF'
import re
t=open("crates/effects/src/catalog.rs").read();i=t.index("pub fn effect_catalog()");j=t.index("\n}\n",i);b=t[i:j]
print(len(re.findall(r'(?m)^\s+[gr]\(',b)) + 4)   # 93
EOF
grep -n 'WARP_STYLES: \[' crates/effects/src/catalog.rs               # 15
grep -n 'PATHFINDER_EFFECTS: ' crates/effects/src/group.rs            # 12
grep -n 'EFFECTS: \[' crates/effects/src/addons/{color,path}.rs        # 4 + 9, halftone 1  => 14

# Tools: TOOL_GROUPS entries + addons::GROUPS
python3 -c 'import re;t=open("crates/tools/src/catalog.rs").read();i=t.index("pub const TOOL_GROUPS");j=t.index("\n];",i);print(len(re.findall(r"\bt\(",t[i:j])))'   # 101 (+10 add-on = 111)
grep -c 'ToolInfo {' crates/tools/src/addons.rs                        # 10

awk '/pub const ICON_PANELS/,/^\];/' crates/ui-egui/src/state.rs | grep -cE '^\s+\('   # 54
ls crates/ui-egui/src/i18n/*.tsv | wc -l                              # 28 (+English = 29)
grep -n 'FORMAT_VERSION' crates/doc/src/limits.rs                     # 3

# This release's definition sites must show no change:
git diff v0.25.1..HEAD -U0 -- crates/engine/src | grep -c '^[+-].*cmd!('   # 0
git diff v0.25.1..HEAD -U0 -- crates/ui-egui/src/menus/ui_commands.rs | grep -c '^[+-]    ('  # 0
```

## 4. Re-measured vs carried forward

- **Re-measured at this tag:** every row in §2; the control auth/token claims (app + MCP client + docs +
  craft-libs `security.rs` at the new rev); the v0.25.2 import/export claims (layered TIFF, trim-box default,
  AI dashed strokes, PDF image limits, path complexity guards); the canvas zoom bindings; the panel, tool,
  language, format and effect sets. Every repo-relative path cited in `SKILL.md` was re-resolved.
- **Carried forward after a path check (not re-derived):** older drawing/paint/type prose from v0.22.0 and
  the v0.25.1 add-on families (Pathfinder, appearance, brushes, symbols, blends, perspective, graph types,
  Affinity import, PDF/`.ai` internals, scripting internals, platform notes). Their evidence paths still
  exist; behaviour was not exercised in this pass.
- **Corrections made this round:** the previous skill's Image Trace pointer `crates/engine/src/cmd/imagetrace*.rs`
  does not exist at this tag — the commands are in `crates/engine/src/cmd/buildcmds/trace.rs`. The thumbnailer
  path is `packaging/linux/ai.storyteller.vectorcraft.thumbnailer`, not a bare `share/thumbnailers/…`.
- **Not measured:** parity percentages, localization scores, hour estimates, real-world `.ai` fidelity,
  GUI behaviour and performance numbers. Those remain project self-assessments.

## 5. Uncertain / not verified

- The control handshake and transport were read from craft-libs at rev `052344f6f` over the public GitHub
  mirror (`crates/automation/src/security.rs`), not from a running server: the app was not launched. The
  `auth`/`auth.challenge` flow, 64-hex token rule, 1 MiB request line, 16 connections, 10 s auth deadline and
  30 s read/write timeout are code facts at that rev.
- `docs/control-protocol.md` (updated in this release) documents authentication but still quotes a **4 MiB**
  request line and a **5-minute** idle wait; the shared transport constants at the pinned rev are 1 MiB and a
  30 s timeout. Code and pin win; treat the doc's two figures as stale. Its method table also omits `ui.find`,
  `ui.type`, `ui.release`, `ui.ime` and `ui.capsLock`; those are dispatch arms in `crates/ui-egui/src/control.rs`.
- `ui.find` semantics come from craft-libs `crates/automation/src/access.rs`; this repo's docs do not describe them.
- No script was executed (no build/run). `.mjs` module linking, ScriptUI layout and grant persistence are
  documented from code and `docs/mcp.md`, not exercised.
- The layered-TIFF recovery is documented from `tiff_layer_transparency`'s guards and tests, not run against a
  real multi-layer TIFF in this pass; the code recovers **one** plain normal-blend layer and returns `None`
  (flattened pixels) for anything else.
- The release asset's size/SHA-256 are from the orchestrator's probe in the round context, not re-downloaded;
  the bundle's version and absence of a CLI were checked locally.

## 6. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `docs/control-protocol.md`: `ui.find`, `ui.type`, `ui.release`, `ui.ime`, `ui.capsLock` missing from the method table | all five are dispatch arms in `crates/ui-egui/src/control.rs` |
| `docs/control-protocol.md`: 4 MiB request line, 5-minute idle wait | craft-libs `MAX_REQUEST_BYTES = 1 << 20`, `IO_TIMEOUT = 30 s` at rev `052344f6f` |
| `README.md` "What's missing": scripting | `script.run`, a partial DOM, ScriptUI and modules ship; only layers/artboards/gradient stops and `#engine` are missing (G6) |
| `docs/file-format-parity.md` summary: formats opened or placed 34 | `OPEN_EXTS` 57, `PLACE_EXTS` 61 |
| `ROADMAP.md` / `docs/target-app-parity.md` percentages and counts | lag the code; treat as self-assessments |

**Drift fixed in this release:** `docs/control-protocol.md` and `docs/mcp.md` now document the control token
and the live-session setup; `docs/effects-parity.md`'s 3D summary row now reads 4 (+3 Classic), matching the
detail row and the code.

## 7. Verification commands (environment)

```sh
git -C <clone> rev-parse HEAD
git -C <clone> diff --shortstat v0.25.1..HEAD
defaults read /Applications/VectorCraft.app/Contents/Info.plist CFBundleShortVersionString   # 0.25.2
/Applications/VectorCraft.app/Contents/MacOS/VectorCraft --version                            # vectorcraft 0.25.2
ls /Applications/VectorCraft.app/Contents/MacOS                                               # VectorCraft (no CLI)
```
