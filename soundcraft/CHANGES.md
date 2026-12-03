# 2026-12-03 — v0.20.1 -> v0.21.0

Re-pinned from v0.20.1 (`a52bbdccbe15342f44e0de1906bf71a621e7a68f`) to **v0.21.0**
(`8e700934fd37f74377b21d8625329ac517012e54`, published 2026-11-29). The installed
`/Applications/SoundCraft.app` reports 0.21.0 and its binary prints
`soundcraft 0.21.0 (macos aarch64)`; the bundle still holds only `SoundCraft`, no CLI.
`git diff v0.20.1..HEAD --stat` = **420 files changed, +45,132/−22,617**.

## Counts (old -> new, with what changed)

- **Engine commands 483 -> 485 production (published as 484).** The old 484 included `test.panic_probe`, which is
  declared in a `#[cfg(test)] mod panic_probe` inside `crates/engine/src/cmd.rs` and never exists
  in a release registry. Correct v0.20.1 production was **483**; the live 0.21.0 CLI reports
  **485**. Delta: **+2**, `file.preview_aaf` and `file.import_aaf` (new `crates/engine/src/cmd/aaf.rs`,
  33 production modules). The static 486 figure is 485 production + the test-only probe.
- **UI commands 70 -> 73.** Added `window.import_aaf`, `ui.language`, `ui.sends_default`
  (`crates/ui-egui/src/menus.rs`). A running app therefore reports **558** ids
  (485 + 73), not the previously published 554; the old figure over-counted the test probe by one.
- **Control methods 17 -> 18 (+2 aliases).** Added `audio.health` (`{reset?}` returns callbacks,
  xruns, late callbacks, worst load, device and buffer state). The control server now closes a
  connection after a line that is not a JSON request object with a string `method`
  (`apps/soundcraft/src/control_server.rs`). There is still no authentication; loopback only,
  16 connections.
- **MCP 17 tools + 2 resources — unchanged**, protocol still `2025-06-18` (accepts
  `2025-03-26`/`2024-11-05`), batch cap 1000. The server plumbing now comes from shared
  `craft-mcp-server`; the tool/resource set was verified live with an `initialize` /
  `tools/list` / `resources/list` exchange.
- **CLI 10 subcommands — unchanged.** No subcommand or flag was added; clap now propagates
  `--version` to subcommands. `soundcraft-cli app` now treats `ui.scroll`, `ui.zoom` and
  `audio.health` as control methods, fixing the earlier misrouting caveat.
- **Built-in plug-ins 30 -> 31** (27 processors -> 28 + 3 instruments): Frequency Shifter
  (`freq_shifter`, `crates/dsp/src/plugins/freq_shifter.rs`). Live `plugins`/`engine.plugins`
  both return 31.
- **UI languages 1 -> 5**: `en`, `pt-BR`, `fr`, `es`, `zh-Hans`
  (`crates/ui-egui/src/localization.rs`; catalogs under `crates/ui-egui/locales/`). fr is partial
  (~62 %); pt-BR/es/zh-Hans cover fixed strings; Spanish terminology is native-reviewed, the other
  catalogs are not; no RTL.
- **Workspace library crates 13 -> 14**: new `crates/interchange`. `crates/model` and
  `crates/time` are now compatibility facades over `craft-scraft-format` / `craft-time`, and
  `crates/midi` re-exports `craft-midi`.
- **Craft-libs pins unified** at `8fa4db64a9bb943520259ea95331a303ba788f21` for all 19
  dependencies (previously `75895c…` for audio/media and `6e03f65…` for docpath/ui/update).
  The egui fork moved `6d518fc7…` -> `b9770908e0f304896f9658d239a7b29cf8af1564`; workspace
  `rust-version` 1.90 -> 1.95.
