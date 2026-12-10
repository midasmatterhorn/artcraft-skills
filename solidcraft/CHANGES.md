# 2026-12-10 — v0.55.0 -> v0.60.1

Re-pinned: v0.55.0 (`021f71592a29056834e713a49926b41980b15825`) → **v0.60.1**
(`17e13cd392b799721afaeaba5286c18bff01d9ea`, "Merge main into release for 0.60.1", 2026-12-10;
released 2026-12-10T07:18Z). Installed bundle: 0.60.1, `io.tangencylabs.solidcraft`, binaries print
`solidcraft 0.60.1` / `solidcraft-cli 0.60.1`, and MCP `version` reports
`commit 17e13cd392b799721afaeaba5286c18bff01d9ea`, so this round's live counts come from the
0.60.1 bundle. The range is six releases, five minor (0.56.0, 0.57.0, 0.58.0, 0.59.0, 0.60.0,
0.60.1); `git diff --shortstat v0.55.0..HEAD` reports **5 292 files, +689 358 / −678 962**.

**Registry: 1 062 → 1 141 ids (+79, none removed).** The 79 new ids, all absent as quoted literals
from `crates/engine/src` at v0.55.0 and all present in the live registry:

- **Model-based definition (19):** `annotation.begin|cancel|check|choices|finish|list|standard`,
  `annotation.datum.add|delete|edit|inspect`, `annotation.frame.add|delete|edit|inspect`,
  `annotation.plane.add|delete|edit|list` (`docs/rfcs/0025-model-based-definition.md`).
- **Review markups (9):** `markup.add|delete|edit|image|list|reject|reopen|reply|resolve`
  (`docs/review-markups.md`).
- **Named selections (6):** `named_selection.apply|delete|list|rename|save|update`.
- **Cable routes (6):** `route.accept|body|create|delete|edit|list` (beside `route.check`).
- **Part / assembly / drawing files (7):** `component.mirror`, `component.save_part`,
  `component.split_all`, `drawing.open_file`, `drawing.save_file`, `drawing.template.import`,
  `drawing.object.move`.
- **Send to App and export verification (3):** `file.apps`, `file.send_to_app`,
  `file.verify_export`.
- **Weldments (6):** `weld.execution_class`, `weld.export`, `weld.import_points`,
  `weld.size_up_to`, `weld.status`, `weld.symbol.place`.
- **Sheet metal and frames (4):** `sheet.jog`, `sheet.bend_notes.add`, `frame.end_plate`,
  `frame.end_plate.inspect`.
- **Inspection and model (7):** `inspect.thickness`, `inspect.overhang`,
  `inspect.overhang.report`, `inspect.control_net`, `inspect.control_net_check`,
  `model.control_net`, `body.triangle_edges`.
- **Sketch, view, primitive (4):** `sketch.dimension_tolerance`, `sketch.set_color`, `view.review`,
  `solid.wedge`.
- **Assemble mode (3):** `assemble.begin|cancel|finish`.
- **Gears (2):** `gear.insert`, `gear.edit`.
- **Bend notes (3):** `bend_note.delete|list|place`.

1 062 + 79 = 1 141 also proves no id was removed. (The literal diff also reports `solid.cam` as
"gone", but the id is live and built dynamically, so it is not a removal.)

**Typed schemas: 995/1 062 → 1 075/1 141** with both input and output; **64** with neither (52
`drawing.*`, 12 utilities) and **2** with input only (`drawing.create`, `drawing.set`) — the
input-only pair changed from last round. Every one of the 79 new commands ships both schemas.
`crates/engine/src/schema/unconverted.txt` still lists `solid.hole` and `solid.loft`, and the
coverage test still only warns (`SCHEMA_RULE_STRICT: false`,
`crates/engine/tests/unit/schema/coverage_tests.rs`).

**Planned ids: 45 → 44**, all `drawing.*`; 14 are `.planned` placeholders, so **30** are genuinely
unimplemented (31 at v0.55.0). The one that left the list is **`drawing.view.break`**, now
implemented (Break View). Drawings grow **154 → 158** ids and **109 → 114** without a planned
marker.

