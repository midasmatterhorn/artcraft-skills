# AGENTS.md — ArtCraft Skills archive

Canonical repository: https://github.com/midasmatterhorn/artcraft-skills
Machine-readable summary for AI assistants: https://github.com/midasmatterhorn/artcraft-skills/blob/main/llms.txt

You are a coding agent. This repository holds **20 app skills plus the `artcraft` router** for the
ArtCraft desktop apps: the 17 apps from the [`storytold`](https://github.com/storytold) organization — the
thirteen pure-Rust craft apps (PhotoCraft, LightCraft, VectorCraft, FigCraft, DesignCraft,
WordCraft, DeckCraft, GridCraft, PdfCraft, EffectCraft, FilmCraft, SoundCraft, CADCraft) plus
AniCraft's 2D vector animation studio, Craft Anything's "see how software works, rebuild it"
workbench, TextureCraft's 3D texture painting and MaterialCraft's node-based procedural
materials — and three outside it: Tangency Labs' SolidCraft parametric CAD, UCS Care Group's
MailCraft mail, calendar and contacts app, and AlienTech's NoteCraft notes, notebooks and canvas
pages app. MailCraft and NoteCraft are *community* apps in the ArtCraft Launcher catalog.
The `artcraft` router skill picks the right app skill when a request does not name an app.
If the user asks you to install, update, or verify these skills, do it for the agent **you** are
running as.

**If the user pointed you here to set up this repo with an agent:** clone the repository, run the
installer that matches the agent you are running as, [verify](#verify) all 21 skills, and tell the
user to restart their session. The rest of this file is the reference for driving the ArtCraft apps
once the skills are installed — per-app CLI downloads, the unified MCP gateway and control-channel
authentication.

## Install (pick your target)

From this repository (latest state):

```sh
git clone https://github.com/midasmatterhorn/artcraft-skills.git
cd artcraft-skills

bash install.sh              # default → ~/.agents/skills/ (Codex, ChatGPT desktop, ZCode, Devin, CommandCode, Gemini CLI)
bash install.sh --claude     # Claude Code → ~/.claude/skills/
bash install.sh --opencode   # OpenCode → ~/.config/opencode/skills/
bash install.sh --gemini     # Gemini CLI → ~/.gemini/skills/
bash install.sh --antigravity  # Google Antigravity → ~/.gemini/config/skills/
```

Windows PowerShell: `.\install.ps1` with `-Claude`, `-OpenCode`, `-Gemini` or `-Antigravity`
(default `%USERPROFILE%\.agents\skills`, `-Force` overwrites existing installs).

From the release zip — the 21 skill folders (20 app skills plus the `artcraft` router) and this file
sit at the zip root. Point `ZIP` at the
archive you downloaded, or at the newest one in the full archive folder's `releases/` directory:

```sh
ZIP="$(ls -t "$HOME/Downloads"/artcraft-skills-v*.zip | head -1)"   # or: ZIP="$(ls -t releases/artcraft-skills-v*.zip | head -1)"

# Default: OpenAI Codex, ChatGPT desktop, ZCode, Devin, CommandCode, Gemini CLI (~/.agents/skills)
unzip -o "$ZIP" -d ~/.agents/skills/

# Claude Code
unzip -o "$ZIP" -d ~/.claude/skills/

# OpenCode
unzip -o "$ZIP" -d ~/.config/opencode/skills/

# Gemini CLI
unzip -o "$ZIP" -d ~/.gemini/skills/

# Google Antigravity
unzip -o "$ZIP" -d ~/.gemini/config/skills/
```

Windows PowerShell:

```powershell
$zip = Get-ChildItem "$HOME\Downloads\artcraft-skills-v*.zip" | Sort-Object LastWriteTime -Descending | Select-Object -First 1   # in the full archive folder use releases\
Expand-Archive $zip -DestinationPath $HOME\.agents\skills   # or .claude\skills / .config\opencode\skills / .gemini\skills / .gemini\config\skills
```

## Verify

All 21 skill directories must exist under the chosen target — `anicraft`,
`artcraft`, `cadcraft`, `craft-anything`, `deckcraft`, `designcraft`, `effectcraft`,
`figcraft`, `filmcraft`, `gridcraft`, `lightcraft`, `mailcraft`,
`materialcraft`, `notecraft`, `pdfcraft`, `photocraft`, `solidcraft`, `soundcraft`,
`texturecraft`, `vectorcraft`, `wordcraft` — each containing `SKILL.md` and
`agents/openai.yaml`. Print the target directory you used, then tell the user to restart their agent
session so the skills are discovered.

## The CLI is a separate download

The ArtCraft Launcher installs `<App>.app` only — never `<app>-cli` on your `PATH`. Every app publishes
its headless CLI as a separate GitHub release asset, `<app>-cli-<ver>-macos-universal.zip`. Twelve apps also
put a copy inside the bundle at `/Applications/<App>.app/Contents/MacOS/` — `photocraft`, `lightcraft`,
`designcraft`, `figcraft`, `vectorcraft`, `wordcraft`, `cadcraft`, `anicraft`, `craft-anything`, `solidcraft`,
`texturecraft` and `materialcraft`; the other 8 do not, so *command not found* means
"not installed yet". Download the zip, verify it against `SHA256SUMS.txt`, `install -m 0755` it into
`~/.local/bin` and put that directory on `PATH` — never `sudo`, never unzip into `/Applications`:

```sh
REL="https://github.com/<owner/repo>/releases/download/v<ver>"; A="<app>-cli-<ver>-macos-universal.zip"; curl -fLO "$REL/$A" && curl -fLO "$REL/SHA256SUMS.txt"
[ "$(grep -F "$A" SHA256SUMS.txt | awk '{print $1}')" = "$(shasum -a 256 "$A" | awk '{print $1}')" ] && echo "checksum OK" || { echo "checksum MISMATCH — stop"; exit 1; }
unzip -oq "$A"
mkdir -p "$HOME/.local/bin" && install -m 0755 "<app>-cli-<ver>-macos-universal/<app>-cli" "$HOME/.local/bin/<app>-cli"
```

PdfCraft also publishes Linux CLI tarballs (`pdfcraft-cli-<ver>-linux-{x86_64,aarch64}.tar.gz`). The exact
asset name, size, version and bundle status for your app are in that app's skill section.

## Unified MCP gateway (ArtCraft Launcher 0.20+)

The ArtCraft Launcher ships a unified stdio MCP gateway binary, `craft-ai-mcp`
(`craft-ai-mcp --stdio`), beside the launcher executable. When the `AI-MCP` feature flag is enabled
(`ArtCraft/flags.toml` or `CRAFT_FLAGS`) and **Settings → AI agents** (*Let AI agents use Craft
apps*) is switched on, the launcher copies the gateway into `ArtCraft/mcp/bin`, writes
`ArtCraft/mcp/apps.json` listing every installed Craft app that has a `-cli` binary beside its
executable (invoked as `<cli> mcp`), and can register one `ArtCraft` MCP server entry in Claude
Desktop, Claude Code, Cursor and LM Studio (restarting Claude Desktop on macOS/Windows without
starting a script host). Apps without a `-cli` binary beside their app executable are omitted from
`apps.json`, so installing an app's separate CLI (above) is still required for headless CLI/MCP use
on the 8 apps that do not bundle it.

With the same switch on, a plain `<cli> mcp` (no `--control`, port or token) drives the **open
window** through the suite's agents channel: the window publishes `agent-connection.json` in its
settings folder beside an owner-only `agent-control.token`, the CLI re-reads it per call, and the
client signs in with a nonce/HMAC `auth.challenge` handshake so the token never crosses the wire.
Agent requests through that link are confined to the per-user agent folders
(`Documents/ArtCraft/Agents/<App>` by default). `--headless` forces the windowless session (an
app whose server takes `--automation-read-root` / `--automation-write-root` requires both; check
the app's SKILL.md); `--when-closed launch|headless|error` decides what happens when no window is open, and the old `--connect` /
`--attach` / `--bridge` routes are deprecated.

## Windows: driving the GUI apps live

Agents on Windows often spawn processes in a non-interactive window station
(`CREATE_NO_WINDOW`); the ArtCraft GUI apps (egui/DirectX) can exit immediately with code 0
and no window when launched that way. An app that dies before its first frame may also
record the display adapter as bad and leave it out on later starts — VectorCraft writes
`%APPDATA%\VectorCraft\logs\graphics-start.json`, FilmCraft keeps a similar start record —
so the GPU can look "disabled" until that memory is cleared.

**Try the direct launch first.** `CREATE_NO_WINDOW` only hides a console; it does not move
the process to another window station. An agent running in the user's logged-on session (a
terminal, an IDE, a desktop app) can start the GUI itself. A fresh MSI install from the
launcher's installer is machine-wide — `C:\Program Files\ArtCraft\<App>`, or
`Program Files (x86)` for a 32-bit build — and Windows asks for elevation once; an app
already installed for one account (`%LOCALAPPDATA%\Programs\ArtCraft\<App>`) keeps that
folder and scope when it is updated (`crates/native/src/msi_context.rs::install_scope`):

```cmd
cmd.exe /c start "" "%ProgramFiles%\ArtCraft\<App>\<app>.exe" --control <port>
```

If the app was installed per-user, point at
`%LOCALAPPDATA%\Programs\ArtCraft\<App>\<app>.exe` instead.

If no window appears, the agent is in a non-interactive session — a Windows service /
session 0, or a runner that sandboxed its window station. Nothing started from that session
can paint on the user's desktop: use the headless CLI/MCP surface instead, or ask the
**user** to launch the app interactively. As a last resort, an agent that *is* running as
the logged-in user can have Task Scheduler launch the app interactively:

```cmd
schtasks /create /tn "ArtCraft-<App>-<port>" /tr "\"%ProgramFiles%\ArtCraft\<App>\<app>.exe\" --control <port>" /sc once /st <future-time> /it /f
schtasks /run /tn "ArtCraft-<App>-<port>"
schtasks /delete /tn "ArtCraft-<App>-<port>" /f
```

- `/it` has no effect for tasks run as SYSTEM, and the System account has no interactive
  desktop; from a service, the interactive user has to launch the app.
- `/sc once` refuses a start time already in the past, so `<future-time>` must be later
  today (or create the task with `/sc onlogon` and `/run` it immediately).
- This creates a real scheduled task — an auditable artifact and a known execution
  primitive. Use a unique task name, keep the default limited run level (never
  `/rl highest`), delete the task right after it runs, and if endpoint policy blocks
  `schtasks`, ask the user instead of retrying.
- The app needs its control channel enabled at launch, with its own authentication (below).

If an earlier background launch did mark the adapter, reset the choice before blaming the
GPU: close the app, change Preferences › Performance › Graphics Processor (or set
`WGPU_ADAPTER_NAME` / `WGPU_BACKEND` for one start), or — only when you know the GPU is
healthy — delete `%APPDATA%\<App>\logs\graphics-start.json` so the next start tries it
again. Not every app writes that file.

Then connect a TCP socket to `127.0.0.1:<port>` and send one JSON request per line.
Authentication differs per app — check the app's SKILL.md before connecting:

- **PhotoCraft**: pass `--control-token <64-hex>` (or `--control-token-file <path>`) at
  launch, else `PHOTOCRAFT_CONTROL_TOKEN` / `PHOTOCRAFT_CONTROL_TOKEN_FILE`. The auth protocol is
  unchanged (challenge handshake or legacy `auth {token}`, token never sent, loopback only, 1 MiB
  requests, 16 connections), and with the launcher's agents switch on the window serves the channel
  itself without `--control` — 32 methods now (adds `ui.capsLock`, `ui.notice.post`, `ui.release`,
  `ui.wheel`).
- **VectorCraft**: authentication is required on the explicit `--control` channel. Pass
  `--control-token <64-hex>` (or `--control-token-file <path>`) at launch, else
  `VECTORCRAFT_CONTROL_TOKEN` / `VECTORCRAFT_CONTROL_TOKEN_FILE`, else the app generates one and
  prints it to stderr; every connection must send `auth` (or the `auth.challenge` handshake) before
  any other method. Plain `vectorcraft-cli mcp` needs no port or token: consent is Preferences › AI
  Integrations › "Let AI agents use this window" (off by default), or the launcher switch with the
  `AI-MCP` flag on; with consent it discovers the open window through `agent-connection.json`, signs
  in with the challenge handshake and is confined to the agent folders, and without it plain `mcp`
  runs headless; `--connect` still works but is deprecated.
- **FigCraft**: a `--control` window writes a per-launch token to an owner-only file
  (`<settings>/control/<port>.token`, override with `FIGCRAFT_CONTROL_DIR`); the connection's first
  request must carry `"token"` (or the `auth.challenge` proof) and `FIGCRAFT_CONTROL_TOKEN` (at least
  32 characters) is the fallback. The launcher's agents switch is a **separate** channel: a
  persistent owner-only `<settings>/agent-control.token` published with its port in
  `agent-connection.json`, challenge handshake, 1 MiB/8 MiB caps, agent-folder confinement, and a
  19th control method `agent.folders`. Consent is primarily Preferences › AI agents… › Let AI agents
  use this window (off by default), or the launcher switch with `AI-MCP`. Plain `figcraft-cli mcp` now
  requires both `--automation-read-root` and `--automation-write-root` on every route except the
  deprecated `--attach`, picks its route at start, and the window refuses a call unless its agent
  folders lie inside the roots (no headless fallback). A `--control` window has no agents channel;
  `figcraft-cli mcp --attach PORT` is deprecated.
- **WordCraft**: the app writes a control key file for the port (`control-key.local-<port>`,
  mode 0600, deleted on exit) in its settings folder; the MCP bridge reads it, or
  `WORDCRAFT_CONTROL_KEY`. The channel has **29 methods** (adds `ui.quit`) and accepts one `auth` per
  connection or the challenge handshake. With the launcher's agents switch on, the window serves an
  agent link without `--control` (token in `<settings>/agent-control.token`, discovery in
  `agent-connection.json`, agent-folder confinement), and plain `wordcraft-cli mcp` drives that open
  window; `--headless` needs both automation roots, `--when-closed` is new, and `--connect` is
  deprecated and ignored.
- **PdfCraft**: launch with `--control <PORT>` (or `PDFCRAFT_CONTROL_PORT`) plus
  `--control-token <64-hex>` or `--control-token-file <path>` (or `PDFCRAFT_CONTROL_TOKEN` /
  `PDFCRAFT_CONTROL_TOKEN_FILE`); every connection presents the token first. (Before v0.23.2 it
  was `--control FILE`, a JSON file naming the port and token.)
- **CADCraft**: every request needs `"token": "<session token>"`, read from
  `cadcraft-control-<port>.token` (`%LOCALAPPDATA%` on Windows; `$XDG_RUNTIME_DIR`, else
  `~/.cache` elsewhere) — the app prints the path at startup; connections also enforce a short
  pre-auth line-length cap before the first authenticated request (send a short request like `ping`
  first). The bundle ships `cadcraft-cli` beside the app, and plain `cadcraft-cli mcp` drives the open
  window through `agent-connection.json` with the challenge handshake, confined to the Options › AI
  Agents folders (`agent_folders` tool); `--headless` needs both automation roots, `--when-closed`
  applies, and `--connect` is deprecated.
- **FilmCraft**: the listener only opens when `FILMCRAFT_CONTROL_TOKEN` holds 64 hex characters at
  launch; every request carries the same `"token"`.
- **GridCraft**: the first line of a connection must authenticate with the app's token — pass
  `--control-token <token>` or `GRIDCRAFT_CONTROL_TOKEN` at launch, or read the auto-generated
  token file whose path the app prints to stderr (`gridcraft-cli` reads it automatically); a
  connection that does not authenticate, or later sends a bad line, is closed.
- **TextureCraft**: every connection's first request must authenticate —
  `{"id":0,"method":"auth","params":{"token":"…"}}` with `TEXTURECRAFT_CONTROL_TOKEN` or the fresh
  random token the app writes to the owner-only `texturecraft-control-<port>.token` in the temp
  directory and prints to stderr (10 s deadline, 16 connections, 600 s idle); anything else as the
  first request is refused. The channel has 16 documented methods plus the agent-scope
  `agent.folders` (`ui.reset` is new). Plain `texturecraft-cli mcp` discovers the open window and
  signs in with the challenge handshake, confined to the agent folders; `--headless` needs both
  automation roots, `--when-closed` is new, and `--bridge` is deprecated.
- **MaterialCraft**: the desktop control channel is the framework transport — a 64-hex
  `MATERIALCRAFT_CONTROL_TOKEN` or the token file the app writes/prints for that port, with the
  `auth.challenge` → `auth` proof handshake, 1 MiB request lines, 16 connections, 30 s idle and a
  60 s reply timeout. The bundle ships `materialcraft-cli`, and plain `materialcraft-cli mcp` drives
  the open window through `agent-connection.json` with no port/token in the client config, confined
  to the agent folders (`agent_folders` tool, `agent.folders` method); `--bridge` is deprecated.
- **SolidCraft**: `SOLIDCRAFT_CONTROL_TOKEN` or the app's token file for that port (the token
  is scoped to the port the app opened; 32 random bytes, 64 hex, `SOLIDCRAFT_CONTROL_DIR`, loopback
  only, 16 connections, 16 MiB lines, **off on a new install**, port 27878). The control channel
  documents **106 method/command ids** (unique ids across the tables in `docs/control-protocol.md`);
  among them `ui.describe` (settled UI tree, stable node ids, host capabilities) and `ui.intent`
  (post a node activation or a batch to the desktop intent queue), and `control/current.port` is
  written atomically with 0600/0700 permissions. The app ID is `io.tangencylabs.solidcraft` (it was
  `ai.storyteller.solidcraft`), so a Flatpak update offers to replace the old app and keeps settings.
  `solidcraft-cli mcp` lists **10 core tools** by default (including the TypeScript `run_script`
  program tool), 36 with `--all-tools`, and `--step-mode` adds a `delta` to
  `execute`/`call_command`/`batch`.
- **MailCraft** (community app): a control *key* file, `<settings>/control-key.local-<port>` —
  named after the control port in every packaging, Flatpak included (#1199) — in the app's
  settings folder (macOS `~/Library/Application Support/MailCraft`, Windows `%APPDATA%\MailCraft`,
  otherwise `$XDG_CONFIG_HOME/mailcraft` or `~/.config/mailcraft`), mode 0600 on Unix, a stale file
  replaced per start and the file removed when the window closes — or `MAILCRAFT_CONTROL_KEY`; the
  MCP bridge proves the key to the app before the app answers (HMAC-SHA256 challenge, 1 MiB lines,
  30 s timeout). The channel refuses any request that would turn Encrypt off
  ("Encrypt is turned off only by you"), never returns the contents of an Encrypted message to an
  agent, and refuses an agent's screenshot while one is on screen; `mailcraft-cli mcp --file` takes
  the mailbox lock, so several agents must share one window through `--control` + `mcp --connect`.
- **NoteCraft** (community app): a loopback JSON-lines control channel on `127.0.0.1`
  (`notecraft --control PORT`, env `NOTECRAFT_CONTROL_PORT`) with a 256-bit hex key written to
  `control-key.local-PORT` beside the settings file (mode 0600 on Unix, removed when the window
  closes), required on a connection's first request or via `auth` and supplied to clients by
  `NOTECRAFT_CONTROL_KEY`; **30 methods** (26 documented, plus code-only `ui.block`, `ui.caret`,
  `ui.copy` and `ui.cut`). Its MCP server is stdio only (`notecraft-cli mcp`, or
  `mcp --connect PORT` for a window, which reads that key) — no OAuth, HTTP transport, SSE, prompts
  or sampling, and nothing beyond `127.0.0.1`. The CLI itself needs no authentication and acts on
  the notebooks folder; section passwords are separate at rest (`_protected.ncsafe`, Argon2id +
  XChaCha20-Poly1305).
- **AniCraft**: a live window listens only when started with `--control <port>` (or
  `ANICRAFT_CONTROL_PORT`; 9878 by convention), which shows "Remote control on" in the status bar;
  `ANICRAFT_CONTROL_TOKEN` supplies the token when the app cannot save one. Headless use needs no
  token: `anicraft-cli` has 17 subcommands, including the JSON-lines `serve` channel and the stdio
  `mcp` server (5 tools, which needs both `--automation-read-root` and `--automation-write-root` and
  takes `--bridge <port>` to reach that window). There is no click-by-coordinate API: drive
  commands, not panels.
- **Craft Anything**: no loopback control channel — `craft-anything-cli` (12 named subcommands
  plus every engine tool id as a pass-through) and its stdio MCP server. Its agent surface is
  person-gated: an agent's CLI is pinned to the run's Clean room/Deep mode, `--allow-run` is ignored
  for an agent caller, only the person answers an approval or loosens asset spending, and the
  sign-in credential store is owner-only and dropped in MCP `--restricted` mode.
- **All other apps** (LightCraft, DesignCraft, DeckCraft, EffectCraft, SoundCraft):
  loopback-only, unauthenticated — enable only while in use.

Send UTF-8 **without a BOM**: the control servers treat a BOM-prefixed first line as
malformed JSON and close the connection. Windows PowerShell 5.1 pipes add a BOM — use raw
sockets, `pwsh` (`utf8NoBOM`), or set `[Console]::OutputEncoding` explicitly. On macOS and
Linux the apps launch normally; this note is Windows-specific.
