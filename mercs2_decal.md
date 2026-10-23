# mercs2_decal

The decal subsystem's CPU-side bookkeeping: the `decaltable` loader, the projected-decal instance pool with its lifetime aging, and the two ECS decal-suppression tags.

**Kind:** library (no binaries, no GPU code).

## Scope

`mercs2_decal` owns the three parts of the decal system that are engine-side, not shader-side (code map `docs/reverse_engineer/decal_code_map.md`):

- **The `decaltable`** — the resident decal-material definition table (ASET singleton, type hash `0x3B0AABF8`). A keyed store of `DecalDef` rows (texture handle, `decalNormal`/`decalParam` map handles, projection size, lifetime, `EnableSuperDecal` flag), addressed by `pandemic_hash_m2` of the material name.
- **The instance pool** — the `CreateDecals` → `DecalsUpdate`/`DecalUnlock` runtime: a bounded slot array that spawns at surface hit points, ages per frame, frees on lifetime expiry, and evicts the oldest when full.
- **The ECS suppression tags** — `DisableDecals` / `Disable3DDecals`, whose presence on an entity drops decal spawns against it.

The projection shader (`PgDecalVP`/`PgDecal2FP`, the `_pl`/`_sl`/`_pl_sl`/`_li` light permutations, the `DAT_00dfc345`-gated selection) and the draw are render-side; this crate hands the render layer a list of live instances and their projection inputs.

## Modules

| Module | Owns |
| --- | --- |
| `table` | `DecalTable` (`new` / `stock` / `insert` / `get` / `get_type` / `iter` / `load_resident_block`; same-key `insert` replaces), `DecalDef` (`placeholder`, `for_category`), `DecalType` (`BulletHole`, `Blood`, `Scorch`, `TireTrack`, `DamageShadow` — each hashes its canonical lowercase name to the row key), `DecalRowLayout` (`candidate`), and the recovered constants `DECALTABLE_TYPE_HASH`, `DECALTABLE_RESIDENT_ALLOC` (`0x400`), `DECALTABLE_RESIDENT_FLAG` (`0x4000`), `DECALTABLE_DATA_ADDR` (`0x9288b8`), `DECAL_NORMAL_PARAM` / `DECAL_PARAM_PARAM` with their `.data` addresses. |
| `pool` | `DecalPool` / `DecalInstance`: prefer-free-slot spawn, grow-to-cap, evict-oldest (by monotonic spawn sequence) when full, per-frame aging, free on expiry, linear fade `alpha()`; `DEFAULT_POOL_CAP` (256), `FADE_FRACTION` (0.25). |
| `components` | `DisableDecals` (`0xff4533e5`) / `Disable3DDecals` (`0x69a0e0e4`) tags + `suppresses_all_decals` / `suppresses_3d_decals` queries. |

The crate root adds `DecalWorld`, the `table` + `pool` pair the host ticks: `new` / `with(table, cap)` / `spawn` / `spawn_by_key` / `spawn_on_entity` / `update` / `iter_live`.

Provenance: the ASET registrar `FUN_004bef00` registers the table; its `GetTypeHash` vfn `FUN_004cb1b0` returns `0x3b0aabf8`, and its resolver `FUN_004cb1f0` allocates a `0x400`-byte resident block and stamps `|0x4000`. `DisableDecals` registers via `FUN_00643bd0` / deserializer `FUN_0063d060`; `Disable3DDecals` via `FUN_00643c80` / `FUN_0063d0d0` (both stride 4).

## Usage

```rust
use mercs2_decal::{DecalWorld, DecalType};
use mercs2_core::glam::Vec3;

let mut decals = DecalWorld::new();                 // stock table + DEFAULT_POOL_CAP
decals.spawn(DecalType::BulletHole, hit, normal, tangent); // Option<slot>; None if the type has no row
let _freed = decals.update(1.0 / 60.0);             // DecalsUpdate/DecalUnlock
for inst in decals.iter_live() {                    // render seam
    let (_p, _n, _t, _size, _sup, _a) =
        (inst.position, inst.normal, inst.tangent, inst.size, inst.super_decal, inst.alpha());
}
```

