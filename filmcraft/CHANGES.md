# 2026-12-10 — v0.21.0 -> v0.21.1

Re-pinned: v0.21.0 (`1d72183dba1a424c16404741982472f98e294253`) -> **v0.21.1**
(`b2853f13f27f3bafdaf96666f9c5f121bf98f7df`, installed `filmcraft 0.21.1`). Round: 11 files changed,
+344/−65; one squashed hotfix commit. Craft-libs pins unchanged (`a4db7995…` and `33fb95c7…` for
`craft-fcproj-format`).

## What changed

- **A project copied away from its media still finds it (#5568).** `.fcproj` now stores, beside every
  media/proxy path it holds relative, the file's absolute location (`project.saved_media_paths`).
  Opening tries both and uses the first that names a regular file; **Settings ▸ Media ▸ Find media**
  (`media.findMedia`: `relativeFirst` default, or `savedLocationFirst`) picks the order
  (`crates/engine/src/doc_path.rs`, `crates/project/src/lib.rs`, `crates/engine/src/settings/schema.rs`,
  `docs/project-files.md`).
- No schema step: the field is optional, schema stays **19**, and a v0.21.0 build ignores it and loses
  only the fallback. Files saved by v0.21.0 have relative paths only.

## Automation surface

- Command registry **748 -> 748** at runtime: the 0.21.0 and 0.21.1 release CLIs both list 748 unique ids
  (`commands --json`), and the sets are equal (added `[]`, removed `[]`).
  **Count correction:** the previous edition's **573** was a static scan that misses per-module helper
  functions (named `query`, `q`, `cmd`, …) and id macros (`label_cmd!`, `align_cmd!`, `camera_keys!`).
  It still matches at both tags (176 + 17 + 344 + 36 literals, union 573) and is useful for the
  tag-to-tag diff, but 748 is the registry size to quote.
- UI-only ids (`uic!`) **236 -> 236**: identical set; not exposed by the CLI/`command_list`.
- CLI **13 subcommand words**, control channel **24 methods**, MCP **17 tools + 2 resources**: unchanged.
  No CLI, control-server, control-handler, MCP or auth file appears in the diff.
- New preference `media.findMedia` (`relativeFirst` | `savedLocationFirst`); no command id was added for
  it — set it with `prefs.set`.

## Counts that moved

None. Export formats 22, built-in presets 45, caption formats 7, transitions 112, video effects 93/16,
audio effects 53, blend modes 27, log curves 10, shortcut presets 4, panels 29, workspaces 11,
languages 17, schema 19, project read cap 256 MiB — all re-measured at v0.21.1 and unchanged.

## Method

`git diff --shortstat v0.21.0..v0.21.1` = 11 files, +344/−65; `git rev-list --count` = 1. Count sets
were re-derived at both tags with the same extraction recipe (`evidence.md` §2) and diffed.

# 2026-12-03 — v0.20.1 -> v0.21.0

Re-pinned: v0.20.1 (`cedf0c9bd060eb06a977d532402be2097c9ebe42`) -> **v0.21.0**
(`1d72183dba1a424c16404741982472f98e294253`, installed `filmcraft 0.21.0`). Round: 911 files changed,
+39 051/−122 609; one squashed release commit. Craft-libs pin `b72cb4d6…` -> **`a4db7995…`**, with the
`.fcproj` envelope on a separate pin **`33fb95c7…`**.

## Automation surface

- **Engine command ids 543 -> 573** by the documented union recipe (first literal of every `cmd!` /
  `query!` / local `spec(…)` call plus every `CommandSpec { id: … }` literal under `crates/engine/src`,
  tests excluded). Added **29 `script.*` commands** and the query **`timeline.slipPreview`**; nothing
  removed. UI-only ids (`uic!`) **223 -> 236**: 6 `export.preview.*`, 6 `script.*`,
  `window.workspace.script`.
- **Previous count corrected: 399 was wrong.** The old recipe missed the per-module `spec("…")` helper
  that declares most of the registry (344 of 573 ids at this tag). The same recipe applied to v0.20.1
  gives 543, so the +30 delta stands.
- **CLI 13 subcommand words unchanged.** New: the CLI refuses the desktop Launcher's
  `--launch-profile` / `--profile-root` (exit 2) and prints export `warnings` on stderr
  (`apps/filmcraft-cli/src/main.rs`).
- **Control channel: 24 methods unchanged**, but the wire format, token comparison and reply shape moved
  to craft-libs' `craft-control-protocol` (`apps/filmcraft/src/control_server.rs`,
  `crates/automation/src/bridge.rs`). `ui.inspect` now reports `control: {port, listening, error}`; a
  bridge that reaches a foreign server says "not a FilmCraft control server"; the documented example port
  is **9886** (was 9876).
