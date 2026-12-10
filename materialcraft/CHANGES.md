# MaterialCraft — skill change log

## 2026-12-10 — re-pin to v0.5.0

Re-pinned **v0.4.1** (`65f7bfd3e5f40d695d03162285879f0f8079ff6c`) → **v0.5.0**
(`c913d46dd0d04061be13b885212dc366e6a89123`); the installed bundle's GUI binary prints
`MaterialCraft 0.5.0 (c913d46 2026-12-07)` and its bundled CLI prints
`materialcraft-cli 0.5.0 (c913d46 2026-12-07)`, so bundle and tag match. Delta measured from
`git diff --shortstat v0.4.1 HEAD` — **1 390 files, +106 237 / −18 037** (the compare API reports
1 113 commits but caps its file list at 300).

### Corrected / re-measured

- **The CLI ships inside the app.** The v0.4.1 skill said the bundle held only the GUI binary and a
  launcher-only install had no CLI. v0.5.0 packs `materialcraft-cli` at
  `MaterialCraft.app/Contents/MacOS/materialcraft-cli`; *Getting the CLI* now checks `PATH`, then
  copies the bundle binary into `~/.local/bin` (verified), and only falls back to the release zip
  (`materialcraft-cli-0.5.0-macos-universal.zip`, 58 554 220 bytes, SHA-256 `8eb943f4…`).
