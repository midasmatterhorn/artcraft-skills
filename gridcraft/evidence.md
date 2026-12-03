# GridCraft — evidence ledger (tag v0.20.0)

Audit basis: this checkout is tag **`v0.20.0`**, commit **`fc9fd456b70041e7beced6d295085b83349c3ea3`** ("Release: GridCraft v0.20.0"). Inspection date **2026-12-03**. The installed GridCraft bundle matches the tag: `Info.plist` `CFBundleShortVersionString` 0.20.0, `CFBundleIdentifier` `ai.storyteller.gridcraft`, and its binary prints `GridCraft 0.20.0` (run with `--version` only; the GUI was never launched). The previous release this skill described was **v0.19.1** (`476448d7d9f3a5f8e93fcf7d98b47fd52293fe7f`), also present in the checkout and inspected for id/count diffs.

**v0.19.1 → v0.20.0 delta (from `git diff v0.19.1..HEAD`, not release notes):** 511 files changed, +59,871/−13,858 lines. **+6 command ids, none removed** (385 → 391): `analysis.addSparklines`, `analysis.addTotal`, `chart.setValuesRange`, `data.validationList`, `insert.wordArt`, `wordArt.set`. Catalog **282/296 (95.3%)** (was 281/296; `insert.wordArt` added). Chart kinds **26 → 28** (`LineStacked100`, `LineStacked100Markers`); shape kinds **10 → 11** (WordArt); functions **513 → 514 by name / 504 → 505 working** (GETPIVOTDATA); advertised UI-only ids **18 → 23** (`ui.window.{minimize,maximize,close,beginResize}`, `ui.selectionMode`; `ui.quickAnalysis` served but unlisted). MCP tools 22 and CLI subcommands 12 are unchanged; control methods stay 35 names / 30 arms; shortcuts 72 (+5 macOS); key-tips 413; languages 19; check categories 14. New behaviour: PDF Arabic shaping/embedding and RTL PDF geometry; `.xls` cell formatting + validation import; ODS displayed text; native JSON through `craft-gridcraft-format`; MCP `--connect` loopback-only; nightly channel isolation; print caps (2,000 pages, 4,000,000 chart primitives, 512 MiB images); unedited chart XML preserved. **Correction:** `insert.pivotChart` existed at v0.19.1 (the previous skill wrongly said it did not).

## CLI availability and live measurements (2026-12-03)

The ArtCraft Launcher installs `GridCraft.app` only; `gridcraft-cli` is a separate release asset, so a
launcher-only install has no `gridcraft-cli` on `PATH`. Measured this round:

| Fact | Measured value |
|---|---|
| Release asset | `gridcraft-cli-0.20.0-macos-universal.zip` |
| Size | 20.1 MB — `content-length: 21049868` |
| `SHA256SUMS.txt` entry | `bc35bdc767ee4e058688d4c96b70946163bfb2ed5aea009af6d9521d2b14f9cd  gridcraft-cli-0.20.0-macos-universal.zip` |
| Release URL | `https://github.com/storytold/gridcraft/releases/download/v0.20.0/gridcraft-cli-0.20.0-macos-universal.zip` |
| Bundle `find` result | `ls /Applications/GridCraft.app/Contents/MacOS` → `GridCraft`; `find "/Applications/GridCraft.app" -name 'gridcraft-cli'` → no output |
| On `PATH` | `command -v gridcraft-cli` → nothing |
| Extracted binary | Mach-O universal (x86_64 + arm64), 53,737,376 bytes; one folder with 19 files (binary, README, ATTRIBUTION, NOTICE, 3 licences and 13 OFL font licences) |

What was run end to end (throwaway scratch directory; the shipped recipe installs to `~/.local/bin`):

