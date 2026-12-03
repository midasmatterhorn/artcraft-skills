# VectorCraft — evidence ledger (tag v0.25.1)

Audit basis: this checkout is tag **`v0.25.1`**, commit **`89be1ce0f3f7a5c8bda5c024457295dd5c496261`**
("List printer queues without waiting for offline Windows drivers", 2026-11-30), clean tree; the `v0.24.1`
ref is present for set diffs. Inspection date **2026-12-03**. The installed VectorCraft.app bundle matches
the tag (`CFBundleShortVersionString 0.25.1`, `CFBundleIdentifier ai.storyteller.vectorcraft`); its binary
prints `vectorcraft 0.25.1`; the GUI was never launched. Previous release described by the skill:
v0.24.1 (`f4922aa7ac99a4f6d56fc68a83a44945207ec610`).

v0.24.1 -> v0.25.1 delta: **2,676 files changed, +929,798 / -213,520** (local `git diff --shortstat`);
**+126 engine command ids, zero removed** (955 -> 1,081), **UI commands 453 -> 538**,
**control methods 29 -> 34 canonical** (+5), **CLI subcommands 7 -> 8** (`thumbnail`), **open/place
extensions 46/50 -> 57/61**, **format catalogue 29 -> 35**, **tools 103 -> 111**, **panels 47 -> 54**,
**languages 28 -> 29**. New capability families: control authentication (token + HMAC challenge),
ES2015/`.mjs`/ScriptUI/XMP/XPath scripting, startup scripts and script grants, CDR/CDT/CMX/PICT/HP-GL/
`.pcraft` formats, 3D Classic Revolve/Rotate + Map Art + Graphics + shadows, and add-ons (Cutting,
Packaging, Path tools, Unit Converter, image cutout, Production Preflight, Retype).

## CLI availability (release v0.25.1, from the round context + bundle check)

The ArtCraft Launcher installs `VectorCraft.app` only; `vectorcraft-cli` is a separate release asset, so a
launcher-only install has no `vectorcraft-cli` on `PATH`.

| Fact | Measured value |
|---|---|
| Release asset | `vectorcraft-cli-0.25.1-macos-universal.zip` |
| Size | 150.3 MB — 157,620,506 bytes |
| `SHA256SUMS.txt` entry | `64afc7dc95b101957ca21b1447ddc6bf73aa09d00260ac2099dcd818d82ccb0c  vectorcraft-cli-0.25.1-macos-universal.zip` |
| Release URL | `https://github.com/storytold/vectorcraft/releases/download/v0.25.1/vectorcraft-cli-0.25.1-macos-universal.zip` |
| Bundle `find` result | `ls /Applications/VectorCraft.app/Contents/MacOS` -> `VectorCraft`; `find "/Applications/VectorCraft.app" -name 'vectorcraft-cli'` -> no output |
| Bundle version | `CFBundleShortVersionString` -> `0.25.1`; `CFBundleIdentifier` -> `ai.storyteller.vectorcraft` |

What was run: the bundle `ls`/`find`/`defaults read` above. The asset name, size and SHA-256 are the
orchestrator's release-asset probe recorded in the round context; they were not re-downloaded in this
pass. `SKILL.md` › How to operate › Getting the CLI is the shipped install recipe.

