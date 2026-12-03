# FilmCraft — evidence ledger (tag v0.21.0)

Audit basis: this checkout is tag **`v0.21.0`**, commit **`1d72183dba1a424c16404741982472f98e294253`**
("Release: FilmCraft v0.21.0 (main 5423fa818e)"); the previous skill was pinned at v0.20.1 =
`cedf0c9bd060eb06a977d532402be2097c9ebe42`. The installed bundle reports `filmcraft 0.21.0` from
`--version` (and prints the same `--help` text as `apps/filmcraft/src/args.rs`); `Info.plist` has
CFBundleShortVersionString `0.21.0`, CFBundleIdentifier `ai.storyteller.filmcraft`, minimum macOS
11.0. Inspection date **2026-12-03**. The GUI was never launched; only `--version`, `--help` and plist
reads were used.

Round shape: `git rev-list --count v0.20.1..HEAD` = **1** (the release is squashed), so the round is
measured as a tree diff — `git diff --shortstat v0.20.1..HEAD` = **911 files changed, 39 051
insertions, 122 609 deletions**. Most deletions are the fourteen codec/container crates that moved to
craft-libs.

## 1. Capability claims → evidence → tier

| # | Claim (v0.21.0 unless stated) | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | Lined Script: a Script project item with rows, setups, takes, marks, colours and thumbnails, plus a Script panel and workspace | `crates/project/src/script.rs`; `crates/engine/src/script_commands.rs`; `crates/ui-egui/src/panels/script.rs`; `PanelKind::Script` in `crates/ui-egui/src/dock.rs`; `window.workspace.script` in `crates/ui-egui/src/menus.rs` | implemented (partial; pending list in `docs/script-window-settings.md`) |
| 2 | 29 `script.*` commands, text import from content, bounded text/rows | `crates/engine/src/script_commands.rs` (`commands()` list; `MAX_TEXT_BYTES = 4 MiB`, `MAX_LINES = 50 000`, `MAX_LINE_BYTES = 16 384` in `crates/project/src/script.rs`) | implemented |
| 3 | Slip Monitor + read-only `timeline.slipPreview` four-up query | `crates/engine/src/slip.rs`; `crates/engine/src/commands.rs` (`query!("timeline.slipPreview"…)`); `crates/ui-egui/src/panels/slip_monitor.rs` | implemented |
| 4 | Project schema 19; v18 = camera raw Source Settings (upstream, not implemented here), v19 = Script items | `crates/format/src/lib.rs` (`assert_eq!(SCHEMA_VERSION, 19)`, `pub use craft_fcproj_format::…`); `docs/project-files.md` schema table | implemented (v18 fields absent) |
| 5 | Project reads capped at 256 MiB everywhere | `crates/format/src/lib.rs` (`MAX_PROJECT_BYTES = 256 << 20`); `crates/engine/src/{autosave,commands,project_tools}.rs` use it | implemented |
| 6 | Control protocol moved to `craft-control-protocol`; 64-hex token still mandatory, 24 methods unchanged | `apps/filmcraft/src/control_server.rs` (`craft_control_protocol::valid_token`, `serve_lines`); `crates/ui-egui/src/control.rs`; `Cargo.toml` | implemented (upstream crate not auditable) |
| 7 | `ui.inspect` reports `control: {port, listening, error}`; a foreign server on the port is named | `crates/ui-egui/src/control.rs` (`"control": app.control_status…`); `crates/automation/src/bridge.rs` (`wrong_server`) | implemented |
| 8 | Exports report `encoder` and `warnings` (hardware fallback) | `crates/export/src/lib.rs` (`Report { encoder, warnings }`); `crates/export/src/job.rs` (`venc.hardware().unwrap_or("software")`); `apps/filmcraft-cli/src/main.rs` (`export_warnings`) | implemented |
| 9 | APV 4:4:4 profiles carry full-resolution chroma | `crates/export/src/encoders.rs` (`ApvEncoder::encode`, 4:4:4 planes at full chroma) | implemented |
| 10 | Engine registry 573 ids (+30: 29 `script.*`, `timeline.slipPreview`); 236 UI-only ids (+13) | `crates/engine/src/commands.rs` + 26 modules with `fn commands()`; `uic!` in `crates/ui-egui/src/{menus,panels/keyboard}.rs`; recipe §2 | implemented |
| 11 | CLI 13 subcommand words unchanged; refuses Launcher `--launch-profile`/`--profile-root`; prints export warnings | `apps/filmcraft-cli/src/main.rs` (`HELP`, `desktop_launch_profile_argument`, `export_warnings`) | implemented |
| 12 | MCP 17 tools + 2 resources unchanged; stdio uses craft-jsonrpc's bounded 2 GiB lines | `crates/automation/src/server.rs` (17 `#[tool(`, `DOCUMENT_URI`, `COMMANDS_URI`, `MAX_MCP_LINE`); `Cargo.toml` | implemented |
| 13 | Containers/codecs moved to craft-libs: `craft-video` (H.264 decode+encode, HEVC, VP9, AV1, MPEG-2/1, APV, ProRes, DNx), `craft-media` (AVI, MPEG-TS/PS, MXF, Ogg), `craft-audio` (AAC/AC-3/MPA/Opus/FLAC + MP3 encode) | `Cargo.toml` (`craft-video` features, `craft-media` features, `craft-audio` features, `rev = "a4db7995…"`); `crates/codecs/src/lib.rs` (`BUILTIN_FACTORIES`); `crates/export/src/mp3_out.rs` | implemented (upstream not auditable) |
| 14 | Stills from craft-libs: PSD (`craft-psd`), DPX (`craft-dpx`), EXR (`craft-exr`), TIFF (`craft-tiff`), TGA (`craft-tga`), HDR (`craft-hdr`), DNG lossless JPEG (`craft-raw`) | `crates/media/Cargo.toml`; `crates/media/src/still/{psd,exr,hdr}.rs`; `crates/media/src/dpx.rs`; `crates/dng/Cargo.toml` | implemented (PSD flattened composite only) |
| 15 | YCbCr TIFF orientation fixed; image import extension lists unchanged | `crates/media/src/lib.rs` (lists); `crates/media/src/still/ycbcr_tiff.rs`; `docs/file-format-parity.md` 2026-11-09 change row | implemented |
| 16 | Time, EDL/ALE/XML/OTIO and `.fcproj` envelope are craft-libs re-exports | `crates/time/src/lib.rs` (`pub use craft_timeline::time::*`); `crates/interchange/src/{edl,ale,timeline_model}.rs`; `crates/format/Cargo.toml` (`craft-fcproj-format`, separate rev `33fb95c7…`) | implemented (upstream not auditable) |
| 17 | Kokoro natural TTS voices ARE in official packages; Whisper STT is not | `packaging/macos/package.sh:62` (`--features filmcraft/neural-voices`), `packaging/{linux,windows,freebsd}/package.*`; `crates/engine/src/narration.rs` (`natural_voices_available`); `crates/engine/src/transcript.rs` ("built without the `whisper` feature") | implemented (corrects the previous skill) |
| 18 | 11 workspaces / 29 panels; `Alt+Shift+1..8` map Editing…Review; Script/Vertical/All Panels have no chord | `crates/ui-egui/src/dock.rs` (`WORKSPACES: [&str; 11]`, `PanelKind::ALL: [PanelKind; 29]`); `crates/ui-egui/src/menus.rs`; `crates/ui-egui/src/panels/keyboard.rs` | implemented |
| 19 | 22 export formats, 45 presets, 7 caption formats, 112 transitions, 93/16 video effects, 53 audio effects, 27 blend modes, 10 log curves, 4 shortcut presets, 17 languages | `crates/export/src/{format,presets}.rs`; `crates/captions/src/lib.rs`; `crates/project/src/{vtransition,effect}.rs`; `crates/project/src/effect/{vfx,audio}.rs`; `crates/color/src/log.rs`; `crates/engine/src/shortcuts.rs`; `crates/ui-egui/src/i18n/*.tsv` | implemented |
| 20 | Carried limitations still hold: no `.prproj`, no plug-ins, AV1 has no encoder, HEVC hardware-only, DNG-only raw, no embedded caption codecs, one project at a time, no export destinations beyond Media File, external video output is a dead preference, AI features minimal | `crates/export/src/format.rs` (`has_builtin_encoder`); `docs/gaps.md`; `crates/ui-egui/src/panels/export_mode/queue.rs` (`export.destination.mediaFile` only); `crates/engine/src/settings/schema.rs`; `crates/project/src/gtemplate.rs` | not implemented (verified absent) |