- **Unchanged counts:** 34 channel formats, 512 catalog leaves, 397/512 engine parity (77.5 %),
  7 AudioSuite legacy non-plug-in names, 7 write extension aliases, `FORMAT_VERSION = 1`,
  `MAX_BATCH_CALLS = 1000`, `MAX_SESSION_BYTES = 256 MiB`, `MAX_RATE_EXPANSION = 128`,
  `MAX_IMPORT_SAMPLES = 1 << 30`, `BUNDLE_LIMITS` 10,000 / 1 GiB, 4-hour bounce cap.

## Automation, formats and features

- **AAF import (new).** `file.preview_aaf` returns a read-only plan; `file.import_aaf` consumes
  that plan plus `selected` track indices and builds new tracks. Strict subset: external
  mono/stereo PCM WAV, editable clips/handles, relink and timecode mapping; `media` only `copy`;
  absolute/relative mapping; media must be a real file directly inside `media_dir`; importing into
  a non-empty session requires the same sample rate. No gain/fades/transitions/embedded essence/
  split channels/mixed rates, and **no AAF/OMF/`.ptx` export**. New `crates/interchange` plus
  `craft-aaf`/`cfb`.
- **MIDI input (new).** Keyboards/pads play record-armed or monitored MIDI/instrument tracks and
  are recorded into MIDI clips; per-track `track.input` accepts `MIDI:<channel>:<device>` (`*` for
  any), `setup.midi_input_filter` filters recorded message kinds, and `ui.inspect` reports
  `midi_inputs`/`midi_events`/`midi_events_dropped`. `midir` (ALSA/CoreMIDI/WinMM) backs it.
  Played/recorded on Linux only; macOS/Windows build but are untested with hardware. Still no MIDI
  output, clock, thru, or loop/merge MIDI recording.
- **Send automation (new).** Bus-send pan (mono-to-stereo) and stepped ordinary-bus mute are read
  during the mix (`crates/mix/src/send_automation.rs`, `docs/send-automation.md`). A soloed VCA now
  solos its members. `mix.pan` requires `index` on stereo; `mix.volume` returns per-track dB and a
  `clamped` flag; `ui.sends_default` chooses the level a new send starts at.
- **Plug-in hosting.** VST3 editors now open on Linux/X11 (with `IRunLoop`), joining macOS and
  Windows; embedded CLAP editors are Windows and Linux/X11 only; AU editors remain absent. The
  macOS hardened-runtime entitlements `disable-library-validation` and
  `allow-unsigned-executable-memory` now ship in `packaging/macos/entitlements.plist` and are
  applied to the app and CLI by `package.sh`, removing the previous VST3 block (runtime check on a
  signed build still pending). VST3 scanning gained the standard system/user paths.
- **Session/video/session plumbing moved to craft-libs.** `.scraft` JSON, validation and `.scraftz`
  bundles now live in `craft-scraft-format` (still `format_version` 1, duplicate-field refusal and
  256 MiB cap); `.scraftz` remains browser-only. H.264/ProRes come from `craft-video`, MJPEG from
  `craft_video::mjpeg`, and MIDI files from `craft-midi`. Container/codec support is unchanged:
  H.264, ProRes and Motion JPEG decode; HEVC/AV1/DNx do not; no video export.
- **Recording.** Audio takes still stream to WAV on disk, but a take that fills one file continues
  in `<name>-2.wav`, `-3.wav`, … and the parts are placed as one take; the header is rewritten
  every second. MIDI record passes build a clip on stop with a 1,048,576-event cap.
- **Web build.** `window.soundcraft` exposes `request`, `execute`, `commands`, `docInspect`,
  `uiInspect` and `screenshot` over the same control requests, with a 64-call queue; no TCP and no
  filesystem, and sessions save as `.scraftz`.
- **Preferences.** Still nine pages, now four wired controls (Theme, Reduce Visual Effects, Levels
  of Undo, Sends Default); Language is in the separate Appearance window. Five catalog placeholders
  are unchanged.
