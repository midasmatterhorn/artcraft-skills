# FigCraft — evidence ledger (tag v0.20.0)

**AGENTS-IMPACT:** Control/auth changed again at v0.20.0. The ArtCraft Launcher's agents port is now
the suite's **agents channel** (`craft_automation::agents::AgentLink`), separate from `--control`:
a persistent owner-only token (`<settings folder>/agent-control.token`) published with its port in
`agent-connection.json`, a **challenge handshake** (`auth.challenge {clientNonce}` → `{serverNonce,
serverProof}`, then `auth {proof}`) or `auth {token}` instead of a first-request `"token"`, request
and reply caps of 1 MiB / 8 MiB, and confinement to the agent folders. A window started with
`--control` has **no** agents channel; the old `figcraft-cli mcp --attach PORT` route still works but
is **deprecated**. New: control method `agent.folders`, MCP tool `agent_folders`, Preferences
`pref.agents {controlPort, readRoot, writeRoot, whenAppClosed, allowedServers}`, and desktop
`--automation-allow-server` (with a root) which now permits join, publish, share and reconnect on
that server. `figcraft-cli mcp` reads the connection file and follows `--when-closed
launch|headless|error` (default: the app preference); a 0.19-era client config with only `["mcp"]`
now fails unless the launcher switch is on, because headless still requires both automation roots.
The `--control` token itself is unchanged (per-launch file, first request carries it,
`FIGCRAFT_CONTROL_TOKEN` ≥32 characters).

Audit basis: this checkout is tag **`v0.20.0`**, commit
**`7caa0f2a188a0ce83e7d50562dfff50d81705d20`** (`git rev-parse HEAD`, released 2026-12-06).
Inspection date **2026-12-10**. The installed `/Applications/FigCraft.app` matches the release —
version 0.20.0, bundle identifier `ai.storyteller.figcraft` — and its binary prints
`FigCraft 0.20.0 (7caa0f2a188a0ce83e7d50562dfff50d81705d20)` for `--version`, which returns before
any window is created. The bundle also ships `figcraft-cli` in its `MacOS` folder, which prints
`figcraft-cli 0.20.0`. The GUI was never launched; the CLI and a headless MCP stdio session were
used for live counts and one `run`/`diff` smoke test. No build or test suite was run this round.

## Live probe readings

| When | Probe | Reading |
|---|---|---|
| Start of round | `FigCraft.app/Contents/MacOS/FigCraft --version` | `FigCraft 0.20.0 (7caa0f2a188a0ce83e7d50562dfff50d81705d20)`, rc 0 |
| Start of round | `Info.plist` `CFBundleShortVersionString` / `CFBundleIdentifier` | `0.20.0` / `ai.storyteller.figcraft` |
| Start of round | bundled `figcraft-cli --version` | `figcraft-cli 0.20.0` |
| Start of round | `figcraft-cli commands --json \| jq length` | **716** |
| Start of round | headless MCP `tools/list` / resources / templates / prompts | **25 / 3 / 2 / 8**, protocol `2025-06-18`, server `figcraft 0.20.0` |
| End of round (2026-12-10T15:48:23Z) | `FigCraft --version` | `FigCraft 0.20.0 (7caa0f2a188a0ce83e7d50562dfff50d81705d20)` |
| End of round | bundled `figcraft-cli --version` | `figcraft-cli 0.20.0` |
| End of round | `commands --json \| jq length` | **716** |

No version change occurred mid-round; counts are based on the tag (and agree with the live CLI).

Headless smoke test (same day): `figcraft-cli run` created a 2-layer `.figcraft` from a JSON
script (the script itself had to sit inside a read root), and `figcraft-cli diff file file`
printed `same counts: 2 layers, 0 styles, 0 variables, 0 images`, rc 0 — the new `diff` works as
documented.

## CLI availability (release metadata, 2026-12-10)

The launcher installs `FigCraft.app`, and since v0.20.0 the bundle also ships the CLI beside the app
binary (`packaging/macos/package.sh` copies and signs it as `ai.storyteller.figcraft-cli`). The
separate universal zip is still published for a `PATH` install.

| Fact | Value |
|---|---|
| Bundled CLI | `/Applications/FigCraft.app`'s `MacOS` folder, `figcraft-cli` 0.20.0 |
| Release asset | `figcraft-cli-0.20.0-macos-universal.zip` |
| Size | **102.0 MB** — 106,934,503 bytes |
| `SHA256SUMS.txt` entry | `18afa7cce8e246f7c4e243cb190f4238d6cf29cb74e49a9e9dde4afad6e589bd  figcraft-cli-0.20.0-macos-universal.zip` |
| Release URL | `https://github.com/storytold/figcraft/releases/download/v0.20.0/figcraft-cli-0.20.0-macos-universal.zip` |
| On `PATH` | not installed by the launcher; use the bundle first |

