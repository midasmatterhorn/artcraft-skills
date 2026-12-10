# WordCraft — evidence ledger (tag v0.21.0)

**AGENTS-IMPACT: the control/auth surface changed materially at v0.21.0 — re-check every AGENTS.md claim about MCP, tokens and the control channel.**

- **MCP routing changed.** Plain `wordcraft-cli mcp` is now a **live client** that sends each call to the open WordCraft window while ArtCraft Launcher ▸ Settings ▸ AI agents ▸ “Let AI agents use Craft apps” is on (and the suite’s `AI-MCP` flag). `--headless` forces the old windowless session, which still requires **both** `--automation-read-root` and `--automation-write-root`. New `--when-closed launch|headless|error`. `--connect HOST:PORT` is **deprecated and ignored** (it was refused at v0.20.1), printing a note on stderr. A new tool, `agent_folders`, makes **19 tools on desktop** (18 in the wasm build, which does not add it).
- **New agent link.** While the launcher switch is on, the window serves the control channel by itself without `--control`. Its token is kept in `<settings>/agent-control.token` (owner-only), its address is published in `<settings>/agent-connection.json` (no secret), and clients sign in with a nonce/HMAC challenge (`auth.challenge` → `auth` with `proof`) so the token is never sent. Requests through the link — commands, saved screenshots, and replayed clicks/keys — are confined to the **agent folders** (`Documents/ArtCraft/Agents/WordCraft` by default, or File ▸ Options ▸ Agents).
- **Control channel.** **29 documented methods** (was 28): `ui.quit` was added with the same unsaved-work guard as `app.quit`. A `--control` server still authenticates once per connection with the token (`auth`), or now with the challenge handshake; it remains **not confined** to folders and is not used by `mcp`. Pointer defaults changed: `ui.click`, `ui.wheel` and `ui.drag` act at `(0,0)` when `x`/`y` are omitted; `ui.release`/`ui.drop` use the current pointer when coordinates are omitted. `ui.inspect` now reports `agentLink` (`port`, `launchFlags`, `error`, `mcpFlag`, `launcher`).

## Audit basis and live probes

Audit basis: this checkout is tag **`v0.21.0`**, commit
**`261c6192c03d90fe6de6ca2ccd4beae37f865159`** ("Merge main (ba418838e8) into
release for WordCraft v0.21.0", 2026-12-09 12:53:03 +0000; release published
2026-12-09T14:37Z), shallow clone. Inspection date **2026-12-10**.

The installed bundle **is** this tag: `/Applications/WordCraft.app`
(`ai.storyteller.wordcraft`, `CFBundleShortVersionString` 0.21.0) prints
**`wordcraft 0.21.0 (261c6192)`** from `--version`, and its bundled
`Contents/MacOS/wordcraft-cli` prints **`wordcraft-cli 0.21.0`**.

Live probe readings, taken at **start** and **end** of the round (the launcher did not
change the app in between):

| Probe | Start (2026-12-10, early) | End (2026-12-10T15:34Z) |
|---|---|---|
| `WordCraft --version` | `wordcraft 0.21.0 (261c6192)` | `wordcraft 0.21.0 (261c6192)` |
| `wordcraft-cli --version` | `wordcraft-cli 0.21.0` | `wordcraft-cli 0.21.0` |
| `CFBundleShortVersionString` | 0.21.0 | 0.21.0 |

`Info.plist` was also read and agrees, but the binary and CLI are authoritative — `Info.plist`
has been stale in past rounds on this suite.

All counts below were checked twice — read from this tag and run live through the bundled
CLI, headlessly, in a throwaway temporary directory. The GUI was never launched; no build
and no commit was made in the checkout.

## Round 2026-12-10 (refresh)

- Re-pinned v0.20.1 (`f2e6403b…`) -> **v0.21.0** (`261c6192…`). Both tag objects are
  present in the shallow clone, so the diff and the id-set comparison are tag-to-tag.
