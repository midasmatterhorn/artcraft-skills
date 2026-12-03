# SoundCraft — evidence ledger (tag v0.21.0)

Audit basis: this checkout is the release tag **`v0.21.0`**, commit
**`8e700934fd37f74377b21d8625329ac517012e54`** (`git rev-parse HEAD`); inspection date
**2026-12-03**. The clone is shallow and carries the v0.20.1 and v0.21.0 tag objects, so
`git diff v0.20.1..HEAD` runs here. The installed bundle's read-only `--version` prints
`soundcraft 0.21.0 (macos aarch64)` (`CFBundleShortVersionString` 0.21.0,
`CFBundleIdentifier` `ai.storyteller.soundcraft`); only `--version` was run and the GUI was never
launched. The previous ledger described v0.20.1 (`a52bbdccbe15342f44e0de1906bf71a621e7a68f`).

v0.20.1 → v0.21.0 delta, measured here: **420 files changed, +45,132/−22,617**
(`git diff v0.20.1..HEAD --stat`). The release CLI was also downloaded and exercised, so the
counts below are observed, not only derived.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **485 production engine command specs** (486 only with the `#[cfg(test)]` probe), **+2** in this delta: `file.preview_aaf`, `file.import_aaf` | 391 literal `cmd!` ids + helper macros `toggle!` 17 / `flag!` 61 / `radio!` 6 / `option!` 10 + 1 direct `CommandSpec` (`crates/engine/src/cmd/plugin_state.rs`) = 486, minus `test.panic_probe` in the `#[cfg(test)] mod panic_probe` (`crates/engine/src/cmd.rs`); 33 production modules registered by `command_specs()` (`crates/engine/src/cmd.rs`); live `soundcraft-cli commands --json` returned 485 entries; id-literal sets diffed between tags | implemented (new AAF ids; previous 484 counted the test probe) |
| 2 | **73 UI commands** (+3: `window.import_aaf`, `ui.language`, `ui.sends_default`); a running app reports **558** ids | `crates/ui-egui/src/menus.rs` `UI_COMMANDS` (73 entries); `crates/ui-egui/src/control.rs::command_list` appends them; no overlap with the 485 engine ids | implemented (new count) |
| 3 | **10 CLI subcommands**, no subcommand or flag added; `app` now recognises `ui.scroll`/`ui.zoom`/`audio.health` as methods | `apps/soundcraft-cli/src/args.rs` (10 `Command` variants); `apps/soundcraft-cli/src/app.rs::is_control_method`; only `propagate_version` changed in the clap declaration | implemented (corrected caveat) |
| 4 | **18 control methods + 2 aliases**; new `audio.health`; loopback, no authentication, 16 connections max, non-request line closes the connection | `crates/ui-egui/src/control.rs` dispatch (`engine.execute`/`command`, `engine.commands`, `engine.parity`, `session.inspect`/`document.inspect`, `audio.health`, `ui.*`, `app.quit`); `apps/soundcraft/src/control_server.rs` (`127.0.0.1`, `MAX_CONNECTIONS = 16`, `parse_request` closes on a non-request); `docs/control-protocol.md` | implemented (new method and close rule) |
| 5 | **17 MCP tools + 2 resources**, protocol `2025-06-18`, batch cap 1000 | `crates/automation/src/mcp.rs` `tool_definitions()` (17 `tool(...)`), resources `soundcraft://session` / `soundcraft://commands`, `MAX_BATCH_CALLS = 1000`; `craft-mcp-server`'s `PROTOCOL_VERSION`/`SUPPORTED_VERSIONS`; live `initialize`/`tools/list`/`resources/list` against the 0.21.0 CLI returned 17 tools, 2 resources, `2025-06-18` | implemented (unchanged; live-verified) |
| 6 | **AAF import** is a strict subset: preview then import, external mono/stereo PCM WAV, editable clips/handles, copy-only media, absolute/relative mapping, no rate conversion into a non-empty session; no AAF/OMF/`.ptx` export | `crates/engine/src/cmd/aaf.rs` (`file.preview_aaf`, `file.import_aaf`); `crates/engine/src/aaf.rs` (`preview`, `import_into`, `check_in_media_dir`); `crates/interchange/src/{lib.rs,aaf.rs}`; `docs/file-format-parity.md` AAF row | partial (import subset only; export absent) |
| 7 | **MIDI input works**: live play-through and recording into MIDI clips, per-track `MIDI:<channel>:<device>`, filters, bounded event queue; no MIDI output/clock/merge | `crates/playback/src/midi.rs` (midir: ALSA/CoreMIDI/WinMM); `crates/model/src/midi_input.rs` (`MidiInput::of`, `route`, `accepts`); `crates/engine/src/io/midi_take.rs` (`MAX_MIDI_TAKE_EVENTS = 1 << 20`); `crates/engine/src/cmd/setup_more.rs` (`setup.midi_input_filter`, `setup.midi_input_devices`); `docs/midi-input.md` (played/recorded on Linux only) | implemented on Linux; unverified on macOS/Windows |
| 8 | **Five UI languages** (`en`, `pt-BR`, `fr`, `es`, `zh-Hans`), runtime selection, compiled-in catalogs; fr partial, Spanish terminology native-reviewed | `crates/ui-egui/src/localization.rs` (`Language::ALL` 5); `crates/ui-egui/locales/{es,fr,pt-BR,zh-Hans}/`; `crates/ui-egui/src/menus.rs::ui.language`; `crates/ui-egui/src/panels/extra_windows.rs`; `docs/localization-parity.md` | implemented (fr partial) |
| 9 | **31 built-in plug-ins** (28 processors + 3 instruments), including new `freq_shifter`; live count 31 | `crates/dsp/src/plugins.rs` `REGISTRY` (31 entries); `crates/dsp/src/plugins/freq_shifter.rs`; live `soundcraft-cli plugins` 31 lines and `engine.plugins` 31 objects, 3 `instrument: true` | implemented (new plugin) |
| 10 | **Send pan/mute automation** read during the mix; `mix.pan` needs `index` on stereo; `mix.volume` reports per-track dB and `clamped`; `ui.sends_default` | `crates/mix/src/send_automation.rs`; `crates/mix/src/lib.rs` (`Reader::for_send`, `apply_mono_stereo`, `apply_gated`); `docs/send-automation.md`; `crates/engine/src/cmd/mix.rs` (`mix.pan` index rules, `volume` reply); `crates/ui-egui/src/preferences.rs::SendsDefault`; `crates/ui-egui/src/menus.rs::ui.sends_default` | implemented (new) |
| 11 | **macOS entitlements** for third-party plug-in loading apply to app and CLI | `packaging/macos/entitlements.plist` (`disable-library-validation`, `allow-unsigned-executable-memory`); `packaging/macos/package.sh` signs app, nested binary and `soundcraft-cli` with that plist; `docs/gaps.md` G-05 "Fixed (pending release)" | implemented in packaging; not runtime-verified with a signed build |
| 12 | **Editor platform matrix**: VST3 on macOS/Windows/Linux-X11; CLAP embedded on Windows/Linux-X11 only; AU editors never | `crates/vst3-host/src/ffi/editor.rs` (X11 `IRunLoop`); `crates/clap-host/src/ffi/gui.rs`; `crates/au-host/src/lib.rs` header ("Not hosted yet: Audio Unit editor views"); `docs/plugin-parity.md` | implemented (platform limits) |
| 13 | **`.scraft` is shared `craft-scraft-format` JSON, v1**, duplicate document field refused, 256 MiB cap, atomic save, ten numbered backups; `.scraftz` browser-only | `crates/model/src/lib.rs` (facade `pub use craft_scraft_format::*`); `crates/engine/src/io.rs` (`MAX_SESSION_BYTES = 256 << 20`, shared read/write, `back_up`); `crates/engine/src/io/bundle.rs` (`BUNDLE_LIMITS`); `craft-scraft-format`'s `FORMAT_VERSION = 1`, `BUNDLE_EXTENSION = "scraftz"`; `apps/soundcraft-web/src/web.rs`; `crates/ui-egui/src/dialogs/files.rs` (no `.scraftz` route) | implemented (format moved to craft-libs) |
| 14 | **Recording streams to disk**; a take continues in `-2.wav`, `-3.wav` parts; MIDI record pass builds a clip on stop | `crates/playback/src/record.rs` (`TakeWriter`, `part`); `crates/engine/src/io/record.rs` (`Take`, `take_part`, `take_file_samples`, `place_recording`); `crates/engine/src/io/midi_take.rs`; `crates/ui-egui/src/app/playback.rs` | implemented (parts new) |
| 15 | **Defensive exports** (hard-link refusal, exclusive part files, clip-name skipping) and the **128-fold** import guard and lazy locked-clip rules still hold | `crates/engine/src/io.rs` (`create_new`, `write_file`, `write_export_checked`, `export_clips`, hard-link refusal); `crates/engine/src/io/import.rs` (`MAX_RATE_EXPANSION = 128`, `MAX_IMPORT_SAMPLES = 1 << 30`); `crates/engine/src/edit.rs`, `crates/engine/src/cmd/event.rs` | implemented (carried; re-verified) |
| 16 | **34 channel formats**, **512 catalog leaves**, **397/512 engine parity (77.5 %)** | `craft-scraft-format`'s `ChannelFormat::ALL: [ChannelFormat; 34]`; `crates/engine/catalog/menus.txt` 512 lines; `docs/parity-checklist.md` and live `soundcraft-cli parity` both report 397/512 | implemented (unchanged) |
| 17 | **Video**: H.264/ProRes shared from `craft-video`, MJPEG via `craft_video::mjpeg`, decode-only, HEVC/AV1/DNx unsupported | `crates/video/src/lib.rs` (re-exports); `crates/video/src/movie.rs` (`craft_video::mjpeg::Decoder`, budgets); `docs/file-format-parity.md` video rows | implemented (codecs moved; same formats) |
| 18 | **Web command API** `window.soundcraft` over the same control requests, 64-call queue, no TCP/filesystem | `apps/soundcraft-web/src/api.rs`; `apps/soundcraft-web/src/main.rs`; `apps/soundcraft-web/tests/page-api.mjs` | implemented (new) |
| 19 | **Preferences**: nine pages, four wired controls (Theme, Reduce Visual Effects, Levels of Undo, Sends Default); five disabled catalog placeholders | `crates/ui-egui/src/preferences.rs` (`PreferencesPage::ALL` 9, `control_ui` wired variants); `crates/engine/src/catalog.rs::PLACEHOLDERS` (5) | mostly placeholder |
| 20 | **Shortcut rules**: F5–F10 tools, Smart Tool chords, Cmd/Ctrl+6/7, only zoom shortcuts repeat, Delete/Backspace clears selection, `Cmd+Alt+L` collision | `crates/ui-egui/src/shortcuts.rs`; `crates/engine/src/cmd/edit.rs` (`edit.move_selection_left`); `crates/engine/src/cmd/clip.rs` (`clip.loop`); `crates/engine/src/cmd.rs` registration order | implemented (Delete/Backspace new) |

