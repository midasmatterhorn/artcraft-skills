# EffectCraft — evidence ledger (tag v0.26.0)

Audit basis: this checkout is tag **`v0.26.0`**, commit
**`c9339144c4ed1c5fc58292273b1c2c81c6116b58`** (`git rev-parse HEAD` and `git describe --tags`
agree; inspection **2026-12-03**). The installed bundle is **0.26.0**, bundle id
`ai.storyteller.effectcraft`, and the recorded `--version` string is `effectcraft 0.26.0`. The GUI
was not launched and the app binary was not executed; only `Info.plist` and the repo were read. No
`effectcraft-cli` binary is installed on this machine (the `.app` ships none), so no `--version`,
`info` or `commands` run was possible — every count below is static, from the code. The previous
release this skill described was v0.25.1 (`f5ce0dc56803a47ea9e483f400ab1c24426caa50`); a read-only
`git archive` extraction of that tree was used for every set and count diff.

Delta headline, v0.25.1 -> v0.26.0: **396 files changed, +22,792/−2,961** (`git diff --shortstat
v0.25.1..HEAD`). The registry set is **identical** (706 ids at both tags), effects stay at
308/2,992, and the only new importable extension is `.pcraft`. One previous count was wrong:
v0.25.1 had **18** still extensions (including `.vectorcraft`), not 17; v0.26.0 has **19**.

