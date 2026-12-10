AGENTS-IMPACT: the control/auth surface changed at v0.7.0 — an integrator must re-check the repo AGENTS-anything claims. (1) **An agent's CLI is pinned to the run's mode**: `cli_run_mode()` reads `CRAFT_ANYTHING_AGENT`; only a Deep run may go Deep, any other value keeps it in Clean room, and `--deep` is refused with a stderr note (`crates/engine/src/tool.rs`; verified live — see probe 4). (2) **`--allow-run` is ignored for an agent's CLI**: only the person can allow tools that run code or change the computer; the flag prints a refusal note for an agent caller (`apps/craft-anything-cli/src/main.rs` `allow_run_for`, `caller`). (3) **Only the person answers an approval**: `project_inbox_answer` returns `NoPermission` for `Caller::Mcp` and `Caller::Agent` ("An agent can't answer an approval") — new enforcement; v0.6.1 had none (`crates/engine/src/tools/project_tools.rs`). (4) **Only the person loosens asset spending**: `project_assets_allow` / `project_assets_budget` now refuse an agent turning generation on or raising the budget (an agent may only lower or turn it off); at v0.6.1 any caller could set them (`crates/engine/src/tools/project_tools.rs` `agent()`). (5) **New credential store**: `web_site_sign_in` keeps a per-site browser profile in a private folder (`sign-ins/`) under the app's config folder, reuses a copy for that exact host+port, is deleted by `web_site_sign_out`, and both tools are dropped in MCP `--restricted` mode (`crates/engine/src/tools/site_sign_in.rs`, `crates/mcp/src/lib.rs` `ACTS_ON_DESKTOP`). (6) **Credential files are now owner-only**: `config.toml` is written `0600` in a `0700` folder, inbox requests/answers and saved-sign-in locks are `0600` (`crates/engine/src/settings.rs`, `crates/engine/src/inbox.rs`). (7) **A builder's shell command that names no timeout now stops after 20 minutes** (Claude Code `BASH_DEFAULT_TIMEOUT_MS`, max = the run's shell budget) (`crates/ai/src/cli_agents/mod.rs` `agent_env`). The MCP flag set itself is unchanged (`--all-tools`, `--restricted`, `--allow-web`, `--allow-capture`, `--inbox`, `--target`), and the Clean-room tool allow-list grew 108 → 117 (the nine additions include `web_site_sign_in`/`web_site_sign_out`, `project_builder_set`, `engines_analysis_stop`).

# Craft Anything — evidence ledger (tag v0.7.0)

Audit basis: this checkout is tag **`v0.7.0`**, commit **`147ae6fec8af767c5e90dc190794c2610431d52e`**
("Merge tested main for v0.7.0", 2026-12-08; shallow clone of the release tag). Inspection date
**2026-12-10**. The previous tag **`v0.6.1`** = `48a9c5a60ff83ff620f98661339be6281a7debc6` was fetched as
a second shallow root and diffed for the delta. The installed bundle is 0.7.0
(`CFBundleShortVersionString` 0.7.0, `CFBundleIdentifier` `ai.storyteller.craft-anything`); its bundled
`craft-anything-cli --version` prints `craft-anything-cli 0.7.0`; the GUI was never launched and the app
binary was not executed.

## Live probes (installed bundle, read-only)

| Probe | Reading |
|---|---|
| 1. Start of round, 2026-12-10, `Info.plist` `CFBundleShortVersionString` | **0.7.0** |
| 2. Start, bundled `Contents/MacOS/craft-anything-cli --version` | `craft-anything-cli 0.7.0` |
| 3. Start, bundled CLI `commands --json` / `capabilities` | **334** commands; capabilities `tools` 334, `version` 0.7.0, `analysis_mode` clean-room |
| 4. Mode pinning, live | `CRAFT_ANYTHING_AGENT=clean-room … --deep core-session-show` → prints "`--deep` is ignored: a coding agent started by Craft Anything is running this command in a Clean room run, so it stays in Clean room", and the result reports `analysis_mode: clean-room` |
| 5. End of round, same probes | CLI `0.7.0`, plist `0.7.0`, `commands` 334, `capabilities` tools 334 / version 0.7.0 |
| 6. Release asset, downloaded and checked | `craft-anything-cli-0.7.0-macos-universal.zip`, 30,864,762 bytes; `shasum -a 256` = `e1d3e13ac019096f48650b08870e8b35d2cfc5db829a83b5fbfaefa47a48f2eb`, equal to the release's `SHA256SUMS.txt`; the unzipped binary prints `craft-anything-cli 0.7.0` |

