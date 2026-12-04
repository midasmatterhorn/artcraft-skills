# WordCraft — evidence ledger (tag v0.20.1)

Audit basis: this checkout is tag **`v0.20.1`**, commit
**`f2e6403b9cf5284ea13101187aa365842a438f8e`** ("Merge pull request #8914 from
storytold/release-0.20.1-hotfix", 2026-12-04 12:45:16 −0600; release published
2026-12-04T20:49Z), shallow clone. Inspection date **2026-12-05**.

The installed bundle **is** this tag: `/Applications/WordCraft.app`
(`ai.storyteller.wordcraft`, `CFBundleShortVersionString` 0.20.1) prints
**`wordcraft 0.20.1 (f2e6403b)`** from `--version`, and its bundled
`Contents/MacOS/wordcraft-cli` prints **`wordcraft-cli 0.20.1`**. Unlike the previous round
(bundle 0.19.1, no CLI), every automation count could be checked twice — statically at this tag
and live through that CLI, headlessly, in a throwaway temporary directory. The GUI was never
launched; no build and no commit was made in the checkout.

## Round 2026-12-05 (refresh)

- Re-pinned v0.20.0 (`72798d3d…`) -> **v0.20.1** (`f2e6403b…`). Both tag objects are present in
  the shallow clone, so the diff and the id-set comparison are tag-to-tag.
- Code diff `v0.20.0..v0.20.1`: **3 files, +157 / −157** (`git diff --shortstat`); the shallow
  clone shows one merge commit, `f2e6403`. The files are `Cargo.toml`, `Cargo.lock` and
  `crates/ui-egui/Cargo.toml`; **no Rust source changed**, so every set enumerated below is
  byte-identical to v0.20.0.
- craft-libs dependencies are pinned at **one rev**,
  `ad10c35ae545f0fb816364381a1a8154012b2359` (was `5299d8d9…`), in `[workspace.dependencies]`,
  the `[patch.crates-io]` block and `crates/ui-egui/Cargo.toml`; `Cargo.lock` carries 96
  references to the new rev and none to the old. craft-libs is not cloned; its behaviour is cited
  only through this repo's adapters, docs and tests.