## 1. Capability claims -> evidence -> tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 1,081 engine command ids (955 at v0.24.1; +126, none removed) | `crates/engine/src/cmd.rs` `cmd!` macro plus every `cmd!(…)` / `query cmd!(…)` literal under `crates/engine/src/` at both tags, set-diffed | implemented |
| 2 | 538 UI commands (453 at v0.24.1; +85) | `crates/ui-egui/src/menus/ui_commands.rs` `UI_COMMANDS` | implemented |
| 3 | 33 MCP tools (unchanged) | `crates/mcp/src/tools/definitions.rs`: 31 multi-line `tool(` blocks + `tool("undo"…)` / `tool("redo"…)` | implemented |
| 4 | 8 prompts, 4 fixed resources + 4 URI templates (unchanged) | `crates/mcp/src/prompts.rs` `PromptDef` entries; `crates/mcp/src/resources.rs` `list()` and `TEMPLATES` | implemented |
| 5 | 34 canonical control methods / 35 accepted strings, +5 | `crates/ui-egui/src/control.rs` `dispatch()` arms; `command` is an alias of `engine.execute` | implemented |
| 6 | Control connections must authenticate with a 64-hex token | `apps/vectorcraft/src/{main,automation_args}.rs`; `crates/mcp/src/backend.rs` (`control_token`); craft-libs rev `149eb2fab` `crates/automation/src/security.rs` (`AUTH_METHOD`, `CHALLENGE_METHOD`, `TOKEN_HEX_LEN = 64`) | implemented (new) |
| 7 | 8 CLI subcommands incl. `thumbnail` | `apps/vectorcraft-cli/src/main.rs` `USAGE`: mcp, run, commands, convert, info, thumbnail, bench, perf | implemented |
| 8 | `thumbnail` writes a PNG for Linux thumbnailers / Windows Explorer | `apps/vectorcraft-cli/src/main.rs` `thumbnail()`; `apps/vectorcraft-thumbnail-handler/` (Windows COM `cdylib`); `packaging/linux` thumbnailer | implemented |
| 9 | 57 open / 61 place extensions; +CDR, CDT, CMX, PICT, HP-GL, PCRAFT | `crates/engine/src/cmd/fileio/formats.rs` `OPEN_EXTS`, `PLACE_EXTS`; CDR/CMX by `craft-cdr`, HP-GL by `crates/cad/src/hpgl.rs`, PICT by `crates/metafile`, `.pcraft` by `pcraftread` | implemented |
| 10 | 35 `FORMATS` entries: 33 readable, 22 writable + `plugin.<id>` | `crates/engine/src/cmd/fileio/formats.rs`: 23 `Format { … }` blocks + 12 `reader(…)` entries | implemented |
| 11 | `SAVE_FORMATS` = vectorcraft, template, pdf, svg, svgz, ai, eps (7) | `crates/engine/src/cmd/fileio/save.rs` | implemented |
| 12 | 57 Photoshop-style filters = 56 `PIXEL_EFFECTS` + `blur.gaussian` | `crates/effects/src/pixel.rs` `PIXEL_EFFECTS: [&str; 56]` | implemented |
| 13 | Effect catalogue 134 = 93 direct + 15 warps + 12 Pathfinder + 14 add-on | `crates/effects/src/catalog.rs` `effect_catalog()`; `WARP_STYLES`; `crates/effects/src/group.rs` `PATHFINDER_EFFECTS`; `crates/effects/src/addons/{color,halftone,path}.rs` | implemented |
| 14 | 111 tool ids (101 toolbar + 10 add-on) | `crates/tools/src/catalog.rs` `TOOL_GROUPS` + `all_tools()` chaining `crates/tools/src/addons.rs` `GROUPS` (PATH_TOOLS 8, Contour 1, 3D Box 1) | implemented |
| 15 | 54 `ICON_PANELS` entries (+7: Production Preflight, Learn, VectorCraft Help, Retype, Fold Lines, Fold Preview, Unit Converter) | `crates/ui-egui/src/state.rs` `ICON_PANELS` | implemented |
| 16 | 29 interface languages = 28 `.tsv` + English (+Gujarati) | `crates/ui-egui/src/i18n/*.tsv`; `gu.tsv` is new vs v0.24.1 | implemented |
| 17 | Native file `VERSION = 4`, document `FORMAT_VERSION = 3` | `crates/format/src/lib.rs` re-exports `VERSION` from pinned `craft-vectorcraft-format`; `document.save` documents `version?: 4`; `crates/doc/src/limits.rs` | implemented |
| 18 | Scripts run `.js`/`.mjs`/`.jsx`; `.js` reads ES2015 + `?.`/`??`; `.mjs` is a module | `crates/js/src/{lib,module,generator}.rs`; `crates/engine/src/cmd/scripts.rs` `RUN_EXTS`; `docs/mcp.md` › Scripts | implemented |
| 19 | ScriptUI dialogs, XMP `ExternalObject`, XPath | `crates/js/src/{scriptui,xmp,xmp_classes,xpath}.rs`; `crates/engine/src/script/scriptui.rs` | implemented |
| 20 | Partial Illustrator DOM (app, documents, page items, text frames/ranges, styles, fonts, variables); layers/artboards/gradient stops missing; `#engine` refused | `crates/engine/src/script/dom/`; `docs/gaps.md` G6 | partial |
| 21 | File/Folder write only in `Folder.temp`, `Folder.userData` and person-granted paths; grants keyed by SHA-256 | `crates/engine/src/script/{files,folder}.rs`; `crates/engine/src/cmd/scripts.rs` (`script.grants`, `script.grants.revoke`, `Script Grants.json`) | implemented |
| 22 | Startup scripts run from the Startup Scripts folder | `crates/engine/src/script/startup.rs`; `crates/engine/src/cmd/scripts.rs` `script.startup.run` | implemented |
| 23 | Script run transaction: one undo step, rollback, fuel/heap limits | `crates/engine/src/script/mod.rs` (`DEFAULT_FUEL`, `MAX_FUEL`, `HEAP_BYTES`, `MAX_ENGINES`, `ENGINE_HEAP_BYTES`) and the `script.run` param doc | implemented |
| 24 | `.jsx` is still ES5.1 syntax; object rest/spread is a syntax error; no full DOM | `docs/mcp.md` › Scripts; `docs/gaps.md` G6 | partial |
| 25 | 3D: 4 live + 3 Classic effects, Map Art, Graphics, first-light shadows, wireframe; no materials/ray tracing | `crates/effects/src/catalog.rs` (`CLASSIC_REVOLVE`, `CLASSIC_ROTATE`, `threeD.mapArt`, `threeD.mapGraphic`); `crates/effects/src/{solids,revolve}/`; `docs/three-d.md` | implemented (export only for meshes; materials missing) |
| 26 | CDR/CDT read-only; CMX read+write; HP-GL read+write; PICT read; `.pcraft` read as image | `crates/engine/src/cmd/fileio/formats.rs`; `crates/cad/src/hpgl.rs`; `Cargo.toml` `craft-cdr` | implemented |
| 27 | Add-ons: Cutting, Packaging, Path tools, Units, image cutout, Preflight, Retype | `crates/engine/src/cmd/addons/{cutting,packaging,pathtools,image,units}.rs`; `crates/engine/src/cmd/preflight.rs`; `type.retype` in `crates/engine/src/cmd/typecmd/` | implemented |
| 28 | MCP is stdio-only; no HTTP/SSE/subscribe/sampling/elicitation | `crates/mcp/src/server.rs`; `docs/mcp.md` › Not implemented | implemented (limits) |
| 29 | No generative-AI features | `docs/gaps.md` G18; no such command or crate found | not implemented (verified absent) |
| 30 | Desktop `--control` is loopback-only; `--control-token`/`-file`/env or a generated token | `apps/vectorcraft/src/{main,automation_args}.rs`; craft-libs `crates/automation/src/security.rs` at rev `149eb2fab` | implemented |