```sh
$ curl -fsSLO ".../v0.20.0/gridcraft-cli-0.20.0-macos-universal.zip"   # plus SHA256SUMS.txt
$ shasum -a 256 gridcraft-cli-0.20.0-macos-universal.zip
bc35bdc767ee4e058688d4c96b70946163bfb2ed5aea009af6d9521d2b14f9cd  gridcraft-cli-0.20.0-macos-universal.zip
$ grep 'cli-0.20.0' SHA256SUMS.txt
bc35bdc767ee4e058688d4c96b70946163bfb2ed5aea009af6d9521d2b14f9cd  gridcraft-cli-0.20.0-macos-universal.zip
$ unzip -oq gridcraft-cli-0.20.0-macos-universal.zip
$ ./gridcraft-cli-0.20.0-macos-universal/gridcraft-cli --version
gridcraft-cli 0.20.0
$ ./gridcraft-cli-0.20.0-macos-universal/gridcraft-cli --help | head -1
usage:
$ ./gridcraft-cli-0.20.0-macos-universal/gridcraft-cli --launch-profile nightly-v1 --version
gridcraft-cli: --launch-profile belongs to the GridCraft desktop app, not this CLI   # exit 2
```

Live counts from the **shipped 0.20.0 binary** (not from source reading):

```text
$ gridcraft-cli commands --json | python3 ...
commands: 391
shortcut-bearing specs: 72
$ gridcraft-cli functions --json | python3 ...
functions listed: 516            # 514 Excel names + USDOLLAR + ECMA.CEILING
categories: 14
$ printf initialize/tools-list/resources-list/prompts-list | gridcraft-cli mcp
protocol: 2025-06-18
tools: 22
resources: 3
prompts: []
```

Live headless behaviour checks:

