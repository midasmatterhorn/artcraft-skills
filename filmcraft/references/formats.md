# FilmCraft file formats — what the code actually reads and writes

Version: repo tag **v0.21.1**, commit `b2853f13f27f3bafdaf96666f9c5f121bf98f7df` (inspected 2026-12-10).
Carried from v0.20.1 unless marked **New in 0.21.0**. The 0.21.0 wave moves nearly every codec, container,
still decoder and the interchange/time model to craft-libs (`craft-video`, `craft-media`, `craft-audio`,
`craft-timeline`, `craft-psd`, `craft-dpx`, `craft-exr`, `craft-tiff`, `craft-tga`, `craft-hdr`,
`craft-raw`), raises the project schema to 19 and the read cap to 256 MiB, adds Script project items,
fixes uncompressed/PackBits YCbCr TIFF orientation and APV 4:4:4 chroma, and moves the `.fcproj`
envelope to `craft-fcproj-format`. The v0.21.1 patch changes no format: it adds one optional `.fcproj`
field (saved absolute media locations) and a preference that chooses which saved path is tried first.
No import or export table row lost a format. Every list below is read out of the code, not the
marketing docs.

**Shared ownership.** This repository registers the openers and wires the types; the bytes are decoded by
craft-libs at pin **`a4db799563c9ccd7217e1731ec34c58f6ba57248`** — except the `.fcproj` envelope and
migrations, which are `craft-fcproj-format` at **`33fb95c7189686cab2fc0a6dbc1882ce7237e2c2`**
(`Cargo.toml`). `crates/isobmff`, `crates/matroska`, `crates/bitstream` and `crates/cfb` are re-export
shims; `crates/time` re-exports `craft_timeline::time`; `crates/captions` re-exports `craft_captions`.
Box/element-level behaviour beyond that surface is upstream — write "uncertain — see the craft-libs pin"
instead of guessing.

## Import extension lists (authoritative)

`crates/media/src/lib.rs` (unchanged at v0.21.1):

```rust
STILL_EXTENSIONS = ["png","jpg","jpeg","gif","webp","tif","tiff","bmp","tga","dpx","exr","hdr","dng","psd"]
AUDIO_EXTENSIONS = ["wav","wave","bwf","aif","aiff","mp3","mp2","m4a","aac","flac","ogg","opus"]
VIDEO_EXTENSIONS = ["mp4","m4v","mov","mkv","webm","avi","mxf","mts","m2ts","m2t","ts","mpg","mpeg",
                    "vob","mod","tod","m2v","m1v","mpv","3gp","y4m","apv"]
```

`is_importable()` is exactly membership in those three lists. Files that fail to open still import with an
error per file.

Container openers, in the order they are tried (`crates/codecs/src/lib.rs`):
`mp4` (MP4/MOV), `mkv` (Matroska/WebM), `mxf` (OP1a/OP-Atom), `ogg`, `mpeg` (TS/PS/ES), `apv`, `avi`,
`y4m`, `audio` (standalone compressed audio). Then `filmcraft_media` falls back to: OpenEXR sniff,
Radiance HDR sniff, WAV, animated GIF/APNG/WebP, generic stills. There is also a streaming
`reader_openers` registry (index on open, samples on demand). File bytes are read through a guarded
regular-file reader that refuses FIFOs and devices and caps at the handle's length
(`crates/media/src/reader.rs`).

Animated WebP joins animated GIF and APNG as a movie clip (`crates/media/src/animated.rs`).

`file.import` sniffs interchange documents as well (AAF/OMF structured storage, `<xmeml`, `<fcpxml`,
`"OTIO_SCHEMA"`, EDL headers) and imports them as timelines (`crates/interchange/src/lib.rs`).

## Video codecs

