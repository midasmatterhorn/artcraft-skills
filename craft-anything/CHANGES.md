# Craft Anything — round 2026-11-12 changes

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## 2026-11-15b — CLI availability and install

Round **2026-11-15b** (skills release v2.1.0) closes the launcher/CLI gap: the ArtCraft Launcher installs `Craft Anything.app`, whose bundle does ship `craft-anything-cli` — but nothing puts it on `PATH`, so `## How to operate` now carries one canonical *Getting the CLI* block — `command -v craft-anything-cli` → the bundle copy at `/Applications/Craft Anything.app/Contents/MacOS/craft-anything-cli` (quote the path; link it into `~/.local/bin`) → otherwise download `craft-anything-cli-0.6.1-macos-universal.zip` (27.9 MB) from `storytold/craft-anything` v0.6.1, compare it against `SHA256SUMS.txt`, `unzip`, `install -m 0755` into `~/.local/bin`, put that on `PATH`. It replaces the old GUI bullet's "no separate install is needed … or `cargo install --path apps/craft-anything-cli --locked`" prose, which offered a source build before a verified release binary; the build path survives only as an explicitly developer-only note. Measured 2026-11-15: checksum `ddbae05f…88c2f` matched, the bundle's copy prints `craft-anything-cli 0.6.1`, and the downloaded CLI prints the same.

Re-pinned: v0.5.0 (`622d023`) -> v0.6.1 (`48a9c5a`, installed `craft-anything-cli 0.6.1`).

## Corrected / re-measured

- Engine tools 301 -> **303** (17 toolsets unchanged): `core` 35 -> 36 (`core_text_read`, a paged text-source reader) and `projects` 20 -> 21 (`project_approvals_set`). `MIN_TOOLS` stays 271.
- The installed CLI's `commands` list is **323**, not 303: the same 20 AI/setup-layer tools ride on top (`rebuild_*` 9, `assets_key_*` 3, `ai_model*` 4, `setup_*` 4). README's "320 tools (300 in the engine)" and `docs/STATUS.md`'s "300 engine tools (320 with the AI and setup layers')" are still stale; quote 303/323.
- **MCP tool count is mode-filtered**: live `tools/list` against the installed bundle returns **323** tools with `--deep --all-tools` and **108** with `--all-tools` in Clean room (the 108 ids in `crates/engine/src/clean_room.rs`). 6 guided prompts, unchanged.
- Coding-agent adapters: the built-in registry went 9 -> **12** — Aider, Grok Build (ACP) and Devin joined — with **9** adapter modules (was 6) and **14** known agent CLIs (was 11). The previous round's "adapters 3 -> 6" counted module files, not registry entries; both bases are now stated.
- A per-adapter grants table now says what a builder gets: Claude Code, Copilot (ACP) and Grok (ACP) get our tool server and approvals; Codex, OpenCode and DeepSeek Harness get the server without our approvals; Devin gets both only over ACP; Gemini CLI, Antigravity, Hermes, Maki and Aider get neither.
- **Per-project approvals** are new: seven action kinds (`web`, `commands`, `outside_files`, `publish`, `delete_outside`, `system`, `other_tools`), each allow / ask / refuse or unset. Auto mode allows web, commands and outside files and refuses the other four; with Auto off, everything but web asks. An agent's own call may only tighten.
- Versioned files: `craft.json` 2 -> **5** (`approvals`, `agent_session_deep`, `capture_deep`), `inbox/build-progress.json` 1 -> **2** (`checked`, a fully passing round kept while its inputs are unchanged) and `transcript.json` 1 -> **2** (`deep`; a transcript without it resumes only in Deep). `pin.json` 2 and `feed.json` 5 unchanged; the doc table still has 12 rows.
- UI languages 15 -> **17**: ไทย (`th`) and Eesti (`et`) added.
- `rebuild` flags are unchanged, but a `--project-folder` that already holds a project keeps its saved target, settings and stack, treats the request as a follow-up, and refuses `--existing`, `--build-with` and `--generate-assets`.
- New AI-layer surface: a Codex CLI bundled inside ChatGPT.app/Codex.app is found after PATH; Settings → AI has a worker-backed Check for every local agent CLI; `requests_per_minute` paces an API backend; `ai add --acp` and `ai key --forget` were added.
- Added the `setup` caution from the embedded skill: re-running `setup --yes` over an entry that already ends in `--all-tools` writes the plain `mcp` command and drops the full tool list; `setup --dry-run` is the safe check.
- `docs/file-formats.md` now says manifest 5, progress 2 and transcript 2, but its `config.toml` row still says `SETTINGS_VERSION` = 2 while the code constant is 3 — the same drift as the previous three audits; the skill quotes the code.

## Method