- **Shortcuts.** Delete/Backspace now clears the selection in the Edit/separate Mix window when no
  text field has focus; `Shift+A` bypasses a track's inserts; `Cmd+Alt+L` still collides with
  `edit.move_selection_left`. `event.quantize` accepts `1/4t`; `markers.add` validates `kind`.

## Carried forward unchanged (re-verified)

- Defensive exports: hard-link refusal, exclusive part files, occupied-name skipping for Export
  Clips, and symlink rules in `write_file`.
- The 128-fold import growth guard and ~4 GiB f32 sample cap; locked clips kept whole through
  Separate/Trim/range edits and split first by Event Time operations.
- Per-sample track/master volume automation (with trim/VCA), insert-parameter automation still
  per block.
- `.scraft` 256 MiB cap, ten numbered `Backups/`, atomic save, `.scgrp` path confinement.
- 4-hour bounce cap, BWF `bext` TimeReference on WAV bounces/stems, seven write aliases.
- 34 channel formats, 512 catalog leaves, 397/512 parity, 17 MCP tools + 2 resources, 10 CLI
  subcommands, 7 AudioSuite legacy process names.
- Five placeholder menu leaves and the shortcut collision; docs still lag the code in the places
  listed in `SKILL.md`.

## Method

- `git rev-parse HEAD` = `8e700934fd37f74377b21d8625329ac517012e54`; `git diff v0.20.1..HEAD --stat`
  = 420 files, +45,132/−22,617. The clone is shallow, so no commit count is claimed.
- Counts were re-derived from the code and, for the engine/plugin/MCP surfaces, observed live with
  the 0.21.0 release CLI: 485 `commands --json` entries, 31 `plugins` lines, and a 17-tool /
  2-resource / 2025-06-18 MCP handshake. The full engine id-literal set was diffed against the
  v0.20.1 tree; the two AAF ids are the only additions.
- The installed bundle was read only through `--version` and `Info.plist`; `--help`/`--version`
  were run; the GUI was never launched. No build, test run or commit was made.

# SoundCraft — round 2026-11-12 changes

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## 2026-11-15b — CLI availability and install

Round 2026-11-15b ("the launcher installs the app, not the CLI"). `/Applications/SoundCraft.app/Contents/MacOS` holds only `SoundCraft`, `find "/Applications/SoundCraft.app" -name 'soundcraft-cli'` finds nothing and `command -v soundcraft-cli` is empty, so a launcher-only install has no CLI. The *Launch on macOS* bullet that named a version-stamped release zip and ended with "or build it" was removed and replaced by the canonical **Getting the CLI (the launcher installs the app, not the CLI)** subsection inside `## How to operate` — `PATH` check (`soundcraft-cli --version` must report 0.20.1), bundle check, then a user-local download of `soundcraft-cli-0.20.1-macos-universal.zip` (9.0 MB) from the `v0.20.1` release with a `SHA256SUMS.txt` checksum compare, `unzip`, `install -m 0755` into `~/.local/bin` and a `--version` run, no `sudo`, nothing written into `/Applications`. This is the app the recipe was proved on end to end: the shipped code block ran verbatim against a throwaway home, printed `checksum OK` and `soundcraft-cli 0.20.1 (macos aarch64)`. The seven sections, pins, audit basis and counts are untouched.

Re-pinned: v0.18.0 (`5ff012ab`) -> v0.20.1 (`a52bbdc`, installed `soundcraft 0.20.1 (macos aarch64)`). v0.19.0, v0.19.1 and v0.20.0 shipped between the two pins; the shallow checkout carries only the v0.18.0 and v0.20.1 tag objects, so the delta was measured against v0.18.0.

## Corrected / re-measured

