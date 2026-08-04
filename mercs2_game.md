# mercs2_game

The Mercenaries 2 game exe: it boots the asset-agnostic engine from the player's real save (`.profile` → `SaveState` → world), and holds every Mercenaries-specific decision that drives it.

**Kind:** binary crate (`[[bin]] mercs2_game`, `src/main.rs`). **Maturity:** mature — a real, working boot path (retail shell menu → save browser → a fully-loaded third-person world) plus a large fleet of headless dev/diagnostic subcommands, not a stub. **Key dependencies:** [mercs2_engine](mercs2_engine) (the asset-agnostic engine, driven in-process), [mercs2_formats](mercs2_formats) (`save` — the profile/`SaveState` reader), [mercs2_core](mercs2_core) (ECS components it spawns), [mercs2_bridge](mercs2_bridge) (the live-REPL protocol it serves); plus `winit`/`wgpu`/`pollster` shared with the engine.

## What it is / why it exists

This is the **game** layer. The core principle: no Mercenaries-specific data lives in the engine — it lives here. The engine is asset-agnostic; `mercs2_game` configures and boots it from the player's actual save.

There is **no separate engine binary**. `mercs2_game` *is* the game exe: it calls [mercs2_engine](mercs2_engine)'s public entry points in-process, so `cargo run -p mercs2_game` rebuilds a fresh engine and opens the window itself.

Everything Mercenaries-specific is concentrated in four internal modules — the hero identity, the PMC HQ interior layout, the shell menu, and the boot/render path — while the engine stays generic. The game reaches every mechanism (physics / combat / ai / anim / audio / vehicle / decal / population / faction / water / ui, plus the Lua script host) through `mercs2_engine::…`, which owns and re-exports them. In the project's own terms, the game is the Mrx *rules* layer implementing the engine's seams (`EngineHost`, `Game`) — content driving mechanism, not the mechanism itself.

The default boot is the authentic retail shell flow:

1. Enumerate `SaveGames\*.profile` with a header-only parse (`menu::scan_slots`) and open on the native main menu / save browser (`menu.rs`).
2. The picked slot's profile is parsed to header + `SaveState` — active contract, mission flow chain, the `vz_state_*` world-state overlays to activate, playtime — via `mercs2_formats::save`.
3. The game hands `mercs2_engine::app::run` a `world::Mercs2Game`: the full third-person world (terrain, heightmap, player avatar + clips, c3 cells, placements, the PMC HQ interior and its furniture, exterior props, lights/FX, watermap, resident audio, hero spawn).

