# WordCraft — evidence ledger (tag v0.20.0)

Audit basis: this checkout is tag **`v0.20.0`**, commit
**`72798d3db1b1e61681e1c5e78007fce4a1ccaf11`** ("packaging(linux): riscv64 smoke test …",
2026-12-04 02:27:41 UTC; release published 2026-12-04T09:30:20Z), shallow clone. Inspection date
**2026-12-04**. The installed bundle is **not** this tag: `/Applications/WordCraft.app`
(`ai.storyteller.wordcraft`, `CFBundleShortVersionString` 0.19.1) prints **`wordcraft 0.19.1
(5d658dc0)`** from `--version`, its `--help` lists only `--sample`, `--control`, `--version` and
`-h`, and `find /Applications/WordCraft.app -name wordcraft-cli` returns nothing. The GUI was never
launched and no v0.20.0 binary was executed, so every v0.20.0 claim below is derived from source,
docs and tests; the bundle's `--version`/`--help` are the only live observations.

## Round 2026-12-04 (refresh)

- Re-pinned v0.19.1 (`5d658dc0…`) -> **v0.20.0** (`72798d3d…`). Both tag objects are present in the
  shallow clone, so each set diff is tag-to-tag.
- Code diff `v0.19.1..HEAD`: **1,048 files, +363,241 / −79,591** (`git diff --shortstat`). The
  interface (ribbon, backstage, dialogs, panes, canvas chrome, keytips) was ported onto craft, so
  many `crates/ui-egui/src` paths from the previous skill moved or were deleted.
- craft-libs dependencies are pinned at **one rev**,
  `5299d8d97dc04648dff735d1bd6f60bd18f10b35` (was `93dac78c…`), in `Cargo.toml`
  (`[workspace.dependencies]` and `[patch.crates-io]`). craft-libs is not cloned; its behaviour is
  cited only through this repo's adapters, docs and tests.
- `craft-i18n.rev` moved `e56d2624afdda2f317af430c1f9d68a5f83935b4` ->
  `217f4130d7d3dbb21a160f23f6b0021918906cc0` (Hindi).
- Counts re-measured at the new tag (method and old/new values in §2): live commands **674 -> 679**;
  catalog **510/522 -> 512/524**; CLI subcommands **10 -> 11** (flags 22 unchanged); MCP tools **18**
  (unchanged names); control methods **22 -> 28 documented**; interface languages **29 -> 30**;
  proofing-menu languages **16 -> 17**; shortcut sites **167 -> 172**, bindings **164** (unchanged);
  open/save extensions **23/16** (unchanged); dialog names **94 -> 104**.
- Release asset re-measured: `wordcraft-cli-0.20.0-macos-universal.zip`,
  `content-length: 117603683` (112.2 MB), SHA256SUMS line
  `166998b57f4234caec1a28c4562b298f0787634ee7e1d1e14fa0495ee92f3d40`.
- Every newly cited repo-relative path was resolved against this checkout. Deleted paths from the
  previous skill (`apps/wordcraft/src/clipboard.rs`, `crates/docx/src/crypt.rs`,
  `crates/formats/src/odt/crypt.rs`, `crates/formats/src/rtf/`) were replaced with their new homes.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 679 live command ids; 683 `CommandSpec::new` sites (682 in `crates/engine`, 1 in `crates/ui-egui/src/app/command_board.rs`); 3 test fixtures; 2 ids by constant | `crates/engine/src/cmd/**`; constants `TOGGLE`/`TEXT` in `crates/engine/src/cmd/md_source.rs`; fixtures in `crates/engine/src/tests.rs` | implemented |