## 1. Capability claims -> evidence -> tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | Native `.ecproj` (schema 2 JSON) + `.ecprojx` XML round-trip; `repaired` list on open | `crates/project/src/lib.rs`, `crates/project/src/settings.rs`, `crates/project/src/limits.rs`, `crates/engine/src/cmd/file.rs` | implemented |
| 2 | `.aep`/`.aepx` import, `.aep` export, loss policy (`allowLosses`, `dryRun`, per-category report with `unlisted`) | `crates/aep/src/container`, `crates/aep/src/import`, `crates/aep/src/export`, `crates/engine/src/cmd/aep.rs`, `docs/aep-import.md`, `docs/aep-export.md` | implemented |
| 3 | Sibling-document import: `.pcraft` as Footage (saved composite) or Composition (canvas layers, groups -> precomps, pass-through -> Collapse Transformations), with 512 MiB / 16,777,216-px composite / 12,582,912-px layer canvas / 4,096 layers / 16 group levels; `.vectorcraft` read through the PDF it carries | `crates/engine/src/interchange/pcraft_import.rs`, `crates/engine/src/cmd/file.rs`, `crates/media/src/pcraft.rs`, `crates/project/src/footage.rs`, `crates/pdf/src/lib.rs`, `docs/photocraft-import.md` | implemented (saved pixels; limits refused with instructions) |
| 4 | Registry: 706 ids, the same set at v0.25.1 and v0.26.0 | `crates/engine/src/cmd.rs` `command_specs()` (83 `specs()` modules); count method §3 | implemented |
| 5 | UI-only ids dispatch in the app only: 111 | `crates/ui-egui/src/menus/commands.rs` (`uic!` sites) | implemented |
| 6 | MCP server: 36 tools (27 headless + 9 bridge-only), resources `effectcraft://document`, `effectcraft://commands` | `crates/automation/src/tools.rs` (`ToolDef {` x36, `bridge_only: true` x9), `crates/automation/src/server.rs` | implemented |
| 7 | Control channel: 24 methods over 21 arms; no auth; 16 connections; 4 MiB lines; 60 s timeout; a not-yet-begun request is discarded; work runs in <=1/10 s slices | `crates/ui-egui/src/control.rs`, `apps/effectcraft/src/control_server.rs` (`MAX_CONNECTIONS`, `MAX_LINE`, abandoned flag), `docs/control-protocol.md` | implemented |
| 8 | CLI: 13 subcommands; refuses `--launch-profile`/`--profile-root`; `render --json` adds `timing`/`timingSummary` | `apps/effectcraft-cli/src/main.rs` (dispatch match, `DESKTOP_PROFILE_FLAGS`, render result) | implemented |
| 9 | 308 effects / 2,992 parameters / 280 GPU / 21 categories / 0 partial | `docs/effects.md` lines 5-12 (generated; `effects_doc_is_current` in `crates/effects/src/catalog.rs`) | implemented |
| 10 | Import formats: 19 stills (`.pcraft` new), 7 video, 5 models, 3 data, 6 interchange, DPX/Cineon | `crates/media/src/lib.rs` (`STILL_EXTENSIONS`, `MODEL_EXTENSIONS`), `crates/project/src/footage.rs` (`VIDEO_EXTENSIONS`), `crates/engine/src/cmd/file.rs` (`DATA_EXTENSIONS`), `crates/interchange/src/lib.rs`, `crates/media/src/dpx.rs` | implemented |
| 11 | 14 Render Queue formats; EXR compression x10 and bit depth half/float; output side cap 30,000 px | `crates/project/src/render_queue.rs` (`OutputFormat::ALL`, `ExrCompression::ALL`, `ExrBitDepth::ALL`, `MAX_OUTPUT_SIDE`) | implemented |
| 12 | Hardware video encoding is a proposal: host side only, no real helper, export does not use it, no output-module setting | `docs/video-helper-protocol.md` (Status: proposed), `crates/helper-host/src/video`, absence of "Hardware Encoding" in `crates/project/src/render_queue.rs` | partial/stub (spec + host tests) |
| 13 | Camera tools take `mode`/`cursor`/`point` and return `pivot` | `crates/engine/src/cmd/three_d.rs` (`camera.orbit`, `camera.pan`, `camera.dolly` param strings), `docs/control-protocol.md` | implemented |
| 14 | Project-model fixes: Object Matte freezes survive project import; comp duplication remaps Layer-valued picker properties and keys; Source Text paste keeps the whole text document; `prop.set` moves several selected keys together | `crates/engine/src/cmd/import_project.rs`, `crates/engine/src/cmd/project_items.rs`, `crates/engine/src/cmd/anim.rs`, `crates/engine/src/cmd/prop.rs`, `crates/effects/src/object_matte.rs` | implemented |
| 15 | GPU frames in flight and the upload cache are memory-budgeted; `EFFECTCRAFT_GPU_MEMCAP_MB`, `EFFECTCRAFT_GPU_UPLOAD_MB`, `EFFECTCRAFT_GPU_INFLIGHT` | `docs/preferences.md`, `crates/render/src/cache.rs`, `crates/gpu/src/upload.rs` | implemented |
| 16 | Bridge refuses a serialized request over 4 MiB before sending; a `timeout` reply to a mutating call is an unknown outcome | `crates/automation/src/bridge.rs` (`MAX_REQUEST_BYTES`, `unknown`) | implemented |
| 17 | WebAssembly plug-in ABI 2 (`ec_render2`), ABI 1 still loads; native plug-in API 2; 8 `library.*` commands | `crates/effects/src/plugin.rs` (`WASM_API_VERSION = 2`, `MIN_WASM_API_VERSION = 1`, `PLUGIN_API_VERSION = 2`), `crates/engine/src/system/library.rs` | implemented |
| 18 | `nightly-v1` build channel: separate icon/profile/version suffix; stable build refuses it; CLI refuses launcher flags | `apps/effectcraft/src/build_channel.rs`, `apps/effectcraft/src/build_flavor.rs`, `apps/effectcraft/src/launch_profile.rs`, `apps/effectcraft-cli/src/main.rs` | implemented (Launcher-only) |
| 19 | Not implemented: `.ffx`, `.mogrt`, `.aex`/`.plugin`, `.prproj`, `.aepx` write, hardware decode/encode, `.jsxbin`, Legacy ExtendScript, BridgeTalk | `docs/file-format-parity.md`, `docs/scripting-parity.md`, `docs/hardware-parity.md`, `crates/engine/src/cmd/aep.rs` | not implemented (verified absent) |
| 20 | Render fidelity mostly unmeasured; 1-3/255 on the named effects, Brightness & Contrast up to 6.2/255 | `docs/fidelity/README.md` | carried, not re-verified |

