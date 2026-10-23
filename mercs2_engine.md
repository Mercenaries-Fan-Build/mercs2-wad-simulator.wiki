# mercs2_engine

The native 64-bit engine of the Mercenaries 2 modernization — a Rust/wgpu reimplementation that runs the retail game's own data.

**Kind:** library (pure — no binary, no `main`, no argument parsing). **Most important dependencies:** `wgpu` + `winit` (device/surface + event loop), `gilrs` (gamepad), `glam` (camera math), `fontdue` + `font8x8` (UI text), [mercs2_formats](mercs2_formats) (the WAD/asset decode), [mercs2_mesh](mercs2_mesh) (geometry decode), [mercs2_core](mercs2_core) (the ECS `World` + fixed tick), [mercs2_destruction](mercs2_destruction), and every mechanism crate, which the engine owns and re-exports.

## What it is / why it exists

The engine is **asset-agnostic machinery**. It knows how to open a WAD, resolve an overlay stack, make blocks resident, assemble a cross-block model, run a render graph, host Lua, and tick a fleet of simulation subsystems — but it knows *nothing* about Mercenaries-specific selection, content, or tunables. Those live in the game. The boundary rule is: **mechanism → engine; selection / content / tunables → game** (`docs/modernization/pangea_engine_alignment.md` §6).

The engine provides:

- **An application shell** (`app`) — one `winit` event loop plus a wgpu device/surface, `Time`, the fixed-step tick, raw-input plumbing, the `LayerStack` (menu → loading → game), background-load polling, and the loading screen. A `Game` implementor supplies only *policy* through hooks. Both boots — the dev free-fly and the third-person game — run on this single loop.
- **A streaming world** (`game_world`) — `run_game_world` owns the background WAD loader and the per-frame streaming executor `StreamingWorld`: it makes geometry blocks resident by proximity, registers every placed entity of the loaded placement blocks in [mercs2_core](mercs2_core)'s hibernation grid, and wakes and sleeps them through the core activation queue, spawning each awake entity's model while its ring tier is non-zero.
- **Data-driven animation and population loaders** (`game_world`) — `HumanAnimData` selects human clips through the shipped AnimationLookup / ActionTable and each template's `HumanAnimationSet`; `PopulationData` reads the `PopulationList` unit lists and the unit templates they name from the retail `worldentity`.
- **The asset layer** (`wad`, `asset`, `registry`, `model`) — `AssetSource` (the level `vz.wad` mounted in the retail seven-slot WAD stack, resolved last-writer-wins) over a block-residency `AssetRegistry` whose hash-keyed chunk tables are first-wins, mirroring retail. Cross-block model assembly, texture extraction, high-mip streaming, and the resident sound banks live here.
- **A render path** — a named-node render graph, a four-cascade directional shadow atlas, a forward color pass with sky, an HDR + bloom post chain, a translucent water-surface node, a CPU billboard particle pass, a projected-decal node, and a 2D UI/text overlay. Shaders are the `src/*.wgsl` files.
- **The Lua host + simulation cluster** — `script_host::GameScriptHost` implements [mercs2_script](mercs2_script)'s `EngineHost` seam; `spawn` resolves a template to an ECS archetype; `runtime`/`gameplay` tick the fleet subsystems (physics / vehicle / combat / audio / destruction) over the [mercs2_core](mercs2_core) ECS `World`.

The provenance of each subsystem is recorded against the retail exe's decompilation — the exe (not the shipping artifact) remains the oracle. For example, the render-graph pass order is recovered from `FUN_00466d40`, the per-segment draw gate from `FUN_00472a50`, the first-wins registry insert from `FUN_004cc130`, and the shadow atlas from `FUN_00755d90`.

## Where it fits

Section: **Engine — core & hosts**. This is the hub of that section.

**Depends on:** [mercs2_formats](mercs2_formats) (WAD/asset decode — the game's data flows in through here), [mercs2_mesh](mercs2_mesh) (UCFX → geometry, re-exported as `mercs2_engine::mesh`), [mercs2_core](mercs2_core) (the `World`, fixed tick, ordered schedule, components), and [mercs2_destruction](mercs2_destruction) (wrapped by the engine's own `destruction` module).

**Owns and re-exports** the mechanism crates so a consumer can depend on the engine alone. Each `pub use … as <name>` is a zero-cost alias — `mercs2_engine::physics::X` *is* `mercs2_physics::X` — and none of these crates depend back on the engine (the graph is cycle-free):

