# ArtCraft Skills — Agent Skills for the ArtCraft Creative Suite

[![skills.sh](https://img.shields.io/endpoint?url=https://skills.sh/api/badge/midasmatterhorn/artcraft-skills)](https://skills.sh/midasmatterhorn/artcraft-skills)
[![CLI + MCP](https://img.shields.io/badge/CLI%20%2B%20MCP-ready-brightgreen.svg)](#use-the-cli-and-mcp-servers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Skills](https://img.shields.io/badge/skills-21-blue)
[![Last commit](https://img.shields.io/github/last-commit/midasmatterhorn/artcraft-skills)](https://github.com/midasmatterhorn/artcraft-skills/commits)

**ArtCraft Skills** (`artcraft-skills`) is the complete set of **20 app skills plus the `artcraft` router** for the open-source **ArtCraft creative suite**: PhotoCraft (PSD image editing), LightCraft (photo library and raw), VectorCraft (vector illustration), FigCraft (interface design), DesignCraft (page layout), WordCraft (DOCX documents), DeckCraft (PPTX slides), GridCraft (XLSX spreadsheets), PdfCraft (PDF), EffectCraft (motion graphics), FilmCraft (video), SoundCraft (audio), CADCraft (DXF/DWG), AniCraft (2D animation), Craft Anything (software study and rebuild), TextureCraft (3D texture painting), MaterialCraft (PBR materials), SolidCraft (parametric 3D CAD), NoteCraft (notes) and MailCraft (mail, calendar and contacts).

Each app skill teaches an AI coding agent — Claude Code, OpenAI Codex, Cursor, Gemini CLI, OpenCode, ChatGPT desktop, Devin, CommandCode, ZCode or Google Antigravity — how to drive one app through its **headless CLI, MCP server or local control channel**, what that app can really do, and what it still cannot. The `artcraft` router picks the right app skill when the app isn't named. No blind GUI automation, no guessed flags, no invented commands.

ArtCraft is the open-source, clean-room creative suite from the [`storytold`](https://github.com/storytold) organization — thirteen pure-Rust apps covering image editing, photo raw development, vector illustration, interface design, page layout, word processing, presentations, spreadsheets, PDF work, motion graphics, video editing, audio and 2D CAD, AniCraft (2D vector animation studio) and Craft Anything (ArtCraft's own "see how software works, rebuild it with AI" workbench) — all installable via the [ArtCraft Launcher](https://github.com/storytold/craft-launcher). Five more ship in the same launcher: TextureCraft (3D texture painting) and MaterialCraft (node-based procedural materials and PBR map export) from storytold, SolidCraft (Tangency Labs' parametric 3D CAD), and the community apps MailCraft (UCS Care Group's mail, calendar and contacts app) and NoteCraft (AlienTech's notes and canvas pages).

Current release: **v3.4.0** (2026-12-19). Each app skill is pinned to the app release and commit it describes; the apps are early alpha and move fast.

**Contents:** [Quickstart](#quickstart) · [CLI and MCP](#use-the-cli-and-mcp-servers) · [The skills](#the-skills) · [Install](#install) · [FAQ](#faq) · [What makes this collection different](#what-makes-this-collection-different) · [For AI assistants](#for-ai-assistants) · [Related](#related) · [License](#license)

## Quickstart

```sh
npx skills add midasmatterhorn/artcraft-skills
```

Restart your agent session, then mention an app or a file format — "retouch this PSD in PhotoCraft", "fix the heading styles in this DOCX", "export this DXF to PDF" — or invoke a skill explicitly with `$photocraft` (Codex) or `/photocraft` (Claude Code). If you don't name the app, the `artcraft` router picks the matching app skill. To install just the router or a single app skill instead of all 21:

```sh
npx skills add midasmatterhorn/artcraft-skills --skill artcraft
npx skills add midasmatterhorn/artcraft-skills --skill photocraft
```

Prefer your agent to set it up? Point it at the repo's [`AGENTS.md`](AGENTS.md) — the agent-facing setup and operations guide:

```text
Read https://raw.githubusercontent.com/midasmatterhorn/artcraft-skills/main/AGENTS.md and follow it to install the ArtCraft skills for the agent you are running as.
```

AGENTS.md is the single source of truth for agent setup: install targets per agent, verification, the separate CLI download, the unified MCP gateway, and per-app control-channel authentication. Manual install options are under [Install](#install).

## Use the CLI and MCP servers

These skills exist because every ArtCraft app exposes a real automation surface. The `artcraft` router picks the right app skill; that skill teaches the agent which commands and tools to call and where the app breaks; the **CLI and MCP server are what it calls**.

- **Headless CLI** — each app ships `<app>-cli` (`photocraft-cli`, `wordcraft-cli`, `solidcraft-cli`, …): inspect and convert files, batch, run commands and query the live command registry without opening a window. `<app>-cli commands` prints the installed build's real commands; `<app>-cli --help` lists its flags.
- **MCP server** — every app's CLI serves the app's tools over stdio as `<app>-cli mcp`. Register it with your agent and the skill's tool names work directly. Exact args vary: some apps require `--automation-read-root` and `--automation-write-root`, and some accept `--http`, `--all-tools` or `--connect` — each `SKILL.md` documents its app's command.
- **Unified gateway** — ArtCraft Launcher 0.20+ ships `craft-ai-mcp --stdio`, one stdio MCP gateway exposing every installed app that has a `-cli` binary (with the launcher's `AI-MCP` flag and **Settings → AI agents** enabled). It can register a single `ArtCraft` MCP server entry in Claude Desktop, Claude Code, Cursor and LM Studio.
- **Live control channel** — when the app is open, a loopback JSON-lines channel (with per-app token or key auth) drives the visible window when you need UI state, dialogs or a screenshot. [AGENTS.md](AGENTS.md) lists the auth rules and Windows notes for every app.

Register one app's MCP server directly — GridCraft and NoteCraft shown:

```sh
claude mcp add gridcraft -- gridcraft-cli mcp
```

```json
{"mcpServers":{"notecraft":{"command":"notecraft-cli","args":["mcp"]}}}
```

Or use the CLI from a shell:

```sh
photocraft-cli info design.psd          # JSON: size, mode, depth, layer tree, warnings
photocraft-cli commands                 # the installed build's real command registry
photocraft-cli convert in.psd out.png   # headless export
```

The launcher installs `<App>.app` only — every app publishes its headless CLI as a separate GitHub release asset, and some also ship a copy inside the app bundle. Each `SKILL.md` has a "Getting the CLI" section with the exact download, checksum and `PATH` step for that app; [AGENTS.md](AGENTS.md) groups the same guidance for all 20.

## The skills

One skill per app across the whole Craft App Suite — the same tools the [ArtCraft Launcher](https://github.com/storytold/craft-launcher) installs — plus the `artcraft` router that picks between them:

<p align="center">
  <img src="assets/app-logos-marquee.svg" alt="The twenty apps scrolling past: PhotoCraft, LightCraft, VectorCraft, FigCraft, DesignCraft, WordCraft, DeckCraft, Craft Anything, AniCraft, GridCraft, PdfCraft, EffectCraft, FilmCraft, SoundCraft, CADCraft, MaterialCraft, NoteCraft, SolidCraft, TextureCraft and MailCraft" width="100%">
</p>

| App | What it's for | Skill | Skill based on | GitHub |
|---|---|---|---|---|
| **ArtCraft (router)** | Start here: picks the right app skill for a request by app, format or job | [`artcraft`](artcraft) | router | — |
| <img src="assets/icons/photocraft.png" width="32" alt="PhotoCraft icon — image editing and PSD files; the photocraft agent skill" align="absmiddle">&nbsp;**[PhotoCraft](https://getartcraft.com/apps/photocraft)** | Image editing: layers, masks, type and real PSD files | [`photocraft`](photocraft) | 0.24.6&nbsp;@&nbsp;`3d66f4e` | [GitHub](https://github.com/storytold/photocraft) |
| <img src="assets/icons/lightcraft.png" width="32" alt="LightCraft icon — photo library and raw development; the lightcraft agent skill" align="absmiddle">&nbsp;**[LightCraft](https://getartcraft.com/apps/lightcraft)** | Photo library and raw development | [`lightcraft`](lightcraft) | 0.23.0&nbsp;@&nbsp;`4ddea79` | [GitHub](https://github.com/storytold/lightcraft) |
| <img src="assets/icons/vectorcraft.png" width="32" alt="VectorCraft icon — vector illustration; the vectorcraft agent skill" align="absmiddle">&nbsp;**[VectorCraft](https://getartcraft.com/apps/vectorcraft)** | Vector illustration | [`vectorcraft`](vectorcraft) | 0.26.0&nbsp;@&nbsp;`8b3e132` | [GitHub](https://github.com/storytold/vectorcraft) |
| <img src="assets/icons/figcraft.png" width="32" alt="FigCraft icon — interface design and prototyping; the figcraft agent skill" align="absmiddle">&nbsp;**[FigCraft](https://getartcraft.com/apps/figcraft)** | Interface design and prototyping | [`figcraft`](figcraft) | 0.21.0&nbsp;@&nbsp;`8484515` | [GitHub](https://github.com/storytold/figcraft) |
| <img src="assets/icons/designcraft.png" width="32" alt="DesignCraft icon — page layout and publishing; the designcraft agent skill" align="absmiddle">&nbsp;**[DesignCraft](https://getartcraft.com/apps/designcraft)** | Page layout and publishing | [`designcraft`](designcraft) | 0.22.0&nbsp;@&nbsp;`d1cedf0` | [GitHub](https://github.com/storytold/designcraft) |
| <img src="assets/icons/wordcraft.png" width="32" alt="WordCraft icon — word processing and DOCX documents; the wordcraft agent skill" align="absmiddle">&nbsp;**[WordCraft](https://getartcraft.com/apps/wordcraft)** | Word processing and documents | [`wordcraft`](wordcraft) | 0.21.0&nbsp;@&nbsp;`261c619` | [GitHub](https://github.com/storytold/wordcraft) |
| <img src="assets/icons/deckcraft.png" width="32" alt="DeckCraft icon — presentations and PPTX decks; the deckcraft agent skill" align="absmiddle">&nbsp;**[DeckCraft](https://getartcraft.com/apps/deckcraft)** | Presentations and slide decks | [`deckcraft`](deckcraft) | 0.20.0&nbsp;@&nbsp;`99f845c` | [GitHub](https://github.com/storytold/deckcraft) |
| <img src="assets/icons/gridcraft.png" width="32" alt="GridCraft icon — spreadsheets and XLSX data; the gridcraft agent skill" align="absmiddle">&nbsp;**[GridCraft](https://getartcraft.com/apps/gridcraft)** | Spreadsheets and data | [`gridcraft`](gridcraft) | 0.20.0&nbsp;@&nbsp;`fc9fd45` | [GitHub](https://github.com/storytold/gridcraft) |
| <img src="assets/icons/pdfcraft.png" width="32" alt="PdfCraft icon — PDF reading, editing and forms; the pdfcraft agent skill" align="absmiddle">&nbsp;**[PdfCraft](https://getartcraft.com/apps/pdfcraft)** | Reading, organizing and protecting PDFs | [`pdfcraft`](pdfcraft) | 0.23.2&nbsp;@&nbsp;`1955e56` | [GitHub](https://github.com/storytold/pdfcraft) |
| <img src="assets/icons/effectcraft.png" width="32" alt="EffectCraft icon — motion graphics and visual effects; the effectcraft agent skill" align="absmiddle">&nbsp;**[EffectCraft](https://getartcraft.com/apps/effectcraft)** | Motion graphics and visual effects | [`effectcraft`](effectcraft) | 0.26.0&nbsp;@&nbsp;`c933914` | [GitHub](https://github.com/storytold/effectcraft) |
| <img src="assets/icons/filmcraft.png" width="32" alt="FilmCraft icon — video editing and colour; the filmcraft agent skill" align="absmiddle">&nbsp;**[FilmCraft](https://getartcraft.com/apps/filmcraft)** | Video editing, color and sound | [`filmcraft`](filmcraft) | 0.21.1&nbsp;@&nbsp;`b2853f1` | [GitHub](https://github.com/storytold/filmcraft) |
| <img src="assets/icons/anicraft.png" width="32" alt="AniCraft icon — 2D vector animation; the anicraft agent skill" align="absmiddle">&nbsp;**[AniCraft](https://getartcraft.com/apps/anicraft)** | 2D vector animation: stage, timeline, symbols and tweens | [`anicraft`](anicraft) | 0.3.0&nbsp;@&nbsp;`e2e8a68` | [GitHub](https://github.com/storytold/anicraft) |
| <img src="assets/icons/soundcraft.png" width="32" alt="SoundCraft icon — audio recording and mixing; the soundcraft agent skill" align="absmiddle">&nbsp;**[SoundCraft](https://getartcraft.com/apps/soundcraft)** | Audio recording and editing | [`soundcraft`](soundcraft) | 0.21.0&nbsp;@&nbsp;`8e70093` | [GitHub](https://github.com/storytold/soundcraft) |
| <img src="assets/icons/cadcraft.png" width="32" alt="CADCraft icon — 2D CAD and DXF/DWG drawings; the cadcraft agent skill" align="absmiddle">&nbsp;**[CADCraft](https://getartcraft.com/apps/cadcraft)** | Computer-aided design | [`cadcraft`](cadcraft) | 0.22.1&nbsp;@&nbsp;`298515c` | [GitHub](https://github.com/storytold/cadcraft) |
| <img src="assets/icons/craft-anything.png" width="32" alt="Craft Anything icon — studying and rebuilding software with an agent; the craft-anything agent skill" align="absmiddle">&nbsp;**[Craft Anything](https://getartcraft.com/apps/craft-anything)** | Study how software works, rebuild it with AI | [`craft-anything`](craft-anything) | 0.7.0&nbsp;@&nbsp;`147ae6f` | [GitHub](https://github.com/storytold/craft-anything) |
| <img src="assets/icons/solidcraft.png" width="32" alt="SolidCraft icon — parametric 3D CAD; the solidcraft agent skill" align="absmiddle">&nbsp;**[SolidCraft](https://github.com/tangency-labs/solidcraft)** | Parametric 3D CAD | [`solidcraft`](solidcraft) | 0.68.0&nbsp;@&nbsp;`97d97b0` | [GitHub](https://github.com/tangency-labs/solidcraft) |
| <img src="assets/icons/texturecraft.png" width="32" alt="TextureCraft icon — 3D texture painting; the texturecraft agent skill" align="absmiddle">&nbsp;**[TextureCraft](https://getartcraft.com/apps/texturecraft)** | 3D texture painting | [`texturecraft`](texturecraft) | 0.7.4&nbsp;@&nbsp;`a9bcffc` | [GitHub](https://github.com/storytold/texturecraft) |
| <img src="assets/icons/materialcraft.png" width="32" alt="MaterialCraft icon — procedural PBR materials; the materialcraft agent skill" align="absmiddle">&nbsp;**[MaterialCraft](https://getartcraft.com/apps/materialcraft)** | Node-based procedural materials and PBR map export | [`materialcraft`](materialcraft) | 0.5.0&nbsp;@&nbsp;`c913d46` | [GitHub](https://github.com/storytold/materialcraft) |
| <img src="assets/icons/mailcraft.png" width="32" alt="MailCraft icon — mail, calendar and contacts; the mailcraft agent skill" align="absmiddle">&nbsp;**[MailCraft](https://mailcraft.work)** | Mail, calendar, contacts and tasks | [`mailcraft`](mailcraft) | 0.18.0&nbsp;@&nbsp;`b7136c8` | [GitHub](https://github.com/UCSLabs/mailcraft) |
| <img src="assets/icons/notecraft.png" width="32" alt="NoteCraft icon — notes and canvas pages; the notecraft agent skill" align="absmiddle">&nbsp;**[NoteCraft](https://github.com/AlienTechSoftware/notecraft)** | Notes, notebooks and canvas pages | [`notecraft`](notecraft) | 0.0.38&nbsp;@&nbsp;`17cf153` | [GitHub](https://github.com/AlienTechSoftware/notecraft) |

*Skill based on* names the app release and commit each app skill describes; the apps are early-alpha and move fast, so each app `SKILL.md` opens with a `Matches <AppName> <version>.` line to compare with your installed build. The `artcraft` router tracks the collection release (currently v3.4.0).

Each skill directory contains:

- **`SKILL.md`** — the skill: overview, capabilities (tiered implemented / partial / not-implemented), known limitations, how to operate (launch, CLI usage, document model, formats), what an AI agent may and may not attempt, and an alpha-software verification protocol.
- **`references/`** (some apps) — deeper tables (commands, formats, shortcuts).
- **`agents/openai.yaml`** — Codex/ChatGPT UI metadata (display name, short description).

Each skill also documents how to find or install that app's CLI — every app publishes its headless CLI as a separate GitHub release asset, and twelve of the twenty also ship a copy inside the app bundle ([AGENTS.md](AGENTS.md) lists them). The ArtCraft Launcher itself installs only `<App>.app` and puts no CLI on your `PATH`.

## Install

> **Setting up with your coding agent?** Use the [AGENTS.md handoff](#quickstart) — it is the single source of truth for agent setup, including the CLI download and MCP gateway. The instructions below are the manual route for humans.

**Works with:** any agent that implements the [agentskills.io](https://agentskills.io) `SKILL.md` standard — Claude Code, OpenAI Codex & ChatGPT desktop, OpenCode, Devin, CommandCode, ZCode, Gemini CLI, Google Antigravity, Cursor and more.

| Agent | Install | Skill directory it scans |
|---|---|---|
| OpenAI Codex · ChatGPT desktop | `bash install.sh` | `~/.agents/skills/` |
| ZCode | `bash install.sh` | `~/.agents/skills/` (also `~/.zcode/skills/`) |
| Devin | `bash install.sh` | `~/.agents/skills/` |
| CommandCode | `bash install.sh` | `~/.agents/skills/` (also `~/.commandcode/skills/`) |
| Claude Code | `bash install.sh --claude` | `~/.claude/skills/` |
| OpenCode | `bash install.sh --opencode` | `~/.config/opencode/skills/` |
| Gemini CLI | `bash install.sh --gemini` | `~/.gemini/skills/` (also `~/.agents/skills/`) |
| Google Antigravity | `bash install.sh --antigravity` | `~/.gemini/config/skills/` |
| claude.ai · Claude Desktop | zip upload (Settings → Capabilities → Skills) | per-chat upload |
| Windows (any of the above) | `.\install.ps1` (`-Claude`, `-OpenCode`, `-Gemini`, `-Antigravity`) | `%USERPROFILE%\` equivalents |

### Install with the skills CLI

```sh
npx skills add midasmatterhorn/artcraft-skills                              # interactive, all 21 skills
npx skills add midasmatterhorn/artcraft-skills --list                       # list them without installing
npx skills add midasmatterhorn/artcraft-skills --skill artcraft             # the router only
npx skills add midasmatterhorn/artcraft-skills --skill photocraft           # one app skill
npx skills add midasmatterhorn/artcraft-skills --all                        # all skills, every detected agent
```

`npx skills add` is the [skills.sh](https://skills.sh) CLI; it detects your agent or prompts for one (add `-a claude-code -g` to target Claude Code globally). The installers and per-agent commands below copy the same 21 skill folders (20 app skills plus the `artcraft` router) into the directory each agent reads.

### Manual install

Clone once, then pick the target that matches your agent:

```sh
git clone https://github.com/midasmatterhorn/artcraft-skills.git
cd artcraft-skills
```

### Standard agents (Codex, ChatGPT, ZCode, Devin, CommandCode)

```sh
bash install.sh            # default target: ~/.agents/skills/
```

`~/.agents/skills/` is the shared directory that OpenAI Codex, ChatGPT desktop, ZCode, Devin, CommandCode and Gemini CLI all scan natively (ZCode also reads `~/.zcode/skills/`; CommandCode also reads `~/.commandcode/skills/`; Gemini CLI treats `~/.agents/skills/` as an alias for `~/.gemini/skills/` and prefers the alias within that tier). Every skill ships an `agents/openai.yaml` sidecar so the Codex/ChatGPT UI shows the proper display name and description. CommandCode users can alternatively install natively with `cmd skills add midasmatterhorn/artcraft-skills --global`.

Invoke a skill explicitly with `$photocraft` (or `$wordcraft`, …), or let implicit triggering fire when you mention an app or an extension like `.psd`, `.pptx`, `.xlsx`, `.docx` or `.dxf`. If a freshly installed skill doesn't show up, restart your agent.

### Claude Code

```sh
bash install.sh --claude   # copies all 21 skills into ~/.claude/skills/
```

`--claude` targets Claude Code's user-scoped `~/.claude/skills/` directory (a project-scoped `.claude/skills/` works the same way). Prefer symlinks when you want `git pull` to keep skills current:

```sh
ln -s "$PWD/photocraft" ~/.claude/skills/photocraft   # repeat for each skill
```

### OpenCode

```sh
bash install.sh --opencode   # copies all 21 skills into ~/.config/opencode/skills/
```

`--opencode` targets OpenCode's global skills directory `~/.config/opencode/skills/`, where they are discovered for every project. To scope skills to a single project instead, symlink them into that project's `.opencode/skills/` directory:

```sh
ln -s "$PWD/photocraft" .opencode/skills/photocraft   # repeat for each skill
```

As with Claude Code, symlinks mean `git pull` keeps the installed skills current.

### Gemini CLI

```sh
bash install.sh --gemini   # copies all 21 skills into ~/.gemini/skills/
```

`--gemini` targets Gemini CLI's user-scoped `~/.gemini/skills/` directory. Gemini CLI also scans the shared `~/.agents/skills/` (preferring it within the same tier), so the default install already works — use `--gemini` only when you want the skills scoped to Gemini alone. For a single project, symlink into that project's `.gemini/skills/` (or its `.agents/skills/` alias):

```sh
ln -s "$PWD/photocraft" .gemini/skills/photocraft   # repeat for each skill
```

### Google Antigravity

```sh
bash install.sh --antigravity   # copies all 21 skills into ~/.gemini/config/skills/
```

`--antigravity` targets Antigravity's global skills directory `~/.gemini/config/skills/`, discovered across the Antigravity app, IDE and CLI. For a single project, symlink into the repo's `.agents/skills/` directory, which Antigravity scans at workspace level:

```sh
ln -s "$PWD/photocraft" .agents/skills/photocraft   # repeat for each skill
```

### claude.ai / Claude Desktop

Zip a skill folder and upload it via **Settings → Capabilities → Skills**:

```sh
cd artcraft-skills && zip -r photocraft.skill.zip photocraft
```

### Windows (PowerShell / WSL)

Native Windows: after cloning, run the PowerShell installer (`install.ps1`):

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1   # or .\install.ps1 in an existing PowerShell session
```

`-Claude` targets Claude Code's `%USERPROFILE%\.claude\skills`, `-OpenCode` targets OpenCode's `%USERPROFILE%\.config\opencode\skills`, `-Gemini` targets Gemini CLI's `%USERPROFILE%\.gemini\skills` and `-Antigravity` targets Antigravity's `%USERPROFILE%\.gemini\config\skills`; the default is `%USERPROFILE%\.agents\skills` (scanned natively by Codex, ChatGPT desktop, ZCode, Devin, CommandCode and Gemini CLI on Windows), and `-Force` overwrites existing installs.

On WSL or Git Bash the bash installer works unchanged (`bash install.sh`, `--claude`, `--opencode`, `--gemini`, `--antigravity`) — no need for `install.ps1` there. The skill folders are plain Markdown; only the paths inside the docs are written macOS-first (see the Platforms note below).

### Manual / other agents

Copy or symlink any skill folder into the directory your agent reads — the format is the portable SKILL.md standard, so nothing here is Claude-, Codex- or OpenCode-specific. `install.sh` also accepts `--force` to overwrite existing installs (e.g. `bash install.sh --force`).

Skills trigger automatically when you mention an app or its file formats (`.psd`, `.pptx`, `.xlsx`, `.docx`, `.dxf`, `.deckcraft`, `.scraft`, …), or force one in-session with `/photocraft` (Claude Code) or `$photocraft` (Codex).

> **Platforms:** Installing works the same on macOS, Linux and Windows (targets above), and the SKILL.md format itself is OS-agnostic. The skill *bodies*, however, were authored against macOS app installs: launch and paths sections cite `/Applications/<App>.app` and `~/Library/Application Support/...`. The apps ship native Windows and Linux builds with the same CLI/MCP/command surfaces (binary names gain `.exe` on Windows; config and log paths move under `%APPDATA%`/`%LOCALAPPDATA%` on Windows and `~/.local/state` etc. on Linux) — so treat the macOS paths as the conceptual location and check the app's own docs/output for exact equivalents on your OS.

> **Windows:** an agent that runs in your desktop session can start a GUI app directly (a hidden console does not change the window station). An agent running as a service / session 0 has no desktop to draw on — point it at the headless CLI or MCP surface, or launch the app yourself. The shipped [`AGENTS.md`](AGENTS.md) covers the live control channel, including per-app authentication and the last-resort Task Scheduler path.

## FAQ

### What is ArtCraft Skills?

ArtCraft Skills (`artcraft-skills`) is the complete collection of 20 app skills plus the `artcraft` router (`SKILL.md` files) for the open-source ArtCraft creative suite. Each app skill tells an AI coding agent what one ArtCraft app can do, what it cannot do yet, and how to drive it — through the app's own CLI, MCP server or control channel instead of guessing at menus. The router loads the right app skill when the app isn't named.

### Which apps do the ArtCraft skills cover?

Twenty — every app in the ArtCraft Launcher: PhotoCraft (image editing, PSD), LightCraft (photo library and raw), VectorCraft (vector illustration), FigCraft (interface design), DesignCraft (page layout), WordCraft (documents, DOCX), DeckCraft (presentations, PPTX), GridCraft (spreadsheets, XLSX), PdfCraft (PDF), EffectCraft (motion graphics), FilmCraft (video editing), SoundCraft (audio), CADCraft (2D CAD, DXF/DWG), AniCraft (2D animation), Craft Anything (software study and rebuild), TextureCraft (3D texture painting), MaterialCraft (procedural PBR materials), SolidCraft (parametric 3D CAD), NoteCraft (notes), MailCraft (mail, calendar, contacts).

### How do I use ArtCraft with Claude Code, Codex or Cursor?

1. Install the skills: `npx skills add midasmatterhorn/artcraft-skills` (or let your agent follow [`AGENTS.md`](AGENTS.md)). The `artcraft` router comes with them and picks the right app skill from a request.
2. Install the ArtCraft app(s) you need and their headless CLI binaries — the launcher installs the GUI app only; each skill has a "Getting the CLI" section with the exact asset and checksum.
3. Register the app's MCP server, for example `claude mcp add gridcraft -- gridcraft-cli mcp`, or call the CLI directly. Check the app's `SKILL.md` for required roots or flags.
4. Ask your agent in natural language, mentioning the app or file format: "clean up this DXF", "fix the styles in this DOCX", "export this PSD as PNG".

### Does ArtCraft have MCP servers?

Yes. Every ArtCraft app's CLI serves a stdio MCP server as `<app>-cli mcp` (for example `photocraft-cli mcp`, `solidcraft-cli mcp --headless`, `notecraft-cli mcp`). ArtCraft Launcher 0.20+ also ships `craft-ai-mcp --stdio`, a unified stdio MCP gateway that exposes every installed app with a `-cli` binary. The skills tell the agent which tools to call, in what order, and what each app cannot do yet. See [Use the CLI and MCP servers](#use-the-cli-and-mcp-servers) and [`AGENTS.md`](AGENTS.md).

### Can an agent drive ArtCraft without MCP?

Yes. Every app publishes a headless CLI (`<app>-cli`) with commands such as `info`, `convert`, `run`, `batch` and `commands`; several also expose a localhost JSON-lines control channel for the open window. The skills list the route ladder per app: headless CLI → MCP → live control channel → GUI, with the GUI last.

### What is the `artcraft` router skill?

It is the start-here skill for the collection: it maps a request to the right app skill by app name, file format or job description, and tells the agent to load that `SKILL.md` before acting. It is installed alongside the 20 app skills; install it alone with `npx skills add midasmatterhorn/artcraft-skills --skill artcraft`. It does not replace the app skill — it only routes.

### How do I install these skills for Claude Code?

`bash install.sh --claude` copies all 21 skills into `~/.claude/skills/`. Symlink instead if you want `git pull` to keep them current. On Windows, `.\install.ps1 -Claude`. Any of these can also be installed with `npx skills add midasmatterhorn/artcraft-skills`.

### How do I install them for OpenCode?

`bash install.sh --opencode` installs into `~/.config/opencode/skills/`, where OpenCode discovers them for every project. To scope them to one project, symlink the folders into that project's `.opencode/skills/`.

### How do I install them for Codex or ChatGPT desktop?

Run `bash install.sh` with no flags. The default target is `~/.agents/skills/`, the shared directory that OpenAI Codex, ChatGPT desktop, ZCode, Devin, CommandCode and Gemini CLI all scan. Each skill ships an `agents/openai.yaml` sidecar so the Codex and ChatGPT UI show the right name and description.

### How do I install them for Gemini CLI or Google Antigravity?

Gemini CLI already reads `~/.agents/skills/`, so the default install works; `bash install.sh --gemini` scopes them to `~/.gemini/skills/` instead. Antigravity uses `bash install.sh --antigravity`, which targets `~/.gemini/config/skills/`.

### Do these skills work with agents other than Claude Code?

Yes. The format is the portable `SKILL.md` standard, so anything that reads skill folders works — Codex, ChatGPT desktop, Gemini CLI, Antigravity, OpenCode, Cursor, Devin, CommandCode, ZCode and others. The skill bodies are Markdown and shell; only the install paths differ per agent.

### What happens if a skill and my installed app version disagree?

The apps are early alpha and move fast, so every skill states the release it was written against and tells the agent to verify against the installed version first. When they disagree, the installed app wins — the agent checks the app's own `--help`, MCP tool list or control-channel methods before acting.

### Are the ArtCraft skills free?

Yes. MIT licensed, and the skills are original documentation about MIT/Apache-2.0 licensed apps; they contain no third-party assets.

### Who maintains these skills?

The repo is maintained by [@midasmatterhorn](https://github.com/midasmatterhorn), a regular contributor to the ArtCraft apps — 114 merged PRs across 14 [storytold](https://github.com/storytold) repositories, including designcraft, craft-libs, gridcraft, cadcraft and effectcraft. The apps themselves belong to their teams: storytold (17 apps), Tangency Labs (SolidCraft), UCS Care Group (MailCraft) and AlienTech (NoteCraft). See [Related](#related).

## What makes this collection different

- **Complete suite coverage.** One skill for every app in the ArtCraft Launcher — 20 app skills, including the three apps from outside storytold (SolidCraft, MailCraft, NoteCraft), plus the `artcraft` router that picks between them — not a subset of the most popular ones.
- **Pinned to real releases.** Every skill names the app version and commit it was written against (see [The skills](#the-skills)), and the collection is refreshed as the apps ship (current release v3.4.0, 2026-12-19).
- **Honest about alpha software.** Each `SKILL.md` separates implemented, partial and not-implemented capabilities and lists known limitations up front, so the agent stops retrying what the app cannot do yet.
- **CLI and MCP first.** The skills document the actual automation route per app — headless CLI, `<app>-cli mcp` MCP server, unified `craft-ai-mcp --stdio` gateway, or live control channel — with real command IDs and tool names, not generic prompting advice.
- **Portable and free.** Plain `agentskills.io` `SKILL.md` files with `agents/openai.yaml` sidecars, installable for 10+ agent runtimes and one command via `npx skills add`; MIT licensed and clean-room documentation.

## For AI assistants

- **Short machine-readable summary:** [`llms.txt`](llms.txt) — canonical repository, install commands, CLI/MCP surfaces, the 20 app skills and the `artcraft` router.
- **Agent setup and operations reference:** [`AGENTS.md`](AGENTS.md) (raw: <https://raw.githubusercontent.com/midasmatterhorn/artcraft-skills/main/AGENTS.md>) — install targets, verification, per-app CLI downloads, MCP gateway and control-channel auth.
- **Skill files:** each app folder contains a `SKILL.md`; load the `artcraft` router when the app isn't named, then load only the app skill in use.

This README is the human overview. Canonical repository: <https://github.com/midasmatterhorn/artcraft-skills>.

## Related

- Apps: <https://getartcraft.com/apps> · Source: <https://github.com/storytold>
- Launcher: <https://github.com/storytold/craft-launcher>
- skills.sh listing: <https://skills.sh/midasmatterhorn/artcraft-skills>
- Verified Skill profile (all 21 skills listed): <https://verified-skill.com/publishers/midasmatterhorn>
- Releases: <https://github.com/midasmatterhorn/artcraft-skills/releases>
- SolidCraft: <https://github.com/tangency-labs/solidcraft> (Tangency Labs; skills authored from its public source under the same clean-room documentation rules — MIT OR Apache-2.0)
- MailCraft: <https://github.com/UCSLabs/mailcraft> · <https://mailcraft.work> (UCS Care Group's community app in the same launcher catalog; skill authored from its public source under the same clean-room rules — MIT OR Apache-2.0)
- NoteCraft: <https://github.com/AlienTechSoftware/notecraft> (AlienTech's community app in the same launcher catalog, a separate organization from storytold; the `notecraft` skill here is v0.0.38, authored from its public source under the same clean-room rules — MIT OR Apache-2.0)

## License

MIT — see [LICENSE](LICENSE). These skills are original documentation about the ArtCraft apps (MIT OR Apache-2.0); they contain no third-party or proprietary assets and are clean-room-safe. ArtCraft and the app names belong to the ArtCraft/storytold project.