| Codec | Decode | Encode | Owner / evidence |
|---|:--:|:--:|---|
| H.264/AVC | yes (8-bit 4:2:0 software; High 10/4:2:2 only via OS hardware) | yes (Baseline/Main/High, **High 10 4:2:0 and High 10 Intra**, CABAC, B-frames, CRF/CBR/VBR/2-pass; hardware via VideoToolbox or NVENC) | `craft-video` (`h264-decode`, `h264-encode`); `crates/export/src/{encoders,settings,mxf_out}.rs`, `crates/platform` |
| HEVC/H.265 | yes (Main, Main 10) | **hardware only**: NVENC (Windows), VideoToolbox (macOS); no Linux encode; no software encoder | `craft-video` (`hevc-decode`); `crates/export/src/format.rs`, `crates/platform/src/nvenc/export.rs` |
| AV1 | yes (Main profile, 8/10-bit, film grain, superres) | **none** — `has_builtin_encoder` is false and no probe registers, so the `av1` Format is never available | `craft-video` (`av1-decode`); `crates/export/src/format.rs` |
| VP8 / VP9 | yes (VP9 profiles 0–3, 8/10/12-bit) | none | `craft-video` (`vp8-decode`, `vp9-decode`) |
| Apple ProRes | yes (Proxy…4444 XQ, alpha) | yes (422/LT/HQ/4444/4444 with alpha/4444 XQ) | `craft-video` (`prores`); `crates/export/src/presets.rs` |
| Avid DNxHD/HR | yes (ST 2019-1, all CIDs) | yes (DNxHR LB/SQ/HQ/HQX in MOV/MXF) | `craft-video` (`dnx`) |
| APV (RFC 9924) | yes | yes (422-10/422-12/444-10/444-12/4444-10/4444-12/400-10); **4:4:4 now full-resolution chroma** | `craft-video` (`apv`); `crates/export/src/encoders.rs` |
| MJPEG | yes | yes | `craft-jpeg`; `crates/codecs`, `crates/export/src/mjpeg.rs` |
| MPEG-1 / MPEG-2 video | yes | none | `craft-video` (`mpeg2`); `crates/codecs/src/mpeg.rs` |
| Uncompressed RGB/YUV | yes (AVI) / Y4M | none (Y4M is read-only) | `craft-media` (`avi`), `craft-y4m` |
| DNG / CinemaDNG | yes (TIFF container, uncompressed, lossless JPEG via `craft-raw`, lossy JPEG Compression 34892) | none | `crates/dng` + `craft-raw`/`craft-tiff` |

Not decodable: DivX/Xvid (MPEG-4 Part 2), DV/DVCPRO, camera RAW other than DNG, HEIF/HEIC, AI/EPS and
ICO stills, Apple Intermediate Codec (import names it in the Unreadable badge), JPEG 2000. 10-bit /
4:2:2 camera H.264 and HEVC need OS hardware decode — no software fallback (`docs/gaps.md` G3).

## Audio codecs

Decode: AAC-LC and **HE-AAC** (craft-audio's SBR decoder), AC-3, **E-AC-3 (partial — independent
substream, 5.1 core)**, Opus (SILK/CELT/hybrid/multistream), Vorbis, MP1/MP2/MP3, FLAC, ALAC, PCM,
WAV/BWF. Standalone MP3 files go through `craft_audio::decode`; other standalone compressed audio
(AAC/FLAC/ALAC/Vorbis) still uses the Symphonia bootstrap in `crates/codecs/src/audio.rs`.

Encode (`crates/export/src/{lib,run,encoders}.rs`): AAC-LC (MP4/MOV, `.m4a`, ADTS `.aac`) from
craft-audio, PCM (WAV/AIFF/MOV/MXF), FLAC (RFC 9639, `flacLevel` 0–8) from craft-audio, **MP3 from
craft-audio**, and the audio inside H.264/HEVC/ProRes/DNxHR/APV/MJPEG exports.