```text
$ gridcraft-cli run --out t.xlsx --cmd 'file.new' \
    --cmd 'range.setValues={"range":"A1","values":[["مرحبا بالعالم","123"],["x",5],["y",7]]}' \
    --cmd 'insert.wordArt={"text":"HELLO","style":"Midnight","at":"D2"}' \
    --cmd 'analysis.addTotal={"range":"B2:B3","function":"sum"}' \
    --cmd 'analysis.addSparklines={"range":"B2:B3","type":"line"}' --quiet
wrote t.xlsx (5424 bytes)
$ gridcraft-cli check t.xlsx
t.xlsx  formulas 1: 1 checked, 1 matched, 0 mismatched … round trip: ok   # exit 0
$ gridcraft-cli run --in t.xlsx --cmd 'file.exportPdf={"path":"t.pdf"}' --quiet
$ grep -a -c '/Subtype /Type3' t.pdf        # 1
$ grep -a -c '/ActualText' t.pdf            # 1  (UTF-16BE FEFF0645… = the Arabic string)
$ gridcraft-cli run --in t.xlsx --cmd 'wordArt.set={"id":1,"text":"BYE"}' --out t3.xlsx --quiet
# succeeds, so the WordArt shape survived the XLSX round trip
$ gridcraft-cli convert t.xlsx t.json && gridcraft-cli convert t.json t2.xlsx
$ gridcraft-cli check t2.xlsx                # round trip: ok (native JSON keeps the workbook)
$ gridcraft-cli run --quiet --out p.xlsx … insert.pivotTable … && gridcraft-cli eval \
    '=GETPIVOTDATA("Sum of Sales",Sheet2!A3,"Region","East")' --in p.xlsx
15
$ gridcraft-cli eval '=GETPIVOTDATA("Sum of Sales",Sheet2!A3,"Region","Nowhere")' --in p.xlsx
#REF!
$ gridcraft-cli sandbox-check
sandbox: available (sandbox-exec with a deny-by-default profile (checked again at each launch))
denied: read the canary … denied: UDP socket … denied: list the home directory
works: start a thread … works: read an allowed file
result: every attempt is as the sandbox requires        # exit 0
```

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **391 engine commands** at v0.20.0 (385 at v0.19.1; +6/−0) | `cmd!` first-literal ids reachable from `command_specs()` (`crates/engine/src/cmd.rs:162-194`) plus explicit `CommandSpec { id: … }` literals; live `gridcraft-cli commands --json` = 391 | implemented |
| 2 | **282/296 Excel catalog ids (95.3%)**; all 282 headless | `crates/engine/src/catalog.rs` (296 ids) ∩ registry = 282; generated `docs/parity-checklist.md` ("282 / 296", headless 282 yes / 14 no); 14 missing listed there | implemented metric |
| 3 | **WordArt / Decorative Text**: `insert.wordArt`, `wordArt.set`, 10 presets, 1,000 chars, XLSX round-trip | `crates/engine/src/cmd/wordart.rs:31,85,94`; `crates/model/src/features.rs:921`; `crates/xlsx/src/drawing.rs:273-282,721,751-762`; live insert + reopen + `wordArt.set` succeeded | implemented |
| 4 | **Quick Analysis**: `analysis.addTotal`, `analysis.addSparklines`, 5-tab Ctrl+Q popup, `ui.quickAnalysis` | `crates/engine/src/cmd/quick_analysis.rs:15-47`; `crates/ui-egui/src/quick_analysis.rs:1-40,94-95`; `crates/ui-egui/src/app/commands.rs:308`; `crates/ui-egui/src/ribbon/shortcuts.rs:3,55`; `crates/ui-egui/src/keymap.rs:44-45,185` | implemented |
| 5 | **Chart source outline drag → `chart.setValuesRange`** (four corners, Esc cancels, series formatting kept) | `crates/engine/src/chart_data.rs:1-30`; `crates/engine/src/cmd/extra.rs:66`; `crates/engine/src/cmd/extra/chart.rs:243-256`; `docs/chart-parity.md` "Drag the source-data outline" | implemented |
| 6 | **28 ChartKinds** (+2: 100% stacked line ± markers); doughnut = one ring per series | `crates/model/src/features.rs:504-505`; `crates/model/src/features.rs` `ChartKind`; `docs/chart-parity.md` "Total 28 (~47%)" | implemented metric |
| 7 | **11 shape kinds incl. WordArt** | `crates/model/src/features.rs:905-925` (`ShapeKind` variants: Rectangle … Ink, WordArt, Equation) | implemented |
| 8 | **514/523 worksheet functions, 505 working** (+GETPIVOTDATA) | `crates/functions/src/*.rs` `f!` outside tests ∪ `SPECIAL_FUNCTIONS` minus `USDOLLAR`/`ECMA.CEILING`; live `functions --json` = 516; `docs/function-parity.md` "514 / 523 … 505"; stubs 7 CUBE + WEBSERVICE + FILTERXML (`crates/functions/src/info.rs:429-489`) | implemented metric |
| 9 | **GETPIVOTDATA evaluates** (126 pairs max; missing item → `#REF!`) | `crates/calc/src/pivotdata.rs:1-15`; dispatch `crates/calc/src/eval/call.rs:86`; live CLI returned 15 and `#REF!` | implemented |
| 10 | **PDF Arabic shaping/embedding + RTL PDF geometry** | `crates/pdf/src/arabic.rs:1-107` (harfrust, `unicode_bidi`, subset Type3, ActualText); `crates/pdf/src/lib.rs:10,925-970`; `crates/engine/src/cmd/print.rs:173-190,228`; live PDF contains Type3 + UTF-16BE ActualText; `docs/localization-parity.md` line 10/94 | implemented (rendered PDF inspected) |
| 11 | **`.xls` import now carries cell formatting and data validation** | `crates/xlsx/src/xls.rs:100-149` (styles, overview text), `:235-290` (widths/heights/view/validations), `:335-430` (`font_of`, `border_style`, `style_of`); conditional formats read then dropped with a warning (`:117-124`) | implemented (no `.xls` corpus exercised) |
| 12 | **ODS import includes displayed text** | `crates/xlsx/src/ods.rs:1-35` (`craft-ods`, typed values, displayed text, merges; cached results as constants) | implemented |
| 13 | **Native JSON workbook** (`.json`/`.scjson`) read/write, byte-golden, macros kept | `crates/engine/src/io.rs:45,324`; `crates/engine/src/tests/json_golden.rs`; `Cargo.toml` `craft-gridcraft-format`; live xlsx→json→xlsx round trip clean | implemented |
| 14 | **Unedited embedded chart keeps its original chart part** | `crates/model/src/preserved.rs` `PreservedChart`; `crates/xlsx/src/passthrough.rs`; `docs/chart-parity.md` "A chart that was not edited keeps its original chart part … (#1668)" | implemented |
| 15 | **Print caps**: 2,000 pages, 4,000,000 chart primitives, 512 MiB images | `crates/engine/src/cmd/print.rs:54,109`; `crates/pdf/src/lib.rs:647` `MAX_DOC_IMAGE_BYTES` | implemented |
| 16 | **Control channel token required**; 10 s auth, 4 KiB first line, 16 waiting, 64 MiB later lines | `apps/gridcraft/src/control_server.rs:23-38`; `crates/mcp/src/control_auth.rs:19-21` (`MIN_TOKEN_LEN`, `MAX_AUTH_LINE`), `:59-68` (constant-time check) | implemented |
| 17 | **MCP `--connect` only dials loopback** (token never crosses the network) | `crates/mcp/src/backend.rs:56-65` (`!sa.ip().is_loopback()` → `PermissionDenied`) | implemented |
| 18 | **Nightly isolation**: separate profile/icons, refuses `--control`, own token root | `apps/gridcraft/src/main.rs:307-409` (`prepare_launch`, `nightly_control_refused`, `set_token_root`); `crates/mcp/src/control_auth.rs:71-105`; `apps/gridcraft/src/build_flavor.rs` | implemented |
| 19 | **CLI**: 12 subcommands, `--help` now works, launcher flags exit 2, strict script JSON | `apps/gridcraft-cli/src/main.rs:56-115` (usage, `--help`, `launch_profile_argument` refusal), `:417-445` (unknown JSON keys error); live `--help` and exit-2 check | implemented |
| 20 | **22 MCP tools / 3 resources / protocol 2025-06-18 / prompts empty** | `crates/mcp/src/{tools,server}.rs`; live `tools/list`, `resources/list`, `prompts/list`; `craft-mcp-server` re-export | implemented |
| 21 | **23 advertised UI-only ids** (+5) plus unlisted `ui.quickAnalysis` | `crates/ui-egui/src/control.rs:262-300`; handlers `crates/ui-egui/src/app/commands.rs:196-215,308,330`; `ui.quickAnalysis` absent from the array (grep) | implemented |
| 22 | **35 control method names / 30 arms**, plus command-id passthrough | `crates/ui-egui/src/control.rs` `handle()` + `find_command` fallthrough; unchanged name set between tags | implemented |
| 23 | **`check` compares 14 categories**, 100,000-file / depth-32 directory scan | `apps/gridcraft-cli/src/check.rs:51-53,192-231`; `apps/gridcraft-cli/src/check/fidelity.rs` (14 `Diffs::new`) | implemented |
| 24 | **Sandbox is real on this Mac** (`sandbox-exec`, deny-by-default, exit 0) | `crates/sandbox/src/{lib,policy,canary,probe,macos,linux}.rs`; `apps/gridcraft-cli/src/sandbox_check.rs`; live run printed 10 denials + 2 works, exit 0 | implemented (groundwork: only `sandbox-check` starts it) |
| 25 | **Python cells never run**; no `PY` function | `crates/engine/src/cmd/python.rs:3,106`; 9 absent names include PY | implemented (storage only) |
| 26 | **Regional formats are groundwork only** | `crates/core/src/region.rs`, `crates/model/src/workbook.rs:331-335`; only re-export + default constructor use it (grep) | not implemented (verified absent) |
| 27 | **No `.xls`/`.xlsb`/`.ods`/`.slk` write; encryption read-only; macros never run; slicers/timelines not saved; no Power Query/From Web** | `crates/engine/src/io.rs:504-540` (save refusals); `crates/xlsx/src/crypto.rs:1-40`; `docs/gaps.md`; catalog missing list | not implemented (verified absent) |
| 28 | **Save semantics**: only `.xlsx`/`.json` clear the dirty flag | `crates/engine/src/cmd/file.rs:133-200` (`save`) | implemented |
| 29 | **Excel-open harness exists**; project reports 24/25 synthetic files clean | `packaging/windows/excel-open-check/{README.md,check.ps1}`; `docs/gaps.md` §1 | implemented (project-reported; not run here) |
| 30 | **Web API `window.gridcraft`** with `request/execute/commands/docInspect/uiInspect/screenshot` | `apps/gridcraft-web/src/api.rs:1-12,73-105`; `apps/gridcraft-web/src/host.rs`; the timeout comes from shared `craft-web-api` (30 s default) | implemented (not exercised in a browser here) |