The install recipe in `SKILL.md` was not re-run this round; the size and checksum come from the
release's `SHA256SUMS.txt`. A launcher-only install now has the CLI inside the bundle, so
`command not found` means only that `PATH` lacks it.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 716 registered command specs (717 textual `spec!(` sites incl. the macro doc line; 529 in `crates/engine/src/cmd/`); live `commands --json` = 716; generated checklist says 715 and 217/217 menu items | `crates/engine/src/cmd.rs` `spec!`, `registry()`; `crates/engine/src/catalog.rs`; `docs/parity-checklist.md`; live CLI probe | implemented |
| 2 | 11 CLI subcommands incl. new `diff`; `export --layout`; `mcp --when-closed`; `--attach` deprecated; no colour-profile/JPG-quality flag | `apps/figcraft-cli/src/args.rs` `enum Command`, `DiffArgs`, `ExportArgs`, `McpArgs`; `apps/figcraft-cli/src/diff.rs` | implemented |
| 3 | **19 app control methods**: 17 `handle()` arms (incl. new `agent.folders`), `ui.screenshot` routed in `route_queued`, `events.poll` answered by the socket layer; `--control` token from a per-launch owner-only file required on the first request | `crates/ui-egui/src/control.rs` `handle`, `route_queued`; `apps/figcraft/src/control_server.rs`; `docs/control-protocol.md` | implemented |
| 4 | **Agents channel**: AgentLink server while the launcher switch names FigCraft; persistent owner-only token + `agent-connection.json`; challenge handshake or `auth {token}`; 1 MiB/8 MiB caps; confined to agent folders; no channel in a `--control` window | `apps/figcraft/src/agents.rs`, `crates/ui-egui/src/agents.rs`, `crates/mcp/src/backend.rs` (`signed_in`, `sign_in`), `docs/control-protocol.md`, `docs/mcp.md` | implemented (not exercised over a socket) |
| 5 | 25 MCP tools (new `agent_folders`); `list_commands {brief}`; `export` non-read-only; 3 resources + 2 templates; 8 prompts; protocol 2025-06-18 | `crates/mcp/src/tools.rs` `TOOL_NAMES`, `crates/mcp/src/{resources,prompts}.rs`; live stdio probe | implemented |
| 6 | `figcraft-cli mcp` routes to the open window via the launcher switch; `--headless` needs both roots; `--when-closed`; allowed servers for join/publish/share/reconnect | `apps/figcraft-cli/src/live.rs`, `apps/figcraft-cli/src/lib.rs` `mcp_plan`, `crates/engine/src/automation/file_access.rs`; `docs/mcp.md` | implemented |
| 7 | In-app Agent tab (Claude Code/Codex/OpenCode or API keys; same MCP tools; Ask/Auto; 5 built-in skills; history; variants; self-review) | `crates/agent/` (`session`, `skills`, `config`, `cli`, `mcp_http`, `openai`, `anthropic`), `crates/ui-egui/src/chat.rs`, `docs/harness.md` | implemented, GUI-only (browser excludes it) |
| 8 | Motion: per-page timeline, 10 commands, 15 animatable properties, 5 clip kinds, 12 easing presets + bezier/spring, preview playback | `crates/engine/src/cmd/animation.rs`; `crates/doc/src/anim/motion/{value,track,clip,easing}.rs`; `crates/ui-egui/src/motion/` | implemented (preview only) |
| 9 | Design review: 26 rules, 3 presets, audit/fix/assert/configure/rules; contrast read | `crates/engine/src/design/{mod,rules,audit,contrast}.rs`; `crates/doc/src/design_review.rs` | implemented |
| 10 | Design context, asset handoff (200-layer cap), visual compare, screen-size versions | `crates/engine/src/dev/{design_context,asset_handoff,visual_compare,responsive}.rs`; `docs/mcp.md` | implemented |
| 11 | Boards: 31 `board.*` commands; mind-map sides/org chart/outline/move; link cards; code-block gutter; ink lasso/pens/eraser modes; table row/column sizing | `crates/engine/src/boards/`, `crates/doc/src/board*.rs`, `docs/boards-parity.md` | implemented (partial tail: no `+` handles, drag detach, `.jam` export) |
| 12 | Media: PNG/JPEG/WebP/GIF/TIFF/BMP + HEIC/HEIF + AVIF + 21 raw extensions; video fills MP4/MOV/M4V H.264 (first frame as picture, presenter playback) | `crates/engine/src/cmd/file/load.rs`; `crates/format/src/raw.rs` `EXTENSIONS`; `crates/format/src/video.rs` `EXTENSIONS`, `playable`; `crates/format/src/video_web.rs` | implemented (HEIC/AVIF/video desktop-only; video narrow) |
| 13 | Adobe XD import, best effort (artboards, shapes, paths, text, images; no components/prototypes) | `crates/format/src/xd.rs`; `docs/file-format-parity.md` | implemented (best effort) |
| 14 | Prototype HTML export: visible top-level frames as images, click navigation/back/URL, offline | `crates/engine/src/cmd/file/export_html.rs`; `file.exportPrototypeHtml` spec | implemented (other triggers/overlays/variables warned) |
| 15 | App-project export layouts: flutter / ios (`Contents.json`) / android drawable folders | `crates/engine/src/cmd/file/app_layout.rs`; `apps/figcraft-cli/src/args.rs` `--layout`; `docs/cli.md` | implemented |
| 16 | Icon libraries: Phosphor + Bootstrap, pinned npm download, search/insert as vector layers | `crates/engine/src/icons.rs`; `docs/mcp.md` › Icon libraries | implemented (desktop; user consents) |
| 17 | Custom keyboard shortcuts: `pref.shortcut`, `pref.shortcutsReset`, panel; 169 default rows, 48 gestures | `crates/engine/src/keymap.rs`, `crates/engine/src/keymap/custom.rs`; `docs/mcp.md` | implemented |
| 18 | Plugin API 9: shipped libraries (8), HTTPS GET/HEAD to named hosts (9); sandbox otherwise no fs/net/clock; `image.data` | `crates/plugin/src/manifest.rs` `API_VERSION`; `docs/plugins.md` | implemented |
| 19 | Live sessions: 23 `collab.*` commands incl. `collab.serverFiles`; team lists/workspaces; pinned TLS off-loopback | `crates/engine/src/sharing/live/join.rs`, `crates/collab-net/src/cert.rs`, `apps/figcraft-server/src/cli.rs`, `docs/server.md` | implemented (preview) |
| 20 | `.figcraft` compact/streaming format: `mirror`/`vectorRef` records, lazy images, pass-through version snapshots | `crates/format/src/{streaming_save,version_store,image_store}.rs`, `crates/format/src/compact/`, `crates/format/src/lib.rs` | implemented |

