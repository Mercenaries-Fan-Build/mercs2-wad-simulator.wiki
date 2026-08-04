# mercs2_decal

The decal subsystem's CPU-side bookkeeping: the `decaltable` loader, the projected-decal instance pool with its lifetime aging, and the two ECS decal-suppression tags.

Library crate. It is a **working, focused reimplementation of the half the engine owns** — the mechanism (spawn/age/free/evict, table lookup, suppression) is fully implemented and tested; there are no `todo!()`/`unimplemented!()` stubs. What is *not* here is deliberate: the GPU draw and the retail tuning numbers are left as a seam and as loadable data (see [Seams](#seams) and [Current state](#current-state)).

## Scope

`mercs2_decal` owns the three parts of the decal system that are engine-side, not shader-side (code map `docs/reverse_engineer/decal_code_map.md`):

- **The `decaltable`** — the resident decal-material definition table (ASET singleton, type hash `0x3B0AABF8`). A keyed store of `DecalDef` rows (texture handle, `decalNormal`/`decalParam` map handles, projection size, lifetime, super flag), addressed by `pandemic_hash_m2` of the material name.
- **The instance pool** — the `CreateDecals` → `DecalsUpdate`/`DecalUnlock` runtime: a bounded slot array that spawns at surface hit points, ages per frame, frees on lifetime expiry, and evicts the oldest when full.
- **The ECS suppression tags** — `DisableDecals` / `Disable3DDecals`, whose presence on an entity drops decal spawns against it.

The projection shader and the actual draw are explicitly out of scope — this crate hands the render layer a list of live instances and their projection inputs.

## Current state

Implemented and covered by unit tests across ~830 LOC (four modules). No stubs.

- **`table`** — `DecalTable` (insert/get/get_type/iter, same-key replace on re-load), `DecalDef`, and `DecalType` (`BulletHole`, `Blood`, `Scorch`, `TireTrack`, `DamageShadow`), each hashing its canonical name to the row key. Recovered ASET constants are exported: `DECALTABLE_TYPE_HASH`, `DECALTABLE_RESIDENT_ALLOC` (`0x400`), `DECALTABLE_RESIDENT_FLAG` (`0x4000`), plus the `decalNormal`/`decalParam` bind-slot names and their `.data` addresses.
- **`pool`** — `DecalPool` / `DecalInstance`: prefer-free-slot spawn, grow-to-cap, evict-oldest (by monotonic seq) when full, per-frame aging, free on expiry, and a linear fade `alpha()`.
- **`components`** — `DisableDecals` (`0xff4533e5`) / `Disable3DDecals` (`0x69a0e0e4`) tags + `suppresses_all_decals` / `suppresses_3d_decals` queries.
- **crate root** — `DecalWorld`, the `table` + `pool` pair the host ticks: `spawn` / `spawn_by_key` / `spawn_on_entity` / `update` / `iter_live`.

### Deliberately loadable-data / not invented

The reverse-engineering boundary (code map §0) is honoured, not papered over:

- **Table numbers are placeholders.** The retail block is read via computed offsets inside stripped functions, so per-type texture handle / size / lifetime are `confirm-live` data. `DecalTable::stock()` seeds the recovered *categories* with `DecalDef::placeholder` params (size `1.0`, lifetime `30 s`) only so the mechanism is exercisable — **these are not retail values**.
- **`DEFAULT_POOL_CAP` (256) is a reimpl default, not recovered.** The `0x400` alloc sizes the *table* object, not the pool. Pass the real cap to `DecalPool::new` / `DecalWorld::with` when known.
- **The fade curve is a reimpl choice** — `DecalsUpdate` is stripped, so `alpha()` fades linearly over the trailing `FADE_FRACTION` (0.25) of an instance's lifetime.
- `lifetime <= 0` means **permanent**: never ages out; only evict-oldest recycles it.

## Seams

Depends only on [mercs2_core](mercs2_core) (`World`, `Entity`, `glam::Vec3`, ECS) and [mercs2_formats](mercs2_formats) (`pandemic_hash_m2` for row keys). It does **not** depend on the renderer.

- **Consumes** the ECS `World` for `spawn_on_entity`, honouring per-entity suppression tags.
- **Exposes to the render layer** ([mercs2_engine](mercs2_engine)): `iter_live()` yields `DecalInstance`s carrying the projection *inputs* (position, surface normal, tangent, size, super flag, fade `alpha()`) that the draw pass projects. The shader (`PgDecalVP`/`PgDecal2FP`, the `_pl`/`_sl`/`_pl_sl`/`_li` light permutations, the `DAT_00dfc345`-gated selection) is render-side and vtable-driven — not in this crate.
- **Host integration** ([mercs2_game](mercs2_game)): hold a `DecalWorld`, call `spawn*` on hits, `update(dt)` once per fixed step. World-global state, same shape as the AI crate's `AiWorld`.

```rust
use mercs2_decal::{DecalWorld, DecalType};
use mercs2_core::glam::Vec3;

let mut decals = DecalWorld::new();                 // stock table + default cap
decals.spawn(DecalType::BulletHole, hit, normal, tangent);
let _freed = decals.update(1.0 / 60.0);             // DecalsUpdate/DecalUnlock
for inst in decals.iter_live() {                    // render seam
    let (_p, _n, _t, _a) = (inst.position, inst.normal, inst.tangent, inst.alpha());
}
```

A loader that has the retail numbers builds its own table and cap:

```rust
let decals = DecalWorld::with(table, 512);          // cap from tuning, not DEFAULT_POOL_CAP
```

## See also

- [mercs2_core](mercs2_core) — ECS `World`/`Entity` and math this crate builds on
- [mercs2_engine](mercs2_engine) — the render layer that consumes the live-instance seam
- [mercs2_game](mercs2_game) — the host that holds and ticks a `DecalWorld`
- [mercs2_destruction](mercs2_destruction) — scorch/damage that drives decal spawns
- [mercs2_formats](mercs2_formats) — `pandemic_hash_m2` material-name hashing
- [Architecture](Architecture) — how the engine-side crates fit together