- **The agent surface changed shape.** Plain `materialcraft-cli mcp` drives the **open window** with
  no port/token in the client config; the window publishes `agent-connection.json`, serves only the
  agent folders (`Documents/ArtCraft/Agents/MaterialCraft` by default) and is gated by
  Preferences ▸ AI Agents (or the Launcher's AI-MCP switch). A new `agent_folders` MCP tool names
  the folders. `--bridge` is deprecated. MCP tools: **20 → 21**; CLI subcommands: **11 → 12**
  (`publish`). `AGENTS-IMPACT` is recorded at the top of `evidence.md`.
- **Control auth tightened.** Desktop token must be 64 hexadecimal characters (was 16–1024
  printable ASCII), the framework's `auth.challenge` proof handshake is available, unsafe token
  files (symlink, non-regular, foreign owner, group/other access) are refused, the app's request
  line is capped at 1 MiB, connections at 16, idle close at 30 s, reply timeout at 60 s. Headless
  `serve` keeps 16–1024 tokens and the 8 MiB transport cap.
- **Command registry: 119 → 137 ids over 43 modules** (was 37). +18, none removed: `file.saveAll`,
  `graph.grid.size`, `library.cache.clear`, `library.cache.configure`, `material.cook`,
  `material.info`, `view.2d.copyImage`, and eleven `view.3d.*` camera/light/state/geometry/render
  ids. Namespaces: graph 66, view 20, file 14, edit 13, library 8, folder 5, package 3, explorer 3,
  session 3, material 2. `references/commands.md` regenerated from the live registry.
- **`.mcmat` is version 3 and procedural.** The old "v2 + cooked maps + source.sbs" description was
  wrong for this release. `publish` (new), `file.exportMaterial` and `material.export` write a ZIP
  with `material.json` `{"version":3}`, DEFLATE `source.sbs` and `resources/`; there are **no
  cooked maps**, and consumers re-cook. v1/v2 archives are rejected. `info`/`cook`/`export`/`render`
  accept a `.mcmat` directly. Verified by publishing, unzipping and re-cooking.
- **MaterialX OpenPBR export landed.** `export --profile materialx` writes `material.mtlx` plus
  baked textures (EXR in the smoke test), honours `displacementScale` and normal convention. The
  Export window's MaterialX and MCMAT tabs are implemented, not stubs; only DDS remains planned.
- **Library counts replaced.** Instead of "171 functions" as the whole library: **549 SBS
  packages, 954 function definitions, 1 025 processing graphs and 869 addable `library.tree`
  entries** across 14 top categories. `functions.sbs` still holds 171 functions / 2 334 nodes, and
  `library.functions` returns all 954. Bundled PBR materials cook (`bricks_001.sbs` smoke test).
- **3D view: 7 → 13 scenes**, two point lights plus ambient (the old "no custom light rigs" line is
  deleted), nine shaders, shadows, AO, alpha transparency/alpha view, viewpoints, saved view state,
  Save Render (PNG/EXR/TGA) and OBJ geometry export. Still a CPU renderer; no GPU path tracer.
- **Two false limitations corrected**: the Shortcuts list is read-only but node-creation keys are
  remappable in Preferences ▸ Shortcuts; mesh-based generator graphs *are* in the library and cook
  from image inputs, but MaterialCraft still does not bake mesh maps from a mesh.
- **Export size floor corrected**: code clamps sizes to powers of two in **1..8192**, not 16..8192
  as the help text says; `info` lists supported sizes from 1.
- **Usages**: the fixed "9 map usages" line became the 48-entry SBS component-usage table (47 named
  + `any` at index 9), which is what documents store; `.mcmat` v3 carries the selected graph, not a
  fixed nine-map bake.
- **Headless automation is stricter**: `command.run` refuses every `file.*` command and any host
  path (not only path-taking `file.*`), and reads are capped at 2 GiB. Documented in the limitations
  and agent sections.
- **2D/editing additions** documented: 2D view node picking/channels/histogram/UV/sampler, Levels
  histogram editor, wire selection/delete/swap/reroute, group undo, 4K previews.
- **Doc drift updated**: `docs/atomic-workflow.md` (`.mcraft`, `.mcmat` v2),
  `docs/file-format-parity.md` (cooked-map manifest), `ROADMAP.md`/`node-catalog-parity.md`
  (25 + 4 taxonomy), export help (16 px), `docs/gaps.md` (English only, 227 nodes, signed release,
  mesh generators).
- Frontmatter `description` retuned to **928 characters** (cap 950), keeping the trigger terms and
  adding MCMAT v3/MaterialX/publish. `agents/openai.yaml` short description now names procedural
  MCMAT v3 and MaterialX.
- `evidence.md` rebuilt: START/END live probes, old-vs-new count table with method, 27-row claim
  table, release-notes summary, smoke tests (SBS/`.mcraft`/`.mcmat` v3/MaterialX/PBR cook) and drift.

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps `description` at
1,024 characters (ZCode, and some other agents) loads all 19 skills instead of dropping the
over-limit ones. Measured with folded-YAML semantics, every description now sits between 891 and
950 characters; the trigger content (file formats, CLI/MCP/control-channel terms, job phrases) was
kept and the enumerations were compressed — the cut detail lives in the `SKILL.md` bodies, which did
not change. `pdfcraft`'s description was already under the cap and is untouched.

## 2026-11-15b — CLI availability and install

Round v2.1.0: every ArtCraft skill must teach an agent to find the headless CLI and install it when
the launcher's app install did not include one. MaterialCraft's bundle then held only
`MaterialCraft` — `find "/Applications/MaterialCraft.app" -name 'materialcraft-cli'` returned nothing
(verified 2026-11-15) — and the CLI was a separate release asset
(`materialcraft-cli-0.4.1-macos-universal.zip`, 11.9 MB, SHA-256 `bcf0e871…`), so a launcher-only
install had no `materialcraft-cli` at all. `## How to operate` gained the canonical *Getting the
CLI* block (PATH check → bundle check → download → `SHA256SUMS.txt` checksum → unzip →
`install -m 0755` into `~/.local/bin` → `--version`). v0.5.0 keeps the section but flips the bundle
step from "empty" to "copy the bundled binary"; the release asset is now the fallback.

## 2026-11-12 — re-pin to v0.4.1

Re-pinned **v0.2.0** (`a1bbd4a83f62365d90f085e5f1ad61410f9cf11c`) → **v0.4.1**
(`65f7bfd3e5f40d695d03162285879f0f8079ff6c`); the installed bundle's own binary printed
`MaterialCraft 0.4.1 (65f7bfd 2026-11-12)` and `git rev-parse HEAD` in the pinned checkout matched
the tag commit. Delta measured from `git diff v0.2.0..HEAD` — **434 files, +28 465 / −3 661**. That
round established: `.mcraft` as a one-root-SBS ZIP; 119 command ids over 37 modules; 29 catalog
entries after `motion_blur` was deleted; 7 export formats (TIFF import-only); 17 image extensions;
171 bundled functions / 2 334 nodes; multi-package sessions and linked graph instances; Explorer
folders/resources; configurable undo; `.mcmat` **v2** with cooked maps; a signed, notarized bundle;
and the token-authenticated control channel.

## Method

Read-only: `git show`, `git diff`, `git rev-parse`, code parses, GitHub release/compare API, and the
installed bundle's `--version`/`--help` plus headless CLI commands. No GUI launch, no build, no test
run beyond the headless smoke round-trip. Counts and their commands are in `evidence.md`; the live
CLI was the cross-check for the registry, nodes, library tree/functions, MCP tools and RPC methods.