| 2 | +5 commands, none removed: `edit.pasteNestedTable`, `review.acceptAndNext`, `review.rejectAndNext`, `shape.size`, `shape.rotation` | `crates/engine/src/cmd/edit.rs:92`, `crates/engine/src/cmd/review.rs:65,68`, `crates/engine/src/cmd/objects/specs.rs:395,398`; tag-to-tag id diff | implemented |
| 3 | Catalog 512 / 524 (97.7%); 12 missing rows / 11 distinct ids; committed checklist agrees | `CATALOG` in `crates/engine/src/catalog.rs` (524 rows); `docs/parity-checklist.md` prints 512 of 524 | implemented metric |
| 4 | 11 CLI subcommands: convert, info, text, inspect, render, run, commands, parity, validate, mcp, zotero | `SUBCOMMANDS` in `apps/wordcraft-cli/src/main.rs:87`; usage text at `:16` | implemented |
| 5 | `validate` checks a `.docx` package structurally with 60 stable rules and verdicts 0/1/2 (plus 3 for usage/IO) | `crates/validate/src/lib.rs` (`validate_bytes`, `RULES`, `Verdict`), `apps/wordcraft-cli/src/main.rs:927–967` | implemented |
| 6 | 22 distinct CLI flags (+ `-h/--help`, `--version`); repeated `--save` honoured | `CONVERT_OPTIONS`/`RENDER_OPTIONS`/`RUN_OPTIONS`/… in `apps/wordcraft-cli/src/main.rs:341–391`, `apps/wordcraft-cli/src/automation_args.rs`; save collection at `:638–643` | implemented |
| 7 | Script job caps: 4 MiB, 100,000 commands, 64 outputs; relative paths resolve against the script folder | `apps/wordcraft-cli/src/script.rs:19–23` | implemented |
| 8 | MCP server: 18 tools, resources `wordcraft://document` and `wordcraft://commands`, protocol `2025-06-18` | `crates/mcp/src/tools.rs` (`tool_definitions`), `crates/mcp/src/server.rs:27–28`, `crates/mcp/src/tests.rs:27` | implemented |
| 9 | `mcp` requires both `--automation-read-root` and `--automation-write-root`; `--connect` refused; `--author` names the editor | `apps/wordcraft-cli/src/main.rs:376,381` (`MCP_NEEDS_ROOTS`, `MCP_CONNECT_REFUSED`), `:752–771` (the `mcp` arm); `docs/mcp.md` | implemented |
| 10 | Control channel: 28 documented methods; auth once per connection with `params.token`; legacy per-request `"key"` refused and connection closed | `docs/control-protocol.md` §Methods/§Token; `apps/wordcraft/src/control_server.rs` tests `a_connection_authenticates_once…` and `params_token_is_only_a_secret_for_auth`; dispatch in `crates/ui-egui/src/control/handler.rs` | implemented |
| 11 | New control methods include `ui.accessTree`, `ui.dialog.set/confirm/cancel`, `ui.ime`, `ui.capsLock`, `ui.drop`, `ui.clipboard`, `ui.replayAt`, `ui.closeWindow` | `docs/control-protocol.md`; handler arms in `crates/ui-egui/src/control/handler.rs:357–467`; craft-libs supplies input/dialog methods | implemented (craft-libs not read) |
| 12 | `file.close` takes `save` (write then close); `file.save`/`saveAs` take `copy` (File ▸ Export); `file.newFromTemplate` keeps `data`/`password`/`replaceBlank` | `crates/engine/src/cmd/file.rs:93,97,99`; `crates/engine/src/cmd/tools/specs.rs:125–129` | implemented |
| 13 | Multi-document, one native window per document (plus extra windows on one document); `doc` addresses a document, `view.switchWindows` a window | `crates/ui-egui/src/windows.rs` module docs; `crates/engine/src/cmd/view.rs:142–149`; `docs/control-protocol.md` §Open documents | implemented (desktop) |
| 14 | Strict export: `strict` on save/saveAs/exportPdf/exportPng, `file.strictReport`, CLI `--strict` exit 3, schema 1, 256-entry caps | `crates/engine/src/strict.rs:17`; `crates/engine/src/cmd/file.rs:97–123`; `crates/doc/src/missing.rs:8`; `crates/layout/src/missing.rs:17`; `apps/wordcraft-cli/tests/it/strict.rs` | implemented |
| 15 | Interface languages 30 (+Hindi); `craft-i18n.rev` `217f4130…` | `LANGUAGES: [LangInfo; 30]` in `crates/ui-egui/src/i18n.rs:80`; `craft-i18n.rev` | implemented (runtime catalog not embedded here) |
| 16 | Proofing-menu list is 17 tags (+`hi-IN`); Language packs install spelling/hyphenation for 75 pinned languages | `PROOFING_LANGUAGES: [(&str,&str); 17]` in `crates/ui-egui/src/ribbon/language.rs:11`; `crates/ui-egui/src/language_packs.rs`; `docs/mcp.md` §Language packs; `docs/gaps.md` gap 8 | implemented; Hindi proofing unverified |
| 17 | Dialog name table has 104 names (103 dialogs + the `restrictEditing` pane) | `route` match in `crates/ui-egui/src/dialogs.rs:50–103` | implemented metric |
| 18 | 172 `.key(` sites in `cmd/`, 8 are diff helpers, 164 command bindings | `grep` over `crates/engine/src/cmd/`; helpers in `crates/engine/src/cmd/tools/compare.rs` | implemented metric |
| 19 | Formats open/save sets are 23 / 16 literals | `OPEN_EXTS`/`SAVE_EXTS` in `crates/engine/src/io.rs:9–36` | implemented |
| 20 | Formats and proofing delegate to craft-libs at rev `5299d8d9…`: DOCX, DOC binary, RTF, ODF, image codecs, zip, PDF, proofing | `Cargo.toml`; `crates/docx/src/lib.rs` (`pub use craft_docx::…`), `crates/docbin/src/lib.rs`, `crates/formats/src/odt.rs` (`pub use craft_odf::text::…`) | implemented (shared code not read) |

