# 2026-12-10 — v0.19.0 -> v0.20.0

New pin: **v0.20.0** = `7caa0f2a188a0ce83e7d50562dfff50d81705d20` (released 2026-12-06; previous
pin v0.19.0 = `929ccc1e7596bedc6f93b7b1496ec045648ecfc7`). Installed `/Applications/FigCraft.app`
reports 0.20.0 and its binary prints `FigCraft 0.20.0 (7caa0f2a188a0ce83e7d50562dfff50d81705d20)`;
the bundle now also ships `figcraft-cli` 0.20.0. Diff: **769 files changed** (+67,688/−5,312).

## Counts (old -> new, added/removed named)

- Command specs **670 -> 716** registered (671 -> 717 textual `spec!(` sites; one is the macro's
  doc comment); **501 -> 529** in `crates/engine/src/cmd/`. Live confirmation:
  `figcraft-cli commands --json | jq length` = **716**. The generated parity checklist (2026-12-04)
  says 715 — one behind the tag. New ids (46, none removed): `motion.keyframe`,
  `motion.keyframeMove`, `motion.keyframeDelete`, `motion.keyframeEase`, `motion.clip`,
  `motion.clipUpdate`, `motion.clipDelete`, `motion.track`, `motion.replace`, `motion.timeline`;
  `icons.libraries`, `icons.download`, `icons.search`, `icons.insert`; `image.data`,
  `image.editInPhotoCraft`, `image.syncEdits`, `image.vectorize`; `board.link`, `board.linkPreview`,
  `board.openLink`, `board.mindMapLayout`, `board.mindMapMove`, `board.mindMapOutline`;
  `file.exportPrototypeHtml`, `file.refresh`; `edit.duplicateAsInstances`; `inspect.contrast`;
  `layout.detachAbsolutes`, `layout.fixSweep`; `library.relink`; `object.unlockAll`; `pref.agents`,
  `pref.liveDrag`, `pref.shortcut`, `pref.shortcutsReset`, `pref.wheelStepsFields`;
  `session.restore`; `text.calculate`, `text.usedFonts`, `text.wordBreak`; `tool.inkLasso`,
  `tool.pens`; `variable.sortCollections`; `view.autoHideNavBar`; `collab.serverFiles`.
- Menu checklist **215 / 215 -> 217 / 217** (generated 2026-12-04).
- **MCP tools 24 -> 25** (`agent_folders`); prompts stay **8**; resources **3 + 2** templates.
  `list_commands` gains `brief`; `export` is fixed to be non-read-only.
- **Control methods 18 -> 19** (`agent.folders`). The token model for `--control` is unchanged
  (per-launch file, first-request token, `FIGCRAFT_CONTROL_TOKEN` >=32 chars), but the launcher
  agents channel is now the suite's AgentLink (see below).
- **CLI subcommands 10 -> 11** (`diff`); new `export --layout flat|flutter|ios|android`,
  `mcp --when-closed launch|headless|error`; `mcp --attach` deprecated.
- **Keymap 167 -> 169** binding rows (`edit.copyAsSvg`, `pref.liveDrag`); 48 gestures, 12 groups;
  custom rebinding through `pref.shortcut`/`pref.shortcutsReset`.
- **Plugin API 7 -> 9**: API 8 shipped libraries, API 9 host-proxied HTTPS GET/HEAD to named hosts;
  `image.data` for read-only image inspection.
- **`board.*` 25 -> 31**; **`collab.*` 22 -> 23** (`collab.serverFiles`); locales stay **27**;
  design-review rules **26**, presets **3**; camera raw **21**; prototype enums stay 10/11/8/13.
- **Images 8 -> 11** extensions (adds HEIC, HEIF, AVIF) and **video fills** (MP4/MOV/M4V, H.264).
- Templates unchanged: 8 design starters (icon set now 54 icons), 5 board templates, 5 example
  documents, 4 example plugins.

## Control/auth: AGENTS-IMPACT

- The launcher's agents port is now the suite's **agents channel** (`craft_automation::agents::
  AgentLink`): a persistent owner-only token (`agent-control.token`), published with its port in
  `agent-connection.json`, and a **challenge handshake** (`auth.challenge` -> `auth {proof}`) or
  `auth {token}`; the token never crosses the wire. Requests <=1 MiB, replies <=8 MiB; confined to
  the agent folders (Preferences, else `Documents/ArtCraft/Agents/FigCraft`).