## 2. Automation-surface counts: v0.19.0 → v0.20.0

| Surface | v0.19.0 | v0.20.0 (measured) | Change | Method |
|---|---:|---:|---|---|
| Command specs registered | 670 | **716** | +46, none removed | live `figcraft-cli commands --json \| jq length`; static `spec!(` extraction |
| `spec!(` textual occurrences | 671 | **717** | +46 (one is the macro doc line) | `grep -rho 'spec!(' crates/engine/src \| wc -l` |
| `spec!(` in `crates/engine/src/cmd/` | 501 | **529** | +28 | `grep -rho 'spec!(' crates/engine/src/cmd/ \| wc -l` |
| Menu items (generated checklist) | 215 / 215 | **217 / 217** | +2 | `docs/parity-checklist.md` (2026-12-04) |
| Keymap binding rows / gestures / groups | 167 / 48 / 12 | **169 / 48 / 12** | +2 (`edit.copyAsSvg`, `pref.liveDrag`) | `grep -cE '^\s+k\('`; gesture block count |
| CLI subcommands | 10 | **11** | +`diff` | `enum Command` in `apps/figcraft-cli/src/args.rs`; live `--help` |
| Control methods (app channel) | 18 | **19** | +`agent.folders` | 17 `handle()` arms + `ui.screenshot` + `events.poll`; 19 doc sections |
| MCP tools | 24 | **25** | +`agent_folders` | `TOOL_NAMES`; live `tools/list` |
| MCP resources / templates | 3 + 2 | **3 + 2** | unchanged | live `resources/list`, `resources/templates/list` |
| MCP prompts | 8 | **8** | unchanged | live `prompts/list` |
| `collab.*` commands | 22 | **23** | +`collab.serverFiles` | live catalog ids |
| `board.*` commands | 25 | **31** | +6 (link ×3, mind-map ×3) | live catalog ids |
| `motion.*` commands | 0 | **10** | new | live catalog ids |
| `design.*` commands | 5 | **5** | unchanged | live catalog ids |
| Plugin API | 7 | **9** | +libraries, +network | `crates/plugin/src/manifest.rs` |
| Locale catalogs | 27 | **27** | unchanged | `ls crates/ui-egui/locales/ \| wc -l` |
| Design-review rules / presets | 26 / 3 | **26 / 3** | unchanged | `RULES` ids; preset enum |
| Camera-raw extensions | 21 | **21** | unchanged | `crates/format/src/raw.rs` `EXTENSIONS` |
| Image extensions | 8 | **11** | +HEIC, +HEIF, +AVIF | `crates/engine/src/cmd/file/load.rs` list |
| Video extensions | 0 | **3** | MP4/MOV/M4V | `crates/format/src/video.rs` `EXTENSIONS` |
| Board templates | 5 | **5** | unchanged | `board_templates.rs` |
| Design templates / examples / example plugins | 8 / 5 / 4 | **8 / 5 / 4** | unchanged | `TEMPLATES` arrays; directories |
| Prototype triggers / actions / transitions / easings | 10 / 11 / 8 / 13 | **10 / 11 / 8 / 13** | unchanged | `crates/doc/src/proto.rs` enums |

