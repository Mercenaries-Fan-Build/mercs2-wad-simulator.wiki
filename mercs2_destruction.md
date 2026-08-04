# mercs2_destruction

Entity destruction for the Mercenaries 2 reimplementation: the **health → damage messages → per-node state machine → node-enable** pipeline, plus the debris/emitter side effects the entered states ask for.

**Kind:** library. **Maturity:** mature — a small, focused, unit-tested runtime system with a stable public surface, wired into the engine and the live Workshop console. The FSM half is exercised by five tests; the honest caveats below are about *fidelity to retail*, not implementation gaps. **Key dependencies:** exactly [mercs2_core](mercs2_core) (the `Destructible` component and the ECS `World`) and [mercs2_formats](mercs2_formats) (the state-machine format and its pure replay functions) — nothing else, satisfying the workspace carve rule.

## What it is / why it exists

Destruction in retail is not physics — it is a **state machine over model nodes**. As an entity's health falls, damage messages are delivered; a per-switch-node machine consumes them and transitions between states; entering a state flips whole HIER subtrees `SHOW`/`HIDE` and can run an enter-script that spawns debris or starts a fire. This crate is the runtime that drives that loop:

```text
Health ↓  →  DamageMsg (0xC6507EE1) / DestroyMsg (0x1ED7AD78)
          →  per-switch-node state machine  (SetStateOnMsg)
          →  SHOW / HIDE over HIER SUBTREES
          →  the node-enable table (OBJ+0x2a0) = draw-gate clause 3
          +  CreateObject (debris) / StartEmitter (fire) from the entered state's enter-script
```

The states are `Pristine → Damaged → StartDestroyed → Destroyed`, plus **`DetachState`** for break-parts — the mechanism behind a car shedding a hood or a tank losing its turret as health falls. Because `SHOW`/`HIDE` act on a whole subtree, a governed parent takes its children with it.

**Why a crate, and not part of [mercs2_physics](mercs2_physics):** destruction contains essentially no physics math. Physics is a *consumer* of its output (debris get rigid bodies), not its host. Hosting it in `mercs2_physics` would force that crate to depend on the orchestrator parser and to write render state; here the natural dependencies are just core + formats.

Code map: `docs/reverse_engineer/state_machine_destruction_code_map.md`, with the vehicle-side reading in `docs/modernization/vehicle_model_spec.md` §5.

## Where it fits

Section: **Engine — core & hosts**. It is a leaf system crate.

**Depends on:** [mercs2_core](mercs2_core) (`Destructible`, `Health`, `ModelRef`, `World`, `Entity`) and [mercs2_formats](mercs2_formats) (`orchestrator::{StateMachine, HierNode, node_states_for_delivered, machine_node_enable, damage_messages, enter_commands}` plus the engine hash).

**Depended on by** the host: [mercs2_engine](mercs2_engine) consumes `node_enable` to gate draws and drains the emitted intents; [mercs2_physics](mercs2_physics) gives spawned debris rigid bodies; and the Workshop console consumes the `live` module's generated Lua over [mercs2_bridge](mercs2_bridge).

The work is deliberately split three ways:

| Piece | Home |
|---|---|
| `Destructible` component (delivered set, chosen states, node-enable table) | [mercs2_core](mercs2_core) |
| Machine format + pure replay (`node_states_for_delivered`, `machine_node_enable`) | [mercs2_formats](mercs2_formats) `::orchestrator` |
| The runtime system + side-effect intents | **here** |
| Consuming `node_enable` to gate draws | [mercs2_engine](mercs2_engine) |
| Giving debris rigid bodies | [mercs2_physics](mercs2_physics) |

## Usage

The one entry point per tick:

```rust
let intents = destruction_system(&mut world, &assets, DamageBands::default());
// the engine drains: CreateObject -> spawn debris, StartEmitter -> start fire FX
```

`destruction_system` queries every entity carrying `(&Health, &ModelRef, &mut Destructible)`, delivers the machine's message bands as health falls, keeps the delivered set monotonic, recomputes `chosen` + `node_enable` only when a genuinely new message lands, and returns the side-effect intents produced this tick.

**The asset seam.** The parsed machine + HIER do not live here — they live in the engine's asset store. The system takes a `&dyn DestructionAssets` so no leaf→leaf edge appears (the same pattern as `mercs2_anim`'s `AnimAssets`):