- `git rev-parse HEAD` in the pinned checkout: `48a9c5a60ff83ff620f98661339be6281a7debc6`; `git describe --tags --exact-match` -> `v0.6.1`. Tree diff `v0.5.0..HEAD`: **499 files changed, +51,694/−3,455**. The checkout is shallow (one commit at HEAD), so no commit count is derived locally; the round context's 515 commits is not re-measured here.
- Tool ids: `grep -c '^- \`' docs/tools.md` = 303 and the toolset heading counts (36 + 55 + 14 + 36 + 8 + 14 + 6 + 24 + 22 + 11 + 14 + 9 + 17 + 1 + 21 + 9 + 6) = 303. The installed CLI's `craft-anything-cli commands` JSON = 323; its 20 extras were diffed against the generated list (`rebuild_*` 9, `assets_key_*` 3, `ai_model*` 4, `setup_*` 4).
- MCP counts: a stdio JSON-RPC handshake to the installed `craft-anything-cli mcp` with `tools/list`/`prompts/list`, once with `--deep --all-tools` (323 tools, 6 prompts) and once with `--all-tools` in Clean room (108 tools). `crates/engine/src/clean_room.rs` `TOOLS` has the same 108 ids, and `crates/mcp/src/lib.rs` `listed` explains the filter.
- Adapters: `built_in()` in `crates/ai/src/cli_agents/adapters.rs` = 12 `Arc::new` entries; `ls crates/ai/src/cli_agents/adapters/*.rs` = 9; `KNOWN` in `crates/ai/src/cli_agents/mod.rs` = 14 rows. The grants were read from `crates/ai/src/cli_agents/grants.rs` `DECLARED`.
- Approvals: `ACTION_KINDS` in `crates/engine/src/workspace.rs` (7 rows with `auto`/`manual` defaults), `project_approvals_set` in `crates/engine/src/tools/project_tools.rs`, and `docs/schemas/craft.schema.json` `approvals`.
- Constants: `MANIFEST_VERSION` 5, `SETTINGS_VERSION` 3, `FORMAT_VERSION` 1, `TRANSCRIPT_VERSION` 2, `BUILD_PROGRESS_VERSION` 2, `PIN_VERSION` 2, `FEED_VERSION` 5, each with the compile-time one-step-per-version assertion where it applies.
- `grep -cE 'name: "' crates/mcp/src/prompts.rs` = 6; `grep -cE '^\| \`' docs/file-formats.md` = 12; `grep -cE 'LangInfo \{ code:' crates/ui-egui/src/i18n.rs` = 17; `grep -c '\[\[toolchain\]\]' crates/engine/src/toolchains.toml` = 8.
- Installed bundle inspected read-only: `Info.plist` 0.6.1 / `ai.storyteller.craft-anything`, `Contents/MacOS/` listing, `craft-anything-cli --version`, `--help`, `commands`, `capabilities`, `rebuild --help`, `project-approvals-set --help`, `core-text-read --help`. The GUI was never launched and the app binary was not executed.
- Every repo-relative path cited in the skill was re-checked against the clone; all resolve. `apps/craft-anything-cli/src/{main,rebuild_cmd,ai_cmd}.rs`, `crates/engine/src/{workspace,settings,project,pins,feed,clean_room,tool_list}.rs`, `crates/engine/src/workspace/progress.rs`, `crates/engine/src/tools/{text_tools,project_tools,interaction_tools}.rs`, `crates/mcp/src/{lib,prompts}.rs`, `crates/ai/src/{context,pace}.rs`, `crates/ai/src/rebuild/{kept_check,study}.rs`, `crates/ai/src/cli_agents/{adapters,grants,mod}.rs` and its adapters, `crates/setup/src/plan.rs`, `crates/setup/src/skill.md`, `crates/ui-egui/src/i18n.rs` were read at the new tag.

## Unchanged

- 17 toolsets; `MIN_TOOLS` = 271; 6 MCP prompts; 12 named CLI subcommands; 12 versioned-file rows; 8 toolchains; 13 crates + 3 apps; the `rebuild` flag set and defaults (`--rounds` 2, `--continue-in`/`--resume`, `--build-with`, `--generate-assets`); the three-width website check, game self-test and app-run comparison model; `mcp --restricted` with `--allow-web`/`--allow-capture`; `pin.json` 2 and `feed.json` 5.
- 8 of the 12 versioned-file rows keep their versions (project.toml 1, usage 1, questions 1, mechanics 1, self-test 1, standin 1, pin 2, feed 5); three code versions changed (craft.json, build-progress, transcript) and one doc row is stale (settings 2 vs 3).
- The v0.3.0 -> v0.5.0 and v0.2.0 -> v0.3.0 delta paragraphs were kept as the two most recent historical deltas; the older v0.1.0 -> v0.2.0 paragraph was folded out of `SKILL.md` and is summarised here: the engine surface was unchanged (299 tools / 17 toolsets), the wave was in the AI layer (OpenCode adapter, npm-installed agents on Windows, local model servers accepting boolean schemas, failure logs, build activity feed, resumable "Try again", lock watchdog, crash naming, CJK fonts, `/app/…` path handling, doctor's live model-server check, version-only agent checks and estimated agent cost).

## Known gap in this round

- Pin-and-verify, not a fresh deep audit: the prose was not re-derived for every one of the 303 tools. Tool-level availability on a given machine still depends on installed engines (`craft-anything-cli capabilities` is the live answer), the GUI was not launched, so the approval-policy screen and the Simple/Advanced flows are documented from code and docs only, and no coding-agent adapter was exercised live. The MCP counts are for a server with no target and default settings.
