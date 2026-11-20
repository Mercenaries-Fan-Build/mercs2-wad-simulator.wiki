# mercs2_game

The Mercenaries 2 game exe: it opens on the game's own front end, boots the asset-agnostic engine from the player's real save (`.profile` → `SaveState` → world), and holds every Mercenaries-specific decision that drives it.

**Kind:** binary (`[[bin]] mercs2_game`, `src/main.rs`). Broad WAD/asset diagnostics live in [mercs2_probe](mercs2_probe), not here. **Key dependencies:** [mercs2_engine](mercs2_engine) (the engine, driven in-process), [mercs2_formats](mercs2_formats) (`save` — the profile/`SaveState` reader), [mercs2_core](mercs2_core) (the ECS components it spawns), [mercs2_bridge](mercs2_bridge) (the live-REPL protocol it serves); plus `pollster` (blocks on `app::run`), `png` (the `--shell-shot` frame) and `winit` (key and mouse enums).

## What it is / why it exists

This is the **game** layer. No Mercenaries-specific data lives in the engine — it lives here. There is **no separate engine binary**: `mercs2_game` calls [mercs2_engine](mercs2_engine)'s public entry points in-process, so `cargo run -p mercs2_game` rebuilds a fresh engine and opens the window itself.

The game reaches every mechanism (physics / combat / ai / anim / audio / vehicle / decal / population / faction / water / ui, the Lua script host, the front end) through `mercs2_engine::…`. In the project's own terms, the game is the Mrx *rules* layer implementing the engine's seams (`EngineHost`, `Game`) — content driving mechanism, not the mechanism itself.

The default boot is the retail front end:

1. Enumerate `*.profile` in the saves folder with a header-only parse (`menu::scan_slots`) and turn them into the load list the shipped movie reads (`menu::shell_saves` → `mercs2_engine::shell::ShellSave`: date as `hh:mm:ss | mm/dd/yyyy`, hero, cash, fuel, play time, contract).
2. Open the front end (`mercs2_engine::shell::Shell::open`): the scripts `shell.wad` ships, running `shell.gfx` on the engine's Flash player, with the intro movies from `data\Movies`. The player presses start, then picks New Game, Load Game or Quit in the shipped menu.
3. The pick resolves into a boot (`Mercs2Game::apply_boot`), and `mercs2_engine::app::run` loads the full third-person world (`world::Mercs2Game`) and runs the game's boot Lua flow on it.

Where the hero starts is decided by that boot Lua flow, not by this crate. A **New Game** hands the script host no save, so the master script takes its new-game branch and starts the hero at `VzaCon001_Start1`, the opening contract. **Booting a save** takes the resume branch: a save carrying retry locations resumes in the world at its checkpoint marker; one without resumes at the `Pmc_Entry1` marker (the PMC HQ entrance). `pmc::PMC_INTERIOR_SPAWN` (`MrxUtil._TeleportHero`, `(3794.0427, 450.7505, -3911.0322)`) seeds only the `--stream` free-fly camera.

## Where it fits

Section: **Engine — core & hosts**. `mercs2_game` sits at the top of the engine graph — it is the consumer that ties the pieces into a runnable game.

Its `mercs2_*` dependencies are exactly [mercs2_engine](mercs2_engine), [mercs2_core](mercs2_core) and [mercs2_formats](mercs2_formats), plus [mercs2_bridge](mercs2_bridge) for the live REPL:

- [mercs2_engine](mercs2_engine) — the whole engine; every subsystem, the script host and the front end are reached through it.
- [mercs2_formats](mercs2_formats) — `save`: profile header (hero byte `@0x4D`, upgrade tier `@0x4E`, costume `@0x4F`, timestamp `@0x24`, cash, fuel, playtime) plus the zlib Lua `SaveSingleton` payload.
- [mercs2_core](mercs2_core) — the ECS components (`Transform` / `ModelRef` / `AnimState` / `SkinPalette`) it spawns into the engine's `World`.
- [mercs2_bridge](mercs2_bridge) — the live-bridge REPL `Server`, so the console that drives the retail game through the `lua-bridge` ASI can drive this engine over the same loopback socket.

Nothing in the workspace depends on `mercs2_game`.

## Usage

