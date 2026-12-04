# WordCraft — changes: 2026-12-04, v0.20.0 refresh

## 2026-12-04 — v0.20.0

Re-pinned: v0.19.1 (`5d658dc033f3139926839bffd6ae0eef558c210c`) -> **v0.20.0**
(`72798d3db1b1e61681e1c5e78007fce4a1ccaf11`, released 2026-12-04T09:30:20Z). Code diff
`v0.19.1..v0.20.0`: **1,048 files, +363,241 / −79,591** (`git diff --shortstat`). Almost all of it is
the interface port: ribbon, backstage, dialogs, panes, canvas chrome and keytips now run on the
shared **craft** framework, so many `crates/ui-egui/src/...` paths the previous skill cited moved or
disappeared.

**Installed bundle does not match.** `/Applications/WordCraft.app` still reports 0.19.1 and its
binary prints `wordcraft 0.19.1 (5d658dc0)`; `--help` lacks the new token flags and
`Contents/MacOS` holds only `WordCraft`. Every v0.20.0 fact below is therefore **read from source,
not observed in the bundle**, and the skill says so in its Audit basis.

Counts were re-measured with the methods named in `evidence.md`; test fixtures
(`test.boom`, `test.outer`, `test.slow`) are excluded everywhere.

| Surface | v0.19.1 | v0.20.0 | What moved |
|---|---:|---:|---|
| Engine commands (live ids) | 674 | **679** | +5, none removed: `edit.pasteNestedTable`, `review.acceptAndNext`, `review.rejectAndNext`, `shape.size`, `shape.rotation` |
| `CommandSpec::new(` sites | 677 | **683** | 682 under `crates/engine` + 1 in `crates/ui-egui/src/app/command_board.rs`; 3 test fixtures; 2 ids by constant in `md_source.rs` |
| Catalog coverage | 510 / 522 (97.7%) | **512 / 524 (97.7%)** | +2 rows, both `review.deleteComment` (Delete All Comments in Document, Delete All Resolved Comments); missing rows unchanged at 12 / 11 distinct; `docs/parity-checklist.md` prints 512 of 524 |
| CLI subcommands | 10 | **11** | +`validate` (new `crates/validate`, 60 rule ids; exit 0 pass / 1 fail / 2 incomplete / 3 usage-IO) |
| CLI flags | 22 (+help/version) | **22** (+help/version) | set unchanged; `validate` reuses `--json` |
| MCP tools | 18 | **18** | name set identical |
| Control-channel methods | 22 | **28** documented | auth handshake; input/dialog methods now supplied by craft-libs; `ui.press`/`ui.text`/`file.exportPng` method names gone |
| Interface languages | 29 | **30** | +Hindi (`hi`); `craft-i18n.rev` `e56d2624…` -> `217f4130…` |
| Proofing-menu languages | 16 | **17** | +`hi-IN`; repo docs still say Hindi is not proofed (flag, not claim) |
| Default shortcuts | 167 sites / 164 bindings | **172 sites / 164 bindings** | +5 `.key(` sites are all diff helpers in `cmd/tools/compare.rs` (3 -> 8), so no new binding |
| Open / save extensions | 23 / 16 | **23 / 16** | unchanged |
| Dialog names | 94 | **104** | +11 names, −1 (`saveChanges`: the prompt is still the `ui.saveChanges` command) |

**New automation at this tag.** `wordcraft-cli validate FILE [--json]` validates a `.docx` package
structurally (OPC/content types, relationships, XML well-formedness, id spaces, fields/tables,
media magic) with stable rule ids and three verdicts. The macOS package now puts `wordcraft-cli`
beside the app executable (`packaging/macos/package.sh`), so an installed v0.20.0 bundle has the
CLI without a separate download. The control channel authenticates **once per connection** with
`{"method":"auth","params":{"token":"…"}}`; the legacy per-request `"key"` field is refused. New
methods: `ui.accessTree` (accessibility tree with node ids), `ui.dialog.set`/`confirm`/`cancel`,
`ui.ime`, `ui.capsLock`, `ui.drop`, `ui.clipboard`, `ui.replayAt`, `ui.closeWindow`. `file.close`
takes `{"save": true}` (write, then close); `file.save`/`file.saveAs` take `{"copy": true}` (File ▸
Export writes a copy); repeated `--save` is honoured by `run`. `xtask docx-corpus` is an opt-in
open/render/save/reopen harness for a local (never committed) DOCX corpus. `parity` gained a
headless-reach summary (RFC-0052): 512 `yes`, 12 `no` (window 3, os 8, engine-gap 1), 0 partial or
unknown, from the new `HEADLESS` table in `crates/engine/src/catalog.rs`.

## Corrected this round

