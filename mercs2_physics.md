# mercs2_physics

The Mercenaries 2 reimplementation's collision world, character controller, authored-collision decoder, multi-body ragdoll and minimal rigid-body dynamics — the stand-in for the retail Havok world.

**Kind:** library (no binaries). A leaf simulation crate depending only on [mercs2_core](mercs2_core) and [mercs2_formats](mercs2_formats).

## Scope

`mercs2_physics` owns the collision/physics backend: it answers the [mercs2_core](mercs2_core) `PhysicsQuery` seam (`raycast` / `closest_point` / `move_character`) against live geometry, keeps a persistent spatial broadphase that streaming feeds per unit, turns each asset's authored Havok `PHY2` shapes into collision triangles, runs the on-foot locomotion state machine, simulates the death ragdoll, and steps minimal prop/debris dynamics. It has no Lua surface of its own; it backs the seam the vehicle / combat / anim systems call. Provenance for every item is recorded in `docs/reverse_engineer/physics_code_map.md`.

## The API

| Item | What it is |
| --- | --- |
| `StaticCollision` (root) | the `PhysicsQuery` impl over a static world-space triangle set plus an optional `Heightmap` |
| `Heightmap` / `GroundHit` (root) | bilinear regular-grid terrain (the `hkpSampledHeightFieldShape` stand-in) and the walkable-ground probe result |
| `CharacterController` / `CharacterState` / `CharacterInput` (root) | the `OnGround` / `Jumping` / `InAir` locomotion state machine; `DEFAULT_GRAVITY` (`-9.81`), `DEFAULT_MAX_SLOPE_COS` (`cos 50°`) |
| `RigidBody` (root) | sphere-body prop/debris dynamics, stepped by `StaticCollision::step_rigid_body` |
| `broadphase` | the direct-triangle API over a raw `&[[Vec3; 3]]` (`ray_tri`, `raycast`, `move_character`, `ground_below`) and the persistent `IncrementalGrid` |
| `phy2` | authored `PHY2` shapes → model-local collision triangles (`authored_collision`, `AuthoredCollision`, `hull_tris`, `box_tris`, `mesh_tris`) |
| `ragdoll` | the constrained multi-body ragdoll (`RagdollDef`, `RagdollBodyDef`, `Ragdoll`, `RagdollBody`, `BodySeed`) |

### `StaticCollision` — the `PhysicsQuery` impl

The three seam methods are exact math derived from the recovered Havok call sites:

| Reimpl item | Retail oracle |
| --- | --- |
| `raycast` — Möller–Trumbore, nearest hit, ray-oriented normal, double-sided | `hkpWorldRayCaster` / Pangea `CastRay` |
| `closest_point` — point/triangle (Ericson §5.1.5), signed distance | `LthkpWorld::getClosestPoints` `FUN_008db880` |
| `move_character` — swept capsule collide-and-slide by conservative advancement (tunnel-free at any speed) + ground snap within the step height | `hkpCharacterProxy` sweep / `HumanPhysics::Activate FUN_004255c0` |

Plus `linear_cast` / `move_swept`, `ground_hit` (slope-limited walkable-ground probe) and `step_rigid_body` (semi-implicit Euler + impulse resolve for a spherical `RigidBody`).

Construct with `new(tris)`, `from_heightmap(hm)` or `with_heightmap(tris, hm)`. The triangle set lives in an `IncrementalGrid`, so it can be edited in place:

- `insert_unit(key, &tris)` — add (or replace) one streamed unit's world-space triangles, the reimpl of `hkpWorld::addEntity` on a WAKE; `O(that unit's tris)`.
- `remove_unit(key)` — drop one unit's triangles, the reimpl of `hkpWorld::removeEntity` on a HIBERNATE; a no-op for an absent key.
- `set_tris(tris)` — replace everything in one shot (loads `tris` under a reserved batch key); `clear()` empties the grid but keeps the heightmap; `set_heightmap` attaches or replaces terrain; `tris()` hands the resident set to the slice-based `broadphase` functions.

### Broadphase

Both collision paths are accelerated by a uniform XZ spatial grid (nominal 12 m cells) — the stand-in for retail's `hkpMoppBvTreeShape` BV-tree. A query visits only the cells its probe, ray (grid DDA) or swept capsule covers; triangles spanning more than 64 cells go in an always-tested oversized bucket. The exact per-triangle math still runs on the survivors, so results are identical to a linear scan (the `incremental_matches_bruteforce_after_random_ops` test asserts this for `IncrementalGrid` after random insert/remove sequences).

- `IncrementalGrid` — the persistent, mutable spatial hash `StaticCollision` owns: per-unit insert/remove with a dense swap-remove triangle buffer.
- The free `broadphase` functions take a raw slice and build a grid on first use, caching it per thread (four slots keyed by slice pointer, length and a content fingerprint); a changed slice rebuilds.

### `phy2` — authored collision

Collision comes from each asset's authored Havok shapes, decoded by `mercs2_formats::havok`. `authored_collision(&shapes)` triangulates a body into model-local tris:

- **Convex hulls** (`hkpConvexVerticesShape`) — each plane is a face; the vertices at the per-plane maximum signed distance are ordered around the normal and fan-triangulated. Selecting the maximum (rather than distance `0`) recovers faces from hulls whose planes carry Havok's 0.05 m convex-radius shell.
- **Boxes** — 12 triangles from the half-extents.
- **`WpMeshShape16` meshes** — routed by scale: a mesh spanning more than `TERRAIN_MESH_SPAN_M` (300 m) in X or Z, or with more than `TERRAIN_MESH_TRIS` (2000) triangles, is terrain-scale and is counted (`n_terrain_mesh`) but not emitted — the terrain heightfield covers it. A building-scale mesh is emitted.
- **MOPP** — the BV-tree wrapper around a `WpMeshShape16`, not separate geometry; it marks the body incomplete only when no mesh in the body decoded.
- **Spheres / capsules** — ragdoll and character colliders with no model-space transform; counted, never emitted.

`AuthoredCollision::is_complete()` is true when no undecoded static mesh remains and the body either produced triangles or accounted for its geometry with a terrain-scale mesh. The engine's streaming loader gives a unit collision only from a complete authored collider; an incomplete one gets no collision, never render-mesh triangles.

### `CharacterController`

The recovered `OnGround`/`Jumping`/`InAir` locomotion states of `hkpCharacterContext FUN_0094d2e0`, with gravity, jump impulse, air control, `max_slope_cos` and `step_height`. It talks to the world **only** through `&dyn PhysicsQuery`. Defaults set by `new`: `step_height 0.4`, `move_speed 5.0`, `jump_speed 6.0`, `air_control 0.35`; every field is public and overridable. The retail machine's Climbing / Ladder-Flying game states (ids 5 and 6) are driven by ladder-volume game data and are not part of this controller.

### `ragdoll`

A substepped **XPBD** articulated-body solver (`Ragdoll::substeps`, 10 by default): one capsule rigid body per ragdoll bone (full orientation + inertia), ball-and-socket joints, and per-joint swing-cone + twist limits — the parameterization of Havok's `hkpRagdollConstraintData`. It collides against the world through `PhysicsQuery`.

- `RagdollDef::human()` — the 11 bodies (`Bone_Hips` root → Chest → Head / biceps → forearms; Hips → thighs → shins). Capsule radii and half-lengths are byte-exact from the 11 `hkpCapsuleShape` colliders in `vz.wad` block 3185. Retail `vz.wad` serializes no ragdoll rigid bodies or constraints, so per-body mass and joint limits are anthropometric / anatomical defaults marked `// CONFIRM-LIVE:`.
- `Ragdoll::spawn(def, seeds)` / `spawn_with(def, |bone_hash| …)` snap each body onto the current posed bone (`BodySeed`), then `step(&phys, dt)` advances it; `settled()` reports rest and `bone_transforms()` returns `(bone_hash, position, rotation)` for the animation read-back.

## Usage

```rust
use mercs2_core::glam::Vec3;
use mercs2_core::physics_query::PhysicsQuery;
use mercs2_physics::{CharacterController, CharacterInput, RigidBody, StaticCollision, DEFAULT_GRAVITY};

// A floor quad, wound +Y so it is walkable.
let tris = vec![
    [Vec3::new(-10.0, 0.0, -10.0), Vec3::new(-10.0, 0.0, 10.0), Vec3::new(10.0, 0.0, -10.0)],
    [Vec3::new(10.0, 0.0, -10.0), Vec3::new(-10.0, 0.0, 10.0), Vec3::new(10.0, 0.0, 10.0)],
];
let mut phys = StaticCollision::new(tris);
let hit = phys.raycast(Vec3::new(0.0, 5.0, 0.0), -Vec3::Y, 100.0).unwrap();

let mut cc = CharacterController::new(Vec3::ZERO, 0.3, 1.8);
cc.step(&phys, CharacterInput { move_dir: Vec3::X, jump: false }, 1.0 / 60.0);

let mut body = RigidBody::new(Vec3::new(0.0, 5.0, 0.0), 0.5);
phys.step_rigid_body(&mut body, 1.0 / 60.0, Vec3::Y * DEFAULT_GRAVITY);

// Streaming: one unit wakes, later hibernates.
phys.insert_unit(42, &[/* that unit's world-space tris */]);
phys.remove_unit(42);
```