```sh
# Retail boot: front end → load list → world.
cargo run -p mercs2_game -- --game-dir "C:\Program Files (x86)\EA Games\Mercenaries 2 World in Flames"

# Boot a specific save directly (no front end).
cargo run -p mercs2_game -- "C:\Users\<you>\Documents\My Games\Mercenaries 2\SaveGames\auto_634304EA.profile"

# Print the boot-state banner (profile, contract, playtime/cash/fuel, flow chain, active missions,
# vz_state overlays, spawn branch) without opening a window.
cargo run -p mercs2_game -- --plan

# Run the front end for 6 seconds, write that frame and exit.
cargo run -p mercs2_game -- --shell-shot 6 front.png
```

Argument parsing is hand-rolled over `std::env::args()`: there is no `--help` or `--version`, and an unrecognised flag is ignored. The first argument that does not start with `--` — and is not the value of `--game-dir` / `--wad` / `--saves-dir` / `--saves`, nor one of the two values of `--shell-shot` — is the positional profile path.

| Argument | Effect |
|---|---|
| `<SAVE.profile>` | Boot that save directly; suppresses the front end. Without it (and outside the front-end boot) the newest `.profile` in the saves folder is used. |
| `--game-dir <path>` (alias `--wad`) | The install: its root, its `data` folder, or `vz.wad` itself. |
| `--saves-dir <path>` (alias `--saves`) | The folder holding `*.profile`. |
| `--plan` | Resolve and parse the profile, print the boot-state banner, and exit 0 without rendering. Wins over `--stream`. |
| `--stream` | The free-fly streaming world (`mercs2_engine::game_world::run_game_world`) at `PMC_INTERIOR_SPAWN` with the save's overlay layers, populating the PMC interior (`populate_pmc_interior`). Suppresses the front end. |
| `--dev-menu` | In the front-end boot, open the native menu and save browser (`menu::Menu`, drawn on the engine's 2D UI pass) instead of the shipped front end. |
| `--shell-shot <seconds> <out.png>` | In the front-end boot, write the front-end frame presented at `<seconds>` as a PNG, print the frame count, mean and longest frame time and surface size, and exit. Fewer than two values, or a `<seconds>` that does not parse, exits 2. Not read with `--dev-menu`. |
| `--interior-orbit` | Adds the debug orbit camera to the interior. Read by the front-end boot and the direct full-world boot; not read under `--stream`. |
| `--interior` | In the world boot (front end or direct), keeps the exterior out of the scene: the streamed base terrain is not uploaded and the streaming world steps headless during the boot and is not kept, so the interior room is not occluded. |
| `--markers` | Spawns the placement-marker debug glyphs when the boot has placement data. |

The front-end boot runs only when there is no positional profile, no `--plan` and no `--stream`. A direct profile boot uses that profile's hero (`character_index`, header `@0x4D`) and costume (`costume_index`, `@0x4F`); a shipped-front-end New Game uses the hero the movie's character select picked (`MrxGuiShellBootstrap.GetSelectedCharacter`: `Chris`, `Jen`, else Mattias) in his or her base model; the `--dev-menu` New Game uses Mattias.

### The two roots: install and saves

| Root | Flag | Environment | Last resort |
|---|---|---|---|
| install (assets) | `--game-dir <path>` (alias `--wad`) | `MERCS2_GAME_DIR`, then `VZ_WAD` | the EA Games registry key (Windows only) |
| saves (`*.profile`) | `--saves-dir <path>` (alias `--saves`) | `MERCS2_SAVES_DIR` | `$USERPROFILE`/`$HOME` `Documents/My Games/Mercenaries 2/SaveGames`, then `<install>/SaveGames` |

Both roots are resolved first, before any boot logic (`mercs2_engine::paths::resolve_game_dir` / `resolve_saves_dir`). With no `vz.wad` from any source the binary prints the list of ways to point at an install and **exits 1**; an absent saves folder is reported but not fatal.

### Exits and failures

| Case | Result |
|---|---|
| No `vz.wad` | Hint listing every source; exit 1. |
| The front end does not open — `English.wad`, `shell.wad` or `Loading.wad` missing beside `vz.wad`, no `data\Movies` folder, or a shell script/binding error | `mercs2_game: the front end did not start: <error>`; exit 1. |
| A front-end script error, unplayable movie, or unanswered FSCommand while running (including `DeleteSaveGame`, which is not implemented) | `[shell] FATAL: …` and a panic: the game stops rather than run on. |
| Direct boot, no profile found | Prints where it looked; exit 1. |
| Profile unreadable or its header does not parse | `mercs2_game: read …` / `parse …`; exit 1. |
| Profile header parses, `SaveState` payload does not | The banner prints `(SaveSingleton Lua state unavailable - header only)`. `--plan` stops there and `--stream` boots with no overlay layers; the full-world boot panics in `apply_boot` (`the picked save cannot be loaded`), because the master script needs the payload to resume. |
| A save picked in the front end that cannot be read | Logged, and the game boots a New Game. |
| `Mercs2.ini` `[Render] RefreshRate` present but not a positive integer | The engine exits 1 before the first frame. |
| A display-mode change from the option pages while the window is fullscreen | Fatal. |

### Environment variables read by the PMC interior assembly

Presence of the variable (any value) enables it; they affect every boot that assembles the PMC interior.

| Variable | Effect |
|---|---|
| `MERCS2_FURNDBG` | Prints a `[furn]` per-item floor-Y line for each furniture placement. |
| `MERCS2_ALLNAMES` | Prints a `[name]` line for every placement name in each interior state block. |
| `MERCS2_ALLBLOCKS` | Ignores the save's recruit unlocks and loads every interior variant block. |

### Internal modules

Binary crate — no public API surface; these are the internal seams:

- **`world`** — `Mercs2Game` (the engine's `Game` impl), `WorldData`, the staged `load_world_data`, the front-end frame (`shell_frame`), `apply_boot` / `BootConfig`, TPS/free camera, player-controller wiring, collision, audio hand-off, the destruction-intent drain. `LOAD_PHASES` is the loading bar's single source of truth: `terrain`, `heightmap`, `vertices`, `player`, `clips`, `population units`, `cells`, `placements`, `interior`, `props`, `interior props`, `lights + fx`, `watermap`, `resident audio`, `hero spawn`, then the streaming-world stages `stream blocks`, `stream terrain`, `stream index`, `stream catalog`, `stream foliage`.
- **`pmc`** — PMC HQ interior: spawn/actor constants, `derive_interior_spawn`, `load_pmc_interior`, `RecruitUnlocks`, `Stockpile`.
- **`hero`** — the three playable heroes: `HEROES` (base template, display name, base model, and the wardrobe costumes in `_tCharacterMap.models` order), `hero()`, `look_label()`, `player_model_candidates()`.
- **`menu`** — `SaveSlot`, `scan_slots`, `shell_saves`, and the `--dev-menu` native menu (`Menu`), a reimplementation of the retail shell state machine with the same option identity set (`autoContinue` / `newGame` / load / `quitGame`).
- **`bridge_host`** — serves the live-bridge REPL over loopback so the Workshop console can attach (see below).

## Key concepts / gotchas

- **The front end is the shipped one, input faked from keys.** Each frame the game turns keys and the first pad into the controller buttons the shell scripts read — arrows 1–4, Enter / keypad Enter / Space 6, Backspace 7, Escape 8, A / D / W / S 9–12 — passes the pointer to the movies, and lets a waiting rebind on the remap page take a key first. A held button 1, `0x14` or 6 skips the intro movies, but not on the install's first run (`Mercs2.ini` `[Render] FirstRun`, default 1) and not within 30 movie updates of a movie starting. The option pages' changes come back as effects: a display mode resizes the window and sets the present mode, a gamma change is logged and not applied, and a rebind re-reads the binds from `Mercs2.ini` (the pad section named by the first pad).
- **Interior mode follows the hub resume, not "has a save".** `spawn_interior` is on only for a save with no `retry_locations` (a resume between contracts, which retail marks `_bPmcRequired`). A mid-contract save resumes at its exterior checkpoint and a New Game starts in the exterior opening; neither uses interior collision/atmosphere. `setup` re-applies the interior or exterior fog and sun once the branch is known, since `config` runs before the pick.
- **The save's `vz_state` layers are requested by the scripts, but the PMC interior overlay is not.** The streaming world starts with no layer loaded; the boot scripts request the base, static and save layers (`MrxLayerManager.LoadSingleton`). The interior room (shells + furniture) is loaded by path as static geometry, because the room shells don't resolve via the streaming name-hash overlay recipe; `INTERIOR_OVERLAYS` is empty so `vz_state_pmcinterior` is never double-loaded.
- **The game's answer for the start position is where the boot left the hero.** `setup` runs `mercs2_engine::script_host::run_boot_flow`, stepping the streaming world around the hero between pumps, then starts the player at `GameScriptHost::hero_position()` — the controlled character, or the vehicle it is seated in. A boot that settles without the hero spawned panics (`CreatePlayerCharacter never reached Pg.Spawn`). Before the loading bar clears, `setup` steps the streamer at the hero's position until `StreamingWorld::settled()`, so the surroundings are awake and collide when control starts.
- **One World.** The ECS `World` is owned by the engine (`app::run`) and lent to the game via `Ctx`. The game's `GameScriptHost` is attached to the same handle in `setup` (`attach_world`), so `Object.*` / `Pg.GetGuidByName` resolve live entities.
- **Placed entities stream; they are not preloaded.** Each fixed step steps the `StreamingWorld` with `player.pos` as the viewer, exempting the vehicle the hero rides from a dynamic layer's unload, and replays its collision deltas into the persistent broadphase. A streaming error panics with `[stream] <error>`.
- **Hero locomotion comes from the hero's template.** `load_world_data` takes the hero template name (`mattias` / `chris` / `jen`), resolves its `HumanAnimationSet` identity through `HumanAnimData`, and loads the Upright idle / walk / run for the unarmed (`Bare`) equipment class. An idle, walk or run that is in no animgroup binding to the hero model fails the load; a missing swim clip is only logged.
- **Hero look follows the costume byte.** `player_model_candidates(hero, costume)` tries the wardrobe costume's model (`_tCharacterMap.models[costume]`, 1-based; 0 = none), then the hero's base model, then `pmc_hum_mattias_v3`. The upgrade tier (`@0x4E`) picks the retail spawn template; its own models are not read, so it affects only the look label.
- **Resident audio is all-or-error.** The load thread reads the resident wavebank, soundbank and sounddb bodies (`mercs2_engine::asset::load_resident_audio`); `setup` installs them with `ResidentAudio::install`, and a table that does not parse panics with its kind named.
- **Ambient population is data-driven.** The load thread reads the `PopulationList` unit lists and unit templates (`game_world::PopulationData`) and builds every model the `layers_static` spawners' lists can spawn (`game_world::load_population_models`). `setup` hands the runtime the data, registers the spawners (a bad spawner panics with `[population]`) and each Character unit's bind palette and idle. Each fixed step, `tick_population` draws from the game's one random state (`GameScriptHost::game_rng()`).
- **The live bridge runs on a worker thread but evaluates on the main thread.** The Lua VM is `Rc<RefCell<…>>`, so `BridgeHost` accepts connections on a worker thread and hands each chunk across a channel to `Mercs2Game::update`, which evaluates it and answers in the bridge's framing. `BridgeHost::start()` returns `None` if `127.0.0.1:27050` is already held (the retail ASI, or another instance); the game then runs without a console attach.
- **Destruction intents are realized here.** `StartEmitter` starts an impact-fire emitter at the entity's origin; `CreateObject` spawns its `template()` model at the entity's origin when that model is resident in the scene and counts it otherwise (see [mercs2_destruction](mercs2_destruction)).

## See also

- [mercs2_engine](mercs2_engine) — the engine this crate boots in-process, including the front end (`shell`)
- [mercs2_gfx](mercs2_gfx) · [mercs2_bink](mercs2_bink) — the Flash player and Bink decoder the front end runs on
- [mercs2_core](mercs2_core) — the ECS `World` and components the game spawns
- [mercs2_bridge](mercs2_bridge) — the live-REPL protocol `bridge_host` serves
- [mercs2_script](mercs2_script) — the Lua host, reached through the engine
- [mercs2_formats](mercs2_formats) — the `save`/profile reader that supplies the boot state
- [mercs2_destruction](mercs2_destruction) — the destruction mechanism whose intents the game drains
- [Architecture](Architecture) · [Getting-Started](Getting-Started)