- **Audio formats left the repo.** `crates/audio-io` is deleted; `craft-audio` (pinned at `75895c…` in `Cargo.toml`) now supplies decode/encode/peaks, and `crates/model/src/source.rs::FileFormat` only maps them onto the session. Write extension aliases were re-measured **6 → 7**: `wav`, `wave`, `bwf`, `aif`, `aiff`, **`aifc`**, `flac` (the exact list is asserted by `apps/soundcraft-cli/tests/it/behaviour.rs`). Read gains Opus, AC-3/E-AC-3 and `.mov`/`.mka` audio (`docs/file-format-parity.md`, updated 2026-11-11).
- **Workspace crate count corrected 14 → 13.** The README's old crate table row for `soundcraft-audio-io` is gone; the workspace is 13 library crates plus `soundcraft`, `soundcraft-cli`, `soundcraft-web` and `xtask`.
- **`setup.playback_engine` corrected.** The previous skill said playback never reads it and only the headless `applied: false` shape mattered. At this tag a programmatic desktop call routes device/buffer through `ui.audio_device` and applies delay compensation (`crates/ui-egui/src/panels/windows.rs::setup_audio_command`), while headless still stores the request and returns `applied: false` (`crates/engine/src/cmd/setup_more.rs`). The remaining alpha blocker is the duplex/channel-routing path, not device choice.
- **CLI flag list completed.** `convert` has `--in-place`; `info` has `--compact`; `run`/`script` have `--inspect --compact --in-place`; `app` has `--compact`. The previous skill omitted these while listing the rest.
- **Labels are no longer the ids' names.** Beat Detective displays "Beat Analysis", QuickPunch "Punch Recording", Sibelius "MusicXML", x-form "Rendered (High Quality)", HEAT "Analog Saturation", Melodyne "No ARA plug-ins", Ableton Link "Tempo Sync", Pro Tools Search "Search"; the `lofi` plug-in displays "Bit Crusher" (`crates/engine/src/feature_names.rs`, `crates/dsp/src/plugins/harmonic.rs`). Command ids, catalog paths and saved values are unchanged; legacy catalog paths still dispatch. Five catalog leaves are disabled placeholders with "Not available yet." (`crates/engine/src/catalog.rs::PLACEHOLDERS`).
- **Shortcut claim corrected.** The previous skill listed Cmd+Alt+L as Clip Loop. Both `clip.loop` and `edit.move_selection_left` declare it, and `command_for` returns the earlier-registered `edit.move_selection_left` (`edit::specs()` precedes `clip::specs()`), so the key moves the edit selection. The skill now says to trigger Clip Loop by id and flags the collision. `Space` is declared by play/stop/toggle but is handled before the registry, so it still plays/stops.
- **New behaviour documented from the diff:** defensive exports (exclusive part files; `write_file` refuses dangling links, non-regular/read-only files and hard links; Export Clips skips occupied names and numbers a same-named run once) in `crates/engine/src/io.rs`; the 128-fold import growth guard (`crates/engine/src/io/import.rs`); locked clips kept whole through Separate/Trim/range edits and split first by Event Time operations (`crates/engine/src/edit.rs`, `crates/engine/src/cmd/event.rs`); per-sample track/master volume automation, hosted-instrument latency compensation, serial audio-thread strips and a bounded Consolidate tail (`crates/mix/src/`); CLAP reset releasing held notes (`crates/clap-host/src/plugin.rs`); Smart Tool chords, zoom auto-repeat and selection-centring arrows (`crates/ui-egui/src/shortcuts.rs`); Sub-counter format menu, scrolling menus, I/O search and colour-strip double-click (`crates/ui-egui/src/`); updater result states and install-at-exit (`crates/ui-egui/src/updates_ui.rs`); video frame budgets (`crates/video/src/movie.rs`).
- **Counts re-derived, not carried:** engine **484, unchanged** (the full id-literal set was diffed against the v0.18.0 tag tree); UI commands **70, unchanged** (sorted id list identical); live `engine.commands` **554**; MCP **17 tools + 2 resources**; control **17 methods (+2 aliases)**; CLI **10 subcommands**; **30** plug-ins; **34** channel formats; **512** catalog leaves and **397/512** engine parity; **7** AudioSuite legacy non-plug-in names; `FORMAT_VERSION` **1**; `MAX_BATCH_CALLS` **1000**; `MAX_SESSION_BYTES` **256 MiB**; `MAX_RATE_EXPANSION` **128**; `MAX_IMPORT_SAMPLES` **1 << 30**; `BUNDLE_LIMITS` **10,000 entries / 1 GiB**; bounces capped at **4 hours**.

