# mercs2_ai

The AI mechanism of the Mercenaries 2 reimplementation: the hash-addressed 1024-slot action bus, the `[-100,100]` relation matrix, the per-entity perception update, and the `Ai*` reflection components.

**Kind:** library. Owned Lua namespace: `Ai`.

## Scope

Per the AI code map's §8 reimpl disposition, Mercenaries 2 has **no compiled planner** — its AI brain (goal selection, cover FSM, squad tactics) is a **data/Lua goal vocabulary dispatched over a hash-addressed action bus**. This crate therefore does not contain a planner. It owns the pieces the engine runs:

- the recovered `DirectAction` action ring ("Ai 1024"),
- the directed faction attitude matrix behind `Ai.SetRelation` / `Ai.GetRelation`,
- the per-entity perception-record maintenance (the only "think" step recovered as native code),
- the `Ai*` reflection components with their m2 class hashes and recovered defaults.

The goals themselves are authored content; this crate carries orders and holds the state the brain reads. Multiplayer replication of the ring to clients (`FUN_006bb960`) and vehicle-AI actuation are outside this crate.

## Modules

| Module | Owns | Notable |
| --- | --- | --- |
| `bus` | `AiActionBus` / `AiAction` / `RING_CAP` (`0x400`) / `goal_action_hash` | The 1024-slot ring of `{guid, hash}` entries (the exe's 0xc-byte `{guid,hash,0}` record, `FUN_00423d10`). Over-cap posts are **dropped, not overwritten** (the recovered `if (count < 0x400)` gate) and counted via `dropped()`. Verbs are addressed by `pandemic_hash_m2` of the lowercased form, so Lua `"Attack"` and native `"attack"` agree. |
| `relation` | `RelationMatrix` / `RELATION_MIN` / `RELATION_MAX` (`-100..=100`) | Directed (not symmetric), clamped on `set`; an unset pair reads `0`; `is_hostile(from,to)` = attitude `< 0`. |
| `perception` | `update_perception` | Recomputes every `PerceptionRecord` (total observers / total aware / hostile observers / hostile aware) from observer positions, sight range and relations. Derived, reset each pass, never accumulated. |
| `components` | `AiBehavior`, `AiSkill`, `Perception`, `Stimulus`, `Target`, `Squad`, `PerceptionRecord`, `AiFaction`, `dist_sq` | m2 class hashes exported as consts: `AIBEHAVIOR_HASH = 0xdecd8889`, `AISKILL_HASH = 0xeba09b1a`, `PERCEPTION_HASH = 0x3f6ab8f0`, `STIMULUS_HASH = 0x06408d71`, `TARGET_HASH = 0xaff6b246`, `SQUAD_HASH = 0x9788c501`. |

The crate root re-exports all of the above and adds `AiWorld` (bus + relations + `tick`).

## Usage

```rust
use mercs2_ai::{goal_action_hash, AiFaction, AiWorld, Perception, PerceptionRecord, Stimulus, Target};
use mercs2_core::glam::Vec3;
use mercs2_core::{Transform, World};

let mut world = World::new();
world.spawn((Perception::default(), Transform::from_translation(Vec3::ZERO), AiFaction(1)));
let victim = world.spawn((
    PerceptionRecord::default(), Target::default(), Stimulus::default(),
    Transform::from_translation(Vec3::new(40.0, 0.0, 0.0)), AiFaction(2),
));

let mut ai = AiWorld::new();
ai.set_relation(1, 2, -80);              // Ai.SetRelation — faction 1 hates faction 2
assert!(ai.goal(0x1000, "Attack"));      // Ai.Goal — posts to the 1024-slot ring
assert_eq!(ai.bus.drain()[0].hash, goal_action_hash("attack"));
ai.tick(&mut world);                     // per-fixed-step perception update
assert_eq!(world.get::<&PerceptionRecord>(victim).unwrap().hostile_aware, 1);
```

`AiWorld` methods: `goal` (`Ai.Goal`), `direct_action` (`Ai.DirectAction`, pre-hashed), `order` (any order verb — `Role`/`Anchor`/`Squad`/`Deploy`/`SetHaste`/`RemoveGoal`/… — through the same ring, because there is no compiled per-verb body), `set_relation`, `get_relation`, `tick`.

## Seams

- **Consumes [mercs2_core](mercs2_core):** per-entity AI state lives on ECS components in a `mercs2_core::World`; `Transform` / `glam::Vec3` drive the perception pass. Depends on [mercs2_formats](mercs2_formats) for `pandemic_hash_m2` verb hashing.
- **Consumed by [mercs2_engine](mercs2_engine):** re-exported as `mercs2_engine::ai`. The engine runtime holds an `AiWorld` and calls `tick()` each fixed step; the engine's script host implements the `Ai.*` host methods (`ai_goal`, `ai_direct_action`, `ai_set_relation`, `ai_get_relation`, `ai_set_state`, `ai_order`) by forwarding into an `AiWorld`, with the Lua bindings themselves in [mercs2_script](mercs2_script) (`bindings/ai.rs`). `Ai.SetState` lands on a per-GUID `AiBehavior` via `set_state`.

### Gotchas

- **The ring drops, it does not wrap.** Once 1024 actions are queued, further posts return `false` (the exe drops silently; `dropped()` lets a caller observe the budget being hit). `tick` does not drain the ring; the consumer calls `drain()`.
- **"Ai 1024" is the ring, not a per-entity component pool** — an explicit correction in the code map (§2.2).
- **Participation is component-driven.** An entity is an *observer* only with `Perception + Transform + AiFaction`, and a *target* only with `PerceptionRecord + Target + Stimulus + Transform + AiFaction`.
- **Perception model:** an observer *sees* a target within `Perception::range × unit_mult[0]`; it is *aware* of it only when the observer is also inside the **target's** emitted `Stimulus::radius`. Hostile counts additionally require a negative relation. A `Target(false)` entity records no observers; entities never observe themselves. `PerceptionRecord::attackers` is not written by this crate.
- `AiFaction` is a reimpl convenience key (not a shipped reflection component) so the perception pass can consult the relation matrix.
- `AiBehavior::set_state(name, on)` is case-insensitive over the restriction flags (`noexitvehicle`, `nofollow`, `nogrenades`, `noturret`, `novehicle`, `nocover`, `noreport`, `nocapture`, `nohorn`, `noalarm`, `noprone`, `nocrouch`, `pacifist`, `zombie`) and returns `false` for an unknown name rather than silently no-opping.

## See also

- [mercs2_core](mercs2_core), [mercs2_engine](mercs2_engine) — the ECS world and the host that ticks this crate
- [mercs2_script](mercs2_script), [mercs2_bridge](mercs2_bridge) — the Lua surface that drives `Ai.*`
- [mercs2_faction](mercs2_faction) — the faction/reputation loop
- [mercs2_combat](mercs2_combat), [mercs2_vehicle](mercs2_vehicle), [mercs2_population](mercs2_population) — sibling systems
- [Architecture](Architecture)