## 2. Count ledger — v0.19.1 → v0.20.0 (method named)

| Surface | v0.19.1 (measured) | v0.20.0 (measured) | Method |
|---|---:|---:|---|
| Engine commands | 385 | **391** (+6, none removed) | `cmd!` first-literal ids reachable from `command_specs()` + explicit `CommandSpec` ids; live CLI `commands --json` |
| Catalog coverage | 281 / 296 | **282 / 296** (95.3%) | distinct `crates/engine/src/catalog.rs` ids ∩ registered ids; cross-checked with generated `docs/parity-checklist.md` |
| MCP tools | 22 | **22** (same names) | `tool(` definitions in `crates/mcp/src/tools.rs`; live `tools/list` |
| CLI subcommands | 12 | **12** (same names) | `Some(…)` arms of `main()`'s dispatch; `--help` is not a subcommand |
| Control method names / arms | 35 / 30 | **35 / 30** | `handle()` match arms in `crates/ui-egui/src/control.rs` (aliases share an arm) |
| Advertised UI-only ids | 18 | **23** (+5: `ui.window.minimize/maximize/close/beginResize`, `ui.selectionMode`) | entries in the `engine.commands` "ui" array; `ui.quickAnalysis` is served but unlisted |
| Shortcut bindings (command specs) | 72 | **72** | non-`None` 4th `cmd!` argument (+5 `shortcut_mac` overrides); live CLI agrees |
| Key-tip sequences | 413 | **413** | `crates/ui-egui/src/keytips/keytips.json` `sequences` = generated table entries |
| Interface languages | 19 | **19** | `Language::ALL` in `crates/ui-egui/src/i18n.rs` |
| Chart kinds | 26 | **28** (+`LineStacked100`, `LineStacked100Markers`) | `ChartKind` variants in `crates/model/src/features.rs` |
| Shape kinds | 10 | **11** (+`WordArt`) | `ShapeKind` variants in `crates/model/src/features.rs` |
| Worksheet functions | 513 / 523 by name, 504 working | **514 / 523, 505 working** (+`GETPIVOTDATA`) | `f!` names outside test modules ∪ `SPECIAL_FUNCTIONS` − non-Excel names; live `functions --json` = 516 |
| MCP resources | 3 | **3** | `resources()` in `crates/mcp/src/server.rs`; live `resources/list` |
| `check` categories | 14 | **14** | `Diffs::new` calls in `apps/gridcraft-cli/src/check/fidelity.rs` |
| Backstage pages | 9 | **9** | `Page::ALL` in `crates/ui-egui/src/backstage.rs` |
| Built-in samples | 3 | **3** | `SAMPLES` in `crates/engine/src/sample.rs` |
| Paper sizes | — | **24** | `PAPERS` in `crates/model/src/paper.rs` |
| WordArt presets | — | **10** | `STYLES` in `crates/engine/src/cmd/wordart.rs` |

