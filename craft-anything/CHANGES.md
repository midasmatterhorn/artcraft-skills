# Craft Anything — round 2026-12-10 changes

Re-pinned: v0.6.1 (`48a9c5a`) → **v0.7.0** (`147ae6f`, published 2026-12-08; installed
`craft-anything-cli 0.7.0`). Minor-version jump with a very large delta (915 files, +184,229/−22,647),
so every count was re-measured from source at the new tag rather than carried over.

## Corrected / re-measured

- Engine tools 303 → **313** in the same 17 toolsets: `core` 36 → 37 (`core_evidence_groups_list`),
  `formats` 36 → 38 (`game_unreal_sound_export`, `web_openapi_export`), `browser` 22 → 24
  (`web_site_sign_in`, `web_site_sign_out`), `projects` 21 → 23 (`project_ai_requests_show`,
  `project_usage_reset`), `setup` 9 → 11 (`engines_analysis_stop`, `plugins_test`), `build` 6 → 7
  (`build_files_search`). Nothing removed; `MIN_TOOLS` stays 271.
- The installed CLI's `commands` list is **334**, not 313: 21 AI/setup-layer tools ride on top
  (`rebuild_*` 9, `assets_key_*` 3, `ai_model*` 4, `setup_*` 4, and the new `project_builder_set`).
  README's "320/300" and `docs/STATUS.md`'s "300/320" are still stale.
- **MCP count is mode-filtered and moved**: live `tools/list` returns **334** with `--deep --all-tools`
  and **117** with `--all-tools` in Clean room (was 108). The 117 ids equal
  `crates/engine/src/clean_room.rs` `TOOLS` exactly; the nine additions are the new tools plus
  `build_files_search` and `project_builder_set`.
- Coding-agent adapters 12 → **14** built-ins (Kimi Code, ZCode) with **11** modules, and **16** known
  agent CLIs (Qwen Code, Goose added). The old ledger's method for the known-CLI count
  (`grep '^    ("'` in `mod.rs`) now also matches two Windows install-location rows and reports 18;
  the skill quotes 16, counted inside the `KNOWN` table.
- Grants table extended: Kimi Code's ACP path gets the tool server and our approvals (unverified
  live); DeepSeek Harness is "not yet" for approvals; ZCode is "not yet" for both.
- Versioned files 12 → **15** rows: `craft.json` 5 → **7** (`toolchain`, `website_language`),
  `pin.json` 2 → **3** (`site`), `feed.json` 5 → **6** (`Ask.submission`), `usage.json` 1 → **2**
  (`restarted`), `standin.json` 1 → **2** (`order`, `write`), and three new files —
  `inbox/queued-request.json` (3), `craft-pseudocode-export.json` (2), `inbox/<id>.delivery.json` (1).
  Settings stays 3 and the doc row still says 2.

## Control / auth changes (AGENTS-IMPACT)

The skill carries an `AGENTS-IMPACT:` line because the control surface moved:

- An agent's own `craft-anything-cli` is pinned to the mode the person started the run in; `--deep` in
  a Clean-room run is refused (verified live), and `--allow-run` does nothing for an agent caller.
- Only the person answers an approval (`project_inbox_answer` refuses `Mcp`/`Agent`) — new enforcement.
- Only the person loosens asset spending: `project_assets_allow`/`project_assets_budget` let an agent
  lower or turn off, never raise or turn on — at v0.6.1 any caller could set them.
- New credential store: `web_site_sign_in` keeps a per-site browser profile under the config folder's
  `sign-ins/`, per host+port, deleted by `web_site_sign_out`, and both tools are dropped in MCP
  `--restricted` mode.
- Credential files are now owner-only: `config.toml` `0600` in a `0700` folder, inbox request/answer
  files and sign-in locks `0600`.
- A builder's shell command that names no timeout now stops after 20 minutes (Claude Code env), with
  the person-set ceiling still a pending roadmap item — the release notes' "2 hours" is not in code.

## Deepened this round

- New Study paths: website sign-in, HAR → stand-in backend (`web_standin_*`), OpenAPI 3.1 export of a
  recording, and the accessibility floor / requested website language in rebuild checks.
- New Build paths: choose a project's builder from CLI/MCP, person-only consent for generated assets
  (the budget fields existed at v0.6.1; the agent refusal is new), 429 retry and plan-limit stop, AI
  request telemetry and usage reset, plugin test, build file search.
