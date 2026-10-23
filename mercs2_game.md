# mercs2_game

The Mercenaries 2 game exe: it boots the asset-agnostic engine from the player's real save (`.profile` → `SaveState` → world), and holds every Mercenaries-specific decision that drives it.

**Kind:** binary (`[[bin]] mercs2_game`, `src/main.rs`). Broad WAD/asset diagnostics live in [mercs2_probe](mercs2_probe), not here. **Key dependencies:** [mercs2_engine](mercs2_engine) (the asset-agnostic engine, driven in-process), [mercs2_formats](mercs2_formats) (`save` — the profile/`SaveState` reader), [mercs2_core](mercs2_core) (ECS components it spawns), [mercs2_bridge](mercs2_bridge) (the live-REPL protocol it serves); plus `winit`/`wgpu`/`pollster` shared with the engine.

## What it is / why it exists

This is the **game** layer. No Mercenaries-specific data lives in the engine — it lives here. The engine is asset-agnostic; `mercs2_game` configures and boots it from the player's actual save.

There is **no separate engine binary**. `mercs2_game` *is* the game exe: it calls [mercs2_engine](mercs2_engine)'s public entry points in-process, so `cargo run -p mercs2_game` rebuilds a fresh engine and opens the window itself.

The game reaches every mechanism (physics / combat / ai / anim / audio / vehicle / decal / population / faction / water / ui, plus the Lua script host) through `mercs2_engine::…`, which owns and re-exports them. In the project's own terms, the game is the Mrx *rules* layer implementing the engine's seams (`EngineHost`, `Game`) — content driving mechanism, not the mechanism itself.

The default boot is the retail shell flow:

