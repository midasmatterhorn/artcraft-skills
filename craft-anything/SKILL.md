---
name: craft-anything
description: >-
  Craft Anything is ArtCraft's open-source, pure-Rust reverse-engineering and rebuilding workbench:
  point it at a website, desktop app, game or file, and it studies the original with real
  inspection tools (disassembler, decompiler, archives, browsers, databases), has a coding agent
  build a new project in the stack you name, and checks the result against the original until it
  matches. Trigger this skill whenever the user mentions Craft Anything (or `craft-anything-cli`,
  `craft.json`, `.cany`, "rebuild this website/app/game"), asks to inspect or reverse-engineer
  software they own, wants an agent-driven study-to-build-to-check pipeline, asks about its
  313-tool engine (334 with extras), its MCP server, Clean room vs Deep mode, or its project
  layout — and when they never name it but describe the job ("figure out how this
  site is built", "make me a clone of this app"). Do not assume IDA- or Ghidra-style behaviour: read
  this first.
---

# Craft Anything

**Audit basis.** Refreshed 2026-12-10 against tag **v0.7.0**, commit **`147ae6fec8af767c5e90dc190794c2610431d52e`** — `git rev-parse HEAD` in the pinned checkout confirms, and the installed bundle matches (`Info.plist` `CFBundleShortVersionString` 0.7.0, bundle id `ai.storyteller.craft-anything`; its bundled `craft-anything-cli --version` prints `craft-anything-cli 0.7.0`). The previous release this skill described was v0.6.1 (`48a9c5a60ff83ff620f98661339be6281a7debc6`).

**v0.6.1 → v0.7.0 delta.** 915 files changed (+184,229/−22,647); the release notes count "more than 1,100 changes" and fixes for "over 50" reported problems. Engine tools 303 → **313** in the same 17 toolsets: `core` 36 → 37 (`core_evidence_groups_list`), `formats` 36 → 38 (`game_unreal_sound_export`, `web_openapi_export`), `browser` 22 → 24 (`web_site_sign_in`, `web_site_sign_out`), `projects` 21 → 23 (`project_ai_requests_show`, `project_usage_reset`), `setup` 9 → 11 (`engines_analysis_stop`, `plugins_test`), `build` 6 → 7 (`build_files_search`); nothing was removed and `MIN_TOOLS` is still 271 (`docs/tools.md`; `crates/engine/src/tool_list.rs:7`). `craft-anything-cli commands` went 323 → **334** (313 + 21 AI/setup-layer extras; the new one is `project_builder_set`). MCP `--all-tools` live: **334** in Deep, **117** in Clean room (was 108; the nine additions are listed in `evidence.md`), 6 guided prompts, 12 named CLI subcommands — all unchanged in count. Versioned files went 12 → **15** rows: `craft.json` 5 → **7** (`toolchain`, `website_language`), `pin.json` 2 → **3** (`site`: a website's frozen copy), `feed.json` 5 → **6** (`Ask.submission`), `usage.json` 1 → **2** (`restarted`), `standin.json` 1 → **2** (`order`, `write`), plus three new files — `inbox/queued-request.json` 3, `craft-pseudocode-export.json` 2, `inbox/<id>.delivery.json` 1 (`docs/file-formats.md`). Coding agents: built-in adapters 12 → **14** (Kimi Code, ZCode; 11 adapter modules) and the known-CLI list 14 → **16** (Qwen Code, Goose), with Kimi Code's ACP path granted the tool server *and* our approvals while ZCode and DeepSeek Harness are declared "not yet" (`crates/ai/src/cli_agents/grants.rs`). New surfaces: a per-site **sign-in store**, a **stand-in backend** built from a HAR recording, an **OpenAPI export** of what a recording watched, an opt-in **accessibility floor** and a requested **website language** for rebuild checks, **person-only consent for asset spending** (the budget fields already existed; the enforcement is new), and AI request/usage telemetry. Control tightened: only the person answers an approval, loosens an asset budget or turns generated assets on; a CLI that a coding agent starts is pinned to the run's Clean-room/Deep mode and its `--allow-run` is ignored.

**v0.5.0 → v0.6.1 delta (history).** 499 files changed. Engine tools 301 → 303 (`core_text_read`; `project_approvals_set`), `craft.json` 2 → 5, coding-agent built-ins 9 → 12, UI languages 15 → 17, and per-project approvals for seven builder action kinds arrived there (`crates/engine/src/workspace.rs` `ACTION_KINDS`). Older deltas are summarised in `evidence.md` and `CHANGES.md`.

**Verify against your installed version** — the ArtCraft Launcher auto-updates, so a newer build may differ; every count quoted here was re-measured at this tag, and code paths that moved were re-cited. The measurement method for each count is in `evidence.md`.

## Overview

Craft Anything is "See how any website, app or game works, then have AI build your own version" — an open-source, clean-room engine in pure Rust by the ArtCraft/storytold project (`README.md`, MIT OR Apache-2.0). It works in four steps — **Study → Build → Check → Ready** — asking the person question/approval cards when a decision is theirs; each project carries its own approval policy, asset budget and chosen builder. Two UI modes drive the same engine: **Simple** (a project page with the four steps) and the **Advanced** workbench (functions, pseudo-C, disassembly, hex, call graphs, evidence ledger, agent console). **Clean room** (default) inspects only what a visitor can see and refuses look-inside tools; **Deep** reads code and files with the built-in engines and Ghidra when installed (`README.md` "Clean room or Deep"; `crates/engine/src/tools/deep.rs`). Building needs a coding agent signed in on the machine — **Claude Code** is supported first (your own unmodified `claude`, your own sign-in); Codex, Copilot, Grok Build, Kimi Code, OpenCode, DeepSeek Harness, Aider, Devin, ZCode and other ACP agents are built (`README.md` "AI"; `crates/ai/src/cli_agents/adapters.rs`). **Status: early alpha** — website rebuilds with three-width checks and game rebuilds in Unity/Unreal/Godot work today; app/game behaviour checks are partial; some engine tools are tested only against stand-ins (`README.md` Status; `docs/STATUS.md`; `docs/tool-status.md`). Source: GitHub `storytold/craft-anything`.

## Capabilities (verified)

### One tool registry, three surfaces

- **313 engine tools in 17 toolsets** at this tag, generated into `docs/tools.md` by `cargo xtask tools` and kept honest by a test floor (`MIN_TOOLS = 271`, unchanged; `crates/engine/src/tool_list.rs:7`). Each tool is simultaneously an **MCP tool**, a **CLI command** (`craft-anything-cli <id with dashes>`) and a callable tool for the coding agent; the AI and setup layers add 21 more on top (`rebuild_*` 9, `assets_key_*` 3, `ai_model*` 4, `setup_*` 4, `project_builder_set` 1), so `craft-anything-cli commands` prints **334**, not 313. Toolsets: `core` 37, `native` 55, `apple` 14, `formats` 38, `managed` (.NET) 8, `android` 14, `java` 6, `adb` 24, `browser` 24, `javascript` 11, `runtime` 14, `frida` 9, `application` 17, `database` 1, `projects` 23, `setup` 11, `build` 7 (`docs/tools.md`). The README's "320 tools (300 in the engine)" and `docs/STATUS.md`'s "300 engine tools (320 with the AI and setup layers')" are both stale — quote 313/334.
- **Results are evidence, not answers**: every result carries confidence, coverage and limitations; big ones come back as a summary and page with `core_evidence_browse`. The discipline rules (predict-then-check, cite evidence ids, absence is not proof) are appended to every guided prompt (`crates/mcp/src/prompts.rs` `DISCIPLINE`). Saved findings can be browsed by kind with `core_evidence_groups_list` (new; `crates/engine/src/tools/evidence_groups.rs`).
- **MCP server** (`craft-anything-cli mcp`): stdio JSON-RPC; tools default to Essentials plus enabled toolsets, `--all-tools` lists everything; `--inbox DIR` posts `core_person_ask`/`core_action_approve` cards for the desktop app to answer; `--target <json>` takes desktop target metadata (`apps/craft-anything-cli/src/main.rs` `Mcp`). The list is **filtered by mode**: measured against the installed bundle, Deep `--all-tools` lists **334** tools (313 + the 21 extras) while Clean room `--all-tools` lists **117** — exactly the ids in `crates/engine/src/clean_room.rs` `TOOLS` (`crates/mcp/src/lib.rs` `listed`). On a shared host use **`--restricted`**: it omits and refuses tools that act on the machine or reach the network, with `--allow-web` and `--allow-capture` to turn those classes back on, and it also drops the desktop sign-in tools (`crates/mcp/src/lib.rs` `restricted_refusal`). **6 guided prompts**, unchanged and confirmed live over `prompts/list` (`crates/mcp/src/prompts.rs` `PROMPTS`).
- **CLI subcommands** (`apps/craft-anything-cli/src/main.rs` `Command`): **12 named** — `mcp`, `setup`, `doctor`, `uninstall`, `commands`, `capabilities`, `triage <path>`, `report [--html] [--out] [--no-evidence]`, `chat`, `rebuild`, `ai`, and the hidden `builder-notes` hook (`--help` shows the first 11) — plus **`Tool(Vec<String>)` pass-through** so every tool id is a subcommand (`core-text-read`, `project-assets-budget`, …). Global flags: `--format` (`json`, `jsonl`, `md`, `text`, `csv`, `tsv`; `--output-format` when a tool has its own `--format`), `--json`, `--project`, `--allow-run`, `--deep`, `--clean-room`. Unknown flags are refused.
- **Rebuild from the terminal** (questions asked in the terminal): `craft-anything-cli rebuild <target|"-" for none> "<request>"` with `--rounds N` (default 2), `--backend`, `--unattended`, `--projects-dir`, `--project-folder` + `--existing edit|start-from`, `--continue-in` + `--resume`, `--build-with`, `--generate-assets` (`apps/craft-anything-cli/src/rebuild_cmd.rs`). A folder that already holds a project keeps its saved target, settings and stack and treats the request as a follow-up; `--existing`, `--build-with` and `--generate-assets` are refused there. `--deep`/`--clean-room` are global.

### Study (the inspection engine)

- Its own pure-Rust **decoders, disassembler and decompiler** work without outside programs; Deep mode additionally uses **Ghidra** when installed (`README.md` "Under the hood"). Native programs (ELF/Mach-O/PE), .NET (incl. IL2CPP, bundles), Java (with decompilation), Android (adb, APK/AXML/ARSC signing), Apple (runtime, codesign, CAR, and a `.app` studied as an app), Electron (asar, fuses, runtime), JavaScript/JS bundles, websites (CDP browser automation), firmware, packet captures (built-in pcap/pcapng decoding), databases, game archives — one toolset each (`crates/engine/src/tools/`, `crates/formats/src/`). This release hardened readers for ZIP64/TAR/XZ/PyInstaller archives, SquashFS/cramfs/JFFS2/ext images, signatures, Swift, .NET, Java, Python 3.15 bytecode, Unity (crunched) and Unreal textures, source maps and JS bundles, and decoded WebAssembly function bodies (`docs/STATUS.md`; `crates/formats/src/`).
- **Websites** gained the study paths most agents need: open a page with a **saved sign-in** (see below), record a **stand-in backend** from a HAR (`web_standin_build` → `standin.json`, `web_standin_start` serves it on loopback only, `web_standin_stop`, `web_standin_show` lists what was asked and refused), and export what a recording observed as **OpenAPI 3.1** per host with shapes only (`web_openapi_export`; `crates/engine/src/tools/standin_tools.rs`, `crates/engine/src/tools/web_tools.rs`, `crates/analysis/src/standin.rs`).
- **Text sources** are readable outside a build: `core_text_read` takes an absolute path or the active target, reads UTF-8 and BOM'd UTF-16, pages by lines (default 200, max 2,000, 256 KiB a page, 64 MiB a file), counts invalid bytes as U+FFFD, refuses a file with a zero byte in its first 8 KiB as binary, and runs nothing (`crates/engine/src/tools/text_tools.rs`). It is Deep-only because it carries target content.
- External engines are optional and detected: Ghidra (12.2 with guided setup), Cutter, rizin, GDB, LLDB, Frida, adb, jadx, JEB, tshark, apktool, ILSpy, Vineflower and rtl_433 (`crates/engines/src/`; `engines_*` tools in `docs/tools.md`); `craft-anything-cli doctor` checks the install, registrations, engines, AI backends and the MCP server. A running Ghidra analysis can be stopped from the app or with `engines_analysis_stop` (new; `docs/tools.md` `setup`).
- "Just look inside" opens a target for questions without building anything (Deep mode), and now starts a fresh investigation instead of saving into the last build (`docs/STATUS.md`).

### Build, check, refine

- The builder is **your own Claude Code** (first-class). Codex, Copilot (ACP), Grok Build (ACP), Kimi Code (ACP), OpenCode, DeepSeek Harness, Aider, Devin, ZCode and plain ACP agents are switchable per backend; **which builder gets the tool server and the approval policy is declared per adapter**, not assumed (`crates/ai/src/cli_agents/grants.rs` `DECLARED`): Claude Code, Copilot, Grok and Kimi Code get both; Codex and OpenCode get the server without our approvals; DeepSeek Harness gets the server with approvals "not yet" confirmed; ZCode is "not yet" for both; Devin gets both only over ACP; Gemini CLI, Antigravity, Hermes, Maki and Aider get neither. A project's builder can now be chosen from the CLI or MCP (`project_builder_set`). Craft Anything never sees your account; generated pictures and 3D models are opt-in with your own fal.ai key or your own ComfyUI server.
- **Per-project approvals**: seven action kinds, each allow / ask / refuse; unset follows Auto mode (Auto: allow web, commands, outside files; refuse publish, deletes outside, system, other tools. Auto off: ask for all but web). The person loosens from the app or CLI; an agent's `project_approvals_set` may only make a kind stricter (`crates/engine/src/workspace.rs` `ACTION_KINDS`; `crates/engine/src/tools/project_tools.rs`).
- **Asset spending is the person's**: `generate_assets` is off until the person turns it on and `asset_budget_usd` defaults to **$5** (0–10,000). `project_assets_allow` and `project_assets_budget` refuse an agent's call that would turn generation on or raise the budget with `NoPermission`; an agent may only turn it off or lower it (`crates/engine/src/workspace.rs` `ASSET_BUDGET_USD`; `crates/engine/src/tools/project_tools.rs`).
- **Checks**: websites are compared at three screen widths by default (1440 / 768 / 390, up to four configured), games run the generated program's own `--self-test` against `checks/round-N/self-test.json`, app runs are compared; each round writes into `checks/` and the agent refines what doesn't match (`crates/engine/src/settings.rs` `web_widths`; `crates/engine/src/self_test.rs`; `docs/file-formats.md`). A website build can also be held to an opt-in **accessibility floor** (`build.a11y_floor`, judged per page on the capture's accessibility outline — a floor, not an audit) and to the **language the request asked for** (`website_language` in `craft.json`; `crates/ai/src/rebuild/kinds/a11y_floor.rs`, `crates/ai/src/rebuild/kinds/website.rs`). A fully passing round is kept (`inbox/build-progress.json` `checked`) and stands while nothing it looked at changes (`crates/ai/src/rebuild/kept_check.rs`).
- **Pinned builds** (`project_pin_*`): a program is copied and frozen, and a **website** pin copies the built site and serves it on its own loopback port — `pin.json` version 3 records `site` so a build that doesn't know it can't mistake the pin for a program (`crates/engine/src/pins.rs`; `crates/engine/src/tools/project_tools.rs`).
- New projects in Python, Go, .NET, Maven, Gradle and Make are built, tested and launched from one catalogue (`crates/engine/src/toolchains.toml` — 8 toolchains with Rust and Node.js; unchanged).
- **Plugins**: MCP servers, and WASM components in builds with the `wasm-plugins` option; `plugins_test` (new) checks one without starting a build (`crates/engine/src/plugins.rs`; `crates/engines/src/wasm_plugin.rs`).

### Project folder and file formats (all versioned, migration steps on open)

- New projects go to `Documents/Craft Anything` (Settings → General) unless `--project-folder`. Layout: `craft.json` (request, target, status, history, approvals, budget, builder), `capture/`, `app/` (the generated project), `checks/`, `investigation.cany/` (evidence ledger), `inbox/` (open questions, `build-progress.json`, `queued-request.json`) (`README.md` "Get started").
- Version constants in code: `craft.json` `MANIFEST_VERSION` **7** (`crates/engine/src/workspace.rs:88`), `config.toml` `SETTINGS_VERSION` **3** (`crates/engine/src/settings.rs:316`), `investigation.cany/project.toml` `FORMAT_VERSION` **1** (`crates/engine/src/project.rs:22`), `transcript.json` **2** (`crates/ai/src/context.rs:22`), `inbox/build-progress.json` **2** (`crates/engine/src/workspace/progress.rs:21`), `pin.json` **3** (`crates/engine/src/pins.rs:51`), `feed.json` **6** (`crates/engine/src/feed.rs:25`), `usage.json` **2** (`crates/engine/src/workspace.rs` `USAGE_VERSION`), `standin.json` **2** (`crates/analysis/src/standin.rs:28`). `docs/file-formats.md` now has **15 rows** and adds `inbox/queued-request.json` (3), `craft-pseudocode-export.json` (2) and `inbox/<id>.delivery.json` (1); manifest, settings, `project.toml`, build-progress, pin and `usage.json` each assert one migration step per version at compile time, while `feed.json` and `transcript.json` migrate by field and shape. ⚠️ **Repo-doc drift:** the same table's `config.toml` row still says `SETTINGS_VERSION` = 2 while the code says 3 — trust the code constant (`docs/file-formats.md:13`).
- **Mode is recorded with the work**: `craft.json` keeps `agent_session_deep`, `capture_deep` and `website_language`; a version-3 session and a version-4 capture migrate as Deep, and a capture studied in one mode is not handed to a build in the other — the run studies again (`crates/engine/src/workspace.rs` `manifest_v3_to_v4`/`manifest_v4_to_v5`/`manifest_v6_to_v7`; `crates/ai/src/rebuild/study.rs`).
- Newer files are never downgraded or overwritten: `craft.json` opens read-only (saving refused, also by a build that read the file before a newer one brought it forward), `project.toml` is refused with "update Craft Anything", `build-progress.json` stops the build and leaves the record unchanged (`docs/file-formats.md`).

### AI backends and coding agents

- **Anthropic, OpenAI, OpenRouter, xAI (Grok, when `XAI_API_KEY` is set), local OpenAI-compatible servers** and a **custom endpoint** tab that tests an address before saving are available for questions and analysis (Settings → AI; `README.md` "AI"). Backends can be paced with `requests_per_minute` so every conversation on a backend shares one request budget (`crates/ai/src/pace.rs`), and `project_ai_requests_show` (new) lists what each request cost in time and tokens (`crates/engine/src/ai_requests.rs`; `crates/engine/src/tools/project_tools.rs`).
- **Retries and limits**: a builder that hits a 429 waits and retries without a person pressing Retry; a used-up Claude Code 5-hour/weekly plan limit stops the build with when it resets instead of retrying (`crates/ai/src/failure.rs`; `crates/ai/src/cli_agents/mod.rs` `plan_limit_fix`). A builder's own shell command that names no timeout stops after **20 minutes** (Claude Code `BASH_DEFAULT_TIMEOUT_MS`), and a long build may ask for up to its shell budget (8 h); the person-set ceiling is still a pending roadmap item, so don't quote "2 hours" (`crates/ai/src/cli_agents/mod.rs` `agent_env`; `docs/ROADMAP.md`).
- **Coding-agent CLI management**: `ai list|detect|add|remove|key|on|off|program|folder|model|effort|test|builder|extractor`, plus `ai model set` / `ai models` and a per-agent tool list of Auto / Lean / Full (`apps/craft-anything-cli/src/ai_cmd.rs`). `ai add --acp` turns on ACP for an `agent_cli` backend, `ai key --forget` drops a saved key, and `ai test` checks a backend and reports its result and latency (for an agent CLI that is a version/sign-in check, not a prompt). Settings → AI's **Check** runs an agent's `--version` (and sign-in status where the adapter can tell) on a worker without sending a prompt; a macOS Dock launch also finds a Codex CLI inside ChatGPT.app/Codex.app after PATH, and agents are re-detected after a restart (`docs/codex.md`; `docs/STATUS.md`). Pictures and videos can be attached to a project's messages.

## Known limitations and not-implemented

Do not assign these at v0.7.0:

- **Only Claude Code is the first-class, verified builder.** Codex, Copilot, Grok Build, Kimi Code and the other ACP adapters are built; README says Maki and Devin have been run live, Kimi Code has not, and Codex hasn't been verified on a real install (`README.md` "AI"; `docs/STATUS.md`).
- **ACP agents are build-only**: Grok Build and Kimi Code refuse Clean room, deep chats and questions, because a native read doesn't ask permission; a deep build is allowed and an edit is gated only when the agent asks (`docs/STATUS.md`).
- **Approvals are a bar, not a wall.** They decide what the builder may do without asking; a builder allowed to run commands runs with the person's own permissions and could change project records another way. `commands: allow` is Auto mode's default and trusts the builder (`docs/claude-code.md`).
- **An agent cannot loosen approvals or spending**: `project_approvals_set`, `project_assets_budget` and `project_assets_allow` from MCP or an agent CLI may only tighten; changing the other way is the person's job in the app or CLI (`crates/engine/src/tools/project_tools.rs` `agent()`; `crates/engine/src/tool.rs` `AGENT_ENV`).
- **Not every builder gets the same powers.** Gemini CLI, Antigravity, Hermes, Maki and Aider get neither our tool server nor our approvals; Codex and OpenCode get the server without our approval decisions; DeepSeek Harness and ZCode are declared "not yet" for approvals; Devin only over ACP (`crates/ai/src/cli_agents/grants.rs`).
- **Grok Build and Kimi Code are build backends only**: chats and questions are refused (`docs/STATUS.md`).
- **Behaviour checks for apps and games are partial**; website checks are the mature path.
- **Some engine tools are tested only against stand-ins** (`crates/engine/src/tools/standin_tools.rs`; `docs/tool-status.md` marks each tool). That page's "added since the audit" list is stale: it names 16 tools, only one of the 10 added at this tag (`project_ai_requests_show`), so the other nine (`core_evidence_groups_list`, `web_openapi_export`, `web_site_sign_in`, `web_site_sign_out`, `game_unreal_sound_export`, `project_usage_reset`, `engines_analysis_stop`, `plugins_test`, `build_files_search`) carry no audit note there.
- **Clean room is not an OS sandbox**: it is a rule about which tools Craft Anything offers and refuses. A coding agent you run still acts as you, with its own permissions (`README.md` "Clean room or Deep").
- **Clean room offers only 117 tools** (measured over MCP); expecting the other 217 is a mode error, not a missing install.
- **Installing dependencies runs code**: npm install scripts, Rust build scripts and Python source packages execute on the machine. Craft Anything asks before a command kind it has not seen in the project; "always allow" then covers every later command of that kind, so grant it only for trusted dependencies (`README.md` "Responsible use").
- **`core_text_read` is not a parser**: it refuses a file with a zero byte in its first 8 KiB, cuts lines over 256 KiB, caps at 64 MiB, and runs nothing; use `core_target_triage` or the native tools for binaries (`crates/engine/src/tools/text_tools.rs`).
- **A saved website sign-in is a credential on disk**: anyone who can open your files on that computer could use it, it may also hold other sites passed through while signing in, and it is per host + port (`crates/engine/src/tools/site_sign_in.rs`).
- **The command ceiling a person sets is not implemented yet** (roadmap `[ ]`), only the 20-minute default and the build's shell budget; the admin ceiling "2 hours" in the release notes is not in this tag (`docs/ROADMAP.md`).
- The managed tier is parked, not "next" (`docs/ROADMAP.md`); the browser build is a viewer, not the full workbench (`apps/craft-anything-web`; `README.md` Status).
- It **never bypasses DRM, logins or anti-cheat**, and the builder is told not to copy logos/photos/text without confirmation of ownership — respect that when writing requests (`README.md` "Responsible use").

## How to operate

- GUI: `open -a "Craft Anything"`; the app binary is `Contents/MacOS/craft-anything`. Do not launch the GUI just to run a CLI command — see *Getting the CLI* below for where `craft-anything-cli` lives and how to install it.
- Mode: switch Clean room/Deep in the title bar or Settings, `craft-anything-cli settings-set --key deep_mode --value true`, or `--deep`/`--clean-room` per CLI run.
- Typical agent flow:
  ```sh
  craft-anything-cli doctor                      # what's missing (agents, engines, AI)
  craft-anything-cli capabilities                # toolsets, availability, engines
  craft-anything-cli triage ./target.bin         # first look, evidence records
  craft-anything-cli rebuild https://example.com "Recreate this website" --rounds 2
  craft-anything-cli rebuild - "A snake game in Rust"
  craft-anything-cli rebuild https://example.com "Make the header blue" --continue-in "<folder>"
  craft-anything-cli report --out report.md      # readable report from the ledger
  ```
- Per-project controls (the tool's `--project` is the project folder, not the CLI's global evidence project):
  ```sh
  craft-anything-cli project-approvals-set --project "<project folder>"
  craft-anything-cli project-approvals-set --project "<project folder>" --kind publish --mode refuse
  craft-anything-cli project-assets-budget --project "<project folder>" --budget-usd 10
  craft-anything-cli project-assets-allow  --project "<project folder>" --allow true
  ```
- Websites: `craft-anything-cli web-site-sign-in --url https://example.com` (a visible window; the person signs in and closes it), `web-site-sign-out --url …` to forget it, `web-standin-build` / `web-standin-start` / `web-standin-show` for a recorded backend, `web-openapi-export` for the recorded API.
- Read a source text without a build: `craft-anything-cli core-text-read --path "<absolute path to notes.md>" --offset 0 --limit 200`.
- Serve the tools: `craft-anything-cli mcp --all-tools` (all 334 in Deep) or `craft-anything-cli mcp --restricted --inbox "<folder>"` on a shared host. A Clean room server can list only the 117 Clean-room tools, whatever `--all-tools` says. The global `--allow-run` skips the consent prompt for tools that run code or change a device — use it only on a target you own.
- Settings live in `config.toml` (`engine::settings::config_dir()`, version 3, written owner-only `0600` in a `0700` folder); `craft-anything-cli doctor` output is the live answer for paths and installed engines.

### Getting the CLI (the launcher installs the app, not the CLI)

The ArtCraft Launcher installs `Craft Anything.app`; it does not put `craft-anything-cli` on your
`PATH`. It **does** ship a copy inside the bundle at
`/Applications/Craft Anything.app/Contents/MacOS/craft-anything-cli`, the same build as the app, so
a launcher install can use that binary directly. The CLI is published on the app's GitHub release,
`craft-anything-cli-0.7.0-macos-universal.zip` (30,864,762 bytes / 29.4 MB), so
`craft-anything-cli` answering *command not found* means "not installed yet", not "not supported".

Find it, in this order:

1. **On `PATH`** — `command -v craft-anything-cli`. If it answers, `craft-anything-cli --version`
   must report the version this skill was written against (0.7.0). A different version means the CLI
   and the app have drifted: re-read *Verify against your installed version* before trusting ids.
2. **Bundle copy** — `"/Applications/Craft Anything.app/Contents/MacOS/craft-anything-cli"
   --version`; to make it callable as `craft-anything-cli`, link it: `mkdir -p ~/.local/bin && ln -sf
   "/Applications/Craft Anything.app/Contents/MacOS/craft-anything-cli"
   ~/.local/bin/craft-anything-cli`.
3. **Install it from the release** — user-local, no `sudo`:

```sh
APP_VER=0.7.0
REL="https://github.com/storytold/craft-anything/releases/download/v$APP_VER"
ASSET="craft-anything-cli-$APP_VER-macos-universal.zip"
mkdir -p "$HOME/.local/bin" "$HOME/Downloads/craft-anything-cli" && cd "$HOME/Downloads/craft-anything-cli"
curl -fLO "$REL/$ASSET" && curl -fLO "$REL/SHA256SUMS.txt"
expected=$(grep -F "$ASSET" SHA256SUMS.txt | awk '{print $1}')
actual=$(shasum -a 256 "$ASSET" | awk '{print $1}')
[ "$expected" = "$actual" ] && echo "checksum OK" || { echo "checksum MISMATCH — stop"; exit 1; }
unzip -oq "$ASSET"
install -m 0755 "craft-anything-cli-$APP_VER-macos-universal/craft-anything-cli" "$HOME/.local/bin/craft-anything-cli"
"$HOME/.local/bin/craft-anything-cli" --version
```

`~/.local/bin` must be on `PATH` for the shell that runs the skill:
`export PATH="$HOME/.local/bin:$PATH"` (put it in your shell profile to keep it).

Rules: never `sudo` into `/usr/local`, never unzip into `/Applications`, and never replace an
existing `craft-anything-cli` of a different version without telling the user. Building from source
(`cargo install --path apps/craft-anything-cli --locked`) is a developer path only — full Rust
1.97+ toolchain, minutes of compiling; prefer the release binary above. Prefer the bundle copy
(step 2) — it is the same commit as the app; a downloaded CLI is only needed on a machine without
the app.

## Working with an AI agent

- **You are also the builder Craft Anything drives.** When its coding-agent bridge launches you, read the inbox/notes flow: the person's answers arrive via the `builder-notes` hook; approval-required actions go through `core_action_approve` rather than being assumed. Your CLI calls inherit `CRAFT_ANYTHING_AGENT`, so they are treated as an agent's (`crates/engine/src/tool.rs` `AGENT_ENV`; `apps/craft-anything-cli/src/main.rs` `caller`).
- **Your mode is the run's mode.** A CLI an agent runs takes the mode the app started it in: `--deep` in a Clean-room run is refused with a note on stderr, and no agent run can leave Clean room (`crates/engine/src/tool.rs` `cli_run_mode`; verified live against the installed CLI — see `evidence.md`).
- **`--allow-run` is the person's, not yours.** For an agent's CLI it does nothing and says so; only the person can allow tools that run code or change the computer (`apps/craft-anything-cli/src/main.rs` `allow_run_for`).
- **Study first, honestly**: keep the investigation memory current (`core_investigation_show`, `core_brief_write`, `core_plan_update`, `core_hypothesis_record`, `core_finding_record`, `core_handoff_write`) — the MCP prompts enforce this discipline and it makes your answers auditable. The embedded skill `setup` installs says the same (`crates/setup/src/skill.md`, version 2).
- **Respect the mode.** In Clean room the look-inside tools are absent from the list and refused with `details.reason` `clean_room`; don't try to work around them. A capture or transcript made in one mode is not resumed in the other; switching to Deep is the person's decision.
- **Prepare inputs** in formats the toolsets open (archives, binaries, captures, DB dumps); use `core_archive_extract` rather than shelling out, so evidence lands in the ledger. For plain source text, `core_text_read` keeps pages, offsets and counting in the evidence record.
- **Verify rebuilds** from `checks/` outputs and the per-round comparison reports; a "Ready" step is a claim — open the result and re-check before telling the person it matches. A kept check round (`progress.checked`) means nothing it looked at changed, not that you looked again.
- **Don't run `setup --yes` (or `setup --client …`) over an entry that already lists every tool**: `setup` writes the plain `mcp` command and silently drops an existing `--all-tools`, leaving the core toolset. Read the client's config first; `setup --dry-run` is safe and changes nothing (`crates/setup/src/plan.rs` `default_command`; `crates/setup/src/skill.md`).
- **What not to attempt:** bypassing DRM/logins/anti-tamper (refused by design), promising Codex/Copilot/Grok/Kimi builds, editing `craft.json`/`.cany` by hand while a run is active, quoting the README's 320-tool number, assuming Ghidra is present (check `doctor`), serving MCP to a shared host without `--restricted`, loosening approvals, raising an asset budget or turning generated assets on from an agent.

## Verification protocol

1. **Round-trip on a throwaway target first**: rebuild a tiny known website with `--rounds 1`, then read `craft.json`, `checks/round-1/` and `app/` before real work.
2. **Cite evidence ids** for every claim about the original; absence is not proof.
3. **Version your project folders** (copy the whole folder; every file carries a version and a newer file refuses saves).
4. **One project per run**: never edit a project folder while a rebuild is active; `--resume` exists for continuation.
5. **Check the kept round before trusting a pass**: `inbox/build-progress.json` `checked` only says the last fully passing round's inputs are unchanged; a failure is never kept, so "Try again" must look again (`crates/ai/src/rebuild/kept_check.rs`).
6. **Update between projects**: this skill is pinned to v0.7.0; re-run `doctor` after updates, and re-measure counts rather than trusting old prose.

## Sources & evidence

- Repo: https://github.com/storytold/craft-anything — inspected at tag **v0.7.0**, commit `147ae6fec8af767c5e90dc190794c2610431d52e` ("Merge tested main for v0.7.0", 2026-12-08), inspection date **2026-12-10**; the previous tag v0.6.1 (`48a9c5a60ff83ff620f98661339be6281a7debc6`) was diffed against it for the delta. Apache-2.0 and MIT (`LICENSE-APACHE`/`LICENSE-MIT`).
- Installed `/Applications/Craft Anything.app`: `CFBundleShortVersionString` 0.7.0, `CFBundleIdentifier` `ai.storyteller.craft-anything`; the bundled `craft-anything-cli --version` prints `craft-anything-cli 0.7.0`. The GUI was never launched and the app binary was not executed.
- Read: `README.md`, `AGENTS.md`, `Cargo.toml`, `docs/{tools,tool-status,STATUS,ROADMAP,file-formats,claude-code,codex,grok,copilot,opencode,localization}.md`, `docs/changes/README.md`, `docs/schemas/{craft,build-progress}.schema.json`, `apps/craft-anything-cli/src/{main,rebuild_cmd,ai_cmd}.rs`, `crates/engine/src/{tool_list,clean_room,workspace,settings,project,pins,feed,tool,lib,mechanics,questions}.rs`, `crates/engine/src/workspace/progress.rs`, `crates/engine/src/toolchains.toml`, `crates/engine/src/tools/{project_tools,interaction_tools,text_tools,deep,standin_tools,site_sign_in,asset_tools,evidence_groups,program_facts_tools,web_tools}.rs`, `crates/mcp/src/{lib,prompts}.rs`, `crates/ai/src/{context,pace,config,failure}.rs`, `crates/ai/src/rebuild/{kept_check,study}.rs`, `crates/ai/src/rebuild/kinds/{website,a11y_floor}.rs`, `crates/ai/src/cli_agents/{adapters,grants,mod}.rs` and its adapter modules, `crates/analysis/src/standin.rs`, `crates/setup/src/{plan,clients}.rs`, `crates/setup/src/skill.md`, `crates/ui-egui/src/i18n.rs`.
- Counts recomputed from source at v0.7.0: **313 engine tools in 17 toolsets** (`docs/tools.md` generated list; `MIN_TOOLS = 271`), **334 `commands` entries** (313 + 21 AI/setup extras), **334 MCP tools in Deep `--all-tools`** and **117 in Clean room** (live `tools/list` against the installed bundle; 117 = `clean_room::TOOLS`), **6 MCP prompts** (live `prompts/list`), **12 named CLI subcommands** (11 shown + hidden `builder-notes`) + external pass-through, **15 versioned-file rows**, **17 UI languages**, **8 toolchains**, **14 built-in coding-agent adapters** (11 adapter modules; 16 known agent CLIs), **7 approval kinds**, **13 crates + 3 apps**; version constants from code: manifest 7, settings 3, `.cany` 1, transcript 2, build-progress 2, pin 3, feed 6, usage 2, standin 2 (⚠️ `docs/file-formats.md`'s settings row still shows 2 — stale repo doc).
- Evidence table: `evidence.md` next to this file.