Deliberately **not** counted as headline numbers: formats (enumerated from `FileKind` and save/export paths), control/synthetic-input limits (quoted from constants), chart point budgets (quoted from constants), and the project's own estimate percentages (`docs/target-app-parity.md`: ~75% breadth, ~50% ready), which are estimates.

## 3. Uncertain / not verified

- **GUI behaviour is not exercised.** No window was launched. Anything phrased "the dialog does X" is code-derived.
- **`.xls`, `.xlsb`, `.ods` import depth** was read from the adapters and compared with v0.19.1; no corpus files were available, so the new `.xls` formatting/validation path was not exercised on a real file.
- **Excel compatibility** was not run here (the COM harness needs Windows + Excel). `docs/gaps.md` reports 24/25 synthetic files opening cleanly; a real-world corpus remains unproven.
- **Arabic PDF** was verified only by inspecting one exported PDF (Type3 font object + UTF-16BE `ActualText` for the Arabic string); page appearance was not viewed, and RTL mirroring rests on `crates/engine/src/cmd/print.rs:173-190` + `tests`.
- **`window.gridcraft`** was not exercised in a browser; the 30 s timeout is `craft-web-api`'s default in craft-libs.
- **Nightly channel** was not run; claims rest on `build_flavor.rs`, `launch_profile.rs`, `main.rs` and the release workflow files.
- **UI-only command behaviour** (`ui.window.*`, `ui.selectionMode`, `ui.quickAnalysis`) was read in `app/commands.rs`, not observed.
- **Chart outline drag** was not dragged; it rests on `chart_data.rs`, the command and the UI test `crates/ui-egui/tests/it/chart_data_drag.rs`.
- **Accessibility-tree coverage**, **PDF CJK coverage**, **Devanagari/Thai** and **large-workbook limits** are carried from the previous audit / project docs.
- Counts from `commands --json` and `functions --json` were taken from the shipped 0.20.0 CLI, which matches the tag (`--version` 0.20.0); the CLI and app share the engine crate.

