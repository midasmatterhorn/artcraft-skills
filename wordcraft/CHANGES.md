# WordCraft — changes: 2026-12-10, v0.21.0 refresh

## 2026-12-10 — v0.21.0

Re-pinned: v0.20.1 (`f2e6403b9cf5284ea13101187aa365842a438f8e`) -> **v0.21.0**
(`261c6192c03d90fe6de6ca2ccd4beae37f865159`, released 2026-12-09T14:37Z). Code diff
`v0.20.1..v0.21.0` (`git diff --shortstat`): **415 files, +42,175 / −4,768**. This is a real
feature release, not a version bump: Rust source, docs, tests and bundled fonts all moved.

The installed bundle matches the tag. `/Applications/WordCraft.app` reports **0.21.0**
(`ai.storyteller.wordcraft`); its binary prints `wordcraft 0.21.0 (261c6192)` and the bundle
ships `Contents/MacOS/wordcraft-cli`, which prints `wordcraft-cli 0.21.0`. The CLI was run
headlessly for every count and a full document round trip. The GUI was never launched.

## Automation surface: what changed

- **MCP is now two modes.** Plain `wordcraft-cli mcp` drives the **open window** while
  ArtCraft Launcher ▸ Settings ▸ AI agents is on (and the suite’s `AI-MCP` flag), confined to
  the app’s agent folders. `--headless` forces the old windowless session, which still needs
  both automation roots. New `--when-closed launch|headless|error`. `--connect` is deprecated
  and ignored instead of refused. Desktop tools: **19** (added `agent_folders`); wasm: 18.
- **Agent link added.** Without `--control`, the window serves the control channel for agents
  while the switch is on: token in `<settings>/agent-control.token`, discovery in
  `<settings>/agent-connection.json`, nonce/HMAC challenge handshake, file access confined to
  `Documents/ArtCraft/Agents/WordCraft` (or the folders chosen in File ▸ Options ▸ Agents).
- **Control methods 28 -> 29** (`ui.quit` added). Token `auth` still works; the challenge
  handshake is now documented. A `--control` server remains unconfined.
- **CLI flags 22 -> 23** (`--headless`, `--when-closed`); `--connect` remains accepted but is
  deprecated. Save confirmations (`wrote <path>`) moved from stderr to **stdout**.
- **Engine commands 679 -> 685**: `format.setDefault`, `para.setDefault`, `layout.setDefault`,
  `styles.setDefault`, `defaults.reset`, `view.textSmoothing`.
- Property commands (`format.set`, `para.set`, `styles.modify`, table-style `para`, the new
  `setDefault` props) now refuse unknown field names; a `null` keeps the current value.

## Counts

| Surface | v0.20.1 | v0.21.0 | Proof |
|---|---:|---:|---|
| Engine commands (live ids) | 679 | **685** | live `commands --json`; 686 unique literals − 3 fixtures + 2 constants |
| `CommandSpec::new(` sites | 683 | **689** | `grep -rho 'CommandSpec::new(' crates/ apps/` |
| Catalog rows | 524 | **529** | `CATALOG` in `crates/engine/src/catalog.rs` |
| Catalog coverage | 512 / 524 (97.7%) | **517 / 529 (97.7%)** | live `parity`; 12 missing rows / 11 ids unchanged |
| Headless reach | yes 512 / no 12 | **yes 517 / no 12** | live `parity.headless` (window 3, os 8, engine-gap 1) |
| CLI subcommands | 11 | **11** | `SUBCOMMANDS` and live `--help` |
| CLI flags | 22 | **23** (+ deprecated `--connect`) | 21 `OptionSpec` names + 2 automation roots |
| MCP tools | 18 | **19** desktop / 18 wasm | live `tools/list`; `agent_folders` |
| Control-channel methods | 28 | **29** | `docs/control-protocol.md` method table (`ui.quit`) |
| Interface languages | 30 | **30** | `LANGUAGES: [LangInfo; 30]` |
| Proofing-menu languages | 17 | **17** | `PROOFING_LANGUAGES` |
| Default shortcuts | 144 | **144** | live `commands --json` (144 non-empty, 144 unique) |
| Open / save extensions | 23 / 16 | **23 / 16** | `OPEN_EXTS` / `SAVE_EXTS` |
| Dialog names | 104 | **106** | `route` match in `crates/ui-egui/src/dialogs.rs` (`designSetDefault`, `resetDefaults`) |
| Validate rules | 60 | **60** | `RULES` in `crates/validate/src/lib.rs` |
| craft-libs rev | `ad10c35a…` | **`21804e1e7e523b7d17d6ad6b80d401eee3e14320`** | `Cargo.toml`, `Cargo.lock`, patch block |
| craft-i18n.rev | `217f4130…` | **`02f5956811881daad9ea25c87501671b1e140a97`** | `craft-i18n.rev` |

## User-facing changes worth knowing

- **Inter replaces Aptos as the default font**, bundled in every build
  (`docs/adr/0002-inter-default-font.md`, `crates/doc/src/styles.rs`, `assets/fonts/`). New
  documents name Inter; Aptos documents are drawn in Inter when Aptos is missing and still
  flagged. Inter is wider, so page counts can grow.
- **Set As Default writes `Normal.dotx`** (ADR 0002): four new `*.setDefault` commands,
  `design.setDefault` feeding the same store, and `defaults.reset`, with two new dialogs.
  Headless sessions have no template store, so `scope:"new"` and `defaults.reset` fail there;
  use `scope:"document"`.
