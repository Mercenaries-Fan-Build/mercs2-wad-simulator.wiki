# mercs2_mesh

Decodes a Mercenaries 2 model container, a hi-res terrain cell, a ground-cover pack or a tree species' billboard into engine-ready geometry — vertices, an index buffer, and per-material draw groups carrying everything a renderer needs to bind and gate them — with no GPU or windowing dependency.

**Kind:** library, version 1.1.1. **Dependencies:** [mercs2_formats](mercs2_formats) (the UCFX container, mesh/SEGM, MTRL, skeleton, terrainmesh, scrub, foliage and shader-registration readers) and `bytemuck` (POD vertex and instance types).

## Scope

`mercs2_mesh` turns asset containers into the buffers a renderer or exporter uploads:

- a flat `Vec<Vertex>` (position, color, UV, normal, tangent, blend indices/weights),
- a `Vec<u32>` index buffer of de-stripped triangles,
- a `Vec<DrawGroup>` — one draw per material run, tagged with its textures, material flags, shader key, `materialData` constants and the fields that gate visibility,

plus, for models, a `ModelStats` carrying the bounding box, the camera-fit transform, the rest palette and the per-bone rig; for ground cover, the instance and patch tables; for trees, the billboard quads.

Its `Cargo.toml` records why it is a crate of its own: pure geometry decode with no `wgpu`/`winit`, so a GUI or command-line tool can consume real WAD geometry without the renderer. It sits directly on [mercs2_formats](mercs2_formats), which does the container parsing — `model_cubeize` (mesh/SEGM decode), `texture` (MTRL materials, group → material mapping), `skeleton` (bone binds and matrix math), `terrainmesh`, `scrub`, `foliage`, `shader_registrations` — and is the layer that *assembles* those pieces into placed, skinned, drawable geometry.

## Usage

The model entry point returns the whole model with each group tagged for per-frame gating:

```rust
use mercs2_mesh::{build_indexed_all, DrawGroup, Vertex};

// `container` is the bytes of a UCFX model container.
let (verts, indices, draws, stats): (Vec<Vertex>, Vec<u32>, Vec<DrawGroup>, _)
    = build_indexed_all(container)?;

// Upload `verts` + `indices` once. Then, per frame, decide visibility per group
// against the object's render state instead of baking it into the buffer:
for g in &draws {
    // clause 2: g.lod_mask — ANY-bit overlap with the object's view_state
    // clause 3: g.node — the HIER attachment mount / node-enable key (signed; <0 = always)
    draw_range(&indices[g.index_start as usize..][..g.index_count as usize], g);
}

// The palette the model rests at when no clip drives it:
let palette = stats.skin_data().rest_palette(&verts)?;
```

### Entry points

| Function | Returns | Use when |
|---|---|---|
| `build_indexed_all(container)` | verts, indices, draws, stats | **Preferred** for a model. Whole model, nothing filtered; gate at draw time. |
| `build_indexed_from_container(container)` | same | Bakes the default active tier `0x01` into the buffer (build-time filter). |
| `build_indexed_state(container, active_bit)` | same | Bakes a specific SEGM state/LOD tier — e.g. `0x04` for the intact "livedin" shell. |
| `build_indexed_rung(container, resident, lod_filter)` | same | One LOD rung of a multi-block model; `resident` supplies HIER/SEGM/MTRL for a fine rung. |
| `build_terrain_cell(container, pos, fade)` | verts, indices, draws | A hi-res terrain cell (`terrainmesh`, `0x7C569307`) at world position `pos`: every patch's tier-0 draws, one `DrawGroup` per material; ground draws carry a `TerrainGround`. |
| `build_scrub(container)` | `ScrubGeometry` | A ground-cover (`scrub`) container: each mesh's one tuft, its instances and its patches. An empty container builds none. |
| `build_billboard(species)` | `TreeGeometry` | A tree species' billboard (`mercs2_formats::foliage::Species`): one quad per view, one draw. |
| `state_tiers(container)` | `Vec<u8>` | Enumerate the distinct state/LOD tier bits a model carries (each is a valid `active_bit`). |
| `load_model_block(path)` / `build_from_container(container)` | verts, stats | Positions-only point cloud (FLOAT16 positions fitted into clip space; no indices, no skeleton). `load_model_block` reads a file and locates the `UCFX` magic. |

### Key types