The direct-triangle API (what the engine's on-foot player and camera boom use):

```rust
use mercs2_core::glam::Vec3;
use mercs2_physics::broadphase;

let tris: Vec<[Vec3; 3]> = vec![/* world-space collision triangles */];
let feet = broadphase::move_character(&tris, Vec3::ZERO, Vec3::X * 0.1, 0.4, 1.8, 0.5, true);
let ground = broadphase::ground_below(&tris, feet, 0.4, 4.0);   // landing probe
let boom = broadphase::raycast(&tris, feet, Vec3::Z, 5.0);      // camera boom
```

## Seams

- **Implements** `mercs2_core::physics_query::PhysicsQuery` (`RayHit` / `ClosestPoint` / `move_character`) — the shared query layer the vehicle / combat / anim systems consume. Uses `mercs2_core::glam` types.
- **Consumes** [mercs2_formats](mercs2_formats) — `mercs2_formats::havok::Shape` / `ConvexHull` / `MeshShape` are the decoded `PHY2` shapes `phy2` triangulates.
- **Consumed by** [mercs2_engine](mercs2_engine), which re-exports the whole crate as `mercs2_engine::physics`. Its gameplay systems own one `StaticCollision`; the streaming loader runs `phy2::authored_collision` over each model's `PHY2` sub-chunk and emits per-unit `CollisionOp::Insert` / `CollisionOp::Remove` deltas, which [mercs2_game](mercs2_game) replays into that collider with `insert_unit` / `remove_unit`. Its on-foot `LocomotionQuery` and camera boom use the `broadphase` free functions, and it spawns `Ragdoll`s from `RagdollDef::human()` for killed characters.
- **Ragdoll handoff without a crate edge:** [mercs2_combat](mercs2_combat) flags a victim for ragdoll and [mercs2_anim](mercs2_anim) applies `bone_transforms` back onto the skeleton; neither depends on this crate — the engine moves the data between them.

### Gotchas

- **The two culls tune differently.** Inside `StaticCollision`, every query (raycast, closest point, depenetration, ground probe, rigid-body resolve) still culls each grid candidate by distance to the triangle's *first vertex* — tuned for the game's small world triangles, so a huge quad can be missed by the ground probe. The `broadphase` functions cull by triangle **bbox** and are large-triangle-safe; the vertex-distance cull was the "fell through the floor after moving" bug when a player stood in the middle of a big floor triangle.
- **Static geometry only.** `RayHit::entity` / `ClosestPoint::entity` are always `None`; dynamic `hkpRigidBody` props are not in the query world.
- **`closest_point`'s sign** (from the nearest triangle's wound normal) is meaningful only for consistently-wound closed shells — an open triangle set has no well-defined inside.
- **Walls vs floors.** A triangle is a *wall* when `|n.y| < 0.5`; walls block and slide, floors are owned exclusively by the downward ground probe (which owns Y).
- `RigidBody` is a sphere — no rotation/inertia tensor, no body↔body contacts (only body↔static collision).
- **`CONFIRM-LIVE` defaults.** Gravity, slope cosine, jump/move speeds, air control, rigid-body restitution/friction/mass and ragdoll mass/joint limits are faithful defaults, not the exe's values: the per-frame integrator (`hkpWorld::step`) and cinfo setup are VMX128/SSE and do not statically decode. They are pinned by reading `hkpWorldCinfo` / the proxy cinfo / `hkpRigidBody` material fields live.
- **Retail-gated test.** The `retail` cargo feature builds a test that decodes a real convex-radius building hull from the `vz.wad` named by the repo-root `.mercs2-local.toml`; it fails (does not skip) when that WAD is absent.

## See also

- [mercs2_core](mercs2_core) — the `PhysicsQuery` / `LocomotionQuery` seams, `RayHit`/`ClosestPoint`, `glam` types
- [mercs2_engine](mercs2_engine) — re-exports this as `mercs2_engine::physics`; streaming, player, camera and ragdoll drive it
- [mercs2_combat](mercs2_combat), [mercs2_vehicle](mercs2_vehicle), [mercs2_anim](mercs2_anim) — seam consumers
- [mercs2_formats](mercs2_formats) — the `PHY2` / Havok shape decoder
- [havok_extract](havok_extract) — pulls the Havok collision geometry these queries run over
- [Architecture](Architecture)
