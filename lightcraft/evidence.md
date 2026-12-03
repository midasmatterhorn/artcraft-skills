# LightCraft — evidence ledger (tag v0.22.0)

Audit basis: this checkout is tag **`v0.22.0`**, commit **`84fad67b66816941bd8b35adf86f60ec5155413c`**, released **2026-11-28**; inspection date **2026-12-03**. The previous skill described **v0.21.1** (`361e3bc0c838ffe5e5cea515b1fe5b71951989c6`). The installed bundle matches the tag (`CFBundleShortVersionString`/`CFBundleVersion` 0.22.0, binary prints `lightcraft 0.22.0`); bundle id `ai.storyteller.lightcraft`; the GUI was never launched. No `references/` directory.

v0.21.1 -> v0.22.0 delta: **779 files changed, +75,563/−57,314**. Engine registry **368 -> 383** non-test `cmd!` specs (**+15, zero removed**): nine `aiDefringe.*`, `photo.moveToBurst`, `print.template.folder.create|rename|delete`, `print.template.move`, `segment.settings`. `UI_COMMANDS` **195 -> 199** (`+panel.bursts`, `+view.allPanels`, `+view.colorMixer`, `+view.reduceMotion`); language commands 18 unchanged. New AI Defringe (user-installed ONNX model, cached `.lcadf`), burst stacking and hand-arranged bursts, Color Mixer HSL layout, print template folders, export subfolder `{album}`/`{date}`/`{hour}`, native AVIF decoding, process V10/V13/V14, catalog format 14 with kept upgrade copies and folder-identity writes. All craft-libs deps moved to one rev; the in-repo HEIF crate was removed (now `craft-heif`).

## CLI availability (measured 2026-12-03 from the round context; bundle re-checked read-only)

The ArtCraft Launcher installs `LightCraft.app` only; `lightcraft-cli` is a separate release asset, so a
launcher-only install has no `lightcraft-cli` on `PATH`.

| Fact | Measured value |
|---|---|
| Release asset | `lightcraft-cli-0.22.0-macos-universal.zip` |
| Size | **131,905,735 bytes (125.8 MB)** |
| `SHA256SUMS.txt` entry | `ebe8f7f8f8e552d95cb46a5c698c4841e6028430882b5c30f2efed01ea4d6fb0  lightcraft-cli-0.22.0-macos-universal.zip` |
| Release URL | `https://github.com/storytold/lightcraft/releases/download/v0.22.0/lightcraft-cli-0.22.0-macos-universal.zip` |
| Bundle contents | `/Applications/LightCraft.app/Contents/MacOS` holds only `LightCraft`; `find … -name 'lightcraft-cli'` finds nothing |
| On `PATH` | not installed in this environment |
| Installed bundle | `Info.plist` 0.22.0; `LightCraft --version` → `lightcraft 0.22.0`; no `CFBundleDocumentTypes`; 19 `craft_heif` symbols and `craft_image_codecs::decode_avif_with_depth` via `nm -gU` |

The checksum and size come from the orchestrator's release probe recorded in the round context; the bundle
facts were re-measured read-only this pass (`defaults read`, `ls`, `find`, `--version`, `nm`).

