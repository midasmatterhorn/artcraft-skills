# NoteCraft — evidence and count methods (round 2026-12-10, target v2.2.0)

**AGENTS-IMPACT: new app, first skill — it has a control/auth surface the integrator must check
in the repo AGENTS.md.** NoteCraft exposes (1) a loopback JSON-lines **control channel**,
`notecraft --control PORT` (env `NOTECRAFT_CONTROL_PORT`), bound to `127.0.0.1` only, with a
256-bit hex key written to `control-key.local-PORT` beside the settings file (mode 0600 on Unix,
removed when the window closes), required on a connection's first request (or via `auth`); the
key may be supplied to clients by `NOTECRAFT_CONTROL_KEY`; (2) an **MCP stdio server**
(`notecraft-cli mcp`, or `mcp --connect PORT` for a window, which reads that key), with no OAuth,
HTTP transport, SSE, prompts or sampling and no network beyond `127.0.0.1`; (3) a **CLI** with no
authentication that acts on the notebooks folder. Section passwords are a separate
at-rest surface: `_protected.ncsafe` uses Argon2id + XChaCha20-Poly1305. There was no baseline
skill, so no auth claim changed; the integrator should ensure any repo AGENTS.md wording about
`--control`, key files, `NOTECRAFT_CONTROL_KEY`/`NOTECRAFT_CONTROL_PORT`, MCP transports and
path confinement matches the above.

## Audit basis — SOURCE-ONLY (prominent)

**NoteCraft is NOT installed on this Mac.** `/Applications/NoteCraft.app` does not exist and no
other bundle was found, so there is **no installed-binary version, no bundle id reading, no GUI
probe and no `.icns` extraction**. The launcher catalog fetched 2026-12-10 contains a NoteCraft
entry (community app) but **no `[apps.releases.stable]` block**, i.e. no launcher-pinned stable
release to inspect; installation here would come from the GitHub release.

What was probed instead: the official release CLI asset for this tag,
`NoteCraft-cli-0.0.32-macos-aarch64.zip` (4,453,523 bytes), downloaded from the GitHub release,
SHA-256 compared with the release's `SHA256SUMS.txt` (**match**,
`8d32d8b85189b42031855a9699d414b2b48b5b5e77645774b6569ecab8838ea9`), unzipped and run. It is a
thin arm64 Mach-O, **ad-hoc signed**, and its `BuildProvenance.txt` lists version `0.0.32`,
`aarch64` and commit `18a88f4c1ab75c9b0d49872dbacb4b92e2902d56`, the same commit as tag v0.0.32.
That makes the release binary a valid live probe of the shipped code, but it is still **not** an
installed app and **not** a GUI reading.

* Upstream: `AlienTechSoftware/notecraft` (owner `AlienTechSoftware`, default branch `main`).
* Tag: **v0.0.32** @ **`18a88f4c`** (full `18a88f4c1ab75c9b0d49872dbacb4b92e2902d56`), released
  2026-12-10T04:52:04Z, marked non-prerelease on GitHub. Tag object `802e647480175499e698a0e8b9836631e7becf70`.
* GitHub had newer tags (`v0.0.33`–`v0.0.35`) but **no release objects** for them at fetch time;
  the newest published, non-prerelease release is v0.0.32, so that is the round pin. NoteCraft
  has no separate "stable" tag scheme: each nightly is published as an ordinary, non-prerelease
  GitHub release ("Nightly releases are regular GitHub releases marked latest", `README.md`
  "Downloads"), so "latest stable release tag" here means the newest non-prerelease release,
  v0.0.32. Its own body still calls it an alpha nightly built from `main`.
* Repo description (GitHub): "Note taking and organization; an open-source, clean-room
  reimplementation of Microsoft OneNote, rebuilt in pure Rust."
* Launcher catalog one-line description, verbatim: **`Notes, notebooks and canvas pages`**
  (`tagline` in the catalog). Catalog headline, also verbatim:
  `Local-first notes and canvas pages as plain files.` Catalog: publisher `AlienTech`,
  `kind = "community"`, `binary = "notecraft"`, `mac_bundle_name = "NoteCraft"`,
  `mac_bundle_id = "com.alientechsoftware.notecraft"`, platforms
  `Windows, Linux, macOS, Android, web`.