No launcher update happened mid-round: the start and end readings are identical (`Dec 8 19:25` bundle
mtime, version 0.7.0), so every count below is from the v0.7.0 tag and matches the live bundle.

## Release notes v0.6.1 → v0.7.0 (GitHub, `gh api repos/storytold/craft-anything/releases`)

Upstream calls it "the biggest release since 0.6.1: more than 1,100 changes … fixes for over 50
problems people reported". User-facing items, summarised (never used as a fact source — each claim
below was re-checked in code):

- **Builds**: a builder shell command that names no timeout now stops (was holding builds for hours);
  HTTP 429s are retried by themselves; a used-up Claude Code 5-hour/weekly plan limit stops the build
  with its reset time; Claude Code respects its own model setting and loads tool schemas on demand;
  a question asked with "Change it" on no longer edits the app; queued requests survive a restart.
- **AI**: new coding agents Kimi Code CLI, ZCode, Hermes and (on Windows) DeepSeek Harness; Codex model
  choice; OpenCode model listing fixed for 2.4; Lemonade and a custom-endpoint tab; OpenRouter free /
  no-tool models marked; pictures and videos attached to messages; per-backend billing shown.
- **Websites**: study a site behind a login with a saved sign-in; accessibility and requested-language
  checks; a website can be pinned as a frozen copy; a HAR can become a stand-in backend and an OpenAPI
  document.
- **Deep mode**: Ghidra 12.2 with guided setup, analysis can be stopped, honest fallback when Ghidra's
  import fails, a macOS `.app` studied as an app.
- **App**: Approvals menu shows each row's value; UI scale setting; macOS Edit menu; project names in
  Thai and other scripts preserved; "Just look inside" starts a new investigation.
- **Engines under the hood**: ~300 reader-hardening changes (archives, firmware/filesystem images,
  signatures, Swift, .NET, Java, Python 3.15 bytecode, Unity/Unreal textures, source maps, JS bundles),
  WebAssembly function-body decoding, packet captures, radio recordings.

## 1. Counts, old → new, with the method for each

| Surface | v0.6.1 | v0.7.0 | Method used at this tag |
|---|---:|---:|---|
| Engine tools / toolsets | 303 / 17 | **313 / 17** | `grep -c '^- \`' docs/tools.md` = 313; the 17 heading counts (37+55+14+38+8+14+6+24+24+11+14+9+17+1+23+11+7) = 313 |
| Tool floor `MIN_TOOLS` | 271 | 271 | `crates/engine/src/tool_list.rs:7` |
| CLI `commands` entries | 323 | **334** | installed `commands --json` length; the 21 ids not in `docs/tools.md` are the AI/setup extras |
| Named CLI subcommands | 12 | 12 | `Command` enum in `apps/craft-anything-cli/src/main.rs` (11 shown by `--help` + hidden `builder-notes`) + `Tool(Vec<String>)` |
| MCP tools (Deep, `--all-tools`) | 323 | **334** | live stdio `initialize` + `tools/list` |
| MCP tools (Clean room, `--all-tools`) | 108 | **117** | live `tools/list`; the 117 ids equal `crates/engine/src/clean_room.rs` `TOOLS` exactly (set equality checked) |
| MCP prompts | 6 | 6 | live `prompts/list` = `PROMPTS` (`crates/mcp/src/prompts.rs`) |
| Versioned file rows | 12 | **15** | `grep -cE '^\| \`' docs/file-formats.md` |
| `craft.json` / settings / `.cany` / transcript / build-progress / pin / feed | 5 / 3 / 1 / 2 / 2 / 2 / 5 | **7 / 3 / 1 / 2 / 2 / 3 / 6** | the `*_VERSION` constants in code (line numbers in the skill) |
| UI languages (`LANGUAGES`) | 17 | 17 | `grep -cE 'LangInfo \{ code:' crates/ui-egui/src/i18n.rs` |
| Project toolchains | 8 | 8 | `grep -c '\[\[toolchain\]\]' crates/engine/src/toolchains.toml` |
| Built-in agent adapters / adapter modules / known CLIs | 12 / 9 / 14 | **14 / 11 / 16** | `Arc::new` rows in `built_in()`; `ls crates/ai/src/cli_agents/adapters/*.rs`; rows inside `KNOWN` in `crates/ai/src/cli_agents/mod.rs` |
| Approval kinds | 7 | 7 | `KindRow {` rows in `ACTION_KINDS` (`crates/engine/src/workspace.rs`) |
| Workspace crates / apps | 13 / 3 | 13 / 3 | `ls crates`, `ls apps` |