## 4. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `README.md:211`: "covers 89% of standard ribbon commands" | 282/296 = 95.3% (generated checklist) |
| `docs/target-app-parity.md:16`: "281 / 296 (94.9%)" | 282/296 (95.3%) |
| `docs/target-app-parity.md:58`: "321 command ids registered" | 391 registered (live CLI + source extraction) |
| `docs/gaps.md:116`, `docs/ui-parity.md:111`: "59 command shortcuts" | 72 shortcut bindings on command specs (+5 macOS overrides) |
| `docs/cli.md:4-7`: `.xls` imports values/formulas/number formats/widths/heights/names, "fonts, fills, borders … are not imported" | `crates/xlsx/src/xls.rs` maps fonts, fills, borders, alignment and data validation |
| `docs/feature-names.md:9`: SmartArt/WordArt are "catalog labels for pending features" | `insert.wordArt` is implemented (282/296) |
| `docs/localization-parity.md` CJK row: "PDF can't export" | line 94 says CJK uses the predefined CID font; row is stale |
| `docs/control-protocol.md` method table | omits the new `ui.window.*`/`ui.selectionMode` UI-only commands (handlers + `engine.commands` are authoritative) |
| `docs/function-parity.md` | now agrees with code (514/523 by name, 505 working, 9 missing, 9 stubs) |
| `docs/parity-checklist.md` | matches code (282/296; generated) |

## 5. Verification (read-only, reproduced for this ledger)

Counts from source at each tag (uses `git show <ref>:<path>`, so nothing is checked out or modified):