## 2. Count methods used this round

| Surface | v0.20.1 | v0.21.0 | Method |
|---|---:|---:|---|
| Engine command ids | 543 | **573** (+30) | First string literal of every `cmd!` / `query!` call, every local `spec("…")` helper call, and every `CommandSpec { id: "…" }` literal under `crates/engine/src`, excluding `*_tests.rs`, `/tests/` and `/tests.rs`. Set-union, no duplicate ids. Diff: +29 `script.*`, +`timeline.slipPreview`, 0 removed |
| UI-only ids (`uic!`) | 223 | **236** (+13) | `uic!("…")` literals under `crates/ui-egui/src` (tests excluded). Added: 6 `export.preview.*`, 6 `script.*`, `window.workspace.script` |
| CLI subcommand words | 13 | **13** | `HELP` block + dispatch words in `apps/filmcraft-cli/src/main.rs` |
| MCP tools / resources | 17 / 2 | **17 / 2** | `grep -c '#\[tool('` in `crates/automation/src/server.rs`; `filmcraft://document`, `filmcraft://commands` |
| Control methods | 24 | **24** | Method-name arms in the dispatch of `crates/ui-egui/src/control.rs`, expanded across `|` alternatives |
| Export formats | 22 | **22** | `Format::ALL: [Format; 22]` in `crates/export/src/format.rs` |
| Built-in presets | 45 | **45** | `grep -c '^\s*p('` in `crates/export/src/presets.rs` |
| Panels / workspaces | 28 / 10 | **29 / 11** | `PanelKind::ALL: [PanelKind; 29]`, `WORKSPACES: [&str; 11]` in `crates/ui-egui/src/dock.rs` |
| UI languages | 17 | **17** | `ls crates/ui-egui/src/i18n/*.tsv` = 16 catalogues + English |
| Project schema | 17 | **19** | `assert_eq!(SCHEMA_VERSION, 19)` in `crates/format/src/lib.rs`; `craft-fcproj-format` upstream |
| Caption formats | 7 | **7** | `crates/captions/README.md` (craft-captions); `docs/file-format-parity.md` caption row |
| Blend modes / log curves | 27 / 10 | **27 / 10** | `BLEND_MODES` entries in `crates/project/src/effect.rs`; `LogCurve::ALL: [LogCurve; 10]` |
| Transitions | 112 | **112** | `grep -c '^\s*tr('` in `crates/project/src/vtransition.rs` = 84 current + 21 Legacy + 7 Obsolete |
| Shortcut presets | 4 | **4** | `BUILTIN_PRESETS: [&str; 4]` in `crates/engine/src/shortcuts.rs` |
| Effect catalogue | 93 / 16, 53 | **93 / 16, 53** | `CATALOGUE` test in `crates/project/src/effect/vfx.rs` asserts `n == 93` and `len == 16`; `PREMIERE_AUDIO_EFFECTS: [&str; 53]` in `crates/project/src/effect/audio.rs` |