**Count correction (method).** The previous ledger counted known agent CLIs with
`grep -c '^    ("' crates/ai/src/cli_agents/mod.rs`, which now also matches two Windows install-location
rows (`mod.rs:227-228`) and reports 18. Counted inside the `KNOWN` table the list holds **16** rows
(14 in v0.6.1 + Qwen Code and Goose). Both bases are stated so the integrator isn't surprised by 16 vs 18.

**Toolset deltas (nothing removed).** `core` 36 → 37 (`core_evidence_groups_list`), `formats` 36 → 38
(`game_unreal_sound_export`, `web_openapi_export`), `browser` 22 → 24 (`web_site_sign_in`,
`web_site_sign_out`), `projects` 21 → 23 (`project_ai_requests_show`, `project_usage_reset`), `setup`
9 → 11 (`engines_analysis_stop`, `plugins_test`), `build` 6 → 7 (`build_files_search`). Extras went 20 →
21 (new: `project_builder_set`). Clean room 108 → 117 (+`build_files_search`,
`core_evidence_groups_list`, `engines_analysis_stop`, `plugins_test`, `project_ai_requests_show`,
`project_builder_set`, `project_usage_reset`, `web_site_sign_in`, `web_site_sign_out`; none removed).

**Doc drift, uncorrected at this tag.** `README.md:191` still says "320 tools (300 in the engine …)" and
`docs/STATUS.md:428` still says "300 engine tools (320 with the AI and setup layers')" against 313/334;
`docs/file-formats.md:13` still gives `SETTINGS_VERSION` = 2 while `crates/engine/src/settings.rs:316`
says 3 (the same drift as the v0.3.0, v0.5.0 and v0.6.1 audits); `docs/tool-status.md`'s "Added since
the audit" list still names 16 tools and includes only one of the 10 added at this tag
(`project_ai_requests_show`).