```python
# run from the checkout root: python3 counts.py HEAD   /   python3 counts.py v0.19.1
import json, re, subprocess, sys
REF = sys.argv[1] if len(sys.argv) > 1 else "HEAD"
def show(p):
    return subprocess.run(["git", "show", f"{REF}:{p}"], capture_output=True, text=True).stdout
def files(pre):
    out = subprocess.run(["git", "ls-tree", "-r", "--name-only", REF, "--", pre],
                         capture_output=True, text=True).stdout.split()
    return [f for f in out if f.endswith(".rs")]

ids = set()
for f in files("crates/engine/src"):
    src = show(f)
    ids |= set(re.findall(r'cmd!\s*\(\s*(?:query\s+|noundo\s+)?"([^"]+)"', src))
    ids |= set(re.findall(r'CommandSpec\s*\{\s*id:\s*"([^"]+)"', src))
print("engine commands:", len(ids))

cat = re.search(r'pub const CATALOG[^=]*=\s*&\[(.*?)\n\];', show("crates/engine/src/catalog.rs"), re.S).group(1)
cat_ids = []
for m in re.finditer(r'\(\s*"([^"]+)",\s*"([^"]+)",\s*"([^"]+)",\s*"([^"]+)"\s*\)', cat):
    if m.group(1) not in cat_ids:
        cat_ids.append(m.group(1))
print("catalog:", sum(i in ids for i in cat_ids), "/", len(cat_ids))

print("mcp tools:", len(re.findall(r'\btool\(\s*"[a-z_]+"', show("crates/mcp/src/tools.rs"))))

main = show("apps/gridcraft-cli/src/main.rs")
disp = re.search(r'let r = match args\.first\(\).*?\n    \};', main, re.S).group(0)
subs = set()
for arm in re.findall(r'Some\(([^)]*)\)\s*=>', disp):
    for name in re.findall(r'"([^"]+)"', arm):
        if not name.startswith("-") and name != "help":
            subs.add(name)
print("cli subcommands:", len(subs), sorted(subs))

ctl = show("crates/ui-egui/src/control.rs")
hands = ctl[ctl.index("pub fn handle("):]
arms = re.findall(r'^\s{8}((?:"[a-z][^"]*"\s*\|\s*)*"[a-z][^"]*")\s*=>', hands, re.M)
print("control names:", len({n for a in arms for n in re.findall(r'"([^"]+)"', a)}), "arms:", len(arms))
ui = ctl[ctl.index("for (id, label, params) in ["):]
print("ui-only ids:", len(re.findall(r'\(\s*"([a-z][A-Za-z.]+)"', ui[:ui.index("] {")])))

n = 0
for f in files("crates/engine/src"):
    src = show(f)
    for m in re.finditer(r'cmd!\s*\(', src):
        i = src.index("(", m.start()); d = 0; j = i
        while d or j == i:
            d += {"(": 1, ")": -1}.get(src[j], 0)
            j += 1
            if d == 0:
                break
        args, cur, depth, instr, esc = [], "", 0, False, False
        for ch in src[i + 1:j - 1]:
            if esc: cur += ch; esc = False; continue
            if ch == "\\" and instr: cur += ch; esc = True; continue
            if ch == '"': instr = not instr; cur += ch; continue
            if not instr and ch in "([{": depth += 1
            elif not instr and ch in ")]}": depth -= 1
            elif not instr and ch == "," and depth == 0: args.append(cur.strip()); cur = ""; continue
            cur += ch
        args.append(cur.strip())
        n += len(args) > 3 and args[3] != "None"
print("shortcut bindings:", n)

print("keytips:", len(json.loads(show("crates/ui-egui/src/keytips/keytips.json"))["sequences"]))
print("languages:", re.search(r'ALL: \[Self; (\d+)\]', show("crates/ui-egui/src/i18n.rs")).group(1))
ck = re.search(r'pub enum ChartKind \{(.*?)\n\}', show("crates/model/src/features.rs"), re.S).group(1)
print("chart kinds:", len([l for l in ck.splitlines() if re.match(r'\s+[A-Z][A-Za-z0-9]+,$', l)]))
sk = re.search(r'pub enum ShapeKind \{(.*?)\n\}', show("crates/model/src/features.rs"), re.S).group(1)
print("shape kinds:", len([l for l in sk.splitlines() if re.match(r'\s+[A-Z][A-Za-z0-9]+,$', l)]))

fnames = set()
for f in files("crates/functions/src"):
    if "/tests" in f or f.endswith("/tests.rs"):
        continue
    src = show(f)
    cut = src.find("#[cfg(test)]\nmod tests")
    src = src[:cut] if cut != -1 else src
    fnames |= set(re.findall(r'f!\(\s*(?:volatile;\s*)?"([A-Za-z0-9._]+)"', src))
sp = re.search(r'SPECIAL_FUNCTIONS: &\[&str\] = &\[(.*?)\n\];', show("crates/calc/src/eval/special.rs"), re.S).group(1)
ours = (fnames | set(re.findall(r'"([A-Za-z0-9._]+)"', sp))) - {"USDOLLAR", "ECMA.CEILING"}
print("functions present:", len(ours), "f!:", len(fnames))
```