## 2. Automation-surface counts: v0.20.1 → v0.21.0

| Surface | v0.20.1 (published) | v0.20.1 (correct, production) | v0.21.0 (measured) | Change |
|---|---:|---:|---:|---|
| Engine specs | 484 (incl. test probe) | **483** | **485** | +2 real (`file.preview_aaf`, `file.import_aaf`) |
| Engine specs incl. `#[cfg(test)]` probe | 484 | 484 | **486** | +2 |
| UI commands (`UI_COMMANDS`) | 70 | **70** | **73** | +3 (`window.import_aaf`, `ui.language`, `ui.sends_default`) |
| `engine.commands` on a running app | 554 | **553** | **558** | +5 (2 engine + 3 UI) |
| MCP tools | 17 + 2 resources | **17 + 2** | **17 + 2** | unchanged (live) |
| Control methods | 17 (+2 aliases) | **17 (+2)** | **18 (+2)** | +1 (`audio.health`) |
| CLI subcommands | 10 | **10** | **10** | unchanged |
| Built-in plug-ins | 30 (27 + 3) | **30** | **31 (28 + 3)** | +1 (`freq_shifter`) |
| AudioSuite legacy non-plug-in names | 7 | **7** | **7** | unchanged |
| Channel formats | 34 | **34** | **34** | unchanged |
| Write extension aliases | 7 | **7** | **7** | unchanged |
| Menu catalog leaves | 512 | **512** | **512** | unchanged (397/512 parity) |
| Workspace library crates | 13 | **13** | **14** | +1 (`crates/interchange`) |
| UI languages | 1 (English) | **1** | **5** | +4 |
| Craft-libs pins | split (`75895c…`, `6e03f65…`) | same | **all `8fa4db64…`** | unified |
| egui fork pin | `6d518fc7…` | same | **`b9770908…`** | new rev |