## 2. Automation-surface counts: v0.24.1 -> v0.25.1

| Surface | v0.24.1 | v0.25.1 (measured) | Change |
|---|---:|---:|---|
| Engine command ids | 955 | **1,081** | +126, none removed |
| UI commands | 453 | **538** | +85 |
| MCP tools | 33 | **33** | unchanged |
| MCP prompts | 8 | **8** | unchanged |
| MCP resources | 4 fixed + 4 templates | **4 + 4** | unchanged |
| Control methods | 29 canonical / 30 accepted | **34 / 35** | +5 |
| Control authentication | none | **required token** | new |
| CLI subcommands | 7 | **8** | +1 (`thumbnail`) |
| Browser API | 11 | **11** | unchanged |
| Open / place extensions | 46 / 50 | **57 / 61** | +11 / +11 |
| Save formats | 7 | **7** | unchanged |
| Format catalogue | 29 (27 read, 20 write) | **35 (33 read, 22 write)** | +6 entries |
| Photoshop-style filters | 57 | **57** | unchanged |
| Effect catalogue | 132 with the full recipe | **134** | +2 (Classic Revolve, Classic Rotate) |
| Tools | 103 with the full recipe | **111** | +8 |
| Panels (`ICON_PANELS`) | 47 | **54** | +7 |
| Languages (tsv + English) | 27 + 1 = 28 | **28 + 1 = 29** | +1 (Gujarati) |
| Native file version | 4 | **4** | unchanged |

