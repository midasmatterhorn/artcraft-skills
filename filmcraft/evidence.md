# FilmCraft — evidence ledger (tag v0.21.1)

**AGENTS-IMPACT: NONE.** No control flag, auth mechanism, token handling, protocol method, CLI option,
MCP tool or transport changed between v0.21.0 and v0.21.1. The only externally visible additions are an
optional `.fcproj` field (`project.saved_media_paths`) and a Settings preference (`media.findMedia`);
control authentication is still the mandatory 64-hex `FILMCRAFT_CONTROL_TOKEN` compared in constant time
by `craft-control-protocol`, with the same 24 methods. Nothing in `AGENTS.md`'s control/auth claims
needs a wording change for this app.

Audit basis: this checkout is tag **`v0.21.1`**, commit **`b2853f13f27f3bafdaf96666f9c5f121bf98f7df`**
("Merge pull request #5604 from storytold/hotfix/v0.21.1"), published 2026-12-07T05:12:12Z. The previous
skill was pinned at v0.21.0 = `1d72183dba1a424c16404741982472f98e294253`; the edition before that was
v0.20.1 = `cedf0c9bd060eb06a977d532402be2097c9ebe42`. Inspection date **2026-12-10**. The installed
bundle reports `filmcraft 0.21.1` from `--version`, and `Info.plist` has CFBundleShortVersionString
`0.21.1`, CFBundleIdentifier `ai.storyteller.filmcraft`, minimum macOS 11.0. The app GUI was never
launched: only `--version`, `--help`, plist reads and the separately downloaded CLI were used.

## 1. Round shape (measured, not from release notes)

| Measurement | Value |
|---|---|
| `git rev-list --count v0.21.0..HEAD` | **1** (squashed hotfix commit) |
| `git diff --shortstat v0.21.0..HEAD` | **11 files changed, 344 insertions(+), 65 deletions(-)** |
| Files changed | `Cargo.toml`, `Cargo.lock`, `crates/engine/src/{autosave,commands,doc_path,file_tests,interchange,project_tools,settings/schema}.rs`, `crates/project/src/lib.rs`, `docs/project-files.md` |
| Files **not** touched | `apps/filmcraft/src/control_server.rs`, `crates/ui-egui/src/control.rs`, `crates/automation/src/{server,bridge}.rs`, `apps/filmcraft-cli/src/main.rs`, `apps/filmcraft/src/args.rs`, `crates/export/src/format.rs`, `crates/format/src/lib.rs` (envelope), all command modules except `commands.rs`'s `install_project` call |

The whole diff is the #5568 fix: the `doc_path` saved-location fallback, the `FindMedia` preference, the
`saved_media_paths` project field, their tests, and the project-format doc. `Cargo.toml`/`Cargo.lock`
change only the workspace version `0.21.0 → 0.21.1`; the craft-libs pins are untouched.

## 2. Counts — old vs new, with the method used

All counts were measured at **both** tags — from the checkout for source-defined sets, from the release
CLI for the runtime registry; "old" is v0.21.0, "new" is v0.21.1. The v0.21.0 side was measured from a
temporary worktree of the same shallow clone (removed after measuring); both tags are present in it.