The previous skill's 484/554 over-counted by one because `test.panic_probe` is declared inside
`#[cfg(test)] mod panic_probe` (`crates/engine/src/cmd.rs`) and is absent from every production
registry. The live 0.21.0 CLI returns 485 engine commands, which settles the method for this tag.

## 3. Count recipes (read-only; run inside the checkout)

```sh
git rev-parse HEAD                                             # 8e700934fd37f74377b21d8625329ac517012e54
git diff --stat v0.20.1..HEAD | tail -1                        # 420 files, 45132 insertions, 22617 deletions
# engine ids, multiline-aware, engine sources outside tests/ dirs (391 literals, incl. the test probe):
perl -0777 -ne 'while (/cmd!\(\s*(?:\w+\s+)?"([^"]+)"/g) { print "$1\n"; }' \
  $(find crates/engine/src -name '*.rs' -not -path '*tests*') | sort -u | wc -l
# helper macros (94): unique ids over all engine sources
perl -0777 -ne 'while (/\b(?:toggle|flag|radio|option)!\(\s*"([^"]+)"/g) { print "$1\n"; }' \
  $(find crates/engine/src -name '*.rs') | sort -u | wc -l
grep -c 'CommandSpec {' crates/engine/src/cmd/plugin_state.rs            # 1 direct spec
# production total: 391 + 94 + 1 - 1 (test.panic_probe) = 485
# live, authoritative:
soundcraft-cli commands --json | python3 -c 'import json,sys; print(len(json.load(sys.stdin)))'  # 485
soundcraft-cli plugins | wc -l                                 # 31
# UI registry (73):
awk '/pub const UI_COMMANDS/,/^\];/' crates/ui-egui/src/menus.rs | grep -cE '^\s+\("'
# MCP: 17 tool( definitions and 2 soundcraft:// resources
perl -0777 -ne '$n=0; while (/\btool\(\s*"([^"]+)"/g) { $n++ } print "$n\n"' crates/automation/src/mcp.rs
grep -oE 'soundcraft://[a-z_]+' crates/automation/src/mcp.rs | sort -u | wc -l
# Control methods: dispatch arms, excluding aliases
grep -nE '^\s+"[a-z]+\.[a-z_.]+"( \| "[a-z.]+")? =>' crates/ui-egui/src/control.rs | wc -l   # 18
# CLI subcommands: enum Command variants
sed -n '/pub(crate) enum Command/,/^}/p' apps/soundcraft-cli/src/args.rs
# Plugins: registry entries and instruments
sed -n '/pub(crate) static REGISTRY/,/^\];/p' crates/dsp/src/plugins.rs | grep -c '&.*_INFO'
# Session and import limits
grep -n 'MAX_SESSION_BYTES' crates/engine/src/io.rs                 # 256 << 20
grep -n 'MAX_RATE_EXPANSION\|MAX_IMPORT_SAMPLES' crates/engine/src/io/import.rs
grep -n 'MAX_BATCH_CALLS' crates/automation/src/mcp.rs              # 1000
grep -n 'MAX_MIDI_TAKE_EVENTS' crates/engine/src/io/midi_take.rs    # 1 << 20
grep -n 'BUNDLE_LIMITS' crates/engine/src/io/bundle.rs              # 10_000 / 1 << 30
wc -l crates/engine/catalog/menus.txt                               # 512
grep -n 'Menu items implemented' docs/parity-checklist.md           # 397 / 512
ls -d crates/*/ | wc -l                                             # 14 library crates
```

