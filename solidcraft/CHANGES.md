# 2026-12-05 — v0.54.1 -> v0.55.0

Re-pinned: v0.54.1 (`c8cf30aafdb524964e11f46a48bc2ccd4009da0f`) → **v0.55.0**
(`021f71592a29056834e713a49926b41980b15825`, "Merge main into release for 0.55.0", 2026-12-04;
released 2026-12-04T19:35Z). Installed bundle: 0.55.0, `io.tangencylabs.solidcraft`, binaries print
`solidcraft 0.55.0` / `solidcraft-cli 0.55.0`, and MCP `version` reports
`commit 021f71592a29056834e713a49926b41980b15825`, so this round's live counts come from the
0.55.0 bundle. The range is one squashed merge: `git diff --shortstat v0.54.1..HEAD` reports
**7 027 files, +1 473 454 / −1 660 532** (git skipped exhaustive rename detection, so the line
counts renames as delete+add; treat the file count and the id deltas as the meaningful size).

**Registry: 1 028 → 1 062 ids (+34, none removed).** The 34 new ids, all absent as quoted literals
from `crates/engine/src` at v0.54.1 and all present in the live registry:

- **GD&T on drawings (10):** `drawing.gdt.choices`, `drawing.gdt.datum.add|edit|inspect|remove`,
  `drawing.gdt.frame.add|edit|inspect|remove`, `drawing.gdt.standard` (`docs/drawing-gdt.md`).
- **Drawings otherwise (5):** `drawing.hardware_callout.add`, `drawing.symbol.place`,
  `drawing.symbol.placed.delete|edit|inspect`.
- **Part generators from ordering codes (6):** `generator.check|code|insert|list|parse|template`
  (`crates/engine/src/generator/`, `docs/formats/generator.md`).
- **Sketch groups (5):** `sketch.group.make|close|open|ungroup|properties`
  (`docs/design/sketch-groups.md`).
- **Loft handles (2):** `solid.loft.handles`, `surface.loft.handles`.
- **Single ids (6):** `component.set_color`, `component.set_link_parameters`, `file.save_all`,
  `parameters.name_driven`, `route.check` (cable route check), `select.parallel_edges`.

1 028 + 34 = 1 062 also proves no id was removed.

**Typed schemas: 961/1 028 → 995/1 062** with both input and output; still **65** with neither and
**2** with input only (`solid.hole`, `solid.loft` in `crates/engine/src/schema/unconverted.txt`).
Every one of the 34 new commands ships both schemas. The coverage test still only warns
(`SCHEMA_RULE_STRICT: false`, `crates/engine/src/schema/coverage_tests.rs`).

**Planned ids stay 45**, all `drawing.*`: 14 `.planned` placeholders beside a working id, so 31
genuinely unimplemented. Drawings grow **139 → 154** ids and **94 → 109** without a planned marker;
the fifteen new drawing ids are all real (none is in the planned set).

**MCP: 35 tools, 8 listed by default** — the name set is unchanged. Two behaviour changes:
- Bridged to the running desktop app for an external client, the default listing now adds the six
  `assistant_*` tools (8 + 6 = 14); headless and the in-app Assistant still list 8
  (`crates/mcp/src/server.rs` `Tools::list`, `crates/mcp/src/options.rs`, `docs/mcp.md`).
- A bridged server with `--allow-path` now **refuses commands on an active design whose saved file
  lies outside the caller's folders** (the folder fence moved from path arguments to the design
  itself; `document.list`/`document.activate` and `doc.open`/`file.new` with `new_tab: true` stay
  available), and the same folder set is sent to the control channel as `allow_paths` /
  `design_folders` (`docs/mcp.md`, `docs/control-protocol.md`).

**Control channel: 104 documented methods, set unchanged.** Responses and transport gained:
`control.capabilities` reports the app `version`; `document.export` also returns `document_id`;
`design.changed` can carry `changes {since, features{created,changed,deleted}}` for subscribers that
sent `changes: true`; a connection the process has no thread for is refused with a named error
instead of a crash (`crates/control/src/{request.rs,server.rs}`, `docs/control-protocol.md`).
Token, port 27878, 16 connections, 16 MiB per line and 60 s/3600 s limits are unchanged, and the
channel is still **off on a new install** (`agent_control: bool = false`).

**CLI: 28 → 29 verbs (24 listed + 5 unlisted).** The one addition is `skill [NAME [FILE]]`, which
prints the built-in agent guides and is listed first. No flag was added or removed: the
`--[a-z-]+` literal set in `apps/solidcraft-cli/src` is identical (103), and the app's flags in
`apps/solidcraft/src` are identical too. `run`/`eval`/`snapshot`/`script`/`export-snapshot` now
**refuse a second positional file** instead of ignoring it.