* Date inspected: 2026-12-10. Clone: shallow, `--depth 1 --branch v0.0.32`.

## Live probe readings (release CLI, no GUI)

| Probe | Reading |
|---|---|
| Installed app | absent — `/Applications/NoteCraft.app` not found; no GUI launched |
| `notecraft-cli --version` | `notecraft-cli 0.0.32` (exit 0) |
| `BuildProvenance.txt` | version `0.0.32`, arch `aarch64`, commit `18a88f4c1ab75c9b0d49872dbacb4b92e2902d56`, tree clean |
| `notecraft-cli commands` | **73** ids; namespace tally 22 (page 18, node 12, voice 7, notebook 4, settings/recycle/export/backup 3, window/tree/section/search/ocr/authors 2, task/calendar/tags/ribbon/open/ink/cloud/alt 1) |
| MCP `initialize` | protocol `2025-06-18`, serverInfo `notecraft 0.0.32` |
| MCP tools/list (headless) | **10** tools: list_commands, execute, tree, search, read_page, write_page, new_notebook, new_node, check, open |
| MCP `resources/list` | `notecraft://tree`, `notecraft://commands`; templates `notecraft://page/{path}` |
| MCP call round trip | `read_page` (format `cmgfm`, title `Plan`) → `write_page` ("saved probe/work/plan") → `read_page` returned the new body |
| CLI round trip | `notebook.create name=Probe` → section `Work` → CMGFM page `Plan` → `page.save` body "# Plan / ship it" → `tree`, `search ship`, `check probe` = "checked 5 nodes, 0 problems" (exit 0) |
| Import help | `import onenote --help` and `import joplin --help` both enumerate their flags and exit 0 |
| Binary signature | Mach-O thin arm64, ad-hoc signature (not Developer ID / notarized) |

The GUI, control-channel runtime and window-only MCP tools (`inspect`, `screenshot`) were **not**
exercised; their counts are source-derived. `ui_shot` headless GUI runs were not built (source
build only, no GUI launch).

## Icons

* Bundle `.icns` / `iconutil` iconset: **not applicable — app not installed**.
* Extracted instead from the tag's own brand assets:
  * The delivered assets/icon_128x128.png ← `assets/brand/notecraft-128.png` (128×128 RGBA);
    SHA-256 `d0f570ddb8d9509760631a429bd14b2fa9ebc71bbfeb8321d6d11747cf4676c9`, which is
    **identical to the launcher catalog `icon_sha256`** for NoteCraft.
  * The delivered assets/icon_32x32@2x.png ← `assets/brand/notecraft-64.png` (64×64 RGBA);
    SHA-256 `6fe5399b4aaf8ea897f2897bb083b20769852a6df42bfe53a2d6f5993ff30aee`.
* Iconset path: none (no bundle). Source path in repo: `assets/brand/`.

## Counts table (old = none; this is the first skill)

| Count | Old | New | Method (per count) | Evidence |
|---|---|---|---|---|
| Engine commands | — | **73** | live `notecraft-cli commands`; static `CommandSpec` entries | `crates/engine/src/commands.rs` `REGISTRY` (line 1137), `registry()` (1600); `docs/commands.md` |
| Command namespaces | — | **22** | prefix tally of the 73 ids (live output) | same |
| CLI verbs | — | **9** top-level (+2 `import` subcommands) | `run()` dispatch and `HELP` string | `apps/notecraft-cli/src/main.rs` |
| MCP tools defined | — | **12** | count of `Tool {` entries | `crates/mcp/src/tools.rs` `TOOLS` |
| MCP tools headless | — | **10** | live tools/list with no window; `needs_window` filter | `crates/mcp/src/tools.rs` `definitions` |
| MCP protocol revisions | — | **3** | `SUPPORTED_VERSIONS` | `crates/mcp/src/server.rs` |
| Control methods | — | **27** | dispatch match ids + `auth` | `crates/ui-egui/src/app.rs`; `crates/ui-egui/src/control.rs` |
| Control methods documented | — | **25** | table rows | `docs/control-protocol.md` (omits `ui.block`, `ui.caret`) |
| Page formats | — | **2** (`html`, `cmgfm`) | format table + format ids | `docs/folder-format.md` §3, §6 |
| Built-in tags | — | **12** | `Tag::ALL` length | `crates/model/src/tag.rs` |
| Themes | — | **14** (2 modes × 7 accents) | `Theme::all`, `Accent::ALL` | `crates/ui-egui/src/theme.rs` |
| Interface locales | — | **16 translated + en source + 2 pseudo** | `EMBEDDED`/`OFFERED` lists and the 19 `.tsv` catalogs (en source + 18 embedded) | `crates/ui-egui/src/i18n.rs`; `i18n/` |
| Workspace crates | — | **19** | 19 directories under `crates/` (workspace also has `apps/`, `tools/ocr-lab`, `android`, `xtask`) | `Cargo.toml` `members`; `crates/` |
| `#[test]` functions | — | **2,882** | static grep over workspace source | `crates/`, `apps/`, `tools/`, `xtask/` |

