# mercs2_population

The `PgSysPopulation` per-frame tick, reimplemented: budgeted death retirement, the four-family simple-spawner pool, the unit choice a fired spawner makes over the shipped `PopulationList` data, and the density gate that bounds how many of those choices are let through.

**Kind:** library

## Scope

This crate owns the *mechanism* of the Mercenaries 2 population system — the `PgSysPopulation::Update` fan-out (PC `FUN_00502510`) reduced to the pieces recovered as native code. `PopulationWorld::tick` runs them in this order:

1. **Death check/compute** — a pending-death list with a **20 entries/frame** budget and a per-viewport squared-distance gate. A body retires only when its timer has expired **and** it is beyond its gate radius from *every* viewport; an expired-but-nearby body stays queued. Each retirement decrements the live count.
2. **Spawn-history decay** — the packed 4-byte accumulator is halved per byte (`>>1 & 0x7f7f7f7f`) every tick.
3. **Simple spawners** — a **768**-instance pool (the `cdbsizes.ini` cap) walked over four families (Window / NoModel / Hardpoint / Path) in that order. A spawner is a countdown timer that only advances while some viewport is inside its **XZ activation radius** (`radius²`, or 160² when `radius` is 0); out of range it is cached-out and its countdown holds. On elapse it pushes one `SpawnRequest` onto its family's queue and reloads.
4. **Density-gated drain** — each queued request's unit is chosen by its spawner's `UnitChoice` (`UnitCatalog::pick`, the `FUN_004E4150` switch). The drain emits at most `min(per-tick budget, live_cap − live)`: the per-tick budget is **10 people / 2 vehicles** (`DensityController::per_tick_emit_budget`), and `live_cap` defaults to `POP_LIVE_CAP` (= the 768 pool size) for a caller to overwrite with a per-zone desired count. A saturated population emits nothing; retiring bodies reopens headroom on the next tick.

The crate never spawns or despawns entities. `tick` stages chosen units (`UnitSpawn`) and retired `Entity`s; the caller drains them and performs the world mutation.

## Usage

```rust
use mercs2_population::{PopulationWorld, SimpleSpawner, SpawnerFamily, UnitCatalog, UnitChoice};
use mercs2_formats::unit_list::{weighting, UnitListEntry};
use mercs2_core::{glam::Vec3, Time, Transform, World};
use std::collections::{BTreeMap, BTreeSet};

let mut world = World::new();
let time = Time::new(60.0);
let mut pop = PopulationWorld::new();
// The PopulationList data: list key → entries; the second set names the vehicle units.
let lists = BTreeMap::from([(0x8000_0100, vec![UnitListEntry { unit: 0x8000_0001, weight: 1 }])]);
pop.units = UnitCatalog::new(lists, BTreeSet::new()).unwrap();

let choice = UnitChoice { owner: 0x0001_0000, unit_list: 0x8000_0100, weighting: weighting::SIMPLE };
pop.units.check(&choice).unwrap();
pop.spawners.register(SimpleSpawner {
    interval: 1.0, countdown: 1.0, reload: 1.0,
    choice, family: SpawnerFamily::Window, group: 3,
    transform: Transform::from_translation(Vec3::new(10.0, 0.0, 0.0)),
    ..SimpleSpawner::default()
}).unwrap();

// viewports = activation / death-gate anchors; `next` = the game's random draw;
// the last argument serves the Health* weighting rules with the owner's health fraction.
pop.tick(&mut world, &time, &[Vec3::ZERO], &mut || 0, &|_world, _owner| 1.0);
for u in pop.take_requests() { /* realize u.template at u.transform */ }
for e in pop.take_retired() { let _ = world.despawn(e); }
```

## Modules

| Module | Owns |
| --- | --- |
| (crate root) | `PopulationWorld` (`deaths` / `density` / `spawners` / `units` / `live_cap`), `tick`, `take_requests` / `take_retired`, `live()`, `tweak_attached_spawners`, `UnitSpawn` (`template` / `transform` / `group` / `family` / `owner`), `SPAWN_EVENT_HASH` (`0x7962caf5`), `POP_LIVE_CAP`. |
| `death` | `DeathQueue` / `PendingDeath`, `DEATH_BUDGET_PER_FRAME` (20), `DEATH_DISTANCE_SQ_TABLE` (9 squared radii). |
| `density` | `DensityController` / `DensityBudget` (`10/10/2/2` people-far / people-near / vehicles-far / vehicles-near), `decay_spawn_history`, `traffic_allows`, `density_faction_participates`. |
| `spawner` | `SimpleSpawnerManager` / `SimpleSpawner` / `SpawnQueue` / `SpawnRequest` / `SpawnerAdjust` / `SpawnerFamily`, `SIMPLE_SPAWNER_POOL` 768, `SPAWN_QUEUE_CAP` 128, `SPAWNER_GROUP_COUNT` 8, `SPAWNER_GROUP_ENUM_COUNT` 16, `SPAWNER_STATE_TERMINAL` 5, `WINDOW_RADIUS_SQ` 160². |
| `units` | `UnitCatalog` / `UnitChoice` — the `UnitListWeighting` rules (`None` / `Simple` / `Exhaustive` / `ExhaustiveOnce` / `ExhaustiveGlobal` / four `Health*` / two `MiniBoss*` / `AutoSquadComposition`) over the `mercs2_formats::unit_list` data, with retail's per-owner and per-list `Exhaustive` bags and the vehicle set the gate budgets by. |
| `runtime_spawner` | `RuntimeSpawner` — the retail 148-byte runtime spawner `FUN_004E2840` builds from a `mercs2_formats::spawner_record::SpawnerRecord`, each field named by its offset, plus the shared family helpers: evaluation throttle, cycle countdown with door requests, skip roll, deactivate roll, dormancy, and `in_active_range` by `SpawnerRadiusType`. |
| `adjust` | `adjust::SpawnerAdjust` — the retail 0x60-byte per-owner tweak record: `from_tweak` (`FUN_005A4980`), `merge` (`FUN_004E2CC0`), `keep`, and `activation_roll` (`FUN_004E2480`). |
| `slot_table` | The pursuit/skirmish seed-table geometry and scalar defaults (`FUN_004d9840` / `FUN_004d742c`) with `pursuit_index`. |
| `components` | `PopulationDensity`, `PopulationDynamicRoad`, `PopulationFlow`, `SkirmishZone`, `SkirmishSpawnList`, `SocialUse`, `RtPopMembership`, `RuntimeTravelGroup` with their m2 hashes and strides, the `TrafficControl` / `DynamicRoadType` / `FlowControlType` / `NeedType` enums, and the `SpawnFaction` spawn-list channels. |