- **MCP 17 tools + 2 resources unchanged.** The stdio transport is craft-jsonrpc's bounded line adapter
  (2 GiB cap each way) instead of the 1 MiB duplex pipe.
- `media.relink` gained **`confirmScriptSameFootage`**; `media.replaceFootage` still checks Script marks
  (`crates/engine/src/relink.rs`).

## New capabilities

- **Lined Script.** A Script project item (schema **19**) with screenplay rows, setups, takes bound to
  rows (candles), script marks with source times, per-row colours, offscreen lines and independent
  thumbnails; a Script panel and the **Script** workspace (menu label **Lined Script**); 29 `script.*`
  commands (`crates/project/src/script.rs`, `crates/engine/src/script_commands.rs`,
  `crates/ui-egui/src/panels/script.rs`, `docs/script-window-settings.md`). Partial by design: no font
  family, word-wrap toggle, pre-roll, Show Frames, take filtering, continuous interpolated playback or
  white canvas.
- **Slip Monitor.** Four-up preview while the Slip tool drags; read-only `timeline.slipPreview` returns
  `previous`/`in`/`out`/`next`, clamped `delta`, `offsetFrames`, `atLimit` and linked clips
  (`crates/engine/src/slip.rs`, `crates/ui-egui/src/panels/slip_monitor.rs`).
- **Export preview** (UI-only): seek bar, frame step, start/end, Play/Stop over the export range, ids
  `export.preview.*` (`crates/ui-egui/src/panels/export_mode/preview.rs`).
- **Export report** names the encoder (`NVENC`, `VideoToolbox` or `software`) and explains a hardware
  decline in `warnings` (`crates/export/src/{lib,job}.rs`).
- **APV 4:4:4 profiles write full-resolution chroma** (`crates/export/src/encoders.rs`).
- **Project reads capped at 256 MiB** (`MAX_PROJECT_BYTES`, `crates/format/src/lib.rs`).
- **Uncompressed / PackBits YCbCr TIFF stills apply their Orientation tag.**

## Counts that moved

| Surface | v0.20.1 | v0.21.0 |
|---|---:|---:|
| Engine command ids | 543 | **573** (+29 `script.*`, +`timeline.slipPreview`) |
| UI-only ids | 223 | **236** (+13) |
| Panels | 28 | **29** (+Script) |
| Workspaces | 10 | **11** (+Script) |
| Project schema | 17 | **19** (+v18 camera raw upstream, +v19 Script) |
| Craft-libs pin | `b72cb4d6…` | **`a4db7995…`** (+`33fb95c7…` for `craft-fcproj-format`) |

Counts that did **not** move: CLI subcommand words 13, MCP tools 17 + 2 resources, control methods 24,
export formats 22, built-in presets 45, UI languages 17, caption formats 7, transitions 112, blend modes
27, camera log curves 10, shortcut presets 4, effect catalogue 93 video across 16 folders / 53 audio.

## Moved code, not moved capability

