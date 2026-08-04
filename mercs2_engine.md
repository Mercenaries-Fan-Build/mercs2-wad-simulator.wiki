# mercs2_engine

The native 64-bit engine of the Mercenaries 2 modernization — a Rust/wgpu reimplementation that runs the retail game's own data.

**Kind:** library (pure — no binary, no `main`, no argument parsing). **Maturity:** mature — a real, working engine with a streaming world, a named-node render graph, a Lua host, and an ECS-driven simulation tick; it is what [mercs2_game](mercs2_game) boots on and what [mercs2_probe](mercs2_probe) drives headless. A handful of render-graph passes are deliberately left as no-op seams (documented below), but the machinery around them is implemented and tested. **Most important dependencies:** `wgpu` + `winit` (device/surface + event loop), `glam` (camera math), [mercs2_formats](mercs2_formats) (the WAD/asset oracle), [mercs2_core](mercs2_core) (the ECS `World` + fixed tick), and every mechanism crate, which the engine owns and re-exports.

## What it is / why it exists

The engine is **asset-agnostic machinery**. It knows how to open a WAD, resolve an overlay stack, make blocks resident, assemble a cross-block model, run a render graph, host Lua, and tick a fleet of simulation subsystems — but it knows *nothing* about Mercenaries-specific selection, content, or tunables. Those live in the game. The boundary rule, taken straight from the source, is: **mechanism → engine; selection / content / tunables → game** (`docs/modernization/pangea_engine_alignment.md` §6).

Because the engine is a library rather than a separate executable, the game drives the streaming world **in-process** via `game_world::run_game_world` instead of shelling out to an engine binary. Concretely, the engine provides:

- **An application shell** — one `winit` event loop plus a wgpu device/surface, `Time`, the fixed-step tick, raw-input plumbing, background-load polling, and the loading screen. A `Game` implementor supplies only *policy* through hooks (`config` / `spawn_loader` / `setup` / `update` / `fixed_update` / `render_prep` / `ui`). Both boots — the dev free-fly and the third-person game — run on this single loop.
- **A streaming world** — `game_world::run_game_world` owns the background WAD loader and the per-frame streaming executor: it loads/unloads c3 cells and terrain tiles and wakes/hibernates `ModelName` props by proximity.
- **The asset layer** — `AssetSource` (a base `vz.wad` plus an ordered stack of patch/overlay WADs, last-writer-wins) over a block-residency `AssetRegistry` whose hash-keyed chunk tables are first-wins, mirroring retail. Cross-block model assembly, texture extraction, and high-mip streaming live here.
- **A render path** — a named-node render graph, a four-cascade shadow-depth pass, a forward color pass with sky, an HDR + bloom post chain, a translucent water-surface node, a CPU billboard particle pass, and a 2D UI/text overlay. Shaders are the `src/*.wgsl` files.
- **The Lua host + simulation cluster** — `script_host` implements [mercs2_script](mercs2_script)'s `EngineHost` seam; `spawn` resolves a template to an ECS archetype; `runtime`/`gameplay` tick the fleet subsystems (physics / vehicle / combat / audio) over the [mercs2_core](mercs2_core) ECS `World`.

The provenance of each subsystem is recorded against the retail exe's decompilation — the exe (not the shipping artifact) remains the oracle. For example, the render-graph pass order is recovered from `FUN_00466d40`, the per-segment draw gate from `FUN_00472a50`, and the first-wins registry insert from `FUN_004cc130`.

## Where it fits

Section: **Engine — core & hosts**. This is the hub of that section.

