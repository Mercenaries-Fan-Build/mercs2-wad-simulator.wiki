# Architecture

A module map of the engine reimplementation — a native, 64-bit Rust + wgpu engine
that opens the retail `vz.wad`, streams the open world, hosts the game's own Lua,
and ticks an ECS simulation. This page is the crate graph and the seams between
subsystems; each crate has its own page for the detail.

The one principle that decides where everything lives, taken from the source
(`mercs2_engine/src/lib.rs`):

> **mechanism → engine; selection / content / tunables → game.**

The engine knows *how* to stream a world, run a render graph, host Lua, and tick a
fleet of subsystems. It knows nothing Mercenaries-specific. Which hero spawns,
where the PMC interior sits, what the shell menu offers — all of that is in the
game crate, on top.

## The two foundations

Everything rests on two crates at the bottom of the graph:

- **[mercs2_core](mercs2_core)** — the simulation spine, with no workspace
  dependencies at all. It owns the entity `World` (over `hecs`), the fixed-timestep
  `Time` clock, the ordered `Schedule`, and the shared component vocabulary
  (`Transform`, `ModelRef`, `Health`, `Human`, `Destructible`, …). It also carries
  three keystone mechanisms every subsystem plugs into — the reflection/component
  registry, the name-hash event bus, and the master frame `LayerStack` — plus the
  world-streaming *decision* core, which emits a `StreamDiff` for a host to execute
  (no I/O, no GPU here).
- **[mercs2_formats](mercs2_formats)** — the byte-decode boundary. WAD / FFCS /
  ASET / UCFX parsing, the codecs, and the single implementation of the engine's
  name hash (`pandemic_hash_m2`), so there is exactly one and no drift. Its one
  workspace dependency is [loadprobe](loadprobe): the `load_ladder` module re-exposes
  loadprobe's phase ladder so the mod runtime's load triggers and the game-log scorer
  agree on every phase index.

The carve rule that keeps the graph clean: **a subsystem crate depends on
`mercs2_core` and `mercs2_formats`, and nothing else** — every subsystem crate's
`Cargo.toml` holds to it. There are no subsystem → subsystem edges. Where one
system needs another's data, the contract is a *seam in core* — the
`PhysicsQuery` and `LocomotionQuery` traits (with the `WaterColumn` record
`LocomotionQuery::water_column` returns) — so the consumer compiles against the
seam, not the implementation. `mercs2_physics`'s `StaticCollision` implements
`PhysicsQuery`; the engine's `SceneLocomotion` implements both.

## The center: engine and game