## 2. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 313 engine tools in 17 toolsets; each an MCP tool + CLI command + agent tool | `docs/tools.md` (generated by `cargo xtask tools`, 313 rows); `crates/engine/src/tool_list.rs` `MIN_TOOLS = 271`, `report()` | implemented |
| 2 | The CLI's `commands` list is 334, not 313: 21 AI/setup tools on top (`rebuild_*` 9, `assets_key_*` 3, `ai_model*` 4, `setup_*` 4, `project_builder_set`) | installed `commands --json` diffed against the 313 ids in `docs/tools.md`; `apps/craft-anything-cli/src/main.rs` `make_engine` | implemented |
| 3 | MCP lists 334 tools in Deep `--all-tools` and 117 in Clean room; 6 guided prompts | live `tools/list` and `prompts/list`; `crates/mcp/src/lib.rs` `listed`/`tools_list`; `crates/mcp/src/prompts.rs` `PROMPTS`; `crates/engine/src/clean_room.rs` `TOOLS` (117, set-equal to live) | implemented |
| 4 | Shared-host MCP mode: `--restricted`, `--allow-web`, `--allow-capture`, `--inbox`, `--target`; restricted also drops the desktop sign-in tools | `apps/craft-anything-cli/src/main.rs` `Command::Mcp`; `crates/mcp/src/lib.rs` `restricted_refusal` (`ACTS_ON_DESKTOP`) | implemented |
| 5 | 12 named CLI subcommands + external tool pass-through; global `--format/--json/--project/--allow-run/--deep/--clean-room` | `apps/craft-anything-cli/src/main.rs` `Cli`, `Command`; installed `--help` | implemented |
| 6 | `rebuild` flags unchanged (`--rounds` 2, `--backend`, `--unattended`, `--projects-dir`, `--project-folder`, `--existing edit\|start-from`, `--continue-in`, `--resume`, `--build-with`, `--generate-assets`); a folder already holding a project becomes a follow-up | `apps/craft-anything-cli/src/rebuild_cmd.rs` `RebuildArgs`; `--help` | implemented |
| 7 | Website sign-in: visible window, per-site profile under the config folder's `sign-ins/`, exact host+port, `web_site_open` reuses a copy unless `signed_in: false`, `web_site_sign_out` deletes it, password/cookie values never read | `crates/engine/src/tools/site_sign_in.rs` `sign_ins_dir`; `crates/engine/src/tools/website_tools.rs` `web_site_open` summary and `reuse_profile` | implemented; GUI window not exercised here |
| 8 | Stand-in backend from a HAR: `web_standin_build` → `standin.json`, `web_standin_start` listens on loopback only, `web_standin_show` counts refused writes, `web_standin_stop` | `crates/engine/src/tools/standin_tools.rs`; `crates/analysis/src/standin.rs` `STANDIN_VERSION` 2; `docs/file-formats.md` standin row | implemented |
| 9 | `web_openapi_export` writes one OpenAPI 3.1 document per host, shapes only, no body values, cookies or credentials | `crates/engine/src/tools/web_tools.rs`; `docs/tools.md` `formats` | implemented |
| 10 | Per-project approvals: seven kinds, allow/ask/refuse/default; Auto on allows web/commands/outside_files and refuses the other four; Auto off asks for all but web; only the person loosens, an agent may only tighten | `crates/engine/src/workspace.rs` `ACTION_KINDS`; `crates/engine/src/tools/project_tools.rs` `project_approvals_set`, `agent()`; `docs/schemas/craft.schema.json` `approvals` | implemented |
| 11 | Asset spending is person-only: `generate_assets` off by default, budget default $5 (0–10,000); an agent may lower it or turn generation off, never raise or turn on | `crates/engine/src/workspace.rs` `ASSET_BUDGET_USD` 5.0, `asset_budget_usd`, `generate_assets`; `crates/engine/src/tools/project_tools.rs` `project_assets_budget`/`project_assets_allow` with `NoPermission` | implemented (new enforcement) |
| 12 | Only the person answers an approval; `project_inbox_answer` refuses `Caller::Mcp`/`Caller::Agent` | `crates/engine/src/tools/project_tools.rs` `project_inbox_answer`; unit test asserting `NoPermission` for both callers | implemented (new) |
| 13 | 14 built-in coding-agent adapters (11 modules) and 16 known agent CLIs; Kimi Code and ZCode added | `crates/ai/src/cli_agents/adapters.rs` `built_in()` (14 `Arc::new`); `crates/ai/src/cli_agents/adapters/*.rs` (11 files); `crates/ai/src/cli_agents/mod.rs` `KNOWN` (16 rows) | implemented; declarations only, no live run here |
| 14 | Grants table: Claude Code, Copilot (ACP), Grok (ACP) and Kimi Code (ACP) get tool server + approvals; Codex and OpenCode get the server without our approvals; DeepSeek Harness gets the server with approvals "not yet"; ZCode "not yet" for both; Devin both only over ACP; Gemini CLI, Antigravity, Hermes, Maki, Aider and plain get neither | `crates/ai/src/cli_agents/grants.rs` `DECLARED` (one row per adapter, checked by tests against what the adapter hands over) | implemented (typed declarations) |
| 15 | An agent's CLI is pinned to the run's mode; `--deep` is refused in a Clean-room run; `--allow-run` is ignored for an agent caller; an MCP client or agent starts a new project with generated assets off | `crates/engine/src/tool.rs` `cli_run_mode`, `AGENT_ENV`, `agent_env_value`; `apps/craft-anything-cli/src/main.rs` `caller`/`allow_run_for`; `docs/STATUS.md` "Clean room and Deep mode" row (R2.8: no release up to 0.5.0 reads `CRAFT_ANYTHING_AGENT`); verified live (probe 4) | implemented |
| 16 | Versioned project files, newer files never downgraded; manifest 7, settings 3, `.cany` 1, transcript 2, build-progress 2, pin 3, feed 6, usage 2, standin 2; docs table has 15 rows | `docs/file-formats.md`; `crates/engine/src/workspace.rs:88`; `crates/engine/src/settings.rs:316`; `crates/engine/src/project.rs:22`; `crates/ai/src/context.rs:22`; `crates/engine/src/workspace/progress.rs:21`; `crates/engine/src/pins.rs:51`; `crates/engine/src/feed.rs:25`; `crates/analysis/src/standin.rs:28`; settings row of the doc is stale (says 2) | implemented |
| 17 | Website checks: three widths by default (1440/768/390, up to four), an opt-in accessibility floor (`build.a11y_floor`, a floor not an audit) and the requested `website_language` | `crates/engine/src/settings.rs` `web_widths`; `crates/ai/src/rebuild/kinds/a11y_floor.rs`; `crates/ai/src/rebuild/kinds/website.rs`; `crates/engine/src/workspace.rs` `website_language` (manifest 7) | implemented |
| 18 | Pinned builds, including a frozen website copy served on its own loopback port (`pin.json` version 3 `site`) | `crates/engine/src/pins.rs` `PIN_VERSION` 3, `pin_v2_to_v3`, `Pin::site`, `Sites`; `crates/engine/src/tools/project_tools.rs` `project_pin_*` | implemented |
| 19 | A fully passing check round is kept in `build-progress.json` `checked` and stands while its inputs are unchanged | `crates/ai/src/rebuild/kept_check.rs`; `crates/engine/src/workspace/progress.rs` `CheckedBuild`; `docs/schemas/build-progress.schema.json` | implemented |
| 20 | A builder's shell command with no timeout stops after 20 minutes; the person-set ceiling is still pending | `crates/ai/src/cli_agents/mod.rs` `agent_env` (`BASH_DEFAULT_TIMEOUT_MS` = min(shell/2, 20 min), `BASH_MAX_TIMEOUT_MS` = shell); `docs/ROADMAP.md` `[ ]` command-limit items | implemented default / ceiling not implemented |
| 21 | Retry and plan-limit handling: a 429 is retried, a used-up Claude Code plan limit stops the build with its reset time | `crates/ai/src/failure.rs` `retry_after_secs`, `MAX_RETRY_WAIT`; `crates/ai/src/cli_agents/mod.rs` `plan_limit_fix`, `plan_limit` | implemented |
| 22 | AI request telemetry and usage reset: `project_ai_requests_show` (times, HTTP status, retry, tokens) and `project_usage_reset` | `crates/engine/src/ai_requests.rs`; `crates/engine/src/tools/project_tools.rs`; `docs/tools.md` `projects` | implemented |
| 23 | Generated assets: fal.ai key (keychain or private file) or the person's own ComfyUI server; `assets_image_generate` / `assets_model_generate` in the core toolset | `crates/engine/src/tools/asset_tools.rs`; `crates/engine/src/tools/mod.rs`; `docs/tools.md` `core` | implemented |
| 24 | `core_text_read` unchanged: UTF-8 / BOM'd UTF-16, 200 lines default, 2,000 max, 256 KiB a page, 64 MiB a file, binary refused, runs nothing; Deep-only | `crates/engine/src/tools/text_tools.rs` (`PAGE_BYTES`, `SNIFF`, `MAX_LINES`); absent from `clean_room::TOOLS` | implemented |
| 25 | Ghidra 12.2 guided setup, a running analysis can be stopped from the app or `engines_analysis_stop`, and a macOS `.app` is studied as an app | `docs/STATUS.md`; `docs/tools.md` `setup`; `crates/engine/src/tools/install_tools.rs`; `crates/engines/src/` | implemented; no Ghidra installed on this machine |
| 26 | 17 UI languages, 8 toolchains, 13 crates + 3 apps, 7 approval kinds | `crates/ui-egui/src/i18n.rs`; `crates/engine/src/toolchains.toml`; `ls crates`/`ls apps`; `crates/engine/src/workspace.rs` `ACTION_KINDS` | implemented / unchanged |
| 27 | macOS bundle ships `craft-anything-cli` beside the app | bundle `Contents/MacOS/` listing (two executables); `--version` → 0.7.0 | verified present |
| 28 | `setup` writes the plain `mcp` command, so re-running it over an `--all-tools` entry drops the full tool list; `--dry-run` changes nothing | `crates/setup/src/plan.rs` `default_command` (`[cli, "mcp"]`); `crates/setup/src/skill.md` warning | implemented |