**Corrections to the previous skill's counts (measured the same way at both tags):**

- **Effect catalogue**: the previous 118 = 91 direct + 15 warps + 12 Pathfinder. That omitted the
  `effect_catalog()` add-on entries that already shipped at v0.24.1 (4 Color Effects + 1 Vector Halftone +
  9 Path effects = 14). With them, v0.24.1 = **132** and v0.25.1 = **134**.
- **Tools**: the previous 94 counted only the quoted `t("…")` entries in `TOOL_GROUPS`. The full
  `all_tools()` set is `TOOL_GROUPS` + `addons::GROUPS`; measured that way v0.24.1 = **103** and
  v0.25.1 = **111**. Four add-on tools (Trim at Crossings, Enclosing Lasso, Polygonal Lasso, Smart Pen)
  moved into toolbar groups in v0.25.1 and were removed from `addons::GROUPS` so each lists once.
- **Control methods**: +5 (`ui.find`, `ui.type`, `ui.release`, `ui.ime`, `ui.capsLock`), not a rename.

## 3. Exact count recipes (read-only)

```sh
git -C <clone> rev-parse HEAD                                   # 89be1ce0f3f7a5c8bda5c024457295dd5c496261
git -C <clone> diff --shortstat v0.24.1..HEAD                   # 2676 files, +929798/-213520

# Engine command ids: every cmd! literal, both plain and query forms, set-diffed across tags
python3 -c 'import re,pathlib;print(len({m for p in pathlib.Path("crates/engine/src").rglob("*.rs") for m in re.findall(r"cmd!\(\s*(?:query\s+)?\"([a-z0-9][a-zA-Z0-9.]*)\"",p.read_text(errors="ignore"))}))'   # 1081

# UI commands: four-tuples in UI_COMMANDS
python3 - <<'EOF'
import re;t=open("crates/ui-egui/src/menus/ui_commands.rs").read();i=t.index("pub const UI_COMMANDS");b=t[i:t.index("\n];",i)];print(len(re.findall(r"(?m)^    \(",b)))   # 538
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
m-={"test.panic","test.status"};print(len(m), sorted(m))                    # 35 incl. `command`
EOF

awk '/pub const OPEN_EXTS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -c '^\s*"'   # 57
awk '/pub const PLACE_EXTS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -c '^\s*"'  # 61
awk '/pub const FORMATS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -cE '^\s+Format \{'   # 23
awk '/pub const FORMATS/,/^\];/' crates/engine/src/cmd/fileio/formats.rs | grep -cE '^\s+reader\('   # 12 -> 35
grep 'pub const SAVE_FORMATS' crates/engine/src/cmd/fileio/save.rs     # 7 ids incl. eps
grep -n 'PIXEL_EFFECTS: \[' crates/effects/src/pixel.rs               # [&str; 56]

# Effect catalogue = direct calls in effect_catalog() + 4 v.push tails + 15 warps + 12 Pathfinder + 14 add-ons
python3 - <<'EOF'
import re
t=open("crates/effects/src/catalog.rs").read();i=t.index("pub fn effect_catalog()");j=t.index("\n}\n",i);b=t[i:j]
print(len(re.findall(r'(?m)^\s+[gr]\(',b)) + 4)   # 93 direct
EOF
grep -n 'WARP_STYLES: \[' crates/effects/src/catalog.rs               # 15
grep -n 'PATHFINDER_EFFECTS: ' crates/effects/src/group.rs            # 12
# add-ons: crates/effects/src/addons/color.rs EFFECTS [&str; 4]; halftone.rs one entry; path.rs 9 entries  # 14

# Tools: TOOL_GROUPS entries + addons::GROUPS (PATH_TOOLS 8 + Contour 1 + 3D Box 1)
python3 -c 'import re;t=open("crates/tools/src/catalog.rs").read();i=t.index("pub const TOOL_GROUPS");j=t.index("\n];",i);print(len(re.findall(r"\bt\(",t[i:j])))'   # 101 (+10 add-on = 111)
grep -c 'ToolInfo {' crates/tools/src/addons.rs                        # 10 (PATH_TOOLS 8, CONTOUR 1, BOX_3D 1)

awk '/pub const ICON_PANELS/,/^\];/' crates/ui-egui/src/state.rs | grep -cE '^\s+\('   # 54
ls crates/ui-egui/src/i18n/*.tsv | wc -l                              # 28 (+English = 29)
grep -n 'FORMAT_VERSION' crates/doc/src/limits.rs                     # 3
```

