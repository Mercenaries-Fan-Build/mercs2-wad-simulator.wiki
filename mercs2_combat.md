# mercs2_combat

Weapons and combat for the Mercenaries 2 reimplementation: `wpn_*` gun stats, the projectile lifecycle, the homing/lock-on FSM, the damage/explosion solver, the inventory/loadout operations, and the ragdoll death-reaction handoff.

**Kind:** library (a leaf simulation crate). Owned Lua namespaces: `Weapon`, `Airstrike` (plus the `Human.Inventory.*` and `Object.SetInfiniteAmmo` cfunc bodies).

## Scope

`mercs2_combat` owns the per-frame combat pipeline as ECS components plus systems over a `hecs::World`. From the trigger pull to the resulting FX record, it covers: fire-rate/magazine/reload gating and hitscan-vs-projectile dispatch (firing); the lock-on FSM plus guided-missile launch and flight (homing); projectile integration and detonation (projectile); the two-tier hull/node damage applier and the deferred, distance-staggered explosion (damage); the `wpn_*` weapon-def blob parse and the recovered stat schemas (stats); the character loadout (inventory); and the engine-side bodies for the `Weapon` / `Airstrike` / inventory Lua cfuncs.

It is a **leaf** crate: hit tests go through `mercs2_core::PhysicsQuery`, events go on the `mercs2_core` event bus, and it depends only on [mercs2_core](mercs2_core) + [mercs2_formats](mercs2_formats) (plus `glam` / `hecs` at the versions `mercs2_core` uses).

## Provenance

Derived from `docs/reverse_engineer/weapons_combat_code_map.md`. Ports read first-hand from the exe:

| Reimpl | Exe |
| --- | --- |
| `WeaponSystem::update` / `tick` — gameplay-system tick order | `FUN_0051cff0` |
| `homing::homing_lock_system` — lock FSM (states 1/2/3) | `FUN_0052dce0` |
| `homing::launch_missile` | `FUN_0052d120` |
| `homing::homing_flight_system` — guided-flight integration (cross-product steering + gravity + detonation timer) | `FUN_0052e1f0` |
| `projectile::projectile_system` | Xbox `Update::Gravity` → `Movement` → `Raycast` |

**Damage solver.** The retail per-hit solver (`ApplyDamageToPrimaryHealth` / `ApplyDamageToNodeHealth` / `ApplyExplosionToBodies` / `PhysicsCreateExplosion`) is SecuROM-thunked in the PC exe. `damage` implements the algorithm recovered from the decompiled sibling-engine ("WildStar", The Saboteur Xbox 360 devkit) solver — `health -= amount × damageScale`, the two-tier hull / `NodeHealth` split, the linear `(radius − dist)/radius` falloff measured to the nearest box point, and the deferred, distance-staggered blast apply. The Mercs2 Jul-08 Xenon prototype's profiler scopes name the same pipeline. The numeric constants in `damage::wildstar` are the sibling engine's (`STAGGER_SECS_PER_METER = 1/30`, `LIFETIME_SECS = 1.5`, `FORCE_FLOOR = 200`, `MAX_VICTIMS = 32`) and carry `// CONFIRM-LIVE:` comments in the source; `ExplosionSize::from_radius` band edges likewise. Outputs are the exe's known outputs: `DamageMsg 0xC6507EE1` / `DestroyMsg 0x1ED7AD78`.

**Weapon stats.** `stats::schema` holds the slot→field order, types and defaults for the five gun-stat classes, read from the exe's schema-declarator bodies (`FUN_0065ca70` WeaponProjectileBase, `FUN_0065cc50` WeaponScatter, `FUN_0065dc00` ProjectilePhysics, `FUN_0065d6e0` Explosive, `FUN_0065d930` HomingWeapon); `WeaponStats::apply_component_record(class_hash, words)` decodes a component record to named stats. `stats::parse_weapon_block` unwraps a `wpn_*` block → the weapon-def container (type-hash `0x9f8bca10`) → its UCFX `data` chunk → the `0x787c0871`-tagged (`= pandemic_hash_m2("weapon")`) sub-objects, endian-aware (retail PC `vz.wad` is LE, Xbox/PS3 source BE).

## Modules