## Release notes summary (v0.0.27 → v0.0.32)

The newest release notes are for **v0.0.32** (2026-12-10), titled "NoteCraft v0.0.32" but
described in its own body as an "Alpha nightly build ... built automatically from `main`"; all
desktop files are unsigned. User-facing changes across the range:

* **v0.0.27** — custom ribbon groups; spoken-word search over approved transcripts.
* **v0.0.29** — OneNote handwriting import; ink drawn on the graphics card.
* **v0.0.30** — OneNote ink drawings, a drawing block and original stroke data; Dutch interface;
  tablet/finger inking fixes and caret placement.
* **v0.0.31** — release-workflow fix (nightly based on the last published version).
* **v0.0.32** — cloud-storage notebooks (open and create in OneDrive/Google Drive/Dropbox/…);
  Joplin `.jex` importer and CLI command; native macOS traffic lights at the left of the title
  bar; macOS updater lint fix; Chinese finished, Swedish and Polish interfaces; every language's
  missing interface translations filled; editor fixes (dragged selections, links over mixed
  marks, coloured HTML pages, far-down boxes); first-run dialog and Hebrew terminology fixes;
  Clear formatting icon.

Diff size, from the clone rather than the capped compare API: `git diff --shortstat v0.0.26
v0.0.32` = **766 files changed, 86,747 insertions(+), 5,491 deletions(-)**. The GitHub compare
API for the same range returned the **300-file cap** with only +17,248/−2,665, so its stats are
an undercount; the shortstat above is authoritative.

## Doc/code drift found (do not copy stale numbers)

* `README.md` status block still says "version 0.0.9", "Built and run on Windows and Linux ...
  macOS is untested", and "292 tests", while `Cargo.toml`/the tag are 0.0.32, v0.0.32 ships
  macOS DMG + CLI assets and macOS CI notes, and workspace source contains 2,882 `#[test]`
  functions.