- **Word 6.0/95 `.doc` opens** (partial: text, paragraphs, fields, tables, styles, basic
  formatting; no character styles, sections, headers/notes, pictures, borders or tabs; protected
  and East Asian double-byte files refused).
- **A save that would drop a password is refused** unless it is a copy; `convert` and
  `run --save` write plain copies automatically for non-encryptable targets.
- **`file.save` gained `ifUnchanged`** (AutoSave’s conditional write) and
  **`metricFontNotices`** (PDF font substitution report).
- Format Painter follows Word’s paragraph-selection rules; Table Properties gained text
  wrapping; table sort refuses vertical merges; Thai/Lao PDF text extraction fixed.

## New live evidence

Run headlessly with `/Applications/WordCraft.app/Contents/MacOS/wordcraft-cli` (0.21.0), in a
throwaway directory:

- `run --template sample --save t.docx` → **stdout** `wrote t.docx`, exit 0; `info` reports
  2 pages, 41 paragraphs, 361 words.
- `convert t.docx t.pdf` and `convert t.docx t.pdf --strict` → exit 0, both wrote a PDF;
  `file.strictReport` → `{"schema":1,"strict":"passed",…}`.
- `validate t.docx --json` → `{"verdict":"Pass",…}` with 58 `checks_run` ids of the 60 rules;
  exit 0; a missing file exits **3**.
- `format.setDefault` with the default `scope:"new"` and `defaults.reset` both fail headlessly
  with “this session has no Normal template”; `format.setDefault` with `scope:"document"`
  succeeds.
- `format.set` with an unknown field fails with an `unknown field` parameter error naming `props`.
- An encrypted document saved to `.pdf` through explicit `file.save` is refused; `convert` and
  `run --save` write the plain PDF.
- MCP headless: `initialize` answers protocol `2025-06-18`; `tools/list` returns 19 tools;
  `list_commands` returns 685; `agent_folders` returns the two roots;
  `resources/list` returns `wordcraft://document` and `wordcraft://commands`; plain `mcp`
  without roots refuses with the documented message; `mcp --connect` prints the deprecation
  note and is otherwise ignored.
- Release asset: `wordcraft-cli-0.21.0-macos-universal.zip`, `content-length: 120870652`
  (115.3 MB), SHA256SUMS line
  `10affbdc798ba17bd5d136422ac94d460fe006fa738412f2d0fcc76b387dcfd0`.

## Method

- `git rev-parse HEAD` = `261c6192c03d90fe6de6ca2ccd4beae37f865159`, `git describe --tags` =
  `v0.21.0`; the `v0.20.1` tag object is also in the shallow clone, so the diff and the id-set
  comparison are tag-to-tag.
- Commands: 686 unique literal ids (`grep -rhoE 'CommandSpec::new\(\s*"[^"]+"' crates/ apps/`)
  minus the 3 fixtures plus 2 ids by constant in `crates/engine/src/cmd/md_source.rs` = 685;
  confirmed by the live 685-entry `commands --json` and the MCP `list_commands`.
- New/removed ids: sorted literal set diff between the two tag trees.
- Shortcuts: `shortcut` field of the live command JSON (144 non-empty, 144 unique).
- Catalog / headless: live `parity`, the 529-row `CATALOG` string, and `HEADLESS`.
- MCP: live `tools/list` + `resources/list`; `tool(` entries in `crates/mcp/src/tools.rs`
  (18 shared + `agent_folders`).
- Control: 29-row methods table in `docs/control-protocol.md`; 16 distinct arms in
  `crates/ui-egui/src/control/handler.rs`, the rest from craft-libs/framework.
- CLI: `SUBCOMMANDS`; 21 `OptionSpec` names plus the two automation roots.
- Dialogs, languages, proofing, extensions, validate rules: table/array/constant lengths at
  this tag, using the same extraction as the previous round (104 -> 106 proves continuity).
- The only writes were in a throwaway temp directory; the checkout, baselines and installed
  bundle were otherwise read-only. No GUI launch, no build, no commit.

## Known gaps in this round

- craft-libs is not cloned. Its rev moved by many commits; its internals, Word 6/95 reader and
  control transport are cited only through this repo’s docs, adapters and tests.
- The desktop control channel, the agent link and `ui.quit` could not be exercised without
  launching the GUI, so they are doc- and code-derived; the headless MCP path was exercised.
- The live `mcp` window mode was not exercised (needs the launcher switch and a window).
- Strict-export refusal (exit 3) is still read from code and tests, not forced live.
- `ifUnchanged` was read from code/docs, not raced against a concurrent writer.
- Format fidelity is still the repo’s own estimate, not a measurement.
- The new default font’s layout impact was not measured beyond the ADR.

## Unchanged

- `.doc` remains read-only (Word 6/95 now opens, but partially); MHT opens but cannot be saved;
  no VBA execution; pictures PNG/JPEG/GIF/WebP/BMP/TIFF/WMF/EMF only; no SVG/ICO/HEIC.
- MCP protocol revision `2025-06-18`, resources `wordcraft://document` and
  `wordcraft://commands`.
- Script caps (4 MiB, 100,000 commands, 64 outputs), recovery cadence (10 s, per document,
  desktop only), printing options (`pagesPerSheet`, `paper`), Zotero commands and flags,
  personal-template limits.
- Format fidelity self-estimates: ODT ~90%, RTF ~50%, HTML ~65%, MHT ~60%, Flat OPC ~65%,
  Word 2003 XML ~55% (`docs/file-format-parity.md`).
- `agents/openai.yaml` updated only to mention the new live-window MCP option.