- **`Vertex`** — `#[repr(C)]` POD: `pos`, `color` (RGBA), `uv`, `normal`, `tangent[4]`, plus `joints[4]` (global HIER bone indices) and `weights[4]` (0–255) for linear-blend skinning.
- **`DrawGroup`** — one draw: `index_start`/`index_count`; the convenience `diffuse`/`specular`/`normal` texture hashes **plus** the full `textures` slot vector; `material_flags` (the on-disk `flags@104` word, decoded by `mercs2_formats::texture::runtime_material_flags`), `shader_key` (the material's pixel-shader key) and `material_data` (the pixel constants c93..c98; c98.w is the alpha multiplier); the gate and identity fields `group_index` (PRMG index), `lod_mask`, `node`, `sub_object`, `seg_id` (`INDX[group]`), `segm_row`, `rung`, `skinned`; and `ground` / `scrub` for terrain and ground-cover draws. `DrawGroup::default()` is an unconditionally-visible group (`lod_mask = 0xFF`, `node = -1`, `material_data = NO_MATERIAL_DATA`).
- **`NO_MATERIAL_DATA`** — the `materialData` of a draw with no material: diffuse and ambient 1, no emissive, alpha multiplier 1, so the renderer's lighting is unchanged.
- **`ModelStats`** — counts, bbox, `fit_center`/`fit_scale` (the view fit, **not** baked into positions), `bones` (the rest palette), `rig` (`Vec<BoneRig>`). `absorb()` folds LOD rungs together; `skin_data()` extracts a `SkinData`.
- **`SkinData`** — center/scale + palette + rig; `SkinData::identity()` for un-skinned geometry; `rest_palette(verts)` sizes the palette to every joint the vertices reference.
- **`BoneRig`** — per-bone `parent`, `name_hash`, `world_bind`, `inv_bind`, `local_bind` — enough to recompose an animated pose (see [mercs2_anim](mercs2_anim)).
- **`TerrainGround`** — what a ground draw's `PgTerrainMeshVP*`/`PgTerrainMeshFP*` pair reads: the cell's `global` map, `detail`, four `layers` with their planar projections `layer_uv`, `uv_scale`, the cell `centre`, and the `TerrainFade`.
- **`ScrubGeometry`** — `verts`, `indices`, one `draws` entry per mesh, `instances` (`ScrubInstance`: three matrix rows, cell-local, plus a vertical shear), and `patches` (`ScrubPatch`: origin, centre, radius, `ScrubRange` runs of one mesh's instances). A draw's `ScrubDepths` holds the depths it fades and culls at and whether it is alpha-tested.
- **`TreeGeometry`** / **`TreeInstance`** — a species' billboard quads (each corner's `pos` the offset, `color` the atlas tiles) with one draw; a tree as the GPU reads it (position + yaw as a fraction of a turn).

## Traps

**A bad `MTRL` is an error.** Every builder parses the material chunk with its loader's own count (model, terrainmesh or scrub) and returns `Err("MTRL: …")` for one that does not parse, or whose count disagrees with the meshes or decoded materials, instead of drawing with partial materials. `build_scrub` also fails on a mesh whose vertex shader is not a registered retail name.

**The four-clause draw gate.** A group is drawn only if: (1) its PRMT draw count is non-zero, (2) its `lod_mask` state tier overlaps the object's `view_state` on ANY bit, (3) its `node` is enabled in the object's node-enable table, and (4) its material is present. The model builders handle (1) and (4) at build time and *hand you* (2) and (3) on each `DrawGroup` — the renderer decides them per frame. Clause (1) is why an injected character does not render the donor's leftover head/hair/gear: injection zeroes the PRMT draw count of host groups it does not fill, and the builder drops any group with `prmt_draw == 0` (measured over 600 retail models: 0 of 4,871 groups have a zero count).

**Draws follow SEGM rows, not only INDX.** Retail's draw loop (`FUN_00472a50`) walks SEGM rows: row `r` draws the geometry of `SEGM[r].seg_id` at row `r`'s own node under row `r`'s own LOD mask. A row whose `seg_id` names another row's geometry is an *instance* (a tank's one road-wheel mesh redrawn on every hub), and the builder emits it as a further `DrawGroup` with its own `segm_row`, `node` and `lod_mask`. Instancing a deforming skin is an error, as is an instance at a node with no bind.

**Skin and place by the raw `+80` bind; rest at the `+16` chain.** A bone's skin bind (`BoneRig::world_bind`) is the inverse of its HIER `+80` inverse-bind, taken raw; rigid groups are placed by that same bind so pose · local is exact. The rest palette and `local_bind` come from the `+16` local chain — the reference pose retail holds for a node no clip drives. The two agree on most models but not all (a vehicle's part nodes carry their parent's `+80`; `pmc_hum_chris`'s `+16` arm chain differs from his `+80` binds). A skinned vertex that weights a node with no invertible `+80` is a load error.

**Prefer `build_indexed_all` over the state-baking builders.** Baking a LOD/damage decision into the vertex buffer freezes it, so two instances of the same model can never differ in LOD or damage state. The retail engine uploads one buffer and gates per segment per frame — `build_indexed_all` gives you that shape.

**`state_mask` is a LOD-rung bitmask, not a destruction state.** `SEGM.state_mask` is the set of LOD rungs a segment appears at (e.g. `7` = rungs 0–2, `112` = rungs 4–6, `127` = all). Filtering to one bit bakes one rung. It also does **not** hide a wrecked piece — that is clause 3 (the node-enable table), which this builder cannot see. The destructible "livedin" shells invert the usual convention: mask `0x03` = ruined, `0x04` = intact, so the interior loads with `active_bit = 0x04` to show the pristine building.

**The `mask == 0 → always keep` case exists only in the build-time filter.** Under the engine's ANY-bit rule a zero mask overlaps nothing and would never draw; `build_indexed_state` keeps such segments so its output stays bit-identical to shipped output. `build_indexed_all` (filter `None`) keeps everything regardless.

**Rigid vs. skinned placement.** Groups with no blend data are **node-rigid**: authored in their INDX node's local space, pre-transformed into bind space by that node's bind, then bound 100% to that bone. Skinned groups keep their own `BLENDINDICES`/`BLENDWEIGHT`. Both end up in **one space driven by one palette**. `DrawGroup::skinned` records which — it matters to an exporter: a rigid group can be un-baked and re-parented under its bone (what a vehicle wants), but a skinned group must not be (its vertices are shared across bones and only a real skin + inverse-bind matrices reproduce them).

**`rung` is for exporters, and this crate always writes 0.** `0` = the resident (coarsest) block, higher = a finer `_P00N_` block; a builder reads one container and cannot know its place in the chain, so [mercs2_engine](mercs2_engine)'s model loader stamps the real rung after walking the LOD blocks. The renderer ignores it (`lod_mask` already carries the supersede resolution), but an exporter must write rungs as separate, labelled detail levels because they re-author the same nodes.

**The fit transform is not baked into positions.** `fit_center`/`fit_scale` are applied by the camera MVP, not the vertex buffer — so skinning runs in model space. (The point-cloud `build_from_container` path is the exception: it bakes the fit and carries no skeleton.)

**One `DrawGroup` per PRMT sub-strip material, not per PRMG group.** A single PRMG group frequently concatenates several sub-strips with *different* materials (the PMC hall's floor/walls/trim share one group's 23 materials). Binding only the group's first material textures the floor with a neighbour's map, so each sub-strip gets its own draw. A terrain cell instead merges each material's triangles across all its patches into one draw.

**`textures` is the whole slot vector; the three named fields are a convenience.** A material binds up to 10 texture slots (0 = diffuse, 1 = specular, 2 = normal, then more). A tool asking "which parts of this model use texture X" that consults only those three gets the wrong answer for every texture in a later slot — on retail that alone is the gap between 40% and 89% of textures being attributable to a surface. A terrain ground material's slots are the shader's sampler stages instead (`TerrainGround`).

**Vertex COLOR defaults to WHITE, not 0.5, and keeps its alpha.** Per-vertex COLOR is D3DCOLOR stored B,G,R,A and is passed to the shader as RGBA; a missing COLOR element defaults to white (a no-op multiply). The `*AmbOcc*` pixel shaders multiply their output alpha by the vertex alpha.

**`node` is a signed `i16`.** `SEGM +0` is signed: `0xFFFF` means node `-1` ("no node", always visible), not node 65535.

## Seams

- **Consumes** [mercs2_formats](mercs2_formats) — `model_cubeize` (`read_model_meshes_segm`, `parse_segm`, `prmg_geom_offsets`), `texture` (`parse_mtrl`, `group_material_indices`), `skeleton`, `orchestrator::parse_indx`, `terrainmesh::TerrainCell`, `scrub::ScrubPack`, `foliage::Species`, `shader_registrations::retail_name`.
- **Exposes to** [mercs2_engine](mercs2_engine) — the only crate that depends on it: the engine uploads the vertex/index buffers, applies the per-frame draw gate, stamps `rung`, and draws terrain, ground cover and billboard trees from these builders.

## See also

- [mercs2_formats](mercs2_formats) — the container, mesh/SEGM, MTRL, skeleton, terrainmesh, scrub and foliage parsing this crate builds on.
- [mercs2_engine](mercs2_engine) — the renderer that uploads the buffers and applies the per-frame draw gate.
- [mercs2_anim](mercs2_anim) — uses `BoneRig`/`SkinData` to re-pose the skinning palette under animation.
- [mercs2_destruction](mercs2_destruction) — the destruction-state overlay that drives clause 3 (node-enable) against these draw groups.
- [Kinds-Models-and-Textures](Kinds-Models-and-Textures), [Kinds-World](Kinds-World) — the Shipment kinds that put new geometry into model and world containers.
- [Architecture](Architecture) — how the Formats/Engine layers fit together.