Also verified with the same discipline: personal templates are `.dotx`/`.dotm`, ≤500 entries, ≤64 categories, network folders refused, and `file.saveTemplate` appends `.dotx`
(`crates/engine/src/cmd/user_templates.rs:19–35,470–479`); desktop recovery is per document at a 10 s cadence with no plaintext copy for protected documents
(`crates/engine/src/recovery/desktop.rs:11`); the web build exposes `window.wordcraft` with no TCP control channel (`apps/wordcraft-web/src/api.rs`);
`xtask docx-corpus` runs open/inspect/render/save/reopen over a local, never-committed corpus (`xtask/src/docx_corpus.rs`, `corpus/docx/README.md`); and the
macOS package puts `wordcraft-cli` beside the app executable (`packaging/macos/package.sh:121–123`). `parity` also reports headless reach from the new `HEADLESS` table
(512 yes, 12 no — window 3, os 8, engine-gap 1; `crates/engine/src/catalog.rs`, `docs/parity-checklist.md`).

## 2. Count method and values (v0.19.1 -> v0.20.0)

| Surface | Method | v0.19.1 | v0.20.0 |
|---|---|---:|---:|
| Engine commands | distinct literal `CommandSpec::new("…")` ids + ids-by-constant, minus fixtures in `crates/engine/src/tests.rs` | 674 | **679** |
| `CommandSpec::new` sites | `grep -rho 'CommandSpec::new(' crates/ apps/` | 677 | **683** |
| Catalog coverage | `CATALOG` rows in `crates/engine/src/catalog.rs` vs live ids | 510 / 522 | **512 / 524 (97.7%)** |
| Missing catalog rows | rows whose id is absent from the registry | 12 rows / 11 ids | 12 rows / 11 ids |
| CLI subcommands | `SUBCOMMANDS` array | 10 | **11** |
| CLI flags | distinct `OptionSpec` names + `automation_args.rs`, excluding help/version | 22 | 22 |
| MCP tools | `tool(` entries in `crates/mcp/src/tools.rs` | 18 | 18 (same names) |
| Control methods | methods table in `docs/control-protocol.md` | 22 (22 handler strings) | **28** |
| Interface languages | `LANGUAGES: [LangInfo; N]` | 29 | **30** |
| Proofing-menu languages | `PROOFING_LANGUAGES` length | 16 | **17** |
| Shortcut sites | `grep -rho '\.key(' crates/engine/src/cmd/` | 167 | **172** |
| Command bindings | shortcut sites minus diff helpers in `cmd/tools/compare.rs` | 164 (3 helpers) | **164** (8 helpers) |
| Open / save extensions | `OPEN_EXTS` / `SAVE_EXTS` literals (`wcraft.json` counted once) | 23 / 16 | 23 / 16 |
| Dialog names | distinct names in the `route` match in `crates/ui-egui/src/dialogs.rs` | 94 (94 `Dialog::name` arms) | **104** |
| Validate rules | entries in `RULES` (`crates/validate/src/lib.rs`) | — | **60** |

