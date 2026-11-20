# mercs2_engine

The native 64-bit engine of the Mercenaries 2 modernization — a Rust/wgpu reimplementation that runs the retail game's own data, from its front end to the streamed world.

**Kind:** library (pure — no binary, no `main`, no argument parsing). **Most important dependencies:** `wgpu` + `winit` (device/surface + event loop), `gilrs` (gamepads), `glam` (camera math), `fontdue` + `font8x8` (UI text), [mercs2_formats](mercs2_formats) (the WAD/asset decode), [mercs2_mesh](mercs2_mesh) (geometry decode), [mercs2_core](mercs2_core) (the ECS `World`, fixed tick, `GuidMap`, hibernation grid), [mercs2_gfx](mercs2_gfx) (the Flash player), [mercs2_bink](mercs2_bink) (the movie decoder), and every mechanism crate, which the engine owns and re-exports.

## What it is / why it exists

The engine is **asset-agnostic machinery**. It knows how to open a WAD, resolve an overlay stack, make blocks resident, assemble a cross-block model, run a render graph, run the front end's Flash movies, host Lua, and tick a fleet of simulation subsystems — but it knows *nothing* about Mercenaries-specific selection, content, or tunables. Those live in the game. The boundary rule is: **mechanism → engine; selection / content / tunables → game** (`docs/modernization/pangea_engine_alignment.md` §6).

The engine provides:

- **An application shell** (`app`) — one `winit` event loop plus a wgpu device/surface, `Time`, the fixed-step tick, raw-input plumbing, the layer stack (menu → loading → game), background-load polling, the loading screen, a frame-rate meter on every layer, and frame pacing to `Mercs2.ini`'s `[Render] RefreshRate`. A `Game` implementor supplies only *policy* through hooks. Both boots — the dev free-fly and the third-person game — run on this one loop.
- **The front end** (`shell`, `flash`, `movie`, `options`, `controls`, `keys`, `ini`) — the scripts `shell.wad` ships, run on their own Lua VM over Flash widgets ([mercs2_gfx](mercs2_gfx)) and Bink movie widgets ([mercs2_bink](mercs2_bink)), with the retail option pages saved to `Mercs2.ini`.
- **A streaming world** (`game_world`) — `StreamingWorld`, the per-frame executor: it performs the layer requests queued on the [mercs2_core](mercs2_core) `GuidMap` (placing each layer's entities in the hibernation grid), makes c3-cell geometry blocks resident by proximity, wakes and sleeps placed entities through the core activation queue with their assets read on a thread of its own, swaps trees between entities and billboards by range, and places ground cover. `Pg.Spawn` registers runtime entities in it inside the call.
- **Data-driven animation and population loaders** (`game_world`) — `HumanAnimData` selects human clips through the shipped AnimationLookup / ActionTable and each template's `HumanAnimationSet`; `PopulationData` reads the `PopulationList` unit lists and the unit templates they name from the retail `worldentity`.
- **The asset layer** (`wad`, `asset`, `registry`, `model`) — `AssetSource` (the level `vz.wad` mounted in the retail seven-slot WAD stack, resolved last-writer-wins) over a block-residency `AssetRegistry` whose hash-keyed chunk tables are first-wins, mirroring retail. Cross-block model assembly, texture extraction, high-mip streaming, compact ECS containers and the resident sound banks live here.
- **A render path** — a named-node render graph, a four-cascade directional shadow atlas, a forward color pass with sky, materials bound by the retail pixel shaders' samplers, blended materials after the opaque pass, instanced ground cover and tree billboards, an HDR + bloom post chain, a translucent water-surface node, the retail particle simulation, a projected-decal node, a 2D UI/text overlay, and the front end's Flash and movie passes. Shaders are the `src/*.wgsl` files.
- **The Lua host + simulation cluster** — `script_host::GameScriptHost` implements [mercs2_script](mercs2_script)'s `EngineHost` seam and runs the game's boot Lua flow; `spawn` builds a template's ECS entity by archetype; `runtime`/`gameplay` tick the fleet subsystems (physics / vehicle / combat / audio / AI / water / decals / population) over the [mercs2_core](mercs2_core) ECS `World`.

The provenance of each subsystem is recorded against the retail exe's decompilation — the exe (not the shipping artifact) remains the oracle. For example, the render-graph pass order is recovered from `FUN_00466d40`, the per-segment draw gate from `FUN_00472a50`, the first-wins registry insert from `FUN_004cc130`, the shadow atlas from `FUN_00755d90`, and the particle simulation from `FUN_0048f4f0` / `FUN_00876840` (`docs/reverse_engineer/particle_sim_units.md`).

## Where it fits

Section: **Engine — core & hosts**. This is the hub of that section.

**Depends on:** [mercs2_formats](mercs2_formats) (WAD/asset decode — the game's data flows in through here), [mercs2_mesh](mercs2_mesh) (UCFX → geometry), [mercs2_core](mercs2_core) (the `World`, fixed tick, components, `GuidMap`, hibernation grid and activation queue), [mercs2_destruction](mercs2_destruction) (wrapped by the engine's own `destruction` module, which re-exports `DamageBands as Bands`, `DestructionIntent as Intent` and `IntentKind`), [mercs2_bink](mercs2_bink) (used by the `movie` module; **not** re-exported), the mechanism crates below, and `winreg` on Windows (the install's registry key).

**Owns and re-exports** these crates so a consumer can depend on the engine alone. Each `pub use … as <name>` is a zero-cost alias — `mercs2_engine::physics::X` *is* `mercs2_physics::X` — and none of these crates depend back on the engine (the graph is cycle-free):

| Path | Crate |
|---|---|
| `mercs2_engine::ai` | [mercs2_ai](mercs2_ai) |
| `mercs2_engine::anim` | [mercs2_anim](mercs2_anim) |
| `mercs2_engine::audio` | [mercs2_audio](mercs2_audio) |
| `mercs2_engine::combat` | [mercs2_combat](mercs2_combat) |
| `mercs2_engine::decal` | [mercs2_decal](mercs2_decal) |
| `mercs2_engine::faction` | [mercs2_faction](mercs2_faction) |
| `mercs2_engine::gfx` | [mercs2_gfx](mercs2_gfx) — the Scaleform GFx player |
| `mercs2_engine::physics` | [mercs2_physics](mercs2_physics) |
| `mercs2_engine::player` | [mercs2_player](mercs2_player) — including `PlayerController` and `LocomotionClips` |
| `mercs2_engine::population` | [mercs2_population](mercs2_population) |
| `mercs2_engine::script` | [mercs2_script](mercs2_script) |
| `mercs2_engine::vehicle` | [mercs2_vehicle](mercs2_vehicle) |
| `mercs2_engine::widgets` | [mercs2_ui](mercs2_ui) — the retained widget tree the `Hud.*` bindings drive |
| `mercs2_engine::water_sim` | [mercs2_water](mercs2_water) — the watermap/swim data crate |
| `mercs2_engine::mesh` | [mercs2_mesh](mercs2_mesh) |

`widgets` and `water_sim` are renamed on re-export to avoid clashing with the engine's own `ui` (the 2D overlay pass) and `water` (the water-surface render node) modules.

**Depended on by:** [mercs2_game](mercs2_game) — the game exe, which supplies scripts + policy and configures the engine — [mercs2_probe](mercs2_probe) (the headless `diag` module, and the `gfx-*` subcommands through `mercs2_engine::gfx` and `gfx_pass::render_to_rgba`), [mercs2_workshop](mercs2_workshop), [densify](densify) and [mercs2_autoplay](mercs2_autoplay).

## Usage

This is a library — there is nothing to `cargo run`. For a full game, implement `app::Game` and call `app::run(game)`; the engine owns the window, loop, and render, and calls your hooks:

```rust
use mercs2_engine::app::{self, Camera, Ctx, Game, GameConfig};

struct MyGame { /* game-owned state: script host, StreamingWorld, … */ }

impl Game for MyGame {
    type LoadData = MyWorldData;                       // produced on the loader thread (Send)
    fn config(&self) -> GameConfig {
        /* title, size, grab_cursor, fog, sun, atmosphere, vz_wad (the base vz.wad path),
           load_stages (the loading bar's total), bindings */
    }
    fn spawn_loader(&self, progress: std::sync::Arc<mercs2_engine::render::LoadProgress>)
        -> std::sync::mpsc::Receiver<Result<MyWorldData, String>> { /* spawn a thread */ }
    fn setup(&mut self, ctx: &mut Ctx, data: MyWorldData) { /* realize data into ctx.world / ctx.scene */ }
    fn update(&mut self, ctx: &mut Ctx) -> Camera { /* input → camera; return the view */ }
    fn fixed_update(&mut self, ctx: &mut Ctx) { /* one sim step at ctx.time.fixed_dt */ }
}

pollster::block_on(app::run(MyGame { /* … */ }));
```

Per rendered frame once the world is up, the engine calls `update` → `fixed_update` × N → `render_prep` → `ui` → render; `setup` runs once when the loader's result arrives. `render_prep` and `ui` default to no-ops. A boot that returns `true` from `starts_at_menu()` begins on the menu layer and calls `menu(ctx)` each frame until it returns `MenuOutcome::StartLoad` (or `Exit`); only then is `spawn_loader` called. After each menu frame the engine takes `take_bindings()` — new binds the game read (the remap page saved) — for its `Input`. A loader that returns `Err` or whose thread dies ends the loop with the error printed. Escape quits on every layer but the menu, where it reaches the game as a key press.

`Ctx` lends each hook the shared `&Rc<RefCell<World>>` handle (never a live borrow — hooks borrow narrowly and drop it), the `Scene`, `Input`, the keys pressed and released this frame, the cursor position on the menu layer, the wheel's turns this frame (`wheel_up` / `wheel_down`), the resolved mouse delta, `Time`, the window and the real frame `dt`. The ECS `World` is the single source of truth; a game's script host holds its own clone of the same handle, attached with `GameScriptHost::attach_world(world)`.

The free-fly boot drives the streaming world in-process instead:

```rust
use mercs2_engine::{game_world, wad};

fn main() {
    // An explicit path, $MERCS2_GAME_DIR / $VZ_WAD, or (on Windows) the EA Games registry key.
    let vz = wad::resolve_vz_wad(None).expect("vz.wad not found");

    pollster::block_on(game_world::run_game_world(
        vz,
        Some([3794.0, 451.0, -3911.0]), // spawn; None = default exterior bird's-eye
        Vec::new(),                     // vz_state layer names, loaded as dynamic layers
        |_world: &mut mercs2_core::World,
         _scene: &mut mercs2_engine::scene::Scene,
         _wad: &mut wad::Wad| {
            // GAME hook: base terrain is up — spawn the player, interiors, ...
        },
    ));
}
```

The free-fly boot runs no level script, so it makes the layer requests the script would: `vz_base`, every layer the `layers_static` block carries, and the given names as dynamic layers.

Opening the asset stack directly:

```rust
use mercs2_engine::asset::AssetSource;

let mut src = AssetSource::discover("C:/.../data/vz.wad", &[])?;
let container = src.extract_container(0x9FCAE910)?;   // oc_veh_helicopter_md500
let tex = src.extract_texture_hires(0x22101D86)?;
# Ok::<(), String>(())
```

`AssetSource::discover` mounts the full retail stack around the level WAD, every sibling resolved next to it (case-insensitively): `Loading.wad`, `loading-patch.wad`, `<level>.wad`, `<level>-patch.wad`, the `extra_overlays` (slot 4), `english.wad`, `english-patch.wad`. Missing archives are skipped; only the level WAD is required. `AssetSource::open(base, overlays)` mounts just the level WAD and the given overlays. `ecs_container(type, name)` hands back a `worldentity` or layer container in the named form its readers take, inflating a compact one (a console bake, the DLC) through the layouts of the `vz.wad` beside the level.

### Finding the install

| Function | Resolution order |
|---|---|
| `wad::resolve_vz_wad(explicit)` | explicit path (install root, `data` folder, or the file) → `$MERCS2_GAME_DIR` then `$VZ_WAD` → registry key |
| `paths::resolve_game_dir(explicit)` | explicit → `$MERCS2_GAME_DIR` → `$VZ_WAD` → registry key; normalised to the install root |
| `paths::resolve_saves_dir(explicit, game_dir)` | explicit (returned whether or not it exists) → `$MERCS2_SAVES_DIR` → the `Documents/My Games/…` folders under `%USERPROFILE%` / `$HOME` → `<install>/SaveGames` |
| `paths::wad_in_game_dir(dir, name)` | `<dir>/data/<name>` when that file exists, else `None` |
| `wad::registry_vz_wad()` | `HKLM\SOFTWARE\WOW6432Node\EA Games\Mercenaries 2 World in Flames` → `Install Dir` + `data\vz.wad`; always `None` off Windows |
| `ini::path(vz_wad)` | `Mercs2.ini` in the install root, beside the `data` folder holding `vz.wad` |

### Module map

| Module | Owns |
|---|---|
| `app` | Application shell: winit event loop (`LoopApp` over `run_app`), `Game` trait, `GameConfig`, `Ctx`, `Camera`, `MenuOutcome`, fixed step, loading screen, frame pacing, frame-rate meter. |
| `wad` | FFCS / `vz.wad` access: open, block decompress (a block cache bounded at 256 MiB, least recent dropped first), block count and paths, ASET/container extraction, `singleton_chunk` (a one-per-level chunk by its class), `has_model` / `has_scrub`, textures, `for_each_chunk`, the `shell.wad` loading plate. |
| `asset` | `AssetSource` — the mounted WAD stack (`MountSlot`, `MOUNT_ORDER`), resolved last-wins; `ecs_container`; `ResidentAudio` / `load_resident_audio`. |
| `registry` | `AssetRegistry` — block residency + hash-keyed chunk tables (first-wins). |
| `mesh` | (re-export of [mercs2_mesh](mercs2_mesh)) UCFX container → indexed geometry. |
| `model` | Cross-block model assembly over the `<model>_P00N_Q(3-N)` LOD chain; a coarse LOD draw yields only where a finer rung's bounds cover it. |
| `paths` / `ini` | The install root and saves root resolvers; `Mercs2.ini` read and written as `GetPrivateProfile*` / `WritePrivateProfileStringA` do, and `refresh_rate`. |
| `worldutil` | Render-agnostic helpers: `HeightMap`; the streaming catalog (`build_streaming_catalog`, `TemplateRecords`, `PlacedCatalog` / `PlacedObject` / `RuntimeSpawn` / `NodeSource` / `NodeSpheres`, `layer_container`, `block_layers`); the schema component loader; population spawner registration (`register_population_spawners`); landing-zone pads; name helpers (`parse_hash`, `hash_or_name`, `rainbow_names`, `aset_names`, `dev_aset_names`). |
| `game_world` | `StreamingWorldData` / `load_streaming_world_data`, `StreamingWorld`, `run_game_world` (the free-fly boot), the WAD loaders (terrain, cells, props, ground cover, effects, the vfx atlas), `TerrainHeightField`, `HumanAnimData`, `PopulationData` / `UnitTemplate` / `PopulationModel`, `population_units`, `load_population_models`. |
| `render` / `render_graph` / `render_state` | Shared render types (`LoadedModel`, `ClipAnim`, `TexMap`, `LoadProgress`, `GpuLight`), material slots and parameters from the pixel shaders' samplers (`pixel_samplers`, `material_slots`, `material_params`); the named-node pass order; the per-object state + three-clause per-segment draw gate. |
| `scene` | The multi-entity wgpu `Scene` renderer over the ECS `World`, plus the front-end passes (`prepare_front_end`, `render_front_end`, `FrontLayer`), frame capture (`request_capture` / `take_capture`), present mode, and the adapter (`GpuInfo`). |
| `camera` / `input` / `keys` / `controls` | Mode-based camera rig and the retail screen mirror (`clip_mirror`); data-driven bindings from `Mercs2.ini` (keyboard by retail key id, mouse, `gilrs` pads in retail's input order); retail's keyboard and mouse vocabulary (the table at `0x00D1E640`) with the winit mapping; the control option pages. |
| `locomotion` | `SceneLocomotion` — the streamed collision, low-res heightmap, baked hi-res terrain heightfield and watermap composed behind `mercs2_core::LocomotionQuery`. |
| `pose` / `post` / `water` / `particles` / `fx_sim` / `ui` | Skinning palette; HDR+bloom; water surface node; the particle system drawing authored effects; the retail particle simulation (`EffectSim`); 2D overlay. |
| `shell` / `flash` / `gfx_pass` / `movie` / `movie_pass` / `options` | The front end (`Shell`, `ShellSave`, `ShellExit`, `shell_wads`); one Flash player per Flash widget; the Flash draw-list pass and the front end's WAD reader (`WadImages`, `render_to_rgba`); one Bink player per movie widget; the movie pass; the option pages' record and commands (`Options`, `Effect`, `Device`). |
| `destruction` | `DestructionStore`, `sync_destruction_to_scene`, `destruction_frame`, and the destruction vocabulary re-exports. |
| `script_host` / `spawn` / `runtime` / `gameplay` | `GameScriptHost` (the `EngineHost` impl, which also owns the game-wide random state `game_rng()`), `BootSaveState`, `resident_script_host`, `run_boot_flow`, `pump_resident`; `Archetype`, `spawn_character`, `spawn_default_vehicle`; `GameRuntime` (with `set_population_data` / `load_population_spawners` / `tick_population`, and `spawner_owner_health`); `GameplaySystems`. |
| `facecast` | Who speaks each FaceFX anim set, read by running the shipped briefing and starter tables on the game's Lua VM. |
| `diag` | Headless, render-agnostic diagnostics/exports consumed by [mercs2_probe](mercs2_probe). |

## The render graph

`render_graph::SCENE_ORDER` is the per-viewport pass order recovered from `FUN_00466d40`, as named `PassId` nodes: `WakeMap`, `SceneBegin`, `Collect`, `ShadowCollect`, `Occlusion`, `ZOpaque`, `ShadowCascade`, `Reflection`, `FadingTrees`, `Color`, `WaterSurface`, `Mirror`, `Blob`, then `Particles` and the engine-added tail `TransparentFx`, `Ui`, `Overlay`. `PassId::anchor()` names each node's exe anchor.

The engine records commands itself for `ShadowCascade` (the 1024×4096 four-cascade atlas, one viewport and light view-projection per cascade, casters gated into the cascades whose box contains them), `Color` (a fullscreen sky draw, then opaque geometry, then blended materials, optionally through the HDR + bloom chain), `TransparentFx`, `Ui` and `Overlay`. `PassId::is_seam()` is true for every other node: the engine records nothing there itself. When the cascades are configured and the sun is on, a dynamic (non-prelit) caster outside every cascade box gets a grounding blob at its origin instead (radius 1.3 m, darkness 0.45).

**The plug-in seam:** implement `render_graph::RenderNode` (`id()` → its `PassId` slot, `record(&mut PassCtx)`) and register it with `Scene::add_render_node`; the engine runs it in `SCENE_ORDER` position, and a slot with no node registered does nothing. `PassCtx` carries the device, queue, encoder, color and depth targets, size, the camera (`view_proj`, `view`, `cam_pos`), the per-frame `lights_bind` group, the `surface_format`, the collected `items` list and the frame `time`. The projected-decal pass is one such node (`Scene::enable_decals` registers `scene::DecalNode` at `PassId::Blob`, fed through `Scene::set_decals`), and `water::WaterNode` is another.

**Materials.** `Scene::set_pixel_samplers` takes the retail pixel shaders' samplers from `shader3.bin` beside `vz.wad` (`render::pixel_samplers`); a material's texture slots bind by what its pixel shader samples, with its alpha-test, cull and blend from the material. `app::run` loads them before the first frame.

**Front end.** `Scene::prepare_front_end(flash, images, movies)` then `render_front_end(layers)` draw the front end's Flash draw lists (`gfx_pass`: one vertex stream a frame, batches split by texture, blend mode and stencil level; masks raise and lower the stencil; blend modes from retail's table at `0x00DFDBA8`) and Bink frames (`movie_pass`: each a texture stretched over its rect) on black, back to front in widget z order. `gfx_pass::render_to_rgba` renders the same layers off screen on a device of its own.

## The front end

`shell::Shell::open(wads, saves, data_file)` boots the `shell` level the way retail does: `ShellBootstrap` imported on a Lua VM whose modules come from the shell WADs' own scripts (`ScriptHost::with_module_source`), a `GameScriptHost` for level `vz` bound to it, the intro movies started as the bootstrap loads, the option pages loaded from `Mercs2.ini`, and the audio output device attached (none found: the front end runs silent). `shell_wads(vz_wad)` lists the WADs beside `vz.wad`, last mounted first: `English-patch.wad`, `English.wad`, `extra.wad`, `shell-patch.wad`, `shell.wad`, `loading-patch.wad`, `Loading.wad`; a missing patch is skipped, a missing `English.wad`, `shell.wad` or `Loading.wad` is an error, and so is a missing `data\Movies` folder.

Each `Shell::tick(dt, pointer, screen)` runs, in order: the game states the scripts requested (`GameStateChange` and `GuiGameStateChange`, exit then enter), the sound banks they asked for (read from the shell WADs), the event pump, the engine callbacks, the widget updates, `MrxGuiBase.Run()`, the Flash movies, the movie skip, the Bink movies, the startup sequence, and the FSCommands the engine answers itself. It returns a `ShellExit` once the scripts start a game: `NewGame { character }` (`Sys.StartSingleplayer`, with `MrxGuiShellBootstrap.GetSelectedCharacter`'s answer), `Load(path)` (the `LoadSaveGame` FSCommand, by row of the load list) or `Quit` (`Sys.RequestGameState("Exiting")`).

- **Startup is retail's.** Once the shell state is up and its movie is on a widget, the engine calls `setPlatform("PC")`, `setRegion("US")`, `setTerritory("EN")` and `firstTimeLoad(true)`, ignores the controller for 4 s, then waits for start; two seconds after start it lists the saves (`addSaveGame`, newest first) and calls `startShell`.
- **Input.** `Shell::button(id, down)` queues a `ControllerInput` event for the GUI; `key_down(key)` lets a waiting rebind on the remap page take a key first; `attach_pads` and `pad_frame` feed the joystick page; `attach_display(modes, device)` gives the video pages the display modes and adapter. `take_display_effects()` hands back what the option pages ask of the game (`options::Effect`: display mode and present interval, gamma, re-read binds).
- **Movies.** One Bink player per movie widget the scripts start, decoding at most one frame per rendered frame when Bink's clock says it is due, drawn 1.25 times larger for a 1024-wide movie. A held button 1, `0x14` or 6 skips every movie, but not on the install's first run (`[Render] FirstRun`, default 1) and not within 30 movie updates of a movie starting; a refusal is printed once per movie.
- **Flash.** One `mercs2_gfx::avm::Player` per Flash widget, fed the queued buttons (retail's button table: every button sends a key event), analog values, held-key repeat and the pointer; the language's font movie (`fonts_enext`, `fonts_ru` for Russian) and string table come from the WADs. FSCommands run their Lua handler inside the movie action that sends them; `Sound.Play` / `Loop` / `Stop` and the profile and save commands go to the engine.
- **Options.** `options::Options` keeps retail's three copies of the options record (committed, live, undo), copies committed into live on entering a page, and saves on Apply. `controls::Controls` runs the general, keyboard-and-mouse remap and joystick remap pages over the 35 bind rows.

## The streamed world

`game_world::load_streaming_world_data(wadpath, cfg, templates, progress)` runs on the loader thread and steps the progress bar through `blocks`, `terrain`, `world index`, `streaming catalog` and `foliage`. It builds the base low-res terrain (one draw group per tile), the block/region `StreamingManager`, the level's tree species from its `foliage` chunk, and the list of layers the `layers_static` block carries. `templates` is a `worldutil::TemplateRecords` (`TemplateRecords::load(&mut AssetSource)` reads the `worldentity` the asset stack resolves): per template, its `Name`, `HibernationControl`, `ModelName`, `TinyGeometryObject`, `LightObject` and light scales, `NetCategoryInfo`, archetype, `Association`, terrain records and `TerrainFade`. No placed entity is loaded here.

`StreamingWorldData::into_streaming_world(guids)` hands back the base terrain model for a one-time upload and the `StreamingWorld` over the world's `GuidMap` (shared with the script host), with the templates' names already in the name index. The world starts with **no layer loaded**.

Each `StreamingWorld::step(scene, world, viewer, exempt)` takes the local player's camera target as the one viewer and:

1. performs the layer requests queued on the `GuidMap` (`apply_layer_ops`): a **load** instantiates the layer's container — every placed entity into the catalog and the hibernation grid (asleep), its SceneObject row, its names, its LandingZone rows, its population regions and its lights; a dynamic layer's entities get its RuntimeLayerId — then marks it loaded; a layer the archive does not carry is marked failed. An **unload** of a dynamic layer destroys every entity it placed except those `exempt` names (the vehicle the player rides);
2. re-cells the entities whose transform a script set;
3. uploads what the asset thread has finished, within 4 ms (always at least one ready asset);
4. runs the block/region decision — `UNLOAD` blocks that left the working radius, `LOAD` near c3 cells;
5. steps the grid and splits its events with `wake_decisions`: deactivations first, then activations, largest own `HibernationControl.Distance` first, each enqueued deferred on the core `ActivationQueue`, which is then pumped; every ring-tier change is followed by the entity's model residency;
6. swaps trees: a tree inside its species' range becomes an entity of its template, one outside goes back to an instanced billboard, and a tree keeps its billboard until its model has drawn.

The executor is the queue's `ActivationHost`. `begin` marks the entity waking and cancels it when the archive carries none of its assets. `can_activate` asks the asset thread for the entity's model, terrainmesh or ground cover pack and answers false until it is uploaded; `io_busy` is true while the asset thread has requests out. `complete` marks the entity awake and re-cells its grid entry the way retail's SetTransform does after the listeners: from the render node's sphere, the quantiser input becomes position + rotated centre and `base` the truncated radius (`PlacedObject::activated_registration`). An awake entity's model is spawned while its ring tier is non-zero and despawned when the tier falls to 0 or the entity sleeps. A hi-res terrain tile bakes its surface into the `TerrainHeightField` and hides the low-res tile beneath it; a prop or c3 cell collides only through its model's authored `PHY2`, delivered as `CollisionOp` insert/remove deltas (`take_collision_ops`).

Other entry points:

- `step_headless(viewer, exempt)` — the layer requests, re-cells, grid and activations without presentation: nothing is loaded, drawn or collided (the boot's headless runs, `mercs2_autoplay`).
- `apply_layer_ops(exempt)` — the layer requests alone, needing no scene.
- `spawn(template, pos, yaw_degrees, net, net_enabled)` — `Pg.Spawn`'s spawn inside the call: a fresh runtime key, the SceneObject row, the grid insert with the current viewers' mask, and, in range, an immediate activation whose visual follows at the next presented step. Out of every viewer's range with the template's `HibernationControl` flags set, the entity is removed again and the spawn returns `None`. A key that is not a worldentity template, or a terrain template, is an error.
- `set_visible(key, on)` — `Object.SetVisible`: a hidden entity has no visual and no collision. `adopt(key)` — the caller owns the key's ECS entity (the player's character).
- `settled()` — the last step emitted no grid event and no activation is pending; `entity_of_key(key)` is the live entity of an awake streamed object; `stats()` and `loading()` report counts.

`step` returns `Err` naming the entity when an asset is in the archive but does not load, when the asset thread stops, or when a render-node sphere cannot be computed.

## Population and human animation data

- **`HumanAnimData::load(&mut AssetSource)`** resolves the AnimationLookup and ActionTable (`animationtable` assets `0xE00B080C` / `0x6802C321`) and the `worldentity` by asset name through the stack — never by block number. `identity_of_template(name)` / `identity_of_key(key)` return a template's `HumanAnimationSet` identity; `row(handle, key)` is the AnimationLookup row retail's query picks; `clip(handle, key)` is the one clip a handle resolves to, an error when no row survives or the row lists several clips (retail draws one per play); `locomotion(identity, equipment_class)` returns the Upright idle / walk / run as a `player::LocomotionClips`.
- **`PopulationData::load(&mut AssetSource)`** reads the `PopulationList` unit lists into a `population::UnitCatalog` and, for every listed unit except 0 (which spawns nothing), a `UnitTemplate`: its archetype from the physics component it carries (`_HumanPhysics` → Character; `_CarPhysicsV2` / `_TankPhysics` / `_BoatPhysics` / `_HelicopterPhysics` → that vehicle class; none → Prop), its `ModelName`, and its faction from `Association` (0 when absent). A unit with no `ModelName`, or with several archetype physics components, is an error.
- **`population_units(&PopulationWorld)`** is every unit the registered spawners' lists can spawn; **`load_population_models(wad, anim, data, units)`** builds each of their models once (world-metre identity fit) with each Character unit's unarmed (`Bare`) Upright idle bound to the model's rig, erroring on any unit, model or idle that does not resolve.
- **`GameRuntime`** takes the data with `set_population_data`, before `load_population_spawners(block)`, which registers the block's `PopulationSimpleSpawner` records (family `NoModel`, interval and reload at the `SimpleSpawner` defaults) and returns `Err` for a spawner whose non-zero `UnitList` is no known `PopulationList`, whose `UnitListWeighting` is no `SpawnerWeightTypeEnum` value, or whose `SpawnerGroup` is outside its enum. `tick_population(world, dt, focus, next, owner_health)` takes the random integer draw `next` and `owner_health(world, owner_key)`, the spawner owner's health fraction (`runtime::spawner_owner_health`: the owner entity's `cur / max` clamped to 0..=1, 0 without an entity, a `Health`, or with `max` under `1e-4`). Each chosen unit spawns by its archetype — a Character through `spawn_character` with the template's faction, a Vehicle through `spawn_default_vehicle`, or a Prop — with `ModelRef` = the template's `ModelName`; a character template registered with `register_npc_model` also gets its rig-sized bind palette and starts its idle.

## Key concepts / gotchas

- **Two different "overlay" vocabularies — do not conflate them.** `AssetSource`'s overlays are whole patch **WAD files** stacked on the base. The `overlays` argument to `run_game_world` is a different thing: `vz_state` **layers inside one wad**, requested as dynamic layers on the `GuidMap`.
- **Layers are requested, then performed.** Nothing streams a placed entity until a layer request reaches the executor. In the game the boot scripts make the requests (`Pg.LoadLayer`, `Sys.RequiredAsset`); a host that runs no scripts must request `vz_base` and the static layers itself, as `run_game_world` does. A layer the archive lacks does not fail the step: its record is marked failed (status 3), which the scripts' request callbacks see.
- **The placed catalog refuses ambiguity, but not reloads.** `PlacedCatalog::add_block` errors on an entity with more than one render-node source, an entity with a `ScrubObject` and another visual, and a placed entity carrying its own `LightAnimation` (only templates carry one). A key already catalogued is overwritten in place, as retail's container add is set-or-overwrite.
- **The free-fly boot and the game share one streaming path.** Both call `StreamingWorld::step` each frame and panic with `[stream] <error>` when it returns `Err`.
- **Two resolution rules run at once, in opposite directions.** Which *block* becomes resident for a hash is resolved by walking the WAD stack in reverse (**last** mounted wins). Once a block is resident, its chunks register into the global tables **first**-wins. That is exactly how retail composes them. In the mounted stack `english.wad` ranks above `vz.wad`, and `loading-patch.wad` ranks below both.
- **Deliberate divergence from retail.** Retail never evicts registry entries and stores no owning block id, so a stale reference resolves to a null sentinel and is dereferenced unchecked (the AV at `0x47AA5C`). This engine tracks the owning block, evicts its chunks with it, and returns `None`.
- **LOD rung and destruction state are orthogonal axes** of the draw gate, not one mechanism. Getting this backwards put an intact helicopter and its wreck on screen simultaneously.
- **A model is not one container.** Resolving a fine LOD rung against its own (absent) `SEGM` makes a vehicle render as a low-poly proxy; the resident block's `SEGM` is the master table for the whole chain. `tests/model_assembly.rs` fails if single-container loading ever returns.
- **The view is mirrored.** Every view-projection is multiplied last by `camera::clip_mirror()` (clip X negated), as retail's projection is, so looking along +Z, +X is on the left of the screen. Turn and strafe through `camera::screen_right` / `turn_right`.
- **Required install files.** `app::run` panics when `shader3.bin` is not beside `vz.wad`, and exits 1 when `Mercs2.ini`'s `[Render] RefreshRate` is present but not a positive integer (absent: 60). A missing loading plate leaves the spinner only.
- **Front-end failures stop the game.** A shell script error, an unplayable movie, a Flash opcode the player lacks, or an FSCommand with no engine answer (including `DeleteSaveGame`) is an `Err` from `Shell::tick`.
- **Resident audio fails whole.** `ResidentAudio::install` loads every resident wavebank and soundbank and merges every sounddb into one cue catalog; a table outside the measured layout is an error naming its kind, never a partial load. A bank whose table is absent from the WAD is skipped at load.
- **The World is shared as a handle.** Hooks receive `&Rc<RefCell<World>>`, not `&mut World`; holding a live `&mut World` across a hook that re-borrows it is an "already borrowed" panic against the script host's clone.
- **UI font.** A system monospace TTF is rasterized with `fontdue` at `UiPass` creation (`MERCS2_UI_FONT` overrides the search); when none is found, the `font8x8` bitmap set is baked instead, so the overlay always works.
- **`Post::new` returns `Option`** — on failure the caller renders straight to the swapchain.
- **Two population worlds.** `GameRuntime` and `GameScriptHost` each hold a `PopulationWorld`. The `layers_static` spawners register into the runtime's; `Ai.TweakAttachedSpawners` acts on the script host's, which has none registered.
- **Schema mirror guard.** The `schm` type-code table exists as two parallel enums by necessity — `mercs2_formats::schema::SchemaFieldType` and `mercs2_core::registry::FieldKind`. A `#[cfg(test)]` mirror test in this crate (the only one depending on both) fails the instant a code's validity or byte-width diverges across codes 0–12.

### Tests

- `shader_validation` parses and validates every WGSL with `naga` — no GPU needed.
- `corpus_replay` runs real shipped game scripts from the vendored corpus (`mercs2_script::corpus`) against the real `GameScriptHost` and asserts engine-observable state; it needs no configuration.
- `one_lua` links [mercs2_quartermaster](mercs2_quartermaster) and [mercs2_luac](mercs2_luac) (dev-deps only) beside the script host to prove the two Lua consumers coexist in one binary.
- `registry_wad_probe`, `gate_invariant_probe`, `model_assembly`, `effect_loading`, `material_shaders` and `rotor_retail` (and the retail test modules inside `asset`, `game_world`, `script_host` and `worldutil`) are game-gated: built only with the `retail` feature, they read the `vz.wad` named by the repo-root `.mercs2-local.toml` (`scripts/find-vz-wad.sh --write`) and **fail** when it is missing. `cargo xtask retail-test` runs every game-gated test in the workspace; one test directly:

  ```sh
  cargo test -p mercs2_engine --features retail --test registry_wad_probe -- --nocapture
  ```

## See also

- [mercs2_game](mercs2_game) — the game exe that boots on the engine and supplies scripts + policy
- [mercs2_probe](mercs2_probe) — the headless tooling that drives the engine's `diag` module
- [mercs2_core](mercs2_core) — the ECS `World`, fixed tick, `GuidMap`, hibernation grid and activation queue the engine runs
- [mercs2_formats](mercs2_formats) / [mercs2_mesh](mercs2_mesh) — the asset decode the engine consumes
- [mercs2_script](mercs2_script) — the Lua VM + `EngineHost` seam the engine implements
- [mercs2_gfx](mercs2_gfx) / [mercs2_bink](mercs2_bink) — the Flash player and Bink decoder the front end runs on
- Mechanism crates the engine owns: [mercs2_ai](mercs2_ai), [mercs2_anim](mercs2_anim), [mercs2_audio](mercs2_audio), [mercs2_combat](mercs2_combat), [mercs2_decal](mercs2_decal), [mercs2_faction](mercs2_faction), [mercs2_physics](mercs2_physics), [mercs2_player](mercs2_player), [mercs2_population](mercs2_population), [mercs2_vehicle](mercs2_vehicle), [mercs2_ui](mercs2_ui), [mercs2_water](mercs2_water), [mercs2_destruction](mercs2_destruction)
- [Architecture](Architecture) — how the crates fit together
