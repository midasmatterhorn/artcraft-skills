# FigCraft — evidence ledger (tag v0.19.0)

Audit basis: this checkout is tag **`v0.19.0`**, commit
**`929ccc1e7596bedc6f93b7b1496ec045648ecfc7`** (`git rev-parse HEAD`, released 2026-11-30).
Inspection date **2026-12-03**. The installed `/Applications/FigCraft.app` matches the release —
version 0.19.0, bundle identifier `ai.storyteller.figcraft` — and its binary prints
`FigCraft 0.19.0 (929ccc1e7596bedc6f93b7b1496ec045648ecfc7)` for `--version`, which returns
before any window is created. The GUI was never launched, and the macOS bundle holds only the GUI
binary (`Contents/MacOS` = `FigCraft`), no CLI. No build or test run was made this round.

v0.18.1 → v0.19.0 delta: **916 files changed** (+92,924/−13,032), measured with `git diff
v0.18.1..HEAD`. Command specs move **645 → 670** registered engine-wide (646 → 671 textual `spec!(` occurrences;
one is the macro's doc comment in `crates/engine/src/cmd.rs:55`) and **493 → 501** in
`crates/engine/src/cmd/`. The generated parity checklist (2026-11-29) independently reports **670
commands** and **215 / 215 menu items**. MCP tools **19 → 24**; prompts **6 → 8** (the previous
skill said 4 — wrong at v0.18.1 as well: `fix_comments` and `watch_comments` already shipped);
locales **25 → 27** (`he`, `ta`); keymap **163 → 167** binding rows, gestures **47 → 48**; plugin
API **6 → 7**; `board.*` **23 → 25** (`board.codeBlock`, `board.setLanguage`); `collab.*` **22** and
CLI subcommands **10** unchanged as sets; app control methods **17 → 18** (`events.poll` is now
answered by the app's control server, not only the MCP bridge).

New capability families this tag: deterministic design review (26 rules, 3 presets), design
context, asset handoff, visual compare, screen-size versions, Code Connect from MCP, DTCG tokens,
camera-raw import, board code blocks, mind maps in the toolbar/keyboard, token-authenticated
control channel, the ArtCraft Launcher agents switch, and `--strict` CLI export validation.

## CLI availability (release metadata, 2026-12-03)

The ArtCraft Launcher installs `FigCraft.app` only; the headless CLI is a separate release asset,
so a launcher-only install has no `figcraft-cli` on `PATH`.

| Fact | Value |
|---|---|
| Release asset | `figcraft-cli-0.19.0-macos-universal.zip` |
| Size | **97.0 MB** — 101,751,434 bytes |
| `SHA256SUMS.txt` entry | `435a282994cbcdb35d6dfbf9d52e303fce7b3ab47ed21b8759723704d1a546e7  figcraft-cli-0.19.0-macos-universal.zip` |
| Release URL | `https://github.com/storytold/figcraft/releases/download/v0.19.0/figcraft-cli-0.19.0-macos-universal.zip` |
| Bundle contents | `Contents/MacOS` holds `FigCraft` only; no `figcraft-cli` inside the bundle |
| On `PATH` | not installed by the launcher |

The install recipe in `SKILL.md` was not re-run this round; the values above come from the
orchestrator's release-asset probe and agree with `SHA256SUMS.txt`. A launcher-only install has no
CLI — `command not found` means "not installed", not "unsupported".

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 670 registered command specs (671 textual `spec!(` sites incl. the macro doc line); 501 in `crates/engine/src/cmd/`; generated checklist reports 670 commands and 215/215 menu items | `crates/engine/src/cmd.rs` `spec!`, `registry()`; `crates/engine/src/catalog.rs` `MENU`/`OWN`; `docs/parity-checklist.md` | implemented |
| 2 | 10 CLI subcommands; new `--strict`, `--vd-compat`, `--in-place`, `--headless`, `--automation-allow-server`; no colour-profile/JPG-quality flag | `apps/figcraft-cli/src/args.rs` `enum Command`, `ExportArgs`, `ConvertArgs`, `RunArgs`, `McpArgs` | implemented |
| 3 | **18 app control methods**: the 16 `handle()` arms, `ui.screenshot` routed in `route_queued`, and `events.poll` answered by the socket layer without the UI thread; now **token-authenticated** with a per-launch owner-only token file required on a connection's first request; `FIGCRAFT_CONTROL_TOKEN`/`FIGCRAFT_CONTROL_DIR` override it | `crates/ui-egui/src/control.rs` `handle`, `route_queued`; `apps/figcraft/src/{control_server,agents}.rs` (`method == "events.poll"`); `docs/control-protocol.md` | implemented |
| 4 | 24 MCP tools (five new: `design_context`, `export_assets`, `compare_design`, `component_mappings`, `sync_mappings`); 3 resources + 2 templates; 8 prompts | `crates/mcp/src/tools.rs` `TOOL_NAMES`; `crates/mcp/src/{resources,prompts}.rs` | implemented |
| 5 | MCP routes to the open app through the ArtCraft Launcher's agents switch; `--headless`; `--attach` reads the app's token file | `apps/figcraft-cli/src/live.rs`, `apps/figcraft-cli/src/lib.rs` `mcp_plan`, `mcp_roots`; `docs/mcp.md` | implemented |
| 6 | Design review: 26 rules, 3 presets, audit/fix/assert/configure/rules; fix is one undo step; truncation and `unchecked` reported | `crates/engine/src/design/mod.rs`, `crates/engine/src/design/rules.rs` (`RULES`), `crates/doc/src/design_review.rs` (`DesignPreset`) | implemented |
| 7 | Design context returns explicit/derived/tokens/unsupported/code/children, variables, styles, components, fonts, assets, responsive and `missing` | `crates/engine/src/dev/design_context.rs` `inspect.designContext`; `docs/mcp.md` › Design context | implemented |
| 8 | Asset handoff writes originals as-is, vectors as SVG, styled layers through export settings, content-hash names, 200-layer cap | `crates/engine/src/dev/asset_handoff.rs` `file.exportAssets`; `docs/mcp.md` › Asset handoff | implemented |
| 9 | Visual compare returns changed percent and up to 100 largest differing layers with tolerance | `crates/engine/src/dev/visual_compare.rs` `inspect.compare` | implemented |
| 10 | Screen-size versions stored in layer data; rules as Responsive annotation notes; explicit only | `crates/engine/src/dev/responsive.rs` `responsive.set/rule/list`; `docs/dev-mode-parity.md` | implemented |
| 11 | Board code blocks: 16 languages, toolbar + backtick, syntax colouring, width-only handles, next block | `crates/engine/src/boards/board/code.rs`, `crates/doc/src/board_code.rs`, `docs/boards-parity.md` | implemented (partial: no line numbers) |
| 12 | Mind maps in toolbar/keyboard: click placement, Cmd/Ctrl+Enter child, Shift+Cmd/Ctrl+Enter sibling, drag-to-reparent, relayout | `crates/engine/src/boards/board/mindmap.rs`, `crates/doc/src/board_mindmap.rs`, `docs/boards-parity.md` | implemented (partial: no detach/left side/`+`) |
| 13 | 25 `board.*` commands (26 quoted ids minus `board.editText`, a UI request) | `crates/engine/src/boards/`; `crates/ui-egui/src/app/commands.rs` handles `board.editText` | implemented |
| 14 | DTCG (2025.10) token export/import, with modes/strings/booleans/scopes under `$extensions` | `crates/format/src/dtcg.rs`, `crates/engine/src/cmd/variables_io.rs` | implemented |
| 15 | Camera-raw import: 21 extensions, developed once to JPEG q95, desktop-only | `crates/format/src/raw.rs` `EXTENSIONS`, `crates/format/src/lib.rs` `developed_if_raw`, `crates/engine/src/cmd/file/load.rs` | implemented (desktop) |
| 16 | Live sessions: 22 `collab.*` commands, shared branches, pinned TLS for off-loopback hosts | `crates/engine/src/sharing/live/join.rs`, `crates/collab-net/src/cert.rs`, `docs/collab-protocol.md` | implemented (preview) |
| 17 | Plugin API 7 with host-provided `nowMs`/`utcOffsetMin`; sandbox still has no clock/fs/net | `crates/plugin/src/manifest.rs:11`, `docs/plugins.md` | implemented |
| 18 | 27 locale catalogs; `he` and `ta` added at this tag | `crates/ui-egui/locales/` (27 `.toml`), `git diff --name-status v0.18.1..HEAD -- crates/ui-egui/locales/` | implemented (quality unverified) |
| 19 | `.fig`/Sketch/Penpot/SVG/PDF/vector-drawable encode/decode now delegates to craft-libs; native archive caps imported from `craft-figcraft-format` | `Cargo.toml` craft-libs rev, `crates/format/src/fig.rs` (`craft_fig` imports), `crates/format/src/lib.rs` re-exports | implemented (internals external) |
| 20 | No HEIC/video/PDF import, no `.jam`/`.deck` export, no Figma plugins, no generative AI, no spell check | `docs/gaps.md` 1, 6, 11, 12, 19; `docs/file-format-parity.md` | not implemented (verified absent) |

## 2. Automation-surface counts: v0.18.1 → v0.19.0

| Surface | v0.18.1 | v0.19.0 (measured) | Change |
|---|---:|---:|---|
| Command specs registered | 645 | **670** | +25, none removed |
| `spec!(` textual occurrences | 646 | **671** | +25 (one is the macro doc line) |
| `spec!(` in `crates/engine/src/cmd/` | 493 | **501** | +8 |
| Menu items counted by `catalog::parity` | 212 generated / 214 static | **215 / 215** (generated 2026-11-29) | +1 |
| Keymap binding rows / groups / gestures | 163 / 12 / 47 | **167 / 12 / 48** | +4 / 0 / +1 |
| CLI subcommands | 10 | **10** | unchanged set |
| Control methods (app channel) | 17 | **18** | +`events.poll`, now served by the app; token required |
| MCP tools | 19 | **24** | +5 |
| MCP resources/templates | 3 + 2 | **3 + 2** | unchanged |
| MCP prompts | **6** (baseline said 4) | **8** | +2 (`design_review`, `implement_design`) |
| `collab.*` commands | 22 | **22** | unchanged |
| `board.*` commands | 23 | **25** | +`board.codeBlock`, `board.setLanguage` |
| Board templates | 5 | **5** | unchanged |
| Design templates / examples / example plugins | 8 / 5 / 4 | **8 / 5 / 4** | unchanged |
| Plugin API | 6 | **7** | +host time |
| Locale catalogs | 25 | **27** | +`he`, +`ta` |
| Design-review rules / presets | — | **26 / 3** | new |
| Camera-raw extensions | — | **21** | new |

## 3. What was re-measured, carried forward, and how

Re-measured at this tag (method §5): every row of the count table; the command-site growth per
file; `board.*`/`collab.*`/locale set diffs against v0.18.1; the MCP `TOOL_NAMES` array and
`PROMPTS` array (including a correction of the baseline's prompt count by reading the old tag);
CLI `Command` variants and new flags; control dispatch arms and the token gate; plugin
`API_VERSION`; keymap row/group/gesture counts; design rules/presets; raw extension list; templates,
examples and plugin-example directories; prototype enums (`Trigger` 10, `Action` 11, `Transition`
8, `Easing` 13 in `crates/doc/src/proto.rs`).

Carried forward after a path check (code unchanged or change irrelevant to the claim): frames/
shapes/text/vector/component/design-system prose; `.figcraft` member layout; `.fig`/REST/Sketch
import behaviour; live-session command groups; server subcommands. Claims whose implementation
moved into craft-libs are marked "internals external" and the rev is named.

Deliberately **not** claimed: any live GUI behaviour, any `.fig` fidelity against real Figma files,
any live control/MCP connection, the exact contents of the CLI zip, or the numeric native-format
caps (now imported from `craft-figcraft-format`).

## 4. Doc-vs-code drift found at this tag (code wins)

| Doc / baseline statement | Code reality |
|---|---|
| Baseline: "646 command registrations" at v0.18.1 | 646 was the textual `spec!(` count; **645** were registered (one is the macro doc comment), so growth is **645 → 670** |
| Baseline: "4 MCP prompts" | v0.18.1 already had **6** (`fix_comments`, `watch_comments` present); v0.19.0 has **8** |
| Baseline: "17 control methods", `events.poll` MCP-only | the app now answers **18**: `events.poll` is handled by the control server's socket layer, without the UI queue |
| `docs/target-app-parity.md` Headline: 212 / 212 menu items (2026-10-17) | `docs/parity-checklist.md` (2026-11-29) reports **215 / 215**; a static count of `MENU` minus `OWN`/`collab.*` gives 215 |
| `docs/parity-checklist.md`: "670 commands" | 670 registered; 671 textual `spec!(` occurrences because `crates/engine/src/cmd.rs:55` mentions `spec!` in the macro's doc comment |
| Baseline: native `.figcraft` caps defined in `crates/format/src/lib.rs` | the constants are now re-exported from craft-libs `craft-figcraft-format`; this repo no longer defines their values |
| `docs/mcp.md` tool table repeats `create_node`/`set_properties` rows | `TOOL_NAMES` has 24 unique tools; trust the array |
| Baseline: CLI asset 90.7 MB | v0.19.0 asset is **97.0 MB** (101,751,434 bytes) |
| Release notes: "expanded agent workflows, authenticated access" | confirmed: token gate plus the launcher agents switch; `figcraft-cli mcp` routes to the open window |
| Release notes: "browser build alongside desktop packages" | confirmed as a WASM target, but Penpot/Sketch import-export and raw development are desktop-only (`penpot_web.rs`, `sketch_web.rs`, `cfg(not(target_arch="wasm32"))`) |

## 5. Verification commands (read-only)

```sh
git -C <clone> rev-parse HEAD                                   # 929ccc1e7596bedc6f93b7b1496ec045648ecfc7
git -C <clone> describe --tags --exact-match HEAD               # v0.19.0
git diff --name-only v0.18.1..HEAD | wc -l                      # 916
git diff --shortstat v0.18.1..HEAD                              # +92924 -13032
grep -rho 'spec!(' crates/engine/src | wc -l                    # 671 (one is the doc comment) -> 670 specs
grep -rho 'spec!(' crates/engine/src/cmd/ | wc -l               # 501
grep -rhoE '"board\.[a-zA-Z]+"' crates/engine/src | sort -u | wc -l   # 26 strings; minus board.editText -> 25
grep -rhoE '"collab\.[a-zA-Z]+"' crates/engine/src | sort -u | wc -l  # 22
ls crates/ui-egui/locales/ | wc -l                              # 27
awk '/pub const TOOL_NAMES/,/^\];/' crates/mcp/src/tools.rs | grep -oE '"[a-z_]+"' | wc -l   # 24
awk '/pub const PROMPTS/,0' crates/mcp/src/prompts.rs | grep -A1 'PromptDef {' | grep -c 'name: "'   # 8
grep -n 'API_VERSION' crates/plugin/src/manifest.rs             # u32 = 7
grep -cE '^\s+k\(' crates/engine/src/keymap.rs                  # 167 binding rows
awk '/pub static GESTURES/,0' crates/engine/src/keymap.rs | grep -cE '^\s+\('   # 48
awk '/const RULES/,/^\];/' crates/engine/src/design/rules.rs | grep -c 'id: "'  # 26
grep -cE '^\s*"[a-z]+\.[a-z.]+"\s*=>' crates/ui-egui/src/control.rs  # 16 arms in handle()
grep -c 'method == "events.poll"' apps/figcraft/src/control_server.rs # 1, answered outside handle()
# ui.screenshot is the other method routed outside handle() (route_queued) -> 18 total
grep -n 'EXTENSIONS' -A3 crates/format/src/raw.rs               # 21 raw extensions
"FigCraft.app/Contents/MacOS/FigCraft" --version                # FigCraft 0.19.0 (929ccc1e7596…)
```

Menu total (static): `catalog::MENU` has 223 entries; 2 are `collab.*` and 6 are in `OWN`, leaving
215 — matching `docs/parity-checklist.md`.

## 6. Uncertain / not verified

- **No live command count from a binary.** No build was made and no CLI was downloaded this round;
  670 comes from static registration sites plus the generated checklist. The live answer is
  `figcraft-cli commands --json`.
- **Native-format caps are external.** Version/branch/member/document/unpack limits are imported
  from `craft-figcraft-format` at the pinned rev; their values were not measurable in this checkout.
- **GUI behaviour was not exercised.** Registry, docs, tests and packaging are the evidence.
- **Control authentication was read, not exercised.** The token file write, first-line gate and
  agents-switch routing were verified in code and docs, not over a live socket.
- **`.fig`/`.jam`/`.sketch`/REST/Penpot fidelity** remains best-effort and unproven against real
  files (`docs/gaps.md` 1 and 3).
- **Design-review quality is unmeasured.** Rule definitions and tests exist, but no corpus scores
  were compared against a designer's judgment.
- **TLS live sessions, the public server deployment and the browser build** were not exercised.
- **Camera-raw development** was verified in code; no raw sample was developed this round.
