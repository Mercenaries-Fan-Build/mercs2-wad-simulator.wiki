# mercs2_water

The engine-owned water *mechanism* for the Mercenaries 2 reimplementation: the static watermap query, the third-person swim-state FSM, buoyancy / water-drag force math, an animated surface-wave field, and the `AiWaterZone` tag.

**Kind:** library crate (`mercs2_core` + `mercs2_formats`; no binary, no `wgpu`). It is a real, working implementation of the *static* water logic (~1,240 LOC, tests green, no `todo!()`), but a deliberately partial one — the render pass is out of scope by design, and several numeric constants are honest placeholders behind unrecovered exe/SIMD code.

## Scope

This crate implements the half of the water system the engine owns as **compiled logic**, not as render-time data. That is: parse the static `watr` asset and answer "is this world XZ over water, and at what height", drive the character swim-state FSM off that query, provide flotation/water-drag as pure force math the physics system applies, carry the AI water-zone tag, and model the animated wave displacement that sits on top of the static level.

The **water render pass** lives on the other side of a seam in [mercs2_engine](mercs2_engine) — wake/occlusion/reflection/surface, the ping-pong sim RTs, `PgWater*` shaders, `OWater::LOD` tessellation. This crate exposes only the CPU inputs that pass needs.

## Current state

Implemented and exercised by tests:

- **`Watermap`** (`watermap.rs`, ~520 LOC) — parses the `watr` UCFX chunk (type hash `0x4D7D30C4`): Layer-0 f32 height field + Layer-1 `u8` wet mask over a 257×257 grid of 32 m cells. World XZ → **nearest cell** (clamped) → `WaterSample { is_water, surface_height }`. Emits a CPU `surface_mesh()` (one flat quad per wet cell) for the render seam.
- **Swim FSM** (`swim.rs`) — `OnLand → Wading → Swimming → Submerged`, classified from feet-depth below the sampled surface with a hysteresis band. `update_swim_state` is the per-fixed-step ECS system. `SwimState`/`SwimConfig` themselves now live in [mercs2_core](mercs2_core) (`mercs2_core::swim`) so [mercs2_player](mercs2_player)'s on-foot controller can share the classification; this crate re-exports them.
- **`Buoyancy` / `WaterDragTunables` / `submersion_fraction`** (`buoyancy.rs`) — spring-damper up-force, per-axis body-frame drag scaled by submersion, out-of-water gravity factor, 8-corner submersion fraction. Pure math, applied by the physics system, not a system here.
- **`WaveModel` / `WaveComponent`** (`wave.rs`) — a 2-component animated sinusoidal field (WildStar `CalcWaveOffsets` shape). One field sampled by both the render and the height query so swimmers bob on the surface the player sees.
- **`AiWaterZone`** (`zone.rs`, ~40 LOC) — the AI water-type reflection tag (hash `0xdf6533de`, stride `0x04`), carried as a raw enum column.
- **`WaterWorld`** (crate root) — the world-global bundle (watermap + `SwimConfig` + `WaveModel` + water clock). `tick(world, dt)` advances the wave phase then drives every `Swimmer`; a no-op (beyond the clock) until a watermap is streamed in — the same data-driven idle the AI/vehicle systems use.

What is **not** real code but documented placeholders (the field *sets* are faithful; the *numbers* are inert/tunable):

- Swim thresholds (`wade_depth` 1.0 m, `swim_depth` 1.7 m, `hysteresis` 0.1 m) are gameplay-derived from a ~1.8 m human, not exe-recovered.
- `Buoyancy` / `WaterDragTunables` numeric defaults are neutral (zero drag, normal gravity) — authored values are stripped on the PC build (vehicle-map §5 open item).
- Wave amp/freq/speed are `CONFIRM-LIVE:` — the authored values sit behind `WSWater::GetHeight`'s VMX128 SIMD body that did not decode; only the 2-summed-sinusoid *shape* is recovered.
- `AiWaterZoneEnum` member names are not itemised in the code map, so the zone value is carried raw.
- Watermap Layers 2–4 are left unread — including Layer 4, the u16 129×129 coarse-height grid (33,282 bytes = 129² × 2); the centred grid origin is a hypothesis exposed as public `origin_x`/`origin_z` so an exe-confirmed value can override it.

## Traps

- **Sea level is not Y=0.** The retail Maracaibo open-water plateau sits near **−36.0 m** (`OPEN_WATER_SURFACE_M`); dry cells store the header `height_min_m` = **−50.0** (`HEIGHT_MIN_M`) as a sentinel. Always gate on `is_water` before trusting `surface_height`.
- **Nearest-cell, never bilinear.** Layer 1 is categorical and Layer 0 mixes the −50 dry sentinel with real heights, so interpolating across a shoreline would smear both. The engine samples the discrete field; so does this crate.
- **`FUN_00480440`'s exact return packing (height vs boolean) is confirm-live** (SecuROM island, code map §5) — the crate returns **both** facts via `WaterSample` and lets the caller pick.
- **No dynamic displacement in the static path.** `WaterWorld::sample` adds the `WaveModel` offset only to real water columns; a dry cell keeps its sentinel. Motion blur is **absent on PC** per the code map — nothing here fabricates it.

## Seams

- **Consumes** [mercs2_core](mercs2_core) — the ECS `World`, `Transform`, `glam`, and the shared `SwimState`/`SwimConfig` (moved there to avoid a leaf→leaf edge with [mercs2_player](mercs2_player)); and [mercs2_formats](mercs2_formats) for the `watr` chunk parse.
- **Exposes to** [mercs2_engine](mercs2_engine) — `Watermap::surface_mesh()` (CPU quads) and `WaterWorld::time()` (the wave clock) are the render seam; the engine's water node draws the translucent surface and passes the shared time to the shader. No GPU dependency lives here.
- **Exposes to** [mercs2_physics](mercs2_physics) — `Buoyancy` / `WaterDragTunables` / `submersion_fraction` as pure math the physics step applies per body against `WaterWorld::sample`.
- **Exposes to** [mercs2_player](mercs2_player) and character sim — the `Swimmer` component + FSM driven each fixed step by `WaterWorld::tick`.
- **Tag for** [mercs2_ai](mercs2_ai) — `AiWaterZone` reflection component.

## See also

- [mercs2_engine](mercs2_engine) — the render half of the water seam
- [mercs2_physics](mercs2_physics) — applies buoyancy / drag
- [mercs2_player](mercs2_player) — shares the swim classification
- [mercs2_vehicle](mercs2_vehicle) — boats float via `Buoyancy` + `WaterDrag*`
- [mercs2_core](mercs2_core) · [mercs2_formats](mercs2_formats) — the ECS and the `watr` codec