## 2. Counts: v0.25.1 -> v0.26.0

| Surface | v0.25.1 | v0.26.0 (measured) | Change |
|---|---:|---:|---|
| Registered engine command ids | 706 | **706** | 0; id set identical |
| — of which visible to the `cmd!`/`query!` extractor | 701 | **701** | 0 |
| `specs()` modules wired in `command_specs()` | 83 | **83** | 0 |
| UI-only ids | 111 | **111** | 0 |
| MCP tools | 36 (27+9) | **36 (27+9)** | 0 |
| Control methods / arms | 24 / 21 | **24 / 21** | 0 (semantics changed) |
| CLI subcommands | 13 | **13** | 0 (2 flags refused) |
| Render Queue formats | 14 | **14** | 0 |
| Effects / parameters | 308 / 2992 | **308 / 2992** | 0 |
| GPU / categories / partial | 280 / 21 / 0 | **280 / 21 / 0** | 0 |
| Blend modes | 38 | **38** | 0 |
| Layer styles | 9 | **9** | 0 |
| Mask modes | 7 | **7** | 0 |
| Menu / panel catalogs | 13 / 11 | **13 / 11** | 0 |
| Panel kinds | 34 (+2) | **34 (+2)** | 0 |
| Named workspaces | 15 | **15** | 0 |
| Built-in presets | 76 | **76** | 0 |
| Still extensions | 18 (skill said 17 — wrong) | **19** | +`.pcraft`; `.vectorcraft` was already there |
| WebAssembly plug-in ABI | 1 and 2 | **1 and 2** | 0 |

## 3. Count method (repeatable)

Engine ids, part 1 — the unique first string argument of every `cmd!` / `query!` registry
invocation under `crates/` and `apps/`, test trees excluded, multi-segment ids matched whole:

```sh
# 706 macro sites at both v0.25.1 and v0.26.0
rg -U -o --no-filename '\b(cmd|query)!\s*\(' crates/ apps/ --glob '!**/tests/**' | wc -l
# 701 unique command ids at both tags
rg -U -o --no-filename -r '$2' '\b(cmd|query)!\s*\(\s*"([a-z][A-Za-z0-9]*(?:\.[A-Za-z0-9]+)+)"' \
   crates/ apps/ --glob '!**/tests/**' | sort -u | wc -l
```

Part 2 — commands the macros cannot see, i.e. ids built as literal `CommandSpec { … }` values or
through the `spec()` helper in `crates/engine/src/cmd/journal.rs`:

```sh
# engine.batch (cmd/batch.rs), contentFill.generate and layer.newContentAwareFill
# (cmd/content_fill.rs)
rg -n 'CommandSpec \{' crates/engine/src --glob '!**/tests/**'
# journal.export, help.exportRepro — test.panic is #[cfg(test)] and not registered
rg -U -o -r '$1' 'spec\(\s*"([a-z][A-Za-z0-9]*(?:\.[A-Za-z0-9]+)+)"' crates/engine apps/ \
   --glob '!**/tests/**' | sort -u
```

Three literal ids plus two `spec()` ids = 5 outside the macro count: 701 + 5 = **706** at both
tags. Diffing the two sorted id lists proves the set did not move:

```sh
git archive v0.25.1 | tar -x -C "$OLD_TREE"          # any scratch dir outside the repo
# run the extractor against "$OLD_TREE" and the checkout, then: diff old.txt new.txt
```

Other surfaces, each the literal declaration named in the evidence column:

```sh
awk '/static TOOLS/,/^];/' crates/automation/src/tools.rs | grep -cE 'ToolDef \{'   # 36
grep -c 'bridge_only: true' crates/automation/src/tools.rs                          # 9
sed -n '244,264p' crates/ui-egui/src/control.rs                                     # 24 methods, 21 arms
rg -n '"info"|"commands"|"exec"|"run"|"props"|"get"|"set"|"render-frame"|"render"|"bench"|"script"|"replay"|"mcp"' apps/effectcraft-cli/src/main.rs
python3 -c "import re;t=open('crates/media/src/lib.rs').read();print(len(re.search(r'STILL_EXTENSIONS.*?\[(.*?)\];',t,re.S).group(1).split(',')))"  # 19
sed -n '5,12p' docs/effects.md                       # 308 / 2992 / 280 / 21 categories / 0 partial
grep -c '^## ' docs/effects.md                       # 21 categories
grep -n 'pub const ALL: \[OutputFormat' crates/project/src/render_queue.rs   # [OutputFormat; 14]
grep -n 'CATALOG_CODES' crates/ui-egui/src/i18n.rs                            # [&str; 13]
grep -n 'pub const WORKSPACES' -A 18 crates/ui-egui/src/dock.rs               # 15 entries
grep -n 'MAX_CONNECTIONS\|MAX_LINE' apps/effectcraft/src/control_server.rs    # 16 / 4 MiB
python3 -c "import json,glob;print(sum(len(json.load(open(f))['presets']) for f in glob.glob('crates/engine/presets/*.json')))"  # 76
rg -n 'Hardware Encoding' crates/project/src/render_queue.rs                  # no match: not implemented
```

**Why the still count changed.** `STILL_EXTENSIONS` at v0.25.1 was
`png jpg jpeg gif webp tif tiff bmp exr tga hdr psd psb svg pdf ai eps vectorcraft` — 18 entries.
The previous skill listed 17 and left `vectorcraft` out while quoting the array; v0.26.0 inserts
`pcraft` (19). To confirm on a real install, `effectcraft-cli info --json` prints
`command_specs().len()` under `"commands"`; the file-dialog extension list is in
`crates/ui-egui/src/menus/frontend.rs`.

## 4. CLI release asset (0.26.0)

- Asset: `effectcraft-cli-0.26.0-macos-universal.zip`, **97,277,056 bytes (92.8 MB)**, from
  `https://github.com/storytold/effectcraft/releases/download/v0.26.0/effectcraft-cli-0.26.0-macos-universal.zip`.
- `SHA256SUMS.txt` on the same release lists:
  `07bab56824ada3801cefee396beb901b275196fcbe9da80dc967744dc1703a90  effectcraft-cli-0.26.0-macos-universal.zip`
  (and `0e522f524168be056d575c216f8ff0c94ecf917f3b1f806e352c82af60209179  effectcraft-0.26.0-macos-universal.dmg`).
- Bundle check: `Contents/MacOS` holds only `EffectCraft`; `find "/Applications/EffectCraft.app" -name 'effectcraft-cli'` finds nothing, and `command -v effectcraft-cli` is empty here.

## 5. Uncertain / not verified

- **No live CLI.** The `.app` contains only the app binary, so `info`, `commands`,
  `app.capabilities`, `render` and `replay` were not executed. The 706 figure, the 36 MCP tools and
  the 24 control methods are static counts.
- **PhotoCraft import was not run.** No `.pcraft` fixture was available and no build/test/render
  happened; the limits and warnings above are read from the importer and the format note.
- **Video helper was not run.** Its host tests use a stand-in helper
  (`crates/helper-host/tests/it/video.rs`); there is no real `effectcraft-helper-video`, and the
  protocol page is marked proposed.