Live MCP check (what was run): spawn `soundcraft-cli mcp --demo`, send
`initialize {protocolVersion:"2025-06-18"}`, `notifications/initialized`, `tools/list`,
`resources/list`; responses returned `protocolVersion: 2025-06-18`, 17 tools and 2 resources.

## 4. Uncertain / not verified

- **The running-app 558 is arithmetic, not observed.** The GUI must not be launched in this
  round, so 558 = 485 engine ids (live headless) + 73 `UI_COMMANDS` with a per-id overlap check.
  Confirm with one `engine.commands` call against an open app.
- **AAF import was not exercised against a real AAF file.** The command schemas, plan/import flow,
  media-dir confinement and the documented strict subset were read in code and
  `docs/file-format-parity.md`; no Avid-exported AAF was available here.
- **MIDI input was not tested with hardware.** The code, the per-track route parser and the
  1,048,576-event queue were read; `docs/midi-input.md` states play/record were checked on Linux
  only, and gaps.md marks macOS/Windows as type-checked.
- **The macOS entitlements were not verified on a signed build.** They are present in
  `packaging/macos/entitlements.plist` and applied by `package.sh`; no `codesign -d --entitlements`
  or third-party VST3 load was run.
- **Localization coverage percentages come from the repo's tests/docs**, not a native-speaker
  review; the French catalog is documented partial.
- **The parity report was read, not regenerated.** `soundcraft-cli parity` (live) and
  `docs/parity-checklist.md` agree on 397/512; a fresh build is not run here.
- **GUI-only behaviour** (menus, dialogs, screenshots, dock transactions) was verified from code
  and unit tests, not a running window.
- **The installed bundle** was read only through `--version` and `Info.plist`.

