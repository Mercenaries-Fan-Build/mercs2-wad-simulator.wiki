# mercs2_mesh

Decodes a Mercenaries 2 model container (or a hi-res terrain cell) into engine-ready indexed triangle geometry — vertices, index buffer, and per-material draw groups — with no GPU or windowing dependency.

**Kind:** library. **Key deps:** [mercs2_formats](mercs2_formats) (the UCFX container, mesh/SEGM, MTRL and skeleton parsing), `bytemuck` (POD vertex).

## What it is / why it exists

`mercs2_mesh` turns a model container (a `UCFX` block, or a model-only block that wraps one) into the three buffers a renderer or exporter needs:

- a flat `Vec<Vertex>` (position, color, UV, normal, tangent, blend indices/weights),
- a `Vec<u32>` index buffer of de-stripped triangles,
- a `Vec<DrawGroup>` — one draw call per material, tagged with everything needed to gate visibility and bind textures,

plus a `ModelStats` carrying the bounding box, the camera-fit transform, the skinning palette, and the per-bone rig.

It was **carved out of [mercs2_engine](mercs2_engine)** so that a GUI or command-line tool can consume real WAD geometry without pulling in `wgpu`/`winit` (the reason is recorded in its `Cargo.toml`). The crate never touches the GPU; it decodes bytes into geometry.

## Where it fits

This is a **Formats & Codecs** crate. It sits directly on top of [mercs2_formats](mercs2_formats), which does the low-level container parsing — `model_cubeize` (mesh/SEGM decode, positions), `texture` (MTRL materials, group→material mapping), and `skeleton` (bone world-rest, inverse-bind, matrix math). `mercs2_mesh` is the layer that *assembles* those pieces into placed, skinned, drawable geometry.

- **Depends on:** [mercs2_formats](mercs2_formats).
- **Depended on by:** [mercs2_engine](mercs2_engine) (uploads the vertex/index buffers and gates draw groups per frame).

For rigid-group placement the builder applies the same "INDX-based direct mapping" rule as the export codec (`ucfx_mesh_codec.py`), so imports and exports agree.

## Usage

Library. The primary entry point returns the whole model with each group tagged for per-frame gating:

```rust
use mercs2_mesh::{build_indexed_all, DrawGroup, Vertex};

// `container` is the bytes of a UCFX model container.
let (verts, indices, draws, stats): (Vec<Vertex>, Vec<u32>, Vec<DrawGroup>, _)
    = build_indexed_all(container)?;

// Upload `verts` + `indices` once. Then, per frame, decide visibility per group
// against the object's render state instead of baking it into the buffer:
for g in &draws {
    // clause 2: LOD/state tier — ANY-bit overlap with the object's view_state
    // clause 3: g.node — the HIER attachment mount / node-enable key (signed; <0 = always)
    draw_range(&indices[g.index_start as usize..][..g.index_count as usize], g.diffuse);
}
```

### Entry points

Every `build_indexed_*` function returns `Result<(Vec<Vertex>, Vec<u32>, Vec<DrawGroup>, ModelStats), String>`.

| Function | Use when |
|---|---|
| `build_indexed_all(container)` | **Preferred.** Whole model, nothing filtered; gate at draw time. |
| `build_indexed_from_container(container)` | Bakes the default active tier `0x01` into the buffer (build-time filter). |
| `build_indexed_state(container, active_bit)` | Bakes a specific SEGM state/LOD tier — e.g. `0x04` for the intact "livedin" shell. |
| `build_indexed_rung(container, resident, lod_filter)` | One LOD rung of a multi-block model; `resident` supplies HIER/SEGM/MTRL for a fine rung. |
| `build_indexed_from_terrainmesh(container)` | A hi-res terrain cell (`terrainmesh`, `0x7C569307`), built like `build_indexed_from_container` (tier `0x01`) with the cell's `MTRL` read by the terrainmesh loader's count. |
| `state_tiers(container)` → `Vec<u8>` | Enumerate the distinct state/LOD tier bits a model carries (each is a valid `active_bit`). |
| `load_model_block(path)` → verts, stats | Reads a file, locates the `UCFX` magic, builds a positions-only point cloud. |
| `build_from_container(container)` → verts, stats | Positions-only point cloud (FLOAT16 positions fitted into clip space; no indices, no skeleton). |

### Key types

- **`Vertex`** — `#[repr(C)]` POD (`bytemuck::Pod`): `pos`, `color`, `uv`, `normal`, `tangent[4]`, plus `joints[4]` (global HIER bone indices) and `weights[4]` (0–255) for linear-blend skinning.
- **`DrawGroup`** — one draw call: `index_start`/`index_count`, convenience `diffuse`/`specular`/`normal` texture hashes **plus** the full `textures` slot vector, and the fields that decide visibility or identify the source: `group_index` (PRMG index), `lod_mask`, `node`, `sub_object` (parent `SKIN`/`MESH` ordinal under `GEOM`), `seg_id` (`INDX[group]`), `rung`, `skinned`. `DrawGroup::default()` is an unconditionally-visible group (`lod_mask = 0xFF`, `node = -1`) — the shape for geometry with no `SEGM` record (terrain tiles, imported meshes, debug draws).
- **`ModelStats`** — counts, bbox, `fit_center`/`fit_scale` (the view fit, **not** baked into positions), `bones` (the LBS palette), `rig` (`Vec<BoneRig>`), and `prelit`. `absorb()` folds LOD rungs together; `skin_data()` extracts a `SkinData` for the renderer.
- **`SkinData`** — center/scale + palette + rig + prelit; `SkinData::identity()` for un-skinned geometry.
- **`BoneRig`** — per-bone `parent`, `name_hash`, `world_bind`, `inv_bind`, `local_bind` — enough to recompose an animated pose (see [mercs2_anim](mercs2_anim)).