| Path | Crate |
|---|---|
| `mercs2_engine::ai` | [mercs2_ai](mercs2_ai) |
| `mercs2_engine::anim` | [mercs2_anim](mercs2_anim) |
| `mercs2_engine::audio` | [mercs2_audio](mercs2_audio) |
| `mercs2_engine::combat` | [mercs2_combat](mercs2_combat) |
| `mercs2_engine::decal` | [mercs2_decal](mercs2_decal) |
| `mercs2_engine::faction` | [mercs2_faction](mercs2_faction) |
| `mercs2_engine::physics` | [mercs2_physics](mercs2_physics) |
| `mercs2_engine::player` | [mercs2_player](mercs2_player) |
| `mercs2_engine::population` | [mercs2_population](mercs2_population) |
| `mercs2_engine::script` | [mercs2_script](mercs2_script) |
| `mercs2_engine::vehicle` | [mercs2_vehicle](mercs2_vehicle) |
| `mercs2_engine::widgets` | [mercs2_ui](mercs2_ui) — the retained HUD widget tree the `Hud.*` bindings drive |
| `mercs2_engine::water_sim` | [mercs2_water](mercs2_water) — the watermap/swim data crate |
| `mercs2_engine::mesh` | [mercs2_mesh](mercs2_mesh) |

`widgets` and `water_sim` are renamed on re-export to avoid clashing with the engine's own `ui` (the 2D overlay pass) and `water` (the water-surface render node) modules.

**Depended on by:** [mercs2_game](mercs2_game) — the game exe, which supplies scripts + policy and configures the engine — [mercs2_probe](mercs2_probe), which reaches the headless `diag` module for render-agnostic diagnostics and exports, [mercs2_workshop](mercs2_workshop) and [densify](densify).

## Usage

This is a library — there is nothing to `cargo run`. For a full game, implement `app::Game` and call `app::run(game)`; the engine owns the window, loop, and render, and calls your hooks:

```rust
use mercs2_engine::app::{self, Camera, Ctx, Game, GameConfig};

struct MyGame { /* game-owned state: script host, StreamingWorld, … */ }

impl Game for MyGame {
    type LoadData = MyWorldData;                       // produced on the loader thread (Send)
    fn config(&self) -> GameConfig { /* title, size, fog, sun, atmosphere, loading plate, bindings */ }
    fn spawn_loader(&self, progress: std::sync::Arc<mercs2_engine::render::LoadProgress>)
        -> std::sync::mpsc::Receiver<Result<MyWorldData, String>> { /* spawn a thread */ }
    fn setup(&mut self, ctx: &mut Ctx, data: MyWorldData) { /* realize data into ctx.world / ctx.scene */ }
    fn update(&mut self, ctx: &mut Ctx) -> Camera { /* input → camera; return the view */ }
    fn fixed_update(&mut self, ctx: &mut Ctx) { /* one sim step at ctx.time.fixed_dt */ }
}

pollster::block_on(app::run(MyGame { /* … */ }));
```

Per rendered frame once the world is up, the engine calls `update` → `fixed_update` × N → `render_prep` → `ui` → render; `setup` runs once when the loader's result arrives. `render_prep` and `ui` default to no-ops. A boot that returns `true` from `starts_at_menu()` begins on the menu layer and calls `menu(ctx)` each frame until it returns `MenuOutcome::StartLoad` (or `Exit`); only then is `spawn_loader` called. A loader that returns `Err` or whose thread dies ends the loop with the error printed.

`Ctx` lends each hook the shared `&Rc<RefCell<World>>` handle (never a live borrow — hooks borrow narrowly and drop it), the `Scene`, `Input`, the keys pressed this frame, the resolved mouse delta, `Time`, the window and the real frame `dt`. The ECS `World` is the single source of truth; a game's script host holds its own clone of the same handle, attached with `GameScriptHost::attach_world(world, guids)`.

The free-fly boot drives the streaming world in-process instead:

```rust
use mercs2_engine::{game_world, wad};

fn main() {
    // An explicit path, $MERCS2_GAME_DIR / $VZ_WAD, or (on Windows) the EA Games registry key.
    let vz = wad::resolve_vz_wad(None).expect("vz.wad not found");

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

Opening the asset stack directly:

```rust
use mercs2_engine::asset::AssetSource;