| Surface | v0.21.0 | v0.21.1 | Method (re-runnable) |
|---|---:|---:|---|
| **Command ids — runtime** | 748 | **748** | `filmcraft-cli commands --json` from the release CLI at each tag (0.21.1 and 0.21.0 assets); unique `id` values. **Set diff: added `[]`, removed `[]`.** |
| Command ids — static source scan | 573 | **573** | First string literal of every `cmd!(`, `query!(`, local `spec("…")` and `CommandSpec { id: "…" }` under `crates/engine/src`, excluding `*_tests.rs`, `tests.rs`, `/tests/` and `#[cfg(test)] mod` blocks; set union. Per pattern: 176 `cmd!` + 17 `query!` + 344 `spec` + 36 `CommandSpec` = union 573. **Set diff: added `[]`, removed `[]`.** It misses 176 runtime ids declared through per-module helper functions (named `query`, `q`, `cmd`, …) and id macros (`label_cmd!`, `align_cmd!`, `camera_keys!`), while including one id the layout removes (`sequence.applyDefaultTransitionsToSelection`): 573 + 176 − 1 = 748. This is the v0.21.0 edition's number, corrected here. |
| UI-only ids (`uic!`) | 236 | **236** | `uic!("…")` literals under `crates/ui-egui/src`, tests excluded, set-diffed. **Identical set.** Not exposed by the CLI/`command_list`. |
| CLI subcommand words | 13 | **13** | `HELP` block + dispatch words in `apps/filmcraft-cli/src/main.rs`: exec, run, commands, describe, inspect, import, export, render, probe, bench-decode, mcp, version, help |
| MCP tools / resources | 17 / 2 | **17 / 2** | `grep -c '#\[tool('` in `crates/automation/src/server.rs`; `filmcraft://document`, `filmcraft://commands` |
| Control methods | 24 | **24** | Top-level `"method"` arms in the dispatch match of `crates/ui-egui/src/control.rs`, vertical-bar alternatives expanded (script reports 24; a naive scan also picks nested `play`/`stop`/`import`/`export` values, which are not methods) |
| Panels / workspaces | 29 / 11 | **29 / 11** | `PanelKind::ALL: [PanelKind; 29]` and `WORKSPACES: [&str; 11]` in `crates/ui-egui/src/dock.rs` |
| Export formats | 22 | **22** | `Format::ALL: [Format; 22]` in `crates/export/src/format.rs` |
| Built-in export presets | 45 | **45** | `grep -c '^\s*p('` in `crates/export/src/presets.rs` |
| Project schema | 19 | **19** | `assert_eq!(SCHEMA_VERSION, 19)` in `crates/format/src/lib.rs`; `craft-fcproj-format` upstream |
| Project read cap | 256 MiB | **256 MiB** | `MAX_PROJECT_BYTES = 256 << 20` in `crates/format/src/lib.rs` |
| Caption formats | 7 | **7** | `crates/captions/README.md` (craft-captions): SRT, WebVTT, SCC, MCC, EBU STL, TTML, DFXP |
| Video effects / folders | 93 / 16 | **93 / 16** | Test asserts `n == 93` and `CATALOGUE.len() == 16` in `crates/project/src/effect/vfx.rs` |
| Audio effects | 53 | **53** | `PREMIERE_AUDIO_EFFECTS: [&str; 53]` in `crates/project/src/effect/audio.rs` |
| Blend modes | 27 | **27** | Entries of `BLEND_MODES` in `crates/project/src/effect.rs` (README still says 26) |
| Log curves | 10 | **10** | `LogCurve::ALL: [LogCurve; 10]` in `crates/color/src/log.rs` |
| Transitions | 112 | **112** | `grep -c '^\s*tr('` in `crates/project/src/vtransition.rs` = 84 current + 21 Legacy + 7 Obsolete |
| Shortcut presets | 4 | **4** | `BUILTIN_PRESETS: [&str; 4]` in `crates/engine/src/shortcuts.rs` |
| UI languages | 17 | **17** | 16 catalogues in `crates/ui-egui/src/i18n/*.tsv` + English |
| Craft-libs pins | `a4db7995…`, `33fb95c7…` | **same** | `rev = "…"` in `Cargo.toml` (the patch changes only the workspace version) |

**Zero-engine-change proof.** The v0.21.1 diff's only `crates/engine/src/commands.rs` hunk replaces
`crate::doc_path::absolutize(&mut proj, path.as_deref())` with
`crate::doc_path::absolutize(&mut proj, path.as_deref(), crate::doc_path::FindMedia::of(s))` — a call-site
argument, not a registry entry; `commands.rs` gains no `cmd!`/`query!`/`spec!` and no `CommandSpec`
literal. **Runtime proof:** the v0.21.0 and v0.21.1 release CLIs both report **748** unique command ids
and the id sets are equal (`added: []`, `removed: []`). The static source scan is also equal at both tags
(573, `added: []`, `removed: []`), as is the 236-id `uic!` set.