- The `.aep` coverage tables come from the code paths plus `docs/aep-{import,export,format}.md`; the
  corpus tests are **opt-in** and skip themselves when `EFFECTCRAFT_AEP_FIXTURES` is unset
  (`crates/aep/tests/it/common/mod.rs`). No import/export round trip was produced.
- The **audio** extension list is re-exported from the pinned shared media crate
  (`craft_media_source::AUDIO_EXTENSIONS`), not declared here; it is carried, not re-derived.
- Render fidelity figures are carried from `docs/fidelity/README.md` and are not re-measured.

## 6. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| "306 effects" in `docs/architecture.md`, `docs/roadmap.md`, `docs/gaps.md`, `docs/hardware-parity.md`, `docs/target-app-parity.md` | 308 (`docs/effects.md`, test-enforced) |
| `docs/target-app-parity.md`: "411 registered engine commands" | 706 ids in the registry |
| `crates/engine/src/cmd/query.rs` `PARITY` string: "all After Effects effects present (307 registered)" | 308 |
| `README.md`: "Proprietary project formats and After Effects SDK plug-ins are not supported" | `.aep`/`.aepx` import and `.aep` export have existed since v0.22.0; the SDK plug-in half is still true |
| `docs/gaps.md` row "Opening existing After Effects work ≈ 0% … `.aep` / `.aepx` … can't be read" | stale: the importer/exporter exist and are documented in `docs/aep-*.md` |
| `docs/video-helper-protocol.md` describes an "output module says Hardware Encoding: Auto" | no such setting exists in `crates/project/src/render_queue.rs`; the page is marked proposed |
| Previous skill's still count (17) and omission of `.vectorcraft` | 18 at v0.25.1, 19 at v0.26.0 |

## 7. Verification commands (read-only)

```sh
git rev-parse HEAD                                   # c9339144c4ed1c5fc58292273b1c2c81c6116b58
git describe --tags                                  # v0.26.0
git diff --shortstat v0.25.1..HEAD                   # 396 files changed, 22792 insertions(+), 2961 deletions(-)
/usr/libexec/PlistBuddy -c "Print :CFBundleShortVersionString" "/Applications/EffectCraft.app/Contents/Info.plist"  # 0.26.0
ls "/Applications/EffectCraft.app/Contents/MacOS"    # EffectCraft (no CLI)
```

## Round 2026-12-03 (refresh)

- Re-pinned v0.25.1 (`f5ce0dc…`) -> **v0.26.0** (`c9339144c4ed1c5fc58292273b1c2c81c6116b58`);
  installed `effectcraft 0.26.0`.
- Code diff: **396 files, +22,792 / −2,961**. Registry macro sites **706 -> 706**, unique ids
  **701 -> 701**, and the sorted id sets are **identical** (no command added or removed).
- New import: `.pcraft` (PhotoCraft) as Footage or Composition; stills **18 -> 19** (and the
  previous skill's 17 was one short at the old tag because `.vectorcraft` was omitted).
- New proposed surface: video helper protocol v1 (`docs/video-helper-protocol.md`,
  `crates/helper-host/src/video/`), not used by export.
- Behaviour: control requests not begun by the timeout are discarded; requests run in <=1/10 s
  slices; bridge caps requests at 4 MiB and reports a timeout as unknown; camera tools gained
  `mode`/`cursor`/`point`/`pivot`; Object Matte freezes survive project import; duplicate remaps
  Layer values; Source Text paste keeps the document; `prop.set` moves selected keys; render
  timing in `--json`; BT.2020 PQ/HLG -> Rec. 2100; Lottie `closed` flag and `chars` warning.
- craft-libs pins collapsed to `8fa4db64…` (formats/UI/update) and `33be3562…` (media); new shared
  crates `craft-behavior` and `craft-host`; `crates/media` uses `craft-doc`'s `pcraft-pixels`.
- CLI asset re-measured: `effectcraft-cli-0.26.0-macos-universal.zip`, 97,277,056 bytes,
  SHA256SUMS line `07bab568…`.
