# mercs2_core

The simulation spine of the Mercenaries 2 reimplementation: the entity `World`, the fixed-timestep clock, the ordered system schedule, and the shared component vocabulary — renderer- and asset-agnostic.

**Kind:** library. **Key dependencies:** [`hecs`](https://docs.rs/hecs) (ECS storage substrate) and [`glam`](https://docs.rs/glam) (matrix/vector math). Nothing else — deliberately.

## What it is / why it exists

`mercs2_core` is the kernel. It owns the entity/component `World`, the fixed-timestep clock, and the ordered system schedule, and it deliberately mirrors the original engine's architecture: reflection-registered components plus a fixed update tick with a *defined* system order. `hecs` supplies the storage; the *shape* follows the game, and **the exe is the oracle for observable behavior**.

It carries three "keystone" mechanisms the rest of the reimplementation plugs into, each traced back to a specific mechanism in the retail binary:

* **Keystone A — `registry`** the reflection / component-descriptor table (type-hash → class, `cdbsizes.ini` pool budgets, reflected field layout), from the shared component-class registrar `FUN_0064a770`.
* **Keystone B — `event`** the one name-hash event / RPC bus shared by GUI (`ToggleHud`), Net (`NetEventCallback`) and AI (`DirectAction`): ≤7 typed args, immediate dispatch plus a bounded deferred queue.
* **Keystone C — `frame`** the master frame spine — the 5-slot application `LayerStack` the engine's master tick (`FUN_004c14f0 → FUN_004c15e0`) climbs 0→4 each frame.

Around those sit the world-streaming decision core for geometry blocks, retail's hibernation grid (every placed entity's wake/sleep and ring tier) and its entity-activation queue, the `GuidMap` entity-key registry (names, SceneObject rows, layer records and the runtime key counter), the `ObjectFilter` script query, the global render/post-FX parameter state, the engine's random generator, and the `PhysicsQuery`/`LocomotionQuery` seams.

There is **no wgpu, no file I/O, and no asset knowledge** in this crate. Modules that decide things emit plain data (a `StreamDiff`, a list of `HibernationEvent`s) for the host to execute, or call back into a host trait (`ActivationHost`).

Canonical space ≡ game space: **left-handed, +Y up, +Z north, +X east** (`docs/coordinate_systems.md`). The asset-load basis transform is the identity.

## Where it fits

Section: **Engine — core & hosts**. This is the bottom of the dependency graph.

It depends on nothing in the workspace — only `hecs` and `glam`. The carve rule is that leaf crates depend on core (and [mercs2_formats](mercs2_formats)) and nothing else, which is why so much shared vocabulary lives here rather than in a system crate.

Depended on by essentially every sim and host crate: [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game), [mercs2_anim](mercs2_anim), [mercs2_audio](mercs2_audio), [mercs2_combat](mercs2_combat), [mercs2_ai](mercs2_ai), [mercs2_decal](mercs2_decal), [mercs2_faction](mercs2_faction), [mercs2_jobs](mercs2_jobs), [mercs2_net](mercs2_net), [mercs2_vehicle](mercs2_vehicle), [mercs2_population](mercs2_population), [mercs2_player](mercs2_player), [mercs2_physics](mercs2_physics), [mercs2_water](mercs2_water), [mercs2_destruction](mercs2_destruction), [mercs2_script](mercs2_script), [mercs2_ui](mercs2_ui), [mercs2_workshop](mercs2_workshop), [mercs2_probe](mercs2_probe) and [mercs2_autoplay](mercs2_autoplay).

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

The keystones, the streaming core and the hibernation grid, in brief:

```rust
use mercs2_core::event::{Event, EventArg, EventBus};
use mercs2_core::frame::{LayerStack, LAYER_GAME};
use mercs2_core::hibernation::{HibernationGrid, HibernationScale, Registration, Viewer, DEFAULT_RINGS, MAX_VIEWERS};
use mercs2_core::streaming::{BlockUnit, Extent2, StreamingConfig, StreamingManager};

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
let diff = mgr.update([3794.0, 451.0, -3911.0]); // load_blocks / unload_blocks
assert!(diff.load_blocks.contains(&3490));

// The hibernation grid: register entities, set the viewers each frame, read the wake/sleep events.
let mut grid = HibernationGrid::new(HibernationScale::single_player());
grid.insert(&Registration {
    key: 1,
    position: [3800.0, 451.0, -3900.0],
    distance: 100,           // HibernationControl.Distance
    rings: DEFAULT_RINGS,    // Q2/Q1/Q0 = 160 / 60 / 20
    base: 0,
    is_static: true,
}, false);
let mut viewers = [None; MAX_VIEWERS];
viewers[0] = Some(Viewer { position: [3794.0, 451.0, -3911.0], local: true });
grid.set_viewers(viewers);
let events = grid.step();                          // {key, old, new}: viewer mask + ring tier
assert!(events.iter().any(|e| e.key == 1 && e.mask_changed()));
```

A host turns the events into activations with `hibernation::wake_decisions` (deactivate the entities whose mask cleared; activate the ones whose mask was set) and drives them through an `activation::ActivationQueue`, implementing `ActivationHost` for its own entity side. [mercs2_engine](mercs2_engine)'s `StreamingWorld` is that host for the streamed world.

## Modules