```rust
pub trait DestructionAssets {
    fn machine(&self, model: u32) -> Option<&StateMachine>; // None for most props
    fn hier(&self, model: u32) -> Option<&[HierNode]>;      // SHOW/HIDE walk its parent links
}
```

**The intents.** A `DestructionIntent { entity, kind, args }` is *recorded, not performed* — nothing spawns until the engine drains it. `IntentKind` is `CreateObject` (debris / a shed part becomes this) or `StartEmitter` (fire/smoke). `args` carries **every** pushed argument in script order, and `intent.template()` returns the last one — the current best candidate for the spawned template hash (see the gotcha below).

**Damage bands.** `DamageBands { damaged_below: f32 }` (default `0.5`) sets the health fraction at which the minor band is delivered; the terminal band fires at zero health.

**Live control (`live` module).** A set of pure functions that *generate Lua* for the Workshop console to send into a running game over the bridge — inspect and drive a destructible without a rebuild:

```rust
let lua = live::set_state_lua("truck_01", "turret", "Destroyed")?; // ObjectState.SetState(guid, node, state)
let watch = live::watch_lua();                                     // OnStateChange watcher
// also: states(), state_hash(), demolish_lua(), repair_lua(), print_machine_lua(), read_health_lua()
```

These only produce bytes (unit-testable); the console runs them.

## Key concepts / gotchas

- **`Destructible::delivered` is monotonic — the machine never walks backwards.** `mercs2_formats` also offers `node_states_for_health`, which derives the machine's position from the *current* health fraction — convenient, but it walks the machine backwards when health is restored, so a shed door would reattach. Retail delivers a message once and only moves forward. This crate keeps the delivered set per entity and recomputes only when a new message lands. `the_machine_never_walks_backwards_when_health_is_restored` pins it.

- **The node-enable seed is not ground truth.** `NodeSeed`'s variants are a choice validated against real models; the engine constructor's `memset` sits behind a register alias in the decomp (`model_render_gate_spec.md` §6). Everything downstream inherits that caveat.

- **The health→message band thresholds are ours, not the engine's.** Retail posts real damage messages with live HP math we have not recovered. The *states* those messages reach are the engine's own; `DamageBands` makes the approximation explicit and tunable rather than burying a magic number.

- **Intents are recorded, not performed.** A caller that ignores the return value of `destruction_system` gets correct geometry and no effects — no debris, no fire.

- **`CreateObject` carries five arguments; the first is a constant `0x1`.** Measured against retail machines (`mercs2_probe --bin seedcmp`, `SEEDCMP_ARGS=1`), e.g. `ch_veh_tank_ztz98` spawns `[0x1, 0x0, 0x31eb7ea2, 0x37a605ff, 0x243a5276]`. Slot 3 is constant across a model's spawns (a type/class hash?) while the **last** slot varies per spawn, so `template()` returns the last — but which slot is authoritative is **not confirmed**, which is why the raw list is carried and the caller decides. A regression to `args.first()` would resolve every debris template to `1`; a dedicated test guards against exactly that.

- **The wreck body is geometry, not a spawn.** A shed *part* becomes a `CreateObject`; the wreck *body* itself is geometry in the container, shown by `DestroyedState`. An older doc claimed otherwise — see `vehicle_model_spec.md` §9.

- **Live `SetState` is 3-arg and node-keyed, and is not a destroy.** The verified write path is `ObjectState.SetState(guid, nodeHash, stateHash)` — an older emission of `Object.SetState(guid, state)` was *not a real native* and silently did nothing. `SetState` drives the machine's logical state (it fires `OnStateChange`) but the object stays alive; visible destruction is the health path (`Ess.Object.kill`), with `StartDestroyedState` the state that plays the wreck. There is no Lua getter for destruction state — the read side is `PrintStateMachine` plus the `OnStateChange` watcher.

## See also

- [mercs2_core](mercs2_core) — the `Destructible` component and the ECS `World` the system runs over
- [mercs2_formats](mercs2_formats) — the state-machine format and its pure replay/parse functions (`orchestrator`)
- [mercs2_engine](mercs2_engine) — consumes `node_enable` for draw-gating and drains the intents
- [mercs2_physics](mercs2_physics) — gives spawned debris rigid bodies
- [mercs2_bridge](mercs2_bridge) — carries the `live` module's generated Lua into the running game
- [Architecture](Architecture) — the workspace carve rule and the crate dependency graph