**Previous-count corrections.** The v0.20.1 edition claimed **399** engine ids. That recipe missed the
per-module `spec("…")` helper that most engine modules use — at v0.21.0 it declares 344 of the 573 ids
(`cmd!` 176 + `query!` 17 + `spec()` 344 + direct `CommandSpec` literals 36, union 573). The same recipe
at v0.20.1 yields 543, so the file-to-file delta (+30) is unaffected. The edition also claimed "Kokoro
voices off in official builds"; `packaging/macos/package.sh` at both tags builds with
`--features filmcraft/neural-voices`, so official packages include them.

## 3. Carried forward, not re-derived

- Deep feature prose (trimming, multicam, Essential Sound, proxies / ingest / Project Manager,
  GPU/CPU rendering, export ranges, interchange matrix, effect catalogue) was path-verified and carried;
  this is a pin-and-verify refresh plus the new Script/Slip/export-report surfaces.
- The limitation list was checked against `docs/gaps.md` at this tag; the Kokoro row and the
  "399 ids" row changed because the previous text was wrong.

## 4. Uncertain / not verified

- **No runtime enumeration.** The macOS bundle ships only the GUI binary (no `filmcraft-cli`), so
  `filmcraft-cli commands`, `describe`, `export --list-presets` and MCP `command_list` were not run.
  The 573/236 counts are static; the runtime list remains the final word.
- **GUI behaviour not observed.** The Script panel, Slip Monitor, export preview and the renamed
  panels are read from code and their tests, not seen.
- **Moved codec behaviour.** Everything craft-libs owns (see §1 rows 13–16) is auditable only at the
  pin/feature level. Do not attribute upstream internals to this repository.
