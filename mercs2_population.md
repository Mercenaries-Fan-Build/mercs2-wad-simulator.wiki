# mercs2_population

The `PgSysPopulation` per-frame tick, reimplemented: budgeted death retirement, ambient crowd/traffic density budgeting, and the four-family simple-spawner pool that emits spawn requests.

Library crate. A real, tested implementation of the mechanism the original engine owns — not a stub. It deliberately stops at the seams where the original hands off to data or to code that was never recovered (see [Current state](#current-state)).

## Scope

This crate owns the *mechanism* of the Mercenaries 2 population system — the recovered `PgSysPopulation::Update` fan-out (PC `FUN_00502510`) reduced to the pieces that survive as native code. Three sub-mechanisms, ticked in the fan-out order the code map records:

1. **Death check/compute** — a pending-death list with a **20 entries/frame** budget and a per-viewport squared-distance gate. A body retires only when its timer has expired **and** it is beyond its gate radius from *every* viewport; an expired-but-nearby body stays queued.
2. **Simple spawners** — a **768**-instance pool (the `cdbsizes.ini` cap) fanned out over four family updaters (Window / NoModel / Hardpoint / Path), each with its own **128**-cap pending queue. A spawner is a countdown timer; on elapse it emits one `SpawnRequest` and reloads.
3. **Ambient density** — the per-tick budget (`10/10/2/2` people-far / people-near / vehicles-far / vehicles-near), the `>>1 & 0x7f7f7f7f` per-byte spawn-history decay, and the `TrafficControl` gate deciding whether a faction channel may spawn in a zone. This half is **queried, not ticked**: `DensityController` answers *how many* of a class a zone may emit (`min(headroom, budget)`, traffic-gated).

The crate never spawns or despawns entities. `tick` stages `SpawnRequest`s and retired `Entity`s; the caller drains them and performs the world mutation.

## Current state

Mature for what it covers. ~1400 LOC across four modules (`death`, `density`, `spawner`, `components`) plus the `PopulationWorld` root; no `todo!()`/`unimplemented!()`, and the recovered constants (hashes, budgets, caps, enum discriminants) are asserted against oracles in the crate's own tests — each `*_HASH` is checked equal to `mercs2_formats::hash::pandemic_hash_m2(ClassName)`.

```rust
let mut pop = PopulationWorld::new();
pop.spawners.register(SimpleSpawner {
    interval: 1.0, countdown: 1.0, reload: 1.0,
    faction: SpawnFaction::Vz, family: SpawnerFamily::Window, group: 3,
    transform: Transform::from_translation(Vec3::new(10.0, 0.0, 0.0)),
    ..SimpleSpawner::default()
}).unwrap();

pop.tick(&mut world, &time, &[Vec3::ZERO]);   // viewports = death-gate anchors
for req in pop.take_requests() { /* resolver realizes each into an entity */ }
for e in pop.take_retired() { let _ = world.despawn(e); }
```

**Deliberately not built** (per the code map's reimpl disposition — represented as inputs/seams, never invented bodies):

- the main ambient driver body `FUN_00503020` (unread) — so `PopulationDensity::caps` is carried as five opaque ints and consumed as caps;
- the per-player "best-priority containing region" spatial select (a data query — region containment is the caller's);
- the **terminal spawn worker** `0x24F3200` (SecuROM-VM dispatched — the seam that turns a `SpawnRequest` into an entity);
- the 9 binding-table-only cfunc bodies and the CacheIn/CacheOut kept-ring (streaming-coupled).

**Gotchas the source keeps flagged, not smoothed:**

- The death distance table's constants were read on **Xbox** (`FUN_8235efc0`); the PC gate uses the same select logic but the values were not read out on PC — confirm-live.
- The PC family-proc ↔ queue ↔ family pairing is by size/position, **not proven**; the four procs are structurally interchangeable. `Window` is the safest anchor.
- Bounds behave like the exe: the 128-cap queue **drops** overflow (counted by `SpawnQueue::dropped()`), and `register` **refuses** the 769th spawner (returns `None`).
- The density loop **skips faction types 7 and 8** (`DENSITY_SKIP_FACTION_TYPES`) — those channels are not ambient-populated.

## Seams

- **Consumes [mercs2_core](mercs2_core)** — `World`, `Time`, `Transform`, `Entity`, and `glam::Vec3`.
- **Consumes [mercs2_formats](mercs2_formats)** — `hash::pandemic_hash_m2` for the component-hash assertions.
- **Consumed by [mercs2_engine](mercs2_engine)** — which re-exports this crate as `mercs2_engine::population` and holds a `PopulationWorld` in its runtime and script host.
- **Script-facing lever:** `tweak_attached_spawners` backs `Ai.TweakAttachedSpawners` (the 8-group bit loop); the wider population verbs on `Ai` / `Pg` land via [mercs2_game](mercs2_game)'s `EngineHost` seam and [mercs2_script](mercs2_script).
- **Resolver seam:** `take_requests()` / `take_retired()` are the entity-mutation boundary — the caller realizes each `SpawnRequest` (posting `SPAWN_EVENT_HASH` = `0x7962caf5`) and despawns retired entities. Realized units feed the actors in [mercs2_ai](mercs2_ai).

## See also

- [mercs2_ai](mercs2_ai) — the AI actors spawned population feeds
- [mercs2_faction](mercs2_faction) — the faction channels (`SpawnFaction`) spawn lists key on
- [mercs2_engine](mercs2_engine) · [mercs2_game](mercs2_game) · [mercs2_core](mercs2_core) — the host and runtime seams
- [mercs2_script](mercs2_script) — where the population Lua verbs live
- [Architecture](Architecture)