Fourteen crates were deleted and their work now comes from craft-libs: `craft-video` (H.264 decode +
encode, HEVC, VP9, AV1, MPEG-2/1, APV, ProRes, DNx), `craft-media` (AVI/OpenDML, MPEG-TS/PS, MXF, Ogg),
`craft-audio` (AAC/AC-3/MPA/Opus/FLAC plus the MP3 encoder), `craft-timeline` (exact time, EDL, ALE,
XML/OTIO, the interchange report), `craft-psd`, `craft-dpx`, `craft-exr`, `craft-tiff`, `craft-tga`,
`craft-hdr`, `craft-raw`, `craft-control-protocol`, `craft-jsonrpc`, `craft-fcproj-format`.
`crates/{time,captions,cfb,isobmff,matroska,bitstream}` are now re-export shims. No import or export
format was lost.

## Corrected / re-measured

- **Kokoro natural voices are in official packages.** `packaging/macos/package.sh` (and the Linux,
  Windows and FreeBSD scripts) build the app **and the CLI** with `--features filmcraft/neural-voices`;
  the previous skill said they were off in releases. `whisper` remains unenabled by every packaging
  script, so `transcript.generate` still reports "speech-to-text is not available in this build".
- **Project schema 17 -> 19**, not "17 unchanged". v18 is camera raw Source Settings defined upstream and
  not implemented here; v19 is Script items.
- **Doc drift updated**: `docs/architecture.md` and the README layer table still list deleted crates;
  `docs/roadmap.md` M6 still says 24 presets; `file.exportMedia`'s `audioCodec` doc still omits `mp3`.

## Carried forward unchanged

Feature prose for trimming / multicam / Essential Sound / proxies / ingest / Project Manager /
GPU-CPU rendering / export ranges / interchange matrix; the limitation list (no `.prproj`, no plug-ins,
AV1 has no encoder, HEVC hardware-only, DNG-only raw, no embedded caption codecs, one project at a time,
external video output is a dead preference, AI minimal); the CLI 13-word surface and its non-Launcher
flags; the token-authenticated control channel's 4 MiB / 16-connection / 120 s / 60 s limits; MCP's
17-tool split; the `.prfpset` preset folder.

## Method

- Audit basis from `git rev-parse HEAD` = `1d72183dba1a424c16404741982472f98e294253` (tag `v0.21.0`, one
  squashed release commit). The installed bundle prints `filmcraft 0.21.0`, `--help` matches the source,
  and `Info.plist` says 0.21.0 / `ai.storyteller.filmcraft` / macOS 11.0. The GUI was never launched.
- Round is a tree diff: `git diff --shortstat v0.20.1..HEAD` = 911 files, 39 051 insertions, 122 609
  deletions.
- Command ids: the union recipe above, run at both tags; set diff added 30, removed 0.
- Other counts are code reads at this tag (`Format::ALL` 22; `p(` presets 45; `#[tool(` 17; `uic!` 236;
  `WORKSPACES` 11; `PanelKind::ALL` 29; `SCHEMA_VERSION` 19; `tr(` 112; `BLEND_MODES` 27;
  `LogCurve::ALL` 10; `BUILTIN_PRESETS` 4; `i18n/*.tsv` 16 + English).
- Every repo path cited in `SKILL.md`, `evidence.md` and `references/` was re-resolved against this
  checkout.

## Known gap in this round

- No runtime enumeration: the macOS bundle ships only the GUI binary, so `filmcraft-cli commands`,
  `describe` and MCP `command_list` were not run. 573 is a static count.
- The GUI was not launched: Script, Slip Monitor, export preview and the workspace changes are read from
  code and tests.
- craft-libs was consulted only for pins and feature lists; the moved codec/container/time/interchange
  behaviour is not auditable in this repository.

# FilmCraft — round 2026-11-12 changes

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## 2026-11-15b — CLI availability and install