The hero starts at the authentic game-start **PMC interior spawn**, `(3794.0427, 450.7505, -3911.0322)` (`MrxUtil._TeleportHero`, off-map high-Y), which `pmc::derive_interior_spawn` can also re-derive from data (the `HqInterior` actor position `{3750, 450, -3840}` from `mrxhq.lua:657` plus the `hp_playerA_enter` hardpoint in the hall mesh's HIER).

## Where it fits

Section: **Engine — core & hosts**. `mercs2_game` sits at the top of the engine graph — it is the consumer that ties the pieces into a runnable game.

Depends on:
- [mercs2_engine](mercs2_engine) — the whole engine, driven in-process; every subsystem is reached through it.
- [mercs2_formats](mercs2_formats) — `save`: profile header (hero byte `@0x4D`, upgrade tier `@0x4F`, timestamp `@0x24`, cash, fuel, playtime) plus the zlib Lua `SaveSingleton` payload.
- [mercs2_core](mercs2_core) — the ECS components (`Transform` / `ModelRef` / `AnimState` / `SkinPalette`) it spawns into the engine's `World`.
- [mercs2_bridge](mercs2_bridge) — the live-bridge REPL `Server`, so the same console that drives the retail game through Wally's ASI can drive this engine over the same loopback socket.

Nothing in the workspace depends on `mercs2_game`; it is a leaf binary. The Lua host and fleet-sim cluster (script_host / runtime / gameplay / spawn) live **inside** the engine — Lua is a core engine pillar, married to the live engine systems — so the game reaches [mercs2_script](mercs2_script) through `mercs2_engine::…` rather than depending on it directly.

## Usage

Assets come from the installed retail `vz.wad`; saves are a separate root. Both resolve from the command line and neither requires the Windows registry (see the resolution order below).

```sh
# Retail boot: main menu → save browser → world.
cargo run -p mercs2_game

# Boot a specific save directly (no menu).
cargo run -p mercs2_game -- "C:\Users\<you>\Documents\My Games\Mercenaries 2\SaveGames\auto_634304EA.profile"

# Print the boot-state (profile, contract, flow chain, active missions,
# vz_state overlays, spawn) without opening a window.
cargo run -p mercs2_game -- --plan
```

### The two roots: install and saves

| Root | Flag | Environment | Last resort |
|---|---|---|---|
| install (assets) | `--game-dir <path>` (alias `--wad`) | `MERCS2_GAME_DIR`, then `VZ_WAD` | the EA Games registry key (Windows only) |
| saves (`*.profile`) | `--saves-dir <path>` (alias `--saves`) | `MERCS2_SAVES_DIR` | `$USERPROFILE`/`$HOME` `Documents/My Games/Mercenaries 2/SaveGames`, then `<install>/SaveGames` |

The install flag takes the install root, its `data` folder, or `vz.wad` itself. The registry key (`HKLM\SOFTWARE\WOW6432Node\EA Games\Mercenaries 2 World in Flames\Install Dir`) cannot be the sole source — it is Windows-only and absent for a copied-off `data` folder, a Wine/Proton prefix, or an install that never wrote it. With no `vz.wad` from any source the binary exits with a hint.

### Other boot modes

| flag | effect |
|---|---|
| `--stream` | alternate free-fly streaming world (`mercs2_engine::game_world::run_game_world`) at the PMC spawn, with the save's overlays |
| `--interior-orbit` | adds the debug orbit camera to the interior |

### Dev / diagnostic subcommands

Headless unless noted; all args are parsed in `main.rs` — the *engine* never parses args.

| flag | effect |
|---|---|
| `--time-load` | full interior load with no window, timing each of the 14 load stages |
| `--interior-assemble` | assemble the PMC interior from the newest save and report floor/furniture Ys (`MERCS2_FURNDBG=1` adds per-item floor Ys) |
| `--find-mesh <name\|0xHASH>` | search every WAD in the install (vz/English/shell/Loading) for a mesh |
| `--dump-asets` | dump every ASET row in vz.wad as `name_hash type_id primary` |
| `--comps [block]` | COMP-type inventory of a block (default 667, the PMC interior overlay) |
| `--interior-placements [block]` | every `ModelName` placement in a block: hash, pos, quat, yaw, offset from spawn |
| `--hall-hunt` | scan vz.wad models for the room-sized mesh whose local bbox encloses the player-enter hardpoint (IDs the interior hall shell) |
| `--tex-audit <0xMODEL>` | per-texture ASET rows for a model, per-block dims/body size, and whether a block carries the FULL mip0 or only the resident tail |
| `--tex-locate <0xHASH>` | scan every block's entry table for a texture chunk (finds streaming copies that aren't ASET-indexed) |
| `--coll-probe` | build the hall collision soup and walk the player each cardinal direction, reporting distance before sticking |
| `--c3-flat` | scan c3 models for flat, floor-sized meshes |

Probe tests that need the real install are `#[ignore]`d:

```sh
cargo test -p mercs2_game --test hardpoint_probe    -- --ignored --nocapture
cargo test -p mercs2_game --test spawn_marker_probe -- --ignored --nocapture
cargo test -p mercs2_game --test audio_wad_probe    -- --ignored --nocapture
```

### Internal modules

Binary crate — no public API surface; these are the internal seams:

- **`world`** — the render/boot path: `Mercs2Game` (the engine's `Game` impl), `WorldData`, the 14-phase `load_world_data`, TPS/free camera toggle, player-controller wiring, collision, audio hand-off. `LOAD_PHASES` (`terrain, heightmap, vertices, player, clips, cells, placements, interior, props, interior props, lights + fx, watermap, resident audio, hero spawn`) is the loading bar's single source of truth.
- **`pmc`** — PMC HQ interior: spawn/actor constants, `derive_interior_spawn`, `load_pmc_interior`, `RecruitUnlocks`, `Stockpile`.
- **`hero`** — the three playable heroes: `HEROES`, `hero()`, `look_label()`, `player_model_candidates()`.
- **`menu`** — shell menu + save browser: `SaveSlot`, `scan_slots`, `Menu`, `MenuAction`, `Nav` — the retail Lua shell state machine (`ChangeShellState("newGame"|…)`) reimplemented natively with the same option identity set (`autoContinue` / `newGame` / load / `quitGame`).
- **`bridge_host`** — serves the live-bridge REPL over loopback so the Workshop console can attach (see the gotcha below).

## Key concepts / gotchas

- **The save's `vz_state` layers are folded in, but the PMC interior overlay is not.** The engine loads the interior ROOM (shells + furniture, by path) as static geometry at the spawn, because the room shells don't resolve via the streaming name-hash overlay recipe. Adding `vz_state_pmcinterior` to the layer list would double-load the furniture — hence `INTERIOR_OVERLAYS` is empty.
- **One World.** The ECS `World` is owned by the engine (`app::run`) and lent to the game via `Ctx`. The game must not keep its own — models spawned into a second World never render.
- **Hero look follows the upgrade tier, not a costume.** Tier 0 = the base model; Mattias tier 3 = `pmc_hum_mattias_v3` ("MetalHead"). Tier 1/2 and the Chris/Jen tier models are not yet extracted from their templates and fall back to the base model. Every observed save stores costume `0` (wardrobe unused), so the costume byte's FILE offset is not located — the engine-object offset (`+0x63`) is proven, the file byte is not. (Hero byte 1 mattias / 2 chris / 3 jen is engine-coded; object offsets `+0x61` character / `+0x62` upgrade / `+0x63` costume.)
- **The live bridge runs on a worker thread but evaluates on the main thread.** The Lua VM (`mercs2_engine::script::ScriptHost`) is `Rc<RefCell<…>>`, so it may only be touched from the engine's main thread. `BridgeHost` accepts connections on a worker thread (blocking sockets must not stall the render loop), then hands each chunk across a channel to `Mercs2Game::update`, which evaluates it and answers — exactly the ASI's own "chunk queues to the next engine frame" model. `BridgeHost::start()` returns `None` if the default REPL port is already held (retail ASI running, or another reimpl instance); the game then simply runs without a console attach rather than failing to boot.
- **Exterior props are bounded:** only meshes within 400 m of the spawn, capped at 200 distinct meshes.
- **The interior boot still runs `mercs2_engine::script_host::run_interior_boot`** (the authentic `MrxUtil.SpawnActor` path) through the engine's public API; only the geometry realization (`pmc::load_pmc_interior`) lives in this crate.

## See also

- [mercs2_engine](mercs2_engine) — the asset-agnostic engine this crate boots in-process
- [mercs2_core](mercs2_core) — the ECS `World` and components the game spawns
- [mercs2_bridge](mercs2_bridge) — the live-REPL protocol `bridge_host` serves
- [mercs2_script](mercs2_script) — the Lua host, reached through the engine
- [mercs2_formats](mercs2_formats) — the `save`/profile reader that supplies the boot state
- [mercs2_destruction](mercs2_destruction) — the destruction mechanism the world's props reach through the engine
- [Architecture](Architecture) · [Getting-Started](Getting-Started)