## 3. Live probes (installed app, authoritative over Info.plist)

| Probe | Reading |
|---|---|
| START — bundle binary `--version` (before the audit) | `filmcraft 0.21.1` |
| END — bundle binary `--version`, 2026-12-10T18:31:37+0300 | `filmcraft 0.21.1` |
| `Info.plist` version / bundle id / minimum OS | `0.21.1` / `ai.storyteller.filmcraft` / `11.0` |
| `Contents/MacOS` | only `FilmCraft` (no `filmcraft-cli` in the bundle) |
| Downloaded `filmcraft-cli-0.21.1-macos-universal.zip` — `--version` | `filmcraft-cli 0.21.1` (SHA-256 matches) |
| Downloaded `filmcraft-cli-0.21.0-macos-universal.zip` — `--version` | `filmcraft-cli 0.21.0` (for the runtime set diff) |
| `filmcraft-cli commands --json` | **748** unique ids at both 0.21.1 and 0.21.0; added `[]`, removed `[]` |
| MCP `initialize` → `tools/list` → `resources/list` (0.21.1, `--demo`) | **17 tools**, **2 resources** (`filmcraft://document`, `filmcraft://commands`) |
| `filmcraft-cli export --list-presets` (0.21.1) | **45** presets |

No mid-round launcher update occurred for FilmCraft: both bundle readings are 0.21.1, matching the tag.
The CLI is not installed on `PATH` and none ships in the bundle, so it was downloaded from the v0.21.1
(and v0.21.0) release into the round's scratch directory and executed there; nothing was installed into
`~/.local/bin` or the app bundle. This gave a genuine runtime cross-check (748 ids, 17 tools, 45 presets)
instead of the static-only measurement of the previous edition.

## 4. Release notes — v0.21.0 → v0.21.1 (intent; verified against code)

GitHub release `v0.21.1`, published **2026-12-07T05:12:12Z**, body: "A patch release on top of v0.21.0
with one fix."