## 3. Delta and release notes summary

`git diff --shortstat v0.19.0..HEAD` → **769 files changed, 67,688 insertions(+), 5,312
deletions(-)**. The GitHub compare API caps at 300 files, so this number comes from `git diff` in
the tag clone.

User-facing changes in the v0.20.0 release notes (summarised; the notes are intent, the code above
is the evidence):

- **Built-in AI agent**: an Agent tab that designs on the open canvas, with Claude Code / Codex /
  OpenCode subscriptions or API keys, permissions, skills, screenshots, variants and chat history;
  MCP clients can also drive the open window through the suite's agents channel.
- **Motion**: keyframe timeline, inspector, easing, clips and preview playback.
- **Media and formats**: video fills (MP4/MOV), HEIC/HEIF, AVIF, Adobe XD import, prototype HTML
  export, app-project export layouts (`--layout`), `.fig`/`.jam` Open With, HEIC upright handling.
- **CLI**: `figcraft-cli diff` for round-trip CI checks; the CLI now ships inside the macOS app.
- **Editor**: custom keyboard shortcuts, Duplicate as instances, Tidy sweep auto layout, section
  dark tones, image vectorize, Edit in PhotoCraft, math text, font records, colour contrast,
  session restore, file refresh across windows, view-only browser prototype, min/max window
  improvements.
- **Boards**: mind-map sides/org chart/outline, connector routing around obstacles, code-block line
  numbers, ink lasso, saved pens, stroke/point eraser, link cards, table row/column sizing, plugin
  widgets.
- **Components/Dev**: Uno components, variants, code connect and variable export; variant property
  Edit window; text/instance-swap defaults follow the main; library relinking; team links.
- **Collaboration/server**: team lists and a team workspace, `collab.serverFiles`, upload progress,
  server env configuration, Docker Compose and healthcheck, per-session TLS unchanged.
- **Plugins**: API 8 shipped libraries and API 9 HTTPS reads to named hosts; `image.data`.
- **Performance**: lazy image loading with a bounded cache, streaming saves, compact mirrored
  instances/vectors, off-thread presenter detail, drag/zoom render improvements.

## 4. Doc-vs-code drift found at this tag (code wins)

