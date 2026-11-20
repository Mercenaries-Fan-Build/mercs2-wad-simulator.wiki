# mercs2_destruction

Entity destruction for the Mercenaries 2 reimplementation: the **health → damage messages → per-node state machine → node-enable** pipeline, plus the debris/emitter side effects the entered states ask for.

**Kind:** library. **Key dependencies:** exactly [mercs2_core](mercs2_core) (the `Destructible` component and the ECS `World`) and [mercs2_formats](mercs2_formats) (the state-machine format and its pure replay functions) — nothing else, satisfying the workspace carve rule.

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

**Why a crate, and not part of [mercs2_physics](mercs2_physics):** destruction contains essentially no physics math. Hosting it in `mercs2_physics` would force that crate to depend on the orchestrator parser and to write render state; here the natural dependencies are just core + formats.

Code map: `docs/reverse_engineer/state_machine_destruction_code_map.md`, with the vehicle-side reading in `docs/modernization/vehicle_model_spec.md` §5.

## Where it fits

Section: **Engine — core & hosts**. It is a leaf system crate.

**Depends on:** [mercs2_core](mercs2_core) (`Destructible`, `Health`, `ModelRef`, `World`, `Entity`) and [mercs2_formats](mercs2_formats) (`orchestrator::{StateMachine, HierNode, node_states_for_delivered, machine_node_enable, damage_messages, enter_commands, STATE_VOCABULARY, state_name}` plus the engine hash).

**Depended on by** [mercs2_engine](mercs2_engine) (and declared as a dependency of [mercs2_workshop](mercs2_workshop)). The engine's `destruction` module wraps it:

* `DestructionStore` implements `DestructionAssets` — per-model machine + HIER keyed by model name-hash, filled with `insert` / `insert_model` / `load_from_wad` (a model that will not assemble is recorded as not destructible, so the parse is not retried every frame).
* `sync_destruction_to_scene` copies each entity's `Destructible::node_enable` into its render state so the draw gate (clause 3) sees it — one-directional, the World is authoritative.
* `destruction_frame` runs the system and the sync and returns the intents.
* It re-exports `DamageBands as Bands`, `DestructionIntent as Intent` and `IntentKind`, so the game names the vocabulary through `mercs2_engine::destruction::*`.

The engine's `GameplaySystems` collects the intents each tick (`take_destruction_intents`); [mercs2_game](mercs2_game) drains them: `StartEmitter` starts an impact-fire emitter at the entity's origin, and `CreateObject` spawns `ModelRef { model: intent.template() }` at the entity's origin when that model is resident in the scene, counting the miss otherwise.

| Piece | Home |
|---|---|
| `Destructible` component (delivered set, chosen states, node-enable table) | [mercs2_core](mercs2_core) |
| Machine format + pure replay (`node_states_for_delivered`, `machine_node_enable`) | [mercs2_formats](mercs2_formats) `::orchestrator` |
| The runtime system + side-effect intents | **here** |
| Asset store, World→Scene sync of `node_enable` | [mercs2_engine](mercs2_engine) `::destruction` |
| Draining the intents (fire FX, debris spawns) | [mercs2_game](mercs2_game) |

## Usage

The one entry point per tick:

```rust
let intents = destruction_system(&mut world, &assets, DamageBands::default())?;
// the host drains: CreateObject -> spawn debris, StartEmitter -> start fire FX
```

`destruction_system` queries every entity carrying `(&Health, &ModelRef, &mut Destructible)`, delivers the machine's message bands as health falls, keeps the delivered set monotonic, recomputes `chosen` + `node_enable` only when a genuinely new message lands (or on the first run, when `chosen` is empty), and returns the side-effect intents produced this tick. Side effects fire once, on the tick a switch node *enters* a new state. Entities whose model has no state machine are skipped. It returns `Result<Vec<DestructionIntent>, String>`: an error from `machine_node_enable` (a `SetState` chain nested past 64 levels, a malformed `OSMStateParameter`, a record count that does not match the HIER) is returned naming the entity and model.

**The asset seam.** The parsed machine + HIER do not live here — they live in the engine's asset store. The system takes a `&dyn DestructionAssets` so no leaf→leaf edge appears (the same pattern as `mercs2_anim`'s `AnimAssets`):

```rust
pub trait DestructionAssets {
    fn machine(&self, model: u32) -> Option<&StateMachine>; // None for most props
    fn hier(&self, model: u32) -> Option<&[HierNode]>;      // SHOW/HIDE walk its parent links
}
```

**The intents.** A `DestructionIntent { entity, kind, args }` is *recorded, not performed* — nothing spawns until the host drains it. `IntentKind` is `CreateObject` (debris / a shed part becomes this) or `StartEmitter` (fire/smoke). `args` carries **every** pushed argument in script order, and `intent.template()` returns the last one (`None` for a command with no arguments).

**Damage bands.** `DamageBands { damaged_below: f32 }` (default `0.5`) sets the health fraction under which the machine's minor band is delivered; the terminal band is delivered once `Health::is_dead()`.