* `docs/gaps.md` "Engineering" still says "nothing has been built or run on macOS or Linux",
  contradicted by `docs/feature-parity.md` (reviewed 2026-11-23: macOS DMG/zip "actively built
  and verified in CI") and by the release assets.
* `docs/gaps.md` says "No bold or italic font" / "Recognised text of handwriting not carried" in
  older lines, while `docs/feature-parity.md` (reviewed later) says bold/italic partial states and
  Ink to Text exist; the skill states the later, narrower limits.
* `docs/control-protocol.md` (last reviewed 2026-10-17) documents 25 methods; the code dispatches
  27 (`ui.block`, `ui.caret` are code-only). `docs/mcp.md`'s table lists the 12 MCP tools and its
  text counts the 10 headless ones — matching the code and live probe.
* `README.md` lists `ui.caret` among control methods, but `docs/control-protocol.md`'s own
  method table omits it (and `ui.block`); the code dispatches both, so the code is authoritative.

## Claim → evidence (spot-check table)

| # | Claim | Evidence (repo-relative) | Status |
|---|---|---|---|
| 1 | Notebooks/sections/pages are plain folders; no database/account/server | `docs/folder-format.md` §1–2; `README.md` "How your notes are stored" | implemented |
| 2 | Two page formats: `html` (`index.html`) and `cmgfm` (`index.md`), per page/section/notebook/global | `docs/folder-format.md` §3, §6; `crates/formats/src/html.rs`, `markdown.rs` | implemented |
| 3 | 73 commands in 22 namespaces, shared by window, CLI, control and MCP | `crates/engine/src/commands.rs`; `docs/commands.md`; live `commands` | implemented |
| 4 | 9 top-level CLI verbs (11 command forms with the two `import` subcommands) plus `--notebooks`, `--connect`, `--version`; exit 1 on error/failed check | `apps/notecraft-cli/src/main.rs`; live binary | implemented |
| 5 | Control channel: 127.0.0.1, JSON lines, 256-bit key file, first-request auth, 27 methods | `crates/ui-egui/src/control.rs`; `crates/ui-egui/src/app.rs`; `docs/control-protocol.md` | implemented |
| 6 | MCP stdio: 12 tools (10 headless), 3 protocol revisions, 2 resources + page template | `crates/mcp/src/tools.rs`, `server.rs`; live handshake | implemented |
| 7 | Every MCP tool is a shortcut for an engine command; delete only via `execute` | `crates/mcp/src/tools.rs`; `docs/mcp.md` | implemented |
| 8 | 12 built-in tags stored as plain text | `crates/model/src/tag.rs` `Tag::ALL`; `docs/feature-parity.md` | implemented |
| 9 | Free-form boxes stored as `nc-box` elements in the page text | `docs/folder-format.md` §3.4; `crates/formats/src/boxes.rs` | implemented |
| 10 | Page versions (≤50, 128 MB), recycle bin, templates under `.notecraft/` | `docs/folder-format.md` §9; `crates/store/src/recycle.rs`, `page.rs` | implemented |
| 11 | Protected sections seal content with Argon2id + XChaCha20-Poly1305 | `crates/store/src/protect.rs`; `docs/folder-format.md` §4.1 | implemented |
| 12 | Portable export keeps original formats, reviewed before write; 4096 files/256 MiB/64 depth | `docs/portable-export.md`; `crates/store/src/export.rs` | implemented |
| 13 | Print preview and raster PDF at 200 dpi, ≤400 sheets; CUPS on macOS/Linux | `crates/ui-egui/src/print/pdf.rs` `DPI`, `MAX_SHEETS`; `docs/feature-parity.md` | implemented |
| 14 | Imports `.one`/`.onetoc2`/`.onepkg` and Joplin `.jex`; no `.one` writer | `crates/onenote/`, `crates/import/`; `docs/gaps.md`; live `import --help` | import implemented / write not implemented |
| 15 | OCR needs local `ocrs` model files; handwriting recognition weaker than print | `docs/gaps.md`; `crates/ocr/`; command `ocr.refresh` | partial |
| 16 | Voice dictation is an optional build feature; hardware unverified | `Cargo.toml` feature `voice`; `crates/voice-core/`, `voice-runtime/`; `docs/gaps.md` | partial |
| 17 | 14 themes checked for contrast; 16 translated locales (mostly machine-translated) | `crates/ui-egui/src/theme.rs`; `crates/ui-egui/src/i18n.rs`; `docs/gaps.md` | implemented / translations partial |
| 18 | Android arm64 APK is emulator-tested only, own folder browser, per-nightly signing | `docs/gaps.md` "Android"; `android/` | partial |
| 19 | Browser demo keeps files in the tab only; web build comes from an external patch pipeline | `docs/gaps.md`; `.github/web-build/` | partial |
| 20 | No online accounts or live co-authoring; author name is local only | `docs/gaps.md` "Authors and the account"; `docs/feature-parity.md` | not implemented |

## Deliverables and self-check

Produced in the skill directory: `SKILL.md` (frontmatter description 924 chars), `evidence.md`,
`references/automation-surface.md`, `references/commands.md`, `references/folder-format.md`,
`agents/openai.yaml`, `CHANGES.md`, and assets/icon_128x128.png +
assets/icon_32x32@2x.png. No local absolute paths (external-volume, home-directory or
temporary-directory prefixes) appear in any skill file; the only absolute app path is
`/Applications/NoteCraft.app` in the install instructions. Every
cited repo path was checked to exist in the v0.0.32 checkout; one model-source citation was
corrected from a wrong filename to `names.rs` during self-check. No repo, README, AGENTS.md, install script or other
skill was modified.