## 4. Re-measured vs carried forward

- **Re-measured at this tag:** every row in section 2; the control-auth/token claims (app + shared
  transport at the pinned craft-libs rev); the scripting language, ScriptUI, XMP/XPath, file-grant and
  startup-script claims; all new format entries and their modules; the 3D Classic/Map Art/Graphics/shadow
  commands; add-on command families; panel/language/tool sets. Every repo-relative path cited in
  `SKILL.md` was re-resolved.
- **Carried forward after a path check (not re-derived):** older drawing/paint/type prose from v0.22.0
  (Pathfinder, appearance, brushes, symbols, blends, perspective, graph types, Affinity import,
  PDF/`.ai` internals, platform notes). Their evidence paths still exist; behaviour was not exercised.
- **Not measured:** parity percentages, localization scores, hour estimates, real-world `.ai` fidelity,
  GUI behaviour and performance numbers. Those remain project self-assessments.

## 5. Uncertain / not verified

- The control handshake was read from the pinned craft-libs rev (`crates/automation/src/{args,security}.rs`),
  not from a running server: the app was not launched. The `auth`/`auth.challenge` flow, 64-hex token rule,
  1 MiB line, 16 connections, 10 s auth deadline and 30 s I/O are code facts at that rev.
- `ui.find` semantics come from craft-libs `crates/automation/src/access.rs`; the docs in this repo do not
  describe it. `ui.type`/`ui.release`/`ui.ime`/`ui.capsLock` are dispatch arms in `control.rs`; their
  parameter details are not documented in `docs/control-protocol.md`.
- No script was executed (no build/run). `.mjs` module linking, ScriptUI layout and grant persistence are
  documented from code and `docs/mcp.md`, not exercised.
- The release asset's size/SHA-256 are from the orchestrator's probe in the round context, not re-downloaded;
  the bundle's absence of a CLI and its version were checked locally.
- The previous skill's 118 effect entries and 94 tools were re-measured and corrected here; the older
  27/28 language and 44/47 panel figures match the previous tags under the same recipes.

## 6. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `docs/control-protocol.md`: "The port has no authentication" | every connection authenticates with a 64-hex token (`auth` or `auth.challenge`) |
| `docs/control-protocol.md`: 4 MiB request line, 5-minute idle, transport `apps/vectorcraft/src/control_server.rs` | shared transport: 1 MiB line, 30 s I/O, 10 s auth deadline; `control_server.rs` is deleted, the server lives in craft-libs `craft::automation::server` |
| `docs/control-protocol.md` method table | omits `ui.find`, `ui.type`, `ui.release`, `ui.ime`, `ui.capsLock` |
| `README.md` "What's missing": scripting | `script.run`, a partial DOM, ScriptUI and modules ship; only layers/artboards/gradient stops and `#engine` are missing (G6) |
| `docs/file-format-parity.md` summary: formats opened or placed 34 | `OPEN_EXTS` 57, `PLACE_EXTS` 61 |
| `docs/effects-parity.md` 3D summary row: 4 (+1 Classic) | code and the same doc's detail row have 4 live + 3 Classic |
| `docs/mcp.md` control/script sections | do not mention control authentication; `/Applications` bundle docs still print older counts |

## 7. Verification commands (environment)

```sh
git -C <clone> rev-parse HEAD
defaults read /Applications/VectorCraft.app/Contents/Info.plist CFBundleShortVersionString   # 0.25.1
/Applications/VectorCraft.app/Contents/MacOS/VectorCraft --version                            # vectorcraft 0.25.1
ls /Applications/VectorCraft.app/Contents/MacOS                                               # VectorCraft (no CLI)
```