## 3. Uncertain / not verified

- GUI behaviour was never launched: Simple/Advanced flows, the Start Guide, the Approvals menu, UI
  scale and the macOS Edit menu come from `README.md`, `docs/STATUS.md` and the UI crate layout, not
  from a screen.
- Tool-level availability on this machine depends on installed engines; the live `capabilities` run
  found adb, a Chromium browser, LLDB, Java and objdump, and no Ghidra/JADX/Apktool/Frida/tshark/
  rizin/rtl_433/Vineflower/ILSpy. `craft-anything-cli capabilities` remains the live answer.
- Codex, Copilot, Grok, Kimi Code, ZCode, Devin, Aider and the other adapters were not exercised here;
  their status is the README/STATUS text plus the typed grants table, not a live measurement.
- The website sign-in flow needs a desktop window and a real site; only its code path, tool text,
  storage location and restricted-mode exclusion were verified.
- The 10 tools added at this tag are unit/smoke-tested rather than part of the 2026-10-16 real-input
  audit; `docs/tool-status.md`'s "added since the audit" list has not been updated for them.
- The command-limit ceiling (per project, and in Settings) is a `[ ]` roadmap item; only the 20-minute
  default and the run's shell budget exist in code at this tag.
- `docs/file-formats.md` still says `SETTINGS_VERSION` = 2; the code and its migration list say 3.
  This drift has persisted across the v0.1.0, v0.3.0, v0.5.0, v0.6.1 and v0.7.0 audits.

