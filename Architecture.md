# Architecture

A module map of the engine reimplementation — a native, 64-bit Rust + wgpu engine
that opens the retail `vz.wad`, streams the open world, hosts the game's own Lua,
and ticks an ECS simulation. This page is the current-state crate graph and the
seams between subsystems; each crate has its own page for the detail.

The one principle that decides where everything lives, taken from the source:

> **mechanism → engine; selection / content / tunables → game.**

The engine knows *how* to stream a world, run a render graph, host Lua, and tick a
fleet of subsystems. It knows nothing Mercenaries-specific. Which hero spawns,
where the PMC interior sits, what the shell menu offers — all of that is in the
game crate, on top.

## The two foundations

Everything rests on two leaf crates that depend on nothing else in the workspace:

- **[mercs2_core](mercs2_core)** — the simulation spine. It owns the entity
  `World` (over `hecs`), the fixed-timestep `Time` clock, the ordered `Schedule`,
  and the shared component vocabulary (`Transform`, `ModelRef`, `Health`,
  `Human`, `Destructible`, …). It also carries three keystone mechanisms every
  subsystem plugs into — the reflection/component registry, the name-hash event
  bus, and the master frame `LayerStack` — plus the world-streaming *decision*
  core, which emits a `StreamDiff` for a host to execute (no I/O, no GPU here).
- **[mercs2_formats](mercs2_formats)** — the byte-decode boundary. WAD / FFCS /
  ASET / UCFX parsing, the codecs, and the single implementation of the engine's
  name hash (`pandemic_hash_m2`), so there is exactly one and no drift.

The carve rule that keeps the graph clean: **a subsystem crate may depend on
`mercs2_core` and `mercs2_formats`, and nothing else.** There are no
subsystem → subsystem edges. Where one system needs another's data, the contract
is a *trait in core* — `PhysicsQuery`, `LocomotionQuery`, `WaterColumn` — so the
consumer compiles against the seam, not the implementation.

## The center: engine and game

- **[mercs2_engine](mercs2_engine)** — the hub, a pure library (no `main`). It
  provides the application shell (one `winit` loop, a wgpu device/surface, the
  fixed-step tick, the loading screen), the streaming world, the asset layer
  (`AssetSource`: base `vz.wad` plus an ordered overlay/patch stack, last-writer-
  wins, over a first-wins block-residency registry), a named-node render graph,
  the Lua host, and the per-frame simulation tick. It **owns and re-exports every
  mechanism crate**, so a consumer can depend on the engine alone; the graph is
  cycle-free (no mechanism depends back on the engine).
- **[mercs2_game](mercs2_game)** — the exe. There is no separate engine binary;
  the game drives the engine *in-process*, booting the player's real save into a
  fully-loaded third-person world, and holds everything Mercenaries-specific (the
  heroes, the PMC HQ interior, the shell menu, the boot/render path). It reaches
  every subsystem through `mercs2_engine::…`.

## Lua

One VM for the whole workspace — a hard constraint, because two vendored Luas
exporting the same C symbols is a runtime crash, not a link error.

- **[mercs2_luac](mercs2_luac)** — the vendored Lua 5.1 VM plus a compiler
  verified byte-for-byte against retail's shipped bytecode. The single Lua.
- **[mercs2_script](mercs2_script)** — the host binding layer: it runs the
  shipped ~370-module Lua corpus on that VM and installs the game's cfuncs behind
  an `EngineHost` seam that the engine implements. Subsystem calls (sound,
  vehicle, combat, faction, population) are forwarded through that seam rather
  than linking the subsystem crates directly.

## The subsystems

Each is its own crate, owned and re-exported by the engine, depending only on
core (and often formats). They tick over the shared `World`.

| Crate | Owns | Notes |
|---|---|---|
| [mercs2_physics](mercs2_physics) | Collision queries, character controller | Exact-math queries recovered from the Havok call sites; implements `PhysicsQuery`/`LocomotionQuery`. Full rigid-body dynamics and MOPP broadphase are deferred. |
| [mercs2_anim](mercs2_anim) | Skeletal animation sampling & blending | Live-validated against retail; ragdoll and FaceFX are backlog. |
| [mercs2_combat](mercs2_combat) | Weapons, damage, hit resolution | Implemented and tested; the damage falloff math is a stand-in pending a live read. |
| [mercs2_vehicle](mercs2_vehicle) | Vehicle simulation | Cars/bikes/tanks fully simulated; boats/heli/jet are routed but not yet simulated; tuning floats are `CONFIRM-LIVE`. |
| [mercs2_audio](mercs2_audio) | Soundbank/wavebank decode & playback | Unusually complete for a system crate; verified end-to-end on retail data. |
| [mercs2_faction](mercs2_faction) | Combat → infraction → attitude → pursuit loop | Emits relation-write intents; the relation matrix itself lives in AI. |
| [mercs2_population](mercs2_population) | Ambient spawner / crowd mechanism | Owns the engine-side mechanism; stops at documented seams (spawn worker, ambient driver). |
| [mercs2_player](mercs2_player) | Player state, inventory, controller surface | Reconstructed against the full cfunc map; not yet fully host-wired. |
| [mercs2_water](mercs2_water) | Watermap parse, swim FSM, force math | Simulation implemented; the render pass is out of scope by design. |
| [mercs2_destruction](mercs2_destruction) | Runtime destruction state machine | Small, focused, wired into the engine and the live console. |
| [mercs2_decal](mercs2_decal) | Decal table, pool, suppression | Engine-side bookkeeping is complete; the GPU draw is a render seam. |
| [mercs2_ai](mercs2_ai) | AI mechanism (relation matrix, action table) | A deliberately narrow slice — the mechanism, not a full brain; there is no planner, by design. |
| [mercs2_ui](mercs2_ui) | Retained HUD widget tree / scene-graph state | Owns UI state only; no GFx rasterizer, and the input-extension half is not yet present. |