- `craft-i18n.rev` did **not** move: `217f4130d7d3dbb21a160f23f6b0021918906cc0`.
- The release note states one change: window maximize and full screen on Windows again (#8838) —
  outside macOS and not exercised.
- Counts re-measured at the new tag and live (method and values in §2): live commands **679**
  (identical); catalog **512/524**, headless yes 512 / no 12 (identical); CLI subcommands **11**,
  flags **22**; MCP tools **18** by name; control methods **28** documented; interface languages
  **30**; proofing-menu languages **17**; open/save extensions **23/16**; dialog names **104**;
  validate rules **60**. **Default shortcuts were re-measured correctly as 144 commands** — the
  previous skill's 164 came from counting `.key(` call sites and is wrong (see §3).
- Release asset re-measured: `wordcraft-cli-0.20.1-macos-universal.zip`,
  `content-length: 117589298` (112.1 MB), SHA256SUMS line
  `939bcb44ba1530862e772e3733d99973206078add13b363b9db0d4f7c9d02f6d`. Not downloaded.
- Every cited repo-relative path was re-resolved against this checkout.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 679 live command ids (live `commands --json` agrees, 679); 680 unique literals − 3 fixtures + 2 ids by constant; 683 `CommandSpec::new` sites (682 in `crates/engine`, 1 in `crates/ui-egui/src/app/command_board.rs`) | `crates/engine/src/cmd/**`; constants `TOGGLE`/`TEXT` in `crates/engine/src/cmd/md_source.rs`; fixtures `test.boom`/`test.outer`/`test.slow` in `crates/engine/src/tests.rs` | implemented, live-confirmed |
| 2 | Catalog 512 / 524 (97.7%); 12 missing rows / 11 distinct ids (`insert.inkEquation` twice); headless yes 512 / no 12 (window 3, os 8, engine-gap 1, partial 0, unknown 0) | `CATALOG` in `crates/engine/src/catalog.rs` (524 rows); `HEADLESS` in the same file; live `parity` | implemented metric, live-confirmed |
| 3 | 11 CLI subcommands: convert, info, text, inspect, render, run, commands, parity, validate, mcp, zotero | `SUBCOMMANDS` in `apps/wordcraft-cli/src/main.rs:87`; live `--help` | implemented, live-confirmed |
| 4 | 22 distinct CLI flags (+ `-h/--help`, `--version`); repeated `--save` honoured | 20 `OptionSpec` names plus the two automation roots (`apps/wordcraft-cli/src/main.rs:341–391`, `apps/wordcraft-cli/src/automation_args.rs`); live `--help` | implemented, live-confirmed |
| 5 | `validate` checks a `.docx` package structurally with 60 stable rules, verdicts 0/1/2 plus 3 for usage/IO | `crates/validate/src/lib.rs` (`validate_bytes`, `RULES`, `Verdict`); live run: `{"verdict":"Pass",…}` with 60 `checks_run`, exit 0; a missing file exit 3 | implemented, live-confirmed |
| 6 | MCP server: 18 tools, resources `wordcraft://document` and `wordcraft://commands`, protocol `2025-06-18` | `crates/mcp/src/tools.rs` (`tool_definitions`), `crates/mcp/src/server.rs:28–29`; live `initialize`/`tools/list`/`resources/list` | implemented, live-confirmed |
| 7 | `mcp` requires both automation roots; `--connect` is refused; `--author` names the editor | `apps/wordcraft-cli/src/main.rs:376,381` (`MCP_NEEDS_ROOTS`, `MCP_CONNECT_REFUSED`); live refusal messages; `docs/mcp.md` | implemented, live-confirmed |
| 8 | Control channel: 28 documented methods; auth once per connection with `params.token`; legacy per-request `"key"` refused | `docs/control-protocol.md` §Methods/§Token; `apps/wordcraft/src/control_server.rs` tests; dispatch in `crates/ui-egui/src/control/handler.rs` | implemented (doc/code; GUI not launched) |
| 9 | Strict export: `strict` on save/saveAs/exportPdf/exportPng, `file.strictReport`, CLI `--strict` exit 3, schema 1 | `crates/engine/src/strict.rs:17`; `crates/engine/src/cmd/file.rs:97–123`; live `file.strictReport` → `{"schema":1,"strict":"passed",…}`; `apps/wordcraft-cli/tests/it/strict.rs` | implemented; refusal path code/docs only |
| 10 | Script job caps: 4 MiB, 100,000 commands, 64 outputs; relative paths resolve against the script folder; a failing command writes nothing | `apps/wordcraft-cli/src/script.rs:19–23`; live: a 6-output script wrote all six, a script with a bad first command exited 1 with `command 1 (id): …` and wrote no file | implemented, live-confirmed |
| 11 | 144 commands carry a default shortcut (all unique) | live `commands --json` (`shortcut` field, 144 non-empty of 679) | implemented metric, live-confirmed |
| 12 | Multiple documents, one native window each (plus extra windows on one document); `doc` addresses a document, `view.switchWindows` a window | `crates/ui-egui/src/windows.rs` module docs; `crates/engine/src/cmd/view.rs:142–149`; `docs/control-protocol.md` §Open documents; live `list_documents` | implemented (desktop) |
| 13 | Personal templates are `.dotx`/`.dotm`, ≤500 entries, ≤64 categories, network folders refused, `file.saveTemplate` appends `.dotx` | `crates/engine/src/cmd/user_templates.rs:22–24,40,248–250` | implemented |
| 14 | Desktop recovery is per document at a 10 s cadence; no plaintext copy for protected documents; headless/CLI sessions create none | `crates/engine/src/recovery/desktop.rs:11` | implemented (desktop) |
| 15 | `insert_table` takes 1–1000 rows of 1–63 cells, rectangular | `crates/engine/src/cmd/tools/actions.rs:476–483` | implemented |
| 16 | Markdown Source accepts up to 2 MB and refuses edits while open | `crates/engine/src/cmd/md_source.rs:25,127,211` | implemented |
| 17 | Dialog name table has 104 names (103 dialogs + the `restrictEditing` pane) | `route` match in `crates/ui-egui/src/dialogs.rs:50–102` | implemented metric |
| 18 | Formats open/save sets are 23 / 16 literals | `OPEN_EXTS`/`SAVE_EXTS` in `crates/engine/src/io.rs:9–35` | implemented |
| 19 | Interface languages 30; proofing-menu languages 17; `craft-i18n.rev` `217f4130…` | `LANGUAGES: [LangInfo; 30]` in `crates/ui-egui/src/i18n.rs:80`; `PROOFING_LANGUAGES: [(&str,&str); 17]` in `crates/ui-egui/src/ribbon/language.rs:11`; `craft-i18n.rev` | implemented (runtime catalog not embedded here) |
| 20 | Formats and proofing delegate to craft-libs at rev `ad10c35a…`: DOCX, DOC binary, RTF, ODF, image codecs, zip, PDF, proofing | `Cargo.toml`; `crates/docx/src/lib.rs` (`pub use craft_docx::…`), `crates/docbin/src/lib.rs`, `crates/formats/src/odt.rs` (`pub use craft_odf::text::…`) | implemented (shared code not read) |

Also verified with the same discipline: the web build exposes `window.wordcraft` with no TCP
control channel (`apps/wordcraft-web/src/api.rs`); `xtask docx-corpus` runs
open/inspect/render/save/reopen over a local, never-committed corpus (`xtask/src/docx_corpus.rs`,
`corpus/docx/README.md`); the macOS package copies and signs `wordcraft-cli` into
`Contents/MacOS/` (`packaging/macos/package.sh`), which the installed bundle confirms;
`file.printPdf` accepts `pagesPerSheet: 1|2|4|6|9|16|"booklet"|"bookletReverse"`
(`crates/engine/src/cmd/file.rs:134`).

## 2. Count method and values (v0.20.0 -> v0.20.1)

| Surface | Method | v0.20.0 | v0.20.1 |
|---|---|---:|---:|
| Engine commands | live `commands --json`; static check = 680 unique literals − 3 fixtures + 2 ids by constant | 679 | **679** |
| `CommandSpec::new` sites | `grep -rho 'CommandSpec::new(' crates/ apps/` | 683 | **683** |
| Catalog coverage | live `parity`; `CATALOG` rows (524) vs live ids | 512 / 524 | **512 / 524 (97.7%)** |
| Missing catalog rows | live `parity.missing` | 12 rows / 11 ids | 12 rows / 11 ids |
| Headless reach | live `parity.headless` | 512 yes / 12 no | 512 yes / 12 no |
| CLI subcommands | `SUBCOMMANDS` array; live `--help` | 11 | **11** |
| CLI flags | 20 `OptionSpec` names + 2 automation roots | 22 | **22** |
| MCP tools | live `tools/list`; `tool(` entries in `crates/mcp/src/tools.rs` | 18 | **18** (same names) |
| Control methods | methods table in `docs/control-protocol.md` | 28 | **28** |
| Interface languages | `LANGUAGES: [LangInfo; N]` | 30 | **30** |
| Proofing-menu languages | `PROOFING_LANGUAGES` length | 17 | **17** |
| Default shortcuts | non-empty `shortcut` in live `commands --json` | **not measured correctly (reported 164)** | **144** |
| Open / save extensions | `OPEN_EXTS` / `SAVE_EXTS` literals | 23 / 16 | 23 / 16 |
| Dialog names | distinct names in the `route` match in `crates/ui-egui/src/dialogs.rs` | 104 | **104** |
| Validate rules | entries in `RULES` (`crates/validate/src/lib.rs`) | 60 | **60** |

## 3. Doc-vs-code drift and one corrected measure (code wins)

| Statement | Reality |
|---|---|
| `README.md` "422 commands"; `ROADMAP.md` "433 commands", "493 / 508" | 679 live ids; catalog 512/524 |
| `docs/mcp.md` `list_commands` "over 270 of them" | 679 commands |
| `docs/gaps.md` gap 7 "61 modal dialogs" | 104 names in the dialog table (103 dialogs) |
| `docs/gaps.md` gap 24 "140 (macOS) / 158 (Linux/Windows)" shortcuts | live macOS build: **144** commands with a shortcut |
| Previous skill: "172 `.key()` sites, 164 bindings" | 172 `.key(` occurrences in `crates/engine/src/cmd/`, but 50 pass a computed argument (comparison/map keys, 8 in `crates/engine/src/cmd/tools/compare.rs`) and only 122 pass a shortcut literal; the registry is the truth at **144** |
| `docs/gaps.md` gap 11 "28 interface languages", "hi … missing" | 30 languages, Hindi (`hi`) present (`crates/ui-egui/src/i18n.rs`) |
| `docs/gaps.md` gap 6 cites `apps/wordcraft/src/print.rs` | path no longer exists; printing is `crates/ui-egui/src/printing.rs` + `craft::print` |
| `docs/gaps.md` gap 9 cites `crates/docx/src/crypt.rs` | file removed; encryption is `crates/docx/src/lib.rs` re-exporting `craft_docx` |
| `docs/localization-parity.md` says Hindi has no proofing, while `PROOFING_LANGUAGES` lists `hi-IN` | unresolved; treated as unverified |
| "Shortcuts are 164" in the previous skill | miscount; the live registry exposes 144 (see above) |

## 4. Uncertain / not verified

- The GUI was not launched, so ribbon layout, keytips, dialog rendering, accessibility-tree
  content and windowless-root behaviour are cited to code, docs and the app's own tests only.
- The desktop control channel (`--control`) was not exercised: it needs the GUI. Its 28 methods,
  the token handshake and the transport limits (1 MiB line, 10 s to authenticate, 30 s idle,
  16 connections) are read from `docs/control-protocol.md` and `apps/wordcraft/src/control_server.rs`.
  The MCP path *was* exercised live.
- Strict-export refusal (exit 3) was not forced live: no document with a missing glyph or a
  dropped picture was produced. `--strict` on a clean document exits 0, as observed.
- craft-libs is not checked out. The rev moved this release; its internals, its codecs and the
  control transport are cited through this repo's docs, adapters and tests, never asserted.
- Format fidelity is the repo's own estimate (`docs/file-format-parity.md`), not a measurement:
  ODT ~90%, RTF ~50%, HTML ~65%, MHT ~60%, Flat OPC ~65%, Word 2003 XML ~55%.
- `cargo xtask docx-corpus` was not run; its caps and report fields come from
  `corpus/docx/README.md` and `xtask/src/docx_corpus.rs`.
- The Hindi proofing question (see §3) cannot be settled without craft-libs and craft-i18n.
- The open-issue count in gap 3 is stale and was not re-substituted.

## 5. CLI availability (measured 2026-12-05)

| Fact | Measured value |
|---|---|
| Installed bundle | 0.20.1, `ai.storyteller.wordcraft` |
| CLI inside the bundle | `/Applications/WordCraft.app/Contents/MacOS/wordcraft-cli`, Mach-O universal (x86_64 + arm64), 240,654,448 bytes |
| Bundle CLI version | `wordcraft-cli 0.20.1` |
| App binary version | `wordcraft 0.20.1 (f2e6403b)` |
| Release asset | `wordcraft-cli-0.20.1-macos-universal.zip` |
| Size | 112.1 MB — `content-length: 117589298` |
| `SHA256SUMS.txt` entry | `939bcb44ba1530862e772e3733d99973206078add13b363b9db0d4f7c9d02f6d  wordcraft-cli-0.20.1-macos-universal.zip` |
| Release | `v0.20.1`, published 2026-12-04T20:49Z |
| On `PATH` | no `wordcraft-cli` on this machine (the launcher does not install one) |
| Source of the bundle copy | `packaging/macos/package.sh` builds, copies and signs `wordcraft-cli` into `Contents/MacOS/` |

What was run: the bundle's `WordCraft --version`/`--help`, the bundle CLI's `--version`,
`--help`, `commands --json`, `parity`, `info`, `run` (template, file, `--cmd`, `--script`,
`--print`, `--save`), `convert` (plain and `--strict`), `validate` (`--json` and exit codes) and
an MCP stdio session (`initialize`, `tools/list`, `resources/list`, `list_commands`,
`new_document`, `execute`, `render_page`, and the four app-only tools). `curl -fsSIL` on the
release asset and `curl -fsSL` on `SHA256SUMS.txt` gave the size and checksum; the asset was not
downloaded.

## 6. Verification commands (read-only apart from the throwaway temp directory)

```sh
git -C <clone> rev-parse HEAD                                    # f2e6403b9cf5284ea13101187aa365842a438f8e
git -C <clone> describe --tags                                   # v0.20.1
git -C <clone> diff --shortstat v0.20.0..HEAD                    # 3 files, +157 / -157
git -C <clone> diff --name-only v0.20.0..HEAD                    # Cargo.lock Cargo.toml crates/ui-egui/Cargo.toml
grep -rhoE 'CommandSpec::new\(\s*"[^"]+"' crates/ apps/ | sort -u | wc -l   # 680 literals (incl. 3 fixtures)
grep -rho 'CommandSpec::new(' crates/ apps/ | wc -l              # 683 sites
grep -c 'CommandSpec::new(' crates/engine/src/tests.rs           # 3 fixtures
grep -cE '^\s+tool\(' crates/mcp/src/tools.rs                    # 18
grep -n 'const SUBCOMMANDS' apps/wordcraft-cli/src/main.rs        # 11 names
sed -n '9,33p' crates/engine/src/io.rs                           # OPEN_EXTS 23, SAVE_EXTS 16
grep -n 'LANGUAGES: \[LangInfo;' crates/ui-egui/src/i18n.rs       # 30
grep -n 'PROOFING_LANGUAGES' crates/ui-egui/src/ribbon/language.rs # 17
head -1 craft-i18n.rev                                            # 217f4130…
grep -n 'rev = ' Cargo.toml | head                                # ad10c35a…
"<bundle>/Contents/MacOS/WordCraft" --version                     # wordcraft 0.20.1 (f2e6403b)
"<bundle>/Contents/MacOS/wordcraft-cli" --version                 # wordcraft-cli 0.20.1
"<bundle>/Contents/MacOS/wordcraft-cli" commands --json | wc -l   # 679
"<bundle>/Contents/MacOS/wordcraft-cli" parity                    # live 512, 97.7
```

## 7. Prior ledger carried forward (method and older claims)

The previous rounds' claim tables (v0.18.1 → v0.19.1 and v0.19.1 → v0.20.0) remain the reference
for claims this round did not re-derive but whose code paths are byte-identical at this tag (no
source file changed between v0.20.0 and v0.20.1): AES/Standard DOCX encryption paths, ODT
password support, the `.doc` reader, Zotero's loopback rule, recovery cadence, printing options,
strict-export reasons and caps, the web page API, and the personal-template limits. Their paths
were re-resolved at this tag. The earlier command-count corrections (652 at v0.15.1, 656 at
v0.16.0, 671 at v0.18.1, 674 at v0.19.1, 679 at v0.20.0) and the earlier language/proofing
corrections remain as recorded; the shortcut count is corrected to 144 here.