- **Fixed: media goes offline when a project file is copied away from it (#5568).** Since v0.21.0 a
  project copied to another folder without its media (a template duplicated per video) opened with every
  clip offline. Projects now also save where each media and proxy file was and fall back to that location
  when the project-relative path finds nothing. **Settings ▸ Media ▸ Find media** chooses which location
  is tried first (relative by default). PR #5570.
- Compatibility claim: "Projects saved with v0.21.1 still open in v0.21.0; older builds ignore the saved
  locations." **Verified statically**: schema stays 19 (`crates/format/src/lib.rs`), the new
  `Project::saved_media_paths` field is `#[serde(default, skip_serializing_if = "BTreeMap::is_empty")]`
  (`crates/project/src/lib.rs`), and `docs/project-files.md` states no schema step is needed.

## 5. Capability claims → evidence → tier

| # | Claim (v0.21.1) | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | **New:** a project file records the absolute location of every media/proxy path it stores relative, and opening falls back to it (#5568) | `crates/project/src/lib.rs` (`Project::saved_media_paths`, `SavedMediaPaths`); `crates/engine/src/doc_path.rs` (`project_for_document`, `store_with_absolute`, `absolutize`, `open_path`); tests in `crates/engine/src/file_tests.rs` | implemented |
| 2 | **New:** Settings ▸ Media ▸ Find media chooses `relativeFirst` (default) or `savedLocationFirst`; `media.findMedia` is the preference key | `crates/engine/src/settings/schema.rs` (`FIND_MEDIA`, `f("media.findMedia", …, Kind::Choice(FIND_MEDIA), true)`); `crates/engine/src/autosave.rs` (`MediaPrefs.find_media`); `crates/engine/src/doc_path.rs` (`FindMedia::from_pref`) | implemented |
| 3 | Saved-location fallback works for both media and proxies, and only a regular file counts | `crates/engine/src/doc_path.rs` (`absolutize` loops `m.media` and `m.proxy`; `exists = Path::new(file).is_file()`); `store_with_absolute` returns `(stored, Some(absolute))` only for relative paths | implemented (tests exercise media + proxy) |
| 4 | The new field is optional and needs no schema step; older builds ignore it | `crates/project/src/lib.rs` (`#[serde(default, skip_serializing_if = "BTreeMap::is_empty")]`); `crates/format/src/lib.rs` (`assert_eq!(SCHEMA_VERSION, 19)`); `docs/project-files.md` "Relative and saved locations" | implemented |
| 5 | Offline media never blocks opening; relink checks Script marks | `crates/engine/src/relink.rs` (`confirmScriptSameFootage`); `media.findMissing`/`relink`/`autoRelink`/`search`/`status` in the registry | implemented |
| 6 | Lined Script: Script project item (schema 19), Script panel + workspace, 29 `script.*` commands | `crates/project/src/script.rs`; `crates/engine/src/script_commands.rs`; `crates/ui-egui/src/panels/script.rs`; `PanelKind::Script` in `crates/ui-egui/src/dock.rs` | implemented (partial; pending list in `docs/script-window-settings.md`) |
| 7 | Slip Monitor + read-only `timeline.slipPreview` four-up query | `crates/engine/src/slip.rs`; `crates/ui-egui/src/panels/slip_monitor.rs`; query in `crates/engine/src/commands.rs` | implemented |
| 8 | **748** command ids (runtime), identical at v0.21.0 and v0.21.1; 573 by a static source scan, which misses macro/helper-declared ids; 236 UI-only ids | `filmcraft-cli commands --json` at both tags; `crates/engine/src/commands.rs` + 30 modules with `fn commands()` (`sequence_tools` splices separately); `uic!` in `crates/ui-egui/src/{menus,panels/keyboard}.rs`; §2 methods | implemented (runtime + static) |
| 9 | Control channel: 24 methods, mandatory 64-hex token, 4 MiB lines, 16 connections, 120 s timeout, 60 s UI wait; `ui.inspect` reports `control {port, listening, error}` | `apps/filmcraft/src/control_server.rs` (`craft_control_protocol`); `crates/ui-egui/src/control.rs`; `crates/automation/src/bridge.rs` (`wrong_server`) | implemented (unchanged this round) |
| 10 | MCP: 17 tools + 2 resources, headless or `--bridge`; craft-jsonrpc bounded 2 GiB lines | `crates/automation/src/server.rs`; `crates/automation/src/bridge.rs`; `Cargo.toml` | implemented (unchanged) |
| 11 | CLI: 13 subcommand words, refuses Launcher `--launch-profile`/`--profile-root` (exit 2), prints export warnings | `apps/filmcraft-cli/src/main.rs` (`HELP`, `desktop_launch_profile_argument`, `export_warnings`) | implemented (unchanged) |
| 12 | Export reports `encoder` + `warnings`; 22 formats; 45 presets; AV1 never available, HEVC hardware-only | `crates/export/src/{lib,job,format,presets}.rs`; `apps/filmcraft-cli/src/main.rs` | implemented |
| 13 | Codecs/containers/stills/time/interchange come from craft-libs at pins `a4db7995…` + `33fb95c7…` | `Cargo.toml`; `crates/codecs/src/lib.rs` (`BUILTIN_FACTORIES`); `crates/format/src/lib.rs` (`pub use craft_fcproj_format::…`) | implemented (upstream not auditable here) |
| 14 | Official packages include Kokoro `neural-voices`; Whisper STT is not enabled | `packaging/macos/package.sh` (`--features filmcraft/neural-voices`); `crates/engine/src/narration.rs`; `crates/engine/src/transcript.rs` | implemented (unchanged) |
| 15 | 11 workspaces / 29 panels; `Alt+Shift+1..8` map Editing…Review; Script/Vertical/All Panels have no chord | `crates/ui-egui/src/dock.rs`; `crates/ui-egui/src/menus.rs`; `crates/ui-egui/src/panels/keyboard.rs` | implemented |
| 16 | 17 languages, 27 blend modes, 10 log curves, 112 transitions, 93/16 video effects, 53 audio effects, 7 caption formats, 4 shortcut presets | see §2 methods | implemented |
| 17 | Carried limitations: no `.prproj`, no plug-ins, no AV1 encoder, HEVC hardware-only, DNG-only raw, no embedded caption codecs, one project at a time, only the "Media File" export destination, external video output is a dead preference, AI features minimal | `crates/export/src/format.rs`; `docs/gaps.md`; `crates/ui-egui/src/panels/export_mode/queue.rs`; `crates/engine/src/settings/schema.rs`; `crates/project/src/gtemplate.rs` | not implemented (verified absent) |

## 6. Carried forward vs re-derived

- Re-derived at v0.21.1: every count in §2, the #5568 project-field/preference behaviour (read from the
  diff, code and tests), the schema and read cap, and the CLI/control/MCP surface (files in the diff
  prove no change; counts re-run).