Round 2026-11-15b ("the launcher installs the app, not the CLI"). `/Applications/FilmCraft.app/Contents/MacOS` holds only `FilmCraft`, `find "/Applications/FilmCraft.app" -name 'filmcraft-cli'` finds nothing and `command -v filmcraft-cli` is empty, so a launcher-only install has no CLI. The "**The CLI is not inside the .app**" paragraph — which guessed an arch-specific asset name and offered `cargo run --release -p filmcraft-cli -- commands` as the alternative — was replaced by the canonical **Getting the CLI (the launcher installs the app, not the CLI)** subsection inside `## How to operate` — `PATH` check (`filmcraft-cli --version` must report 0.20.1), bundle check, then a user-local download of the real asset, `filmcraft-cli-0.20.1-macos-universal.zip` (100.1 MB), from the `v0.20.1` release with a `SHA256SUMS.txt` checksum compare, `unzip`, `install -m 0755` into `~/.local/bin` and a `--version` run, no `sudo`, nothing written into `/Applications`; building from source is now labelled a developer path only. That also corrects the guessed arch-specific asset name to the universal one the release actually publishes. The seven sections, pins, audit basis and counts are untouched, and the recipe was proved end to end on the smallest CLI in the batch (SoundCraft, 9.0 MB).

Re-pinned: v0.18.0 (`015d5b3`) -> v0.20.1 (`cedf0c9`, installed `filmcraft 0.20.1`).

## Corrected / re-measured