## 5. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `docs/roadmap.md` alpha gate: "the signed macOS build's missing entitlement blocks third-party VST3" | `packaging/macos/entitlements.plist` now grants `disable-library-validation` and `allow-unsigned-executable-memory`, and `package.sh` signs the app and CLI with it; `docs/gaps.md` G-05 calls it fixed pending release |
| `docs/architecture.md`: "There is no device or buffer-size selection, no ASIO, and no MIDI device layer yet" | `ui.audio_device` selects system/device/rate/buffer; ASIO is an opt-in feature; `crates/playback/src/midi.rs` is a MIDI input layer |
| `docs/localization-parity.md`: "Other languages shipped: 2" | `Language::ALL` has five: en, pt-BR, fr, es, zh-Hans |
| `docs/gaps.md` G-05 summary row: third-party VST3s blocked in the signed macOS build | entitlements now present (same row's body says fixed pending release) |
| `docs/gaps.md` G-09: English-first UI with pt-BR and zh-Hans only | fr and es catalogs exist; pt-BR/es/zh-Hans full, fr partial |
| `README.md`: "choosing an audio interface and buffer size, recording MIDI from a controller and session interchange (AAF/OMF) are still missing" | device/rate/buffer choice works in the desktop app; MIDI recording works (Linux-tested); strict AAF import exists. The remaining gaps are duplex routing, macOS/Windows MIDI verification and AAF/OMF export |
| `docs/plugin-parity.md`: "signed builds refuse third-party VST3" | contradicted by the entitlements plist; runtime verification still pending |
| `docs/file-format-parity.md` lists `.aifc` and shared craft-audio formats | matches the CLI test's seven write aliases and the shared `DECODE_EXTENSIONS` |

## 6. Shared pins and workspace

- All craft-libs dependencies: `8fa4db64a9bb943520259ea95331a303ba788f21`
  (`craft-audio`, `craft-media`, `craft-video`, `craft-midi`, `craft-time`, `craft-aaf`,
  `craft-scraft-format`, `craft-mcp-server`, `craft-score`, `craft-xml`, `craft-mime`,
  `craft-docpath`, `craft-ui`, `craft-behavior`, `craft-host`, `craft-keymap`, `craft-theme`,
  `craft-window`, `craft-update`).
- egui fork: `b9770908e0f304896f9658d239a7b29cf8af1564`; winit: `a517b3846ee8457d84ee4975110bfda6797c44dc`.
- Workspace version 0.21.0; edition 2024; `rust-version = "1.95"`.
- Library crates: `au-host`, `automation`, `clap-host`, `dsp`, `engine`, `interchange`, `midi`,
  `mix`, `model`, `playback`, `time`, `ui-egui`, `video`, `vst3-host` (14).

## 7. CLI release asset (measured 2026-12-03)

- **Release asset:** `soundcraft-cli-0.21.0-macos-universal.zip`, 9,862,432 bytes
  (9.4 MB), tag `v0.21.0`.
- **SHA-256:** `8f765ae92917254b5231d75e89acf903f7258f23d1604305385fbe93efcdb6a7`
  (matches `SHA256SUMS.txt`, 5,123 bytes).
- Downloaded, checksum-compared, unzipped: top-level folder
  `soundcraft-cli-0.21.0-macos-universal/` holds `soundcraft-cli` plus `LICENSE-APACHE`,
  `LICENSE-MIT`, `NOTICE`, `ATTRIBUTION.md`, `README.md`.
- `soundcraft-cli --version` → `soundcraft-cli 0.21.0 (macos aarch64)`;
  `commands --json` → 485 entries; `plugins` → 31 lines.
- The bundle `/Applications/SoundCraft.app/Contents/MacOS` holds only `SoundCraft`;
  `find "/Applications/SoundCraft.app" -name 'soundcraft-cli'` prints nothing, and
  `command -v soundcraft-cli` is empty before the user-local install.

## Round 2026-12-03 (refresh)

- Pinned to `v0.21.0` = `8e700934fd37f74377b21d8625329ac517012e54`; installed
  `soundcraft 0.21.0 (macos aarch64)`.
- Re-measured live: 485 engine commands, 31 plugins, 17 MCP tools + 2 resources, protocol
  2025-06-18. Re-derived: 73 UI commands, 18 control methods (+2 aliases), 10 CLI subcommands,
  34 channel formats, 512 catalog leaves, 397/512 parity, 14 library crates.
- Corrected the previous 484/554 counts to 485/558 production (the old method included the
  `#[cfg(test)]` `test.panic_probe`).
- Added rows 6–8, 10, 11, 14, 18 for AAF, MIDI input, localization, send automation,
  entitlements, take parts and the web API; re-checked every carried row rather than copying it.
- Re-resolved every repo path cited in `SKILL.md` against the checkout.
