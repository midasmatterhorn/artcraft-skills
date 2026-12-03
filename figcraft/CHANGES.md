# 2026-12-03 — v0.18.1 -> v0.19.0

New pin: **v0.19.0** = `929ccc1e7596bedc6f93b7b1496ec045648ecfc7` (released 2026-11-30; previous
pin v0.18.1 = `4acc293c2ec941ac1400837ee7e3ab51780399f8`). Installed `/Applications/FigCraft.app`
reports 0.19.0 and its binary prints `FigCraft 0.19.0 (929ccc1e7596bedc6f93b7b1496ec045648ecfc7)`;
the macOS bundle still ships no CLI. Diff: **916 files changed** (+92,924/−13,032).

## Counts (old -> new, added/removed named)

- Command specs **645 -> 670** registered (646 -> 671 textual `spec!(` sites; one is the macro's doc comment);
  **493 -> 501** in `crates/engine/src/cmd/`. The generated parity checklist (2026-11-29) reports
  **670 commands** and **215 / 215 menu items** (the previous doc total was 212, generated
  2026-10-17). New ids by module: `design.audit`, `design.fix`, `design.assert`,
  `design.configure`, `design.rules`; `inspect.designContext`; `file.exportAssets`;
  `inspect.compare`; `responsive.set`, `responsive.rule`, `responsive.list`;
  `board.codeBlock`, `board.setLanguage`; `tool.codeBlock`, `tool.ink`, `tool.mindMap`,
  `tool.annotation`; `layers.reparent`; `page.setOpening`; `proto.link`; `variable.move`,
  `variable.sort`; `component.createSet`; `codeConnect.list`; `pref.invertZoom`. No spec removed.
- **MCP tools 19 -> 24**: added `design_context`, `export_assets`, `compare_design`,
  `component_mappings`, `sync_mappings`.
- **MCP prompts 6 -> 8**: added `design_review`, `implement_design`. Correction: the previous skill
  said 4, but v0.18.1 code already had 6 (`fix_comments` and `watch_comments` existed).
- **Locales 25 -> 27**: added `he`, `ta`.
- **Keymap 163 -> 167** binding rows (added `tool.annotation`, `tool.codeBlock`,
  `board.mindMapAdd`, `edit.copyLink`), **47 -> 48** gestures (text-layer Tab/Shift+Tab); still 12
  groups. `docs/ui-parity.md` documented rows 136 -> **137**, bound **136**.
- **Plugin API 6 -> 7**: every plugin call now receives host-provided `nowMs`/`utcOffsetMin`.
- **`board.*` 23 -> 25** (`board.codeBlock`, `board.setLanguage`); `collab.*` stays **22**;
  CLI subcommands stay **10**; app control methods **17 -> 18** (`events.poll` is now answered by
  the app's control server, not only the MCP bridge).
- Design-review rules **26**, presets **3** (new). Camera-raw extensions **21** (new import class).
- Templates unchanged: 8 design starters, 5 board templates, 5 example documents, 4 example plugins.

## Control channel: authentication and the agents switch

- Every connection must now send the launch's random **token** with its first request; the app
  writes it to an owner-only file (`<settings folder>/control/<port>.token` for `--control`,
  `agent-control.token` for the launcher's agents port), or `FIGCRAFT_CONTROL_TOKEN` supplies it.
  A wrong or missing token ends the connection before anything is queued.
- The ArtCraft Launcher's **Settings › AI agents** switch can expose the open app to
  `figcraft-cli mcp` through `agent-connection.json`; the MCP client config then holds no port or
  token, and each call finds (or starts) the open window. `mcp --headless` forces a windowless
  session; plain headless still requires both automation roots.
- Attached MCP shows the agent's avatar/edits in the app and still never replays a call after a
  transport failure. New `--automation-allow-server` lets a confined headless session join
  collaboration links from named servers.

## CLI

- Still 10 subcommands. New flags: `--strict` on `export`/`convert`/`run --out` (write nothing and
  exit 1 when a `.fig`/`.penpot`/XML writer would omit content), `--vd-compat
  bestEffort|exact|ignore`, `--in-place` on convert/run, `mcp --headless`, and
  `mcp --automation-allow-server URL`.
- Release asset is now `figcraft-cli-0.19.0-macos-universal.zip`, **97.0 MB** (101,751,434 bytes),
  SHA-256 `435a282994cbcdb35d6dfbf9d52e303fce7b3ab47ed21b8759723704d1a546e7`.

## Formats and craft-libs

- **New import:** camera raw (21 extensions: RW2, CR2, CR3, NEF, ARW, RAF, ORF, DNG, …), developed
  once as-shot to JPEG quality 95 and stored as that picture; desktop only — the browser recognises
  raws but does not develop them.
- **New export/import surface:** DTCG design tokens (2025.10) through `variable.export`/
  `variable.import`; strings, booleans, modes and scopes ride in `$extensions`.
- `.fig`/`.jam` decode and mapping, Sketch/Penpot containers, SVG import and PDF/XML writers now
  delegate to craft-libs (`craft-fig`, `craft-sketch`, `craft-penpot`, `craft-zip`,
  `craft-figma-rest`, `craft-svg`, `craft-pdf`, `craft-vectordrawable`), and the native archive /
  its caps come from `craft-figcraft-format`. FigCraft now pins every craft-libs crate to
  `d00725a7ad5f9aeecf32686d600ea4ba376b83ed`, adds `craft-control` (token + agents switch),
  `craft-raw`/`craft-develop`/`craft-color-transform` and the craft-ui/host/keymap/theme/i18n suite.
  Because of that move, the numeric native-format caps are no longer measurable in this repo.

## Capability text added / corrected

- Added: deterministic design review (audit/fix/assert/configure/rules, AI-slop tells), design
  context, asset handoff, visual compare, screen-size versions, Code Connect list/import/export
  plus MCP mappings, board code blocks and mind-map UI/keyboard, DTCG tokens, camera raw,
  token-authenticated control, agents switch, agent presence, pinned TLS and shared branches in
  live sessions, Uno Platform code export, superscript/subscript, page background colour variables,
  transparent-pixel image picking, `--strict` export validation.
- Corrected: the previous tag's 646 command "registrations" were textual `spec!(` sites (645
  registered, one macro doc comment); MCP prompts were 6, not 4; the app control channel now serves
  **18** methods because `events.poll` moved from MCP-only to the app's socket layer; native-format
  caps are external now; menu breadth is 215/215 (generated 2026-11-29), not the stale 212/212
  headline.
- Carried forward unchanged after a path check: frames/shapes/text/vector/components/boards/
  prototyping/Developer Mode core prose, `.figcraft` member layout, live-session command groups,
  server subcommands, verification-protocol steps. No claim was carried forward without a path
  check at this tag.

## Method

- 916 files, +92,924/−13,032 from `git diff v0.18.1..HEAD`. Counts re-extracted with the commands in
  `evidence.md` §5, then run against `v0.18.1` (`git show`, `git grep`) so each delta is measured on
  both tags. MCP tool/prompt arrays, CLI `Command` variants, control dispatch arms, plugin
  `API_VERSION`, keymap rows, design rules and raw extensions were read directly.
- Installed bundle read only through `Info.plist`/`--version` from the orchestrator probe; the GUI
  was never launched, and no build or test was run. The release asset was not re-downloaded this
  round.
- Every repo-relative path cited in `SKILL.md`, `evidence.md` and `references/` was re-resolved
  against this clone. No machine-local absolute paths appear in the outputs; only repo-relative
  paths and `/Applications/FigCraft.app` are named.

## Unchanged

- `.figcraft` member layout and save semantics; `.fig`/REST/Sketch/Penpot import behaviour; 10 CLI
  subcommands, 22 `collab.*`, 8 design templates, 5 board templates, 5 examples,
  4 example plugins, prototype enums (10/11/8/13), `.figcraft` kind (`design`/`board`).
- Verification-protocol discipline and the "no GUI-blind clicking" cautions.

## Known gap in this round

- Pin-and-verify refresh, not a new deep audit: no GUI run, no build, no live control/MCP socket and
  no CLI download. `.fig`/Sketch/Penpot/REST fidelity remains best-effort and unproven on real files.
  Native-format caps, the token-file permissions and TLS live sessions were verified in code/docs,
  not exercised. Design-review scoring quality is unmeasured.

---

# 2026-11-15b — CLI availability and install

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## Corrected / re-measured

- `spec!` command registrations 637 -> **646** engine-wide, 488 -> **493** in
  `crates/engine/src/cmd/`; **641 distinct literal ids**. Nine ids are new, **none removed**:
  `board.mindMap`, `board.mindMapAdd`, `collab.reconnect`, `selection.createColorStyle`,
  `text.direction`, `text.directionAuto`, `text.directionLtr`, `text.directionRtl`, `tool.crosshair`.
- **`board.*` 21 -> 23** (mind maps), **`collab.*` 21 -> 22** (`collab.reconnect`), **locales 24 ->
  25** (`zh-Hant` added).
- Menu breadth: `docs/parity-checklist.md` still says **212 / 212** but was generated 2026-10-21,
  before `Text ▸ Text direction`; a static count of `catalog::MENU` minus `OWN`/`collab.*` at this
  tag gives **214** items (the new Text direction rows add two counted items; `text.directionAuto` is in `OWN`).
  Four ids (`object.rotate180`, `view.zoom50|100|200`) are not literal `spec!` ids and may be
  const-built — re-run `cargo xtask parity` in a build to confirm.
- Shortcut rows **136 documented / 135 bound** (`docs/ui-parity.md`), not the baseline's 129/128.
  Keymap stays **163** `k(` binding rows in **12** groups, with **47** gesture rows.
- Example plugins are **four** (`counter`, `export-names`, `swatch-grid`, `tidy-names`), not three.
  The previous skill and `docs/architecture.md` ("two") were both wrong.
- `MAX_UNPACKED` is **6 GiB** on 64-bit and **2 GiB** on 32-bit (per-open total, unchanged since
  v0.16.0). The baseline's "4 GiB/1 GiB unpacked" was really `MAX_DOCUMENT`.
- Control methods: **17** by the app (16 `handle()` arms + `ui.screenshot`). `events.poll` remains
  documented (18 sections) but only the MCP bridge implements it; the app answers `unknown method`.
  *(Corrected at v0.19.0: the app now serves `events.poll` too — 18 methods; see the section above.)*
- MCP **19** tools, **3 + 2** resources/templates, **4** prompts; CLI **10** subcommands; plugin
  **API 6** — all unchanged sets, verified by diffing the id sets between the two tags.
- New capability text this round: mind maps (step 1, command-only), per-paragraph text direction,
  Selection colors' `selection.createColorStyle` and library rows, Suggest auto layout's nested
  frames, the placement crosshair, export `colorProfile`/`quality`, `.fig` Scale-tool instance
  fixes, the Developer Mode rename, the `craft-web-api` page API, `collab.reconnect` pacing, and
  Penpot 2.x import/export (previously present but not described in the skill).
- `agents/openai.yaml` short description now names prototyping and boards (mind maps) and drops the
  comparative "Figma-style" wording for the app's own "interface design tool" phrasing
  (`docs/feature-names.md`); the display name is unchanged.

## Method

- 448 files changed, +22,803/-1,969, from `git diff v0.16.0..HEAD` in the pinned checkout
  (HEAD `4acc293c2ec941ac1400837ee7e3ab51780399f8` = tag `v0.18.1`; the shallow clone holds one
  squashed commit between the tags).
- Counts re-extracted with the greps recorded in `evidence.md` §5, then run again at `v0.16.0`
  (`git show`, `git grep`, `git ls-tree`) to separate round drift from baseline error. Id sets
  (command literals, `board.*`, `collab.*`, locales, MCP tools, CLI verbs, plugin API) were diffed
  between the tags.
- Installed bundle read only through `Info.plist` (`CFBundleShortVersionString 0.18.1`,
  `CFBundleIdentifier ai.storyteller.figcraft`) and a `--version` run that prints and returns
  before creating a window. The GUI was never launched; the bundle carries no CLI.
- Every repo-relative path cited in `SKILL.md` and `evidence.md` was re-resolved against the clone;
  moved or vanished paths were fixed or the claim was dropped.
- Delta facts were taken from the code diff and the repo's own parity documents, never from the
  release notes (which were used only to know where to look).

## Unchanged

- CLI 10 verbs (incl. `connect publish`, `plugin publish`, `perf`), MCP 19 tools, 3 resources + 2
  templates + 4 prompts, control 17 methods, plugin API 6, keymap 163 bindings, 8 design templates,
  5 board templates, 5 example documents, `.figcraft` format/version and member layout.
- Parity headline in `docs/target-app-parity.md`: 212/212 (stale total), feature breadth ~85%
  (core ~94%), ready ~53%, essentials ~59%, mainstream ~50%.
- Prototype counts (10 triggers, 11 actions, 8 transitions, 13 easings/springs), Developer Mode code
  targets, boards' non-mind-map command set, `.fig` export surface.
- Verification-protocol steps carried forward; each was path-checked at this tag and none was
  silently re-dated.

## Known gap in this round

- Pin-and-verify refresh, not a new deep audit: the GUI was not exercised, no build or CLI run was
  made in that round, and `.fig`/`.jam`/`.sketch`/REST/Penpot fidelity remains best-effort and unproven
  against real files. The menu total and the four unmatched view/zoom ids need a `cargo xtask
  parity` run to settle. The public `figcraft-server` deployment path (`packaging/server/`) was
  noted but not exercised.