- Code diff `v0.20.1..v0.21.0`: **415 files, +42,175 / −4,768** (`git diff --shortstat`).
- craft-libs dependencies are pinned at **one rev**,
  `21804e1e7e523b7d17d6ad6b80d401eee3e14320` (was `ad10c35ae5…`), in
  `[workspace.dependencies]`, the `[patch.crates-io]` block and the craft crates;
  `Cargo.lock` carries the new rev throughout. craft-libs is not cloned; its behaviour is
  cited only through this repo's adapters, docs and tests.
- `craft-i18n.rev` moved to `02f5956811881daad9ea25c87501671b1e140a97` (was `217f4130…`);
  the release adds the Hindi shared catalog (889 rows) and 233 more WordCraft Hindi rows.
- Release asset re-measured: `wordcraft-cli-0.21.0-macos-universal.zip`,
  `content-length: 120870652` (115.3 MB), SHA256SUMS line
  `10affbdc798ba17bd5d136422ac94d460fe006fa738412f2d0fcc76b387dcfd0`. Not downloaded.
- Every cited repo-relative path was re-resolved against this checkout.

## 1. Release-notes summary (user-facing, v0.20.1 -> v0.21.0)

The GitHub release body is a change list, not evidence; each behaviour below was checked
against this tag's code or docs. The compare link in the release notes starts at v0.20.2,
so this summary also folds in the v0.20.2 fixes on the way to v0.21.0.

- **Inter is the default document font**, bundled in every build (PR #10145;
  `docs/adr/0002-inter-default-font.md`, `crates/doc/src/styles.rs` `BODY_FONT`/`HEADING_FONT`,
  `assets/fonts/`). New documents name Inter; documents naming Aptos are drawn in Inter where
  Aptos is missing and stay flagged. Inter is wider, so line breaks and page counts can change.
