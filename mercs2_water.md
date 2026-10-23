# mercs2_water

The engine-owned water *mechanism* for the Mercenaries 2 reimplementation: the static watermap query, the third-person swim-state FSM driver, buoyancy / water-drag force math, an animated surface-wave field, and the `AiWaterZone` tag.

**Kind:** library (depends on `mercs2_core` + `mercs2_formats`; no `wgpu`)

## Scope

This crate implements the part of the water system the engine owns as **compiled logic**: parse the static `watr` asset and answer "is this world XZ over water, and at what height", drive the character swim-state FSM off that query, provide flotation/water-drag as pure force math the physics system applies, carry the AI water-zone tag, and model the animated wave displacement on top of the static level.

The **water render pass** (wake/occlusion/reflection/surface, the ping-pong sim RTs, `PgWater*` shaders, `OWater::LOD` tessellation) lives on the other side of a seam in [mercs2_engine](mercs2_engine); this crate exposes the CPU inputs that pass needs. Code maps: `docs/reverse_engineer/water_code_map.md`, `docs/watermap_format.md`, `vehicle_code_map.md` §3/§5.

## Modules

- **`watermap`** — `Watermap` parses the `watr` UCFX chunk (type hash `0x4D7D30C4`, `WATERMAP_HASH`) with `from_watr_bytes`: a 44-byte header (`HEADER_LEN`), Layer-0 f32 surface heights, Layer-1 `u8` wet mask (`255` water, `0` dry) over a 257×257 grid (`GRID_DIM`) of 32 m cells (`CELL_SIZE_M`). World XZ → **nearest cell** (clamped) → `WaterSample { is_water, surface_height }`. Also `is_water`, `water_surface_height`, `contains`, `cell_at`, `wet_cell_count`, `wet_height_range`, `uniform` (a test/fixture grid), `from_parts`, and `surface_mesh()` — one flat quad per wet cell at its Layer-0 height, in world space. A buffer too short for Layers 0–1 is `WatermapError::TooShortForLayers`.
- **`swim`** — the `Swimmer` component (`state`, `depth`, `feet_offset`) and `update_swim_state`, which samples the watermap under each `Swimmer` + `Transform`, measures feet depth against the **wave-displaced** surface (−1.0 over land), and advances the FSM. `SwimState` (`OnLand → Wading → Swimming → Submerged`) and `SwimConfig` (`wade_depth` 1.0 m, `swim_depth` 1.7 m, `hysteresis_m` 0.1 m) live in [mercs2_core](mercs2_core) (`mercs2_core::swim`) so [mercs2_player](mercs2_player)'s on-foot controller shares the classification; this crate re-exports both.
- **`buoyancy`** — the `Buoyancy` component (hash `0xb9659f7b`, stride `0x14`: waterline offset, up-force, linear / angular damping, submerged drag) with `vertical_force`; `WaterDragTunables` (the boat `WaterDrag{Fwd,Side,Up}`, `OutOfWaterGravityFactor{Up,Down}`, `Wake*`, `Shallow*`, `InWaterT`, `WaterDepth`, `HullFriction` set) with `water_drag` (body-frame, scaled by submersion) and `out_of_water_gravity_factor`; and `submersion_fraction` (share of sample points below the surface, the buoyancy action's corner sampling).
- **`wave`** — `WaveModel` (two `WaveComponent` directional sinusoids, the WildStar `CalcWaveOffsets` shape), `height_offset`, `max_amplitude`, and `WaveModel::flat()`.
- **`zone`** — `AiWaterZone(u32)`, the AI water-type reflection tag (hash `0xdf6533de`, stride `0x04`), carried as a raw enum value.
- **crate root** — `WaterWorld`: the world-global bundle (`watermap`, `swim_config`, `wave`, water clock). `sample` / `is_water` / `water_surface_height` answer `None` / `false` until `set_watermap` is called; `tick(world, dt)` advances the clock then drives every `Swimmer`, returning how many it updated.

## Traps

- **Sea level is not Y=0.** The retail Maracaibo open-water plateau sits near **−36.0 m** (`OPEN_WATER_SURFACE_M`); dry cells store the header `height_min_m` = **−50.0** (`HEIGHT_MIN_M`) as a sentinel. Gate on `is_water` before trusting `surface_height`.
- **Nearest-cell, never bilinear.** Layer 1 is categorical and Layer 0 mixes the −50 dry sentinel with real heights, so interpolating across a shoreline would smear both.
- **Layer 0 starts at byte 44, not 36.** Reading from 36 shifts the height field two cells against the wet mask (a test pins this).
- **Layers 2–4 are not read.** The grid origin is the centred value (−4096 m for 257 @ 32 m, `Watermap::centred_origin`), stored in the public `origin_x` / `origin_z` fields so a caller can set another.
- **Wave offsets apply to water columns only.** `WaterWorld::sample` adds `WaveModel::height_offset` only where `is_water`; a dry cell keeps its sentinel. `Watermap::sample` itself has no wave term.
- **`WaveModel::height_offset` must match the sum in `water.wgsl`**, or the drawn surface and the swim/physics surface diverge.
- **The numeric defaults are neutral, not authored.** `Buoyancy::default`, `WaterDragTunables::default` (zero drag, gravity factor 1) and `WaveModel::default` amplitudes / frequencies / speeds are values the source labels as placeholders; the swim thresholds are derived from a ~1.8 m human. A per-asset definition overrides them.
- **`FUN_00480440`'s exact return packing (height vs boolean) is unconfirmed** in the source — `WaterSample` returns both facts and lets the caller pick.

## Seams

- **Consumes** [mercs2_core](mercs2_core) — the ECS `World`, `Transform`, `glam`, and the shared `SwimState` / `SwimConfig`; and [mercs2_formats](mercs2_formats) (`hash::pandemic_hash_m2`, used by the component-hash tests). The `watr` parse itself is in this crate.
- **Exposes to** [mercs2_engine](mercs2_engine) — re-exported as `mercs2_engine::water_sim`. `Watermap::surface_mesh()` (CPU quads) and `WaterWorld::time()` (the wave clock) are the render seam; the engine's water node draws the surface and passes the shared time to the shader.
- **Exposes to** [mercs2_physics](mercs2_physics) — `Buoyancy` / `WaterDragTunables` / `submersion_fraction` as pure math applied per body against `WaterWorld::sample`.
- **Exposes to** [mercs2_player](mercs2_player) and character sim — the `Swimmer` component driven each fixed step by `WaterWorld::tick`.
- **Tag for** [mercs2_ai](mercs2_ai) — the `AiWaterZone` reflection component.

## See also

- [mercs2_engine](mercs2_engine) — the render half of the water seam
- [mercs2_physics](mercs2_physics) — applies buoyancy / drag
- [mercs2_player](mercs2_player) — shares the swim classification
- [mercs2_vehicle](mercs2_vehicle) — the vehicle family boats belong to
- [mercs2_core](mercs2_core) · [mercs2_formats](mercs2_formats) — the ECS and shared formats
