# mercs2_core

The simulation spine of the Mercenaries 2 reimplementation: the entity `World`, the fixed-timestep clock, the ordered system schedule, and the shared component vocabulary — renderer- and asset-agnostic.

**Kind:** library. **Maturity:** mature — real, unit-tested implementation that every other sim crate compiles against; the deferred items are scope, not correctness. **Key dependencies:** [`hecs`](https://docs.rs/hecs) (ECS storage substrate) and [`glam`](https://docs.rs/glam) (matrix/vector math). Nothing else — deliberately.

## What it is / why it exists

`mercs2_core` is the kernel. It owns the entity/component `World`, the fixed-timestep clock, and the ordered system schedule, and it deliberately mirrors the original engine's architecture: reflection-registered components plus a fixed update tick with a *defined* system order. `hecs` supplies the storage; the *shape* follows the game, and **the exe is the oracle for observable behavior**.

It carries three "keystone" mechanisms the rest of the reimplementation plugs into, each traced back to a specific mechanism in the retail binary:

* **Keystone A — `registry`** the reflection / component-descriptor table (type-hash → class, `cdbsizes.ini` pool budgets, reflected field layout), from the shared component-class registrar `FUN_0064a770`.
* **Keystone B — `event`** the one name-hash event / RPC bus shared by GUI (`ToggleHud`), Net (`NetEventCallback`) and AI (`DirectAction`): ≤7 typed args, immediate dispatch plus a bounded deferred queue.
* **Keystone C — `frame`** the master frame spine — the 5-slot application `LayerStack` the engine's master tick (`FUN_004c14f0 → FUN_004c15e0`) climbs 0→4 each frame.

Around those sit the world-streaming decision core, the GUID map, the `ObjectFilter` script query, the global render/post-FX parameter state, and the `PhysicsQuery`/`LocomotionQuery` seams.

There is **no wgpu, no file I/O, and no asset knowledge** in this crate. Modules that decide things emit plain data (e.g. a `StreamDiff`) for the host to execute.

Canonical space ≡ game space: **left-handed, +Y up, +Z north, +X east** (`docs/coordinate_systems.md`). The asset-load basis transform is the identity.

## Where it fits

Section: **Engine — core & hosts**. This is the bottom of the dependency graph.

It depends on nothing in the workspace — only `hecs` and `glam`. The carve rule is that leaf crates depend on core (and [mercs2_formats](mercs2_formats)) and nothing else, which is why so much shared vocabulary lives here rather than in a system crate.

Depended on by essentially every sim and host crate: [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game), [mercs2_anim](mercs2_anim), [mercs2_combat](mercs2_combat), [mercs2_ai](mercs2_ai), [mercs2_vehicle](mercs2_vehicle), [mercs2_population](mercs2_population), [mercs2_player](mercs2_player), [mercs2_physics](mercs2_physics), [mercs2_water](mercs2_water), [mercs2_destruction](mercs2_destruction), [mercs2_script](mercs2_script), and more.

Two placement decisions worth calling out, both to keep leaves off each other:

* **The humanoid vocabulary lives in core, not in [mercs2_player](mercs2_player).** Every person in the world carries `Human` + `HumanState`; only the (≤`MAX_PLAYERS`) player-driven ones additionally carry `PlayerControlled`. That lets [mercs2_ai](mercs2_ai) / [mercs2_anim](mercs2_anim) / [mercs2_combat](mercs2_combat) act on people without an edge to the player crate.
* **The `PhysicsQuery` / `LocomotionQuery` seams are traits in core.** Sim systems compile against the *contract*, not the [mercs2_physics](mercs2_physics) / [mercs2_water](mercs2_water) implementation — there is no leaf→leaf edge.

Name hashing is **caller-supplied** throughout: `registry`, `event` and `guidmap` all key on a precomputed `u32`. The engine hash (`pandemic_hash_m2`) lives at the byte-decode boundary in [mercs2_formats](mercs2_formats), so there is one implementation and no drift.

## Usage

The three pieces you touch most are the `World`, the fixed-step `Time`, and the ordered `Schedule`.

```rust
use mercs2_core::{ModelRef, Schedule, Time, Transform, World};
use mercs2_core::glam::Vec3;

// World + fixed tick + ordered schedule.
let mut world = World::new();
world.spawn((
    Transform::from_translation(Vec3::new(3794.0, 451.0, -3911.0)),
    ModelRef { model: 0xA3C1_FABC },
));

let mut time = Time::new(60.0);          // 60 Hz fixed sim
let mut sched = Schedule::new();
sched.add_system("physics",   |_w, _t| { /* ... */ });
sched.add_system("animation", |_w, _t| { /* ... */ });  // registration order == tick order

// Fold one real (variable) frame delta in and drain as many fixed steps as it earned.
let steps = sched.run_fixed(&mut world, &mut time, 0.0166);
```

`run_fixed` returns the number of fixed sim steps executed this frame. A host that runs its own fixed-step body (streaming, animation) instead of a `Schedule` calls `Time::advance_frame(real_dt)` and loops that many times.

The keystones and the streaming core, in brief:

```rust
use mercs2_core::event::{Event, EventArg, EventBus};
use mercs2_core::frame::{LayerStack, LAYER_GAME};
use mercs2_core::streaming::{BlockUnit, EntityUnit, Extent2, StreamingConfig, StreamingManager};

// Keystone C — the master layer stack: boot at 0, climb to LAYER_GAME (4), one slot per advance.
let mut layers = LayerStack::booting();
while !layers.settled() { let _t = layers.advance(); }
assert_eq!(layers.active(), LAYER_GAME);

// Keystone B — the event bus: name-hash keyed, ≤7 typed args, deferred queue drained once per tick.
let mut bus = EventBus::new();
let toggle_hud = 0x1B2C_8599u32;              // caller hashes the name (pandemic_hash_m2)
bus.on(toggle_hud, |e: &Event| { let _ = &e.args; });
bus.emit_hashed(toggle_hud).arg(EventArg::Int(1)).queue();
let _dispatched = bus.dispatch_all();

// The streaming decision core: catalog in, StreamDiff out. No I/O, no GPU.
let mut mgr = StreamingManager::new(StreamingConfig::default());
mgr.add_block(BlockUnit {
    block: 3490,
    extent: Extent2::from_center_half(3794.0, -3911.0, 64.0),
    stream_out: 700.0,
    always_resident: false,
});
mgr.add_entity(EntityUnit { key: 1, pos: [3800.0, 451.0, -3900.0], dist: [100, 160, 60, 20] });
let diff = mgr.update([3794.0, 451.0, -3911.0]); // load/unload blocks, wake/hibernate, tier_changes
assert!(diff.load_blocks.contains(&3490));
```

### The shared components

Hand-typed hot-path components live at the crate root (`Transform`, `ModelRef`, `AnimState`, `SkinPalette`, plus `Health`, `Destructible`, `Human`, `HumanState`, `PlayerControlled`). The long tail of the ~220 native reflection classes will later hang off a hash-keyed blob component so Lua/ObjectScript can touch any of them the way the game does.

## Key concepts / gotchas

* **This crate never hashes names.** `registry`, `event` and `guidmap` key on a precomputed `u32`; callers pass the hash in. The single hash implementation lives in [mercs2_formats](mercs2_formats), so there is no drift.
* **Registration order is the tick order.** `Schedule` intentionally has no dependency solver. An auto-scheduler would reorder work away from the oracle.
* **`Time` clamps the backlog.** Real deltas are scaled by `timescale` (`0.0` = hard pause, `<1.0` = slow-mo), accumulated, and drained in `fixed_dt` chunks — but only up to `max_steps` per frame; on clamp the leftover accumulator is dropped to avoid a spiral of death after a long stall.
* **`Health` field order is *ours*, not the engine's.** This struct is `{cur, max}`; **retail stores `{max, cur}`** (`Object.GetMaxHealth` loads `[rec+0x00]`, `Object.GetHealth` loads `[rec+0x04]`). That costs nothing today because nothing memcpys a `RuntimeHealth` blob into it — but anyone parsing the component straight out of a WAD must use the engine order, not this declaration order. Also: `is_dead()` is `cur <= 0.0`, deliberately **not** `fraction() == 0.0` (a zero/negative `max` reads as fraction 0 while `cur` may still be positive).
* **`Destructible.delivered` is monotonic, and that is the whole point.** Deriving the destruction machine's position from the *current* health each tick walks it backwards on repair — a shed door would reattach. Retail delivers a damage message once; the machine only moves forward. The governing model is read from the entity's `ModelRef` (never stored on the `Destructible`), so the two can never disagree.
* **`ANY_STATE` is a real interned name, not a sentinel.** `0x27DE_7135` is literally `pandemic_hash_m2("*")`; the retail `ActionTable` stores the hash of an asterisk. It matches the `NONE_SENTINEL` in [mercs2_formats](mercs2_formats) numerically, duplicated here only because core depends on nothing but `hecs` + `glam`.
* **`MAX_PLAYERS = 2` is not a tunable.** The cap is a compile-time constant in three independent places in the exe; `Player.GetMaximumPlayers` merely *reports* an unrelated global that enforces nothing. Raising the reported maximum does not widen the roster.
* **`PlayerControlled` is a reimpl denormalization, not the engine's mechanism.** Retail's possession link is the single field `player+0x20`. This marker component is maintained by [mercs2_player](mercs2_player) so systems can widen a query to player-driven humans without depending on the player crate. Humanity is the base; player-control is an annotation — an entity does not change type when possession ends.
* **Two different LOD tiers compose.** The per-entity `HibernationControl` tier (class defaults 100/160/60/20) is distinct from the global memory-pressure tier (`GlobalLodGovernor`); the global tier acts as a *coarseness floor* on the per-entity tier inside `StreamingManager::update`.
* **c3 "tier" is a size index, not a LOD level.** `StreamingConfig::tier_stream_out` is indexed by loose-quadtree *depth* ≈ object size (big landmarks bucket shallow, small props deep) — not a detail level of a shared surface.
* **Streaming throttles only the additive direction.** `block_budget` / `entity_budget` cap loads and wakes per update; unloads and hibernations are never throttled.
* **Event-bus overflow is dropped, never blocked.** A full deferred queue increments `dropped_count()`; pushing past the 7-arg cap via `EmitBuilder::arg` drops the arg and sets `overflowed()`. Use `Event::try_push` when you want a hard `Err`.

## Status

The core (`World`, `Time`, `Schedule`, the keystones, the components, the streaming decision core) is mature and unit-tested. The crate's `DEFERRED.md` tracks non-blocking gaps, each tagged for whether it is a faithfulness blocker (most are not):

* **Region-catalog wiring** — `streaming::RegionCache` is built and delegated from `StreamingManager`, but no real regions are registered yet; they arrive once the `SphereRegion`/`CircleRegion`/`LineRegion` field-schema parsers exist in [mercs2_formats](mercs2_formats). Not a fidelity gap without a population system to cache in/out.
* **Full `PopulationSystem`** — the ambient-spawner half is a distinct, larger system (see [mercs2_population](mercs2_population)); core owns only the streaming-side slice.
* **Global LOD-budget thresholds from live capture** — the governor mechanics are faithful, but the concrete pressure thresholds are normalized stand-ins pending a read from the running exe. *(partial faithfulness blocker)*
* **Kept-ring capacity 8 vs 64** — defaults to the PC build's 8-slot ring; the Xbox build keeps 64. Configurable; an open confirm-live item.

Seams against other crates are explicit trait boundaries: `PhysicsQuery` / `RayHit` (implemented by [mercs2_physics](mercs2_physics)), `LocomotionQuery` / `WaterColumn` (fed by [mercs2_physics](mercs2_physics), [mercs2_water](mercs2_water) and the heightmap), and `SwimConfig` / `SwimState` (driven by [mercs2_water](mercs2_water), consumed by [mercs2_player](mercs2_player)).

## See also

* [mercs2_engine](mercs2_engine) — the host that assembles core into a running loop
* [mercs2_game](mercs2_game) — the top-level game host
* [mercs2_formats](mercs2_formats) — where name hashing and the byte-decode boundary live
* [mercs2_population](mercs2_population) — the spawner half of streaming
* [mercs2_destruction](mercs2_destruction) — advances the `Destructible` state machine
* [Architecture](Architecture) — the crate graph and the carve rules