**Depends on:** [mercs2_formats](mercs2_formats) (WAD/asset decode — the game's data flows in through here), [mercs2_mesh](mercs2_mesh) (UCFX → geometry, re-exported as `mercs2_engine::mesh`), [mercs2_core](mercs2_core) (the `World`, fixed tick, ordered schedule, components), and [mercs2_destruction](mercs2_destruction).

**Owns and re-exports** every mechanism crate so a consumer can depend on the engine alone — each `pub use … as <name>` is a zero-cost alias, and none of these depend back on the engine (the graph is cycle-free): [mercs2_ai](mercs2_ai), [mercs2_anim](mercs2_anim), [mercs2_audio](mercs2_audio), [mercs2_combat](mercs2_combat), [mercs2_decal](mercs2_decal), [mercs2_faction](mercs2_faction), [mercs2_physics](mercs2_physics), [mercs2_player](mercs2_player), [mercs2_population](mercs2_population), [mercs2_script](mercs2_script), [mercs2_vehicle](mercs2_vehicle), plus `widgets` ([mercs2_ui](mercs2_ui), the retained HUD widget tree) and `water_sim` ([mercs2_water](mercs2_water), the watermap/swim data crate). The last two are renamed on re-export to avoid clashing with the engine's own `ui` and `water` render modules.

**Depended on by:** [mercs2_game](mercs2_game) — the game exe, which supplies scripts + policy and configures the engine — and [mercs2_probe](mercs2_probe), which reaches the headless `diag` module for render-agnostic diagnostics and exports.

## Usage

This is a library — there is nothing to `cargo run`. The common entry point is to boot the streaming world in-process and use the `populate` hook to spawn your own entities once the base geometry has loaded:

```rust
use mercs2_engine::{game_world, wad};

fn main() {
    // Find the retail install (Windows registry), or pass a path.
    let vz = wad::registry_vz_wad().expect("vz.wad not found");

    pollster::block_on(game_world::run_game_world(
        vz,
        Some([3794.0, 451.0, -3911.0]), // spawn; None = default exterior bird's-eye
        Vec::new(),                     // vz_state overlay layer names
        |_world: &mut mercs2_core::World,
         _scene: &mut mercs2_engine::scene::Scene,
         _wad: &mut wad::Wad| {
            // GAME hook: base geometry is loaded — spawn the player, interiors, ...
        },
    ));
}
```

Opening the asset stack directly (base + the sibling `vz-patch.wad`, auto-discovered):

```rust
use mercs2_engine::asset::AssetSource;

let mut src = AssetSource::discover("C:/.../data/vz.wad", &[])?;
let container = src.extract_container(0x9FCAE910)?;   // oc_veh_helicopter_md500
let tex = src.extract_texture_hires(0x22101D86)?;
# Ok::<(), String>(())
```

For a full game rather than the free-fly boot, implement `app::Game` and call `app::run(game)` — the engine owns the window, loop, and render; you supply the config, the loader, and the per-frame policy hooks.

### Module map

| Module | Owns |
|---|---|
| `app` | Application shell: winit event loop, `Game` trait, `GameConfig`, `Ctx`, fixed step, loading screen. |
| `asset` | `AssetSource` — base WAD + ordered overlay/patch stack, resolved last-wins. |
| `registry` | `AssetRegistry` — block residency + hash-keyed chunk tables (first-wins). |
| `mesh` | (re-export of [mercs2_mesh](mercs2_mesh)) UCFX container → indexed geometry (`Vertex`, `BoneRig`). |
| `model` | Cross-block model assembly over the `<model>_P00N_Q` LOD chain. |
| `worldutil` | Render-agnostic helpers: `HeightMap`, the streaming decision catalog, reverse-hash utils. |
| `game_world` | `run_game_world` + `StreamingWorld`: the streaming executor and its WAD loaders. |
| `render` / `render_graph` / `render_state` | Shared render types; the named-node pass order; the per-segment draw gate. |
| `scene` | The multi-entity wgpu `Scene` renderer over the ECS `World`. |
| `camera` / `player` / `input` | Mode-based camera rig; third-person `PlayerController`; data-driven bindings from `Mercs2.ini`. |
| `pose` / `post` / `water` / `particles` / `ui` | Skinning palette; HDR+bloom; water surface node; CPU billboards; 2D overlay. |
| `script_host` / `spawn` / `runtime` / `gameplay` | Lua `EngineHost` impl; template→archetype resolver; fleet realize+tick. |
| `diag` | Headless, render-agnostic diagnostics/exports consumed by [mercs2_probe](mercs2_probe). |
| `wad` | FFCS / `vz.wad` access: open, block decompress, ASET/container extraction, textures. |

## Key concepts / gotchas

These are the traps the source documents — keep them straight:

- **Two different "overlay" vocabularies — do not conflate them.** `AssetSource`'s overlays are whole patch **WAD files** stacked on the base. The `overlays` argument to `run_game_world` / `load_streaming_world_data` / `worldutil::add_overlay_to_catalog` is a different thing: `vz_state` layer **blocks inside one wad**, folded into the streaming catalog.
- **Two resolution rules run at once, in opposite directions.** Which *block* becomes resident for a hash is resolved by walking the WAD stack in reverse (**last** overlay wins). Once a block is resident, its chunks register into the global tables **first**-wins. That is exactly how retail composes them.
- **Deliberate divergence from retail.** Retail never evicts registry entries and stores no owning block id, so a stale reference resolves to a null sentinel and is dereferenced unchecked (the AV at `0x47AA5C`). This engine tracks the owning block, evicts its chunks with it, and returns `None`.
- **LOD rung and destruction state are orthogonal axes** of the draw gate, not one mechanism. Getting this backwards put an intact helicopter and its wreck on screen simultaneously.
- **A model is not one container.** Resolving a fine LOD rung against its own (absent) `SEGM` is what made every vehicle render as a low-poly proxy; the resident block's `SEGM` is the master table for the whole chain. `tests/model_assembly.rs` fails if single-container loading ever returns.
- **The render graph is mostly seams.** Canonical passes that are not yet implemented render *nothing* (they are not faked), so executing the full `SCENE_ORDER` reduces to the engine's current command sequence.
- **UI font.** A system monospace TTF is rasterized with `fontdue` at `UiPass` creation (`MERCS2_UI_FONT` overrides the search); when none is found, the `font8x8` bitmap set is baked instead, so the overlay always works.
- **`Post::new` returns `Option`** — on failure the caller renders straight to the swapchain rather than breaking.
- **Schema mirror guard.** The `schm` type-code table exists as two parallel enums by necessity — `mercs2_formats::schema::SchemaFieldType` and `mercs2_core::registry::FieldKind`. A `#[cfg(test)]` mirror test living in this crate (the only one depending on both) fails the instant a code or byte-width diverges.

### Tests

- `shader_validation` parses and validates every WGSL with `naga` — no GPU needed.
- `registry_wad_probe` and `gate_invariant_probe` need the retail install and run automatically when one is discoverable (`scripts/find-vz-wad.sh --write`), skipping loudly otherwise:

  ```sh
  cargo test -p mercs2_engine --test registry_wad_probe -- --nocapture
  ```

- `tests/one_lua.rs` links [mercs2_quartermaster](mercs2_quartermaster) and [mercs2_luac](mercs2_luac) (dev-deps only) beside the script host to prove the two Lua consumers coexist — that combination was a SIGSEGV until the host moved off mlua, and this is its regression guard.

## Status

The engine is mature and load-bearing, but the render graph carves canonical retail passes into **explicit seams** rather than pretending they exist. The pass order (`render_graph::SCENE_ORDER`, recovered from `FUN_00466d40`) is real and the engine's existing passes were moved into ordered nodes with zero behaviour change; the following nodes are registered as **no-op seams** in the correct slot and left to implement later — each is a faithful gap, not a bug:

| Seam node (`render_graph::PassId`) | Nature |
|---|---|
| `WakeMap` / `Occlusion` / `Reflection` / `WaterSurface` | reflection + water-surface pass |
| `ZOpaque` | z-prepass |
| `FadingTrees` | vegetation pass |
| `Mirror` | mirror / sub-scene pass |
| `Blob` | canonical blob-shadow pass |
| `Particles` | canonical PgFX particle pass |

**The plug-in seam:** implement `render_graph::RenderNode` against the node's `PassId` slot and record into `render_graph::PassCtx`; register the node via `Scene::add_render_node`. `PassCtx` already carries the camera, per-frame lights bind (dynamic lights + folded shadow map), surface format, and the collected `RenderItem` list, so a newly-registered node sees a fully-populated frame.

Since the initial carve, the four-cascade directional shadow atlas (1024×4096, faithful to `FUN_00755d90`), the per-pixel light-class shader permutations, and the light-tween runtime have been implemented and wired into `scene.rs` + the shaders. Their remaining follow-ups are **confirm-live** items — the light-class attenuation curves are VMX128 in the exe and do not decode from the PPC dump, so they are faithful reconstructions pending an x32dbg read; spot-light and `Rt*Animation` descriptors are not yet harvested from retail COMP data (on retail data those sets are empty, point lights only). None of these are faithful-blockers.

The seam boundaries against other crates: the Lua boundary is [mercs2_script](mercs2_script)'s `EngineHost` (implemented by `script_host`); the simulation boundary is the [mercs2_core](mercs2_core) `World` + ordered schedule; the asset boundary is [mercs2_formats](mercs2_formats). The game/engine split is the mechanism-vs-selection rule above — anything Mercenaries-specific belongs in [mercs2_game](mercs2_game), not here.

## See also

- [mercs2_game](mercs2_game) — the game exe that boots on the engine and supplies scripts + policy
- [mercs2_probe](mercs2_probe) — the headless tooling that drives the engine's `diag` module
- [mercs2_core](mercs2_core) — the ECS `World`, fixed tick, and schedule the engine ticks
- [mercs2_formats](mercs2_formats) / [mercs2_mesh](mercs2_mesh) — the asset decode the engine consumes
- [mercs2_script](mercs2_script) — the Lua VM + `EngineHost` seam the engine implements
- Mechanism crates the engine owns: [mercs2_ai](mercs2_ai), [mercs2_anim](mercs2_anim), [mercs2_audio](mercs2_audio), [mercs2_combat](mercs2_combat), [mercs2_decal](mercs2_decal), [mercs2_faction](mercs2_faction), [mercs2_physics](mercs2_physics), [mercs2_player](mercs2_player), [mercs2_population](mercs2_population), [mercs2_vehicle](mercs2_vehicle), [mercs2_ui](mercs2_ui), [mercs2_water](mercs2_water), [mercs2_destruction](mercs2_destruction)
- [Architecture](Architecture) — how the crates fit together
