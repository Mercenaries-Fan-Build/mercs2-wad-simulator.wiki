# mercs2_faction

The faction / reputation / pursuit ("heat") mechanism of the Mercenaries 2 reimplementation — the combat → infraction → attitude → pursuit loop recovered in `faction_reputation_code_map.md`.

**Kind:** library (no binaries). The relation-matrix write is not in this crate: it lives in [mercs2_ai](mercs2_ai), and this crate emits intents for it (see [Seams](#seams)).

## Scope

This crate owns the host-side faction mechanism — the thin native layer under what was a Lua brain (`mrxfactionmanager.lua`). It is responsible for:

- accruing hostile acts into a per-faction **7-key infraction accumulator**;
- weighting that accumulator into a single **mood** on `report`, folding the negated mood into the faction's relation toward the PMC in `[-100, 100]`;
- classifying the relation into an **attitude level** (Hostile / Neutral / Friendly) that drives shop prices, the HUD meter and colour;
- escalating a faction's **pursuit level** (`0..=3`, "heat") when a relation reaches `-100`, and auto-decaying it on a per-level dwell timer;
- carrying the five faction **reflection components** as real ECS components.

It does **not** own the relation matrix, the AI/behaviour that acts on heat, or the HUD itself — it produces the data those consume.

## The API

Everything hangs off one type, `FactionWorld`:

- **construction** — `FactionWorld::new(pmc)` (relations computed toward that PMC GUID), or `FactionWorld::with_default_relations()`, seeded with the recovered initial relations over the eight standard factions: every faction `+100` toward itself, Pirate `= median(Neutral) = 0`, Guerilla and OC `= median(Friendly) = 66`, Allied copies OC's relation and China copies Guerilla's.
- **accrual** — `add_infraction` / `add_special_infraction` / `add_scripted_infraction` (`Ai.AddInfraction`), plus `set_infraction_multiplier` / `infraction_multiplier` (`Ai.SetInfractionMultiplier`; unset reads `1`) and `accumulator` to read a faction's pending infractions.
- **report** — `report` weights the accumulator into a mood, applies the relation delta, clears the accumulator, escalates pursuit (`MrxFactionManager.Report` → `FinishedReporting`); it returns `false` and does nothing for an empty accumulator. `report_civilian_casualties` is the collateral-damage penalty curve on the same path.
- **relation model** — `set_relation` / `init_relation` / `get_relation` (an unset pair reads `0`). `init_relation` is the Lua `bInit` path: it still emits the relation intent but suppresses the attitude event.
- **policy readouts** — `attitude` / `price_multiplier` / `meter`.
- **heat** — `pursuit_level` / `pursuit_state` / `lock_pursuit` / `clear_pursuit_lock`, advanced by `tick(dt)`.
- **outputs** — the two drainable queues `take_relation_changes()` (`RelationChange { from, to, value }`, already clamped) and `take_attitude_events()` (`AttitudeEvent { faction, toward, old_attitude, new_attitude, relation }`).

Modules:

| Module | Contents |
| --- | --- |
| `mood` | the 7-key `InfractionAccumulator` / `InfractionKind` / `InfractionSlot`, the mood weights, `MOOD_CLAMP_MIN` (`-60`), `EMIT_ORDER`, `civilian_casualty_penalty` |
| `attitude` | `Attitude` (`classify` / `price_multiplier` / `color` / `label` / `median`), `RELATION_MIN/MAX`, the band thresholds `HOSTILE_UPPER` (`-33`) / `FRIENDLY_LOWER` (`33`), `PURSUIT_ESCALATE_AT`, `relation_to_meter`, `METER_LEVELS` (`[0, 25, 50, 75]`) |
| `pursuit` | `PursuitState` (`increment` / `settle` / `lock` / `clear_lock` / `tick`), `PURSUIT_LEVEL_MAX` (`3`), `dwell_secs`, `PURSUIT_REARM_SECS` (`5`) |
| `components` | `FactionMarker` / `FactionValue` / `FactionZone` / `RtFactionZone` / `Suspect` with their m2 class hashes and strides |
| `factions` | `FACTION_TEMPLATES` (the eight), `FACTION_ABBREVS`, `DYNAMIC_FACTIONS` / `is_dynamic`, `faction_guid`, `SELF_RELATION` |

The policy numbers:

| Item | Value |
| --- | --- |
| mood weights | `DamagePerson ×3`, `DamageObject ×1`, `DestroyPerson ×50`, `DestroyObject ×25`, `Hijack ×10`, `Trespassing ×20`, `SpecialEvent = id × score` (`mrxfactionmanager.lua:1212-1219`) |
| attitude bands | Hostile `[-100, -33)`, Neutral `[-33, 33)`, Friendly `[33, 100]` |
| price multiplier | Hostile `None` (will not sell), Neutral `1.5`, Friendly `1.0` |
| HUD colour | Hostile `255/0/0`, Neutral `200/200/200`, Friendly `0/127/255` |
| meter | `100 · (relation + 100) / 200` (`ConvertRelationToMeterValue`) |
| civilian penalty | `-5000 · 2^(kills/20)`, floored at `-1,000,000` (`mrxfactionmanager.lua:815-823`) |
| pursuit dwell | level 1 = 120 s, level 2 = 300 s (`Pg.SetPursuitLevelTimes(120, 300)`) |

Every component hash equals `mercs2_formats::hash::pandemic_hash_m2(class_name)`, asserted in the `components` tests.

## Usage

```rust
use mercs2_faction::{factions, Attitude, FactionWorld, InfractionKind};

let mut w = FactionWorld::with_default_relations();
let oil = factions::faction_guid("OC");
assert_eq!(w.attitude(oil), Attitude::Friendly);      // starts at 66
let _ = w.take_relation_changes();                     // drain the seeding intents

// Two kills (2 × 50) and a hijack (1 × 10): mood 110 → relation 66 - 110 = -44.
w.add_infraction(oil, InfractionKind::DestroyPerson, oil as i32, 2);
w.add_infraction(oil, InfractionKind::Hijack, oil as i32, 1);
w.report(oil);
assert_eq!(w.attitude(oil), Attitude::Hostile);
assert_eq!(w.price_multiplier(oil), None);             // Hostile will not sell
assert_eq!(w.pursuit_level(oil), 0);                   // -44 has not reached -100

// Another report pushes the relation to the -100 floor → heat level 1.
w.add_infraction(oil, InfractionKind::DestroyPerson, oil as i32, 2);
w.report(oil);
assert_eq!(w.pursuit_level(oil), 1);

w.tick(121.0);                                         // level 1 dwell is 120 s
assert_eq!(w.pursuit_level(oil), 0);
```

### Gotchas (kept from the source)

- **The relation write is not this crate's.** If nobody drains `take_relation_changes()`, the queue grows without bound and the AI matrix never learns of the change.
- **The mood clamp is asymmetric.** Mood is clamped `≥ -60` *before* being negated into the relation delta, so one favourable report raises a relation by at most `+60`, while an unfavourable one is bounded only by the `-100` floor.
- **`SpecialEvent` has no fixed weight** — its term is `id × score`. `add_scripted_infraction` routes through it with the faction's standing multiplier; a multiplier of `0` drops the infraction entirely (as `gurcon002.lua` toggles `0 ↔ 1` around scripted damage windows).
- **Infractions do not passively decay.** `tick(dt)` only advances pursuit countdowns; an accumulator persists until a `report` consumes it. Likewise, `set_relation` alone does **not** escalate pursuit — escalation rides the `report` / `report_civilian_casualties` paths.
- **Level-3 pursuit has no auto-decay** (`dwell_secs(3) == None`): `SetPursuitLevelTimes` supplies only the level-1 and level-2 times, so a level-3 heat holds until it is cleared.
- **`Attitude::Friendly.median()` is the band midpoint `(33 + 100) / 2 = 66`.** The Lua's exact rounding of `median(Friendly)` is not pinned in the code map; it feeds the default Guerilla/OC starting relations.
- **`RtFactionZone` is an opaque 28-byte blob** (`[u8; 28]`, stride `0x1c`); its field layout is not recovered.
- **`faction_guid` is a standalone default** (`pandemic_hash_m2(template)`). The engine resolves GUIDs via `Pg.GetGuidByName`, which may return a registry handle rather than the raw m2 hash; `FactionWorld` is GUID-agnostic (`u32` keys), so feed it the game's real GUIDs if it supplies them.

## Seams

- **Consumes** [mercs2_core](mercs2_core) — the five reflection components are ordinary `mercs2_core` ECS components (`world.spawn((FactionMarker{..}, FactionZone{..}, Suspect::default()))`).
- **Consumes** [mercs2_formats](mercs2_formats) — `faction_guid` and the component-hash tests use `pandemic_hash_m2`.
- **Emits to** [mercs2_ai](mercs2_ai) — the carve seam. Per the leaf-crate rule this crate does **not** depend on `mercs2_ai`; it emits `RelationChange` intents that the game mirrors into `mercs2_ai::RelationMatrix`. It keeps its own relation model to compute deltas, level crossings and pursuit escalation, exactly as `mrxfactionmanager.lua` held `_tFactions[x]` state *and also* called `Ai.SetRelation`.
- **Emits to the event bus** — `AttitudeEvent` (the `Event.Post("Attitude", …)` payload) is emitted only when a relation change crosses a *level* boundary; the host forwards it to HUD / PDA / music.
- **Driven by the engine's script host** — [mercs2_engine](mercs2_engine) re-exports the crate as `mercs2_engine::faction`, and its script host holds a `FactionWorld::with_default_relations()`. The [mercs2_script](mercs2_script) `Ai.*` bindings reach it: `Ai.AddInfraction` → `add_scripted_infraction`, `Ai.SetInfractionMultiplier` → `set_infraction_multiplier`, and `Ai.SetAttitude` / `Ai.ChangeRelation` → `set_relation` (the host also writes the same value straight into the AI relation matrix). The `Report.*` lifecycle bindings (`Init` / `Completed` / `Failed` / `GetInfractions`) call `report` and `accumulator`.
- **`Ai.SetInfractionMultiplier` takes a fractional argument** in shipped Lua (`oilcon021.lua:109` passes `0.1`). The binding reads it as a float and the host truncates it to this crate's integer multiplier, so a sub-1 multiplier becomes `0` (infractions disabled).

The Lua surface it stands in for: `Ai.AddInfraction`, `Ai.Get/SetRelation`, `Ai.SetInfractionMultiplier`, `Pg.*Pursuit*`, `MrxFactionManager`.

## See also

- [mercs2_ai](mercs2_ai) — owns the relation matrix this crate feeds
- [mercs2_core](mercs2_core) — the ECS the reflection components live in
- [mercs2_combat](mercs2_combat) — the source of hostile acts that become infractions
- [mercs2_ui](mercs2_ui) — the HUD faction gauge that reads `attitude` / `meter` / `color`
- [mercs2_script](mercs2_script) / [mercs2_engine](mercs2_engine) — the `Ai.*` / `Report.*` bindings and the host that owns `FactionWorld`
- [mercs2_formats](mercs2_formats) — `pandemic_hash_m2`, used to verify component hashes
- [Architecture](Architecture)