## 1. Capability claims -> evidence -> tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | Library folder: `catalog.snap` + `catalog.log` (CRC-32 JSON lines, torn-append repair); catalog format **14** | `crates/engine/src/library.rs:1-22`; `crates/catalog/src/journal.rs:112-151`; `docs/catalog-persistence.md` | implemented |
| 2 | An upgrade keeps the replaced files byte for byte (`catalog.snap.v<format>-<seq>`, `catalog.log.v<format>-<seq>`), so an older build can be restored | `crates/catalog/src/journal.rs:82-100`; `crates/catalog/src/tests_format_version.rs` | implemented |
| 3 | Writes are pinned to the opened folder (device + inode, or this session's lock note); a swapped folder gets no catalog/settings/thumbnail writes | `crates/catalog/src/opened_folder.rs`; `crates/catalog/src/store.rs`; `docs/parity-checklist.md` row `LRC-LIB-CATALOG-LOCK` | implemented |
| 4 | Single writer via `catalog.lock`, owner note released by the OS on crash | `crates/catalog/src/lock.rs`; parity row `LRC-LIB-CATALOG-LOCK` | implemented |
| 5 | 39 importable extensions; support decided by extension, then decoder | `crates/engine/src/import/files.rs` `EXTENSIONS` (39 quoted entries) | implemented |
| 6 | `library.import` reports `skipped: {unreadable, unsupported}`; a Move removes originals only after the catalog log is on disk | `crates/engine/src/cmd/library/specs.rs:1519`; `crates/engine/src/import/` | implemented |
| 7 | Raw coverage per model: **557 verified / 665 unverified / 187 preview-only / 37 unsupported** of 1,446; use-weighted ~94% / ~86% on a verified body | `docs/raw/coverage.tsv` (column 5); `docs/raw-parity.md:23-24,301` | implemented metric |
| 8 | HEIC/HEIF decodes behind the `heif` feature, on in official packaging; shared `craft-heif` | `packaging/macos/package.sh:65`; `crates/codecs/Cargo.toml:43-44`; `nm -gU` on installed 0.22.0 (19 `craft_heif` symbols) | implemented (feature-gated) |
| 9 | **AVIF decodes in native builds** (8/16-bit, alpha, CICP/ICC) via `craft-image-codecs`; wasm still cannot | `crates/codecs/Cargo.toml:37,46`; `crates/codecs/src/avif_decode.rs`; `crates/engine/src/files/probe.rs:211`; `crates/engine/src/import/files.rs` `accept_list` | implemented (native only) |
| 10 | Lightroom `.lrcat` import (read-only SQLite incl. WAL) plus backup `.zip`; one-way/approximate; open-vs-new destination | `crates/engine/src/lightroom_backup.rs`; `crates/engine/src/lightroom_folder.rs`; `crates/engine/src/cmd/library/specs.rs`; `docs/lightroom-catalog-import.md` | implemented |
| 11 | **126 named develop controls + 10 indexed** (8 Point Color + 2 Red Eye); 17 sections; `+optics.aiDefringe` since v0.21.1 | `crates/develop/src/controls.rs` (`controls!`, `INDEXED`, `enum Section`) | implemented |
| 12 | **AI Defringe**: per-photo switch + Amount, user-installed ONNX (`lightcraftDefringe1`), correction cached as `<library>/ai-defringe/<hash>.lcadf`; 9 `aiDefringe.*` commands | `crates/engine/src/aidefringe.rs`; `crates/engine/src/cmd/aidefringe.rs`; `crates/denoise/src/defringe.rs`; `docs/ai-defringe.md` | implemented (no model ships, CPU only) |
| 13 | Process versions **V1–V8, V10, V13, V14** (V14 latest; 9/11/12 name no process); V13 tone calibration, V14 pinned Heal | `crates/develop/src/settings.rs:81-119`; `docs/process-versions.md` | implemented |
| 14 | Bursts: Assisted Culling groups and stacks each burst (best on top); `photo.moveToBurst` arranges by hand; Bursts panel | `crates/engine/src/cmd/cull.rs:183-235,372-381`; `crates/ui-egui/src/panels/bursts.rs`; `crates/engine/src/tests/bursts.rs` | implemented |
| 15 | Color Mixer HSL layout and Reduce Motion / Hide All Panels / Bursts UI commands | `crates/ui-egui/src/menus/ui_commands.rs:78,88,161,165`; `crates/ui-egui/src/shortcuts.rs:225-226` | implemented |
| 16 | 10 export formats; validated options; export subfolder `{album}`/`{date}`/`{hour}` in local time | `crates/engine/src/export/options.rs:5-24`; `crates/engine/src/export/place.rs:128-160` | implemented |
| 17 | Print Template Browser folders and template move; `.lcprint` templates; PDF serialized by `craft-pdf` | `crates/engine/src/cmd/print.rs:12,278-396`; `crates/engine/src/print/template.rs:34` | implemented |
| 18 | **383 engine command specs**; 40 `specs()` extend calls; **199 UI + 18 language = 217 UI entries; 600 live** | non-test `cmd!` ids in `crates/engine/src/cmd/**/*.rs`; `crates/engine/src/cmd.rs`; `crates/ui-egui/src/menus/ui_commands.rs`; `crates/ui-egui/src/control.rs` `all_commands` | implemented |
| 19 | MCP: 17 headless / 28 connected helpers, 7 resources, one `cmd_*` tool per command (**400/628** `tools/list`), protocol `2025-06-18` | `crates/mcp/src/tools.rs:79-339`; `crates/mcp/src/server.rs:15-40` | implemented |
| 20 | Control channel: loopback, **no authentication**, 16 connections, 4 MiB lines, **29 method names** | `apps/lightcraft/src/control_server.rs`; `crates/ui-egui/src/control.rs`; `docs/control-protocol.md:51` | implemented |
| 21 | **11 CLI subcommands**; the CLI refuses the desktop `--launch-profile`/`--profile-root` with exit 2 | `apps/lightcraft-cli/src/main.rs` (USAGE, dispatch, `launch_profile_refusal`) | implemented |
| 22 | Desktop launcher flags `--launch-profile nightly-v1 --profile-root DIR --`; `--control` is Stable-only | `apps/lightcraft/src/launch_profile.rs`; `apps/lightcraft/src/main.rs:370-420` | implemented |
| 23 | Web automation `lightcraft.command(id, params)`, `?host=parent` and `data-host="page"` | `apps/lightcraft-web/index.html:39-40`; `apps/lightcraft-web/src/automation.rs`; `docs/web.md:169-191` | implemented |
| 24 | No document format (no `CFBundleDocumentTypes`); no desktop in-app backup | installed bundle `Info.plist`; `crates/ui-egui/src/menus.rs:76` | implemented (absence verified) |
| 25 | AI masks classical except Object/Describe (optional SAM 3, not bundled, empty default mirrors); SAM 3 can use the GPU | `crates/segment/src/fetch.rs:46`; `crates/engine/src/cmd/masks.rs:589-619`; `docs/ai-masks.md` | partial (by design) |
| 26 | Face recognition averages the face and its mirror; GPU path only after a ≤1e-3 CPU check and when faster | `crates/engine/src/cmd/face_recognize.rs`; `crates/gpu/src/faces.rs`; `docs/faces.md:156-165,253` | implemented |

## 2. Headline counts: v0.21.1 -> v0.22.0

| Surface | v0.21.1 (measured) | v0.22.0 (measured) | Change |
|---|---:|---:|---|
| Engine command specs | 368 | **383** | +15 (`aiDefringe.*` x9, `photo.moveToBurst`, `print.template.folder.*` x3, `print.template.move`, `segment.settings`) |
| `specs()` extend calls | 39 | **40** | +`aidefringe` |
| UI commands | 195 | **199** | `+panel.bursts`, `+view.allPanels`, `+view.colorMixer`, `+view.reduceMotion` |
| Language commands | 18 | **18** | unchanged |
| Total live commands | 581 | **600** | 383 + 199 + 18 |
| MCP helpers | 17 / 28 | **17 / 28** | unchanged |
| MCP resources | 7 | **7** | unchanged |
| `tools/list` | 385 / 609 | **400 / 628** | 17+383 / 28+600 |
| Control methods | 29 names | **29 names** | unchanged |
| CLI subcommands | 11 | **11** | unchanged |
| Import extensions | 39 | **39** | unchanged |
| Export formats | 10 | **10** | unchanged |
| Develop controls | 125 + 10 | **126 + 10** | `+optics.aiDefringe` |
| Develop sections | 17 | **17** | unchanged |
| Built-in presets | 41 | **41** | unchanged |
| Develop profiles | 22 | **22** | unchanged |
| Bundled camera profiles | 10 | **10** | unchanged |
| Spectral matrices | 52 | **52** | unchanged |
| Interface languages | 18 | **18** | unchanged |
| Process versions | V1–V8 | **V1–V8, V10, V13, V14** (11 implemented) | +V10, +V13, +V14; 9/11/12 unnamed |
| Catalog format | 13 | **14** | kept upgrade copies |
| Raw coverage tiers | 557/665/187/37 | **557/665/187/37** of 1,446 | unchanged |
| Parity summary | 83.2% of 546 | **83.0% of 547** (P0 97.3/203, P1 93.9/163, P2 56.9/180) | generated block |

## 3. Exact count recipes (read-only)

```sh
git rev-parse HEAD                          # 84fad67b66816941bd8b35adf86f60ec5155413c
git diff --stat v0.21.1..HEAD               # 779 files, +75,563/−57,314

# Engine ids (non-test): cut each file at the first #[cfg(test)], extract cmd! ids, sort -u
for f in $(find crates/engine/src/cmd -name '*.rs'); do
  perl -0777 -ne 'my $i=index($_,"#[cfg(test)]"); $_=substr($_,0,$i) if $i>=0;
    while(/cmd!\(\s*(?:query\s*)?"([^"]+)"/g){print "$1\n"}' "$f"
done | sort -u | wc -l                     # 383
grep -c 'v.extend(' crates/engine/src/cmd.rs            # 40

awk '/const UI_COMMANDS/,/^\];/' crates/ui-egui/src/menus/ui_commands.rs | grep -cE '^\s+\("'      # 199
awk '/const LANGUAGE_COMMANDS/,/^];/' crates/ui-egui/src/menus/ui_commands.rs | grep -cE '^\s+\("'  # 18

grep -oE '"[a-z][a-zA-Z0-9]*\.[a-zA-Z0-9.]+" => ' crates/develop/src/controls.rs | wc -l             # 126
awk '/pub static INDEXED/,/^\];/' crates/develop/src/controls.rs | grep -c 'ControlSpec {'           # 10
awk '/pub enum Section/,/^}/' crates/develop/src/controls.rs | grep -cE '^\s+[A-Z]'                 # 17

awk '/pub const EXTENSIONS/,/^\];/' crates/engine/src/import/files.rs | grep -oE '"[a-z0-9]+"' | wc -l  # 39
awk '/pub enum ExportFormat/,/^}/' crates/engine/src/export/options.rs | grep -cE '^\s+[A-Z]'         # 10
grep -cE '^\s+p\(' crates/engine/src/presets.rs                                                        # 41
awk '/pub const PROFILES/,/^\];/' crates/engine/src/presets.rs | grep -c 'ProfileInfo {'               # 22
awk '/pub const BUNDLED/,/^\];/' crates/engine/src/camera_profiles.rs | grep -cE '^\s+\("'             # 10
grep -cE '^\s+Camera \{' crates/raw/src/spectral_table.rs                                              # 52

awk -F'\t' 'NR>2 {v[$5]++} END {for (k in v) print k, v[k]}' docs/raw/coverage.tsv                      # 557/665/187/37
grep -n 'Weighted completion' docs/parity-checklist.md                                                 # 83.0% of 547

grep -c 'lightcraft://' crates/mcp/src/server.rs                                                       # 7 URIs
grep -n 'PROTOCOL_VERSION' crates/mcp/src/server.rs                                                    # 2025-06-18
sed -n '190,215p' apps/lightcraft-cli/src/main.rs | grep -cE 'Some\(")                                 # 11 + version/help
```

MCP helper counts were read structurally: `helper_tools` has 17 `tool(` calls before `if has_ui` and 11
inside it (`crates/mcp/src/tools.rs:79-339`). `tools/list` totals are derived (helpers + one
`cmd_*` per reported command), not captured from a running server.

## 4. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `ROADMAP.md:15` 81.6% of 532 | generated `docs/parity-checklist.md:63`: 83.0% of 547 |
| `docs/target-app-parity.md:15` 83.2% of 543 | generated checklist: 547 in-scope rows |
| `crates/codecs/Cargo.toml:43` "releases don't ship heif yet" | `packaging/macos/package.sh:65` builds both binaries with `--features …/heif`; the installed binary has 19 `craft_heif` symbols |
| `docs/file-format-parity.md:23` AVIF "recognised, not decoded" | `crates/codecs/Cargo.toml` defaults include `avif`; `crates/codecs/src/avif_decode.rs` decodes it natively (not wasm) |
| `docs/raw-parity.md:25` "9 bundled profiles" | same doc line 213 and `crates/engine/src/camera_profiles.rs:29` `BUNDLED` have 10 |
| `docs/gaps.md` #21 says Vietnamese is absent | `crates/ui-egui/src/menus/ui_commands.rs` ships `app.language.vietnamese` |
| `docs/sony-lens-corrections.md:16-17` cites a decoder file under `crates/raw` that no longer exists there | the decoder moved into the pinned `craft-raw`, and `crates/raw/src/lib.rs` re-exports `craft_raw::lens_metadata` |
| `docs/whats-new.md` 0.22.0 heading also carries older entries (V6/V7, web embedding) | release note formatting, not a capability change at this tag |

## 5. Uncertain / not verified

- GUI behaviour was not launched; the command registry, control protocol, parity checklist and packaging are the evidence.
- AI Defringe, process V14, the raw highlight-edge rework and the burst UI were read from code and docs, not rendered or clicked. AI Defringe is CPU-only and needs a user ONNX model.
- AVIF import is inferred from the default `avif` feature and the installed binary's `decode_avif_with_depth` symbol; no AVIF file was imported this pass.
- MCP totals are derived statically from `helper_tools` and the measured command counts, not captured from a running `tools/list`.
- Whether a specific raw variant decodes can only be settled file-by-file; `docs/raw/coverage.tsv` is evidence, not a guarantee.

## Round 2026-12-03 (refresh)

- Pinned to `v0.22.0` = `84fad67b66816941bd8b35adf86f60ec5155413c` (installed `lightcraft 0.22.0`).
- Re-measured every headline count at the new tag with the recipes above; engine +15, UI +4, total 581 -> 600; no ids were removed.
- Added AI Defringe, burst stacking/manual bursts, Color Mixer HSL, print template folders, export subfolder tokens, native AVIF decode, process V10/V13/V14 and catalog v14 to the skill.
- Re-resolved every cited path against HEAD (666 backtick tokens in `SKILL.md`); all repo-relative paths exist.