- A window started with `--control` has **no** agents channel; a Nightly never listens. The old
  `mcp --attach PORT` route still works against `--control` but is **deprecated**.
- `pref.agents {controlPort, readRoot, writeRoot, whenAppClosed, allowedServers}` is new; only a
  person changes it (a confined request is refused). Agents reach no collaboration server unless
  one is allowed there; `--automation-allow-server` now permits join, publish, share and reconnect.
- New control method `agent.folders`; new MCP tool `agent_folders`; `figcraft-cli mcp` reads
  `agent-connection.json` and signs in. A 0.19-era MCP config with only `["mcp"]` now fails unless
  the launcher switch is on, because headless requires both automation roots.
- The desktop app itself accepts `--automation-allow-server` (with a root) and `--fresh`.

## Capability text added / corrected

- Added: in-app Agent tab (subscription CLIs or API keys, same MCP tools, Ask/Auto permissions,
  five skills, chat history, variants, self-review screenshots); keyframe motion (10 commands,
  15 properties, 12 easing presets plus bezier/spring, per-page timeline); video fills; HEIC/HEIF
  and AVIF; Adobe XD import; prototype-to-HTML export; app-project export layouts; icon libraries;
  image vectorize; Edit in PhotoCraft; custom shortcuts; session restore and file-watch refresh;
  team lists/workspaces and team libraries; plugin libraries/network/image reads; `inspect.contrast`;
  `text.calculate`; `text.usedFonts`; `wordBreak`; `layout.fixSweep`; `library.relink`;
  `board.mindMapLayout`/`Outline`/`Move`; board link cards, ink lasso, saved pens, stroke/point
  eraser, code-block line gutter, table row/column sizing; CLI `diff`; CLI shipped in the bundle.
- Corrected: video and HEIC are no longer "missing formats" (WebM/HEVC/audio still are); board code
  blocks now have a line-number gutter; mind maps now grow left/both and can be org charts with an
  outline, though `+` handles and drag-to-detach remain missing; `mcp --attach` is deprecated;
  the agents token model changed from first-request token to challenge handshake on a separate
  channel; the CLI release asset is 102.0 MB, not 97.0 MB, and the app ships the CLI anyway.
- Carried forward after a path check: frames/shapes/text/vector/components/boards/prototyping/
  Developer Mode core prose, `.figcraft` member layout (now with compact records and streaming
  save), design review, design context, asset handoff, visual compare, screen-size versions,
  live-session command groups, server subcommands, verification-protocol steps.

## Method

- 769 files, +67,688/-5,312 from `git diff v0.19.0..HEAD`. Counts re-extracted with the commands in
  `evidence.md` §5 and checked live with the bundled `figcraft-cli`: `commands --json` (716),
  `--version`, and a headless MCP `initialize`/`tools/list`/`resources/list`/`prompts/list` probe
  (25 tools, 3 resources, 2 templates, 8 prompts, protocol 2025-06-18). No GUI was launched.
- Installed bundle read through `Info.plist` and `--version`; `figcraft-cli` was run from
  `Contents/MacOS` for version/catalog/MCP probes. The separate CLI zip was not downloaded; its
  size and SHA-256 come from the release's `SHA256SUMS.txt`.
- Every repo-relative path cited in `SKILL.md`, `evidence.md` and `references/` was re-resolved
  against this clone. No machine-local absolute paths appear in the outputs; only repo-relative
  paths and `/Applications/FigCraft.app` are named.

## Unchanged

- `.figcraft` logical member layout and save semantics (now compact/streaming internally);
  `.fig`/REST/Sketch/Penpot import behaviour; 27 locales; 3 resources + 2 templates; 8 prompts;
  23 `collab.*` commands (22 unchanged); 8 design templates; 5 board templates; 5 examples; 4 example plugins;
  prototype enums (10/11/8/13); design-review 26 rules / 3 presets; 200-layer asset handoff cap.
- Verification-protocol discipline and the "no GUI-blind clicking" cautions.

## Known gap in this round

- Pin-and-verify refresh, not a new deep audit: no GUI run, no build, no live `--control` or agents
  socket, and no CLI zip download. `.fig`/`.xd`/Sketch/Penpot/REST fidelity remains best-effort and
  unproven on real files. The agents channel, the in-app agent and video playback were verified in
  code/docs, not exercised. Motion quality and design-review scores are unmeasured.
