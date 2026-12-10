# MaterialCraft — library, formats and presets index (v0.5.0)

Measured at tag `v0.5.0` (`c913d46dd0d04061be13b885212dc366e6a89123`). Counts are parsed from the
code paths named in each heading and cross-checked with the installed bundled `materialcraft-cli`;
`evidence.md` records the method.

## Main-graph catalog — 29 entries

24 `Atomic nodes` + 5 `Graph items`, from `crates/nodes/src/atomic/catalog.rs::defs()` and the
`ATOMIC` / `GRAPH_ITEMS` constant in each `node(...)` call; `materialcraft-cli nodes` prints the live
split. No SBS-library node has a Rust reimplementation; SBS nodes live in SBS graphs and appear
through `library.tree`.

| id | label | category |
|---|---|---|
| `bitmap` | Bitmap | Atomic nodes |
| `blend` | Blend | Atomic nodes |
| `blur` | Blur | Atomic nodes |
| `channels_shuffle` | Channels shuffle | Atomic nodes |
| `curve` | Curve | Atomic nodes |
| `directional_blur` | Directional blur | Atomic nodes |
| `directional_warp` | Directional warp | Atomic nodes |
| `distance` | Distance | Atomic nodes |
| `emboss` | Emboss | Atomic nodes |
| `fx_map` | FX-Map | Atomic nodes |
| `gradient_dynamic` | Gradient (Dynamic) | Atomic nodes |
| `gradient_map` | Gradient map | Atomic nodes |
| `grayscale_conversion` | Grayscale conversion | Atomic nodes |
| `hsl` | HSL | Atomic nodes |
| `levels` | Levels | Atomic nodes |
| `normal` | Normal | Atomic nodes |
| `pixel_processor` | Pixel processor | Atomic nodes |
| `svg` | SVG | Atomic nodes |
| `sharpen` | Sharpen | Atomic nodes |
| `text` | Text | Atomic nodes |
| `transformation` | Transformation 2D | Atomic nodes |
| `uniform` | Uniform color | Atomic nodes |
| `value_processor` | Value processor | Atomic nodes |
| `warp` | Warp | Atomic nodes |
| `input_color` | Input color | Graph items |
| `input_grayscale` | Input grayscale | Graph items |
| `input_value` | Input value | Graph items |
| `output` | Output | Graph items |
| `dot` | Dot | Graph items |

The repo's `ROADMAP.md` and `docs/node-catalog-parity.md` count 25 primitives + 4 items by
treating Dot/reroute as a primitive; the registry and the live CLI put Dot under `Graph items`
(24 + 5). `motion_blur` has been absent since v0.4.1.

## Function operations — 85

From `crates/nodes/src/function/catalog.rs::FUNCTIONS` (85 entries, 85 unique ids). The category is
the operation menu's group.

| Category | n | ids |
|---|---:|---|
| Constant | 10 | `const_float1` `const_float2` `const_float3` `const_float4` `const_int1` `const_int2` `const_int3` `const_int4` `const_bool` `const_string` |
| Vector | 14 | `vector2` `vector3` `vector4` `swizzle1` `swizzle2` `swizzle3` `swizzle4` `ivector2` `ivector3` `ivector4` `iswizzle1` `iswizzle2` `iswizzle3` `iswizzle4` |
| Variables | 12 | `set` `get_float1` `get_float2` `get_float3` `get_float4` `get_integer1` `get_integer2` `get_integer3` `get_integer4` `get_bool` `get_string` `isdefined` |
| Samplers | 2 | `samplelum` `samplecol` |
| Cast | 8 | `tofloat` `tofloat2` `tofloat3` `tofloat4` `toint1` `toint2` `toint3` `toint4` |
| Operator | 8 | `add` `sub` `mul` `mulscalar` `div` `neg` `mod` `dot` |
| Logical | 3 | `and` `or` `not` |
| Comparison | 6 | `eq` `noteq` `gt` `gteq` `lr` `lreq` |
| Function | 18 | `abs` `floor` `ceil` `cos` `sin` `tan` `atan2` `cartesian` `sqrt` `log` `exp` `log2` `pow2` `pow` `lerp` `min` `max` `rand` |
| Control | 4 | `sequence` `ifelse` `while` `passthrough` |

## Pattern nodes (FX-Map) — 4

`crates/nodes/src/pattern/catalog.rs`; kinds in `crates/core/src/pattern_node_kind.rs::ALL`.

| id | label | role |
|---|---|---|
| `paramset` | Quadrant | root of a new FX-Map |
| `markov2` | Switch | branch switch |
| `addnode` | Iterate | repeat the branch |
| `passthrough` | Dot | vertical pass-through |

Iterative traversal, cycle detection and node/execution budgets apply; a shared child in a DAG is
legal and an exhausted budget is an error (`docs/atomic-workflow.md` "Files and execution").

## Bundled SBS library — 549 packages, 954 functions, 869 entries

The library folder (`assets/sbs`, or `MATERIALCRAFT_SBS_DIR`) is loaded once per process by
`crates/engine/src/node_library.rs`; `library.reload` reads it again. Measured here:

- **549** `.sbs` packages under `assets/sbs/` (including `materials/pbr/`).
- **954** `<function>` definitions across those packages; `assets/sbs/functions.sbs` alone holds
  **171 functions / 2 334 function nodes** (`<function>` / `<paramNode>`). `library.functions` returns
  all 954.
- **1 025** `<graph>` processing graphs. `docs/sbs-root-nodes.md` inventories 546 roots among them.
- **869** addable `library.tree` entries across 14 top-level categories, with no `missing` entries:
  material canvas 547, function canvas 315, any 4, pattern 3. Top-level counts:

| Category | entries |
|---|---:|
| Filters | 197 |
| Functions | 184 |
| Texture generators | 154 |
| Function nodes | 84 |
| MCF functions | 47 |
| Mesh-based generators | 43 |
| Material filters | 38 |
| Spline & Path tools | 36 |
| Atomic nodes | 28 |
| PBR materials | 26 |
| 3D view | 16 |
| Values | 9 |
| Graph items | 4 |
| FxMap nodes | 3 |

Graphs marked `hideInLibrary`, and uncategorized functions beside material graphs, stay out of the
tree (helpers). `library.tree {canvas?}` filters by canvas; `library.add {entry}` inserts a native
node, graph item or SBS graph instance. Bundled PBR materials cook: `bricks_001.sbs` returned
baseColor/normal/roughness/metallic/AO at 128 px in the smoke test recorded in `evidence.md`.
Library aliases are read-only save destinations; an edited library is saved to a local path.

## Formats

| Direction | Extensions | Code |
|---|---|---|
| Native project | `.sbs` (XML + adjacent `resources/`) | `crates/formats/src/sbs/` |
| Native project archive | `.mcraft` (ZIP: one root SBS `package.sbs` + `resources/`) | `crates/formats/src/project.rs` |
| Portable material | `.mcmat` (v3: `material.json` `{"version":3}`, `source.sbs`, `resources/`) | `crates/formats/src/material/archive.rs` (delegates to `craft-mcmat`) |
| Bitmap import | `dds webp gif hdr exr jpg jif jpeg jpe pgm png tif tiff tga targa bmp` | `BITMAP_EXTENSIONS`, `crates/formats/src/image.rs` |
| Vector import | `svg` | `VECTOR_EXTENSIONS`, `crates/formats/src/svg.rs` |
| Map export | `png jpg tga bmp webp exr hdr` at 8/16/32 bit | `EXPORT_FORMATS`, `Encode` |
| MaterialX | `material.mtlx` + baked textures (EXR or PNG) | `crates/engine/src/material_bake.rs`, `craft-materialx` |
| Mesh for the 3D view | `obj glb gltf` | `MESH_EXTENSIONS`, `crates/formats/src/mesh.rs` |

TIFF is import-only (the encoder has no TIFF arm). DDS uses its own decoder and loads the first
surface at the largest mip; GIF loads its first frame. SVG is vector geometry only; the Text cook
does not rasterize external fonts. Export sizes round down to powers of two and clamp to 1..8192
(`crates/engine/src/export_size.rs`; the help text still says 16).

## SBS component usages — 47 named + `any` = 48

`crates/core/src/component_usage.rs::ALL` is the input/output semantics table saved in SBS
documents. The first nine are the classic map usages: `baseColor`, `normal`, `roughness`,
`metallic`, `height`, `ambientOcclusion`, `emissive`, `opacity`, `specular`; index 9 is `any`;
the rest cover diffuse/glossiness, anisotropy, IOR, scattering/absorption, coat, sheen,
reflection, displacement, ambient, mask/bump and `user0`–`user7`. Indices are stable in saved
documents (`ANY_INDEX = 9`). The `.mcmat` publisher copies the selected graph's outputs and lets
`craft-mcmat` v3 carry them; it is not a fixed nine-map bake.

## Presets and views

- Templates for `file.new`: `empty`, `pbr`, `atomics` (`crates/engine/src/samples.rs::TEMPLATES`).
- 3D scenes (13 + `custom` after `view.3d.loadMesh`): `cube`, `cylinder`, `hollow_box`, `inner_box`,
  `plane`, `plane_hi_res`, `sphere`, `cloth`, `material_ball`, `rounded_cube`, `rounded_cylinder`,
  `sphere_2_tiles`, `torus` (`crates/engine/src/view_cmds.rs::SCENES`).
- 3D environments: `studio`, `sunset`, `overcast`, `night` (`view.3d` environment ids).
- 3D shaders: `openPbr`, `blinn`, `lambert`, `meshInfo`, `metallicRoughness`, `metallicRoughnessCoated`,
  `metallicRoughnessSss`, `specularGlossiness`, `unlit`; techniques `tessellation` and `parallax`
  (`view.3d` params).
- UI locales: `en`, `ar` (right-to-left) — `crates/ui-egui/src/i18n.rs`.
- Preferences ▸ Shortcuts remaps node-creation keys only; the Shortcuts list is read-only
  (`crates/ui-egui/src/preference/shortcuts_page.rs`, `crates/ui-egui/src/shortcuts_list.rs`).
