# mercs2_combat

Weapons and combat for the Mercenaries 2 reimplementation: `wpn_*` gun stats, the projectile lifecycle, the homing/lock-on FSM, and a damage/explosion applier.

Library crate (a leaf simulation crate). Unlike many engine crates it is **not** an early scaffold — it is a real, tested implementation (~3.9k LOC, no `todo!()`/`unimplemented!()`), with exactly one honestly-fenced stand-in (the damage solver, see below).

## Scope

`mercs2_combat` owns the whole per-frame combat pipeline as ECS components plus systems over a `hecs::World`. From the trigger pull to the resulting FX record, it covers: fire-rate/magazine/reload gating and hitscan-vs-projectile dispatch (firing); the lock-on FSM plus guided-missile launch and flight (homing); projectile integration and detonation (projectile); the damage/explosion applier that posts into the destruction FSM (damage); and the `wpn_*` weapon-def blob parse plus the engine-side bodies for the `Weapon` / `Airstrike` / inventory Lua cfuncs.

It is a **leaf** crate: hit tests go through `mercs2_core::PhysicsQuery`, events go on the `mercs2_core` event bus, and it depends only on [mercs2_core](mercs2_core) + [mercs2_formats](mercs2_formats) — no leaf→leaf edge.

## Current state

Implemented and exercised end-to-end by tests (a locked rocket launcher fires through the full `WeaponSystem` tick, tracks, detonates, and damages a target). The reimpl is derived from `docs/reverse_engineer/weapons_combat_code_map.md`; the following are **faithful ports**, read first-hand:

| Reimpl | Exe |
| --- | --- |
| `WeaponSystem::update` — gameplay-system tick order | `FUN_0051cff0` |
| `homing::homing_lock_system` — lock FSM (states 1/2/3) | `FUN_0052dce0` |
| `homing::launch_missile` | `FUN_0052d120` |
| `homing::homing_flight_system` — guided-flight integration | `FUN_0052e1f0` |
| `projectile::projectile_system` | Xbox `Update::Gravity` → `Movement` → `Raycast` |

`stats::parse_weapon_block` unwraps a `wpn_*` block → the weapon-def container (type-hash `0x9f8bca10`) → its UCFX `data` chunk → the `0x787c0871`-tagged sub-objects, endian-aware (retail PC `vz.wad` is LE, Xbox/PS3 source BE). Event identities (`DamageMsg 0xC6507EE1`, `DestroyMsg 0x1ED7AD78`, the homing-lock family, `HomingLaunched`, `WeaponEvent`) are verified against `pandemic_hash_m2(name)`. Modules `inventory` and `ragdoll` round out ammo bookkeeping and a launch-impulse ragdoll stand-in.

**The one documented wall — confirm-live:** the exe's per-hit damage/explosion solver (`ApplyDamage*` / `UpdateExplosions` / `PhysicsCreateExplosion` / `ApplyExplosionToBodies`) is string-only/SecuROM on both builds and is **unread**. The `damage` module is a clearly-marked modern stand-in built from the *authored* dropoff/radius fields; every stand-in choice carries a `// CONFIRM-LIVE:` comment. Its **outputs** (`DamageMsg`/`DestroyMsg`) are the exe's known outputs, so retargeting later is a swap, not a rewrite. Also confirm-live: the `wpn_*` byte-offset → named-stat binding, so per-weapon stats fall back to recovered exe schema defaults (`iClipSize 30`, `MaxAmmoReserve 60`, `RateOfFire 120`, …). See `DEFERRED.md`.

## Seams

**Entry point** — `WeaponSystem` is the driver. Construct it, call `tick` once per fixed step to sequence the passes in the exe's order (**homing lock → firing → guided flight → projectiles → explosions**), then `take_impacts` to drain the frame's resolved-hit FX records for the decal/particle consumers. `WeaponSystem::update` is the stateless variant that discards impacts.

```rust
let mut sys = WeaponSystem::default();
for _ in 0..600 {
    // physics: the PhysicsQuery seam. None ⇒ hitscans miss, projectiles fly to
    // lifetime, explosions still damage by ECS overlap (how it ran pre-physics).
    sys.tick(&mut world, 1.0 / 60.0, &mut bus, None);
    for impact in sys.take_impacts() { /* impact.kind / .point / .normal */ }
}
```

- **Consumes** `mercs2_core::PhysicsQuery` for hitscan / swept-raycast / explosion tests, `mercs2_core`'s `EventBus`, and the shared `Transform`/`Health`/`World` types. Parses `wpn_*` blobs via [mercs2_formats](mercs2_formats).
- **Emits** `DamageMsg`/`DestroyMsg` on the bus (the destruction FSM in [mercs2_destruction](mercs2_destruction) is the consumer), the homing-lock/launch/`WeaponEvent` bus posts, and the `Impact` output channel that the decal ([mercs2_decal](mercs2_decal)) and particle consumers spawn FX from.
- **Lua**: this crate supplies the *bodies* for `Weapon.*` / `Human.Inventory.*` / `Object.SetInfiniteAmmo` / `Airstrike.*`; the *bindings* live in [mercs2_script](mercs2_script), because a leaf sim crate may not depend on the script host.

### Gotchas

- **Do not read `damage` as recovered math.** Falloff and mitigation are a stand-in; only the taxonomy (`DamageKey`, `ExplosionSize`) and the emitted messages are recovered.
- **`WeaponStats` values are schema defaults, not per-weapon values.** The blob is parsed, but the positional field order is not pinned on disk; sub-objects are exposed raw (`sub.f32(i)` / `sub.i32(i)`) for the follow-up rather than inventing numbers.
- Passing `physics: None` is legal and degrades predictably.
- Explosion `Impact` normals are a fixed world-up (`+Y`) FX convention, not a measured surface; degenerate `RayHit` normals fall back to the negated travel direction.
- `Health` here is a local stand-in for the destruction system's `RuntimeHealth`; the event contract is already faithful.

## See also

- [mercs2_core](mercs2_core) — `PhysicsQuery`, `EventBus`, shared ECS types
- [mercs2_formats](mercs2_formats) — `wpn_*` blob / UCFX / hash primitives
- [mercs2_destruction](mercs2_destruction) — the `DamageMsg`/`DestroyMsg` consumer
- [mercs2_script](mercs2_script) — where the `Weapon` / `Airstrike` Lua bindings live
- [mercs2_decal](mercs2_decal) — an `Impact` channel consumer
- [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game) — the hosts that drive the fixed-step tick
- [Architecture](Architecture)
