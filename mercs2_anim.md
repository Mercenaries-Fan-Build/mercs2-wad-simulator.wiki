# mercs2_anim

The human animation runtime for the Mercenaries 2 reimplementation — data-driven clip selection, per-entity playback with crossfade, and two-bone foot-placement IK.

Library crate. This is a working reimplementation, not a scaffold: ~1500 LOC across four modules, no `todo!()`/`unimplemented!()`, gated by a live end-to-end test against retail `vz.wad`. The one caveat is scope — two subsystems the package description advertises (ragdoll, FaceFX) are backlog, not code.

## Scope

`mercs2_anim` owns the *runtime* half of human animation. It sits on top of the already-solved wavelet/Havok clip **decode** in [mercs2_formats](mercs2_formats)`::anim` and turns decoded clips into a running system: resolve a gameplay state to a clip, play it per-entity with crossfade, sample and blend the pose, and write each entity's `SkinPalette`. It also carries the analytic foot-placement IK. It deliberately does not touch the renderer or the loader — assets arrive through a trait, ground through a physics-query trait.

## Current state

Implemented and exercised:

* **Selection** (`select`) — `ClipPicker` composes the engine's own `ActionTable` / `AnimationLookup` / `ASTO` tables (parsed by [mercs2_formats](mercs2_formats)`::anim_select`) into the forward resolver `(character, StateKey) → clip hash`. `StateKey` is the ActionTable's key columns (Stance / Action / AimState / Tandem / Seat / Target / ActionDirection) with a wildcard sentinel; resolution picks the most-specific matching row. No hardcoded `CLIP_IDLE/WALK/RUN` — every clip comes out of WAD data.
* **Runtime** (`controller`) — `HumanAnimationSet` + `AnimController` ECS components and the fixed-tick `animation_system`, which resolves state → clip, crossfades on clip changes, advances playback (looping wrap / one-shot clamp, bounded by the lookup row's Min/MaxTimeScale), blends the pose, and writes `mercs2_core::SkinPalette`.
* **Pose math** (`pose`) — `hkQsTransform` sample/compose/blend (`bind_qs`, `model_poses`, `skin_palette`, `havok_palette*`, `qs_blend`, `clip_root_speed`, `flatten`), ported verbatim from `mercs2_engine::pose` so the crate never depends on the renderer. Includes the foot-lock variant that strips baked root locomotion.
* **IK** (`ik`) — `solve_two_bone` (law-of-cosines) plus `FootPlacementIk` / `LegChain` / `IkResult`, planting the ankle onto ground obtained via `mercs2_core::PhysicsQuery`.

Not implemented (tracked in `DEFERRED.md`, and honestly the crate's main gaps):

* **Ragdoll** — needs rigid bodies from [mercs2_physics](mercs2_physics); **FaceFX** — needs its curve format decoded. Neither exists here despite the `Cargo.toml` description listing them.
* Per-transition crossfade durations (`AnimationTransition 0xAB8FE34B`) — the controller uses a fixed `ANIM_BLEND_SEC = 0.2 s` instead.
* Walk↔run parametric blend space — selection returns one discrete clip per state. `pose::clip_root_speed` is the helper a future driver will use.
* Foot-IK surface-normal orientation and the pelvis-drop pass — `FootPlacementIk` plants ankle *position* only.

The selection chain and the merc idle values are validated: the end-to-end test parses retail `vz.wad`, resolves the three mercs' idles, and asserts the live x32dbg-captured Chris idle `0xED37BC56` is reachable. It **skips** (stays green) when the WAD is absent, so CI without retail data passes.

```
MERCS2_GAME_DIR=<install> cargo test -p mercs2_anim   # or VZ_WAD=/path/to/vz.wad
```

## Seams

Deliberately narrow — the only dependencies are [mercs2_core](mercs2_core) and [mercs2_formats](mercs2_formats), no renderer, no loader, no leaf→leaf edge to the physics crate.

* **Consumes** decoded clips + the parsed selection tables from [mercs2_formats](mercs2_formats) (`anim`, `anim_select`, `sges`, `ffcs`). Re-exports `AnimClip`, `QsTransform`, `AnimSelector` so downstream reaches them through this crate.
* **Consumes** from [mercs2_core](mercs2_core): the `World`/ECS, `ModelRef`, `SkinPalette`, and the `PhysicsQuery` trait (the ground-raycast seam that decouples IK from the physics system).
* **Exposes** the `AnimAssets` trait (rig / clip duration / sampled pose) as the asset seam — callers supply their own impl, so the crate drives entities without knowing where assets live.
* **Driven by** the host: `animation_system(&mut world, Some(&picker), &assets, dt)` is called each fixed tick from the engine's schedule (see [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game)).

### Gotchas

* `resolve_indexed` takes `&self` and only sees characters pre-computed in the constructor; `resolve` takes `&mut self` and lazily builds a character's index. `animation_system` takes `&ClipPicker` — **pre-seed every character you intend to animate**, or entities whose character was not pre-computed simply keep their current clip.
* `foot_lock` (default `true`) strips the root bone's animated translation back to bind-local, so striding clips play in place and the entity `Transform` carries the ground motion. Set `false` for authored root motion.
* Only `Stance=Upright (0x12C07B18)` and `Action=Fidget (0x0C0A7FA6)` are named constants; the rest of the state vocabulary is raw hashes. Resolution matches by hash, so this is a readability gap, not a correctness one.
* All matrices are row-major / row-vector (`world = local · world_parent`), matching `mercs2_formats::skeleton`.

## See also

* [mercs2_formats](mercs2_formats) — the wavelet/Havok clip decode and the ActionTable/AnimationLookup/ASTO parse this crate is built on
* [mercs2_core](mercs2_core) — ECS `World`, `SkinPalette`, and the `PhysicsQuery` seam
* [mercs2_engine](mercs2_engine) / [mercs2_game](mercs2_game) — the hosts that call `animation_system` each tick
* [mercs2_physics](mercs2_physics) — supplies the ground query (and, eventually, ragdoll rigid bodies)
* [anim_patch](anim_patch) — animation-adjacent tooling
* [Architecture](Architecture) — where the systems crates sit in the reimplementation