**MCP: 35 tools, but 9 listed by default** (8 at v0.55.0): `screenshot` moved into `CORE_TOOLS`.
Bridged to the running desktop app for an external client the default listing adds the six
`assistant_*` tools (9 + 6 = 15); headless and the in-app Assistant still list nine
(`crates/mcp/src/server.rs` `Tools::list`, `crates/mcp/src/options.rs`, `docs/mcp.md`). **New
`--step-mode`** (or `SOLIDCRAFT_MCP_STEP_MODE=1`, or the app's own setting when bridged) makes
`execute`, `call_command` and `batch` add a `delta` — bodies added, removed and changed, total
volume change, problems and warnings — unless a call passes `delta: false`
(`crates/mcp/src/step_delta.rs`). MCP HTTP token handling is unchanged.

**Control channel: 104 → 106 methods.** The additions are **`ui.describe`** (a module's settled UI
tree, stable `NodeId`s, desktop host capabilities and translated strings) and **`ui.intent`** (posts
a node activation or a batch to the desktop intent queue and reports per-input outcomes), documented
under "Described UI" (`docs/control-protocol.md`, `crates/control/src/request.rs`). Auth is
unchanged: 32-byte/64-hex token in `control/PORT.token`, `SOLIDCRAFT_CONTROL_TOKEN` (≥32 chars),
`SOLIDCRAFT_CONTROL_DIR`, 16 connections, 16 MiB per line, 60 s/3600 s, loopback only, off on a new
install, port 27878. `control/current.port` is now written atomically (unique temp file, 0600, folder
0700, rename, no symlink traversal) and the default Windows data folder skips `icacls`; token files
keep their restricted permissions (`crates/control/src/auth.rs`). `design.changed` also carries
`in_progress: true` during a sketch drag.

**CLI: still 29 verbs (24 listed + 5 unlisted).** No verb was added or removed. Flag literals went
103 → 108; the real additions are the leading **`--kernel NAME`**, **`--kernel-route SPEC`**,
**`--kernel-fallback solidcore|refuse`** (a kernel-selection seam; shipped builds compile only
solidcore — `backend-occt`/`backend-loopback` are off) and **`--step-mode`** on `mcp`. `--strict`
in the literal set is a source comment, not a flag. `mcp setup` still registers OpenCode, Claude
Desktop, Claude Code and Cursor, with `--live` adding a `solidcraft-live` entry.

**Files: new part, assembly, drawing and template files.** `.scprt` parts, `.scasm` assemblies,
`.scdwg` drawings and `.scdwgt` templates are design/drawing files whose extension is only a label;
`component.save_part` and `component.split_all` move components into their own part files and link
them, and `drawing.save_file` writes a drawing beside its design. **Design format 78 → 86**
(`v23..v86` = 64 folded steps + 22 hand-written; 3 files in `format/v86/`), **drawing format
15 → 22** (`v2..v22` = 21 + base; 3 files in `drawing/format/v22/`), no pending changes. The
format registry grows **26 → 27** rows with the `drawing` row; the new extension constants are
`PART_EXT`, `ASSEMBLY_EXT`, `DRAWING_EXT` and `TEMPLATE_EXT` (`crates/io/src/lib.rs`,
`crates/io/src/formats.rs`).

**Docs and crates.** Workspace crates **58 → 65** (`engine-app`, `engine-cam`, `feature-contact`,
`feature-forms`, `image-orientation`, `kernel-solidcore`, `ui-intent`); top-level docs pages
**167 → 171**; `docs/features.md` still lists **1 002** ids, now **139** short of the registry.
Oracle report still 90/90 (69 analytic, 21 FreeCAD) but the tree now holds **91** case directories
(`96-frame-tower` is not in the generated report) — replay to measure.

**Release downloads changed shape.** The macOS CLI is no longer one universal zip: 0.60.1 ships
`solidcraft-cli-0.60.1-macos-aarch64.zip` (119 554 852 bytes) and
`solidcraft-cli-0.60.1-macos-x86_64.zip` (133 641 492 bytes); the universal DMG remains for updating
0.56-and-older installs.

## Known gap in this round

- No annotation was placed and no STEP PMI export was produced; the PMI claims rest on
  `docs/formats/step-pmi.md`, the command contracts and the RFC.
- Markups, cable routes, thickness/overhang analysis, sheet Jog, Endplate Connector and Assemble
  mode were read from their commands and modules, not exercised.
- Wedge and gear insert were probe-built; no gear was measured or exported.
- No GUI run, no signing, no plugin or generator execution, no KiCad/Gerber import this round.
- The 79-id delta is established by literal absence at v0.55.0 plus the arithmetic; the per-id
  modules named above were spot-checked, not all 79.
