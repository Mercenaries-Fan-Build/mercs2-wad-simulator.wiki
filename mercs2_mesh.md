# mercs2_mesh

Decodes a Mercenaries 2 model container into engine-ready indexed triangle geometry — vertices, index buffer, and per-material draw groups — with no GPU or windowing dependency.

**Kind:** library. **Maturity:** mature — a real decoder that resolves skinning palettes, rigid-accessory placement, LOD rungs, destruction/LOD state masks, multi-material sub-strips, and prelit detection; used by [mercs2_engine](mercs2_engine). **Key deps:** [mercs2_formats](mercs2_formats) (the actual UCFX container parsing), `bytemuck` (POD vertex).

> The module doc header still says "Milestone 1b: positions only… point cloud." That is stale. The point-cloud path ([`build_from_container`](#legacy-point-cloud-path)) is the earliest, now-superseded entry point; the real surface is the `build_indexed_*` family, which produces full triangles, UVs, normals, tangents, skinning weights, and materials.

## What it is / why it exists

`mercs2_mesh` turns a model container (a `UCFX` block, or a model-only block that wraps one) into the three buffers a renderer or exporter actually needs:

- a flat `Vec<Vertex>` (position, color, UV, normal, tangent, blend indices/weights),
- a `Vec<u32>` index buffer of de-stripped triangles,
- a `Vec<DrawGroup>` — one draw call per material, tagged with everything needed to gate visibility and bind textures,

plus a `ModelStats` carrying the bounding box, the camera-fit transform, the skinning palette, and the per-bone rig.

It was **carved out of [mercs2_engine](mercs2_engine) deliberately** so that a GUI or command-line tool can consume real WAD geometry without pulling in `wgpu`/`winit`. The crate is renderer-agnostic: it never touches the GPU, it just decodes bytes into geometry.

## Where it fits

This is a **Formats & Codecs** crate. It sits directly on top of [mercs2_formats](mercs2_formats), which does the low-level container parsing — `model_cubeize` (mesh/SEGM decode, positions, POFF offsets), `texture` (MTRL materials, group→material mapping), `skeleton` (bone world-rest, inverse-bind, matrix math), and `orchestrator` (INDX mesh-group→node map). `mercs2_mesh` is the layer that *assembles* those pieces into placed, skinned, drawable geometry.

- **Depends on:** [mercs2_formats](mercs2_formats).
- **Depended on by:** [mercs2_engine](mercs2_engine) (uploads the vertex/index buffers and gates draw groups per frame).

For exporting the same geometry back out to a DCC tool, the sibling logic lives in the export codec (`ucfx_mesh_codec.py`); `mercs2_mesh` deliberately mirrors its "INDX-based direct mapping" placement rule so imports and exports agree.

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

| Function | Returns | Use when |
|---|---|---|
| `build_indexed_all(container)` | verts, indices, draws, stats | **Preferred.** Whole model, nothing filtered; gate at draw time. |
| `build_indexed_from_container(container)` | same | Bakes the default active tier `0x01` into the buffer (legacy build-time filter). |
| `build_indexed_state(container, active_bit)` | same | Bakes a specific SEGM state/LOD tier — e.g. `0x04` for the intact "livedin" shell. |
| `build_indexed_rung(container, resident, lod_filter)` | same | One LOD rung of a multi-block model; `resident` supplies HIER/SEGM/MTRL for a fine rung. |
| `state_tiers(container)` | `Vec<u8>` | Enumerate the distinct state/LOD tier bits a model carries (each is a valid `active_bit`). |
| `load_model_block(path)` | verts, stats | Convenience: reads a file, locates the `UCFX` magic, builds a point cloud. |
| `build_from_container(container)` | verts, stats | <a id="legacy-point-cloud-path"></a>Legacy positions-only point cloud (see gotchas). |

### Key types

- **`Vertex`** — `#[repr(C)]` POD (`bytemuck::Pod`): `pos`, `color`, `uv`, `normal`, `tangent[4]`, plus `joints[4]` (global HIER bone indices) and `weights[4]` (0–255) for linear-blend skinning.
- **`DrawGroup`** — one draw call: `index_start`/`index_count`, convenience `diffuse`/`specular`/`normal` texture hashes **plus** the full `textures` slot vector, and the fields that decide visibility (`lod_mask`, `node`, `group_index`, `seg_id`, `rung`, `skinned`).
- **`ModelStats`** — counts, bbox, `fit_center`/`fit_scale` (the view fit, **not** baked into positions), `bones` (the LBS palette), `rig` (`Vec<BoneRig>`), and `prelit`. `absorb()` folds LOD rungs together; `skin_data()` extracts a `SkinData` for the renderer.
- **`SkinData`** — center/scale + palette + rig + prelit; `SkinData::identity()` for un-skinned geometry.
- **`BoneRig`** — per-bone `parent`, `name_hash`, `world_bind`, `inv_bind`, `local_bind` — enough to recompose an animated pose (see [mercs2_anim](mercs2_anim)).

## Key concepts / gotchas

**The four-clause draw gate.** A group is drawn only if: (1) its PRMT draw count is non-zero, (2) its `lod_mask` state tier overlaps the object's `view_state` on ANY bit, (3) its `node` is enabled in the object's node-enable table, and (4) its material is present. `mercs2_mesh` handles (1) and (4) at build time and *hands you* (2) and (3) on each `DrawGroup` — the renderer decides them per frame. Clause (1) is why an injected character no longer renders the donor's leftover head/hair/gear: injection zeroes the PRMT draw count of host groups it does not fill, and this builder drops any group with `prmt_draw == 0` (measured safe: 0 of 4,871 retail groups have a zero count).

**Prefer `build_indexed_all` over the state-baking builders.** Baking a LOD/damage decision into the vertex buffer freezes it forever, so two instances of the same model can never differ in LOD or damage state. The retail engine uploads one buffer and gates per segment per frame — `build_indexed_all` gives you that shape.

**`state_mask` is a LOD-rung bitmask, not a destruction state.** `SEGM.state_mask` is the set of LOD rungs a segment appears at (e.g. `7` = rungs 0–2, `127` = all). Filtering to one bit bakes one rung. It also does **not** hide a wrecked piece — that is clause 3 (the node-enable table), which this builder cannot see. The destructible "livedin" shells invert the usual convention: mask `0x03` = ruined, `0x04` = intact, so the interior loads with `active_bit = 0x04` to show the pristine building.

**The `mask == 0 → always keep` special case is a legacy quirk.** Under the engine's real ANY-bit rule a zero mask overlaps nothing and would never draw. The build-time filter preserves it only so `build_indexed_state` stays bit-identical to shipped output. `build_indexed_all` (filter `None`) keeps everything regardless.

**Rigid vs. skinned placement.** Groups with no blend data are **node-rigid**: authored in their INDX node's local space and pre-transformed into bind space by that node's world-rest, then bound 100% to that bone. Skinned groups keep their own `BLENDINDICES`/`BLENDWEIGHT`. Both end up in **one space driven by one palette**. The `DrawGroup::skinned` flag records which — it matters to an exporter: a rigid group can be un-baked and re-parented under its bone (what a vehicle wants), but a skinned group must not be (its vertices are shared across bones and only a real skin + inverse-bind matrices reproduce them). Without this rule, vehicle panels/wheels pile up at the origin.

**The fit transform is not baked into positions.** `fit_center`/`fit_scale` are applied by the camera MVP, not the vertex buffer — so skinning runs in model space. (The legacy `build_from_container` path is the exception: it bakes the fit and carries no skeleton.)

**One `DrawGroup` per PRMT sub-strip, not per PRMG group.** A single PRMG group frequently concatenates several sub-strips with *different* materials (the PMC hall's floor/walls/trim share one group's 23 materials). Binding only the group's first material textures the floor with a neighbour's map, so each sub-strip gets its own draw.

**`textures` is the whole slot vector; the three named fields are a convenience.** A material binds up to 10 texture slots (0 = diffuse, 1 = specular, 2 = normal, then more). The renderer only samples the first three, but a tool asking "which parts of this model use texture X" that consults only those three gets the wrong answer for every texture in a later slot — on retail that alone is the gap between 40% and 89% of textures being attributable to a surface.

**Vertex COLOR defaults to WHITE, not 0.5.** Per-vertex COLOR is D3DCOLOR stored B,G,R,A. A missing COLOR element defaults to white (a no-op multiply); an earlier 0.5 default was silently halving every texture.

**`prelit` detection is data-driven.** A static (non-skinned) mesh whose vertex COLOR is non-white and near-grayscale is carrying **baked monochrome interior lighting** (building/interior shells); the renderer uses that as the lighting and skips the exterior sun. It is gated on rigid geometry so that colored terrain SPLAT weights (also in COLOR) and characters' baked ambient occlusion (which must keep dynamic lighting) don't trip it.

**`node` is a signed `i16`.** `SEGM +0` is signed: `0xFFFF` means node `-1` ("no node", always visible), not node 65535.

## See also

- [mercs2_formats](mercs2_formats) — the UCFX container, mesh/SEGM, MTRL, skeleton, and INDX parsing this crate builds on.
- [mercs2_engine](mercs2_engine) — the renderer that uploads the buffers and applies the per-frame draw gate.
- [mercs2_anim](mercs2_anim) — uses `BoneRig`/`SkinData` to re-pose the skinning palette under animation.
- [mercs2_destruction](mercs2_destruction) — the destruction-state overlay that drives clause 3 (node-enable) against these draw groups.
- [Architecture](Architecture) — how the Formats/Engine layers fit together.