Two measures changed with the interface port and are not literal repeats of the previous method:
control methods were counted as method strings in `control/handler.rs` at v0.19.1 (22), but 12 of
the 28 are now implemented in craft-libs, so this round counts the documented method table and says
where each lives; dialog names were `Dialog::name` arms at v0.19.1 (94), and that enum is gone, so
this round counts the `route` name table (104). `CHANGES.md` records both re-basings.

## 3. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `README.md` "422 commands"; `ROADMAP.md` "433 commands", "493 / 508" | 679 live ids; catalog 512/524 |
| `docs/mcp.md` `list_commands` "over 270 of them" | 679 commands |
| `docs/gaps.md` gap 7 "61 modal dialogs" | 104 names in the dialog table (103 dialogs) |
| `docs/gaps.md` gap 24 "140 (macOS) / 158 (Linux/Windows)" shortcuts | 172 `.key(` sites / 164 bindings; `docs/ui-parity.md` uses yet another measure (152 commands, 172 combinations) |
| `docs/gaps.md` gap 11 "28 interface languages", "hi … missing" | 30 languages, Hindi (`hi`) present (`crates/ui-egui/src/i18n.rs`) |
| `docs/gaps.md` gap 3 "197 open issues (2026-10-12)" | a 2026-10-12 snapshot; not re-measured here |
| `docs/gaps.md` gap 6 cites `apps/wordcraft/src/print.rs` | path no longer exists; printing is `crates/ui-egui/src/printing.rs` + `craft::print` |
| `docs/gaps.md` gap 9 cites `crates/docx/src/crypt.rs` | file removed; encryption is `crates/docx/src/lib.rs` re-exporting `craft_docx` |
| `docs/localization-parity.md` says Hindi has no proofing, while `PROOFING_LANGUAGES` lists `hi-IN` | unresolved; treated as unverified, not as proofing support |

## 4. Uncertain / not verified

- The v0.20.0 binary was not run. All runtime behaviour — exit codes, `validate` output, conversion,
  strict refusal, MCP tool replies, control replies — is read from code, docs and tests. The
  installed app is 0.19.1 and its `--help` does not even list the new token flags.
- craft-libs is not checked out. The control transport's connection limits (16 concurrent, 10 s to
  authenticate, 30 s idle, 1 MiB line), the input/dialog methods, the DOCX/ODF/RTF codecs, PDF
  backend, proofing engine and MCP protocol core live there; this ledger cites them only through
  `docs/control-protocol.md`, `docs/mcp.md`, the adapters and the app's tests, and never asserts
  their internals.
- Format fidelity is the repo's own estimate (`docs/file-format-parity.md`), not a measurement:
  ODT ~90%, RTF ~50%, HTML ~65%, MHT ~60%, Flat OPC ~65%, Word 2003 XML ~55%.
- GUI-only behaviour (ribbon layout, keytips, dialog rendering, accessibility-tree content,
  windowless-root differences) was not launched or observed.