- **[mercs2_engine](mercs2_engine)** — the hub, a pure library (no binary, no
  `main`). It provides the application shell (`app::run`: one `winit` loop that owns
  the window, the GPU, `Time`, the fixed step, raw input and the loading screen, with
  an `app::Game` implementor supplying policy through hooks), the streaming world
  (`game_world::run_game_world`), the asset layer (`AssetSource`: base `vz.wad` plus
  an ordered overlay/patch stack, resolved last-wins, over the `AssetRegistry`
  block-residency tables whose insert is first-wins), a named-node render graph
  (pass order recovered from `FUN_00466d40`), the Lua host (`script_host`
  implements `mercs2_script`'s `EngineHost`), the per-frame simulation tick, and the
  front end (`shell`: the scripts `shell.wad` ships, driven over Flash widgets, with
  the intro and menu movies played by `movie`).
  It **owns and re-exports the mechanism crates** — `mercs2_engine::physics`,
  `::anim`, `::audio`, `::combat`, `::decal`, `::faction`, `::gfx`, `::player`,
  `::population`, `::script`, `::vehicle`, `::ai`, plus `::water_sim`
  (`mercs2_water`) and `::widgets` (`mercs2_ui`), named so to avoid the engine's own
  `water` and `ui` render modules — and `::mesh` (`mercs2_mesh`), so a consumer can
  depend on the engine alone. Two of its mechanism dependencies are not re-exported:
  `mercs2_destruction` is reached through the engine's `destruction` module, which
  re-exports its vocabulary, and [mercs2_bink](mercs2_bink) is used only inside the
  `movie` module. The graph is cycle-free (no mechanism depends back on the engine).
- **[mercs2_game](mercs2_game)** — the exe. There is no separate engine binary;
  the game drives the engine *in-process*. By default it opens the shipped front end
  (the engine's `shell`, over the `SaveGames\*.profile` slots); `--dev-menu` opens
  the native menu instead (Continue / New Game / Load Game / Quit), and the chosen
  save boots the full third-person world; a positional `.profile` path boots that
  save directly. It holds everything Mercenaries-specific — the three heroes
  (`hero`), the PMC HQ interior (`pmc`), the native menu (`menu`), the boot/render
  path (`world`), the bridge server (`bridge_host`) — and reaches every subsystem
  through `mercs2_engine::…`. Its workspace dependencies are `mercs2_engine`,
  `mercs2_core`, `mercs2_formats` and `mercs2_bridge`.

## Lua

One VM for the whole workspace — a hard constraint, because two vendored Luas
exporting the same unprefixed `lua_*` symbols put one implementation's `lua_State`
through the other's functions: a crash at run time, not a link error.

- **[mercs2_luac](mercs2_luac)** — the game's Lua 5.1.5 flavour (float
  `lua_Number`, 32-bit `size_t`), vendored, plus a compiler that emits the exact
  LuaQ header the retail VM accepts and verifies it before returning. Its
  `parity_retail` test (built with the `retail` feature) diffs the compiler's output
  against the bytecode retail shipped. It exposes the whole VM as raw FFI (`sys`) so
  the script host and the compiler share one library.
- **[mercs2_script](mercs2_script)** — the host binding layer: the VM, the module
  system (`import` / `inherit` / `dynamic_import`), and the engine binding surface
  (37 namespaces / 1092 required cfuncs, pinned by its `coverage_report` test), called through an
  `EngineHost` seam that the engine implements. Most subsystem calls are forwarded
  through that seam; two crates it links directly, because `EngineHost` hands out
  their state and the binding bodies call it: [mercs2_ui](mercs2_ui) (the `Hud.*` /
  `Gui.*` widget tree and markers) and [mercs2_player](mercs2_player) (the 107
  `Player.*` cfuncs).

## The subsystems

Each is its own crate, owned and re-exported by the engine, depending only on
core and formats. They tick over the shared `World`.

| Crate | Owns |
|---|---|
| [mercs2_physics](mercs2_physics) | The collision world (`StaticCollision` behind `PhysicsQuery`), the XZ-grid broadphase that streaming feeds per unit, authored Havok `PHY2` collision decode, the character controller, the death ragdoll and minimal prop/debris dynamics. |
| [mercs2_anim](mercs2_anim) | Human animation runtime: data-driven clip selection, per-entity playback with crossfade, pose sampling and blending, two-bone foot IK, and the skeleton side of the ragdoll handoff. |
| [mercs2_combat](mercs2_combat) | `wpn_*` weapon stats, firing, projectiles, homing/lock-on, the hull/node damage and staggered-explosion solver, inventory, and the `Weapon` / `Airstrike` cfunc bodies. |
| [mercs2_vehicle](mercs2_vehicle) | The custom raycast drive model, the command-ring control transport, vehicle/on-foot camera modes, and the `Vehicle.*` / `Camera.*` bodies. |
| [mercs2_audio](mercs2_audio) | Sound DB, soundbanks and wavebanks, the software mixer and voice pool, the dual-deck music FSM, VO, and 3D positional audio (`Sound.*` / `VO.*`). |
| [mercs2_faction](mercs2_faction) | The combat → infraction → attitude → pursuit loop; emits relation-write intents for the matrix in AI. |
| [mercs2_population](mercs2_population) | The `PgSysPopulation` tick: death retirement, the four-family simple-spawner pool, unit choice over `PopulationList`, and the density gate. |
| [mercs2_player](mercs2_player) | The per-slot player object, the profile/economy singleton, possession, disguise, the play-area fence, PDA/satellite mode, on-foot locomotion. |
| [mercs2_water](mercs2_water) | Watermap parse and query, the swim-state FSM driver, buoyancy/drag force math, the surface-wave field, the `AiWaterZone` tag. The water render pass is in the engine. |
| [mercs2_destruction](mercs2_destruction) | The health → state-machine → node-enable pipeline, emitting debris/emitter intents the engine drains. |
| [mercs2_decal](mercs2_decal) | The `decaltable` loader, the projected-decal instance pool, the decal-suppression tags. The GPU draw is in the engine. |
| [mercs2_ai](mercs2_ai) | The 1024-slot action bus, the `[-100, 100]` relation matrix, per-entity perception, the `Ai*` components. There is no planner: the retail AI brain is data and Lua over the action bus. |
| [mercs2_ui](mercs2_ui) | The retained HUD widget tree behind `Hud.*` and the world-space marker set behind `Gui._Marker*` — state only, no rasterizer. |

Plus [mercs2_mesh](mercs2_mesh) (UCFX container → indexed geometry, depending on
`mercs2_formats` alone so tools can use it without wgpu/winit; re-exported as
`mercs2_engine::mesh`), and the two movie crates the front end draws with:
[mercs2_gfx](mercs2_gfx) (the Scaleform GFx movie player — ActionScript VM, stage,
tessellation, text — depending on `mercs2_formats` alone and owning no GPU state;
re-exported as `mercs2_engine::gfx`) and [mercs2_bink](mercs2_bink) (the Bink 1
`BIKi` decoder for `Data\Movies\*.bik`, with no workspace dependencies). Two more crates follow the carve rule but stand *outside*
the engine graph — no workspace crate depends on them, so the engine neither ticks
nor re-exports them: [mercs2_jobs](mercs2_jobs) (the Pimp worker-pool / fork-join
mechanism) and [mercs2_net](mercs2_net) (the Layer-1 replication decision and
two-player session model).

## Hosts around the engine

- **[mercs2_bridge](mercs2_bridge)** — the client and server for the live-REPL
  protocol (`<<<RUN>>>` / `[queued]` / `<<<END>>>` on loopback `127.0.0.1:27050`)
  that the `lua-bridge` Shipment's ASI answers inside the retail game, plus the
  client for the Lua debug protocol (`mercs2_formats::lua_debug`) over the same
  port's WebSocket. The REPL client is rate-limited and timeout-bounded.
  `mercs2_game` serves the REPL protocol: a worker thread accepts connections and
  hands each chunk to the main thread, which evaluates it on the engine's Lua VM in
  `Mercs2Game::update`.
- **[mercs2_autoplay](mercs2_autoplay)** — runs the shipped Lua headless on the
  engine's script host against the real `vz.wad` and records every call as NDJSON.
  It depends on `mercs2_engine`, `mercs2_core` and `mercs2_formats`.
- **[mercs2_workshop](mercs2_workshop)** — the GUI host: browse, inspect and remix
  the game's assets on the engine's own `Scene` renderer without booting the game
  (pages Inspect · Saves · Driving · Missions · Systems · Shipment · Settings, with
  Live and Log). It depends on the engine directly, on
  [mercs2_quartermaster](mercs2_quartermaster) for Shipments, on the bridge for the
  Live page's read-only link and the Missions page's debugger, on
  [loadprobe](loadprobe) for its game-log reader (`live_log`), and on `mercs2_audio`,
  `mercs2_destruction`, `mercs2_luac`, `mercs2_core` and `mercs2_formats`.
- **[mercs2_mod_runtime](mercs2_mod_runtime)** — `m2-sdk.dll`, the in-process mod
  runtime for the *retail* game: the one shared layer every Mercenaries 2 ASI
  imports, owning the process-wide state that works only as a single instance
  (MinHook, the log-stream subscription, the load ladder, the shader queue, the Lua
  host, per-module log files). It builds for `i686-pc-windows-gnu` only, so it is
  its own Cargo workspace, listed under `exclude` in the main workspace; build it
  from its own directory, where its `rust-toolchain.toml` and `.cargo/config.toml`
  apply. It depends on `mercs2_formats` (the published crate) for the logic behind
  its INI, Lua-stack, shader-registry, load-ladder and display-mode handling, and on
  [mercs2_exemap](mercs2_exemap) (the Lua debugger names engine bindings from the
  game's own `luaL_Reg` registry and labels the running build).

## The dependency shape

```mermaid
graph TD
  core[mercs2_core]
  lp[loadprobe]
  fmt[mercs2_formats]
  luac[mercs2_luac]
  script[mercs2_script]
  mesh[mercs2_mesh]
  engine[mercs2_engine]
  game[mercs2_game]
  bridge[mercs2_bridge]
  subsys["subsystems: physics · anim · combat · vehicle ·
          audio · faction · population · water ·
          destruction · decal · ai"]
  ui[mercs2_ui]
  player[mercs2_player]
  gfx[mercs2_gfx]
  bink[mercs2_bink]

  lp --> fmt
  core --> script
  fmt --> script
  luac --> script
  ui --> script
  player --> script
  core --> subsys
  fmt --> subsys
  core --> ui
  fmt --> ui
  core --> player
  fmt --> player
  fmt --> mesh
  fmt --> gfx
  gfx --> engine
  bink --> engine
  core --> engine
  fmt --> engine
  mesh --> engine
  script --> engine
  subsys --> engine
  ui --> engine
  player --> engine
  engine --> game
  core --> game
  fmt --> game
  bridge --> game
```

Read top-down: `mercs2_core` and `mercs2_formats` are the roots; the subsystems
and the Lua stack sit on them; the engine owns and re-exports the lot; the game
is the consumer at the top. Every arrow points *down* the page toward the
dependent — no cycles. The only edges between the crates the engine re-exports are
`mercs2_script` → `mercs2_ui` and `mercs2_script` → `mercs2_player`; the subsystems
themselves never depend on one another.

## See also

- [mercs2_core](mercs2_core) · [mercs2_engine](mercs2_engine) ·
  [mercs2_game](mercs2_game) — the spine, the hub, and the exe
- [mercs2_formats](mercs2_formats) · [mercs2_mesh](mercs2_mesh) — the decode layer
- [mercs2_gfx](mercs2_gfx) · [mercs2_bink](mercs2_bink) — the front end's movie players
- [mercs2_luac](mercs2_luac) · [mercs2_script](mercs2_script) — the one Lua
- [mercs2_mod_runtime](mercs2_mod_runtime) — the retail game's shared mod runtime
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the asset pipeline that feeds it
- [Home](Home) · [Getting-Started](Getting-Started)
