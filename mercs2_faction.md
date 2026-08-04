# mercs2_faction

The faction / reputation / pursuit ("heat") mechanism of the Mercenaries 2 reimplementation — the combat → infraction → attitude → pursuit loop recovered in `faction_reputation_code_map.md`.

Library crate (no binaries). Despite being a reimplementation crate, this one is **mature**: the whole recovered loop is implemented against oracle-verified constants, there are no `todo!()`/`unimplemented!()` stubs, and the behaviour is exercised by unit tests. What is deliberately *not* here is the relation-matrix write — that lives in [mercs2_ai](mercs2_ai) and this crate only emits intents (see [Seams](#seams)).

## Scope

This crate owns the host-side faction mechanism — the thin native layer under what was a Lua brain (`mrxfactionmanager.lua`). It is responsible for:

- accruing hostile acts into a per-faction **7-key infraction accumulator**;
- weighting that accumulator into a single **mood** on `report`, folding the negated mood into the faction's relation toward the PMC in `[-100, 100]`;
- classifying the relation into an **attitude level** (Hostile / Neutral / Friendly) that drives shop prices, the HUD meter and colour;
- escalating a faction's **pursuit level** (`0..=3`, "heat") when a relation bottoms out at `-100`, and auto-decaying it on a per-level dwell timer;
- carrying the five faction **reflection components** as real ECS components.

It does **not** own the relation matrix, the AI/behaviour that acts on heat, or the HUD itself — it produces the data those consume.

## Current state

Fully implemented (~1300 LOC across six modules, no stubs). Everything hangs off one type, `FactionWorld`:

- **accrual** — `add_infraction` / `add_special_infraction` / `add_scripted_infraction` (`Ai.AddInfraction`), plus `set_infraction_multiplier` (`Ai.SetInfractionMultiplier`).
- **report** — `report` weights the accumulator into a mood, applies the relation delta, clears the accumulator, escalates pursuit (`MrxFactionManager.Report` → `FinishedReporting`); `report_civilian_casualties` is the collateral-damage penalty curve on the same path.
- **relation model** — `set_relation` / `init_relation` / `get_relation`.
- **policy readouts** — `attitude` / `price_multiplier` / `meter`.
- **heat** — `pursuit_level` / `pursuit_state` / `lock_pursuit` / `clear_pursuit_lock`, advanced by `tick(dt)`.
- **outputs** — the two drainable queues `take_relation_changes()` and `take_attitude_events()`.

Modules: `mood` (the 7-key `InfractionAccumulator` / `InfractionKind`, mood weights, the `-60` clamp, `civilian_casualty_penalty`); `attitude` (`Attitude` band classify + `price_multiplier` / `color` / `label` / `median`, `relation_to_meter`, `METER_LEVELS`); `pursuit` (`PursuitState`, `dwell_secs`); `components` (`FactionMarker` / `FactionValue` / `FactionZone` / `RtFactionZone` / `Suspect` with m2 class hashes + strides); `factions` (the eight `FACTION_TEMPLATES`, abbrevs, `faction_guid`, `is_dynamic`).

Constants are recovered, not invented — mood weights (×3 / ×1 / ×50 / ×25 / ×10 / ×20, `SpecialEvent` = `id × score`) come from `mrxfactionmanager.lua:1212`, the civilian penalty `-5000 · 2^(kills/20)` (floored at `-1,000,000`) from `:815`, and every component hash equals `mercs2_formats::hash::pandemic_hash_m2(class_name)`, asserted in the `components` tests.

### Gotchas (kept from the source)

- **The relation write is not this crate's.** If nobody drains `take_relation_changes()`, the queue grows unboundedly and the AI matrix never learns of the change.
- **The mood clamp is asymmetric.** Mood is clamped `≥ -60` *before* being negated into the relation delta, so one favourable report raises a relation by at most `+60`, while an unfavourable one is bounded only by the `-100` floor.
- **`SpecialEvent` has no fixed weight** — its term is `id × score`. `add_scripted_infraction` routes through it with the faction's standing multiplier; a multiplier of `0` drops the infraction entirely (as `gurcon002.lua` toggles `0 ↔ 1` around scripted damage windows).
- **Infractions do not passively decay.** `tick(dt)` only advances pursuit countdowns; an accumulator persists until a `report` consumes it. Likewise, `set_relation` alone does **not** escalate pursuit — escalation rides the `report` paths.
- **Level-3 pursuit has no auto-decay** (`dwell_secs(3) == None`); a level-3 heat holds until explicitly cleared. Confirm-live, not an invented number.
- **`RtFactionZone` is an opaque 28-byte blob** (`[u8; 28]`), field layout unrecovered.
- **`faction_guid` is a standalone default.** The engine resolves GUIDs via `Pg.GetGuidByName`, which may return a handle rather than the raw m2 hash; `FactionWorld` is GUID-agnostic (`u32` keys), so feed it the game's real GUIDs if it supplies them.

## Seams

- **Consumes** [mercs2_core](mercs2_core) — the five reflection components are ordinary `mercs2_core` ECS components (`world.spawn((FactionMarker{..}, FactionZone{..}, Suspect::default()))`).
- **Consumes** [mercs2_formats](mercs2_formats) — component class hashes are verified against `pandemic_hash_m2`.
- **Emits to** [mercs2_ai](mercs2_ai) — the carve seam. Per the leaf-crate rule this crate does **not** depend on `mercs2_ai`; it emits `RelationChange` intents (already clamped) that the game mirrors into `mercs2_ai::RelationMatrix`. It keeps its own relation model to compute deltas, level crossings and pursuit escalation, exactly as `mrxfactionmanager.lua` held `_tFactions[x]` state *and also* called `Ai.SetRelation`.
- **Emits to the event bus** — `AttitudeEvent` (the `Event.Post("Attitude", …)` payload) is emitted only when a relation change crosses a *level* boundary; the host forwards it to HUD / PDA / music.

The Lua surface it stands in for: `Ai.AddInfraction`, `Ai.Get/SetRelation`, `Ai.SetInfractionMultiplier`, `Pg.*Pursuit*`, `MrxFactionManager`. The script host that would drive this loop is [mercs2_script](mercs2_script) / [mercs2_game](mercs2_game).

## See also

- [mercs2_ai](mercs2_ai) — owns the relation matrix this crate feeds
- [mercs2_core](mercs2_core) — the ECS the reflection components live in
- [mercs2_combat](mercs2_combat) — the source of hostile acts that become infractions
- [mercs2_ui](mercs2_ui) — the HUD faction gauge that reads `attitude` / `meter` / `color`
- [mercs2_formats](mercs2_formats) — `pandemic_hash_m2`, used to verify component hashes
- [Architecture](Architecture)