- `cargo xtask docx-corpus`'s caps and report fields are read from `corpus/docx/README.md` and
  `xtask/src/docx_corpus.rs`; the harness was not run.
- The Hindi proofing question (see §3) cannot be settled without craft-libs and craft-i18n.
- The open-issue count in gap 3 is stale; GitHub's live count includes pull requests, so it was not
  substituted.

## 5. CLI availability (measured 2026-12-04)

| Fact | Measured value |
|---|---|
| Release asset | `wordcraft-cli-0.20.0-macos-universal.zip` |
| Size | 112.2 MB — `content-length: 117603683` on the release asset |
| `SHA256SUMS.txt` entry | `166998b57f4234caec1a28c4562b298f0787634ee7e1d1e14fa0495ee92f3d40  wordcraft-cli-0.20.0-macos-universal.zip` |
| Release | `v0.20.0`, published 2026-12-04T09:30:20Z |
| Installed bundle | `Contents/MacOS` holds only `WordCraft`; `find "/Applications/WordCraft.app" -name wordcraft-cli` -> nothing (0.19.1) |
| Source of the bundle copy | `packaging/macos/package.sh:121–123` copies `wordcraft-cli` to `Contents/MacOS/wordcraft-cli` for v0.20.0 |
| On `PATH` | no `wordcraft-cli` on this machine |

What was run: `curl -fsSIL` on the release asset (HTTP 200, `content-length: 117603683`),
`curl -fsSL` on `SHA256SUMS.txt` and `grep -F` for the asset line, the bundle `find`, and the
installed binary's `--version`/`--help`. The CLI itself was not downloaded or executed, so every
count above stays code-derived.

## 6. Verification commands (read-only)

```sh
git -C <clone> rev-parse HEAD                                    # 72798d3db1b1e61681e1c5e78007fce4a1ccaf11
git -C <clone> describe --tags                                   # v0.20.0
git -C <clone> diff --shortstat v0.19.1..HEAD                    # 1048 files, +363241 / -79591
grep -rhoE 'CommandSpec::new\(\s*"[^"]+"' crates/ apps/ | sort -u | wc -l   # 680 literal ids (incl. 3 fixtures)
grep -rho 'CommandSpec::new(' crates/ apps/ | wc -l              # 683 sites
grep -c 'CommandSpec::new(' crates/engine/src/tests.rs           # 3 fixtures
grep -cE '^\s+tool\(' crates/mcp/src/tools.rs                    # 18
grep -n 'const SUBCOMMANDS' apps/wordcraft-cli/src/main.rs        # 11 names
grep -rho '\.key(' crates/engine/src/cmd/ | wc -l                # 172
sed -n '9,36p' crates/engine/src/io.rs                           # OPEN_EXTS 23, SAVE_EXTS 16
grep -n 'LANGUAGES: \[LangInfo;' crates/ui-egui/src/i18n.rs       # 30
grep -n 'PROOFING_LANGUAGES' crates/ui-egui/src/ribbon/language.rs # 17
head -1 craft-i18n.rev                                            # 217f4130…
grep -n 'rev = ' Cargo.toml | head                               # 5299d8d9…
"<bundle>/Contents/MacOS/WordCraft" --version                     # wordcraft 0.19.1 (5d658dc0)
```

## 7. Prior ledger carried forward (method and older claims)

The previous round's claim table (v0.18.1 -> v0.19.1) remains the reference for claims this round
did not re-derive: AES/Standard DOCX encryption paths, ODT password support, the `.doc` reader,
Zotero's loopback rule, recovery cadence, printing options, strict-export reasons and caps, and the
web page API. Their paths were re-resolved at this tag and the deleted ones replaced (see §1). The
earlier command-count corrections (652 at v0.15.1, 656 at v0.16.0, 671 at v0.18.1, 674 at v0.19.1)
and the earlier language/proofing/shortcut corrections remain as recorded.