**Live control (`live` module).** Pure functions that *generate Lua* to send into a running game over the bridge ([mercs2_bridge](mercs2_bridge)) — inspect and drive a destructible without a rebuild:

| Function | Emits |
|---|---|
| `states()` / `state_hash(name)` | the name-cracked members of `orchestrator::STATE_VOCABULARY` as `(name, hash)`; case-insensitive lookup. |
| `set_state_lua(target, node, state)` | `ObjectState.SetState(guid, node, String.GetHash("<State>"))`. Returns `Err` for an empty node or a state name outside the vocabulary (the error lists the known names). |
| `print_machine_lua(target)` | `ObjectState.PrintStateMachine(guid)` — dumps every node and its current state to the game log. |
| `watch_lua()` | an `OnStateChange(guid, node, state)` handler that chains any existing one and prints each transition with the state resolved to its vocabulary name. |
| `demolish_lua(target)` / `repair_lua(target)` | `Ess.Object.kill(g)`; `Ess.Object.setHealth(g, Ess.Object.maxHealth(g))` + `Ess.Object.revive(g)`. |
| `read_health_lua(target)` | prints `Ess.Object.health(g)` / `Ess.Object.maxHealth(g)`. |
| `guid_expr(target)` / `node_expr(node)` | target: a bare word becomes `Ess.Guid("name")`, anything with `(`, `)`, `.`, `[`, a quote or a leading digit passes through as an expression. Node: `0x…` becomes `Sys.StringToGuid("0x…")`, a name becomes `String.GetHash("name")`. |

```rust
let lua = live::set_state_lua("truck_01", "turret", "DestroyedState")?;
let watch = live::watch_lua();
```

These only produce bytes (unit-tested on the exact emitted chunks); the caller sends them.

## Key concepts / gotchas

- **`Destructible::delivered` is monotonic — the machine never walks backwards.** `mercs2_formats` also offers `node_states_for_health`, which derives the machine's position from the *current* health fraction — convenient, but it walks the machine backwards when health is restored, so a shed door would reattach. Retail delivers a message once and only moves forward. This crate keeps the delivered set per entity and recomputes only when a new message lands. `the_machine_never_walks_backwards_when_health_is_restored` pins it.

- **The node-enable table is retail's state machine** (`orchestrator::machine_node_enable`, `docs/reverse_engineer/hibernation_grid.md` §2): `InitState`, then each node's chosen state entered directly — the intermediate states a damage path passes through are not replayed.

- **The health→message band thresholds are ours, not the engine's.** Retail posts real damage messages with live HP math that is not recovered. The *states* those messages reach are the engine's own; `DamageBands` makes the approximation explicit and tunable rather than burying a magic number.

- **Intents are recorded, not performed.** A caller that ignores the return value of `destruction_system` gets correct geometry and no effects — no debris, no fire.

- **`CreateObject` carries five arguments; the first is a constant `0x1`.** Measured against retail machines, e.g. `ch_veh_tank_ztz98` spawns `[0x1, 0x0, 0x31eb7ea2, 0x37a605ff, 0x243a5276]`. Slot 3 is constant across a model's spawns while the **last** slot varies per spawn, so `template()` returns the last — but which slot is authoritative is **not confirmed**, which is why the raw list is carried and the caller decides. A regression to `args.first()` would resolve every debris template to `1`; a dedicated test guards against exactly that.

- **The wreck body is geometry, not a spawn.** A shed *part* becomes a `CreateObject`; the wreck *body* itself is geometry in the container, shown by `DestroyedState` (`vehicle_model_spec.md` §9).

- **Live `SetState` is 3-arg and node-keyed, and is not a destroy.** The write path is `ObjectState.SetState(guid, nodeHash, stateHash)`; a destructible has many nodes and node `0x0` is not valid — list them with `print_machine_lua` or `watch_lua`. `SetState` drives the machine's logical state (it fires `OnStateChange`) but the object stays alive; visible destruction is the health path (`Ess.Object.kill`), with `StartDestroyedState` the state that plays the wreck. There is no Lua getter for destruction state — the read side is `PrintStateMachine` plus the `OnStateChange` watcher.

- **`OnStateChange` arguments arrive as GUIDs.** `watch_lua` stringifies them with `Sys.GuidToString` and looks names up in a string-keyed table; a numeric-keyed table would never match under Lua 5.1 floats. Unknown states print as the bare `0x…`.

## See also

- [mercs2_core](mercs2_core) — the `Destructible` component and the ECS `World` the system runs over
- [mercs2_formats](mercs2_formats) — the state-machine format and its pure replay/parse functions (`orchestrator`)
- [mercs2_engine](mercs2_engine) — the asset store and the World→Scene sync of `node_enable`
- [mercs2_game](mercs2_game) — drains the intents
- [mercs2_bridge](mercs2_bridge) — carries the `live` module's generated Lua into the running game
- [Architecture](Architecture) — the workspace carve rule and the crate dependency graph
