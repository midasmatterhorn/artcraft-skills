# artcraft-skills — ArtCraft Agent Skills

**artcraft-skills is a collection of 20 agent skills (`SKILL.md` files) for the [ArtCraft](https://getartcraft.com) creative suite.** Each skill teaches an AI coding agent to drive one app through its own automation surface — MCP server, headless CLI, or local control channel — and to say plainly what that app can and cannot do yet. Install them into Claude Code, OpenAI Codex, Gemini CLI, Google Antigravity, OpenCode, or any agent that reads the `SKILL.md` standard.

```sh
npx skills add midasmatterhorn/artcraft-skills    # or: git clone … && bash install.sh --claude
```

**Apps covered (20):** PhotoCraft, LightCraft, VectorCraft, FigCraft, DesignCraft, WordCraft, DeckCraft, GridCraft, PdfCraft, EffectCraft, FilmCraft, SoundCraft, CADCraft, AniCraft, Craft Anything, TextureCraft, MaterialCraft, SolidCraft, NoteCraft, MailCraft.

**Works with Claude Code, Codex, Gemini CLI, Antigravity, OpenCode, ChatGPT desktop, Devin, CommandCode and ZCode.**

<p align="center">
  <img src="assets/app-logos-marquee.svg" alt="The twenty apps scrolling past: PhotoCraft, LightCraft, VectorCraft, FigCraft, DesignCraft, WordCraft, DeckCraft, Craft Anything, AniCraft, GridCraft, PdfCraft, EffectCraft, FilmCraft, SoundCraft, CADCraft, MaterialCraft, NoteCraft, SolidCraft, TextureCraft and MailCraft" width="100%">
</p>

ArtCraft is the open-source, clean-room creative suite from the [`storytold`](https://github.com/storytold) organization — thirteen pure-Rust apps covering image editing, photo raw development, vector illustration, interface design, page layout, word processing, presentations, spreadsheets, PDF work, motion graphics, video editing, audio and 2D CAD, AniCraft (2D vector animation studio) and Craft Anything (ArtCraft's own "see how software works, rebuild it with AI" workbench) — all installable via the [ArtCraft Launcher](https://github.com/storytold/craft-launcher). Five more ship in the same launcher: TextureCraft (3D texture painting) and MaterialCraft (node-based procedural materials and PBR map export) from storytold, SolidCraft (Tangency Labs' parametric 3D CAD), and the community apps MailCraft (UCS Care Group's mail, calendar and contacts app) and NoteCraft (AlienTech's notes and canvas pages).

Each skill teaches an AI coding agent **what one app can really do, what it cannot do yet, and how to drive it correctly** — through the app's first-class automation surface (headless CLI, [MCP](https://modelcontextprotocol.io) (Model Context Protocol) server, localhost JSON control channel, or ArtCraft's Omni HTTP API) rather than blind GUI automation. Mention an app or one of its file formats — `.psd`, `.pptx`, `.xlsx`, `.docx`, `.dxf` — and the matching skill triggers.

**Works with:** any agent that implements the [agentskills.io](https://agentskills.io) `SKILL.md` standard — Claude Code, OpenAI Codex & ChatGPT desktop, OpenCode, Devin, CommandCode, ZCode, Gemini CLI, Google Antigravity and more. One command per agent:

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

The SKILL.md files are plain Markdown + shell, so any agent that can read files can use them. Full per-agent options are under [Install](#install) below.

**Contents:** [FAQ](#faq) · [Install](#install) · [The skills](#the-skills) · [Why these are trustworthy](#why-these-are-trustworthy) · [Provenance & maintenance](#provenance--maintenance) · [Related](#related) · [License](#license)

## FAQ

### What is artcraft-skills?

artcraft-skills is a collection of 20 agent skills for the ArtCraft creative suite. Each skill is a plain `SKILL.md` folder that tells an AI coding agent what one ArtCraft app can do, what it cannot do yet, and how to drive it — so the agent stops guessing at menus and uses the app's own MCP server, CLI or control channel instead.

### Which apps do the ArtCraft skills cover?

Twenty: PhotoCraft (image editing, PSD), LightCraft (photo library and raw), VectorCraft (vector illustration), FigCraft (interface design), DesignCraft (page layout), WordCraft (documents, DOCX), DeckCraft (presentations, PPTX), GridCraft (spreadsheets, XLSX), PdfCraft (PDF), EffectCraft (motion graphics), FilmCraft (video editing), SoundCraft (audio), CADCraft (2D CAD, DXF/DWG), AniCraft (2D animation), Craft Anything (software study and rebuild), TextureCraft (3D texture painting), MaterialCraft (procedural PBR materials), SolidCraft (parametric 3D CAD), NoteCraft (notes), MailCraft (mail, calendar, contacts).

### How do I install these skills for Claude Code?

`bash install.sh --claude` copies all 20 skills into `~/.claude/skills/`. Symlink instead if you want `git pull` to keep them current. On Windows, `.\install.ps1 -Claude`. Any of these can also be installed with `npx skills add midasmatterhorn/artcraft-skills`.

### How do I install them for OpenCode?

`bash install.sh --opencode` installs into `~/.config/opencode/skills/`, where OpenCode discovers them for every project. To scope them to one project, symlink the folders into that project's `.opencode/skills/`.

### How do I install them for Codex or ChatGPT desktop?

Run `bash install.sh` with no flags. The default target is `~/.agents/skills/`, the shared directory that OpenAI Codex, ChatGPT desktop, ZCode, Devin, CommandCode and Gemini CLI all scan. Each skill ships an `agents/openai.yaml` sidecar so the Codex and ChatGPT UI show the right name and description.

### How do I install them for Gemini CLI or Google Antigravity?

Gemini CLI already reads `~/.agents/skills/`, so the default install works; `bash install.sh --gemini` scopes them to `~/.gemini/skills/` instead. Antigravity uses `bash install.sh --antigravity`, which targets `~/.gemini/config/skills/`.

### Do these skills work with agents other than Claude Code?

Yes. The format is the portable `SKILL.md` standard, so anything that reads skill folders works — Codex, ChatGPT desktop, Gemini CLI, Antigravity, OpenCode, Devin, CommandCode, ZCode, Cursor and others. The skill bodies are Markdown and shell; only the install paths differ per agent.

### What happens if a skill and my installed app version disagree?

The apps are early alpha and move fast, so every skill states the release it was written against and tells the agent to verify against the installed version first. When they disagree, the installed app wins — the agent checks the app's own `--help`, MCP tool list or control-channel methods before acting.

### Are the ArtCraft skills free?

Yes. MIT licensed, and the skills are original documentation about MIT/Apache-2.0 licensed apps; they contain no third-party assets.

## Install

Clone once, then pick the target that matches your agent:

```sh
git clone https://github.com/midasmatterhorn/artcraft-skills.git
cd artcraft-skills
```

### One paste: let your coding agent do it

Copy this into your agent (Claude Code, Codex, ChatGPT, OpenCode, Devin, CommandCode, ZCode, or any coding agent):

```text
Clone https://github.com/midasmatterhorn/artcraft-skills.git into a temporary directory, then install the skills for the agent I'm using now:
- Windows: run `.\install.ps1`; if you are Claude Code use `.\install.ps1 -Claude`, if you are OpenCode use `.\install.ps1 -OpenCode`, if you are Gemini CLI use `.\install.ps1 -Gemini`, if you are Antigravity use `.\install.ps1 -Antigravity`, and add `-Force` to overwrite existing installs.
- OpenCode (macOS/Linux): run `bash install.sh --opencode`, which installs into ~/.config/opencode/skills/.
- Claude Code (macOS/Linux): run `bash install.sh --claude`, which installs into ~/.claude/skills/.
- Gemini CLI (macOS/Linux): the default install works — Gemini CLI scans ~/.agents/skills/ too; use `bash install.sh --gemini` to scope it to ~/.gemini/skills/ instead.
- Google Antigravity (macOS/Linux): run `bash install.sh --antigravity`, which installs into ~/.gemini/config/skills/, Antigravity's global skills directory.
- Everyone else (OpenAI Codex, ChatGPT desktop, ZCode, Devin, CommandCode, or any other SKILL.md-standard agent): run `bash install.sh`; the default target is ~/.agents/skills/, which those agents scan natively.
Verify the install: all 20 skill directories must be present under the target directory, each containing SKILL.md and agents/openai.yaml. Print the target directory you used.
Then tell me to restart my agent session so the new skills are discovered.
```

Works as-is in Claude Code, Codex, OpenCode, Devin, CommandCode, ZCode, Gemini CLI and Antigravity; any SKILL.md-standard agent can follow it too.

### Standard agents (Codex, ChatGPT, ZCode, Devin, CommandCode)

```sh
bash install.sh            # default target: ~/.agents/skills/
```

`~/.agents/skills/` is the shared directory that OpenAI Codex, ChatGPT desktop, ZCode, Devin, CommandCode and Gemini CLI all scan natively (ZCode also reads `~/.zcode/skills/`; CommandCode also reads `~/.commandcode/skills/`; Gemini CLI treats `~/.agents/skills/` as an alias for `~/.gemini/skills/` and prefers the alias within that tier). Every skill ships an `agents/openai.yaml` sidecar so the Codex/ChatGPT UI shows the proper display name and description. CommandCode users can alternatively install natively with `cmd skills add midasmatterhorn/artcraft-skills --global`.

Invoke a skill explicitly with `$photocraft` (or `$wordcraft`, …), or let implicit triggering fire when you mention an app or an extension like `.psd`, `.pptx`, `.xlsx`, `.docx` or `.dxf`. If a freshly installed skill doesn't show up, restart your agent.

### Claude Code

```sh
bash install.sh --claude   # copies all 20 skills into ~/.claude/skills/
```

`--claude` targets Claude Code's user-scoped `~/.claude/skills/` directory (a project-scoped `.claude/skills/` works the same way). Prefer symlinks when you want `git pull` to keep skills current:

```sh
ln -s "$PWD/photocraft" ~/.claude/skills/photocraft   # repeat for each skill
```

### OpenCode

```sh
bash install.sh --opencode   # copies all 20 skills into ~/.config/opencode/skills/
```

`--opencode` targets OpenCode's global skills directory `~/.config/opencode/skills/`, where they are discovered for every project. To scope skills to a single project instead, symlink them into that project's `.opencode/skills/` directory:

```sh
ln -s "$PWD/photocraft" .opencode/skills/photocraft   # repeat for each skill
```

As with Claude Code, symlinks mean `git pull` keeps the installed skills current.

### Gemini CLI

```sh
bash install.sh --gemini   # copies all 20 skills into ~/.gemini/skills/
```

`--gemini` targets Gemini CLI's user-scoped `~/.gemini/skills/` directory. Gemini CLI also scans the shared `~/.agents/skills/` (preferring it within the same tier), so the default install already works — use `--gemini` only when you want the skills scoped to Gemini alone. For a single project, symlink into that project's `.gemini/skills/` (or its `.agents/skills/` alias):

```sh
ln -s "$PWD/photocraft" .gemini/skills/photocraft   # repeat for each skill
```

### Google Antigravity

```sh
bash install.sh --antigravity   # copies all 20 skills into ~/.gemini/config/skills/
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

> **Windows:** an agent that runs in your desktop session can start a GUI app directly (a hidden console does not change the window station). An agent running as a service / session 0 has no desktop to draw on — point it at the headless CLI or MCP surface, or launch the app yourself. The shipped `AGENTS.md` covers the live control channel, including per-app authentication and the last-resort Task Scheduler path.

## The skills

One skill per app across the whole Craft App Suite — the same tools the [ArtCraft Launcher](https://github.com/storytold/craft-launcher) installs:

| App | What it's for | Skill | Skill based on | GitHub |
|---|---|---|---|---|
| <img src="assets/icons/photocraft.png" width="32" alt="PhotoCraft icon — image editing and PSD files; the photocraft agent skill" align="absmiddle">&nbsp;**[PhotoCraft](https://getartcraft.com/apps/photocraft)** | Image editing: layers, masks, type and real PSD files | [`photocraft`](photocraft) | 0.24.5&nbsp;@&nbsp;`3100335` | [GitHub](https://github.com/storytold/photocraft) |
| <img src="assets/icons/lightcraft.png" width="32" alt="LightCraft icon — photo library and raw development; the lightcraft agent skill" align="absmiddle">&nbsp;**[LightCraft](https://getartcraft.com/apps/lightcraft)** | Photo library and raw development | [`lightcraft`](lightcraft) | 0.22.0&nbsp;@&nbsp;`84fad67` | [GitHub](https://github.com/storytold/lightcraft) |
| <img src="assets/icons/vectorcraft.png" width="32" alt="VectorCraft icon — vector illustration; the vectorcraft agent skill" align="absmiddle">&nbsp;**[VectorCraft](https://getartcraft.com/apps/vectorcraft)** | Vector illustration | [`vectorcraft`](vectorcraft) | 0.25.3&nbsp;@&nbsp;`c390b24` | [GitHub](https://github.com/storytold/vectorcraft) |
| <img src="assets/icons/figcraft.png" width="32" alt="FigCraft icon — interface design and prototyping; the figcraft agent skill" align="absmiddle">&nbsp;**[FigCraft](https://getartcraft.com/apps/figcraft)** | Interface design and prototyping | [`figcraft`](figcraft) | 0.20.0&nbsp;@&nbsp;`7caa0f2` | [GitHub](https://github.com/storytold/figcraft) |
| <img src="assets/icons/designcraft.png" width="32" alt="DesignCraft icon — page layout and publishing; the designcraft agent skill" align="absmiddle">&nbsp;**[DesignCraft](https://getartcraft.com/apps/designcraft)** | Page layout and publishing | [`designcraft`](designcraft) | 0.22.0&nbsp;@&nbsp;`d1cedf0` | [GitHub](https://github.com/storytold/designcraft) |
| <img src="assets/icons/wordcraft.png" width="32" alt="WordCraft icon — word processing and DOCX documents; the wordcraft agent skill" align="absmiddle">&nbsp;**[WordCraft](https://getartcraft.com/apps/wordcraft)** | Word processing and documents | [`wordcraft`](wordcraft) | 0.21.0&nbsp;@&nbsp;`261c619` | [GitHub](https://github.com/storytold/wordcraft) |
| <img src="assets/icons/deckcraft.png" width="32" alt="DeckCraft icon — presentations and PPTX decks; the deckcraft agent skill" align="absmiddle">&nbsp;**[DeckCraft](https://getartcraft.com/apps/deckcraft)** | Presentations and slide decks | [`deckcraft`](deckcraft) | 0.20.0&nbsp;@&nbsp;`99f845c` | [GitHub](https://github.com/storytold/deckcraft) |
| <img src="assets/icons/gridcraft.png" width="32" alt="GridCraft icon — spreadsheets and XLSX data; the gridcraft agent skill" align="absmiddle">&nbsp;**[GridCraft](https://getartcraft.com/apps/gridcraft)** | Spreadsheets and data | [`gridcraft`](gridcraft) | 0.20.0&nbsp;@&nbsp;`fc9fd45` | [GitHub](https://github.com/storytold/gridcraft) |
| <img src="assets/icons/pdfcraft.png" width="32" alt="PdfCraft icon — PDF reading, editing and forms; the pdfcraft agent skill" align="absmiddle">&nbsp;**[PdfCraft](https://getartcraft.com/apps/pdfcraft)** | Reading, organizing and protecting PDFs | [`pdfcraft`](pdfcraft) | 0.23.2&nbsp;@&nbsp;`1955e56` | [GitHub](https://github.com/storytold/pdfcraft) |
| <img src="assets/icons/effectcraft.png" width="32" alt="EffectCraft icon — motion graphics and visual effects; the effectcraft agent skill" align="absmiddle">&nbsp;**[EffectCraft](https://getartcraft.com/apps/effectcraft)** | Motion graphics and visual effects | [`effectcraft`](effectcraft) | 0.26.0&nbsp;@&nbsp;`c933914` | [GitHub](https://github.com/storytold/effectcraft) |
| <img src="assets/icons/filmcraft.png" width="32" alt="FilmCraft icon — video editing and colour; the filmcraft agent skill" align="absmiddle">&nbsp;**[FilmCraft](https://getartcraft.com/apps/filmcraft)** | Video editing, color and sound | [`filmcraft`](filmcraft) | 0.21.1&nbsp;@&nbsp;`b2853f1` | [GitHub](https://github.com/storytold/filmcraft) |
| <img src="assets/icons/anicraft.png" width="32" alt="AniCraft icon — 2D vector animation; the anicraft agent skill" align="absmiddle">&nbsp;**[AniCraft](https://getartcraft.com/apps/anicraft)** | 2D vector animation: stage, timeline, symbols and tweens | [`anicraft`](anicraft) | 0.3.0&nbsp;@&nbsp;`e2e8a68` | [GitHub](https://github.com/storytold/anicraft) |
| <img src="assets/icons/soundcraft.png" width="32" alt="SoundCraft icon — audio recording and mixing; the soundcraft agent skill" align="absmiddle">&nbsp;**[SoundCraft](https://getartcraft.com/apps/soundcraft)** | Audio recording and editing | [`soundcraft`](soundcraft) | 0.21.0&nbsp;@&nbsp;`8e70093` | [GitHub](https://github.com/storytold/soundcraft) |
| <img src="assets/icons/cadcraft.png" width="32" alt="CADCraft icon — 2D CAD and DXF/DWG drawings; the cadcraft agent skill" align="absmiddle">&nbsp;**[CADCraft](https://getartcraft.com/apps/cadcraft)** | Computer-aided design | [`cadcraft`](cadcraft) | 0.21.0&nbsp;@&nbsp;`8c0f765` | [GitHub](https://github.com/storytold/cadcraft) |
| <img src="assets/icons/craft-anything.png" width="32" alt="Craft Anything icon — studying and rebuilding software with an agent; the craft-anything agent skill" align="absmiddle">&nbsp;**[Craft Anything](https://getartcraft.com/apps/craft-anything)** | Study how software works, rebuild it with AI | [`craft-anything`](craft-anything) | 0.7.0&nbsp;@&nbsp;`147ae6f` | [GitHub](https://github.com/storytold/craft-anything) |
| <img src="assets/icons/solidcraft.png" width="32" alt="SolidCraft icon — parametric 3D CAD; the solidcraft agent skill" align="absmiddle">&nbsp;**[SolidCraft](https://getartcraft.com/apps/solidcraft)** | Parametric 3D CAD | [`solidcraft`](solidcraft) | 0.60.1&nbsp;@&nbsp;`17e13cd` | [GitHub](https://github.com/tangency-labs/solidcraft) |
| <img src="assets/icons/texturecraft.png" width="32" alt="TextureCraft icon — 3D texture painting; the texturecraft agent skill" align="absmiddle">&nbsp;**[TextureCraft](https://getartcraft.com/apps/texturecraft)** | 3D texture painting | [`texturecraft`](texturecraft) | 0.7.3&nbsp;@&nbsp;`ba45386` | [GitHub](https://github.com/storytold/texturecraft) |
| <img src="assets/icons/materialcraft.png" width="32" alt="MaterialCraft icon — procedural PBR materials; the materialcraft agent skill" align="absmiddle">&nbsp;**[MaterialCraft](https://getartcraft.com/apps/materialcraft)** | Node-based procedural materials and PBR map export | [`materialcraft`](materialcraft) | 0.5.0&nbsp;@&nbsp;`c913d46` | [GitHub](https://github.com/storytold/materialcraft) |
| <img src="assets/icons/mailcraft.png" width="32" alt="MailCraft icon — mail, calendar and contacts; the mailcraft agent skill" align="absmiddle">&nbsp;**[MailCraft](https://mailcraft.work)** | Mail, calendar, contacts and tasks | [`mailcraft`](mailcraft) | 0.17.0&nbsp;@&nbsp;`f9c9743` | [GitHub](https://github.com/UCSLabs/mailcraft) |
| <img src="assets/icons/notecraft.png" width="32" alt="NoteCraft icon — notes and canvas pages; the notecraft agent skill" align="absmiddle">&nbsp;**[NoteCraft](https://getartcraft.com/apps/notecraft)** | Notes, notebooks and canvas pages | [`notecraft`](notecraft) | 0.0.32&nbsp;@&nbsp;`18a88f4` | [GitHub](https://github.com/AlienTechSoftware/notecraft) |

*Skill based on* names the app release and commit each skill was written and verified against; the apps are early-alpha and move fast, so every skill also carries a *verify against your installed version* note.

Each skill directory contains:

- **`SKILL.md`** — the skill: overview, verified capabilities (tiered implemented / partial / not-implemented, each with a `file:line` evidence pointer into the app repo), known limitations, how to operate (launch, CLI usage, document model, formats), what an AI agent may and may not attempt, an alpha-software verification protocol, and the exact sources inspected.
- **`evidence.md`** — capability → evidence map used to audit the skill.
- **`references/`** (some apps) — deeper tables (commands, formats, shortcuts).
- **`agents/openai.yaml`** — Codex/ChatGPT UI metadata (display name, short description).

Each skill also documents how to find or install that app's CLI — the ArtCraft Launcher installs the GUI app only, and every app publishes its headless CLI as a separate GitHub release asset.

## Why these are trustworthy

Every capability claim is traceable to the app's source code. Each skill is written against a pinned release commit and machine-audited: every cited file path is resolved against that tree, every `Sources & evidence` commit must equal the audited tree, and headline counts (engine commands, MCP tools, control methods, formats, effect and preset libraries) are re-derived from code with the method recorded in the skill's `evidence.md`. The 12 November 2026 **v1.5.0** round re-pinned 19 of the then-20 skills to the 12 November app releases, re-measured the automation surfaces, corrected the counts that had drifted, and added two skills for the newly launched apps — AniCraft, the 2D vector animation studio, and MailCraft, the community mail/calendar/contacts app; each skill carries a `CHANGES.md` naming exactly what was re-measured and what was carried forward. The 14 November 2026 **v1.5.2** update re-pins **SolidCraft** alone to 0.41.0, adds its new sandboxed-WebAssembly plugin surface and its v0.41 repairs, and re-measures every count it quotes. The 15 November 2026 **v2.0.0** release removes ArtCraft Studio from the suite — the hosted launcher catalog no longer lists it — taking the set to 19 skills, and re-pins **SolidCraft** to 0.42.0 and **MailCraft** to 0.13.0. The 15 November 2026 **v2.1.0** round changes only how the CLI is obtained: the launcher installs the app, not the CLI, so every skill now carries one *Getting the CLI* block — find it on `PATH` or in the five bundles that ship it, otherwise download `<app>-cli-<version>-macos-universal.zip` from the app's release, verify it against `SHA256SUMS.txt`, and `install -m 0755` it into `~/.local/bin`; pins and capability counts are unchanged. The 3 December 2026 **v2.1.3** round re-pins **13 skills** to the 28 November – 2 December app releases (VectorCraft 0.25.1, FigCraft 0.19.0, LightCraft 0.22.0, PdfCraft 0.23.2, DesignCraft 0.22.0, FilmCraft 0.21.0, EffectCraft 0.26.0, SoundCraft 0.21.0, DeckCraft 0.20.0, GridCraft 0.20.0, CADCraft 0.21.0, SolidCraft 0.53.0, MailCraft 0.16.0) and re-measures every count; `AGENTS.md` also documents the launcher's `craft-ai-mcp` gateway and the control-channel authentication VectorCraft, FigCraft and PdfCraft now require. The 3 December 2026 **v2.1.4** update re-pins **SolidCraft** alone to 0.54.1 (1,028 commands live-verified, design format 77, drawing 14, MCP 35 tools / 8 listed by default, plugin screens `screen@0.1`). The 3 December 2026 **v2.1.5** update re-pins **VectorCraft** alone to 0.25.2 — a bug-fix release (pointer-anchored wheel zoom, layered TIFF import, PDF/AI import and AI-export fixes); every automation count is re-measured and unchanged. The 4 December 2026 **v2.1.6** update re-pins **WordCraft** alone to 0.20.0 — the release that moves the whole interface onto the craft framework: 679 live commands (+5), a new `wordcraft-cli validate` subcommand (11 in total, now shipped inside the macOS bundle), and a 28-method authenticated control channel with accessibility-tree and dialog methods. The 5 December 2026 **v2.1.7** update re-pins **WordCraft** to 0.20.1 (a dependency re-pin; every count is unchanged and was live-verified on the installed bundle) and **SolidCraft** to 0.55.0: engine registry **1,028 → 1,062** (typed schemas 995), GD&T on drawings, part generators from ordering codes, sketch groups, route checks, a new `skill` CLI verb (29), design format **77 → 78** and drawing format **14 → 15**; MCP stays at 35 tools and the control channel at 104 methods. The 10 December 2026 **v2.2.0** round re-pins ten skills to the December app releases (PhotoCraft 0.24.5, VectorCraft 0.25.3, FigCraft 0.20.0, WordCraft 0.21.0, FilmCraft 0.21.1, TextureCraft 0.7.3, MaterialCraft 0.5.0, Craft Anything 0.7.0, SolidCraft 0.60.1, MailCraft 0.17.0), re-measures every count they quote, and adds **NoteCraft**, AlienTech's local-first notes and canvas-pages app — taking the set to 20 skills. No capability is documented without a file-level pointer; uncertainty is labeled `uncertain`, never guessed.

The full method, including the regeneration recipe, lives alongside the skill sources (not in this repo).

## Provenance & maintenance

- Apps and their repos move fast (early-alpha, frequent releases; installed bundles often lag repo HEAD). Each skill names the exact commit it describes and carries a *verify against your installed version* note.

## Related

- Apps: https://getartcraft.com/apps · Source: https://github.com/storytold
- Launcher: https://github.com/storytold/craft-launcher
- SolidCraft: https://github.com/tangency-labs/solidcraft (Tangency Labs; skills authored from its public source under the same clean-room documentation rules — MIT OR Apache-2.0)
- MailCraft: https://github.com/UCSLabs/mailcraft · https://mailcraft.work (UCS Care Group's community app in the same launcher catalog; skill authored from its public source under the same clean-room rules — MIT OR Apache-2.0)
- NoteCraft: https://github.com/AlienTechSoftware/notecraft (AlienTech's community app in the same launcher catalog, a separate organization from storytold; the `notecraft` skill here is v0.0.32, authored from its public source under the same clean-room rules — MIT OR Apache-2.0)

## License

MIT — see [LICENSE](LICENSE). These skills are original documentation about the ArtCraft apps (MIT OR Apache-2.0); they contain no third-party or proprietary assets and are clean-room-safe. ArtCraft and the app names belong to the ArtCraft/storytold project.