let mut src = AssetSource::discover("C:/.../data/vz.wad", &[])?;
let container = src.extract_container(0x9FCAE910)?;   // oc_veh_helicopter_md500
let tex = src.extract_texture_hires(0x22101D86)?;
# Ok::<(), String>(())
```

`AssetSource::discover` mounts the full retail stack around the level WAD, every sibling resolved next to it: `Loading.wad`, `loading-patch.wad`, `<level>.wad`, `<level>-patch.wad`, the `extra_overlays` (slot 4), `english.wad`, `english-patch.wad`. Missing archives are skipped; only the level WAD is required. `AssetSource::open(base, overlays)` mounts just the level WAD and the given overlays.

### Finding the install

| Function | Resolution order |
|---|---|
| `wad::resolve_vz_wad(explicit)` | explicit path (install root, `data` folder, or the file) → `$MERCS2_GAME_DIR` then `$VZ_WAD` → registry key |
| `paths::resolve_game_dir(explicit)` | explicit → `$MERCS2_GAME_DIR` → `$VZ_WAD` → registry key; normalised to the install root |
| `paths::resolve_saves_dir(explicit, game_dir)` | explicit (returned whether or not it exists) → `$MERCS2_SAVES_DIR` → the `Documents/My Games/…` folders under `%USERPROFILE%` / `$HOME` → `<install>/SaveGames` |
| `wad::registry_vz_wad()` | `HKLM\SOFTWARE\WOW6432Node\EA Games\Mercenaries 2 World in Flames` → `Install Dir` + `data\vz.wad`; always `None` off Windows |

### Module map

| Module | Owns |
|---|---|
| `app` | Application shell: winit event loop, `Game` trait, `GameConfig`, `Ctx`, `Camera`, `MenuOutcome`, fixed step, loading screen. |
| `wad` | FFCS / `vz.wad` access: open, block decompress (small MRU block cache), ASET/container extraction, `has_model` (does any ASET row of the model type carry this hash), textures, `for_each_chunk` (every chunk of every block, returning one line per block that would not decompress or lay out), the `shell.wad` loading plate. |
| `asset` | `AssetSource` — the mounted WAD stack, resolved last-wins; `ResidentAudio` / `load_resident_audio` (the resident wavebank, soundbank and sounddb bodies, installed into the audio engine with `ResidentAudio::install`). |
| `registry` | `AssetRegistry` — block residency + hash-keyed chunk tables (first-wins). |
| `mesh` | (re-export of [mercs2_mesh](mercs2_mesh)) UCFX container → indexed geometry (`Vertex`, `BoneRig`). |
| `model` | Cross-block model assembly over the `<model>_P00N_Q(3-N)` LOD chain. |
| `paths` | The install root and saves root resolvers (above). |
| `worldutil` | Render-agnostic helpers: `HeightMap`; the streaming catalog (`build_streaming_catalog`, `add_overlay_to_catalog`, `PlacedCatalog` / `PlacedObject` / `NodeSource` / `NodeSpheres`, and `TemplateRecords`, the worldentity template records a placed entity falls back to); the schema component loader; population spawner registration (`register_population_spawners`); layer and name indexes (`layer_block`, `layer_object_names`, …); landing-zone pads; and name helpers (`parse_hash`, `hash_or_name`, `rainbow_names`, `aset_names`, `dev_aset_names`). |
| `game_world` | `run_game_world` + `StreamingWorld`: the streaming executor and its WAD loaders (terrain, cells, props, effects); `HumanAnimData` (human clip selection); `PopulationData` / `UnitTemplate` / `PopulationModel`, `population_units` and `load_population_models` (the population's units and their models). |
| `render` / `render_graph` / `render_state` | Shared render types (`LoadedModel`, `ClipAnim`, `TexMap`, `LoadProgress`); the named-node pass order; the per-object state + three-clause per-segment draw gate. |
| `scene` | The multi-entity wgpu `Scene` renderer over the ECS `World`. |
| `camera` / `player` / `input` | Mode-based camera rig; third-person `PlayerController`; data-driven bindings from `Mercs2.ini` (keyboard, mouse, `gilrs` gamepad). |
| `locomotion` | `SceneLocomotion` — the streamed collision triangles, low-res heightmap, baked hi-res terrain heightfield and watermap composed behind `mercs2_core::LocomotionQuery`. |
| `pose` / `post` / `water` / `particles` / `ui` | Skinning palette; HDR+bloom; water surface node; CPU billboards from typed effect templates; 2D overlay. |
| `destruction` | `DestructionStore` (the `DestructionAssets` impl), `sync_destruction_to_scene`, `destruction_frame`, and re-exports of the destruction vocabulary. |
| `script_host` / `spawn` / `runtime` / `gameplay` | `GameScriptHost` (the `EngineHost` impl, which also owns the game-wide random state `game_rng()`); `SpawnResolver`, `spawn_character`, `spawn_default_vehicle`; `GameRuntime` (with the population feed `set_population_data` / `load_population_spawners` / `tick_population`, and `spawner_owner_health`); `GameplaySystems`. |
| `diag` | Headless, render-agnostic diagnostics/exports consumed by [mercs2_probe](mercs2_probe). |

## The render graph

`render_graph::SCENE_ORDER` is the per-viewport pass order recovered from `FUN_00466d40`, as named `PassId` nodes: `WakeMap`, `SceneBegin`, `Collect`, `ShadowCollect`, `Occlusion`, `ZOpaque`, `ShadowCascade`, `Reflection`, `FadingTrees`, `Color`, `WaterSurface`, `Mirror`, `Blob`, `Particles`, then the engine-added tail `TransparentFx`, `Ui`, `Overlay`. `PassId::anchor()` names each node's exe anchor.

The engine records commands itself for `ShadowCascade` (the 1024×4096 four-cascade atlas, one viewport and light view-projection per cascade, casters gated into the cascades whose box contains them), `Color` (a fullscreen sky draw, then opaque geometry, optionally through the HDR + bloom chain), `TransparentFx`, `Ui` and `Overlay`. `PassId::is_seam()` is true for every other canonical node: the engine records nothing there itself, so executing the full order reduces to the engine's own command sequence. When the cascades are configured and the sun is on, a dynamic (non-prelit) caster outside every cascade box gets a grounding blob at its origin instead (fixed radius 1.3 m, darkness 0.45).

**The plug-in seam:** implement `render_graph::RenderNode` (`id()` → its `PassId` slot, `record(&mut PassCtx)`) and register it with `Scene::add_render_node`; the engine runs it in `SCENE_ORDER` position. `PassCtx` carries the device, queue, encoder, color and depth targets, size, the camera (`view_proj`, `view`, `cam_pos`), the per-frame `lights_bind` group, the `surface_format`, the collected `items` list and the frame `time`. The projected-decal pass is one such node: `Scene::enable_decals` registers `scene::DecalNode` at `PassId::Blob`, fed from the [mercs2_decal](mercs2_decal) pool through `Scene::set_decals`.

## The streamed world

`game_world::load_streaming_world_data(wadpath, cfg, overlays, templates, progress)` runs on the loader thread. `templates` is a `worldutil::TemplateRecords` (`TemplateRecords::load(&mut AssetSource)` reads the `worldentity` the asset stack resolves): per template, its `HibernationControl`, `ModelName`, `TinyGeometryObject`, `LightObject` and light scales. The loader builds a `StreamingManager` for geometry blocks and the population region cache, and a `PlacedCatalog` of every placed entity — every `Transform` record — of `layers_static` plus each requested `vz_state` overlay layer (`worldutil::layer_block`: the layer's own ASET row, type 9).

Each `PlacedObject` carries its key, position, quaternion, `Transform.Parent`, its own `HibernationControl` and the one the grid uses (own, else its template's through `Parent`), its model (own `ModelName`, else its template's), its terrainmesh when it is a `TerrainObject`, whether it registers static (`PlacedEntity::is_static`: not terrain and Transform flag bit 9 clear), and the `NodeSource` that makes its render node (`Model` — the `INFO` sphere with `TinyGeometryObject`, else the posed box; `LowResTile` — the tile's `BNDS` sphere; `Light`; or `None`). `PlacedObject::registration()` is its grid registration: the `HibernationControl` distances (100 / 160 / 60 / 20 without one), and `base` 10000 for a `TerrainObject`.

`StreamingWorld::new` registers every catalogued entity in a single-player `HibernationGrid`, asleep. Each frame `StreamingWorld::step(scene, world, viewer)` takes the local player's camera target as the one viewer and:

1. runs the block/region decision — `UNLOAD` blocks that left the working radius, `LOAD` near ones;
2. steps the grid and splits its events with `wake_decisions`: deactivations first, then the activations, largest own `HibernationControl.Distance` first, each enqueued deferred on the core `ActivationQueue`, which is then pumped;
3. follows every ring-tier change with the entity's model residency.

The executor is the queue's `ActivationHost`. `begin` marks the entity waking and cancels it when the archive carries no model of its hash (an entity without a model has nothing to request). `can_activate` loads the model or terrainmesh into the scene synchronously, so a present asset is ready on its first poll and `io_busy` is always false. `complete` marks it awake and re-cells its grid entry the way retail's SetTransform does after the listeners: from the render node's sphere, the quantiser input becomes position + rotated centre and `base` the truncated radius (`PlacedObject::activated_registration`). An awake entity's model is spawned while its ring tier is non-zero and despawned when the tier falls to 0 or the entity sleeps. A hi-res terrain tile bakes its surface into the terrain heightfield and hides the low-res tile beneath it; a prop collides only through its model's authored `PHY2`.

`StreamingWorld::settled()` is true once the last step emitted no grid event and no activation is pending; `entity_of_key(key)` is the live entity of an awake streamed object; `stats().awake` counts awake entities. `step` returns `Err` naming the entity when an asset is in the archive but does not load, or when a render-node sphere cannot be computed.

## Population and human animation data

- **`HumanAnimData::load(&mut AssetSource)`** resolves the AnimationLookup and ActionTable (`animationtable` assets `0xE00B080C` / `0x6802C321`) and the `worldentity` by asset name through the stack — never by block number. `identity_of_template(name)` / `identity_of_key(key)` return a template's `HumanAnimationSet` identity; `row(handle, key)` is the AnimationLookup row retail's query picks; `clip(handle, key)` is the one clip a handle resolves to, an error when no row survives or the row lists several clips (retail draws one per play); `locomotion(identity, equipment_class)` returns the Upright idle / walk / run as a `player::LocomotionClips`.
- **`PopulationData::load(&mut AssetSource)`** reads the `PopulationList` unit lists into a `population::UnitCatalog` and, for every listed unit except 0 (which spawns nothing), a `UnitTemplate`: its archetype from the physics component it carries (`_HumanPhysics` → Character; `_CarPhysicsV2` / `_TankPhysics` / `_BoatPhysics` / `_HelicopterPhysics` → that vehicle class; none → Prop), its `ModelName`, and its faction from `Association` (0 when absent). A unit with no `ModelName`, or with several archetype physics components, is an error.
- **`population_units(&PopulationWorld)`** is every unit the registered spawners' lists can spawn; **`load_population_models(wad, anim, data, units)`** builds each of their models once (world-metre identity fit) with each Character unit's unarmed (`Bare`) Upright idle bound to the model's rig, erroring on any unit, model or idle that does not resolve.
- **`GameRuntime`** takes the data with `set_population_data`, before `load_population_spawners(block)`, which registers the block's `PopulationSimpleSpawner` records with their `UnitList` and `UnitListWeighting` and returns `Err` for a spawner whose non-zero `UnitList` is no known `PopulationList` (list 0 is accepted and spawns nothing), whose `UnitListWeighting` is no `SpawnerWeightTypeEnum` value, or whose `SpawnerGroup` is outside its enum. `tick_population(world, dt, focus, next, owner_health)` takes the random integer draw `next` and the spawner-owner health fraction `owner_health` (`runtime::spawner_owner_health`: the owner's `cur / max` clamped to 0..=1, 0 without an owner, a `Health`, or with `max` under `1e-4`). Each chosen unit spawns by its archetype — a Character through `spawn_character` with the template's faction, a Vehicle through `spawn_default_vehicle`, or a Prop — with `ModelRef` = the template's `ModelName`; a character template registered with `register_npc_model` also gets its rig-sized bind palette and starts its idle.

## Key concepts / gotchas

- **Two different "overlay" vocabularies — do not conflate them.** `AssetSource`'s overlays are whole patch **WAD files** stacked on the base. The `overlays` argument to `run_game_world` / `load_streaming_world_data` / `worldutil::add_overlay_to_catalog` is a different thing: `vz_state` layer **blocks inside one wad**, folded into the streaming catalog. A requested layer the archive does not carry fails the load (`overlay <name>: no layer of that name in the archive`).
- **The placed catalog refuses ambiguity.** `PlacedCatalog::add_block` errors on an entity key already catalogued (an overlay re-placing a base entity included), on an entity with more than one render-node source, and on a placed entity carrying its own `LightAnimation` (only templates carry one).
- **The free-fly boot and the game share one streaming path.** Both call `StreamingWorld::step` each frame and panic with `[stream] <error>` when it returns `Err`.
- **Two resolution rules run at once, in opposite directions.** Which *block* becomes resident for a hash is resolved by walking the WAD stack in reverse (**last** mounted wins). Once a block is resident, its chunks register into the global tables **first**-wins. That is exactly how retail composes them. In the mounted stack `english.wad` ranks above `vz.wad`, and `loading-patch.wad` ranks below both.
- **Deliberate divergence from retail.** Retail never evicts registry entries and stores no owning block id, so a stale reference resolves to a null sentinel and is dereferenced unchecked (the AV at `0x47AA5C`). This engine tracks the owning block, evicts its chunks with it, and returns `None`.
- **LOD rung and destruction state are orthogonal axes** of the draw gate, not one mechanism. Getting this backwards put an intact helicopter and its wreck on screen simultaneously.
- **A model is not one container.** Resolving a fine LOD rung against its own (absent) `SEGM` is what made every vehicle render as a low-poly proxy; the resident block's `SEGM` is the master table for the whole chain. `tests/model_assembly.rs` fails if single-container loading ever returns.
- **Resident audio fails whole.** `ResidentAudio::install` loads every resident wavebank and soundbank and merges every sounddb into one cue catalog; a table outside the measured layout is an error naming its kind, never a partial load. A bank whose table is absent from the WAD is skipped.
- **The World is shared as a handle.** Hooks receive `&Rc<RefCell<World>>`, not `&mut World`; holding a live `&mut World` across a hook that re-borrows it is an "already borrowed" panic against the script host's clone.
- **UI font.** A system monospace TTF is rasterized with `fontdue` at `UiPass` creation (`MERCS2_UI_FONT` overrides the search); when none is found, the `font8x8` bitmap set is baked instead, so the overlay always works.
- **`Post::new` returns `Option`** — on failure the caller renders straight to the swapchain.
- **Schema mirror guard.** The `schm` type-code table exists as two parallel enums by necessity — `mercs2_formats::schema::SchemaFieldType` and `mercs2_core::registry::FieldKind`. A `#[cfg(test)]` mirror test in this crate (the only one depending on both) fails the instant a code's validity or byte-width diverges across codes 0–12.