- Path-verified and carried: deep feature prose (trimming, multicam, Essential Sound, proxies/ingest/
  Project Manager, GPU/CPU rendering, export ranges, interchange matrix, effect catalogue) was unchanged
  by this patch and re-checked for path existence.
- Corrected this round: the v0.21.0 edition's **573** engine-id figure is a static undercount — the
  shipped CLI reports **748** at both tags. The earlier corrections (the 399 undercount, and Kokoro
  voices being enabled in official packages) still stand; 573 remains a valid source-level diff set but
  is not the registry size.

## 7. Uncertain / not verified

- **Runtime enumeration is CLI-level, not GUI-level.** The 0.21.1 CLI was downloaded and run for
  `--version`, `commands --json`, `export --list-presets` and an MCP `initialize`/`tools/list`/
  `resources/list` handshake; the 0.21.0 CLI was run for the registry diff. Individual `describe`
  output, control-channel interaction with a live window, and user presets were not exercised. GUI
  behaviour remains code/tests-only.
- **GUI behaviour not observed.** The Find media row, the Script panel, Slip Monitor and export preview
  are read from code and tests, not seen. The relocation fix was verified by its unit/integration tests
  (`crates/engine/src/file_tests.rs`, `crates/engine/src/doc_path.rs`) and the diff, not by moving a real
  project on this machine.
- **Cross-version compatibility is static.** "v0.21.1 files open in v0.21.0" follows from the unchanged
  schema and the `serde(default)` field; it was not exercised with a v0.21.0 binary.
- **Moved codec behaviour.** Everything craft-libs owns is auditable only at the pin/feature level.
- **`audioCodec` doc drift (carried).** The parameter string says `auto|aac|pcm|flac` while the enum also
  accepts `mp3`.
- **Saved-path edge cases.** The tests cover a copy beside no media, a folder copied whole, a folder where
  the media file was, and a foreign share; other network/removable-volume cases were not exercised.

## 8. Doc-vs-code drift found at this tag (code wins)

| Doc / statement | Code reality |
|---|---|
| README "26 blend modes" | 27 (`BLEND_MODES`, `crates/project/src/effect.rs`) |
| README "around 30 transitions" | 84 current + 21 Legacy (+7 Obsolete) = 112 `tr(` definitions |
| `docs/roadmap.md` M6 "24 built-in presets" | 45 (`crates/export/src/presets.rs`) |
| `docs/architecture.md` / README layer tables list deleted crates (`dnx`, `h264`, `h264enc`, `hevc`, `vp9`, `av1`, `mpeg2v`, `apv`) | Those crates are gone; the codecs are `craft-video` |
| v0.21.0 docs implying relative paths are the only stored form | v0.21.1 also stores the absolute location beside each relative path (`docs/project-files.md` was updated with the patch) |
| Release body's compatibility sentence | Consistent with code: schema 19 unchanged, field optional and ignored by older builds |

## 9. Verification commands (read-only, re-runnable)