| Doc / baseline statement | Code reality |
|---|---|
| `docs/parity-checklist.md`: 715 commands (2026-12-04) | the tag registers **716**; live `commands --json` = 716 |
| `docs/target-app-parity.md` Headline: 212 / 212 menu items (2026-10-17) | checklist (2026-12-04) reports **217 / 217** |
| `docs/gaps.md` gap table still says "Video fills; HEIC images" under missing | both landed in detail sections (video 2026-12-01, HEIC 2026-11-24); AVIF landed 2026-12-04 |
| `docs/prototyping-parity.md` still lists "Prototype in a separate window" as missing | `proto.preview {window: true}`, `previewWindow` in `ui.inspect`/`ui.set`, and a pop-out button exist |
| CLI doc comment lists images without HEIC/AVIF | `crates/engine/src/cmd/file/load.rs` accepts `heic`, `heif`, `avif` |
| README status says ~49% ready | `docs/target-app-parity.md` Headline still says ~53% (not re-measured) |
| Baseline: board code blocks have no line-number gutter | gutter landed (release notes; `crates/engine/src/boards/board/code.rs`) |
| Baseline: mind maps cannot grow left, no outline | `board.mindMapLayout {layout: left\|both\|down}` and `board.mindMapOutline` exist; `+` handles/drag detach still missing |
| Baseline: no video/HEIC; video unsupported | MP4/MOV/M4V H.264 and HEIC/HEIF/AVIF are supported on desktop |
| Baseline: CLI asset 97.0 MB | v0.20.0 zip is **102.0 MB** (106,934,503 bytes) and the app ships the CLI |
| Baseline: launcher agents port uses a first-request token | v0.20.0 uses the AgentLink **challenge handshake** on a separate channel; `--attach` deprecated |
| Baseline: 18 control methods / 24 MCP tools / 10 CLI verbs | **19 / 25 / 11** |

## 5. Verification commands (read-only)

```sh
git -C <clone> rev-parse HEAD                                   # 7caa0f2a188a0ce83e7d50562dfff50d81705d20
git -C <clone> describe --tags --exact-match HEAD               # v0.20.0
git diff --shortstat v0.19.0..HEAD                              # 769 files, +67688 -5312
grep -rho 'spec!(' crates/engine/src | wc -l                    # 717 (one is the doc comment) -> 716 specs
grep -rho 'spec!(' crates/engine/src/cmd/ | wc -l               # 529
figcraft-cli commands --json | jq length                        # 716 (live)
figcraft-cli commands --json | jq -r '.[].id' | grep -c '^board\.'   # 31
figcraft-cli commands --json | jq -r '.[].id' | grep -c '^collab\.'  # 23
figcraft-cli commands --json | jq -r '.[].id' | grep -c '^motion\.'  # 10
ls crates/ui-egui/locales/ | wc -l                              # 27
awk '/pub const TOOL_NAMES/,/^\];/' crates/mcp/src/tools.rs | grep -oE '"[a-z_]+"' | wc -l   # 25
grep -n 'API_VERSION' crates/plugin/src/manifest.rs             # u32 = 9
grep -cE '^\s+k\(' crates/engine/src/keymap.rs                  # 169 binding rows
awk '/pub static GESTURES/,0' crates/engine/src/keymap.rs | grep -cE '^\s+\('   # 48
awk '/const RULES/,/^\];/' crates/engine/src/design/rules.rs | grep -c 'id: "'  # 26
grep -cE '^\s*"[a-z]+\.[a-z.]+"\s*=>' crates/ui-egui/src/control.rs  # 17 arms in handle()
grep -c '^### `' docs/control-protocol.md                       # 19 methods
grep -n 'EXTENSIONS' -A3 crates/format/src/raw.rs               # 21 raw extensions
grep -n 'EXTENSIONS' -A3 crates/format/src/video.rs             # mp4, mov, m4v
"<bundle>/Contents/MacOS/FigCraft" --version                    # FigCraft 0.20.0 (7caa0f2…)
"<bundle>/Contents/MacOS/figcraft-cli" --version                # figcraft-cli 0.20.0
```

MCP probe (headless, both roots): `initialize` → protocol `2025-06-18`, server `figcraft 0.20.0`;
`tools/list` → 25; `resources/list` → 3; `resources/templates/list` → 2; `prompts/list` → 8.

## 6. Uncertain / not verified

- **No live control or agents socket.** The `--control` token flow and the agents channel
  handshake were read in code and docs, not exercised; the in-app agent was not launched.
- **No GUI run.** Registry, docs, tests and packaging are the evidence; canvas, motion playback,
  video playback and the Agent tab were not exercised.
- **No build.** The live counts come from the shipped 0.20.0 binaries, not from a build of the
  checkout; they agree with static extraction.
- **Native-format caps are external.** Version/branch/member/document/unpack limits come from
  `craft-figcraft-format` at `d45308b…`; their values were not measurable in this checkout.
- **`.fig`/`.xd`/`.jam`/`.sketch`/REST/Penpot fidelity** remains best-effort and unproven against
  real files (`docs/gaps.md` 1 and 3).
- **Design-review and motion quality are unmeasured.** Rule definitions and tests exist; no corpus
  scores or animation evaluations were compared against a designer's judgment.
- **Video/HEIC/AVIF samples were not decoded this round**, and plugin network reads, team
  workspaces and TLS live sessions were not exercised.