Spawning against a specific surface entity honours the suppression tags:

```rust
let surface = world.spawn((Disable3DDecals::default(),));
assert!(decals.spawn_on_entity(&world, surface, DecalType::Blood, Vec3::ZERO, Vec3::Y, Vec3::X).is_none());
```

A loader with its own numbers builds its own table and cap — either row by row, or by decoding a captured `0x400` resident block with a row layout:

```rust
use mercs2_decal::{DecalDef, DecalRowLayout, DecalTable, DecalType, DecalWorld};

let mut table = DecalTable::new();
table.insert(DecalDef { size: 0.15, lifetime: 45.0, ..DecalDef::placeholder(DecalType::BulletHole.hash()) });
let rows_read = table.load_resident_block(&block, DecalRowLayout::candidate());
let decals = DecalWorld::with(table, 512);
```

## Seams

Depends only on [mercs2_core](mercs2_core) (`World`, `Entity`, `glam::Vec3`, ECS) and [mercs2_formats](mercs2_formats) (`pandemic_hash_m2` for row keys). It does not depend on the renderer.

- **Host:** re-exported as `mercs2_engine::decal`. The engine runtime holds a `DecalWorld`; each fixed step it turns the combat system's `Impact` records (and hero hits pushed through `push_impact`) into `spawn` calls — the impact kind picks the `DecalType` — and calls `update(dt)`.
- **Render:** [mercs2_game](mercs2_game) builds a draw list from `iter_live()` each frame and hands it to the engine scene's `set_decals`, which feeds the projected-decal render node ([mercs2_engine](mercs2_engine)).

### Gotchas

- **Stock numbers are reimpl look-tuning, not retail values.** The retail block is read through computed offsets inside stripped functions. `DecalTable::stock()` seeds the five categories with `DecalDef::for_category` (bullet hole 0.20 m / 45 s, blood 0.45 m / 25 s, scorch 0.80 m / 60 s, tire track 0.35 m / 20 s, damage shadow 1.20 m / permanent / super). `DecalDef::placeholder` is size `1.0`, lifetime `30 s`.
- **`DecalRowLayout::candidate()` is a decode hypothesis** (`0x40`-byte rows, `[texture:u32 @0][size:f32 @4][lifetime:f32 @8][super:u32 @0xc]`, 5 rows), not a recovered layout; `load_resident_block` takes the layout as a parameter, reads little-endian, fills rows in `DecalType::all()` order, stops at the first row that would overrun the block, and returns the count read.
- **`DEFAULT_POOL_CAP` (256) is a reimpl default.** The `0x400` alloc sizes the *table* object, not the pool. `DecalPool::new` clamps the cap to at least 1.
- **The fade curve is a reimpl choice** — `alpha()` is `1.0` until the trailing `FADE_FRACTION` (0.25) of the lifetime, then linear to 0.
- `lifetime <= 0` means **permanent**: never ages out, never fades; only evict-oldest recycles it.
- The engine's impact → decal path calls `spawn`, not `spawn_on_entity`, so the suppression tags apply only to callers that use `spawn_on_entity`.
- `DisableDecals`'s hash `0xff4533e5` also appears as a config token (`FUN_00826820(0xff4533e5, 0)` → `DAT_01175c37`); the crate does not model that.

## See also

- [mercs2_core](mercs2_core) — ECS `World`/`Entity` and math this crate builds on
- [mercs2_combat](mercs2_combat) — the `Impact` producer
- [mercs2_engine](mercs2_engine) — the runtime that spawns/ages decals and the projected-decal render node
- [mercs2_game](mercs2_game) — feeds the live instances to the scene each frame
- [mercs2_destruction](mercs2_destruction) — scorch/damage
- [mercs2_formats](mercs2_formats) — `pandemic_hash_m2` material-name hashing
- [Architecture](Architecture)