MP3 is a **CBR-only** stream: 32–320 kbit/s at 32/44.1/48 kHz (MPEG-1) and 8–160 kbit/s at
16/22.05/24 kHz (MPEG-2 LSF), mono/stereo/joint stereo. No VBR, no short/mixed blocks, no
Xing/LAME gapless tag and no ID3 — a decoder starts with the encoder delay
(`craft_audio::mp3::DELAY`, about 22 ms at 48 kHz). Export maps arbitrary settings onto valid ones with
`nearest_sample_rate` / `nearest_bitrate` (`crates/export/src/settings.rs`, `mp3_stream`).

Embedded audio extraction (AAF/OMF import) writes `name.wav`, then `name (2).wav`, `name (3).wav` …
without overwriting, and keeps the document's own path separators (`crates/engine/src/interchange.rs`).

## Still images and sequences

Read: PNG, JPEG, GIF, WebP, TIFF (incl. uncompressed / PackBits YCbCr, **now Orientation-tagged**),
BMP, TGA (incl. RLE/colour maps), DPX (luma/RGB/RGBA, 8–16-bit, packed 10/12-bit, Y'CbCr), OpenEXR
(scan-line: none/RLE/ZIPS/ZIP/PXR24, half/float/uint), Radiance HDR, DNG, **PSD**. Animated GIF, APNG
and animated WebP import as clips with transparency (`crates/media/src/animated.rs`).

Still decoders: `craft-psd` (PSD), `craft-dpx` (DPX), `craft-exr` + local layout code (OpenEXR),
`craft-tiff` (TIFF), `craft-tga` (TGA), `craft-hdr` (Radiance), `craft-raw` (DNG lossless JPEG);
`image` 0.25 covers PNG/JPEG/GIF/WebP/BMP/TIFF basics. Wrappers live in `crates/media/src/still/` and
`crates/media/src/dpx.rs`.

**PSD** (`crates/media/src/still/psd.rs`): the flattened composite only — grayscale or RGB, 8 or 16
bits per channel (16 kept at 8), raw or PackBits rows, merged transparency only when the layer section
marks it, unblended from white. Refused with a message: PSB, bitmap, indexed, CMYK, multichannel,
duotone, Lab, 32-bit, ZIP-compressed, and documents saved without "Maximize Compatibility". Layers are
not read.

Write (as numbered sequences): PNG, TIFF, BMP, JPEG, TGA, DPX (10-bit), OpenEXR (half float, linear;
uncompressed/RLE/ZIPS/ZIP, or `alpha: true` for RGBA), plus animated GIF (binary transparency,
`crates/export/src/lib.rs`).

No HEIF/HEIC, AI/EPS, ICO, PIZ/B44/DWA/tiled/deep EXR (`docs/file-format-parity.md`).

## Captions and subtitles

The **seven formats** — SubRip, WebVTT, Scenarist SCC, MacCaption MCC (608+708), EBU STL, TTML,
DFXP — are read and written by **craft-captions** in craft-libs and re-exported
(`crates/captions/src/lib.rs`, `crates/captions/README.md`). FilmCraft keeps caption tracks in
Subtitle / CEA-608 / CEA-708 / Teletext, the document↔track mapping, the creating-program name in MCC
and EBU STL (`PROGRAM = "FilmCraft"`) and burn-in (`crates/captions/src/burn.rs`).

`captions.import` auto-detects by extension and content and takes `name` and `language` (default: the
file's TTML `xml:lang`, else `en`); `captions.export` takes `format: "srt|vtt|scc|mcc|stl|ttml|dfxp"` or
infers it from the path, plus `track` and `dropFrame`. SCC/MCC warnings name every character the file
cannot carry; TTML/DFXP write `xml:lang`; the export dialog offers a track picker when the sequence has
more than one caption track. CEA-608/708 embedded in a video stream are **not** read or written; use
burn-in (`burnCaptions: true`) or a sidecar (`captionSidecar: "srt"|"vtt"`).

## Project file — `.fcproj`

- UTF-8 JSON envelope: `{"format": "filmcraft.project", "schema_version": 19, "generator": …, "project": {…}, "view": {…}}`.
  `SCHEMA_VERSION` comes from `craft-fcproj-format`; a test asserts **19**
  (`crates/format/src/lib.rs`). Compact on write.
- **Schema 18 → 19 at v0.21.0** (unchanged at v0.21.1). v18 is camera raw **Source Settings** on media
  items, defined upstream and *not implemented* by this build; builds from before the craft-libs pin
  move also wrote Script items as v18, and those upgrade. v19 adds Script project items (screenplay rows,
  linked takes, marks, independent thumbnails) and needs no data rewrite (`docs/project-files.md`).
- **Reads are capped at 256 MiB** (`MAX_PROJECT_BYTES`, `crates/format/src/lib.rs`), on decode,
  autosave/recovery snapshots and every project read path.
- Each sequence stores `settings.display` — the Video Display Format (`timecode`, `feet35`, `feet16`,
  `frames`), `#[serde(default)]`, presentation only (`crates/project/src/sequence.rs`, `crates/time/src/lib.rs`).
- Reading: `MIGRATIONS[i]` upgrades v*i+1* → v*i+2*; this build reads every version from 1 to 19; newer
  versions are refused with an explicit message. The first save over an upgraded project keeps
  `<name> (schema vN backup).fcproj`.
- The work area is part of the sequence (`Sequence::work_area`) and feeds `range: "workArea"` exports.
- Load-time hardening: embedded LUT text over 8 MiB dropped (`MAX_LUT_TEXT_BYTES`), media frame sizes
  validated, audio-stream lists truncated to the supported count, `next_id` raised past the largest id in
  use, pin chains in graphic templates bounded to 256 links.
- `view` (open sequences, active sequence, zoom/scroll/playhead per sequence) sits beside the project, is
  not undoable and does not dirty the project.
- Media is by path only; each item stores a size + first/last-MiB fingerprint (`MediaClip::identity`)
  used by relinking. Stored paths from documents open only when local or on the document's own network
  share (`crates/engine/src/doc_path.rs`, built on `craft-docpath`); others become offline items.
- **Saved locations (new in v0.21.1, #5568).** `project.saved_media_paths` maps a media item id to
  `{"media"?, "proxy"?}` absolute paths: one for each media/proxy path the file stores *relative* to
  itself. Opening tries the relative and the saved path in the order **Settings ▸ Media ▸ Find media**
  (`media.findMedia`: `relativeFirst` default, or `savedLocationFirst`) and uses the first that names a
  regular file. The map is `#[serde(default, skip_serializing_if = "BTreeMap::is_empty")]`, so it adds
  no schema version and a build that ignores it loses only the fallback; it is consumed on open, so a
  loaded project writes it afresh from the next save (`crates/project/src/lib.rs`,
  `crates/engine/src/doc_path.rs`, `docs/project-files.md`). On the web build `absolutize` returns
  before using the fallback, because stored paths there are keys of files the host gave the page. Files
  saved by v0.21.0 have relative paths only; a copy that lost its media needs Link Media once, and
  saving again stores both.
- Writes are atomic (temp in the same directory → fsync → rename → fsync dir) — projects, auto-saves,
  recovery snapshots, preferences; `atomic_write_new` publishes extracted audio without replacing an
  occupied path (`crates/format/src/atomic.rs`).

Related files: auto-saves `Auto-Save/<name>-<timestamp>-<unix seconds>.fcproj`; recovery
`Recovery/<started>-<pid>[-n]/{snapshot.fcproj,session.json,lock}`; preferences data-dir files:
preferences.json; effect-presets.json; export-presets.json; workspaces.json; graphics templates use
`.fcgt`; label colour presets `<data dir>/Label Presets/*.json`. A screenshot requested without a path
goes to an owner-only temp folder (`private_temp_dir`), and the session-log / voice-over fallbacks use it
when no data directory is configured.

## Effect presets

User effect presets live in `<data dir>/presets.json`. FilmCraft also creates and scans
`<data dir>/Effect Presets` on start-up and whenever `presets.scan` runs, reading **Premiere Pro
`.prfpset`** (plain XML or gzip, a `<PremiereData>` document) and FilmCraft `.json` preset packs, with
their nested folder hierarchy, static parameters, animated keyframes, Bezier curves and keyframe
scaling/anchoring (`crates/engine/src/prfpset.rs`; `crates/engine/src/presets.rs`). The same files are
accepted by `presets.import` and by `file.import`. One malformed file is renamed `*.json.unreadable`
rather than overwritten.

## Interchange

| Format | Extensions | Import | Export | Module |
|---|---|---|:--:|:--:|
| Final Cut Pro 7 XML (`xmeml` v4/v5) | `.xml` | yes | yes | `crates/interchange/src/fcp7.rs` |
| FCPXML 1.9–1.11 | `.fcpxml`, `.fcpxmld` | yes | yes | `crates/interchange/src/fcpxml.rs` |
| OpenTimelineIO | `.otio` | yes | yes | `crates/interchange/src/otio.rs` |
| CMX 3600 EDL | `.edl` | yes | yes | `crates/interchange/src/edl.rs` (parser/writer in `craft-timeline::edl`) |
| AAF (Edit Protocol, MS-CFB) | `.aaf` | yes | yes | `crates/interchange/src/aaf/` (`craft-aaf`, `crates/cfb`) |
| OMF Interchange 2.0 | `.omf`, `.omfi` | yes | yes | `crates/interchange/src/omf/` |
| Avid Log Exchange | `.ale` | no | yes | `crates/interchange/src/ale.rs` (`craft-timeline::ale`) |
| Markers CSV | `.csv` | – | yes | `crates/engine/src/marker_export.rs` (100 000-marker / 16 MiB caps) |

Format detection sniffs content before trusting the extension. Imports merge as one undoable step and
return a report of everything that could not be represented, now bounded (XML nesting 64, report
entries 2 000, start timecodes capped) (`crates/interchange/src/lib.rs`). AAF/OMF have never been
validated in Media Composer / Pro Tools (`docs/gaps.md` G15). AAF/OMF export takes `bitDepth` 16 or 24
(`"24"` accepted as a string) and **refuses anything else**; EDL and OMF export reports **name the video
tracks they leave out**; an EDL clip named only by clip name is reported **missing** rather than
offline; media an EDL names starts at 00:00:00:00 until linked. Effect names are written through
`interchange_name`, so the Color Grading rename did not change a byte of export.

## Export formats (`crates/export/src/format.rs`, 22 variants)

`h264`, `hevc*`, `av1*`, `prores`, `dnxhr`, `apv`, `mjpeg`, `png`, `tiff`, `bmp`, `jpg`, `tga`, `dpx`,
`exr`, `gif`, `wav`, `aiff`, `aac`, `mp3`, `flac`, `mxf-op1a`, `mxf-opatom`. `*` means "offered only
when a platform encoder registers one": HEVC has probes for VideoToolbox (macOS) and NVENC (Windows);
**AV1 has no probe or encoder anywhere, so it never becomes available**. Ask the running app:
`export.formats` returns `available` per format.

Container by format: MP4/MOV (H.264, HEVC, AV1, ProRes, DNxHR, APV, MJPEG), MXF OP1a (DNxHR, ProRes,
H.264 + PCM, start timecode), MXF OP-Atom (picture + one mono PCM file per channel), numbered stills,
GIF, WAV/AIFF/AAC/MP3/FLAC.

**45 built-in presets** (`crates/export/src/presets.rs`; default
`"Match Source – Adaptive High Bitrate"`), unchanged at v0.21.1: Match Source Adaptive High/Medium/Low,
High Quality 1080p/2160p, YouTube 1080p/2160p, Vimeo 1080p/2160p, Social Vertical, TikTok, Instagram
Reels, YouTube Shorts, Apple ProRes 422 HQ/422/LT/Proxy/4444/4444 with Alpha/4444 XQ, Avid DNxHR HQ/SQ/LB,
H.264 High 10 Master/Intra, APV 422-10/422-12, MXF OP1a DNxHR HQ/ProRes 422 HQ/H.264, MXF OP-Atom DNxHR
(Avid), PNG/TIFF/BMP/JPEG/Targa/DPX/OpenEXR Sequences, Animated GIF, Waveform Audio 48 kHz 16/24-bit,
AIFF, AAC, MP3 48 kHz 320 kbps, FLAC 48 kHz 24-bit. `docs/roadmap.md` M6 still says "24 built-in
presets" — stale.

H.264 encode profiles are selectable on `file.exportMedia` (`h264Profile`, `h264IntraOnly`): High 10
writes 10-bit 4:2:0 into MP4/MOV and MXF OP1a. High 4:2:2, High 4:4:4 Predictive and lossless H.264
remain absent. **APV 4:4:4 profiles write full-resolution chroma** (since v0.21.0).

A finished export's report adds **`encoder`** (`"NVENC"`, `"VideoToolbox"` or `"software"`) and
**`warnings`** (hardware encoding declined and why) (`crates/export/src/lib.rs`, `crates/export/src/job.rs`).

A format may change the output extension: exporting `out.mp4` as APV writes `out.mp4.mov`
(`apps/filmcraft-cli/src/main.rs`, `written_paths`) — always read the returned `path`. A **still sequence
never writes the path it is given**: `a.png` writes `a000.png`, `a001.png`…, and the result carries
`path`, `lastPath` and `basePath` (`crates/engine/src/export_tools.rs`).

Ranges: `entire`, `inOut`, `workArea` (needs a work area) and `custom` (`startSeconds`/`endSeconds`).
`sdr: true` tone-maps an HDR sequence to SDR.

## Colour management (relevant to formats)

Working spaces Rec. 709 / Rec. 2100 PQ / HLG with wide gamut and auto tone mapping
(`sequence.colorSettings`, `clip.interpretFootage`, `color.spaces`), HDR signalling on export, and **10
camera log curves** in `LogCurve::ALL` (`crates/color/src/log.rs`): S-Log3, V-Log, Canon Log 2/3,
LogC3, LogC4, Apple Log, D-Log, Fujifilm F-Log and F-Log2. LUTs are `.cube` (1D/3D/shaper) and `.3dl`,
stored in the project (`lut.*`) with an 8 MiB per-entry text limit. `lumetri.exportCube` samples a clip's
Color Grading pipeline into a `.cube` (2..65 lattice, default 33) and names what a LUT cannot hold.

## Proxies, ingest, Project Manager

Proxy presets (`crates/engine/src/proxies.rs`): `prores_proxy_quarter` (default), `prores_proxy_half`,
`prores_lt_half`, `h264_quarter`, `h264_half`; written to `<media folder>/Proxies/<name>_Proxy.<ext>`.

Ingest actions: `copy`, `transcode`, `createProxies`, `copyAndCreateProxies` (`project.ingestSettings`).
Project Manager modes `collect` and `consolidate` (the latter also accepts `transcode`) with `handles`
(frames, default 30), transcode presets `prores_lt`/`prores_hq`/`h264`, `dryRun` returning the plan and
disk estimate (`crates/engine/src/project_manager.rs`). Exports always use full resolution, never the
proxy. A reserved proxy output is removed only if it is still the file the job wrote, and a finished
proxy is applied only when its item still points at the source it was made from.

## Script items (schema 19)

A Script is a project item (not a sequence). Stored in `.fcproj` under the project's items; documented in
`crates/project/src/script.rs` and `docs/project-files.md`. Limits: 4 MiB of text, 50 000 rows, 16 384
bytes a row, 256 bytes a scene/page label. Text import takes content (`script.importText`), not a path;
`script.pasteText` takes `{item, text, afterLine|line, baseText?, start?, end?}` and treats each hard
line break as one row. Existing row ids, labels, candles and marks stay attached through edits, and one
Undo restores a paste or deletion.