- **Set As Default / Normal template** (#4237, #4621; ADR 0002): `format.setDefault`,
  `para.setDefault`, `layout.setDefault`, `styles.setDefault` (four new commands),
  `design.setDefault` (rerouted to the same store) and `defaults.reset` save a WordCraft-written
  `Normal.dotx` (≤ 8 MiB) that new documents start from; two new dialogs (`designSetDefault`,
  `resetDefaults`).
- **Word 6.0/95 `.doc` files open** (#6307), with text, paragraphs, fields, tables, paragraph
  styles and basic character/paragraph formatting; character styles, sections, headers/footers, notes,
  pictures, borders, shading and tabs are not read, and password-protected or East Asian double-byte
  files are refused. The reader follows observed layouts because that version has no public spec.
- **A save that would drop a document's password is refused** (#7593): `file.save`/`file.saveAs`
  to a format that cannot carry one now fails unless it is a copy; `convert` and `run --save`
  write plain copies automatically for such targets.
- **Agent link / live MCP** (#8415): plain `mcp` can drive the open window while
  the launcher's AI-agents switch is on, confined to agent folders; `--connect` is deprecated.
- **Automation parameter hardening** (#8350): `format.set`, `para.set`, `styles.modify`,
  table-style `para` and the new `setDefault` props refuse unknown field names; a `null` keeps
  the current value. MCP still ignores extra top-level `tools/call` arguments whose schemas leave
  the object open (#6972), while declared arguments stay checked.
- **CLI output change** (#7070): `wrote <path>` confirmations moved from stderr to stdout; with
  `run --print`, result records and save confirmations share stdout.
- **PDF and layout improvements**: Thai/Lao text extraction decomposes SARA AM in the ToUnicode
  CMap (#5883); metric-font notices on PDF/PNG conversion; tagged-PDF continued-table fixes;
  light/dark print-preview sheet outline; Tab keeps to the page; ruler marker fixes.
- **Editing/table fixes**: Format Painter follows Word's paragraph-selection rules (#6053,
  `docs/format-painter-reference.md`); Table Properties text wrapping options (#5884); paragraph
  sort preserves sections/controls/selection; table sort refuses vertical merges and invalid
  column selectors; nested-table and pasted-table fixes; tracked cell-merge authors on paste.
- **Platform/UX**: macOS Save As attaches to the active document window (#9890); Open/Save As
  can start in a chosen default folder (#6745); chart appearances in HTML/RTF; image hyperlinks
  in PDF; accessibility checks cover visible stories; default Agent Control page.
- Security/hostile-input hardening continued across importers/exporters, fonts and pictures
  (release notes and `docs/gaps.md`), with readiness estimates unchanged.

## 2. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 685 live command ids (live `commands --json` agrees, 685); 686 unique literals − 3 fixtures + 2 ids by constant; 689 `CommandSpec::new` sites (683 at v0.20.1) | `crates/engine/src/cmd/`; constants `TOGGLE`/`TEXT` in `crates/engine/src/cmd/md_source.rs`; fixtures `test.boom`/`test.outer`/`test.slow` in `crates/engine/src/tests.rs` | implemented, live-confirmed |
| 2 | Catalog 517 / 529 (97.7%); 12 missing rows / 11 distinct ids (`insert.inkEquation` twice); headless yes 517 / no 12 (window 3, os 8, engine-gap 1) | `CATALOG` in `crates/engine/src/catalog.rs` (529 rows); `HEADLESS` in the same file; live `parity` | implemented metric, live-confirmed |
| 3 | 11 CLI subcommands: convert, info, text, inspect, render, run, commands, parity, validate, mcp, zotero | `SUBCOMMANDS` in `apps/wordcraft-cli/src/main.rs`; live `--help` | implemented, live-confirmed |
| 4 | 23 distinct CLI flags (+ `-h/--help`, `--version`); `--connect` accepted but deprecated and ignored | 21 `OptionSpec` names plus the two automation roots (`apps/wordcraft-cli/src/main.rs`, `apps/wordcraft-cli/src/automation_args.rs`); `take_connect`; live `--connect` note | implemented, live-confirmed |
| 5 | `validate` checks a `.docx` package structurally with 60 stable rules; verdicts 0/1/2 plus 3 for usage/IO; a clean sample exercised 58 of 60 | `crates/validate/src/lib.rs` (`RULES`, `Verdict`); live `{"verdict":"Pass",…}` with 58 `checks_run` ids, exit 0; a missing file exit 3 | implemented, live-confirmed |
| 6 | MCP server: 19 tools on desktop, 18 in wasm; resources `wordcraft://document` and `wordcraft://commands`; protocol `2025-06-18` | `crates/mcp/src/tools.rs` (`tool_definitions`, `agent_folders`), `crates/mcp/src/server.rs`; live `initialize`/`tools/list`/`resources/list`/`list_commands`/`agent_folders` | implemented, live-confirmed |
| 7 | Plain `mcp` is a live window client while the launcher AI-agents switch (and `AI-MCP` flag) is on; `--headless` or switch off requires both roots; `--when-closed launch|headless|error`; `agent_folders` reports folders | `crates/mcp/src/live.rs`; `apps/wordcraft-cli/src/main.rs` (`mcp_plan`, `MCP_NEEDS_ROOTS_OR_AGENTS`); `docs/mcp.md`; live headless handshake and `agent_folders` | implemented (live-path code/docs; switch not turned on) |
| 8 | Agent link: token `<settings>/agent-control.token`, discovery `<settings>/agent-connection.json`, challenge handshake, confinement to agent folders | `crates/ui-egui/src/agents.rs`; `docs/control-protocol.md` §The agent link; `docs/mcp.md` | implemented (GUI not launched) |
| 9 | Control channel: 29 documented methods; token `auth` once per connection or challenge handshake; legacy per-request `"key"` refused; `ui.quit` added | `docs/control-protocol.md` method table (29 rows); `apps/wordcraft/src/control_server.rs` tests; dispatch in `crates/ui-egui/src/control/handler.rs` | implemented (doc/code; GUI not launched) |
| 10 | Strict export: `strict` on save/saveAs/exportPdf/exportPng, `file.strictReport`, CLI `--strict` exit 3, schema 1 | `crates/engine/src/strict.rs`; `crates/engine/src/cmd/file.rs`; live `file.strictReport` → `{"schema":1,"strict":"passed",…}` and clean `convert --strict` exit 0 | implemented; refusal path code/docs only |
| 11 | Script job caps: 4 MiB, 100,000 commands, 64 outputs; relative paths resolve against the script folder; a failing command writes nothing | `apps/wordcraft-cli/src/script.rs` (unchanged this round) | implemented |
| 12 | `file.save` gained `ifUnchanged` (refuse when another program changed the document's own file) and `metricFontNotices` (PDF font-pair report) | `crates/engine/src/cmd/file.rs`; `crates/engine/src/io.rs` (`FileStamp`, `save_path_checked`) | implemented (code/docs) |
| 13 | Saving with a password to a non-encryptable format is refused unless `copy: true`; `convert`/`run --save` write plain copies | `crates/engine/src/cmd/file.rs` `check_keeps_password`; `apps/wordcraft-cli/src/main.rs` `plain_copy`; live refusal and live `convert`/`run --save` success | implemented, live-confirmed |
| 14 | Set As Default commands save into `<settings>/Normal.dotx` (≤ 8 MiB); headless has no store, so `scope:"new"` and `defaults.reset` fail | `crates/engine/src/normal_template.rs`; `crates/engine/src/cmd/defaults.rs`; live headless refusals and `scope:"document"` success | implemented, live-confirmed |
| 15 | Default document font is Inter; bundled; new documents name it; Aptos documents drawn in Inter are still flagged | `crates/doc/src/styles.rs` `BODY_FONT`/`HEADING_FONT`; `assets/fonts/`; `docs/adr/0002-inter-default-font.md` | implemented (code/docs) |
| 16 | Word 6.0/95 `.doc` opens with text/paragraphs/fields/tables/styles and basic formatting; no sections/headers/notes/pictures; protected/East Asian refused | `crates/docbin/src/lib.rs` (adapter to craft-doc-binary); `docs/file-format-parity.md` | implemented (shared code not read) |
| 17 | `format.set`/`para.set`/`styles.modify`/table-style `para`/`setDefault` props refuse unknown field names; `null` keeps current value | `crates/engine/src/lib.rs` `props`; `crates/engine/src/cmd/para/styles.rs`; `docs/mcp.md`; live `format.set` error | implemented, live-confirmed |
| 18 | 144 commands carry a default shortcut (all unique) | live `commands --json` (`shortcut` field, 144 non-empty of 685) | implemented metric, live-confirmed |
| 19 | Dialog name table has 106 names (`designSetDefault`, `resetDefaults` added) | `route` match in `crates/ui-egui/src/dialogs.rs`; `crates/ui-egui/src/dialogs/set_default.rs` | implemented metric |
| 20 | Formats open/save sets are 23 / 16 literals | `OPEN_EXTS` / `SAVE_EXTS` in `crates/engine/src/io.rs` | implemented |
| 21 | Multiple documents, one native window each (plus extra windows on one document); `doc` addresses a document, `view.switchWindows` a window | `crates/ui-egui/src/windows.rs`; `crates/engine/src/cmd/view.rs`; `docs/control-protocol.md` | implemented (desktop) |
| 22 | Web build exposes `window.wordcraft` over the same control requests and normalises the page helper’s screenshot `data` flag; no TCP control channel | `apps/wordcraft-web/src/api.rs`; `apps/wordcraft-web/src/host.rs`; `apps/wordcraft-web/src/page_params.rs` | implemented |
| 23 | `insert_table` takes 1–1000 rows of 1–63 cells, rectangular | `crates/engine/src/cmd/tools/actions.rs` | implemented |
| 24 | Personal templates are `.dotx`/`.dotm`, ≤500 entries, ≤64 categories, network folders refused, `file.saveTemplate` appends `.dotx` | `crates/engine/src/cmd/user_templates.rs` (unchanged this round) | implemented |
| 25 | Desktop recovery is per document at a 10 s cadence; no plaintext copy for protected documents; headless/CLI sessions create none | `crates/engine/src/recovery/desktop.rs` | implemented (desktop) |

Also verified with the same discipline: `file.printPdf` accepts
`pagesPerSheet: 1|2|4|6|9|16|"booklet"|"bookletReverse"` and `paper`
(`crates/engine/src/cmd/file.rs`); the web build is CI-checked; `xtask docx-corpus` runs
open/inspect/render/save/reopen over a local, never-committed corpus
(`xtask/src/docx_corpus.rs`); the macOS package copies and signs `wordcraft-cli` into
`Contents/MacOS/` (`packaging/macos/package.sh`), which the installed bundle confirms.

## 3. Count method and values (v0.20.1 -> v0.21.0)

| Surface | Method | v0.20.1 | v0.21.0 |
|---|---|---|---|
| Engine commands | live `commands --json`; static check = 686 unique literals − 3 fixtures + 2 ids by constant | 679 | **685** |
| `CommandSpec::new` sites | `grep -rho 'CommandSpec::new(' crates/ apps/` | 683 | **689** |
| Catalog rows | `CATALOG` pipe-delimited rows in `crates/engine/src/catalog.rs` | 524 | **529** |
| Catalog coverage | live `parity`; rows vs live ids | 512 / 524 (97.7%) | **517 / 529 (97.7%)** |
| Missing catalog rows | live `parity.missing` | 12 rows / 11 ids | 12 rows / 11 ids |
| Headless reach | live `parity.headless` | 512 yes / 12 no | 517 yes / 12 no (window 3, os 8, engine-gap 1) |
| CLI subcommands | `SUBCOMMANDS` array; live `--help` | 11 | **11** |
| CLI flags | 21 `OptionSpec` names + 2 automation roots; `--connect` deprecated | 22 | **23** (+ deprecated `--connect`) |
| MCP tools | live `tools/list`; `tool(` entries in `crates/mcp/src/tools.rs` | 18 | **19** desktop / 18 wasm |
| Control methods | methods table in `docs/control-protocol.md` | 28 | **29** |
| Interface languages | `LANGUAGES: [LangInfo; N]` | 30 | **30** |
| Proofing-menu languages | `PROOFING_LANGUAGES` length | 17 | **17** |
| Default shortcuts | non-empty `shortcut` in live `commands --json` | 144 | **144** (all unique) |
| Open / save extensions | `OPEN_EXTS` / `SAVE_EXTS` literals | 23 / 16 | **23 / 16** |
| Dialog names | distinct names in the `route` match in `crates/ui-egui/src/dialogs.rs` | 104 | **106** |
| Validate rules | entries in `RULES` (`crates/validate/src/lib.rs`) | 60 | **60** |
| craft-libs rev | `grep 'rev = ' Cargo.toml` | `ad10c35a…` | **`21804e1e7e523b7d17d6ad6b80d401eee3e14320`** |
| craft-i18n.rev | `head -1 craft-i18n.rev` | `217f4130…` | **`02f5956811881daad9ea25c87501671b1e140a97`** |

New command ids (set diff `v0.20.1` vs `v0.21.0`): `format.setDefault`, `para.setDefault`,
`layout.setDefault`, `styles.setDefault`, `defaults.reset`, `view.textSmoothing`. No command
ids were removed.

## 4. Doc-vs-code drift (code wins)

| Statement | Reality |
|---|---|
| `README.md` “422 commands”; `ROADMAP.md` “433 commands” | 685 live ids |
| `ROADMAP.md` headline “493 / 508 (97.0%)” | catalog **517 / 529 (97.7%)**; `docs/parity-checklist.md` is the generated, current table |
| `docs/mcp.md` `list_commands` “over 270 of them” | 685 commands |
| `docs/gaps.md` gap 7 “61 modal dialogs” | 106 names in the dialog table |
| `docs/gaps.md` gap 24 “140 (macOS) / 158 (Linux/Windows)” shortcuts | live macOS build: **144** commands with a shortcut |
| `docs/gaps.md` gap 11 “28 interface languages”, “hi … missing” | 30 languages, Hindi (`hi`) present (`crates/ui-egui/src/i18n.rs`) |
| `docs/localization-parity.md` says Hindi has no proofing, while `PROOFING_LANGUAGES` lists `hi-IN` | unresolved; treated as unverified |
| `docs/gaps.md` gap 6 cites `apps/wordcraft/src/print.rs` | path no longer exists; printing is `crates/ui-egui/src/printing.rs` + `craft::print` |
| `docs/gaps.md` gap 9 cites `crates/docx/src/crypt.rs` and a matching `docbin` file | both are gone; encryption is `crates/docx/src/lib.rs` re-exporting `craft_docx`, and `.doc` protection lives in craft-libs |
| `docs/gaps.md` gap 1 still says Word 6/95 are refused in older prose | gap 14 now says Word 6/95 open; the reader is partial (see §1) |
| Previous skill: “164 shortcut bindings” | corrected at v0.20.1 to 144; unchanged |

## 5. Uncertain / not verified

- The GUI was not launched, so ribbon layout, keytips, dialog rendering, accessibility-tree
  content, `ui.quit`, the agent link and windowless-root behaviour are cited to code, docs and
  the app's own tests only.
- The desktop control channel (`--control`) was not exercised: it needs the GUI. Its 29 methods,
  both auth paths, the agent-link token/discovery files and the transport limits (1 MiB line,
  10 s to authenticate, 30 s idle, 16 connections) are read from `docs/control-protocol.md` and
  `apps/wordcraft/src/control_server.rs`. The headless MCP path *was* exercised live.
- The live (`mcp` → open window) path was not exercised because it needs the launcher's AI-agents
  switch and a running window; the headless path, `agent_folders` and the refusal messages were.
- Strict-export refusal (exit 3) was not forced live: no document with a missing glyph or a
  dropped/undecodable picture was produced. `--strict` on a clean document exits 0, as observed.
- `ifUnchanged` (AutoSave) was read from code and docs, not forced against a concurrently modified
  file.
- craft-libs is not checked out. Its rev moved this release; its internals, codecs, Word 6/95
  reader and control transport are cited through this repo's docs, adapters and tests, never
  asserted. The Word 6/95 capability is a craft-doc-binary behaviour surfaced by this repo's docs.
- Format fidelity is the repo's own estimate (`docs/file-format-parity.md`), not a measurement:
  ODT ~90%, RTF ~50%, HTML ~65%, MHT ~60%, Flat OPC ~65%, Word 2003 XML ~55%.
- `cargo xtask docx-corpus` was not run; its caps and report fields come from
  `corpus/docx/README.md` and `xtask/src/docx_corpus.rs`.
- The Hindi proofing question (see §4) cannot be settled without craft-libs and craft-i18n.
- The new default font's effect on real layouts was not measured beyond the ADR's stated
  consequence (Inter is wider; page counts can grow).
- The open-issue count in gap 3 is stale and was not re-substituted.

## 6. CLI availability (measured 2026-12-10)

| Fact | Measured value |
|---|---|
| Installed bundle | 0.21.0, `ai.storyteller.wordcraft` |
| CLI inside the bundle | `/Applications/WordCraft.app/Contents/MacOS/wordcraft-cli`, Mach-O universal (x86_64 + arm64), 248,493,536 bytes |
| Bundle CLI version | `wordcraft-cli 0.21.0` |
| App binary version | `wordcraft 0.21.0 (261c6192)` |
| Release asset | `wordcraft-cli-0.21.0-macos-universal.zip` |
| Size | 115.3 MB — `content-length: 120870652` |
| `SHA256SUMS.txt` entry | `10affbdc798ba17bd5d136422ac94d460fe006fa738412f2d0fcc76b387dcfd0  wordcraft-cli-0.21.0-macos-universal.zip` |
| Release | `v0.21.0`, published 2026-12-09T14:37Z |
| On `PATH` | no `wordcraft-cli` on this machine (the launcher does not install one) |
| Source of the bundle copy | `packaging/macos/package.sh` builds, copies and signs `wordcraft-cli` into `Contents/MacOS/` |

What was run: the bundle's `WordCraft --version`, the bundle CLI's `--version`, `--help`,
`commands --json`, `parity --markdown`, `info`, `run` (template, file, `--cmd`, `--save`,
`--print`, `--script`), `convert` (plain, `--strict`, password/copy), `validate` (`--json` and
exit codes), `mcp` (headless `initialize`, `tools/list`, `resources/list`, `list_commands`,
`agent_folders`, plus refusal and `--connect` deprecation messages), and the new
`format.setDefault` / `defaults.reset` behaviours headlessly. `curl -fsSIL` on the release
asset and `curl -fsSL` on `SHA256SUMS.txt` gave the size and checksum; the asset was not
downloaded.

## 7. Verification commands (read-only apart from the throwaway temp directory)

```sh
git -C <clone> rev-parse HEAD                                    # 261c6192c03d90fe6de6ca2ccd4beae37f865159
git -C <clone> describe --tags                                   # v0.21.0
git -C <clone> diff --shortstat v0.20.1..HEAD                    # 415 files, +42175 / -4768
grep -rhoE 'CommandSpec::new\(\s*"[^"]+"' crates/ apps/ | sort -u | wc -l   # 686 literals (incl. 3 fixtures)
grep -rho 'CommandSpec::new(' crates/ apps/ | wc -l              # 689 sites
grep -c 'CommandSpec::new(' crates/engine/src/tests.rs           # 3 fixtures
grep -cE '^\s+tool\(' crates/mcp/src/tools.rs                    # 18 shared + agent_folders = 19 on desktop
grep -n 'const SUBCOMMANDS' apps/wordcraft-cli/src/main.rs        # 11 names
sed -n '9,35p' crates/engine/src/io.rs                           # OPEN_EXTS 23, SAVE_EXTS 16
grep -n 'LANGUAGES: \[LangInfo;' crates/ui-egui/src/i18n.rs       # 30
grep -n 'PROOFING_LANGUAGES' crates/ui-egui/src/ribbon/language.rs # 17
head -1 craft-i18n.rev                                            # 02f59568…
grep -n 'rev = ' Cargo.toml | head                                # 21804e1e…
"<bundle>/Contents/MacOS/WordCraft" --version                     # wordcraft 0.21.0 (261c6192)
"<bundle>/Contents/MacOS/wordcraft-cli" --version                 # wordcraft-cli 0.21.0
"<bundle>/Contents/MacOS/wordcraft-cli" commands --json | wc -l   # 685 (5,482 pretty-printed lines)
"<bundle>/Contents/MacOS/wordcraft-cli" parity                    # live 517, 97.7
```

## 8. Prior ledger carried forward (method and older claims)

The previous rounds' claim tables (v0.18.1 → v0.19.1 and v0.19.1 → v0.20.0) remain the
reference for claims this round did not re-derive but whose code paths still resolve at this
tag: AES/Standard DOCX encryption paths, ODT password support, the `.doc` reader, Zotero's
loopback rule, recovery cadence, printing options, strict-export reasons and caps, the web
page API, personal-template limits, script caps and validate rule provenance. The earlier
command-count corrections (652 at v0.15.1, 656 at v0.16.0, 671 at v0.18.1, 674 at v0.19.1,
679 at v0.20.0, **685 at v0.21.0**) remain as recorded; the shortcut count is **144**.
