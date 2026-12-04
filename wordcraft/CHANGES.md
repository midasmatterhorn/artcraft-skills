# WordCraft — changes: 2026-12-05, v0.20.1 refresh

## 2026-12-05 — v0.20.1

Re-pinned: v0.20.0 (`72798d3db1b1e61681e1c5e78007fce4a1ccaf11`) -> **v0.20.1**
(`f2e6403b9cf5284ea13101187aa365842a438f8e`, released 2026-12-04T20:49Z). Code diff
`v0.20.0..v0.20.1` (`git diff --shortstat`): **3 files, +157 / −157** across the release's merge
commit (the round addendum counts the PR commit it merges as well). No Rust source file changed —
only `Cargo.toml`, `Cargo.lock` and `crates/ui-egui/Cargo.toml`.

The release is a version bump plus a **craft-libs re-pin**,
`5299d8d97dc04648dff735d1bd6f60bd18f10b35` -> **`ad10c35ae545f0fb816364381a1a8154012b2359`**
(every `craft-*` dependency and all eight `[patch.crates-io]` entries). The release note's only
stated change is window maximize and full screen on Windows again (#8838) — nothing macOS-visible.

**The installed bundle now matches the tag.** `/Applications/WordCraft.app` reports **0.20.1**
(`ai.storyteller.wordcraft`); its binary prints `wordcraft 0.20.1 (f2e6403b)` and the bundle ships
`Contents/MacOS/wordcraft-cli`, which prints `wordcraft-cli 0.20.1`. Unlike the previous round
(bundle 0.19.1, no CLI), this refresh could be **verified live as well as read from source**: the
bundled CLI was run headlessly for every count and for a full document round trip. The GUI was
never launched.

## Counts — all unchanged, and proved rather than assumed

Because no source file moved, every automation set is byte-identical. Each was re-measured anyway:
statically at this tag, and live through the 0.20.1 CLI where a command exists.

| Surface | v0.20.0 | v0.20.1 | Proof |
|---|---:|---:|---|
| Engine commands (live ids) | 679 | **679** | live `commands --json` lists 679; source has 680 unique literals − 3 fixtures (`test.boom`, `test.outer`, `test.slow`) + 2 ids by constant |
| `CommandSpec::new(` sites | 683 | **683** | 682 in `crates/engine` + 1 in `crates/ui-egui/src/app/command_board.rs` |
| Catalog coverage | 512 / 524 (97.7%) | **512 / 524 (97.7%)** | live `parity`: `live 512`, `percent 97.7`; 524 `CATALOG` rows |
| Missing catalog rows | 12 rows / 11 ids | **12 rows / 11 ids** | live `parity` `missing` lists 12 entries, `insert.inkEquation` twice |
| Headless reach | yes 512 / no 12 | **yes 512 / no 12** | live `parity.headless`: window 3, os 8, engine-gap 1, partial 0, unknown 0 |
| CLI subcommands | 11 | **11** | `SUBCOMMANDS` (`apps/wordcraft-cli/src/main.rs`) and live `--help` |
| CLI flags | 22 | **22** | 20 `OptionSpec` names + the two automation roots |
| MCP tools | 18 | **18** | live `tools/list` returns the same 18 names |
| Control-channel methods | 28 | **28** | `docs/control-protocol.md` method table (28 rows) |
| Interface languages | 30 | **30** | `LANGUAGES: [LangInfo; 30]`; `craft-i18n.rev` still `217f4130…` |
| Proofing-menu languages | 17 | **17** | `PROOFING_LANGUAGES: [(&str,&str); 17]` |
| Open / save extensions | 23 / 16 | **23 / 16** | `OPEN_EXTS` / `SAVE_EXTS` in `crates/engine/src/io.rs` |
| Dialog names | 104 | **104** | names in the `route` match in `crates/ui-egui/src/dialogs.rs` |
| Validate rules | 60 | **60** | entries in `RULES` in `crates/validate/src/lib.rs` |
| Default shortcuts | 172 sites / 164 bindings | **144 commands** | live `commands --json`: 144 non-empty `shortcut` strings |

## Corrected this round

- **Default shortcuts: 164 was a miscount; the true figure is 144.** The previous skill counted
  `grep -rho '\.key(' crates/engine/src/cmd/` (172) and subtracted only the 8 diff helpers in
  `crates/engine/src/cmd/tools/compare.rs`. But 50 of those 172 calls pass a computed argument rather than a shortcut
  literal — comparison and map keys, 8 of them in `crates/engine/src/cmd/tools/compare.rs` — and only 122 pass a string literal,
  so the site count is not a binding count in either direction. The registry is the ground truth:
  the 0.20.1 CLI's `commands --json` has **144** entries with a non-empty `shortcut`, all unique.
  The skill now quotes 144 and names the live command that re-measures it.
- **MCP `ui.*` refusal, sharpened.** The four app-only tools (`screenshot`, `click`, `key`,
  `ui_inspect`) do answer `` `ui.screenshot` needs the desktop app `` — confirmed live. But the
  `execute` tool does **not** reach them: `execute` with `command: "ui.click"` returns
  ``unknown command `ui.click` `` because `ui.*` ids live in the UI crate, not the engine registry.
  `ui.render` and `ui.parity` work only as *methods*, and the `render_page` / `parity` tools are the
  supported route. The skill states both paths instead of implying `execute("ui.click")` gives the
  friendlier message.

## New live evidence (first round with a matching bundle)

Run headlessly with `/Applications/WordCraft.app/Contents/MacOS/wordcraft-cli` (0.20.1), in a
throwaway directory:

- `run --template sample --save t.docx` → stderr `wrote t.docx`, exit 0; `info` reports 2 pages,
  41 paragraphs, 362 words.
- `convert t.docx t.pdf` and `convert t.docx t.pdf --strict` → exit 0, both wrote a PDF;
  `run --file t.docx --cmd 'file.strictReport={}' --print` → `{"schema":1,"strict":"passed",…}`.
- `validate t.docx --json` → `{"verdict":"Pass","findings":[],…}` with 60 `checks_run` ids; exit 0;
  a missing file exits **3**.
- `run --script job.json` with six `save` entries wrote docx, txt, html, odt, rtf and md; a script
  whose first command fails exits 1 with `command 1 (id): …` and writes nothing.
- MCP: `initialize` answers protocol `2025-06-18`; `tools/list` returns 18 tools; `list_commands`
  returns 679; `resources/list` returns `wordcraft://document` and `wordcraft://commands`;
  `mcp` without roots and `mcp --connect` both refuse with the documented messages.
- Release asset for this tag: `wordcraft-cli-0.20.1-macos-universal.zip`, `content-length:
  117589298` (112.1 MB), SHA256SUMS line
  `939bcb44ba1530862e772e3733d99973206078add13b363b9db0d4f7c9d02f6d`.

## Method

- `git rev-parse HEAD` = `f2e6403b9cf5284ea13101187aa365842a438f8e`, `git describe --tags` =
  `v0.20.1`; both the v0.20.0 and v0.20.1 tag objects are in the shallow clone, so the diff and the
  id-set comparison are tag-to-tag.
- Commands: 680 unique literal ids (`grep -rhoE 'CommandSpec::new\(\s*"[^"]+"' crates/ apps/` minus
  the 3 fixtures) plus 2 ids by constant in `crates/engine/src/cmd/md_source.rs` = 679; confirmed by
  the live 679-entry `commands --json`, whose set differs from the literals by exactly those 3
  fixtures (out) and 2 constants (in).
- Shortcuts: `shortcut` field of the live 679-command JSON (144 non-empty, 144 unique).
- Catalog / headless: live `parity` and the 524-row `CATALOG` string in
  `crates/engine/src/catalog.rs`.
- MCP: live `tools/list` + `resources/list`; `tool(` entries in `crates/mcp/src/tools.rs`.
- Control: methods table in `docs/control-protocol.md`; 16 arms in
  `crates/ui-egui/src/control/handler.rs`, the rest supplied by craft-libs (not cloned).
- CLI: `SUBCOMMANDS` array; 20 `OptionSpec` names plus `--automation-read-root` /
  `--automation-write-root` from `apps/wordcraft-cli/src/automation_args.rs`.
- Dialogs, languages, proofing, extensions, validate rules: table/array/constant lengths at this tag.
- The only writes were in a throwaway temp directory; the checkout, the baselines and the installed
  bundle were otherwise read-only. No GUI launch, no build, no commit.

## Known gaps in this round

- craft-libs is not cloned. The rev moved, so its internals could differ, but its behaviour is cited
  only through this repo's docs, adapters and tests. The one stated change (Windows maximize) is
  outside macOS and was not exercised.
- The desktop control channel (`--control`) could not be exercised without launching the GUI, so the
  28 methods are doc- and code-derived; the MCP path was exercised live instead.
- Strict-export refusal (exit 3) is still read from code and tests, not forced live: no test document
  with a missing glyph or dropped picture was produced.
- Format fidelity is still the repo's own estimate, not a measurement.

## Unchanged

- `.doc` is read-only; MHT opens but cannot be saved; no VBA execution; pictures PNG/JPEG/GIF/WebP/
  BMP/TIFF/WMF/EMF only; no SVG/ICO/HEIC.
- MCP protocol revision `2025-06-18`, resources `wordcraft://document` and `wordcraft://commands`,
  `--connect` still refused, both automation roots still required.
- Script caps (4 MiB, 100,000 commands, 64 outputs), recovery cadence (10 s, per document, desktop
  only), printing options (`pagesPerSheet`, `paper`), Zotero commands and flags, template limits.
- Format fidelity self-estimates: ODT ~90%, RTF ~50%, HTML ~65%, MHT ~60%, Flat OPC ~65%, Word 2003
  XML ~55% (`docs/file-format-parity.md`).
- `agents/openai.yaml` unchanged: no capability changed, only the version number.