Output at `HEAD` (v0.20.0):

```text
engine commands: 391
catalog: 282 / 296
mcp tools: 22
cli subcommands: 12 ['cat', 'check', 'commands', 'convert', 'eval', 'functions', 'info', 'mcp', 'run', 'sandbox-check', 'send', 'version']
control names: 35 arms: 30
ui-only ids: 23
shortcut bindings: 72
keytips: 413
languages: 19
chart kinds: 28
shape kinds: 11
functions present: 514 f!: 491
```

Output at `v0.19.1`:

```text
engine commands: 385
catalog: 281 / 296
mcp tools: 22
cli subcommands: 12 ['cat', 'check', 'commands', 'convert', 'eval', 'functions', 'info', 'mcp', 'run', 'sandbox-check', 'send', 'version']
control names: 35 arms: 30
ui-only ids: 18
shortcut bindings: 72
keytips: 413
languages: 19
chart kinds: 26
shape kinds: 10
functions present: 513 f!: 491
```

Id-set comparison between tags: `385 → 391`, added `['analysis.addSparklines', 'analysis.addTotal', 'chart.setValuesRange', 'data.validationList', 'insert.wordArt', 'wordArt.set']`, removed `[]`.

Other spot checks (plain shell):

```sh
git -C <checkout> rev-parse HEAD                     # fc9fd456b70041e7beced6d295085b83349c3ea3
git -C <checkout> describe --tags                    # v0.20.0
git -C <checkout> diff --shortstat v0.19.1..HEAD     # 511 files changed, 59871 insertions(+), 13858 deletions(-)
grep -c 'Diffs::new(' apps/gridcraft-cli/src/check/fidelity.rs   # 14
grep -c 'shortcut_mac: Some' crates/engine/src/cmd/*.rs          # 5 (summed)
grep -n 'MAX_TOTAL_POINTS\|MAX_POINTS\|MAX_TRENDLINES' crates/chart/src/resolve.rs  # 2_000_000 / 100_000 / 16
grep -n 'MAX_CHART_PRIMS\|MAX_PAGES' crates/engine/src/cmd/print.rs                  # 4_000_000 / 2000
grep -n 'MAX_DOC_IMAGE_BYTES' crates/pdf/src/lib.rs                                   # 512 MiB
"GridCraft.app/Contents/MacOS/GridCraft" --version    # GridCraft 0.20.0 (read-only)
```

## 6. Carried forward from the v0.19.1 ledger

- Control-channel limits (64 MiB line, 10,000 synthetic events, 8 MiB synthetic input, 60 s UI wait, 10 s auth, 4 KiB auth line, 16 waiting), MCP error codes, the 30 s remote socket timeout and the `check` exit-code contract were re-read in code and are unchanged (MCP now adds the loopback-only dial).
- Hard caps (512 MB XLSX part, 1 GB package, 2 GB file read, 100,001 HTML rows, 512 MiB CSV, 16M array cells, 64 MiB per-page SVG) were re-read from constants; print caps (2,000 pages / 4M primitives / 512 MiB images) are the new bounded-output work.
- Text shaping/PDF limitations beyond Arabic, accessibility coverage, large-workbook limits and the Excel-verification gap are carried from the previous round (see §3), with PDF Arabic now removed from the limitation list.
- Shared-code pins were refreshed: every craft-libs crate at `8fa4db64…`; egui 0.37 fork `b9770908…`; winit `a517b384…`. The previous `6e03f65b…`/`fd5e2feff…`/`6d518fc7…` pins are superseded.