**Files: design format 77 → 78, drawing format 14 → 15.** Format 78 folds **29** change files
(`crates/doc/src/format/v78/`) and drawing 15 folds **7** (`crates/doc/src/drawing/format/v15/`);
`crates/doc/src/format/pending/` holds only its README — no pending changes. Verified live: a probe
`run --save part.sc` writes `document.json` `"format": "solidcraft/78"`, and `--save part.json`
writes plain JSON at the same format. Format-registry rows stay **26**. New in `file.save` /
`file.save_as`: `cache_level: 1..9` (default the design's own, else 6). New on `file.insert_step` and
`doc.open`: `reader: solidcraft|cadmpeg`; new on `file.export`: `writer: solidcraft|cadmpeg`
(STEP/IGES), with IGES and Rhino `.3dm` written by `crates/cadmpeg` (`export_write.rs`,
`export_physics.rs`, `usd_meshes.rs`) — cadmpeg gained **export** this round; the crate itself is
older. `doc.open`/`file.insert_step` also gained `reuse_import` (reuse an unchanged STEP/IGES
import from the saved-model cache).

**Crates 45 → 58** (+14, −1): added `bookmarks` (Mac App Store security-scoped bookmarks), `math`,
and twelve `feature-*` crates (`cam`, `cell-grid`, `drawing`, `fabrication`, `frames`, `holes`,
`mesh-fit`, `plastic`, `route`, `shaft-spline`, `sheet-metal`, `weld`); removed `develop`.
`space-mouse` already existed. **Top-level docs pages 166 → 167** (`+drawing-gdt.md`,
`+tool-panel-audit.md`, `−kernel-smlib-history.md`). In-repo agent skills stay **7**, embedded **6**
(unchanged).

**New product surface behind the counts:** GD&T frames/datum features on drawings; part generators
(a manufacturer's ordering code → a parametric linked part, logic in sandboxed Rhai —
`craft-script` is now a real dependency of the engine, which retires the "nothing depends on
`crates/script`" note); sketch groups; a cable route check (`route.check`); File ▸ Save All
(`file.save_all`); two-distance fillets (`solid.fillet type: two_distance` with `distance`,
`distance2`, `flip`); a 3D equation curve (`sketch.equation_curve` `z(t)`); `sketch.transform`
`scale_x`/`scale_y`; `select.parallel_edges`; 100 000 parameters (`MAX_PARAMS`,
`crates/doc/src/document.rs`); a Mac App Store build flavour (`packaging/macos/mas*.sh`,
`mas = ["…ui-egui/mas", "…bookmarks/mas"]` in `apps/solidcraft/Cargo.toml`). SpaceMouse Enterprise
LCD support is documented in `docs/3d-mouse.md` and affects the GUI only.

**Corrections and drift.** Three baseline statements were wrong or became wrong, and are corrected here:
1. `docs/features.md` held **1 002** ids at v0.54.1, not 1 004 (the id column parses to 1 002 unique
   ids at both tags; the page is unchanged between the two releases). At this tag it lists
   **1 002 of 1 062**, so **60** ids are missing: the 10 long-standing omissions, the 16 from
   0.54.0/.1, and all 34 new ids.
2. The baseline said "Rhai … nothing depends on `crates/script`". That is no longer true:
   `crates/engine/Cargo.toml` now depends on `craft-script`, used only by generators. The general
   script path is still a JSON command list.
3. The baseline's "`screenshot`/`ui.render`" is wrong: there is no `ui.render` id (the `ui.*` registry
   is `ui.assistant`, `ui.palette`, `ui.toggle_visibility`, `ui.dialog_ok`, `ui.appBarCustomize`,
   `ui.appBarReset`); use MCP `screenshot`, the CLI's `snapshot`/`render`, or `compare_picture`.
4. The release notes announce a "new app ID" and a macOS bundle-ID change. At v0.54.1
   `packaging/macos/package.sh` already set `MACOS_BUNDLE_ID=io.tangencylabs.solidcraft` and the
   `PREVIOUS_APP_IDS` adoption shim already shipped (`crates/io/src/legacy_dir.rs`), so the change
   belongs to the 0.54.0 → 0.54.1 range the notes cover, not to v0.55.0. Do not present it as new.

Also verified absent despite a notes line: per-face shell wall thickness (#19715) is **not** in the
`solid.shell` contract at this tag (`crates/engine/src/cmd/features.rs` — `faces`, `thickness`,
`direction`, `tangent_chain`, `body` only).

Standing drifts still hold: `README.md`/`docs/capabilities.md` say "75 of 76" oracle parts where
`docs/oracle.md` says 90/90; `ROADMAP.md` says drawings are "not in the app yet";
`docs/control-protocol.md`'s launch table still calls the control channel "on (the default)";
`docs/design/scripting.md` still says "nothing in it is built yet"; `skills/README.md` still says
`solidcraft-reporting` is not embedded.

**Release assets (GitHub API, tag v0.55.0):** `solidcraft-cli-0.55.0-macos-universal.zip`
234 425 804 bytes (223.6 MB), SHA-256
`4b32f57a7cbee6bf2df16e84821ddcb6169077334414fed16a0bf499f75f07d6`; wheel
`solidcraft-0.55.0-py3-none-any.whl` 576 314 bytes, SHA-256
`3688d062f3c839fc2a816cb1805f71519ef8e68a9a1a792a39bb11fd3780c0b8`; DMG
`solidcraft-0.55.0-macos-universal.dmg` 248 054 789 bytes.

**Carried forward after re-checking:** the command-is-the-API rule and the sketch `created:`
contract, the `.sc` container layout (`container.json` + `document.json` + `blobs/`, now format 78)
and forward compatibility, the COSE/OpenPGP provenance chain and the app-only signing refusal, the
MCP tool set and file-scope rules, the control token/port/limits, the KiCad import options, the
plugin sandbox and WIT `craft:plugin@0.2.0` with `screen@0.1`, the oracle 90/90 summary, and the
licensing/clean-room statements. The GUI was not launched and nothing in the checkout was modified.

# 2026-12-03b — v0.53.0 -> v0.54.1

Re-pinned: v0.53.0 (`3e72c48cab23928618506027d7832d0477d56b56`) → **v0.54.1**
(`c8cf30aafdb524964e11f46a48bc2ccd4009da0f`, "Release 0.54.1: version bump", 2026-12-02).
Installed bundle: 0.54.1, `io.tangencylabs.solidcraft`, binaries print `solidcraft 0.54.1` /
`solidcraft-cli 0.54.1`, and the MCP `version` tool reports the same commit. The range holds two
releases (0.54.0 and the 0.54.1 patch): **2 037 files, +265 380 / −20 091**.

**Registry: 1 012 → 1 028 ids (+16, none removed, live-verified).** The sixteen new ids:
`assembly.stability`, `document.certify_geometry`, `file.package` (`Package`, one self-contained
file from a linked graph, optional history flattening), `inspect.free_occurrences`, `inspect.holes`,
`inspect.machinability`, `inspect.sweep_clearance`, `inspect.tolerance_stack`, `motion.load_case`
(interface wrenches from a simulated motion), `plugin.screen`, `plugin.screen_run`,
`plugin.screens`, `sketch.blend_curve3d` (G1 blend between two 3D curve ends), `solid.cam`
(parametric multi-stage radial lift cam profile, not CAM toolpaths), `solid.vertex_chamfer`
(three-edge corner cut) and `view.timeline` (History timeline bar). Eleven register through a
literal `CommandSpec::new("…")`; five use a `const CMD`, so a literal-only scan sees 11 and
undercounts. 1 012 + 16 = 1 028 also proves no id was removed.

**Typed schemas: 945/1 012 → 961/1 028** with both input and output (65 describe neither, 2 input
only, unchanged). `unconverted.txt` stays at **2** ids (`solid.hole`, `solid.loft`). The coverage
test still warns (`SCHEMA_RULE_STRICT: false`). Every new command ships both schemas.

**Planned ids stay 45**, all `drawing.*`: 14 `.planned` placeholders beside a real command, so 31
genuinely unimplemented. Drawings remain **139** ids, **94** without a planned marker.

**MCP, control channel and CLI are count-stable.** MCP: **35 tools, 8 listed by default** (the same
eight core tools); `--all-tools` lists all 35. Control: **104** documented methods; token, port
27878, 16 connections, 16 MiB line and 60 s/3600 s limits unchanged; still off on a new install.
CLI: **28 verbs** (23 listed + 5 unlisted), with one new flag, `--certify on|off` (kernel-cases).
The exchange snapshot, Python API, assistant bridge and HTTP MCP transport are unchanged.

**Files: design format 76 → 77, drawing format 13 → 14.** Format 77 folds **27** change files and
has no pending changes: Certify Geometry, thread series and Scale thread records, vertex chamfer,
plugin screens, loft centreline/tip, hole circle reference/far-side seat/measure-from, sheet
perforation cuts, motion-study easing/param keys, box turn, cell-grid Voronoi, linked-design content
digest and more. 0.54.1 is one compatible fix: a Custom thread saved by 0.53 opens again, as a
Custom-series thread, building the same geometry. Format registry rows stay **26**; the container
layout, STEP split-to-files, KiCad import and signed provenance are unchanged.

**Plugins: 12 → 15 commands, plus a new capability.** `plugin.screen` marks a face for a plugin's
live screen, `plugin.screen_run` plays/pauses/stops it, and `plugin.screens` lists them; WIT stays
`craft:plugin@0.2.0` (world `screen-plugin`, capability `screen@0.1`). Screens need the desktop
app; the browser still runs no plugins.

**New product surface behind the counts:** engineering checks (`inspect.holes`,
`inspect.machinability`, `inspect.tolerance_stack`, `inspect.sweep_clearance`,
`inspect.free_occurrences`, `assembly.stability`, `motion.load_case`), a saved **Certify Geometry**
design setting (off by default; faster sampling, proofs on demand), `file.package` for sending one
self-contained design, `solid.cam` lift cams, vertex chamfers, 3D blend curves and a History
timeline toggle. There is still **no CAM toolpath** feature: `solid.cam` generates a cam profile
part, and `ROADMAP.md` still says "There is no CAM in SolidCraft yet".

**Crates 43 → 45** (`cadmpeg`, `kernel-probe`); **top-level docs pages 164 → 166**
(`input-sources.md`, `motion-load-case.md`); in-repo agent skills **7**, embedded **6** (unchanged).

**Corrections and drift.** No v0.53.0 count was found wrong. `docs/features.md` now lists **1 004 of
1 028** ids (24 missing: the eight older omissions such as `assembly.propagate`,
`component.link_mode`, `file.locks`, `inspect.where_used`, plus all 16 new ids) — the registry, not
the page, is the contract. The standing drifts still hold (`README.md` "75 of 76" vs oracle 90/90;
`ROADMAP.md` drawings; control-protocol default; `skills/README.md` reporting). The frontmatter
`description` was rewritten to this tag's facts and measures **938** characters folded (cap 950).

**Carried forward after re-checking:** the command-is-the-API rule and the sketch `created:`
contract, the `.sc` container layout and forward compatibility, the COSE/OpenPGP provenance chain
and the app-only signing refusal, the MCP file-scope fences, the control token/limits and port
27878, the KiCad import behaviour, the plugin sandbox, the oracle 90/90 summary, and the
licensing/clean-room statements. The GUI was not launched and nothing in the checkout was modified.
# 2026-12-03 — v0.51.2 -> v0.53.0

Re-pinned: v0.51.2 (`23e6bdd82ca01af9eef4c38c78473ea1e7b0b1d2`) → **v0.53.0**
(`3e72c48cab23928618506027d7832d0477d56b56`, "Merge main into release for 0.53.0", 2026-11-30).
Installed bundle: 0.53.0, `io.tangencylabs.solidcraft`, binaries print `solidcraft 0.53.0` /
`solidcraft-cli 0.53.0`. Diff: **3 521 files, +514 239 / −57 525** (one squashed release merge, so
the tree diff is the delta).

**Registry: 952 → 1012 ids (+60, none removed, live-verified).** New ids include: 36 `form.*` (the SubD Forms
workbench), 6 `sketch.*ink` grease-pencil commands (`sketch.brush_3d`, `edit_ink`, `erase_ink`,
`move_ink`, `paste_ink`, `scale_ink`), `solid.tab_slot`, `solid.transform_face`,
`surface.chamfer`, `surface.morph`, `surface.offset_curve`, `assembly.propagate`,
`component.link_mode`, `occurrence.enable`, `inspect.where_used`, `inspect.fastener_rationalize`,
`file.locks`, `document.close`, `plugin.precompile`, `sketch.constraint.pierce`, `view.frame`,
`browser.opacity`, `browser.show_hidden_at` (plus the renamed `drawing.hole_callout.planned`
placeholder). **`surface.fillet` was already an id at v0.51.2 (planned); it is now implemented**
(issue #769), so the planned set is 45 — all `drawing.*`, 14 of them `.planned` placeholders beside
a real id (31 genuinely unimplemented). **The previous skill's "exactly one planned" was wrong even
at v0.51.2**: it counted only `surface.rs`, while `drawing_ui.rs` already held 45 `planned!` entries.

**Typed schemas: 882/950 → 945/1012** (65 describe neither, 2 input only). `unconverted.txt`
stays at **2** ids (`solid.hole`, `solid.loft`, also 2 at v0.51.2 — the previous skill's "6" was
stale); of the other 63 without both schemas, 53 are `drawing.*` and 10 are file, solid,
component, assembly, occurrence, inspect and view utilities (none are panel/app commands).
Coverage still warns (`SCHEMA_RULE_STRICT: false`).

**MCP: 27 → 35 tools, and the default listing inverted.** `tools/list` now returns **8 core tools**
(`find_commands`, `call_command`, `batch`, `inspect_design`, `measure`, `body_topology`, `pending`,
`skill_reference`); the other 27 still answer by name and `--all-tools` /
`SOLIDCRAFT_MCP_ALL_TOOLS=1` lists all 35. New tools: `find_commands`, `call_command`, and six
desktop-only `assistant_*` bridges (`list`, `read`, `send`, `stop`, `reset`, `wait`). New
`--http 127.0.0.1:PORT` serves Streamable HTTP on loopback with a Bearer token
(`--http-token-file`, `SOLIDCRAFT_MCP_TOKEN`, or OS entropy written to `--http-info-file`).
`skill_reference` is unchanged from v0.51.2 (it already required `skill` and serves the same six skills).

**Control channel: 96 → 104 methods** (+6 `assistant.*`, none removed). The previous 96 was 2 low:
the same extraction gives 98 at v0.51.2 (multi-id rows such as `panel.focus.next`,
`panel.focus.previous` and `panel.sash.*` were counted once). Auth, token, port 27878 and the
16-connection / 16 MiB / 60 s limits are unchanged; **the 16 MiB line cap is now enforced for
newline-terminated lines too** (`crates/control/src/server.rs`, a real fix — an over-long line
used to be buffered before the check).

**CLI: 27 → 28 verbs** (23 listed + 5 unlisted; new `export-snapshot`; the code moved from
`main.rs` to `lib.rs`). New flags: `--all-tools`, `--http`, `--http-token-file`,
`--http-info-file`, `--tolerance`, `--relative-tolerance`, `--suppress`, `--edits`, `--record`,
`--chord`. `--compact` and `--structured` predate this range but were not documented before; they
are now. `commands --id COMMAND` and `commands --schemas` are the one-shot way to get a contract.

**New automation surface: the exchange snapshot.** Crate `crates/exchange`
(`solidcraft-exchange`), CLI `export-snapshot`, schema 1: parameters, materials, a welded mesh per
body with named typed faces/edges/corners, and the timeline, at chosen parameter values, with
`--param`, `--tolerance`/`--relative-tolerance`, `--body`, `--suppress`, `--edits` (suppress /
partition / split_face) and `--record`; byte-identical output for the same input
(`docs/formats/exchange-snapshot.md`). A Rhai scripting runtime is **not** part of this: `crates/script`
exists but nothing depends on it (`docs/design/scripting.md` says "nothing in it is built yet").

**File formats.** Registry rows stay **26**. STEP Open/Insert gained `split_to_files` +
`split_folder` (+ `overwrite`): each leaf product is written once as a `.sc` and each assembly node
as a `.sc` that links its children. `file.export` accepts an installed exporter plugin's
`plugin_id.entry`. **Design format 74 → 76** (28 change files in `crates/doc/src/format/v76/`,
no pending changes; a probe save writes `"format": "solidcraft/76"`). **Drawing format 11 → 13**
(`crates/doc/src/drawing/format/v13/`). The design container layout, provenance envelope, KiCad
import options and forward-compatibility behaviour are unchanged.

**Crates: 39 → 43** (`exchange`, `script`, `ui-text-macros`, `window-gpu`). **Top-level docs pages 161 → 164**
(new `forms.md`, `package-inputs.md`, `render-flakes.md`; `docs/design/`, `docs/formats/` and `docs/rfcs/` also gained pages that this count excludes).
**In-repo agent skills 6 → 7** (`solidcraft-plugins`, not embedded); still **6 embedded** in the
binary and served by `skill_reference`.

**Plugins: 11 → 12 commands** (+`plugin.precompile`; `plugin check`/`plugin test` are CLI verbs).
The WIT package was already `craft:plugin@0.2.0` at v0.51.2 (the previous skill's `0.1.0` /
`commands@0.1` was stale). New this range: export slots may return a zip of several files
(`output: file|files`, `crates/craft-plugin/src/lib.rs`), and a kit-generated panel
vocabulary is designed and partly wired (`docs/design/plugin-ui.md`,
`crates/craft-plugin/src/ui_controls.rs`). No browser execution.

**Product changes behind the counts:** linked assemblies (a link can keep the linked design's
components as a linked subassembly; occurrences rigid or flexible; STEP split-to-files; Break Link
brings the history in; a placement can be disabled while still counting in mass/BOM/joints); welds
(9 types, passes, backing strip) and frame trim/extend with a weld gap; Tab and Slot; surface
fillet/chamfer/morph/offset curve; Forms; 3D ink; Where Used / Propagate Changes / design file
locks; fastener rationalization; `document.close`; `view.frame`; browser opacity and
show-hidden-under-cursor; drawings at 139 ids / 94 implemented (one more than v0.51.2's 138 / 93:
`drawing.hole_callout` became real) with `drawing.check` and `drawing.export` (SVG/PNG/PDF/DXF).

**Corrections to the previous skill (measured wrong, now fixed):** planned commands ("one" → 45 at
HEAD, 46 at v0.51.2); control methods (96 → 98 at v0.51.2, 104 at HEAD); MCP tool count (27 was the
total, the default listing is now 8); `view.pick` (a registry command since before v0.51.2, not a
control-only method); plugin commands (four → 11 at v0.51.2, 12 now) and the WIT version (already
`craft:plugin@0.2.0` at v0.51.2, not 0.1.0); `unconverted.txt` (2 ids, not 6); drawings
("groundwork only" → a real workspace).

**Carried forward unchanged after re-checking:** the command-is-the-API rule and the sketch
`created:` contract, the `.sc` container layout, the COSE/OpenPGP provenance chain and the
app-only signing refusal, the MCP file-scope fences, the control token/limits and port 27878, the
KiCad import behaviour, the plugin sandbox (no WASI/network, one call one undo step), the oracle
90/90 summary, and the licensing/clean-room statements. The frontmatter `description` was rewritten
to this tag's facts and measures **936** characters folded (cap 950).

# SolidCraft — changes: 2026-11-28 round and earlier rounds

## 2026-11-28b — v0.51.2 refresh

Re-pinned: v0.51.1 (`6ee89ce`) → **v0.51.2** (`23e6bdd`, installed `solidcraft 0.51.2` — the
launcher updated the bundle mid-round). 465 files (+43 563 / −4 368). Registry **950 → 952**
(live diff of the two releases' CLIs: +`mesh.section_stack`, +`scan.align`). Design format
**73 → 74** (drawing 11). MCP 27 and control 96 unchanged. Coil flutes across/beside the axis
build again; Plane at Angle crosses an off-plane axis; Measure reads hole-row gaps; STEP body
folders round-trip as layers; Cancel Sketch button; kernel and wgpu 30.0.2 fixes. **The Python
wheel is now one pure-Python `py3-none-any` wheel that downloads `solidcraft-cli` on first run.**
CLI asset re-measured: `solidcraft-cli-0.51.2-macos-universal.zip`, 192,324,132 bytes, SHA256SUMS
line `614c7699…` — downloaded, verified and run for the live counts.

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## 2026-11-28 — v0.51.1 refresh (nine releases)

Re-pinned: v0.42.0 (`1b1e940`) → **v0.51.1** (`6ee89ce`, installed `solidcraft 0.51.1`). 6 638 files (+1 886 708 / −187 003, the vendored kernel tree).

Registry: **647 → 950** command ids (+303, live-verified; `surface.fillet` still the only planned id). Typed schemas **612/647 → 882/950** (68 neither; `unconverted.txt` 16 → 6) — measured with a live `describe_command` sweep. MCP **22 → 27** tools (+`agent_cursor`, `documents`, `preferences`, `quit_app`, `version`). Control methods **82 → 96**. CLI verbs **24 → 27** (22 listed + 5 unlisted; `check` runs `drawing.check` per sheet). Format rows 20 → 26; crates 33 → 39; docs 140 → 161; the 19 agent-skill folders consolidated into 6, all embedded (reporting/sheetmetal drift resolved). Design format **57 → 73** (drawing 11); oracle 90/90 unchanged.

**The drawings workspace landed** (`drawing.*` ×138), plus welds (stake/groove), thread tolerance classes (M8-6g/6H), assembly center-between-faces, KiCad blind/buried vias, organization policies, Assistant conversation export and Fast/Ultrafast, computed-length formatting, and the 1D/2D History switch. **SolveCraft naming is gone**: zip container is the default save (plain JSON via Save As JSON / `--save design.json`), `.solvecraft` opens by content only, `SOLVECRAFT_*` variables are no longer read. A **Python wheel** ships the CLI: `uvx solidcraft mcp`.

CLI asset re-measured: `solidcraft-cli-0.51.1-macos-universal.zip`, 213,363,031 bytes, SHA256SUMS line `ee698e20…`.

## Earlier rounds
## 2026-11-15b — CLI availability and install

Round v2.1.0: every ArtCraft skill must teach an agent to find the headless CLI and install it when
the launcher's app install did not include one. SolidCraft is one of the five apps whose bundle
**does** carry the CLI — `/Applications/SolidCraft.app/Contents/MacOS/solidcraft-cli` exists and
prints `solidcraft-cli 0.42.0` (verified 2026-11-15) — so the new *Getting the CLI* block in
`## How to operate` prefers the bundle copy and only downloads
`solidcraft-cli-0.42.0-macos-universal.zip` (150.9 MB, SHA-256 `c50be996…`, the CLI-zip line of the
release's 48-line `SHA256SUMS.txt`) on a machine without the app. The old sentence that said
package installs and the app's Help ▸ Install solidcraft-cli put it on `PATH` was wrong for a
launcher install and was replaced. No download was run for SolidCraft; the round's end-to-end
proof used MaterialCraft's smaller asset. No pin, count, section heading or audit-basis line
changed.

## 2026-11-15 — re-pin to v0.42.0

Re-pinned: v0.41.0 (`3c8efdb51952ed9a5f3ebc722c2bad1454fe6d80`) -> **v0.42.0**
(`1b1e940cc48e4d1d5d01971a4be20e2e55647066`, "Merge main into release for 0.42.0", 2026-11-14), inspected 2026-11-15.
The installed bundle was auto-updated by the launcher and matches: `/Applications/SolidCraft.app`
is `CFBundleShortVersionString` 0.42.0, `CFBundleIdentifier` `io.tangencylabs.solidcraft`, and its
binaries print `solidcraft 0.42.0` and `solidcraft-cli 0.42.0`. The pin was verified with
`git rev-parse HEAD` in the read-only checkout; the checkout is the single commit of the tag.

## New in v0.42.0

- **Signed design provenance.** A design container may now carry one additive entry,
  `provenance/log.cbor`: a bounded chain of signed records over the design's authoritative
  content (`document.json`, `container.json`, every other non-derived entry), each record a
  CBOR manifest signed as a COSE_Sign1 message (Ed25519) or an OpenPGP detached signature with
  the signer's transferable public key (`crates/io/src/design/provenance.rs`;
  `docs/formats/cose-provenance.md`). Records chain by SHA-256 of the previous record's bytes, so
  removing, reordering or rewriting a record with a successor breaks the chain; the newest record
  names the oldest one, so truncation is a signed fact. Each signed save appends a record; the
  envelope is bounded (8 MiB, 64 records of 4 MiB, 10,000 signed parts, 4 KiB text fields) and
  drops the oldest records when full. Not signed: `cache/`, previews, thumbnails, the
  `provenance/` entry itself, the ZIP directory. Provenance is tamper-evidence, not identity.
- **Three new file commands and a sign path on save.** `file.verify` reports
  `unsigned`/`valid`/`not_covered`/`invalid`/`unsupported` with the chain
  (`crates/engine/src/cmd/file.rs`); `file.gpg_keys` lists the GnuPG secret keys a save can sign
  with, desktop only (`crates/engine/src/gpg.rs`); `file.save` takes `sign` and `signing_key`
  (container only, app's own Save only — a script or agent is refused, and the refusal was read
  live from the shipped CLI) and replies with `signature`. `doc.open` takes `verify` and reports
  the design's `signature`. Preferences ▸ Security carries the trust model (`crates/ui-egui/src/prefs.rs`,
  `crates/ui-egui/src/prefs/security.rs`; `docs/control-protocol.md` prefs list): `sign_saved_designs` (false),
  `signing_key` (empty: GnuPG's default), `trusted_signing_keys` (empty: only these show as verified, any
  other valid signature in grey with its fingerprint) and `verify_opened_designs` (false: verify on open
  instead of on request).
- **KiCad PCB import.** A twentieth format-registry row, `kicad` (`kicad_pcb`, `kicad_pro`;
  import only) with a reader written from KiCad's documented s-expression format
  (`crates/io/src/kicad_in.rs`; `docs/kicad-import.md`). The board substrate comes in as a B-rep
  solid by default, with drilled holes cut; footprint 3D models (STEP/VRML, colours kept), copper
  as a flat overlay or as 0.035 mm solids, silkscreen and text are options, and
  `doc.open` accepts `thickness`, `components`, `copper`, `silkscreen`, `color`, `representation`.
  The board is built once at import; the design stores solids and meshes, so it reopens without
  the board file.
- **Five new command ids (642 -> 647, none removed):** `file.verify`, `file.gpg_keys`,
  `sketch.insert_airfoil` (`crates/engine/src/cmd/sketch_import.rs`: Selig/Lednicer `.dat`
  coordinates to one fit-point spline, chord/pivot/angle/flip/tolerance, trailing-edge gap
  reported), `solid.cell_grid` (`crates/engine/src/cmd/cell_grid.rs`: hexagonal/square/triangle/
  circle/polygon cells cut as a field, at most 250 cells, `clip`, `direction`, keep-out loops;
  not for sheet metal), `view.origin_axes_across_view`.
- **Design format 55 -> 57.** Format 56 is folded from five change files
  (`crates/doc/src/format/v56/cell-grid-feature.rs`, `frame-member-locate.rs`,
  `frame-standard-sizes.rs`, `occurrence-move-expressions.rs`, `pattern-names-by-source.rs`), and
  57 is those plus two pending changes (`extrude-to-object-keeps-picked-placements`,
  `plane-at-angle-follows-named-axis`). A probe save writes `"format": "solidcraft/57"` with a
  `format_pending` list naming both.
- **Measurements are exact for B-rep bodies.** Volume, area, centre of mass and box now come from
  SMLib's mass properties (`crates/kernel/src/measure.rs` `measure_mass`; the probe replies
  `measured_by: "smlib"`), where v0.41.0 measured them from a tessellation at a chord tolerance
  (`crates/kernel/src/body.rs` `volume_at` took a tolerance and meshed). Mesh bodies still measure
  from their triangles. This retires the previous skill's "mass properties come from fine
  tessellation" limitation.
- **Agent-surface changes.** MCP tool schemas no longer use JSON-Schema `type` unions; they are
  `anyOf`, because Moonshot refused every tool whose argument had two types and Gemini refused
  the list form (`crates/mcp/src/tools.rs`; the 22 tool names are unchanged).
  `view.pick` is documented as a control-channel method handled by the app: it is not a registry
  command and is unavailable in headless MCP. Two CLI flags are new: `--require-allow-path`
  (with `mcp`: refuse to start when every `--allow-path` folder is missing or unusable) and
  `--script-relative` (with `run`: command file paths come from the positional script's folder).
  A `--allow-path` folder that cannot be used is now reported instead of dropped.
- **Library and docs:** new dependency-free crate `display-units` (mm/cm/m/in/ft formatting,
  `crates/display-units/src/lib.rs`) takes the workspace from 32 to 33 crates, and
  `docs/kicad-import.md` takes the docs pages from 139 to 140.

## Corrected / re-measured

- **Commands 642 -> 647** (+5, none removed; the five ids above). `surface.fillet` is still the
  only planned id (`planned: "769"` in the CLI's JSON; it also reports
  `disabled_reason: "not supported yet (issue #769)"`). **`docs/features.md` is now one row
  behind** instead of six: it lists 646 ids and lacks only `sketch.insert_airfoil` (v0.41.0: 636
  rows, six missing). The installed CLI's `commands` output remains the authority.
- **Typed schemas 572/642 -> 612/647.** 612 commands describe both input and output JSON Schema;
  35 describe neither (was 70), one of them the planned `surface.fillet`. The exemption list
  `crates/engine/src/schema/unconverted.txt` is down to 16 ids (17 at v0.41.0; `sheet.export_dxf`
  gained its contract) — the previous round's "21 exempted ids" was a miscount. The coverage test
  still only warns (`SCHEMA_RULE_STRICT: bool = false`, `crates/engine/src/schema/coverage_tests.rs`).
- **Design format 55 -> 57**, verified by saving a probe design with the shipped CLI and reading
  `document.json` (`format`, `format_pending`). Reading a newer file still warns and keeps what
  the build cannot read (`crates/format/src/newer.rs`).
- **Format registry 19 -> 20 rows** (`kicad`); IGES still exports through `file.export` (the row
  carries the export, the command's `format` enum does not name it — export by `.igs`/`.iges`
  extension). **Crates 32 -> 33**, **docs pages 139 -> 140**.
- **Unchanged counts, re-measured:** MCP tools 22 (identical name set), MCP protocol revisions
  2025-06-18 / 2025-03-26 / 2024-11-05, CLI verbs 19 listed + 5 unlisted, control-channel
  documented methods/commands 82 (identical name set), in-repo agent skills 19 / embedded 5,
  oracle 90/90 (69 analytic, 21 FreeCAD), control port 27878 (next free up to 27893) with the
  channel off on a new install, `agent_off_thread: true`, plugin surface (four `plugin.*`
  commands, WIT `craft:plugin@0.1.0`).
- **Drift still standing at v0.42.0:** `README.md` and `docs/capabilities.md` say "75 of 76"
  reference parts where `docs/oracle.md` says 90/90 and still carries the case-95 replay note;
  `docs/control-protocol.md`'s launch table still calls the control channel "on (the default)"
  while its own prose and `crates/ui-egui/src/prefs.rs` say off; `docs/mcp.md` still lists
  `solidcraft-reporting` where the embedded set has `solidcraft-sheetmetal` (and now also documents
  `view.pick`, which is not a command); `docs/rfcs/0002-plugins.md` still says "No plugin runs"
  while the plugin runtime ships.

## Method

- Pinned the read-only checkout with `git rev-parse HEAD` (equals the release commit) and read the
  installed bundle's `--version` strings; the GUI was never launched, nothing in the checkout was
  modified.
- Counted commands from the installed `solidcraft-cli 0.42.0` (`commands` parsed as JSON: 647
  unique ids, one with a `planned` field). Derived the delta by extracting dotted id literals from
  `crates/engine/src/**/*.rs` in both tags: the extraction reproduces exactly 642 ids in the
  v0.41.0 tree (the v0.41.0 live count) and 647 in the v0.42.0 tree, so the five new ids are the
  whole delta and none was removed.
- Counted typed contracts by calling MCP `describe_command` for all 647 ids in one headless
  `solidcraft-cli mcp --headless` session (612 with both `input` and `output`, 35 with neither);
  counted the tool list from the same session's `tools/list` and from `crates/mcp/src/tools.rs`.
- Diffed the two source trees (v0.41.0 fetched as a tarball, not into the checkout) for: command
  ids, MCP tool names and schemas, CLI verbs and flags, control-protocol method tables, format
  registry rows, skills, crates, docs pages, preferences defaults, kernel measurement code,
  workspace members and the plugin WIT contract.
- Probed the shipped CLI for behaviour that prose cannot settle: `commands`, `--help`, `exec`,
  `run --save` (container + format number), `run --out` (plain JSON), `eval` (measured volume and
  area with `measured_by`), `file.verify` on an unsigned design, and a scripted `file.save` with
  `sign: true` (refused, quoted in `evidence.md`).

## Unchanged

- One command registry is still the API for the desktop app, browser app, CLI, control channel,
  MCP and plugins; sketch commands still return stable `created:` ids; expressions still accept
  parameters and units; the native design is still a `.sc` ZIP container with
  `container.json` + `document.json` + content-addressed `blobs/`, and `.solidcraft`/`.solvecraft`
  still open under their own names; render jobs still run through
  `render.preflight/start/status/cancel/export`; the artefact format set is the same rows plus
  `kicad`; the kernel is still the vendored `solidcore`; independent clean-room status and
  MIT OR Apache-2.0 licensing are unchanged.
- Drawings still have no app or command path (`.scdwg` reader/writer only, the drawings milestone
  still unmerged), and there is still no CAM.
- This skill ships no `references/` directory, because v0.41.0 shipped none: there was nothing to
  preserve and no new automation surface that needed its own file.

## Known gap in this round

- No GUI run and no part built end-to-end beyond the format/measurement probes: capability prose
  comes from the source diff, the shipped CLI's own registry and command replies, and the repo's
  documentation. The oracle report was read, not replayed.
- KiCad import is source- and doc-derived: this tree carries no `.kicad_pcb` fixture, so no board
  was imported. Signing was verified only from the refusing side (an agent cannot sign); no
  signed design was produced, so the verification path (`valid`, `not_covered`, `truncated`) is
  read from `crates/io/src/design/provenance.rs` and `docs/formats/cose-provenance.md`.
- No plugin package was installed or run; the plugin section is unchanged from v0.41.0 after
  re-reading `docs/plugins.md`, `docs/plugin-runtime.md` and the engine's plugin modules.

# SolidCraft — round 2026-11-14 changes

Re-pinned: v0.40.1 (`0c5292285a7e9331a780c11a2d55f22d8e1c9118`) -> v0.41.0
(`3c8efdb51952ed9a5f3ebc722c2bad1454fe6d80`, "Release 0.41.0" 2026-11-13; installed
`solidcraft 0.41.0` / `solidcraft-cli 0.41.0`).

## New in v0.41.0

- **Plugins (experimental).** Two new crates, `craft-plugin` (WIT contract, manifest, permissions,
  typed errors) and `craft-plugin-wasm` (Wasmtime, fuel/memory/stack limits, no WASI or network),
  run WebAssembly components through the same command registry (WIT `craft:plugin@0.1.0`,
  capability `commands@0.1`). Four commands: `plugin.inspect` (folder -> manifest + SHA-256 approval
  over manifest and component bytes, no code runs), `plugin.install` (zip, safe paths, size caps, no
  code runs), `plugin.list`, `plugin.run` (exact approval hash, one entry, params; one undo step,
  failed calls roll back). Plugin data lives in the design container under `plugins/<plugin-id>/`
  (<=1024 files, kept without the plugin; `storage` capability later). Over the running desktop,
  `plugin.run` is refused inside `engine.batch`/`engine.script`; MCP and control keep their file
  scopes, so a package folder needs `--allow-path`. Agent chat asks before executing external plugin
  code. New preferences `plugin_max_fuel` / `plugin_max_memory_mib`; new global CLI flag
  `--plugin-limits FILE.json` (user ceilings 100000000000 fuel / 128 MiB; per-invocation defaults
  10,000,000 / 64 MiB).
- **Kernel repair, not kernel change.** Fillet/chamfer on near-tangent sharp corners is mitred
  instead of failing (0.30.1 behaviour 0.40 lost); fillet/chamfer/shell/edge selection share one 2°
  tangent chain; STEP **export no longer writes solids inside out**; STEP import keeps faces that
  wrap a cone or sphere and tiny rounds; sheet-metal folds across tabs stay single faces; lofts with
  shared end sketches, thin-profile sweeps round sharp corners, skew-line revolves, Through All and
  tangent-profile merges build correctly. Failures now say why instead of "status 1001".
- **New model surface (no new area, +8 ids total):** `sketch.spline.handles`, `sketch.spline.reset_handles`,
  `model.mesh` (read-only evaluated mesh, tolerance default 0.05 mm, <=8192 vertices / 16384
  triangles), the four `plugin.*` commands, and `file.import_cache_clear`. `solid.move` takes
  `matrix` (rigid 3x4/4x4) and `origin`; `solid.split_face` takes `loops`; `solid.split_body` accepts
  a closed surface; `construct.*`/sketch/joint placement accept snap points; `file.export` takes
  `lay_on_print_faces`; GLB export keeps an assembly's named movable nodes; ISO thread sizes M3.5,
  M7, M33, M39, M45 are known; contour flanges accept tangent arcs; assemblies gain a Constrain
  dialog over the existing joint commands.
- **Defaults:** `agent_off_thread` flips `false -> true` (`crates/ui-egui/src/prefs.rs`; an existing
  saved off stays off, a pre-file follows the new default), so slow agent commands compute beside
  the window on new installs and each waiting command is its own cancellable operations row.
  Saves show progress and can be cancelled until the file is replaced. Design and Render share one
  docking system; saved layouts still work.
- **Packaging:** macOS still Developer ID + notarized; Windows builds now carry SignPath-provided
  signing, with a SmartScreen warning possible until the production certificate lands (`README.md`).

## Corrected / re-measured

- **Commands 634 -> 642** (+8, none removed): `plugin.inspect`, `plugin.install`, `plugin.list`,
  `plugin.run`, `model.mesh`, `file.import_cache_clear`, `sketch.spline.handles`,
  `sketch.spline.reset_handles`; `surface.fillet` is still the only planned id (CLI JSON
  `planned: "769"`). **`docs/features.md` is now stale**: it has 636 rows and lacks the six new
  non-sketch ids, where at v0.40.1 the page agreed with the registry row for row. The installed
  CLI's `commands` output remains the authority.
- **Typed schemas 561/634 -> 572/642**; 70 commands describe neither (was 73), one planned. The
  repo's coverage test still only warns (`SCHEMA_RULE_STRICT: bool = false`).
- **Design format 54 -> 55** (`crates/doc/src/format/v55`; probe: build a box, `run --save box.sc`,
  `document.json` says `"format": "solidcraft/55"`). Format 55 records rounds by definition,
  snap-point construction geometry, a Move rotation origin, dragged spline tangent handles, Split
  Face loops, projected-vertex names and plugin data. 0.40.x opens it with a warning; 0.30.1 refuses
  it. `--out x.sc` on `run` writes plain JSON (`file.export`), not the container — use `--save` for
  a `.sc`.
- **Crates 30 -> 32** (`craft-plugin`, `craft-plugin-wasm`); **docs pages 137 -> 139**
  (`plugin-runtime.md`, `plugin-test-guide.md`).
- **Unchanged counts, re-measured:** MCP tools 22, CLI verbs 19 + 5, control methods/commands 82
  (identical name set; doc diff is wording), format-registry rows 19, in-repo agent skills 19 /
  embedded 5, oracle 90/90 (69 analytic, 21 FreeCAD). Control channel still off by default (port
  27878, next free up to 27893). `README.md`/`docs/capabilities.md` still say "75 of 76".
- **New drift recorded:** `docs/features.md` six behind; the control-protocol launch table still
  says the channel is "on (the default)" and that old preference files load it on (the test says
  otherwise); `docs/mcp.md` still lists `solidcraft-reporting`; the `skill_reference` description
  still lists four skills; `docs/oracle.md` still carries the case-95 replay note.

## Method

- The local clone was stale at v0.29.0 and `git fetch` hung, so the audit used the GitHub
  release tarballs for both tags
  (`codeload` at `3c8efdb…` and `0c529228…`), plus the installed bundle. Tag -> commit came from
  the GitHub ref API and the release notes' `target_commitish`.
- Counted commands and read the new command contracts from the installed
  `solidcraft-cli 0.41.0` (`commands`, `exec`, `--help`); compared id sets against the v0.40.1
  `docs/features.md`.
- Counted typed contracts by calling MCP `describe_command` for all 642 ids in one headless
  `solidcraft-cli mcp --headless` session; counted MCP tools from live `tools/list` and from
  `crates/mcp/src/tools.rs`.
- Verified the design format by saving a probe design (`--save`) and reading `document.json`.
- Diffed the two source trees for commands, MCP tools, CLI verbs, control method tables, format
  rows, skills, crates, docs pages, prefs defaults, plugin docs and the release notes' fixed/new
  list. Per-surface method and the drift table are in `evidence.md`.

## Unchanged

- One command registry remains the API for every surface; sketch commands still return stable
  `created:` ids; expressions still accept parameters and units; the native design is still `.sc`
  (legacy `.solidcraft`/`.solvecraft`, plain `.json` still read/written); render jobs still run
  through `render.preflight/start/status/cancel/export`; the artefact format set is the same 19
  registry rows; the kernel is still the vendored `solidcore`; independent clean-room status and
  MIT OR Apache-2.0 licensing are unchanged.

## Known gap in this round

- No GUI or kernel run: capability prose comes from source, the installed CLI's registry output,
  release notes and repo docs. No part was built end-to-end beyond the format probe, and the
  oracle report was read, not replayed.
- No plugin package was installed or run; the plugin section is derived from `docs/plugins.md`,
  `docs/plugin-runtime.md`, the engine's `plugin` modules and the CLI's `commands` output.
- Drawings and CAM are still not implemented; `.scdwg` has a reader/writer but no app/command path.
- `docs/` stale statements are recorded as drift in `evidence.md` rather than treated as fact.

# SolidCraft — round 2026-11-12 changes

Re-pinned: v0.30.1 (`8e2b0cd60d14b4152b12b8f1fdb2bcfdcd8c52f4`) -> v0.40.1
(`0c5292285a7e9331a780c11a2d55f22d8e1c9118`, installed `solidcraft 0.40.1`).

## Corrected / re-measured

- **Commands 570 -> 634** (64 new ids, none removed). The old skill mixed two methods and quoted
  554 (string literals in code) against 571 rows in `docs/features.md` (the v0.30.1 file actually
  has 570); at this tag the installed CLI's `commands` output, `docs/features.md` and the registry
  all agree on **634 ids**, of which exactly one is planned (`surface.fillet`, issue #769). 30 of
  the new ids are `panel.*`/`layout.*`.
- **MCP tools 21 -> 22**: `cancel` is the only addition. Typed input/output contracts are described
  for 561 of 634 commands; 73 describe neither, including the one planned command. The repo's
  coverage test only warns (`SCHEMA_RULE_STRICT: bool = false`) and exempts 18 old commands in
  `crates/engine/src/schema/unconverted.txt`.
- **The control channel is no longer on by default.** At v0.30.1 the preference was
  `agent_control: bool = true` with the test `agent_control_is_on_unless_saved_off`; at v0.40.1 it
  is `false` with `agent_control_is_off_unless_saved_on` (`crates/ui-egui/src/prefs.rs`). A new
  install listens on nothing until the user turns on Preferences ▸ Assistant ▸ Agents through MCP ▸
  "Let AI agents connect", or the app is launched with `--control PORT`. `docs/control-protocol.md`
  still says "on (the default)" — stale against code and against `docs/mcp.md`.
- **Control protocol 46 -> 82** documented methods/commands (+36, none removed): 25 `panel.*`,
  5 `layout.*`, `ui.operations`, `ui.recover`, `document.export`, `document.import`,
  `document.saved`, `mcp.options`, etc.
- **CLI verbs: 18 listed + 5 unlisted -> 19 + 5.** `kernel-cases` is the only new verb. The old
  skill's "16 listed + 6 unlisted" was wrong at both tags. Two bad examples in the old skill are
  fixed: `snapshot` accepts `--out`, not `-o`; `oracle` needs explicit case directories and does
  not replay anything with no arguments.
- **Design format 48 -> 54** (`crates/doc/src/format/v49` … `v54`; the last saves a box placed by
  its centre). Drawings keep their own family at format 1.
- **Format registry 18 -> 19 rows**: GLB export now has its own row (`glb`), separate from the
  import-only glTF row.
- **In-repo agent skills 17 -> 19**: `solidcraft-layers` and `solidcraft-sheetmetal` are new. The
  binary embeds **five** (`modeling`, `editing`, `checking`, `mechanisms`, `sheetmetal`), not four;
  `docs/mcp.md` lists `reporting` instead of `sheetmetal`, and the `skill_reference` tool
  description lists only four — both are text drift, the table in
  `crates/mcp/src/skill_reference.rs` is authoritative.
- **Workspace crates 14 -> 30.** The kernel is now the vendored `solidcore` (the Rust port of
  NVIDIA's SMLib, Apache-2.0) behind `crates/smlib`; `truck-*` left the dependency graph. Shared
  front-end crates (`ui-kit`, `look`, `theme`, `viewport*`, `mcp-server`, `control*`, `color`,
  `format`, `dynamics`, `profile`) are new.
- **Docs pages 119 -> 137.** Oracle stays **90/90** (69 analytic, 21 FreeCAD) but `docs/oracle.md`
  now carries a validation note that case 95's centre-of-mass reference was corrected after the
  run and needs a replay. `README.md` and `docs/capabilities.md` still say "75 of 76".
- **Baseline errors removed:** the old Sources section pinned tag v0.30.1 while the installed
  bundle was 0.29.0; the audit basis now names one tag, one commit and one installed version.

## Method

- Pinned the checkout with `git rev-parse HEAD` (equals the release commit) and read the installed
  bundle's `--version` strings (`solidcraft 0.40.1`, `solidcraft-cli 0.40.1`); the GUI was never
  launched.
- Counted commands from the installed CLI: `solidcraft-cli commands` parsed as JSON gives 634
  unique ids, cross-checked against 634 table rows in `docs/features.md` and against the source
  registries in `crates/engine/src/cmd/` (588 literal `CommandSpec::new("…")` ids plus 46 ids built
  by `variant!`, `planned!` and table-driven constructors).
- Counted MCP tools by extracting the first string argument of every `tool(...)` entry in
  `crates/mcp/src/tools.rs` (22 unique names), and confirmed the same set against `docs/mcp.md`.
- Counted typed command contracts by calling MCP `describe_command` for all 634 ids in one headless
  session and counting non-null `input` and `output`: 561 have both, 73 have neither (one is the
  planned command).
- Counted control methods/commands from the tables in `docs/control-protocol.md` (82 unique
  backticked ids; 36 more than the v0.30.1 copy of the same file).
- Counted CLI verbs from the `COMMANDS` table in `apps/solidcraft-cli/src/main.rs` (19 `listed:
  true`, 5 `listed: false`).
- Counted format rows by parsing the `FORMATS` static in `crates/io/src/formats.rs` (19 `id:`
  entries) and read each row's import/export capabilities from the same table.
- Counted skills from the folders under `skills/` (19) and from the `Skill` table in
  `crates/mcp/src/skill_reference.rs` (5 embedded).
- Counted crates from the folders under `crates/` (30) and from the workspace dependency list in
  `Cargo.toml`.
- Diffed id sets between `v0.30.1` and `HEAD` with `git show`/`git diff` (the shallow checkout
  holds both commits): 64 command ids added, 0 removed; 1 MCP tool added, 0 removed; 36 control
  methods/commands added, 0 removed; 2 skills added; 1 CLI verb added.

## Unchanged

- The command registry is still the API for the desktop app, web app, CLI, control channel and MCP;
  every command still has one dotted id, and the same ids run everywhere.
- Sketch commands still return `created: {points, curves, constraints, dimensions}` with stable,
  never-reused ids (71 command parameter docs carry the note; the `created_doc!` macro in
  `crates/engine/src/cmd/mod.rs`).
- The native design extension is still `.sc`, with `.solidcraft` and `.solvecraft` accepted as
  legacy names and plain `.json` designs still read and written.
- Rendering still runs through asynchronous `render.preflight/start/status/cancel/export` jobs.
- The oracle set is unchanged at v0.40.1: 90 reference parts with 69 analytic and 21 FreeCAD-derived
  expectations.
- The artefact format set is unchanged at v0.40.1 apart from GLB gaining its own export row:
  STEP/IGES import and export, FreeCAD and Rhino import, STL/3MF/OBJ/GLB export and
  STL/3MF/OBJ/glTF import, PLY/XYZ/PTS point clouds, URDF export, DXF sketch import and
  current-view DXF export, SVG sketch import.
- Independent clean-room status, MIT OR Apache-2.0 licensing, and the macOS signed/notarized vs
  Windows unsigned packaging split are unchanged (`README.md`, `NOTICE`, `DISCLAIMER.md`).

## Known gap in this round

- No GUI or kernel run: the capability prose is re-derived from code, the installed CLI's own
  registry output and the repo's documentation, but no part was built end-to-end in this round,
  and the oracle report was read, not replayed.
- The 0.40.0 kernel/mesher/STEP-reader replacement is described from the dependency graph, crate
  layout and vendored `solidcore` tree; its geometric consequences are not independently tested
  here.
- The drawings surface is not usable: `.scdwg` has a document model and reader/writer, but no app
  or command path opens one; the Insert Drawing dialog places SVG and DXF on a sketch, not
  `.scdwg`. `ROADMAP.md` still lists the drawings milestone as unmerged.
- `docs/` contains several stale statements (control default, skill list, "75 of 76" oracle,
  drawings, SMLib "not in releases"); they are recorded as drift in `evidence.md` rather than
  treated as fact.