- `How to operate` rewritten around the new per-project controls; the release install block is now
  0.7.0 (`craft-anything-cli-0.7.0-macos-universal.zip`, 30,864,762 bytes) and was checksum-verified
  live against `SHA256SUMS.txt`.

## Method

- `git rev-parse HEAD` in the pinned checkout: `147ae6fec8af767c5e90dc190794c2610431d52e`;
  `git describe --tags --exact-match` → `v0.7.0`. `git fetch --depth 1 origin tag v0.6.1`, then
  `git diff --shortstat v0.6.1 HEAD` → 915 files, +184,229/−22,647.
- Tool ids: `grep -c '^- \`' docs/tools.md` = 313; the 17 heading counts sum to 313; the added/removed
  sets were diffed between tags (`git show v0.6.1:docs/tools.md`). `MIN_TOOLS` read at
  `crates/engine/src/tool_list.rs:7`.
- Commands: installed `craft-anything-cli commands --json` (334 ids, all unique) diffed against the
  313 doc ids; the 21 extras are named in `evidence.md`.
- MCP: a stdio JSON-RPC handshake (`initialize`, `notifications/initialized`, `tools/list`,
  `prompts/list`) to the installed bundle's `mcp`, once with `--deep --all-tools` (334 tools, 6
  prompts) and once with `--all-tools` in Clean room (117 tools); the clean-room set was compared id by
  id against `clean_room::TOOLS`.
- Adapters: `built_in()` rows (14 `Arc::new`), `adapters/*.rs` (11 files), and the `KNOWN` table (16
  rows) in `crates/ai/src/cli_agents/mod.rs`.
- Constants re-read from code: manifest 7, settings 3, `.cany` 1, transcript 2, build-progress 2, pin 3,
  feed 6, usage 2, standin 2; `docs/file-formats.md` rows 15.
- Installed bundle inspected read-only: `Info.plist` 0.7.0 / `ai.storyteller.craft-anything`,
  `Contents/MacOS/` listing, `--version`, `--help`, `commands`, `capabilities`, the mode-pinning
  check with `CRAFT_ANYTHING_AGENT=clean-room`, and the downloaded 0.7.0 CLI's `--version` after a
  checksum match. The GUI was never launched and the app binary was not executed.
- Every repo-relative path cited in the skill was re-resolved against the v0.7.0 clone (brace lists
  expanded); all exist. `site_sign_in.rs`, `evidence_groups.rs`, `asset_tools.rs`,
  `program_facts_tools.rs`, `web_tools.rs`, `standin_tools.rs`, `a11y_floor.rs` and `ai_requests.rs`
  are cited for the first time and were read at this tag.

## Unchanged

- 17 toolsets; `MIN_TOOLS` 271; 6 MCP prompts; 12 named CLI subcommands; 17 UI languages; 8 toolchains;
  13 crates + 3 apps; 7 approval kinds; the `rebuild` flag set and defaults (`--rounds` 2,
  `--continue-in`/`--resume`, `--build-with`, `--generate-assets`); the three-width website check,
  game self-test and app-run comparison model; `mcp --restricted` with `--allow-web`/`--allow-capture`;
  `core_text_read`'s limits; settings 3, `.cany` 1, transcript 2, build-progress 2.

## Earlier rounds (still in effect)

- **2026-11-28b**: frontmatter `description` tightened below the 1,024-char parser cap (folded-YAML
  measure); this round's description is 939 characters and keeps the trigger terms, now quoting 313/334.
- **2026-11-15b**: the canonical *Getting the CLI* block (bundle copy → `~/.local/bin` link → verified
  release download) was added and is still the right path; this round only re-pins it to 0.7.0.

## Known gap in this round

- Pin-and-verify, not a fresh deep audit: the prose was not re-derived for every one of the 313 tools,
  and the 10 tools added at this tag are unit/smoke-tested rather than audited on real inputs. Tool
  availability on a given machine still depends on installed engines (`craft-anything-cli capabilities`
  is the live answer). The GUI was not launched, so the new Approvals menu, Start Guide, UI scale and
  the sign-in window are documented from code and docs only, and no coding-agent adapter was exercised
  live. The MCP counts are for a server with no target and default settings.