- **`audioCodec` doc drift.** The parameter string says `auto|aac|pcm|flac`, but the enum
  (`crates/export/src/settings.rs`) also accepts `mp3`; the error text repeats the stale list.
- **Script item semantics.** Row/candle/mark limits and the rebind review rules were read from
  `crates/project/src/script.rs` and `crates/engine/src/{script_commands,relink}.rs`; not exercised at
  runtime this round.

## 5. Doc-vs-code drift found at this tag (code wins)

| Doc / previous-skill statement | Code reality |
|---|---|
| `docs/architecture.md` crate table lists `dnx`, `h264`, `h264enc`, `hevc`, `vp9`, `av1`, `mpeg2v`, `apv` | Those crates are deleted; the codecs are `craft-video` |
| README layer table lists `h264`, `hevc`, `vp9`, `prores`, `aac`, `opus`, `avi` as repo crates | They are craft-libs crates now (`crates/{isobmff,matroska,bitstream,cfb}` are shims) |
| README "26 blend modes", "around 30 transitions" | 27 blend modes; 84 transitions + 21 Legacy (+7 Obsolete) |
| `docs/roadmap.md` M6 "24 built-in presets" | 45 built-in presets |
| Previous skill "399 engine ids" | 573 by the documented union recipe (v0.20.1: 543) |
| Previous skill "Kokoro voices off in releases" | Official packages enable `filmcraft/neural-voices` |
| `docs/gaps.md` G19 "Whisper transcription off in releases" | Still true (no packaging script enables `whisper`) |
| `docs/roadmap.md` M3 says "34 Premiere default shortcuts skipped" | Not re-counted here; shortcut tables untouched this round |

## 6. Verification commands (read-only, re-runnable)

```sh
git -C <clone> rev-parse HEAD                       # 1d72183dba1a424c16404741982472f98e294253
git -C <clone> describe --tags --exact-match HEAD   # v0.21.0
git -C <clone> diff --shortstat v0.20.1..HEAD       # 911 files, +39051/-122609
grep -n 'assert_eq!(SCHEMA_VERSION, 19)' crates/format/src/lib.rs
grep -n 'MAX_PROJECT_BYTES' crates/format/src/lib.rs
grep -n 'ALL: \[Format; 22\]' crates/export/src/format.rs
grep -c '^\s*p(' crates/export/src/presets.rs                 # 45
grep -c '#\[tool(' crates/automation/src/server.rs            # 17
grep -n 'WORKSPACES: \[&str; 11\]' crates/ui-egui/src/dock.rs
grep -n 'PanelKind::ALL: \[PanelKind; 29\]' crates/ui-egui/src/dock.rs
ls crates/ui-egui/src/i18n/*.tsv | wc -l                      # 16 (+English)
grep -c '^\s*tr(' crates/project/src/vtransition.rs            # 112
grep -n 'BUILTIN_PRESETS: \[&str; 4\]' crates/engine/src/shortcuts.rs
grep -oE 'rev = "[0-9a-f]{8}' Cargo.toml | sort -u             # a4db7995, 33fb95c7
grep -n 'neural-voices' packaging/macos/package.sh
"<installed app binary>" --version                             # filmcraft 0.21.0 (version query only)
```

## 7. CLI availability (measured 2026-12-03)

- **Release asset:** `filmcraft-cli-0.21.0-macos-universal.zip`, **103 205 226 bytes (98.4 MB)**, on tag
  `v0.21.0`; URL
  `https://github.com/storytold/filmcraft/releases/download/v0.21.0/filmcraft-cli-0.21.0-macos-universal.zip`.
- **`SHA256SUMS.txt` entry:** `edabb29c2e2ff310e34fde6507283d2f56bda784231ac487719c2f755bfe0085  filmcraft-cli-0.21.0-macos-universal.zip`
  (`SHA256SUMS.txt`, 5 076 bytes).
- **Bundle `find`:** `find "/Applications/FilmCraft.app" -name 'filmcraft-cli'` prints nothing —
  `Contents/MacOS` holds only `FilmCraft` — so a launcher-only install has no CLI.
- **Ran:** bundle `ls`/`find`, `Info.plist` version read (0.21.0), the installed binary's `--version` and
  `--help`. The download → checksum → unzip → `install -m 0755` → `--version` recipe was not re-run for
  this 98.4 MB zip this round (it was proved end to end on a smaller CLI in the batch).