### Tests

- `shader_validation` parses and validates every WGSL with `naga` — no GPU needed.
- `corpus_replay` runs real shipped game scripts from the vendored corpus (`mercs2_script::corpus`) against the real `GameScriptHost` and asserts engine-observable state; it needs no configuration.
- `one_lua` links [mercs2_quartermaster](mercs2_quartermaster) and [mercs2_luac](mercs2_luac) (dev-deps only) beside the script host to prove the two Lua consumers coexist — that combination was a SIGSEGV until the host moved off mlua.
- `registry_wad_probe`, `gate_invariant_probe`, `model_assembly` and `effect_loading` (and the retail test modules inside `asset`, `game_world`, `script_host` and `worldutil`) are game-gated: built only with the `retail` feature, they read the `vz.wad` named by the repo-root `.mercs2-local.toml` (`scripts/find-vz-wad.sh --write`) and **fail** when it is missing:

  ```sh
  cargo test -p mercs2_engine --features retail --test registry_wad_probe -- --nocapture
  ```

## See also

- [mercs2_game](mercs2_game) — the game exe that boots on the engine and supplies scripts + policy
- [mercs2_probe](mercs2_probe) — the headless tooling that drives the engine's `diag` module
- [mercs2_core](mercs2_core) — the ECS `World`, fixed tick, and schedule the engine ticks
- [mercs2_formats](mercs2_formats) / [mercs2_mesh](mercs2_mesh) — the asset decode the engine consumes
- [mercs2_script](mercs2_script) — the Lua VM + `EngineHost` seam the engine implements
- Mechanism crates the engine owns: [mercs2_ai](mercs2_ai), [mercs2_anim](mercs2_anim), [mercs2_audio](mercs2_audio), [mercs2_combat](mercs2_combat), [mercs2_decal](mercs2_decal), [mercs2_faction](mercs2_faction), [mercs2_physics](mercs2_physics), [mercs2_player](mercs2_player), [mercs2_population](mercs2_population), [mercs2_vehicle](mercs2_vehicle), [mercs2_ui](mercs2_ui), [mercs2_water](mercs2_water), [mercs2_destruction](mercs2_destruction)
- [Architecture](Architecture) — how the crates fit together