| Module | Owns |
| --- | --- |
| `components` | The live ECS instances: `RuntimeWeapon`, `RuntimeProjectile`, `RuntimeHomingWeapon`, `RuntimeExplosion`, `HomingState`, `RuntimeInventory`, `Equipment`, `EquipmentType`, `CarriedBy`, `InventoryFlags`, `PendingDestroy`, `WeaponVisibility`. |
| `stats` | `parse_weapon_block`, `find_weapon_def_container`, `WeaponDefBlob` / `WeaponSubObject`, the `schema` tables, and the stat structs `WeaponStats` (incl. `rocket_launcher()`, `fire_interval()`), `ExplosiveStats`, `HomingStats`, `FireType`. |
| `firing` | Trigger → shot: rate-of-fire, magazine/reload, `iBulletsPerShot`, hitscan vs projectile spawn; defers homing launches. `HITSCAN_MAX_RANGE` (500 m) and `RELOAD_TIME` (2 s) are reimpl constants, not values read from the exe. |
| `homing` | The lock-on FSM, missile launch, and guided-flight integration. |
| `projectile` | Projectile integration (gravity → movement → swept raycast) and the explosion pass. |
| `damage` | `DamageKey` (`Explosion`, `BulletLarge`, `BulletAM`, `RocketLarge`, `ExplosionLarge`, `WheelBurnout`, `BunkerBuster`), `ExplosionSize`, `DamageScale`, `Invulnerable`, `NodeHealth`, `Bounds`, `apply_hit`, `apply_node_hit`, `radius_falloff` / `radius_falloff_box`, `gather_explosion_victims` + `update_explosion` (staggered), `detonate_explosion` (immediate, same total damage). |
| `impact` | The `Impact { position, normal, kind }` / `ImpactKind` (`Bullet`, `Explosion`, `Blood`) output channel for decal + particle consumers. |
| `inventory` | The `Human.Inventory.*` loadout operations on the character's `RuntimeInventory`: `give`, `equip`, `detach`, `draw_primary` / `holster_primary`, `rotate_secondary`, `push_down_secondary`, `drop_weapon`, `apply_loadout`, `set_all_weapons`, `get_all`, `destroy_all_weapons` / `drain_pending_destroy`, `reload_all`, `set_weapons_enabled`, `weapon_visibility_tick`, and the `bLocked` `gate`. |
| `ragdoll` | The death-reaction handoff: `Ragdollable` marker, `Ragdoll { seed_velocity, state }`, `RagdollState`, `trigger_ragdoll`, `blast_impulse`. The multi-body ragdoll sim itself is in [mercs2_physics](mercs2_physics). |
| `events` | The combat event name-hashes: `HOMING_LOCK_START/UPDATE/CLEAR`, `HOMING_LAUNCHED`, `WEAPON_EVENT`, `DAMAGE_MSG`, `DESTROY_MSG` (a test asserts each equals `pandemic_hash_m2(name)`). |
| `lua_surface` | Engine-side bodies for `Weapon.GetClipAmmo/SetClipAmmo/GetReserveAmmo/SetReserveAmmo/IsDesignator/IsPrimary`, `Object.SetInfiniteAmmo`, and `Airstrike.SpawnOrdnance/ConeSpawn/Flyby/SpawnDirectedObject`. |

## Usage

`WeaponSystem` is the driver. Construct it, call `tick` once per fixed step to sequence the passes in the exe's order (**homing lock → firing → guided flight → projectiles → explosions**), then `take_impacts` to drain the frame's resolved-hit FX records. `WeaponSystem::update` is the stateless variant that discards impacts.

```rust
use glam::Vec3;
use hecs::World;
use mercs2_combat::{RuntimeWeapon, WeaponStats, WeaponSystem};
use mercs2_core::{event::EventBus, Health, Transform};

let mut world = World::new();
let mut bus = EventBus::new();
let shooter = world.spawn(());
world.spawn((Transform::from_translation(Vec3::new(5.0, 0.0, 40.0)), Health::new(100.0)));

let mut w = RuntimeWeapon::new(shooter, WeaponStats::rocket_launcher());
w.aim_dir = Vec3::new(5.0, 0.0, 40.0).normalize();
w.trigger_down = true;
world.spawn((w,));

let mut sys = WeaponSystem::default();
for _ in 0..600 {
    sys.tick(&mut world, 1.0 / 60.0, &mut bus, None); // physics: Option<&dyn PhysicsQuery>
    for impact in sys.take_impacts() { /* impact.kind / .position / .normal */ }
}
```