| Module | Owns |
| --- | --- |
| (crate root) | `World`/`Entity` + `glam`/`hecs` re-exports, `Time` (fixed-step clock), `Schedule` (ordered systems), and the shared components (below). |
| `registry` | Keystone A — `ComponentRegistry` / `ComponentDescriptor` / `FieldLayout` / `FieldKind`: component classes keyed by type-hash, with `cdbsizes.ini` pool budgets (`DEFAULT_POOL_BUDGET` = `0x100` when a class is not listed) and the reflected field schema. |
| `event` | Keystone B — `EventBus` / `Event` / `EventArg` / `EventError` / `SubId`: name-hash pub/sub, ≤7 typed args (`MAX_EVENT_ARGS`), immediate `emit` plus a bounded deferred queue (`DEFAULT_QUEUE_CAP` = 2048) drained by `dispatch_all`. |
| `frame` | Keystone C — `LayerStack` / `LayerTransition` / `LAYER_COUNT` / `LAYER_GAME`: the 5-slot application-layer stack, index-only (the per-layer `Update` bodies live in the host). |
| `streaming` | The world-streaming decision core for geometry blocks and the population region cache: `StreamingManager` → `StreamDiff` (`load_blocks` / `unload_blocks`), `StreamingConfig`, `BlockUnit`, `Extent2`, `RegionCache` / `RegionUnit` / `RegionCacheDiff`. Placed entities do not stream here — that is `hibernation`. |
| `hibernation` | Retail's hibernation grid (PC `FUN_00735640`, registration `FUN_00516280`): `HibernationGrid` (`insert` / `moved` / `remove` / `set_viewers` / `step`), `Registration`, `GridEntry`, `Viewer`, `HibernationEvent`, `HibernationScale`, `quantize`, `evaluate`, `wake_decisions` (the event consumer's split and order, `FUN_004F8460`), `sort_by_distance`, `node_input` / `scene_object_quat` (the render-node re-cell input), and the constants `DEFAULT_DISTANCE`, `DEFAULT_RINGS`, `MARGIN`, `MAX_VIEWERS`, `CELL_SIZE`, `GRID_DIM`, `GRID_ORIGIN`. |
| `activation` | Retail's entity activation (`FUN_004F8DA0`) and its pending queue (`0xDF9C10`): `ActivationQueue` (`activate` / `deactivate` / `enqueue` / `pump`) over an `ActivationHost` (`begin`, `can_activate`, `complete`, `deactivate`, `now_us`, `io_busy`), plus `BUDGET_US`, `BUDGET_STEP_US`, `STALL_FORCED_POLL`, `STALL_DEACTIVATE` and the record `flags`. |
| `guidmap` | `GuidMap`, the entity-key world a script guid addresses: the name index, the SceneObject rows (`SceneRow`), the key ↔ `Entity` links, the runtime key counter (`RUNTIME_KEY_BASE`), the layer records and their requests (`LayerRecord`, `LayerOp`), RuntimeLayerId, and the LandingZone rows. See [The GuidMap](#the-guidmap). |
| `object_filter` | `ObjectFilter` / `ObjectFilterRegistry` / `eval_label_expr`: the `ObjectFilter.*` label boolean-expression + include/exclude sets, minted through a handle registry. |
| `render_state` | `RenderSettings` and its `AtmosphereState` / `BloomState` / `GraphicsState` / `FadeState` sub-states — the parameters the `Atmosphere` / `Bloom` / `Graphics` / `Fade` Lua namespaces set and the render passes read. |
| `random` | `Lcg`: the engine's linear congruential generator, and `GAME_RNG_SEED`, the starting value of the game's global random state `DAT_00DFCBAC`. |
| `physics_query` | The `PhysicsQuery` trait (`raycast`, `closest_point`, `move_character`) + `RayHit` / `ClosestPoint`. |
| `locomotion_query` | `LocomotionQuery` (`PhysicsQuery` plus `ground_height` and `water_column`) + `WaterColumn` — the two world probes on-foot movement needs. |
| `swim` | `SwimState` / `SwimConfig`: the depth-driven OnLand→Submerged swim classification. |

### The shared components

Hand-typed components live at the crate root: the hot-path `Transform`, `ModelRef`, `AnimState` (clip, time, speed, plus a `prev_clip`/`prev_time`/`blend` crossfade source) and `SkinPalette` (one row-major bone matrix per bone, the hand-off to the renderer), plus `Health`, `Destructible`, `Human`, `HumanState` and `PlayerControlled`, and the constants `ANY_STATE` and `MAX_PLAYERS`.

### The registry's field layout

`FieldKind` mirrors the on-disk `schm` field type codes 1–11 by value (`FieldKind::from_type_code`), and `byte_width()` returns the storage width the engine's field readers consume: 1 byte for `Byte`/`U8`, 2 for `Short`/`U16`, 4 for `Int`/`Hash`/`F32`/`StringRef`/`Enum`, 12 for `Vec3`, 32 for `Blob32`. A `FieldLayout` carries `name_hash`, the record-local `byte_offset`, the field's `kind`, and `bit_start` / `bit_width` for bit fields packed inside one storage unit (`bit_width` = 0 for a field that is its whole storage unit). `ComponentDescriptor::field(name_hash)` looks one up.

### The random generator

`Lcg` is the draw the exe inlines at each random call site: the `u32` state steps twice by `x = x * 0x0019660D + 0x3C6EF35F`, and `next_unit()` builds an `f32` in `[0, 1)` from both new states. `next_draw()` is the integer draw from the same two steps, `(x & 0xFFFF0000) | (u >> 16)` (`u` the first new state, `x` the second) — the value the exe takes `% n` of where it picks one of `n` things (the AnimationLookup clip list `FUN_00743CD0`, the population unit lists `FUN_004E8730` / `FUN_004E8AB0`). `Lcg::game()` starts at `GAME_RNG_SEED` (`0x94153A94`); a unit test checks that 257 draws from it reach the `0xD36E7EE6` held in the runtime dump. The game-wide instance is owned by [mercs2_engine](mercs2_engine)'s `GameScriptHost` and shared through `GameScriptHost::game_rng()`, so every system that mirrors a draw the exe takes from `DAT_00DFCBAC` draws from one sequence.

### The hibernation grid

`HibernationGrid` is retail's per-object wake/sleep decision, pure arithmetic over `f32` in the order retail evaluates it (the source documents each step against its exe address; `docs/reverse_engineer/hibernation_grid.md` in the research repo is the write-up).

* **Layout.** A 32×32 grid (`GRID_DIM`) of 256 m cells (`CELL_SIZE`) with its origin at −4096 on X and Z (`GRID_ORIGIN`). `quantize` stores a position as its cell plus one byte per horizontal axis (about a metre of resolution) and a height saturated to ±512.
* **Registration.** A `Registration` carries the key, the position, `HibernationControl.Distance` (`DEFAULT_DISTANCE` = 100 when neither the entity nor its template has one), the three ring distances `Q2`/`Q1`/`Q0` (`DEFAULT_RINGS` = 160 / 60 / 20), a `base` radius (the render node's radius; 0 without a node) and `is_static`. The radius the grid measures, `r14`, comes from `HibernationScale::radius`: in single player (`HibernationScale::single_player()`, scale 1.0, minimum 0) it is `1.2 × Distance` for static and non-static entities alike; `HibernationScale::new(scale, min)` gives the multiplayer formulas. `insert(r, compute_mask)` registers asleep (state 0), or with its current viewer mask when `compute_mask` (a runtime spawn); inserting a key already present re-cells it. `moved` re-cells an entry keeping its state and rings; `remove` returns the last state.
* **Viewers.** Up to `MAX_VIEWERS` (4) `Viewer`s — each a player's camera target position, `local` for a joined local player — are set each frame with `set_viewers`. The grid also remembers last frame's viewers, so a viewer jump settles over two `step`s.
* **The state byte.** `step()` recomputes every entry's state and returns a `HibernationEvent { key, old, new }` per change. The low nibble is the viewer mask: bit `v` sets once viewer `v` is horizontally within the entry's radius (`r14 × k`, `k` = 1 in single player) and clears once it is beyond that radius plus 7 m (`MARGIN`). The high nibble is the ring tier `0x10`..`0x40`, from the 3-D distance to the nearest local viewer against `base` plus each ring distance, each boundary with the same 7 m band: `0x40` inside `Q0`, `0x10` beyond `Q2`. A remote viewer alone holds tier `0x10`. When a cell's Chebyshev distance to the nearest current or last-frame viewer, less 7 m, exceeds an entry's `r14`, that entry drops to state 0 without being measured.
* **The consumer.** `wake_decisions(events, handled, removed, own_distance)` returns `deactivate` (mask turned 0, in event order) and `activate` (mask changed to a non-zero value, ordered largest own `HibernationControl.Distance` first, 100 without one, entities `removed` reports skipped). Entities `handled` rejects get neither. The order comes from `sort_by_distance`, a port of retail's quicksort (`FUN_004E08F5`, insertion sort under 8 elements), so equal distances land in retail's order. Events that change only the tier produce no decision.

### The activation queue

`ActivationQueue::activate(host, key, deferred, a2, allowed)` is `FUN_004F8DA0`: `host.begin(key)`; a cancelled begin (`Ok(false)`) deactivates the entity; a non-deferred activation of a ready entity completes at once; anything else is enqueued with the next serial (re-enqueueing a pending key moves it to the back and clears its ready bit). `pump(host)` runs once per frame in serial order: it polls each unready entry with `can_activate`, completes ready entries the `ALLOWED` flag permits, but behind the first unready entry only `PRIORITY` entries complete. Completions stop at a deadline of `BUDGET_US` (1000 µs) from the pass's start; a pass that deferred one grows the next pass's budget by `BUDGET_STEP_US` (300 µs), a pass that did not resets it. A head blocker that stays the same counts frames — +1 while `io_busy()`, else up to the next multiple of 64 — and gets a forced `can_activate(key, true)` at `STALL_FORCED_POLL` (`0x200`) and is dropped and deactivated at `STALL_DEACTIVATE` (`0x800`). An empty pump resets the serial to 0.

### The GuidMap

A script guid is an entity's `u32` key: a placed entity's WAD key, a template's bit-31 key, or a runtime key for anything spawned. `GuidMap` holds what retail resolves a guid against (`docs/reverse_engineer/object_entity_core_code_map.md` §4.0). One instance per world, shared as `Rc<RefCell<GuidMap>>` by the frame loop, [mercs2_engine](mercs2_engine)'s streaming executor and its script host.

* **Name index.** `register_name(name_hash, key)` keeps the earliest registration of a hash; `key_by_name_hash` is `Pg.GetGuidByName`. `remove(key)` drops the key's names with its row, layer link, LandingZone row and entity link.
* **SceneObject rows.** `SceneRow { pos, quat, template, state }`, `state` being the activation state (0 asleep, 1 waking, 2 awake). `set_transform` writes a live row and queues its key for the grid re-cell the host performs (`take_moved`); `set_state` / `state` read and write the activation state, `None` without a row.
* **Runtime keys.** `mint_runtime()` returns the counter and steps it by one, from `RUNTIME_KEY_BASE` (`0x40000000`), never reusing a key. The engine's script host takes the first two at construction: the local player object, then the hero it possesses.
* **Entity links.** `bind(key, entity)` / `unbind(entity)`, `entity_of(key)` / `key_of(entity)`.
* **Layers** (`docs/reverse_engineer/layer_load_code_map.md`). `request_layer(op, layer, dynamic)` makes a `LayerOp::Load` / `Unload` / `Reload` request and queues it for the host (`take_layer_ops`); it returns false when refused — an unload or reload of a layer that is not dynamic, unless `unloading_static_layers` is set for the unload. A load adds a reference; an unload releases one and queues only when none remain. `LayerRecord` carries `status` (0 unloaded, 2 loaded, 3 failed), `dynamic`, `reloading`, `statik`, `refs` and the `keys` its container placed. `layer_request_status(op, layer)` answers whether a request has completed and with what success, `None` while pending. `set_runtime_layer` / `keys_of_runtime_layer` record which dynamic layer placed a key.
* **LandingZone rows.** `set_landing_zone(key, zone, slot)`; `landing_zones()` lists `(zone, slot, key)` sorted.

## Seams

Seams against other crates are explicit trait boundaries: `PhysicsQuery` / `RayHit` (implemented by [mercs2_physics](mercs2_physics)), `LocomotionQuery` / `WaterColumn` (fed by [mercs2_physics](mercs2_physics), [mercs2_water](mercs2_water) and the heightmap), and `SwimConfig` / `SwimState` (driven by [mercs2_water](mercs2_water), consumed by [mercs2_player](mercs2_player)). The shared data seam is the `GuidMap`: [mercs2_script](mercs2_script)'s `EngineHost::guids()` hands it to the layer and key bindings, and [mercs2_engine](mercs2_engine)'s `StreamingWorld` performs the layer requests and re-cells queued on it.

## Notes / gotchas

* **This crate never hashes names.** `registry`, `event` and `guidmap` key on a precomputed `u32`; callers pass the hash in. The single hash implementation lives in [mercs2_formats](mercs2_formats), so there is no drift.
* **Registration order is the tick order.** `Schedule` intentionally has no dependency solver. An auto-scheduler would reorder work away from the oracle.
* **`Time` clamps the backlog.** Real deltas are scaled by `timescale` (`0.0` = hard pause, `<1.0` = slow-mo), accumulated, and drained in `fixed_dt` chunks — but only up to `max_steps` (default 8) per frame; on clamp the leftover accumulator is dropped to avoid a spiral of death after a long stall.
* **`Health` field order is *ours*, not the engine's.** This struct is `{cur, max}`; **retail stores `{max, cur}`** (`Object.GetMaxHealth` loads `[rec+0x00]`, `Object.GetHealth` loads `[rec+0x04]`). Nothing memcpys a `RuntimeHealth` blob into it, but anyone parsing the component straight out of a WAD must use the engine order, not this declaration order. Also: `is_dead()` is `cur <= 0.0`, deliberately **not** `fraction() == 0.0` (a zero/negative `max` reads as fraction 0 while `cur` may still be positive). `Health::default()` is full health at 100.
* **`Destructible.delivered` is monotonic, and that is the whole point.** Deriving the destruction machine's position from the *current* health each tick walks it backwards on repair — a shed door would reattach. Retail delivers a damage message once; the machine only moves forward. The governing model is read from the entity's `ModelRef` (never stored on the `Destructible`), so the two can never disagree. `draws(node)` returns true for a negative node index and for an empty enable table, so a pristine object renders before it is ever damaged.
* **`ANY_STATE` is a real interned name, not a sentinel.** `0x27DE_7135` is literally `pandemic_hash_m2("*")`; the retail `ActionTable` stores the hash of an asterisk. It matches the `NONE_SENTINEL` in [mercs2_formats](mercs2_formats) numerically, duplicated here only because core depends on nothing but `hecs` + `glam`.
* **`MAX_PLAYERS = 2` is not a tunable.** The cap is a compile-time constant in three independent places in the exe; `Player.GetMaximumPlayers` merely *reports* an unrelated global that enforces nothing. Raising the reported maximum does not widen the roster.
* **`PlayerControlled` is a reimpl denormalization, not the engine's mechanism.** Retail's possession link is the single field `player+0x20`. This marker component is maintained by [mercs2_player](mercs2_player) so systems can widen a query to player-driven humans without depending on the player crate. Humanity is the base; player-control is an annotation — an entity does not change type when possession ends.
* **Blocks and entities are two different mechanisms.** `StreamingManager` decides only geometry-block residency (and the region cache); every placed entity's wake/sleep is the hibernation grid's, and the host sets an awake entity's model streaming level from the grid's ring tier.
* **c3 "tier" is a size index, not a LOD level.** `StreamingConfig::tier_stream_out` is indexed by loose-quadtree *depth* ≈ object size (big landmarks bucket shallow, small props deep) — not a detail level of a shared surface.
* **Block streaming throttles only the additive direction.** `block_budget` caps block loads per update; unloads are never throttled.
* **The grid has no wake budget; the activation queue has a time budget.** `HibernationGrid::step` reports every change in one frame. Pacing is the `ActivationQueue`'s: a microsecond budget per pump pass, growing by 300 µs per pass that ran out.
* **The hibernation grid is bit-exact on purpose.** `quantize`, `evaluate`, `node_input` and the radius formulas reproduce retail's `f32` operations and x86 truncation (`cvttss2si` semantics, out-of-range → `i32::MIN`), and `sort_by_distance` is retail's unstable quicksort, so ties order as retail orders them. `node_input` documents the one stand-in: the CPU's `RSQRTSS` table is replaced by a correctly rounded reciprocal square root.
* **The region cache's kept ring defaults to 8 slots** (`RegionCacheConfig::kept_ring`), the PC build's ring; the Xbox build keeps 64. It is configurable.
* **Event-bus overflow is dropped, never blocked.** A full deferred queue increments `dropped_count()`; pushing past the 7-arg cap via `EmitBuilder::arg` drops the arg and sets `overflowed()`. Use `Event::try_push` when you want a hard `Err`.

## See also

* [mercs2_engine](mercs2_engine) — the host that assembles core into a running loop
* [mercs2_game](mercs2_game) — the top-level game host
* [mercs2_formats](mercs2_formats) — where name hashing and the byte-decode boundary live
* [mercs2_population](mercs2_population) — the spawner half of streaming; its unit choice takes a host-supplied integer draw, which [mercs2_game](mercs2_game) feeds from the shared game `Lcg`'s `next_draw`
* [mercs2_destruction](mercs2_destruction) — advances the `Destructible` state machine
* [Architecture](Architecture) — the crate graph and the carve rules