## 4. Verification commands (read-only)

```sh
git -C <clone> rev-parse HEAD                                  # 147ae6fec8af767c5e90dc190794c2610431d52e
git -C <clone> describe --tags --exact-match                   # v0.7.0
git -C <clone> diff --shortstat v0.6.1 HEAD                    # 915 files changed, +184229 −22647
grep -c '^- `' docs/tools.md                                   # 313
grep -n 'MIN_TOOLS' crates/engine/src/tool_list.rs             # 271
grep -cE 'name: "' crates/mcp/src/prompts.rs                   # 6 prompts
grep -cE '^\| `' docs/file-formats.md                          # 15 versioned files
grep -cE 'LangInfo \{ code:' crates/ui-egui/src/i18n.rs        # 17 UI languages
grep -c '\[\[toolchain\]\]' crates/engine/src/toolchains.toml  # 8 toolchains
sed -n '/pub fn built_in/,/^        }/p' crates/ai/src/cli_agents/adapters.rs | grep -c 'Arc::new'   # 14
ls crates/ai/src/cli_agents/adapters/*.rs | wc -l              # 11 adapter modules
sed -n '/pub const KNOWN/,/^];/p' crates/ai/src/cli_agents/mod.rs | grep -cE '^    \('   # 16 known CLIs
sed -n '/const ACTION_KINDS/,/^];/p' crates/engine/src/workspace.rs | grep -c 'KindRow {'   # 7
<installed bundle>/Contents/MacOS/craft-anything-cli --version # craft-anything-cli 0.7.0
<installed bundle>/Contents/MacOS/craft-anything-cli commands --json | jq 'length'          # 334
<installed bundle>/Contents/MacOS/craft-anything-cli capabilities | jq '.tools'             # 334
# MCP tools/list with --all-tools: 334 with --deep, 117 without (Clean room); prompts/list: 6
grep -n 'pub const MANIFEST_VERSION' crates/engine/src/workspace.rs          # 7
grep -n 'pub const SETTINGS_VERSION' crates/engine/src/settings.rs           # 3
grep -n 'pub const FORMAT_VERSION' crates/engine/src/project.rs             # 1
grep -n 'pub const TRANSCRIPT_VERSION' crates/ai/src/context.rs             # 2
grep -n 'pub const BUILD_PROGRESS_VERSION' crates/engine/src/workspace/progress.rs  # 2
grep -n 'pub const PIN_VERSION' crates/engine/src/pins.rs                   # 3
grep -n 'pub const FEED_VERSION' crates/engine/src/feed.rs                  # 6
grep -n 'pub const USAGE_VERSION' crates/engine/src/workspace.rs            # 2
grep -n 'pub const STANDIN_VERSION' crates/analysis/src/standin.rs          # 2
```

## 5. Round history

- **2026-11-04**: pinned to `v0.3.0` = `e6280b5dc518b9f3266c82d794a4e2f0367d9a53`; engine tools 298 → 299.
- **2026-11-07**: pinned to `v0.5.0` = `622d023cdfdb91c00df8b9a37c486a2a18fb0917`; 301 tools / 17 toolsets, 321 commands.
- **2026-11-12**: pinned to `v0.6.1` = `48a9c5a60ff83ff620f98661339be6281a7debc6`; 303 tools, 323 commands, MCP 323 Deep / 108 Clean room, 12 versioned rows, adapters 12/9/14.
- **2026-12-10 (this round)**: pinned to `v0.7.0` = `147ae6fec8af767c5e90dc190794c2610431d52e`; 313 tools / 17 toolsets, 334 commands, MCP 334 Deep / 117 Clean room, 15 versioned rows, adapters 14/11/16, plus the control changes named in the AGENTS-IMPACT line. Path check: every repo-relative path cited in `SKILL.md` resolves in the v0.7.0 clone (brace lists expanded); no absolute local paths.