## Method

- `git rev-parse HEAD` = `a52bbdccbe15342f44e0de1906bf71a621e7a68f` (tag `v0.20.1`); `git diff v0.18.0..HEAD --stat` = 171 files changed, +3,824/−5,732. The clone is shallow, so only the v0.18.0 and v0.20.1 tag objects are present and no commit count is claimed.
- Counts re-derived with the extraction named in `evidence.md` §5, run against HEAD and against a `git archive v0.18.0` tree. The literal `cmd!` id list and the complete dotted-id literal set both diff clean; the sorted UI id list is identical; helper-macro counts are 17/61/6/10 on both sides.
- Every repo path cited in `SKILL.md` was re-resolved against the checkout; the removed `crates/audio-io/**` citations were replaced with `crates/model/src/source.rs` and `craft-audio` references, and the rest exist.
- The installed bundle was read only through `--version` and `Info.plist` (`soundcraft 0.20.1 (macos aarch64)`, `ai.storyteller.soundcraft`); `--help` was run; the GUI was never launched. No build, no test run and no commit was made.

## Unchanged

- 484 engine specs, 70 UI commands, 554 live ids, 17 MCP tools + 2 resources, 17 control methods (+2 aliases), 10 CLI subcommands, 30 built-in plug-ins, 34 channel formats, 512 catalog leaves, 397/512 parity, 7 AudioSuite legacy process names, `FORMAT_VERSION` 1, the 256 MiB session cap and the 10,000-entry / 1 GiB bundle limits.
- The egui fork pin `6d518fc7…` is unchanged. The craft-libs pins split: `craft-audio`/`craft-media` at `75895c…`, `craft-docpath`/`craft-ui`/`craft-update` at `6e03f65…`.
- Folded history from the previous skill (now kept only here): **v0.17.0 → v0.18.0** added the nine-page Preferences window, complete Grid/Nudge time scales, BWF `bext` stamps on WAV bounces, the 256 MiB session cap with duplicate-field/duplicate-payload refusals, transient live input toggles and `commands --json`, and moved UI commands 68 → 70 (live 552 → 554). **v0.16.0 → v0.17.0** changed 18 files: score export notes when bars are shorter than a sixteenth, MIDI export bounded to the notes a trimmed clip still plays, AIFF negative channel counts rejected, and VST3 multi-out instruments accepted with up to 64 buses (only bus 0 activated per direction). **v0.15.0 → v0.16.0** added `view.zoom_toggle_cancel` (engine specs 483 → 484) and a hostile-input hardening wave (automation `value_at`, grid/tempo math, non-finite DSP, CAF/WAV/FLAC/MIDI/H.264 bounds); an earlier audit had wrongly dated Zoom Toggle cancellation to v0.15.0.

## Known gap in this round

- The 554 figure is arithmetic from the two registries plus an overlap check: `soundcraft-cli` is not installed on the authoring machine and the bundle ships only the GUI, so no live `engine.commands` reply was observed and no `commands --json` output was captured.
- The exact `craft-audio` `DECODE_EXTENSIONS` array was not opened at the pinned rev (the commit is absent from every local craft-libs checkout and Cargo cache). The 7-entry write list and the new import families are taken from the repo's own CLI test and `docs/file-format-parity.md`; the read list is the app's `FileFormat` mapping plus that doc.
- GUI behaviour, the Preferences placeholders and the disabled catalog placeholders were verified from code and unit tests, not from a running window. `docs/parity-checklist.md` was read, not regenerated (that needs a build).