## Notes / gotchas

- **Two `SpawnerAdjust` types.** The root re-export is `spawner::SpawnerAdjust` (group mask + optional state / list + force-respawn), which `tweak_attached_spawners` applies to the pool. `adjust::SpawnerAdjust` is the separate retail-layout record with per-group masks and values.
- **`UnitCatalog::new` errors** when a list has more than `mercs2_formats::unit_list::MAX_LIST_ENTRIES` (64) entries.
- **`UnitCatalog::check` refuses** a non-zero list that is no `PopulationList` and a weighting above `AUTO_SQUAD_COMPOSITION` (11). List 0 passes: such a spawner spawns nothing until a tweak gives it a list.
- **`UnitCatalog::pick` returns `None` for nothing-to-spawn cases:** owner 0, list 0, a chosen entry of unit 0, the `MiniBoss*` weightings, and an `ExhaustiveOnce` draw whose key has the top bit set. It **panics** on a choice `check` refuses (unknown list, weighting above 11) — check each spawner's choice when registering it.
- **Bounds.** `SimpleSpawnerManager::register` refuses the 769th spawner (returns `None`). A family queue past 128 drops the request (counted by `SpawnQueue::dropped()`); the source notes 128 is this crate's bound, not a retail constant (retail's family lists cap active spawners at 200 / 100 / 200 / 64).
- **The 160² default activation radius is this crate's.** Retail activation is `ActiveRadius²` by `SpawnerRadiusType` (`RuntimeSpawner::in_active_range`); retail's `25600` gates only the post-spawn event.
- **Only groups 0–7 answer a tweak.** A spawner's group is any `SimpleSpawnerGroupEnum` value below 16; the 8-bit mask skips the rest.
- **The death distance table was read on Xbox** (`FUN_8235efc0`); the source flags the PC values as confirm-live.
- **The density loop skips faction types 7 and 8** (`DENSITY_SKIP_FACTION_TYPES`).
- **`tick` prints one `[pop-diag]` line** the first tick it has a viewport: spawner count, how many are in activation range, and the nearest distance.

## Seams

- **Consumes [mercs2_core](mercs2_core)** — `World`, `Time`, `Transform`, `Entity`, `glam::Vec3`, and `random::Lcg` (the runtime-spawner and adjust draws).
- **Consumes [mercs2_formats](mercs2_formats)** — `unit_list` (entries, runtime lists, bags, weighting ids), `spawner_record::SpawnerRecord`, and `hash::pandemic_hash_m2` for the component-hash tests.
- **Consumed by [mercs2_engine](mercs2_engine)** — re-exported as `mercs2_engine::population`. `PopulationData::load` builds the `UnitCatalog` from the retail `worldentity` `PopulationList` records; `GameRuntime` holds the `PopulationWorld` the `layers_static` spawners register into (`load_population_spawners`) and ticks it (`tick_population`, realizing each `UnitSpawn` by its template's archetype). The script host holds a second, separate `PopulationWorld`.
- **Script-facing lever:** `Ai.TweakAttachedSpawners` / `…InGroup` ([mercs2_script](mercs2_script) `bindings/ai.rs`) call the host's `ai_tweak_spawners`, which builds a `SpawnerAdjust` and calls `tweak_attached_spawners` on the **script host's** `PopulationWorld`, not the runtime's — no spawner is registered into the script host's instance.
- **Resolver seam:** `take_requests()` / `take_retired()` are the entity-mutation boundary. Realized units feed the actors in [mercs2_ai](mercs2_ai).

## See also

- [mercs2_ai](mercs2_ai) — the AI actors spawned population feeds
- [mercs2_faction](mercs2_faction) — the faction channels spawn lists key on
- [mercs2_engine](mercs2_engine) · [mercs2_game](mercs2_game) · [mercs2_core](mercs2_core) — the host and runtime seams
- [mercs2_script](mercs2_script) — where the population Lua verbs live
- [Architecture](Architecture)