Parsing a `wpn_*` block:

```rust
use mercs2_combat::stats::parse_weapon_block;

// `false` = little-endian (retail PC vz.wad).
if let Some(blob) = parse_weapon_block(block, false) {
    for sub in &blob.sub_objects {
        println!("sub-object @{:#x}: {} words", sub.offset, sub.words.len()); // sub.f32(i) / sub.i32(i)
    }
}
```

## Seams

- **Consumes** `mercs2_core::PhysicsQuery` for hitscan / swept-raycast / explosion line-of-sight, `mercs2_core`'s `EventBus`, and the shared `Transform` / `Health` / `World` types. `Health` is `mercs2_core::Health` — this crate does not define its own.
- **Emits** `DamageMsg` / `DestroyMsg` on the `mercs2_core` event bus, the homing-lock/launch/`WeaponEvent` posts, the `Impact` channel that decal ([mercs2_decal](mercs2_decal)) and particle consumers spawn FX from, and the `Ragdoll` handoff component on a killed `Ragdollable`. [mercs2_destruction](mercs2_destruction) does not read these events: it derives its damage messages from each entity's `Health` against the model's state machine.
- **Host:** re-exported as `mercs2_engine::combat`; the engine's gameplay bundle holds a `WeaponSystem`, ticks it with its static-collision `PhysicsQuery`, and exposes `take_impacts` to the game layer ([mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game)).
- **Lua:** this crate supplies the *bodies*; the *bindings* live in [mercs2_script](mercs2_script) (`bindings/weapon.rs`, `bindings/airstrike.rs`), because a leaf sim crate may not depend on the script host.

### Gotchas

- **The `0x787c0871` sub-objects are scene-graph nodes, not stat components.** In retail `wpn_*` weapon-def chunks those records carry a node header, an owner back-reference to the weapon's asset hash, and `name_hash,child_index` slot pairs; the stat class hashes and stat defaults do not occur in the chunk (`stats.rs` module docs). `parse_weapon_block` exposes them raw. A `WeaponStats` built without a component record holds the declarator-recovered defaults (`iClipSize 30`, `MaxAmmoReserve 60`, `iBulletsPerShot 1`, `RateOfFire 120`, …).
- `apply_hit` takes the **base** amount; the victim's `DamageScale` (default `1.0`) is applied inside. `Invulnerable` victims take nothing. `apply_node_hit` tallies `NodeHealth::hits` when the node dies and posts `DestroyMsg` only if `also_destroys`.
- `inventory::MAX_PER_CLASS = 6` is a deliberate divergence: retail's `GetAllWeapons` fill loop (`0x005BEED0`) has no bound check; this crate caps and drops the overflow.
- The `bLocked` gate (`RuntimeInventory+0x2C & 0x08`) sits on `apply_loadout`, not `set_all_weapons` — so `SetAllWeapons` then `DisableWeapons` works and the reverse order is a no-op, matching retail.
- Passing `physics: None` is legal: hitscans miss, projectiles fly to lifetime, explosions still damage by ECS overlap.
- Explosion `Impact` normals are a fixed world-up (`+Y`) FX convention; degenerate `RayHit` normals fall back to the negated travel direction. A struck entity yields `Blood` only if it is a `mercs2_core::Human`; other damageable bodies yield `Bullet`.

## See also

- [mercs2_core](mercs2_core) — `PhysicsQuery`, `EventBus`, `Health`, shared ECS types
- [mercs2_formats](mercs2_formats) — `wpn_*` blob / UCFX / hash primitives
- [mercs2_destruction](mercs2_destruction) — the `DamageMsg`/`DestroyMsg` consumer
- [mercs2_physics](mercs2_physics), [mercs2_anim](mercs2_anim) — the ragdoll sim and its skeleton seam
- [mercs2_script](mercs2_script) — where the `Weapon` / `Airstrike` Lua bindings live
- [mercs2_decal](mercs2_decal) — an `Impact` channel consumer
- [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game) — the hosts that drive the fixed-step tick
- [Architecture](Architecture)