```sh
git -C <clone> rev-parse HEAD                       # b2853f13f27f3bafdaf96666f9c5f121bf98f7df
git -C <clone> describe --tags --exact-match HEAD   # v0.21.1
git -C <clone> diff --shortstat v0.21.0..HEAD       # 11 files, +344/-65
git -C <clone> rev-list --count v0.21.0..HEAD       # 1
git -C <clone> diff --name-status v0.21.0..HEAD     # 11 paths, all #5568
python3 "$ROUND/filmcraft-counts.py" <clone>            # 573 union (176/17/344/36) — static scan
python3 "$ROUND/filmcraft-counts.py" <clone> --diff <v0.21.0 worktree>   # added [], removed []
<cli-0.21.1> commands --json | jq 'length'           # 748 (runtime registry)
<cli-0.21.0> commands --json | jq 'length'           # 748; id sets differ by nothing
<cli-0.21.1> export --list-presets | jq 'length'     # 45
grep -rho 'uic!("[^"]*"' crates/ui-egui/src --include='*.rs' | sort -u | wc -l   # 236
grep -n 'assert_eq!(SCHEMA_VERSION, 19)' crates/format/src/lib.rs
grep -n 'MAX_PROJECT_BYTES' crates/format/src/lib.rs
grep -n 'ALL: \[Format; 22\]' crates/export/src/format.rs
grep -c '^\s*p(' crates/export/src/presets.rs                 # 45
grep -c '#\[tool(' crates/automation/src/server.rs            # 17
grep -n 'WORKSPACES: \[&str; 11\]' crates/ui-egui/src/dock.rs
grep -n 'PanelKind::ALL: \[PanelKind; 29\]' crates/ui-egui/src/dock.rs
grep -c '^\s*tr(' crates/project/src/vtransition.rs            # 112
grep -n 'BUILTIN_PRESETS: \[&str; 4\]' crates/engine/src/shortcuts.rs
grep -oE 'rev = "[0-9a-f]{8}' Cargo.toml | sort -u             # a4db7995, 33fb95c7, …
grep -n 'neural-voices' packaging/macos/package.sh
"<installed app binary>" --version                             # filmcraft 0.21.1
```

## 10. CLI availability (measured 2026-12-10)

- **Release asset:** `filmcraft-cli-0.21.1-macos-universal.zip`, **103 238 382 bytes (98.5 MB)**, on tag
  `v0.21.1`; URL
  `https://github.com/storytold/filmcraft/releases/download/v0.21.1/filmcraft-cli-0.21.1-macos-universal.zip`.
- **`SHA256SUMS.txt` entry:** `97580c16a9ec5f45ca2748fd5d59d689317f947a4776b17a7e236401db877b75  filmcraft-cli-0.21.1-macos-universal.zip`
  (`SHA256SUMS.txt`, 5 076 bytes; the GitHub asset digest matches).
- **Bundle `find`:** the bundle's `Contents/MacOS` holds only `FilmCraft` — a launcher-only install has no CLI.
- **Ran:** bundle `ls`, `Info.plist` reads, and the installed binary's `--version` and `--help`; plus the
  0.21.1 and 0.21.0 CLI zips downloaded from their release tags into the round's scratch directory,
  SHA-256 verified (`97580c16…` / `edabb29c…`), unzipped there and executed **in place** (not installed
  into `~/.local/bin` or the bundle): `--version`, `commands --json`, `export --list-presets`, and an
  MCP stdio handshake. The SKILL's user-facing install recipe was therefore exercised end to end except
  for the final `install -m 0755` step.

## 11. Deliverable notes

- Baseline was the shipped v0.21.0 skill; section order, `references/cli-and-protocol.md`,
  `references/formats.md`, `CHANGES.md` and `agents/openai.yaml` are preserved. `CHANGES.md` gains the
  v0.21.0 → v0.21.1 entry.
- The baseline's `.mimosa/` directory is stale Mimosa hook state (November 2026), not skill content; it is
  carried verbatim only to keep the file set identical to the baseline.
- No machine-local absolute paths are used in any delivered file; `/Applications/FilmCraft.app` is the
  only absolute path, and it is the allowed install location.