## Key concepts / gotchas

**A bad `MTRL` is an error.** The builders parse the material chunk with the model loader's material count (or the terrainmesh loader's, for `build_indexed_from_terrainmesh`) and return `Err("MTRL: …")` for an `MTRL` that does not parse, instead of drawing with partial materials.

**The four-clause draw gate.** A group is drawn only if: (1) its PRMT draw count is non-zero, (2) its `lod_mask` state tier overlaps the object's `view_state` on ANY bit, (3) its `node` is enabled in the object's node-enable table, and (4) its material is present. `mercs2_mesh` handles (1) and (4) at build time and *hands you* (2) and (3) on each `DrawGroup` — the renderer decides them per frame. Clause (1) is why an injected character does not render the donor's leftover head/hair/gear: injection zeroes the PRMT draw count of host groups it does not fill, and this builder drops any group with `prmt_draw == 0` (measured safe: across 600 retail models, 0 of 4,871 groups have a zero count).

**Prefer `build_indexed_all` over the state-baking builders.** Baking a LOD/damage decision into the vertex buffer freezes it, so two instances of the same model can never differ in LOD or damage state. The retail engine uploads one buffer and gates per segment per frame — `build_indexed_all` gives you that shape.

**`state_mask` is a LOD-rung bitmask, not a destruction state.** `SEGM.state_mask` is the set of LOD rungs a segment appears at (e.g. `7` = rungs 0–2, `112` = rungs 4–6, `127` = all). Filtering to one bit bakes one rung. It also does **not** hide a wrecked piece — that is clause 3 (the node-enable table), which this builder cannot see. The destructible "livedin" shells invert the usual convention: mask `0x03` = ruined, `0x04` = intact, so the interior loads with `active_bit = 0x04` to show the pristine building.

**The `mask == 0 → always keep` special case is a retail-output quirk.** Under the engine's real ANY-bit rule a zero mask overlaps nothing and would never draw. The build-time filter preserves it only so `build_indexed_state` stays bit-identical to shipped output. `build_indexed_all` (filter `None`) keeps everything regardless.

**Rigid vs. skinned placement.** Groups with no blend data are **node-rigid**: authored in their INDX node's local space and pre-transformed into bind space by that node's world-rest, then bound 100% to that bone. Skinned groups keep their own `BLENDINDICES`/`BLENDWEIGHT`. Both end up in **one space driven by one palette**. The `DrawGroup::skinned` flag records which — it matters to an exporter: a rigid group can be un-baked and re-parented under its bone (what a vehicle wants), but a skinned group must not be (its vertices are shared across bones and only a real skin + inverse-bind matrices reproduce them). Without this rule, vehicle panels/wheels pile up at the origin.

**`rung` is for exporters.** `0` = the resident (coarsest) block, higher = a finer `_P00N_` block. The renderer ignores it (`lod_mask` already carries the supersede resolution), but an exporter must write rungs as separate, labelled detail levels because they re-author the same nodes.

**The fit transform is not baked into positions.** `fit_center`/`fit_scale` are applied by the camera MVP, not the vertex buffer — so skinning runs in model space. (The point-cloud `build_from_container` path is the exception: it bakes the fit and carries no skeleton.)

**One `DrawGroup` per PRMT sub-strip, not per PRMG group.** A single PRMG group frequently concatenates several sub-strips with *different* materials (the PMC hall's floor/walls/trim share one group's 23 materials). Binding only the group's first material textures the floor with a neighbour's map, so each sub-strip gets its own draw.

**`textures` is the whole slot vector; the three named fields are a convenience.** A material binds up to 10 texture slots (0 = diffuse, 1 = specular, 2 = normal, then more). The renderer only samples the first three, but a tool asking "which parts of this model use texture X" that consults only those three gets the wrong answer for every texture in a later slot — on retail that alone is the gap between 40% and 89% of textures being attributable to a surface.

**Vertex COLOR defaults to WHITE, not 0.5.** Per-vertex COLOR is D3DCOLOR stored B,G,R,A. A missing COLOR element defaults to white (a no-op multiply); a 0.5 default would halve every texture.

**`prelit` detection is data-driven.** A static (non-skinned) mesh whose vertex COLOR is non-white and near-grayscale is carrying **baked monochrome interior lighting** (building/interior shells); the renderer uses that as the lighting and skips the exterior sun. It is gated on rigid geometry so that colored terrain SPLAT weights (also in COLOR) and characters' baked ambient occlusion (which must keep dynamic lighting) don't trip it.

**`node` is a signed `i16`.** `SEGM +0` is signed: `0xFFFF` means node `-1` ("no node", always visible), not node 65535.

## See also

- [mercs2_formats](mercs2_formats) — the UCFX container, mesh/SEGM, MTRL, skeleton, and terrainmesh parsing this crate builds on.
- [mercs2_engine](mercs2_engine) — the renderer that uploads the buffers and applies the per-frame draw gate.
- [mercs2_anim](mercs2_anim) — uses `BoneRig`/`SkinData` to re-pose the skinning palette under animation.
- [mercs2_destruction](mercs2_destruction) — the destruction-state overlay that drives clause 3 (node-enable) against these draw groups.
- [Kinds-Models-and-Textures](Kinds-Models-and-Textures) — the Shipment kinds that put new geometry into a model container.
- [Architecture](Architecture) — how the Formats/Engine layers fit together.