1. Enumerate `*.profile` in the saves folder with a header-only parse (`menu::scan_slots`) and open on the native main menu / save browser (`menu.rs`). The player picks Continue / New Game / Load Game / Quit.
2. The picked slot's profile is parsed to header + `SaveState` — active contract, mission flow chain, the `vz_state_*` world-state overlays to activate, playtime — via `mercs2_formats::save`.
3. The game hands `mercs2_engine::app::run` a `world::Mercs2Game`: the full third-person world (terrain, heightmap, player avatar + clips, the ambient population's units and their models, c3 cells, placements, the PMC HQ interior and its furniture, streamed props, lights/FX, watermap, resident audio, hero spawn).

Where the hero starts is decided by the boot Lua flow. A **New Game** hands the script host no save, so the master script takes its new-game branch and starts the hero at `VzaCon001_Start1`, the opening contract. **Booting a save** takes the resume branch and starts the hero at the `Pmc_Entry1` marker (the PMC HQ entrance). `pmc::PMC_INTERIOR_SPAWN` (`MrxUtil._TeleportHero`, `(3794, 451, -3911)`) seeds the `--stream` free-fly camera.

## Where it fits

Section: **Engine — core & hosts**. `mercs2_game` sits at the top of the engine graph — it is the consumer that ties the pieces into a runnable game.

Depends on exactly [mercs2_engine](mercs2_engine), [mercs2_core](mercs2_core) and [mercs2_formats](mercs2_formats) for the `mercs2_*` engine graph, plus [mercs2_bridge](mercs2_bridge) for the live REPL:

- [mercs2_engine](mercs2_engine) — the whole engine, driven in-process; every subsystem is reached through it.
- [mercs2_formats](mercs2_formats) — `save`: profile header (hero byte `@0x4D`, upgrade tier `@0x4F`, timestamp `@0x24`, cash, fuel, playtime) plus the zlib Lua `SaveSingleton` payload.
- [mercs2_core](mercs2_core) — the ECS components (`Transform` / `ModelRef` / `AnimState` / `SkinPalette`) it spawns into the engine's `World`.
- [mercs2_bridge](mercs2_bridge) — the live-bridge REPL `Server`, so the console that drives the retail game through Wally's ASI can drive this engine over the same loopback socket.

Nothing in the workspace depends on `mercs2_game`. The Lua host and fleet-sim cluster (`script_host` / `runtime` / `gameplay` / `spawn`) live **inside** the engine, so the game reaches [mercs2_script](mercs2_script) through `mercs2_engine::…` rather than depending on it directly.

## Usage

```sh
# Retail boot: main menu → save browser → world.
cargo run -p mercs2_game -- --game-dir "C:\Program Files (x86)\EA Games\Mercenaries 2 World in Flames"

# Boot a specific save directly (no menu).
cargo run -p mercs2_game -- "C:\Users\<you>\Documents\My Games\Mercenaries 2\SaveGames\auto_634304EA.profile"

# Print the boot-state banner (profile, contract, playtime/cash/fuel, flow chain, active missions,
# vz_state overlays, spawn branch) without opening a window.
cargo run -p mercs2_game -- --plan
```

Argument parsing is hand-rolled over `std::env::args()`: there is no `--help` or `--version`, and an unrecognised flag is ignored. The first argument that does not start with `--` (and is not the value of `--game-dir`/`--wad`/`--saves-dir`/`--saves`) is the positional profile path.

| Argument | Effect |
|---|---|
| `<SAVE.profile>` | Boot that save directly; suppresses the menu. Without it (and outside the menu boot) the newest `.profile` in the saves folder is used. |
| `--game-dir <path>` (alias `--wad`) | The install: its root, its `data` folder, or `vz.wad` itself. |
| `--saves-dir <path>` (alias `--saves`) | The folder holding `*.profile`. |
| `--plan` | Resolve and parse the profile, print the boot-state banner, and exit 0 without rendering. Wins over `--stream`. |
| `--stream` | The alternate free-fly streaming world (`mercs2_engine::game_world::run_game_world`) at `PMC_INTERIOR_SPAWN` with the save's overlay layers, populating the PMC interior through the authentic `MrxUtil.SpawnActor` path. Suppresses the menu. |
| `--interior-orbit` | Adds the debug orbit camera to the interior. Read by the menu boot and the direct full-world boot; not read under `--stream`. |
| `--interior` | In the world boot (menu or direct), skips the streamed base terrain and the streaming executor, so the interior room is not occluded (a fully static boot). |
| `--markers` | Spawns the placement-marker debug glyphs when the boot has placement data. |

The menu boot runs only when there is no positional profile, no `--plan` and no `--stream`. A direct profile boot uses that profile's hero (`character_index`, header `@0x4D`) and upgrade tier (`@0x4F`); the menu's New Game uses Mattias, tier 0, default skin.

### The two roots: install and saves

| Root | Flag | Environment | Last resort |
|---|---|---|---|
| install (assets) | `--game-dir <path>` (alias `--wad`) | `MERCS2_GAME_DIR`, then `VZ_WAD` | the EA Games registry key (Windows only) |
| saves (`*.profile`) | `--saves-dir <path>` (alias `--saves`) | `MERCS2_SAVES_DIR` | `$USERPROFILE`/`$HOME` `Documents/My Games/Mercenaries 2/SaveGames`, then `<install>/SaveGames` |

Both roots are resolved first, before any boot logic (`mercs2_engine::paths::resolve_game_dir` / `resolve_saves_dir`). With no `vz.wad` from any source the binary prints the list of ways to point at an install and **exits 1**; an absent saves folder is reported but not fatal. In a direct boot with no profile found it prints where it looked and exits 1; an unreadable or unparseable profile also exits 1. A profile whose header parses but whose Lua `SaveState` does not still boots, on the resume branch, with the banner noting `(SaveSingleton Lua state unavailable - header only)`.

### Environment variables read by the PMC interior assembly

Presence of the variable (any value) enables it; they affect every boot that assembles the PMC interior.

| Variable | Effect |
|---|---|
| `MERCS2_FURNDBG` | Prints a `[furn]` per-item floor-Y line for each furniture placement. |
| `MERCS2_ALLNAMES` | Prints a `[name]` line for every placement name in each interior state block. |
| `MERCS2_ALLBLOCKS` | Ignores the save's recruit unlocks and loads every interior variant block. |

### Internal modules

Binary crate — no public API surface; these are the internal seams:

- **`world`** — the render/boot path: `Mercs2Game` (the engine's `Game` impl), `WorldData`, the staged `load_world_data`, TPS/free camera, player-controller wiring, collision, audio hand-off, the destruction-intent drain. `LOAD_PHASES` is the loading bar's single source of truth: `terrain`, `heightmap`, `vertices`, `player`, `clips`, `population units`, `cells`, `placements`, `interior`, `props`, `interior props`, `lights + fx`, `watermap`, `resident audio`, `hero spawn`, then the four streaming-world stages `stream blocks`, `stream terrain`, `stream index`, `stream catalog`.
- **`pmc`** — PMC HQ interior: spawn/actor constants, `derive_interior_spawn`, `load_pmc_interior`, `RecruitUnlocks`, `Stockpile`.
- **`hero`** — the three playable heroes: `HEROES`, `hero()`, `look_label()`, `player_model_candidates()`.
- **`menu`** — shell menu + save browser: `SaveSlot`, `scan_slots`, `Menu` — the retail Lua shell state machine (`ChangeShellState("newGame"|…)`) reimplemented natively over the engine's 2D UI pass, with the same option identity set (`autoContinue` / `newGame` / load / `quitGame`).
- **`bridge_host`** — serves the live-bridge REPL over loopback so the Workshop console can attach (see below).

## Key concepts / gotchas

- **The save's `vz_state` layers are folded in, but the PMC interior overlay is not.** The interior ROOM (shells + furniture) is loaded by path as static geometry, because the room shells don't resolve via the streaming name-hash overlay recipe. Adding `vz_state_pmcinterior` to the layer list would double-load the furniture — hence `INTERIOR_OVERLAYS` is empty.
- **Interior mode follows the HUB resume, not "has a save".** `spawn_interior` is on only for a save with no `retry_locations` (a resume between contracts, which retail marks `_bPmcRequired`). A mid-contract save resumes at its exterior checkpoint and a new game starts in the exterior opening; neither uses interior collision/atmosphere.
- **One World.** The ECS `World` is owned by the engine (`app::run`) and lent to the game via `Ctx`. The game must not keep its own — models spawned into a second World never render. The game's `GameScriptHost` is attached to the same handle in `setup` (`attach_world`), so `Object.*` / `Pg.GetGuidByName` resolve live entities.
- **Placed entities stream; they are not preloaded.** Every exterior placed entity is registered in the engine's hibernation grid and woken and slept by the `StreamingWorld` executor, with the hero as the viewer (`player.pos`, which follows a seated vehicle); only the interior furniture is loaded up front. Before the loading bar clears, `setup` steps the streamer at the hero's position until `StreamingWorld::settled()` (no grid event and no pending activation), so the surroundings are awake and have collision when control starts. A streaming error panics with `[stream] <error>`.
- **Hero locomotion comes from the hero's template.** `load_world_data` takes the hero template name (`mattias` / `chris` / `jen`, from the save's hero byte; Mattias for a new game), resolves its `HumanAnimationSet` identity through `HumanAnimData`, and loads the Upright idle / walk / run for the unarmed (`Bare`) equipment class; those three are the clips the player controller is given (`PlayerController::clips`). An idle, walk or run that is in no animgroup binding to the hero model fails the load; a missing swim clip is only logged.
- **Resident audio is all-or-error.** The load thread reads the resident wavebank, soundbank and sounddb bodies (`mercs2_engine::asset::load_resident_audio`); `setup` installs them with `ResidentAudio::install`, and a resident table that does not parse panics with the table kind named. Sound emitters follow their objects each fixed step, before the audio tick.
- **Ambient population is data-driven.** The load thread reads the `PopulationList` unit lists and unit templates (`game_world::PopulationData`), registers the `layers_static` `PopulationSimpleSpawner` instances against them in a scratch population (a bad spawner fails the load), and builds every model those spawners' lists can spawn, each Character unit with its own unarmed idle bound (`game_world::load_population_models`). `setup` uploads those models, hands the runtime the data (`set_population_data`), registers each Character unit's bind palette and idle (`register_npc_model`), and registers the same spawners into the runtime, on every boot branch. Each fixed step, `tick_population` draws from the game's one random state (`GameScriptHost::game_rng()`'s `next_draw`), and a `Health*` spawner reads its owner's health from the owner's awake streamed entity (`runtime::spawner_owner_health`).
- **Hero look follows the upgrade tier, not a costume.** Tier 0 = the base model; Mattias tier 3 = `pmc_hum_mattias_v3` ("MetalHead"); tier 1/2 and the Chris/Jen tier models fall back to the base model. Every observed save stores costume `0` (wardrobe unused), so the costume byte's FILE offset is not located — the engine-object offset (`+0x63`) is known, the file byte is not. (Hero byte 1 mattias / 2 chris / 3 jen is engine-coded; object offsets `+0x61` character / `+0x62` upgrade / `+0x63` costume.)
- **The live bridge runs on a worker thread but evaluates on the main thread.** The Lua VM is `Rc<RefCell<…>>`, so it may only be touched from the engine's main thread. `BridgeHost` accepts connections on a worker thread, then hands each chunk across a channel to `Mercs2Game::update`, which evaluates it and answers — the ASI's own "chunk queues to the next engine frame" model. `BridgeHost::start()` returns `None` if `127.0.0.1:27050` is already held (retail ASI running, or another instance); the game then runs without a console attach rather than failing to boot.
- **Destruction intents are realized here.** `StartEmitter` starts an impact-fire emitter at the entity's origin; `CreateObject` spawns its `template()` model at the entity's origin when that model is resident in the scene and counts it otherwise (see [mercs2_destruction](mercs2_destruction)).

## See also

- [mercs2_engine](mercs2_engine) — the asset-agnostic engine this crate boots in-process
- [mercs2_core](mercs2_core) — the ECS `World` and components the game spawns
- [mercs2_bridge](mercs2_bridge) — the live-REPL protocol `bridge_host` serves
- [mercs2_script](mercs2_script) — the Lua host, reached through the engine
- [mercs2_formats](mercs2_formats) — the `save`/profile reader that supplies the boot state
- [mercs2_destruction](mercs2_destruction) — the destruction mechanism whose intents the game drains
- [Architecture](Architecture) · [Getting-Started](Getting-Started)