Plus [mercs2_mesh](mercs2_mesh) (UCFX container → indexed geometry, on the render
path, re-exported as `mercs2_engine::mesh`). Two more crates stand *outside* the
engine graph — complete and tested, but not yet dependencies of the engine, so
neither is ticked or re-exported: [mercs2_jobs](mercs2_jobs) (the worker-pool /
fork-join mechanism, awaiting a consumer) and [mercs2_net](mercs2_net) (a narrow,
tested first net layer; the wire bytes and category mapping are not yet recovered).

## Hosts around the engine

- **[mercs2_bridge](mercs2_bridge)** — a small client/server for the live REPL
  protocol. The game host serves it over loopback so a console (the Workshop's,
  or the one that drives the retail game through an ASI) can attach and evaluate
  Lua against the running engine.
- **[mercs2_workshop](mercs2_workshop)** — the GUI host: asset inspector, glTF
  import/retarget, texture codec, mod publish with a load self-test, and a dock
  over the Quartermaster. A client of the authoring toolchain, driving the engine
  through the bridge.

## The dependency shape

```mermaid
graph TD
  core[mercs2_core]
  fmt[mercs2_formats]
  luac[mercs2_luac]
  script[mercs2_script]
  mesh[mercs2_mesh]
  engine[mercs2_engine]
  game[mercs2_game]
  subsys["subsystems: physics · anim · combat · vehicle ·
          audio · faction · population · player · water ·
          destruction · decal · ai · ui"]

  fmt --> luac
  core --> script
  luac --> script
  core --> subsys
  fmt --> subsys
  core --> mesh
  fmt --> mesh
  core --> engine
  fmt --> engine
  mesh --> engine
  script --> engine
  subsys --> engine
  engine --> game
```

Read top-down: `mercs2_core` and `mercs2_formats` are the roots; the subsystems
and the Lua stack sit on them; the engine owns and re-exports the lot; the game
is the single consumer at the top. Every arrow points *up* the graph — no cycles,
and no subsystem-to-subsystem edges.

## Where the reimplementation is honestly early

The engine boots the retail world, streams it, and runs a real render path — but
several areas are minimal or seam-only, and are documented as such rather than
faked:

- **The render graph is largely seams.** The pass *order* is recovered and real,
  and the existing passes were moved into ordered nodes, but a number of canonical
  passes (z-prepass, reflection/water-surface, vegetation, mirror, blob shadows,
  the canonical particle pass) are registered as no-op nodes that render nothing
  until implemented. Nothing about them is faked; they are explicit gaps.
- **`mercs2_jobs` and `mercs2_net` are mechanisms with no consumer yet** — each is
  complete and tested (a fork-join worker pool; a first net layer) but *not yet a
  dependency of the engine*, so neither is ticked or re-exported.
- **`mercs2_ui`** implements a deliberately narrow slice — UI scene-graph state
  without a GFx rasterizer, and without the input-extension half.
- **Vehicles** cover the ground classes; boats, helicopters and jets are routed
  but not simulated.
- **Many numeric tunables are `CONFIRM-LIVE`** — faithful reconstructions of
  behavior whose exact constants (light attenuation curves, damage falloff,
  vehicle tuning) await a read from the running exe, often because they are
  VMX128/SIMD in the dump.

The rule throughout: the exe is the oracle for observable behavior, and a gap is
recorded as a gap rather than papered over.

## See also

- [mercs2_core](mercs2_core) · [mercs2_engine](mercs2_engine) ·
  [mercs2_game](mercs2_game) — the spine, the hub, and the exe
- [mercs2_formats](mercs2_formats) · [mercs2_mesh](mercs2_mesh) — the decode layer
- [mercs2_luac](mercs2_luac) · [mercs2_script](mercs2_script) — the one Lua
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the asset pipeline that feeds it
- [Home](Home) · [Getting-Started](Getting-Started)