- **Control methods were counted by a set that no longer exists.** v0.19.1's 22 was 22 method
  strings in `crates/ui-egui/src/control/handler.rs`. After the port that file handles 16 methods;
  12 more (`ui.move`, `ui.drag`, `ui.release`, `ui.wheel`, `ui.key`, `ui.type`, `ui.ime`,
  `ui.capsLock`, `ui.drop`, `ui.dialog.set/confirm/cancel`) come from craft-libs'
  `craft::automation`, and `docs/control-protocol.md` documents 28. `ui.press` is gone (use
  `ui.click` with `hold: true`, then `ui.release`), `ui.text` became `ui.type`, and `file.exportPng`
  is reached as a command id (any unknown method name is a command id).
- **`WORDCRAFT_CONTROL_KEY` is gone.** The bridge reads `WORDCRAFT_CONTROL_TOKEN` (or the app's token
  file); the previous skill's environment list named the removed variable.
- **`wrote <path>` is on stderr**, not stdout (`apps/wordcraft-cli/src/main.rs`).
- **Gap 6 in `docs/gaps.md` cites `apps/wordcraft/src/print.rs`, which no longer exists.** Printing
  lives in `crates/ui-egui/src/printing.rs` and craft-libs' `craft::print`.
- **Gap 11 still says 28 interface languages and Hindi missing**, gap 7 still says "61 modal
  dialogs", gap 24 still says 140/158 shortcuts, `README.md` still says 422 commands and
  `ROADMAP.md` 433 commands / 493 of 508 — all stale against this tag's code.

## Method

- `git rev-parse HEAD` = `72798d3db1b1e61681e1c5e78007fce4a1ccaf11`, `git describe --tags` =
  `v0.20.0`. The shallow checkout carries the v0.19.1 and v0.20.0 tag objects, so every set diff
  below is a real tag-to-tag comparison, not a guess.
- Commands: `grep -rhoE 'CommandSpec::new\(\s*"[^"]+"' crates/ apps/ | sort -u`, plus the two
  `md_source.rs` constants, minus the three fixtures in `crates/engine/src/tests.rs`. Sites:
  `grep -rho 'CommandSpec::new(' crates/ apps/ | wc -l` = 683 (682 under `crates/engine`).
- Catalog: the `CATALOG` pipe table in `crates/engine/src/catalog.rs` (524 rows) checked id by id
  against the live set.
- MCP: `tool(` entries in `crates/mcp/src/tools.rs` (18). Control: the methods table in
  `docs/control-protocol.md` (28), cross-checked against the `match` arms in
  `crates/ui-egui/src/control/handler.rs`.
- CLI: `SUBCOMMANDS` in `apps/wordcraft-cli/src/main.rs` (11); distinct `OptionSpec` names plus
  `automation_args.rs`, excluding help/version (22).
- Dialogs: distinct names in the `route` match in `crates/ui-egui/src/dialogs.rs` (104; 103 dialogs
  + the `restrictEditing` pane).
- Languages: `LANGUAGES: [LangInfo; 30]` (`crates/ui-egui/src/i18n.rs`);
  `PROOFING_LANGUAGES: [(&str,&str); 17]` (`crates/ui-egui/src/ribbon/language.rs`).
- Shortcuts: `grep -rho '\.key(' crates/engine/src/cmd/` = 172; 8 are `opts.key(...)` diff helpers
  in `cmd/tools/compare.rs`.
- Extensions: `OPEN_EXTS` (23) / `SAVE_EXTS` (16) in `crates/engine/src/io.rs`.
- The installed bundle was run read-only for `--version` and `--help`; the GUI was never launched.
  `wordcraft-cli` was never run, so runtime behaviour is code- and doc-derived.

## Known gaps in this round

- No v0.20.0 binary to execute: the installed app is 0.19.1 and the release CLI was not downloaded.
  `commands --json`, `parity`, `validate`, `convert --strict` and a real conversion are read from
  code, not observed.
- craft-libs is not cloned (pinned at `5299d8d97dc04648dff735d1bd6f60bd18f10b35`); control-channel
  limits, input/dialog methods, DOCX/ODF/RTF codecs, proofing and the MCP protocol core are cited
  through this repo's docs, adapters and tests, never guessed.
- GUI-only behaviour (ribbon layout, keytips, dialog rendering, accessibility tree content) was not
  launched or seen; it is cited to code, docs and the app's own tests.

## Unchanged

- `.doc` is read-only; MHT opens but cannot be saved; no VBA execution; pictures PNG/JPEG/GIF/WebP/
  BMP/TIFF/WMF/EMF only; no SVG/ICO/HEIC.
- MCP protocol revision `2025-06-18`, resources `wordcraft://document` and `wordcraft://commands`,
  and `--connect` still refused; both automation roots still required.
- Script caps (4 MiB, 100,000 commands, 64 outputs), recovery cadence (10 s, per document, desktop
  only), printing options (`pagesPerSheet`, `paper`), Zotero commands and flags, template limits.
- Format fidelity self-estimates: ODT ~90%, RTF ~50%, HTML ~65%, MHT ~60%, Flat OPC ~65%, Word 2003
  XML ~55% (`docs/file-format-parity.md`).