- **Export formats 21 -> 22.** The new variant is `Format::Mp3` (`crates/export/src/format.rs`,
  `ALL: [Format; 22]`), written by a new in-repo encoder crate (that crate was removed at v0.21.0;
  the MP3 encoder is craft-audio's now) through `crates/export/src/mp3_out.rs`. CBR only, 16-48 kHz,
  mono or stereo, no ID3 or gapless tag. CLI `--format mp3` and the `.mp3` extension guess were added
  (`apps/filmcraft-cli/src/main.rs`).
- **Built-in export presets 44 -> 45**: one new preset, "MP3 48 kHz 320 kbps"
  (`crates/export/src/presets.rs`, counted as the `p(` entries of `builtin_presets`).
- **Engine command ids 398 -> 399**: added **`lumetri.exportCube`**, removed none. It bakes a clip's
  Color Grading pipeline to a 3D `.cube` LUT (default size 33), samples it at the playhead and names
  what a LUT cannot hold in `leftOut` (`crates/engine/src/color.rs`, `crates/render/src/lumetri_cube.rs`).
- **The feature-naming migration landed.** Display labels changed, ids did not:
  effect `lumetri` "Lumetri Color" -> **Color Grading**; panels "Lumetri Color" -> **Color Grading**
  and "Lumetri Scopes" -> **Video Scopes**; the presets folder shows **Color Grading Presets** under
  the unchanged key `Lumetri Presets`; the preference is now **Enable External Video Output**
  (`playback.enableTransmit`). Old names stay lookup aliases for effects, panels and shortcut imports,
  and FCP7/FCPXML/EDL keep writing `Lumetri Color` so exports are byte-identical
  (`docs/feature-naming.md`, `crates/project/src/effect.rs` `find_effect_by_name` /
  `interchange_name`, `crates/ui-egui/src/dock.rs`, `crates/engine/src/shortcuts.rs`).
- **PSD stills open — the previous limitation was wrong.** `psd` was already in
  `STILL_EXTENSIONS` at v0.18.0 and `crates/media/src/still/psd.rs` decodes the flattened composite
  (grayscale/RGB, 8 or 16 bits kept at 8, raw or PackBits, merged transparency unblended from white).
  The skill no longer lists PSD as unreadable; what stays absent is layers, PSB, CMYK, Lab, indexed,
  32-bit and ZIP-compressed documents (`docs/file-format-parity.md:57`).
- **Video Display Format is a sequence setting.** `sequence.settings` accepts
  `videoDisplay: timecode|feet35|feet16|frames`; `SequenceSettings::display` is new and files from
  before it load as Timecode. The Timecode effect gained a `time_format` choice with the same four
  options (`crates/time/src/lib.rs` `TimeDisplay`, `crates/project/src/sequence.rs`,
  `crates/project/src/effect/vfx.rs`). Project schema is still 17: the field is `#[serde(default)]`.
- **New items can be created inside a bin.** `file.newSequence` and every `File ▸ New` item command
  (`newAdjustmentLayer`, `newBarsAndTone`, `newBlackVideo`, `newColorMatte`, `newCountingLeader`,
  `newTransparentVideo`) accepts `bin: binId`; a bin that does not exist is an error, not a silent
  fall back to the root (`crates/engine/src/commands.rs`, `crates/engine/src/named_targets_tests.rs`).
  `file.newSequenceFromClip` and `file.newBin` keep their existing parameters (`items`, `parent`).
- **Named targets are declared, not inferred from prose.** `CommandSpec` carries `NamedKeys`
  (`clips`/`clip`/`items`/`item`) derived from the parameter doc, and a differential test enforces
  that a command documenting a key really reads it (`crates/engine/src/commands.rs`). The
  `command.list` JSON shape is unchanged; agents see the same `params` string.
- **A screenshot without `path` goes to a private temp folder.** `ui.screenshot` with no `path` is
  written to an owner-only `FilmCraft-<nonce>` folder under the engine temp dir
  (`private_temp_dir`, `crates/engine/src/lib.rs`; `crates/ui-egui/src/control.rs`), and the
  session-log / voice-over fallbacks use that folder instead of the shared temp dir when no data
  directory is configured (`crates/ui-egui/src/panels/menu_dialogs.rs` `logs_dir`,
  `crates/engine/src/voiceover.rs` `media_dir`).
- **Audio codecs and Ogg changed owner.** AAC, AC-3/E-AC-3, MP1/MP2, Opus, FLAC and the Ogg demuxer
  moved to craft-libs (`craft-audio`, `craft-media`); the per-codec crates `aac`, `ac3`, `mpa`, `opus`, `flac`,
  `ogg` are deleted here and the whole craft-libs pin moved from `c5a1cbfb…` to **`b72cb4d6…`**
  (`Cargo.toml`, `docs/architecture.md`). Container/codec behaviour beyond the re-export is not
  auditable in this repo.
- **`--graphics low-power`** joins the modes (Linux integrated GPU); `--help` was run live and prints
  it (`apps/filmcraft/src/args.rs`).
- **DNG raw development settings exist only in the crate.** `ProcessOptions` (white balance,
  exposure, highlights, demosaic quality, `target_size`, `apply_opcodes`) and the opcode lists are new
  in `crates/dng`, but the app still imports through `filmcraft_dng::decode` and exposes no raw
  controls (`crates/media/src/still/dng.rs`); `Highlights::Recover` develops like `Clip`.
- **"H.264 is our only software delivery codec" was already stale** in the README; the skill keeps
  saying the built-in encoders cover H.264 (up to High 10), ProRes, DNxHR, APV, MJPEG, the still
  formats and now MP3.
- **Caption export UI gained a track picker** when the sequence has more than one caption track
  (`docs/captions.md`, `crates/ui-egui/src/panels/caption_export.rs`); the engine formats and
  commands are unchanged.

Counts that did **not** move at v0.20.1, stated as such in the skill: CLI subcommand words 13, MCP
tools 17 + 2 resources, control methods 24, panels 28, workspaces 10, UI languages 17, project schema
17, caption formats 7, transitions 112 (84 current + 21 Legacy + 7 Obsolete), blend modes 27, camera
log curves 10, shortcut presets 4, effect catalogue (93 video across 16 folders, 53 audio).

## Method

- Audit basis from `git rev-parse HEAD` = `cedf0c9bd060eb06a977d532402be2097c9ebe42` (tag `v0.20.1`,
  one squashed release commit). The installed bundle prints `filmcraft 0.20.1`, `--help` matches the
  source, and `Info.plist` says 0.20.1 / `ai.storyteller.filmcraft` / macOS 11.0. The GUI was never
  launched.
- Round is a tree diff (the checkout squashes the release): `git diff --shortstat v0.18.0..HEAD` =
  **433 files changed, 17 709 insertions, 23 234 deletions** — the deletions are mostly the six codec
  crates that moved to craft-libs.
- Counts are code reads at this tag: `Format::ALL` (22); `builtin_presets` `p(` calls (45);
  `grep -c '#\[tool('` in `crates/automation/src/server.rs` (17) plus the two resource URIs; control
  dispatch arms in `crates/ui-egui/src/control.rs` (24 method names); CLI `HELP` + dispatch (13
  words); `WORKSPACES: [&str; 10]` and `PanelKind::ALL: [PanelKind; 28]` in `crates/ui-egui/src/dock.rs`;
  `ls crates/ui-egui/src/i18n/*.tsv` (16) + English; `assert_eq!(SCHEMA_VERSION, 17)`;
  captions `Format::ALL: [Format; 7]`; `BLEND_MODES` (27); `LogCurve::ALL: [LogCurve; 10]`;
  `tr(` in `crates/project/src/vtransition.rs` (112); `BUILTIN_PRESETS: [&str; 4]`.
- Command-id delta by the same extraction at both tags: first string literal of every
  `cmd!`/`query!`/`spec(`/`query(` invocation plus every `CommandSpec { id: "…" }` literal under
  `crates/engine/src` (tests excluded). Set diff v0.18.0 -> v0.20.1: added `lumetri.exportCube`,
  removed nothing. UI-only ids (`uic!`) stayed at 223, no addition. *(Superseded: this extraction
  undercounted; see the 2026-12-03 section.)*
- Effect catalogue: the `CATALOGUE` table in `crates/project/src/effect/vfx.rs` sums to **16 folders /
  93 video effects** at both tags and `PREMIERE_AUDIO_EFFECTS: [&str; 53]` covers the audio set. The
  definition id set over `crates/project/src/effect.rs`, `crates/project/src/effect/vfx.rs`,
  `crates/project/src/effect/audio.rs`, `crates/project/src/vtransition.rs`
  and `crates/project/src/graphic.rs` is identical at both tags
  (170 `video(`/`audio(` ids, 0 added, 0 removed); `vfx.rs` changed one Timecode parameter and one
  test label, `effect.rs` only the label/alias/interchange-name work.
- Every repo path cited in `SKILL.md`, `evidence.md` and `references/` was re-resolved against this
  checkout.

## Unchanged

- Import tables (extensions, container openers, decoded video/audio), the interchange matrix, the
  project format and migration chain, proxies / ingest / Project Manager, and the automation
  transports (CLI, control channel with its mandatory 64-hex token, MCP on stdio) — path-verified and
  carried.
- Limitations: no `.prproj`, no plug-in hosting, AV1 has no encoder, HEVC is hardware-only, camera raw
  is DNG only, no captions in the video stream, one project at a time, speech-to-text and Kokoro TTS
  off in official builds. *(The Kokoro statement was wrong; see the 2026-12-03 section.)*
- The `.prfpset` effect-preset import and the preset scan folder (`crates/engine/src/prfpset.rs`,
  `presets.rs`) — untouched this round.

## Known gap in this round

- No runtime enumeration: the macOS bundle ships only the GUI binary, so `filmcraft-cli commands`,
  `describe` and MCP `command_list` were not run. The registry total is a static extraction, and the
  catalogue totals above are dated bottles, not fresh enumerations.
- The GUI was not launched: panel behaviour, the new Feet + Frames ruler and the Effect Controls
  fixes are read from code and tests, not observed.
- Deep feature prose (trimming, multicam, Essential Sound, GPU/CPU rendering, export ranges) was
  path-checked and carried, not re-derived statement by statement.
- craft-libs was consulted only for the `craft-web-api` page surface and the pin; the moved codec
  behaviour is not auditable in this repository.

## v1.5.1 documentation patch (2026-11-13)

- `references/formats.md` (formats, codecs and interop) had been present and rewritten this round
  but was never linked from `SKILL.md`; the CLI-shape section now points at it alongside
  `references/cli-and-protocol.md`. No claim or count changed in this patch.
