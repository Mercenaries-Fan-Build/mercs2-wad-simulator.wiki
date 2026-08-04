# mercs2_ai

The AI mechanism of the Mercenaries 2 reimplementation: the hash-addressed 1024-slot action bus, the `[-100,100]` relation matrix, the per-entity perception update, and the `Ai*` reflection components.

Library crate. It is a **real, tested implementation of a deliberately narrow slice** — the engine-owned AI *mechanism* — not an early scaffold (no `todo!()`/stubs; ~674 LOC across five modules, each with unit tests) and not a full AI. The AI "brain" is out of scope on purpose (see below). Owned Lua namespace: `Ai`.

## Scope

Per the AI code map's §8 reimpl disposition, Mercenaries 2 has **no compiled planner** — its AI brain (goal selection, cover FSM, squad tactics) is a **data/Lua goal vocabulary dispatched over a hash-addressed action bus**. So this crate does not try to reimplement a planner. It owns exactly the pieces the engine actually runs:

- the recovered `DirectAction` action ring ("Ai 1024"),
- the directed faction attitude matrix behind `Ai.SetRelation`,
- the per-entity perception-record maintenance (the only "think" step recovered as native code),
- the `Ai*` reflection components with their m2 class hashes and recovered defaults.

The goals themselves stay authored content; this crate carries orders and holds the state the brain reads.

## Current state

Everything the crate claims to own is implemented and unit-tested. Modules:

| Module | Owns | Notable |
| --- | --- | --- |
| `bus` | `AiActionBus` / `AiAction` / `RING_CAP` (`0x400`) / `goal_action_hash` | The 1024-slot ring. Over-cap posts are **dropped, not overwritten** (matching the recovered `if (count < 0x400)` gate) and counted via `dropped()`. Verbs are addressed by `pandemic_hash_m2` of the lowercased form, so Lua `"Attack"` and native `"attack"` agree. |
| `relation` | `RelationMatrix` / `RELATION_MIN` / `RELATION_MAX` (`-100..=100`) | Directed (not symmetric); an unset pair reads `0`; `is_hostile(from,to)` = attitude `< 0`. |
| `perception` | `update_perception` | Recomputes every `PerceptionRecord` from observer positions, sight range and relations. Derived, reset each pass, never accumulated. |
| `components` | `AiBehavior`, `AiSkill`, `Perception`, `Stimulus`, `Target`, `Squad`, `PerceptionRecord`, `AiFaction`, `dist_sq` | m2 class hashes + recovered defaults exported as consts (`AIBEHAVIOR_HASH = 0xdecd8889`, `AISKILL_HASH = 0xeba09b1a`, `PERCEPTION_HASH = 0x3f6ab8f0`, …). |

The crate root adds `AiWorld` (bus + relations + `tick`).

**Not implemented (by design or as later passes):** the planner brain (data/Lua); MP replication of the ring to clients (`FUN_006bb960`, host-gated); vehicle-AI actuation (lives elsewhere — see the road-graph driving code map); the exact perception falloff curve (data); `PerceptionRecord::attackers`, which is fed by the combat/action-bus coupling and stays `0` here.

## Seams

`AiWorld` bundles the two world-global pieces the `Ai.*` Lua surface drives directly:

```rust
let mut ai = AiWorld::new();
ai.set_relation(1, 2, -80);              // Ai.SetRelation — faction 1 hates faction 2
assert!(ai.goal(0x1000, "Attack"));      // Ai.Goal — posts to the 1024-slot ring
assert_eq!(ai.bus.drain()[0].hash, goal_action_hash("attack"));
ai.tick(&mut world);                     // per-fixed-step perception update
```

- **Consumes [mercs2_core](mercs2_core):** per-entity AI state lives on ECS components in a `mercs2_core::World`; `Transform` / `glam::Vec3` drive the perception pass. `AiFaction` is a reimpl convenience key (not a shipped reflection component) so the perception pass can consult the relation matrix.
- **Consumed by [mercs2_engine](mercs2_engine):** re-exported as `mercs2_engine::ai`. The engine holds an `AiWorld` on its runtime, calls `tick()` each fixed step, and forwards `Ai.Goal` / `Ai.SetRelation` / `Ai.SetState` / the order verbs into it from the script host ([mercs2_script](mercs2_script)) via its `EngineHost` seam. `AiWorld::order()` posts *any* order verb (`Role`/`Anchor`/`Squad`/`Deploy`/`SetHaste`/`RemoveGoal`/…) through the same ring, because there is no compiled per-verb body to reimplement.
- Also depends on `mercs2_formats` (verb hashing via `pandemic_hash_m2`).

### Gotchas

- **The ring drops, it does not wrap.** Once 1024 actions are queued, further posts return `false` (the exe drops silently; `dropped()` lets a caller observe the budget being hit). The consumer is expected to `drain()` each frame.
- **"Ai 1024" is the ring, not a per-entity component pool** — an explicit §2.2 correction.
- **Perception model:** an observer *sees* a target within `Perception::range × unit_mult[0]`; it is *aware* only when the target is also inside its own emitted `Stimulus::radius`. A `Target(false)` entity records no observers; entities never observe themselves.
- `AiBehavior::set_state(name, on)` (the `Ai.SetState` entry point) is case-insensitive and returns `false` for an unknown flag rather than silently no-opping.

## See also

- [mercs2_core](mercs2_core), [mercs2_engine](mercs2_engine) — the ECS world and the host that ticks this crate
- [mercs2_script](mercs2_script), [mercs2_bridge](mercs2_bridge) — the Lua surface that drives `Ai.*`
- [mercs2_faction](mercs2_faction) — the faction/reputation loop that reads the relation matrix
- [mercs2_combat](mercs2_combat) — feeds `PerceptionRecord::attackers` (later pass)
- [mercs2_vehicle](mercs2_vehicle), [mercs2_population](mercs2_population) — sibling systems; vehicle-AI actuation lives here
- [Architecture](Architecture)
