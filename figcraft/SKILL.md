---
name: figcraft
description: >-
  FigCraft is an open-source, offline interface-design, prototyping and whiteboard app
  (a clean-room Figma Design reimplementation): frames, auto layout, components, styles, variables,
  vector networks, prototyping, keyframe motion, video fills, boards, a design audit,
  plus a built-in AI agent, MCP and a control channel. Trigger it whenever the user mentions
  FigCraft or a `.figcraft` file, asks what it can or cannot do, which formats it opens or writes,
  how to script, automate, batch or drive it headlessly (figcraft-cli, MCP, the control/agents
  channel, the launcher's switch), wants assets prepared, output verified, a build
  compared with its frame, or a design audited for AI-slop tells — and when the job is
  unnamed: "make a mockup", "design a screen", "build a design system", "export frames to
  PNG/PDF/SVG/HTML", "open this .fig/.xd file", "audit this design". Do not guess from Figma
  knowledge — it is not Figma and runs no Figma plugins.
---

**Audit basis.** Refreshed **2026-12-10** against tag **v0.20.0**, commit
**`7caa0f2a188a0ce83e7d50562dfff50d81705d20`** (`git rev-parse HEAD`, released 2026-12-06). The
installed bundle is `/Applications/FigCraft.app` version 0.20.0 (bundle identifier
`ai.storyteller.figcraft`), and its binary prints `FigCraft 0.20.0
(7caa0f2a188a0ce83e7d50562dfff50d81705d20)` for `--version`, which returns before any window is
created. The bundle now also ships a `figcraft-cli` executable beside the app binary, which prints
`figcraft-cli 0.20.0`; no separate download is needed. The previous release this skill described
was **v0.19.0** (`929ccc1e7596bedc6f93b7b1496ec045648ecfc7`).

**v0.19.0 → v0.20.0 delta.** `git diff --shortstat v0.19.0..HEAD` changes **769 files**
(+67,688/−5,312). Command specs **670 → 716** registered (671 → 717 textual `spec!(` sites; one is
the macro's doc comment; 501 → 529 in `crates/engine/src/cmd/`), confirmed live by
`figcraft-cli commands --json` (716 entries); the generated checklist (2026-12-04) still says 715,
one behind the tag. Menu checklist **215 / 215 → 217 / 217**. MCP tools **24 → 25**
(`agent_folders`), prompts stay **8**, resources **3 + 2** templates; app control methods **18 →
19** (`agent.folders`); CLI subcommands **10 → 11** (`diff`); keymap **167 → 169** rows (48
gestures, 12 groups); plugin API **7 → 9** (shipped libraries, web reads); `board.*` **25 → 31**
and `collab.*` **22 → 23** (`collab.serverFiles`); locales stay **27**. Feature families this tag:
a **built-in AI agent** (Agent tab, `crates/agent`, `docs/harness.md`), **keyframe motion**
(10 `motion.*` commands), **video fills** (MP4/MOV/M4V H.264), **HEIC/HEIF and AVIF** images,
**Adobe XD** import, **prototype-to-HTML** export, **app-project export layouts**
(flutter/ios/android), **icon libraries**, **custom keyboard shortcuts**, **image vectorize**,
**session restore**, **team workspaces** on the server, plugin libraries/network reads, and a
**token-authenticated agents channel with a challenge handshake** separate from `--control`.

**Verify against your installed version** — the ArtCraft Launcher auto-updates, so a newer build
may differ; every headline count was re-measured at this tag, and the measurement method for each
count is in `evidence.md`. Operational detail for larger jobs is in
`references/automation-surfaces.md`.

# FigCraft

## Overview

FigCraft is a native, offline interface-design and prototyping app written entirely in Rust
(egui/eframe UI, tiny-skia CPU renderer, no Electron), built clean-room from public documentation
and observed behaviour against Figma Design (`README.md`, `docs/target-app-parity.md`). It is
**alpha**: the README status line estimates **~49%** of the way to replacing proprietary tools for
real work, while the measured table still says **~53% ready**, **~85% feature breadth** and
**~94% core-editor breadth** (last reviewed 2026-11-15, not re-measured; `docs/target-app-parity.md`
› Headline). It runs on macOS, Windows, Linux, FreeBSD and in the browser via WebAssembly; source is
GitHub `storytold/figcraft`, MIT OR Apache-2.0. Every user-visible action is a command in one
registry — **716 registered specs** (529 in `crates/engine/src/cmd/`) — covering the catalogued menu
tree (`crates/engine/src/cmd.rs` `spec!`, `crates/engine/src/catalog.rs`) and dispatched identically
by the UI, CLI, control channel, agents channel, MCP server, in-app agent and plugins.

## Capabilities (verified)

**Model and editing**
- Frames, groups, sections, mask groups, rectangles (squircle and notched corners), ellipses with
  arc/ring handles, polygons, stars, lines, text, vector networks, boolean groups (with corner
  radius and smoothing), components, sets, instances, slots, slices and board objects
  (`crates/doc/src/node.rs` `NodeKind`, `crates/doc/src/props.rs`).
- **Auto layout**: flow, wrap and grid with fixed/hug/`fr` tracks, spans, padding, gaps,
  Hug/Fill/Fixed sizing, min/max sizes, absolute children, baseline cross-align and `contentAlign`;
  **Tidy sweep** rounds gaps/padding and returns stray absolute layers to the flow (`layout.fixSweep`,
  `layout.detachAbsolutes`; `crates/layout/src/lib.rs`, `crates/engine/src/cmd/layout/sweep.rs`).
  **Suggest auto layout** splits a frame into rows/columns or a grid (`crates/engine/src/cmd/structure/suggest.rs`).
- **Vector networks**: Pen/Pencil, vector edit mode (bend, paint bucket, lasso, cut, eraser), shape
  builder, editable booleans, per-point radius/handles/caps/joins, variable-width strokes, outline
  stroke, dashes, per-side strokes, stretch and scatter brushes with pen pressure, text on a path,
  pattern fills and per-region fills (`crates/engine/src/canvas/vectoredit/`, `crates/pathops/src/`,
  `crates/doc/src/vector.rs`).
- **Text**: in-place editing, mixed styles, auto width/height with max lines, truncation, variable
  font axes, OpenType features, superscript/subscript per range, lists, bidi/RTL, HarfRust shaping,
  missing-font stand-ins and downloads, per-layer `wordBreak` (`normal`|`keepAll`) for Korean,
  math replacement (`text.calculate`), font records (`text.usedFonts`) and JIS X 4051 kinsoku
  (`crates/engine/src/cmd/text.rs`, `crates/doc/src/text.rs`, `crates/engine/src/fonts.rs`,
  `crates/text/src/breaks.rs`).
- **Paint and effects**: solid and linear/radial/angular/diamond gradients, image fills with
  adjustments, crop, pattern fills, blend modes, inner/drop shadows, uniform and progressive blur,
  noise, texture, **glass**, masks and LCH/OKLCH colour; sRGB or Display P3 documents
  (`crates/render/src/{glass,backdrop,images}.rs`, `crates/color/src/lib.rs`).
- **Image assets**: place/drop/open PNG, JPEG, WebP, GIF, TIFF, BMP, **HEIC/HEIF**, **AVIF** and
  21 camera-raw extensions, developed once to a stored picture; **video fills** from MP4/MOV/M4V
  with H.264, stored as the file, first frame on canvas/exports, played muted and looping in the
  presenter (`crates/format/src/{raw,video,image_store}.rs`, `crates/engine/src/cmd/file/load.rs`).
  **Vectorize** traces image fills into editable vector layers, one per colour (`image.vectorize`).
  **Edit in PhotoCraft** hands an image fill to PhotoCraft and syncs saves back
  (`image.editInPhotoCraft`, `image.syncEdits`).
- **Components and design systems**: mains, instances with overrides, sets and variants, boolean/
  text/instance-swap/slot properties with an Edit-property window, styles, variables
  (colour/number/string/boolean) with modes, aliases, scopes and bindings, JSON and DTCG import,
  JSON/CSS/Tailwind/Dart/DTCG/**Uno** export, local libraries and relinking REST-imported instances
  (`crates/engine/src/assets/library_relink.rs`, `crates/format/src/dtcg.rs`,
  `crates/engine/src/cmd/variables_io.rs`, `docs/components-parity.md`).
- **Design review** (deterministic): `design.audit` reports AI-generated UI tells against **26
  rules** and **3 presets** (recommended, strict, accessibility), `design.fix` repairs the
  `fixable` findings in one undo step, `design.assert` is a read-only CI gate, `design.configure`
  stores the file's rules; `inspect.contrast` gives the WCAG ratio of a fill against what is
  behind it (`crates/engine/src/design/`, `crates/engine/src/design/contrast.rs`,
  `crates/doc/src/design_review.rs`).
- **Motion** (new): a per-page timeline (duration, fps, loop) with keyframe tracks for position,
  scale, rotation, width, height, opacity, corner radius, fill/stroke/weight, shadows and layer
  blur; clips (slide/fade/scale/rotate/resize, in/out/custom) with delay, duration, repeat and
  yoyo; 12 easing presets plus bezier and spring; playback over the canvas preview only. Every edit
  is one undo step (`crates/engine/src/cmd/animation.rs`, `crates/doc/src/anim/motion/`,
  `crates/ui-egui/src/motion/`). Exporting the animation, playing it in the prototype player and
  Smart Animate from two states are **not implemented** (`docs/target-app-parity.md` › 10).
- **Boards**: `file.newBoard`; **31 `board.*` commands**: stickies, 23 shapes, connectors
  (straight/elbow/curved, re-attachable, reshapeable, elbows route around obstacles), code blocks
  with a line-number gutter and 16 languages, mind maps that grow right/left/both or as a top-down
  org chart, an outline panel to reorder topics, **link cards**, ink pens/lasso and stroke/point
  erasers, stamps, labels, tables with per-column/row sizing, five templates, timer/voting and
  plugin widgets (`crates/engine/src/boards/`, `crates/doc/src/board*.rs`, `docs/boards-parity.md`).
- **Prototyping**: 10 trigger kinds, 11 actions, 8 transitions, 13 easings/springs, flows,
  presentation with device frames, touch support, a preview pane that can pop out into its own OS
  window, and **HTML export** of a page's click-through prototype as one offline file
  (`crates/doc/src/proto.rs`, `crates/engine/src/cmd/file/export_html.rs`, `crates/ui-egui/src/present.rs`).
- **Handoff / Developer Mode**: ready-for-dev status, Changed detection, annotations, measurements,
  inspect-only canvas, generated code for CSS/HTML/React/Vue/Leptos/SwiftUI/Compose/ArkUI/Flutter/
  Uno C#, code connect per language, design context, asset handoff and visual compare
  (`crates/engine/src/dev/`, `docs/dev-mode-parity.md`).
- **In-file review**: comment threads, named versions, branches with review/merge, and a message
  bell in the tab bar (`crates/doc/src/comments.rs`, `crates/engine/src/sharing/branches.rs`,
  `crates/ui-egui/src/notices.rs`).
- **In-app AI agent** (new): an Agent tab in the left rail runs an external model — a signed-in
  Claude Code / Codex / OpenCode CLI, or an API key for Anthropic, OpenAI, OpenCode Go/Zen,
  OpenRouter, DeepSeek, Ollama or LM Studio — over the same MCP tools, with Ask/Auto permission
  modes, skills, selection/@ context, screenshots, variants and chat history
  (`crates/agent/`, `crates/ui-egui/src/chat.rs`, `docs/harness.md`). It is not in the browser build.

**Formats it opens (verified in code)**
- `.figcraft` — native zip, or a bare `document.json` (`crates/format/src/lib.rs`).
- `.json` — FigCraft document JSON or the Figma REST API file response, with optional local
  variables JSON and an `images/<imageRef>.*` folder (`crates/format/src/rest.rs`,
  `crates/engine/src/cmd/file/load.rs`).
- `.fig` and FigJam `.jam` — best-effort import (decode via craft-libs `craft-fig`); an import
  report lists what changed (`crates/format/src/fig.rs`). `.fig`/`.jam` are offered under macOS
  Open With (`packaging/macos/Info.plist.in`).
- **`.sketch`** (Sketch 48+) and **`.penpot`** (Penpot 2.x ZIP), best effort; **`.xd`** (Adobe XD)
  is new and best effort (artboards, groups, shapes, paths, fills, strokes, shadows, blurs, clip
  paths, images, styled text; components and prototype links are not read yet)
  (`crates/format/src/{sketch,penpot,xd}.rs`, `docs/file-format-parity.md`).
- `.svg` — imported as an editable frame whose drawing scales with its frame
  (`crates/svg/src/lib.rs`, `crates/svg/src/import.rs`).
- Images: PNG, JPEG, WebP, animated GIF, BMP, TIFF, **HEIC/HEIF**, **AVIF**, plus **21 camera-raw
  extensions** (`crates/format/src/raw.rs` `EXTENSIONS`). **Video fills**: `.mp4`, `.mov`, `.m4v`
  with an H.264 track (`crates/format/src/video.rs` `EXTENSIONS`). HEIC/AVIF and video are
  desktop-only in the browser build (`crates/format/src/video_web.rs`).
- PDF is **export-only**; there is no PDF import and no WebM, HEVC/VP9 or audio playback
  (`docs/gaps.md` 12, `docs/file-format-parity.md`).

**Formats it writes**
- `.figcraft` — native zip: `document.json` (may use compact `mirror`/`vectors` delta records, still
  legacy-readable), `images/<sha256>`, optional `thumbnail.png`, `versions/`, `branches/`,
  `library/`; staging file plus one atomic rename, streaming save, lazy image loading (`crates/format/src/lib.rs`,
  `crates/format/src/{streaming_save,version_store,image_store}.rs` and `crates/format/src/compact/`).
- `.svg`, `.png`, `.jpg`/`.jpeg`, `.webp`, `.pdf`, `.xml` (Android Vector Drawable) and `.fig`
  (`crates/doc/src/props.rs` `ExportFormat::from_ext`, `apps/figcraft-cli/src/files.rs`); `.pdf` is
  one page per top-level frame, selectable text, links, bleed/crop marks and naive CMYK
  (`crates/pdf/src/lib.rs`, `docs/cli.md`).
- **`.penpot`** — offline Penpot 2.x archive export (`file.export {format: "penpot"}`,
  `figcraft-cli export --format penpot`; `crates/format/src/penpot.rs`).
- **`.html`** — a page's prototype as one self-contained offline file: each visible top-level frame
  as an image, click interactions (navigate/back/URL) as links; other triggers, overlays, scrolling,
  variables and transitions are left out with warnings (`file.exportPrototypeHtml`,
  `crates/engine/src/cmd/file/export_html.rs`).
- **App-project layouts** — `figcraft-cli export --layout flutter|ios|android` (or
  `file.exportLayers {layout}`) writes PNGs into `2.0x`/`3.0x` folders, an `.imageset` with `Contents.json`,
  or `drawable-mdpi` … `-xxxhdpi` (`crates/engine/src/cmd/file/app_layout.rs`).
- `.json` — FigCraft JSON is written by `figcraft-cli convert`/`run --out`, **not** by the app's
  Save; design tokens by `variable.export` (`crates/engine/src/cmd/file/save.rs`,
  `crates/format/src/dtcg.rs`).
- `--strict` on `export`/`convert`/`run --out` writes nothing and exits 1 when a `.fig`, `.penpot`
  or XML writer would omit or change content (`apps/figcraft-cli/src/args.rs`,
  `docs/file-format-parity.md`).

**Automation surfaces (re-measured at this tag; live counts below)**
- **`figcraft-cli`** — headless engine with **11 subcommands**: `info`, **`diff`** (new), `export`,
  `convert`, `render`, `run`, `commands`, `mcp`, `plugin publish`, `connect publish`, `perf`
  (`apps/figcraft-cli/src/{args,diff}.rs`, `docs/cli.md`). It is **inside the app bundle**, beside
  the app binary. New flags: `export --layout flat|flutter|ios|android`,
  `mcp --when-closed launch|headless|error`; `mcp --attach` is **deprecated**.
  `figcraft-cli commands --json` is the live command catalog (716 entries at this tag).
- **`diff`** compares two files by kind (layers, fills, strokes, effects, interactions, variables,
  styles, collections, images, comments) and exits 1 when a count differs — the cheapest
  round-trip check (`apps/figcraft-cli/src/diff.rs`).
- **Control channel** — `figcraft --control <port>`, loopback-only, newline-delimited JSON, **19
  methods**: `engine.execute`, `engine.commands`, `events.poll`, `document.inspect`, `node.get`,
  `ui.inspect`, `ui.pointer`, `ui.key`, `ui.type`, `ui.input`, `ui.menu.invoke`, `ui.set`,
  `ui.screenshot`, `ui.render`, `window.new`, `window.list`, `window.focus`, `agent.folders`, `app.quit`
  (`crates/ui-egui/src/control.rs`, `apps/figcraft/src/control_server.rs`,
  `docs/control-protocol.md`). `--control` authenticates with a per-launch random token in
  `<settings folder>/control/<port>.token` (or `FIGCRAFT_CONTROL_TOKEN`, at least 32 characters).
- **Agents channel** (new) — the suite's `craft_automation::agents::AgentLink`: a second loopback
  channel served while the ArtCraft Launcher's agents switch names FigCraft, with a persistent
  owner-only token (`<settings folder>/agent-control.token`) named with the port in
  `agent-connection.json`, and a **challenge handshake** (`auth.challenge`/`auth`) or
  `auth {token}`; requests ≤1 MiB, replies ≤8 MiB, confined to the agent folders
  (`apps/figcraft/src/agents.rs`, `crates/ui-egui/src/agents.rs`, `crates/mcp/src/backend.rs`).
  A window started with `--control` has no agents channel.
- **MCP server** — `figcraft-cli mcp` (**routes to the open app while the launcher's agents switch
  allows it**, else headless), `mcp --headless`, or the deprecated `mcp --attach <port>`;
  **25 tools** (the previous 24 plus `agent_folders`), **3 resources + 2 templates**, **8 prompts**
  (`crates/mcp/src/{tools,resources,prompts}.rs`, `docs/mcp.md`). `list_commands` takes
  `brief: true` for a compact catalog; `export` is now correctly marked non-read-only.
- **In-app agent** — the Agent tab uses `figcraft_mcp::tool_definitions` through a UI-thread
  bridge; subscription CLIs get an ephemeral loopback MCP endpoint (`crates/agent/src/mcp_http.rs`,
  `docs/harness.md`).
- **Web page API** — `window.figcraft` with `?control` or a `data-control` canvas: `request`,
  `execute`, `commands`, `docInspect`, `uiInspect`, `screenshot`, `inspect`, `openFile`,
  `captureDownloads`, `files`, `readFile` (`apps/figcraft-web/src/api.rs`).
- **Live sessions from a script** — **23 `collab.*` commands**, including new
  `collab.serverFiles`; off-loopback hosts serve pinned TLS with a per-session Ed25519 certificate
  (`crates/collab-net/src/cert.rs`, `docs/collab-protocol.md`).
- **Plugins** — sandboxed WebAssembly (wasmi, metered; no filesystem, sockets, clock or randomness in the sandbox); **API version 9** adds
  shipped libraries (8) and host-proxied HTTPS `GET`/`HEAD` to manifest-named hosts (9); read-only
  `image.data` lets a plugin inspect an image's original bytes (`crates/plugin/src/manifest.rs`,
  `docs/plugins.md`).
- **Templates** — eight design starters (the icon set has 54 icons), five board templates and five
  example documents, four example plugins (`crates/engine/src/content/templates.rs`,
  `crates/engine/src/boards/board_templates.rs`, `examples/`, `plugins/examples/`).
- **Custom shortcuts** — `pref.shortcut {id, keys?, reset?, replace?}` and
  `pref.shortcutsReset` rebind any command; the Keyboard shortcuts panel edits the same preferences
  (`crates/engine/src/keymap/custom.rs`).

**Platform and runtime facts**
- WebAssembly build: **yes**. The browser build joins live sessions but cannot host local-network
  ones, keeps one window, has no system fonts/accessibility tree, no in-app Agent tab, no
  HEIC/AVIF/video decode and no camera-raw development (`crates/format/Cargo.toml`,
  `crates/format/src/{penpot_web,sketch_web,video_web}.rs`, `docs/harness.md` › Browser build).
- Releases package macOS universal, Windows x64/x86/arm64, Linux (AppImage, deb, rpm, Flatpak,
  tarball), FreeBSD 15.1+ and web; macOS also installs with `brew install --cask figcraft`
  (`packaging/`, `README.md`).
- **Session restore**: the desktop app reopens its windows and tabs (per-file watcher keeps saved
  files in sync across instances when a tab has no local edits); `--fresh` starts without the last
  session (`apps/figcraft/src/{args,file_watch}.rs`, `crates/engine/src/restore.rs`,
  `crates/ui-egui/src/restore.rs`).
- Accessibility: AccessKit names/roles on desktop, F6 cycles regions, reduced motion honoured; a
  browser `#present=` link is view-only (`crates/ui-egui/src/{a11y,view_only}.rs`).
- One process shows several **windows**, each with tabs and panels; first run opens the home
  screen (Recents, Online, Templates) (`crates/ui-egui/src/{windows,home}.rs`).
- Shared code is pinned to one `storytold/craft-libs` rev
  (`d45308b704a4c60e3538c38294b911ba6fa514f0`): `craft-fig`, `craft-figcraft-format`, `craft-svg`,
  `craft-pdf`, `craft-penpot`, `craft-sketch`, `craft-zip`, `craft-figma-rest`, `craft-raw`,
  `craft-develop`, `craft-control` (agents feature), `craft-automation` (AgentLink/auth),
  `craft-image-codecs` (HEIF/AVIF), `craft-video`/`craft-media` and `craft-web-api` (`Cargo.toml`).

## Known limitations and not-implemented

**Partial** means it exists but is visibly incomplete; the rest are **not implemented** or **claimed
only**. Treat these as hard constraints.

- **No real-Figma-file validation.** Every `.fig` corpus is synthetic; import/export stay "best
  effort" and nothing has been checked against representative real documents (`docs/gaps.md` 1, 3).
- **No Figma plugin compatibility.** FigCraft runs its own WASM plugins (API 9), not JavaScript
  Figma plugins; there is no public catalogue and no accounts (`docs/plugins.md`, `docs/gaps.md` 6).
- **No generative media features** (image generation, AI fills). The new in-app Agent tab is an assistant that drives the same
  commands (and needs an external model); it is not an image generator, and it is absent in the
  browser. `design.audit` remains a deterministic rule engine, not a taste oracle
  (`docs/harness.md`, `docs/gaps.md` 11).
- **No spell check** (`docs/gaps.md` 11).
- **Missing formats:** PDF import, WebM and HEVC/VP9 video, audio, `.jam` export, `.deck` export.
  Camera raw, HEIC/AVIF and video are desktop-only (`docs/file-format-parity.md`).
- **Video fills are narrow:** H.264 only, first frame everywhere except the presenter/preview,
  no sound, no play/scrub controls, no autoplay/loop/mute options, no media triggers or actions,
  and `.fig` does not carry video fills (`crates/format/src/video.rs`, `docs/gaps.md` 12).
- **Motion is preview-only:** no animation export, no animation in the prototype player or on
  interactions, no effects/gradients/text animation, no Smart Animate from two states, no
  frame-rate readout (`docs/target-app-parity.md` › 10).
- **Boards are still partial:** mind-map `+` handles and drag-to-detach gestures are missing,
  board music/audio/huddles and washi tape are missing, board image cropping and `.jam` export are
  missing; board widgets are now supported (`docs/boards-parity.md`, `docs/gaps.md` 24).
- **Design review is bounded:** `design.audit`/`fix` stop at a node `limit` (default 50,000) and
  report `truncated`; `design.assert` fails when it could not check a requested rule; findings
  marked `fixable: false` need judgment (`crates/engine/src/design/`).
- **Screen-size versions are explicit only:** no breakpoints are stored or inferred
  (`responsive.list`, `design_context`; `docs/dev-mode-parity.md`).
- **Multiplayer is a preview:** live sessions, cursors, chat, spotlight, per-person undo,
  shared branches, a self-hosted `figcraft-server`, team lists/workspaces and team libraries, but
  **no accounts and no teams**; a join-code share is plain `ws://` (only an off-loopback host serves
  pinned TLS), and the server stores files unencrypted (`README.md` › Privacy, `docs/collab-protocol.md`).
- **Prototype tail:** no media triggers/actions; controller buttons are read on Windows and in the
  browser but not on macOS, Linux or FreeBSD (`docs/prototyping-parity.md`).
- **Developer Mode tail:** third-party integrations are absent; the VS Code extension is out of
  scope because MCP/control already serve editors; Uno components/variants/code connect and Uno
  variable export landed, but layer code reading the variables' theme resources and Uno wrapping
  layouts are still missing (`docs/dev-mode-parity.md`, `docs/gaps.md` 16).
- **CPU canvas, sRGB screen:** Display P3 documents show sRGB-clipped with a gamut warning and
  soft-proof striping (`docs/hardware-parity.md`).
- **Export limits:** SVG and PDF refuse a tree deeper than 256 descendant levels rather than
  writing an incomplete file; PDF `--cmyk` is naive; SVG, PDF and XML are always sRGB; JPG quality
  and `colorProfile` have no CLI flag (use `file.export`/MCP `export`); `--strict` covers `.fig`,
  `.penpot` and XML (`docs/file-format-parity.md`).
- **Screen readers have never been run** against the app; the browser build has no accessibility
  tree (`docs/gaps.md` 22, 8).
- **Localization status is claimed, not verified here:** **27 catalogs** in
  `crates/ui-egui/locales/`; quality is not measured (`docs/localization-parity.md`).
- **Menu-breadth numbers drift:** `docs/parity-checklist.md` (generated 2026-12-04) says **217 /
  217** and **715 commands**; the tag registers **716** and `docs/target-app-parity.md` › Headline
  still says 212 / 212. Re-run `cargo xtask parity` for a live total.
- **Hand-editing `.figcraft` is a last resort, more so now:** reading is lenient, a newer format
  version is refused, `document.json` can hold compact mirror/vector records, and versions may be
  stored compressed. Prefer commands (`crates/format/src/compact/`, `crates/format/src/version_store.rs`).
- **Agents channel limits:** it exists only while the launcher's switch names FigCraft, never in a
  `--control` window or a Nightly; it accepts 1 MiB requests and returns 8 MiB, so pass large
  images by path in an agent folder (`docs/control-protocol.md`, `docs/mcp.md`).

## How to operate

**Launch.** Installed app: `/Applications/FigCraft.app` (bundle `ai.storyteller.figcraft`);
`open -a FigCraft [file.figcraft]` opens a file. The bundle declares the `figcraft` document type,
SVG, Sketch, `.fig`/`.jam` and image types, and the `figcraft://` URL scheme
(`packaging/macos/Info.plist.in`). To pass flags, run the binary inside the bundle:

```sh
"/Applications/FigCraft.app/Contents/MacOS/FigCraft" --control 7979 WORK/project/app.figcraft
"/Applications/FigCraft.app/Contents/MacOS/FigCraft" --control 7979 \
    --automation-read-root WORK/project --automation-write-root WORK/project/out
"/Applications/FigCraft.app/Contents/MacOS/FigCraft" --fresh
```

`--control <port>` starts the loopback JSON-lines control server (or set `FIGCRAFT_CONTROL_PORT`);
its per-launch token is written to the settings folder, and every connection must send it on its
first request. `--automation-read-root` / `--automation-write-root` (repeatable) confine every file
the channel and windows may read or write; `--automation-allow-server <ws://|wss://…>` (repeatable,
requires a root) lets a confined window join, publish to and reconnect on that server. Any unknown
option — including a mistyped root flag — stops the app at startup (`apps/figcraft/src/args.rs`).
`--fresh` starts without last session's windows and tabs. An invite link (`figcraft://join?…`) or a
`file://` URL on the command line opens or joins it.

### Getting the CLI (the app bundle ships it)

The launcher installs `FigCraft.app`, and since v0.20.0 the bundle **also ships the CLI** in its
`MacOS` folder (241 MB; `packaging/macos/package.sh`). Use it directly:

```sh
CLI="/Applications/FigCraft.app/Contents/MacOS/figcraft-cli"
"$CLI" --version            # figcraft-cli 0.20.0
```

Find it, in this order:

1. **In the bundle** — the `figcraft-cli` in `/Applications/FigCraft.app`'s `MacOS` folder. This
   is the version matched to the app; prefer it.
2. **On `PATH`** — `command -v figcraft-cli`. A different version means the CLI and app have
   drifted; re-read *Verify against your installed version* before trusting ids.
3. **From the release** — the universal zip is still published as
   `figcraft-cli-0.20.0-macos-universal.zip`, **102.0 MB** (106,934,503 bytes), SHA-256
   `18afa7cce8e246f7c4e243cb190f4238d6cf29cb74e49a9e9dde4afad6e589bd` (`SHA256SUMS.txt`), at
   `https://github.com/storytold/figcraft/releases/download/v0.20.0/figcraft-cli-0.20.0-macos-universal.zip`.
   Verify the checksum, then install to `~/.local/bin` (never `sudo` into `/usr/local`, never
   unzip into `/Applications`).

On Linux the AppImage bundles it: `FigCraft.AppImage cli <args>`. Building from source
(`cargo install --path apps/figcraft-cli --locked`) is a developer path only.

**CLI surface** (verified in `apps/figcraft-cli/src/args.rs`, `docs/cli.md`):

```sh
figcraft-cli info app.figcraft [--json]                 # + missingFonts per file
figcraft-cli diff a.figcraft b.figcraft [--json]        # round-trip check; exit 1 on a count change
figcraft-cli export app.figcraft -o exports/ --scale 2  # one file per top-level frame
figcraft-cli export app.figcraft -o icons/ --layout ios # .imageset folders for an app project
figcraft-cli export app.figcraft -o hero.svg --node "Hero"
figcraft-cli export app.figcraft -o out.fig --strict    # fail instead of omitting content
figcraft-cli convert in.xd out.figcraft [--strict]      # .xd is new; both ways
figcraft-cli render app.figcraft -o page.png --scale 2  # png, jpg or webp out
figcraft-cli run build.json --in base.figcraft --out result.figcraft
figcraft-cli commands --json [--filter autoLayout]      # live catalog
figcraft-cli mcp --automation-read-root IN --automation-write-root OUT
```

Every subcommand takes `--no-system-fonts` (or `FIGCRAFT_NO_SYSTEM_FONTS=1`). Exit codes: bad
arguments 2, failures 1, success 0 (`--help`/`-h` 0). `--scale` ≤64; pages shrink to fit 16384 px
on `render`; PDF bleed ≤2 in. `--layout` takes a folder and conflicts with `--format`/`--scale`,
writing at most 1,000 files. `--vd-compat` chooses Android Vector Drawable approximation
(`bestEffort` default, `exact`, `ignore`). `mcp --headless` needs both automation roots;
`mcp --when-closed` overrides the app preference while agents may use FigCraft but it is closed.
The CLI has **no** colour-profile or JPG-quality flag: use `run` with
`file.export {colorProfile, quality}` or MCP `export`.

**Commands validate, they do not coerce.** Unknown parameter names are refused rather than ignored
(`crates/engine/src/cmd.rs` `refuse_unknown_params`), a fractional `index` or invalid `dashes` is an
error, and a motion value that does not fit its property is refused — read the error instead of
assuming the edit landed.

**Document model.** One process shows several **windows**, each with its own **tabs**, panels and
canvas; a first run opens the **home screen** (Recents, Online, Templates, search). Files are
documents with pages and per-tab unsaved changes. A `.figcraft` also carries a **kind**: `design`
(default) or `board` (`crates/doc/src/board.rs` `FileKind`). Boards get a bottom toolbar, no Design
panel by default and a contextual bar above the selection, and refuse prototyping/Developer Mode;
design files refuse the `board.*` commands.

**Round trip.** Open (`.figcraft` / `.json` / `.fig` / `.jam` / `.sketch` / `.penpot` / `.xd` /
`.svg` / image or camera raw; a video is placed as an image fill) → edit (UI, CLI `run`, control channel, agents channel, MCP) →
**Save** (`.figcraft`, atomic staging + rename) → export (PNG/JPG/WebP/SVG/PDF/XML/HTML, `.fig`,
`.penpot`, app-project folders). Saving is never in-place over an imported `.fig`; `pref.autoSave`
auto-saves files that have a path. A saved file refreshed by another process reloads only when the
tab has no local edits; conflicting edits stay unsaved and Save refuses to overwrite a file changed
elsewhere (`file.refresh`, `apps/figcraft/src/file_watch.rs`).

**Keyboard shortcuts**: do not invent them. The machine-readable list is `figcraft-cli commands
--json` (each command's `shortcut`) or MCP `list_commands`, generated from
`crates/engine/src/keymap.rs` — **169 `k(` binding rows in 12 groups** plus **48 gesture rows**.
Users can rebind with the Keyboard shortcuts panel or `pref.shortcut`; read the *current* binding
from the catalog rather than assuming the default. `docs/ui-parity.md` tracks the documented rows
and drift. Board bindings include Q sticky, B shapes, X connector, M marker, U highlighter,
E eraser, W stamp, `` ` `` code block, Cmd/Ctrl+Enter mind-map child, Shift+Cmd/Ctrl+Enter
sibling/next sticky.

## Working with an AI agent

What an agent can legitimately do:

- **Drive it headlessly.** `figcraft-cli run` a JSON array (or `.jsonl`) of
  `{"command": id, "params": {…}}`; `{"$step": n}` resolves to the `id` from step `n`'s result, and
  steps can be **named with `as` and referenced with `$ref`** (with paths in `field`). Scripts are
  **all-or-nothing and one undo step**; a failed step names itself, prints `"rolledBack": true` and
  exits 1 having written nothing (`apps/figcraft-cli/src/lib.rs`).
- **Drive the running app** so the user watches. Preferred: plain `figcraft-cli mcp` while the
  ArtCraft Launcher's *Settings › AI agents* switch names FigCraft — each call goes to the open
  window through `agent-connection.json` and the **challenge handshake** (no port or token in the
  client config), and *When FigCraft is closed* (or `--when-closed`) decides whether to start it,
  go headless, or fail. Legacy: start with `--control PORT` and attach with
  `figcraft-cli mcp --attach PORT` (**deprecated**) using the per-launch token file.
- **Confine it.** Pass `--automation-read-root` / `--automation-write-root` to the app,
  `figcraft-cli mcp`, or any `info`/`diff`/`export`/`convert`/`render`/`run` run. Writes need a
  write root; reads need either; `--attach` plus roots is a usage error. A confined headless MCP
  session, and a confined app, can reach only servers named with `--automation-allow-server`
  (join, publish, share, reconnect); hosting, team libraries and plugin directories stay blocked
  (`crates/engine/src/automation/file_access.rs`, `docs/mcp.md` › Confining file access). The
  `agent_folders` tool reports the current folders.
- **Read a design once, then build.** `design_context` / `inspect.designContext` returns the target
  tree with explicit vs derived values, bound variables/styles, unsupported properties, component
  code, fonts, assets and the designer's stated responsive versions — prefer it to many `get_node`
  calls, and honour `missing` instead of guessing (`crates/engine/src/dev/design_context.rs`).
- **Hand assets to code.** `export_assets` / `file.exportAssets` writes original image bytes (PNG/JPEG/GIF/WebP/TIFF/BMP),
  SVG vectors and export-setting renders into `dir`, named by content hash; use `dryRun` to list
  first, and apply the reported `adjustments`. Fonts are never exported, and HEIC/AVIF/video fills
  are reported as skipped
  (`crates/engine/src/dev/asset_handoff.rs`).
- **Verify a built page.** `compare_design` / `inspect.compare` takes a capture image path plus the
  frame/component/instance and returns changed percent and the largest differing layers (up to 100),
  with `tolerance` out of 255 (default 24) (`crates/engine/src/dev/visual_compare.rs`).
- **Gate quality.** Run `design.audit`, fix `fixable` findings with `design.fix` in one undo step,
  re-audit, then use `design.assert` in CI (`failOn`, `minScore`). `inspect.contrast` answers a
  specific WCAG question (`crates/engine/src/design/`, MCP prompt `design_review`).
- **Prepare inputs.** Generate or convert assets into formats FigCraft reads: SVG (best editable
  import), PNG/JPG/WebP/GIF/TIFF/BMP, HEIC/HEIF/AVIF, camera raw, MP4/MOV/M4V video, or a
  `.penpot`/`.sketch`/`.xd` file. For real Figma work the highest-fidelity path is the REST API
  file JSON plus its local-variables JSON plus an `images/<imageRef>.png` folder. PDF is export-only.
- **Generate batches.** `data.fill` + `text.fit` turn one frame and a JSON list of rows into a
  carousel or a set of post sizes with the text fitted (`crates/engine/src/content/datafill.rs`).
- **Build boards programmatically.** `file.newBoard` then `board.*`, including code blocks,
  `board.mindMapLayout {layout: right|left|both|down}`, `board.mindMapOutline`,
  `board.mindMapMove`, link cards (`board.link`, `board.linkPreview`) and pens/eraser modes; read
  back with `document.inspect` (`kind: "board"`) — see `docs/mcp.md` › Boards.
- **Animate programmatically.** `motion.timeline` (page duration/fps/loop), `motion.keyframe`,
  `motion.keyframeMove`, `motion.keyframeDelete`, `motion.keyframeEase`, `motion.clip`/`clipUpdate`/`clipDelete`, `motion.track` and
  `motion.replace`. Values are `{"Scalar": n}`, `{"Vec2": [x,y]}` or a colour; property names are
  `Position`, `Scale`, `Rotation`, `Width`, `Height`, `Opacity`, `Corner radius`, `Fill`, `Stroke`,
  `Stroke weight`, `Shadow X`, `Shadow Y`, `Shadow blur`, `Shadow color`, `Layer blur`
  (`crates/engine/src/cmd/animation.rs`).
- **Inspect and repair native files** (cautiously). A `.figcraft` is a zip: `unzip -p f.figcraft
  document.json` reads the model, `images/<sha256>` holds raw bytes, `versions/index.json` /
  `branches/index.json` hold history. Reading is lenient but a newer version is refused, and the
  compact encoding may use `mirror`/`vectorRef` records. Prefer repairing through commands.
- **Hand off code**: pick the Developer Mode target the consumer needs — React, React + Tailwind,
  Vue, Leptos, SwiftUI, Compose, ArkUI, Flutter, Uno Platform C#, plain HTML/CSS, Dart constants or
  Android Vector Drawable — and review import lines and transliterated class names before shipping
  (`crates/engine/src/dev/codegen.rs`).
- **Use the in-app agent when the user wants a conversation.** The Agent tab can design on the open
  canvas, use skills, read the selection/page and run the same tools; it asks before file, network,
  plugin, font and share actions in **Ask** mode. API keys live in `agents.json` (mode 0600) — never
  print or copy them (`crates/agent/`, `docs/harness.md`).
- **Verify output.** `figcraft-cli info <file> --json` for structure, notes and missing fonts;
  `figcraft-cli diff <a> <b>` after a convert/save round trip (exit 1 = counts differ); re-open an
  export (`convert` back to `.figcraft`) to prove it decodes; compare a PNG export at a known
  `--scale` against a `ui.render` or `compare_design`; use `--strict` for `.fig`/`.penpot`/XML.
  When colour matters, state the profile.

What an agent must **not** do:

- Do not automate the GUI by clicking blind: use the control channel (`ui.pointer`, `ui.key`,
  `ui.input`, `ui.menu.invoke`, `ui.set`), the agents channel, or commands. Programmatic calls never
  open dialogs; `ui.screenshot`/`ui.input` need a drawn frame, while state methods answer while
  minimised (`docs/control-protocol.md`).
- Do not print, log or embed the control token or an API key. Read the token from the file (or
  `FIGCRAFT_CONTROL_TOKEN`) and send it only on the connection's first request; the agents channel
  uses the challenge handshake so the token never crosses the wire. A wrong token ends the
  connection before anything runs.
- Do not assume a Figma format or feature works. No video beyond H.264 MP4/MOV/M4V, no HEIC/AVIF
  decode in the browser, no WebM/HEVC, no `.jam` export, no `.deck`, no PDF import, no Figma
  plugins, no generative media. `.fig` and `.xd` are best-effort and unproven on real files.
- Do not put prototyping or board work in the wrong file kind: `proto.*`/`dev.*` refuse on
  boards and `board.*` refuses on design files (`crates/engine/src/boards/` `NOT_ON_BOARDS`,
  `NEEDS_BOARD`).
- Do not treat `design.audit` as a taste oracle: it is deterministic and bounded, and its
  `fixable: false` findings need a person's judgment.
- Do not share to a server uninvited: `collab.share` with `via: "online"` (its default) **publishes
  the document to a server other people run** — only call it when sharing is the request. On a
  confined session it also needs `--automation-allow-server`.
- Do not edit a file the app has open with local changes and expect both versions to survive; the
  app keeps its unsaved edits, refuses to overwrite, and the file watcher only reloads clean tabs.

## Verification protocol

FigCraft is alpha (v0.20.0); treat every automated run as untrusted until checked:

1. **Throwaway round trip per session.** From a template or a copy: create → edit → `save_file`/
   `--out` to `.figcraft` → reopen → export PNG/PDF. Run `figcraft-cli diff before.figcraft
   after.figcraft`; equal counts do not prove identical content, but a changed count names what a
   save or convert dropped.
2. **Never trust a silent export.** Watch stderr: exports and imports print `note:` lines for what
   was dropped, `.fig`/REST/SVG/Sketch/Penpot/XD imports return `warnings`, and a failed SVG/PDF
   depth check leaves the destination intact. Use `--strict` on `.fig`, `.penpot` and XML when an
   omission is unacceptable; check the exit code.
3. **Run the design gate.** `design.audit` (and `design.fix`) before calling a screen done, then
   `design.assert` with `failOn`/`minScore` if the job is a CI check; confirm the audit was not
   `truncated` and read `unchecked`.
4. **Version and back up project files.** Have the user commit or copy their document before a batch
   of automated edits; version history, branches, auto-save and 10-second recovery copies are safety
   nets, not backups.
5. **Update between projects.** A `.figcraft` from a newer format version is refused by an older one,
   and a board relies on the `kind` field older builds do not know — verify kind and boards after a
   downgrade before trusting a batch run.
6. **Scope credentials and sharing.** Live sessions and servers are previews with code/link access
   and no accounts; off-loopback hosting pins a per-session certificate, but a join-code share stays
   plain `ws://`. Don't put confidential work on a server you don't run. Agent API keys live in
   `agents.json` (0600) and chat history in the settings folder's `agent-chats` directory.
7. **Media is stored, not linked.** Camera raw is developed once (JPEG q95); HEIC/HEIF/AVIF keep the
   original encoded file; video keeps the file and paints its first frame. Keep originals outside
   the document and expect `.fig`/Penpot round trips to lose media they cannot carry.

## Sources & evidence

- Repo: https://github.com/storytold/figcraft — inspected at tag **v0.20.0**, commit
  **`7caa0f2a188a0ce83e7d50562dfff50d81705d20`** (`git rev-parse HEAD`; released 2026-12-06). The
  installed `/Applications/FigCraft.app` matches the release: bundle version 0.20.0, identifier
  `ai.storyteller.figcraft`, binary prints `FigCraft 0.20.0
  (7caa0f2a188a0ce83e7d50562dfff50d81705d20)`, and the bundled `figcraft-cli` prints
  `figcraft-cli 0.20.0`. Date inspected: **2026-12-10**. The GUI was never launched; the bundle was
  read through `Info.plist` and `--version`, and the CLI/MCP probes were headless.
- Delta v0.19.0 → v0.20.0: **769 files changed** (+67,688/−5,312) in `git diff
  v0.19.0..HEAD`; commands **670 → 716** (live `commands --json`), **501 → 529** in
  `crates/engine/src/cmd/`; MCP tools **24 → 25**; control methods **18 → 19**; CLI verbs **10 →
  11**; keymap **167 → 169**; plugin API **7 → 9**; `board.*` **25 → 31**; `collab.*` **22 → 23**;
  menu checklist **217 / 217**; locales **27**; image extensions **8 → 11** plus video.
- Count methods and the claim → path → status ledger: `evidence.md`. Operational detail for larger
  jobs — CLI/MCP/control/agents tables, the agents channel and token handling, the in-app agent,
  motion, boards, formats, the server, path confinement, batch semantics, design review, icons,
  data fill — is in `references/automation-surfaces.md`.
- Key files read: `README.md`, `Cargo.toml`, `AGENTS.md`, `ROADMAP.md`;
  `crates/doc/src/{node,props,proto,text,board,board_code,board_mindmap,board_route,design_review,comments}.rs`
  and `crates/doc/src/anim/motion/{mod,track,clip,easing,value}.rs`;
  `crates/format/src/{lib,raw,video,dtcg,penpot,sketch,xd,fig,streaming_save,version_store,image_store}.rs`
  and `crates/format/src/compact/`;
  `crates/engine/src/{cmd,catalog,keymap,fonts,guard,icons,restore}.rs`,
  `crates/engine/src/cmd/{animation,file,view,text,layout,image}.rs`,
  `crates/engine/src/cmd/file/{open,load,save,export,export_html,app_layout}.rs`,
  `crates/engine/src/cmd/image/vectorize.rs`, `crates/engine/src/cmd/layout/sweep.rs`,
  `crates/engine/src/design/{mod,rules,audit,contrast}.rs`,
  `crates/engine/src/dev/{design_context,asset_handoff,responsive,visual_compare,code_connect,codegen}.rs`,
  `crates/engine/src/automation/file_access.rs`,
  `crates/engine/src/boards/{board,board/ink,board/pens,board/link,board/mindmap,board/mindmap/outline,board_templates}.rs`,
  `crates/engine/src/assets/library_relink.rs`, `crates/engine/src/content/{templates,datafill,textfit}.rs`,
  `crates/agent/src/{lib,session,skills,config,cli,mcp_http,openai,anthropic}.rs`,
  `crates/mcp/src/{tools,resources,prompts,backend,headless}.rs`,
  `crates/ui-egui/src/{control,control_async,agents,chat,chat_tests,view_only}.rs` and
  `crates/ui-egui/src/motion/`, `apps/figcraft-cli/src/{args,diff,files,lib,live}.rs`,
  `apps/figcraft/src/{args,main,agents,control_server,file_watch,recovery}.rs`,
  `apps/figcraft-web/src/{api,host,workspace}.rs`, `apps/figcraft-server/src/{cli,config}.rs`,
  `crates/plugin/src/manifest.rs`, `packaging/macos/package.sh`.
- Docs read: `docs/{harness,cli,mcp,control-protocol,collab-protocol,file-format-parity,gaps,
  target-app-parity,boards-parity,dev-mode-parity,prototyping-parity,components-parity,
  collaboration-parity,localization-parity,hardware-parity,ui-parity,plugins,parity-checklist,
  architecture,server}.md`.
- Shared libraries: FigCraft pins every `storytold/craft-libs` crate to rev
  `d45308b704a4c60e3538c38294b911ba6fa514f0` (`Cargo.toml`). Decoder, AgentLink/auth and
  format-cap behaviour inside those crates is outside this checkout.
