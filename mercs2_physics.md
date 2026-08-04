# mercs2_physics

The Mercenaries 2 reimplementation's character controller, collision queries and minimal rigid-body dynamics — a cheap-but-real stand-in for the retail Havok world.

Library crate (a leaf simulation crate). Unlike many engine crates it is **not** an early scaffold — it is a real, tested implementation (~1.8k LOC across two modules, 20 tests, no `todo!()`/`unimplemented!()`), whose collision queries are exact math derived from the recovered Havok call sites.

## Scope

`mercs2_physics` owns the collision/physics backend: it answers the [mercs2_core](mercs2_core) `PhysicsQuery` seam (`raycast` / `closest_point` / `move_character`) against live geometry, runs the on-foot locomotion state machine, and steps minimal prop/debris dynamics. It is the **first concrete `PhysicsQuery` impl** — it lets the vehicle / combat / anim systems query real geometry before the full Havok world exists. It has no Lua surface of its own; it backs the seam those systems call. Provenance for every item is recorded in `docs/reverse_engineer/physics_code_map.md`.

## Current state

Two layers, both implemented and exercised by tests:

- **`StaticSoupPhysics`** — the `PhysicsQuery` impl over a static world-space triangle soup (buildings, roads, terrain mesh) plus an optional bilinear `Heightmap`. The three seam methods are **exact math**, read first-hand from the exe:

  | Reimpl item | Retail oracle |
  | --- | --- |
  | `raycast` — Möller–Trumbore, nearest hit, ray-oriented normal | `hkpWorldRayCaster` / Pangea `CastRay` |
  | `closest_point` — point/triangle (Ericson §5.1.5), signed distance | `LthkpWorld::getClosestPoints` `FUN_008db880` |
  | `move_character` — swept capsule collide-and-slide, conservative advancement (tunnel-free at any speed) + ground snap | `hkpCharacterProxy` sweep / `HumanPhysics::Activate FUN_004255c0` |

  Plus `linear_cast` / `move_swept`, `ground_hit` (slope-limited walkable-ground probe), and `step_rigid_body` (semi-implicit Euler + impulse resolve for a spherical `RigidBody`).
- **`CharacterController`** — the recovered `OnGround`/`Jumping`/`InAir` locomotion state machine (`hkpCharacterContext FUN_0094d2e0`) with gravity, jump impulse, air control, `max_slope_cos` and `step_height`. It talks to the world **only** through `&dyn PhysicsQuery`, so it runs against `StaticSoupPhysics` today and the full Havok world later.
- **`soup`** — a lighter direct-triangle API: free functions over a raw `&[[Vec3; 3]]` with no owning world object (`ray_tri`, `raycast`, `move_character`, `ground_below`), folded from `mercs2_game::collision`. Used by the engine's on-foot player controller and camera boom.

Faithful defaults tagged `// CONFIRM-LIVE:` (gravity, slope cosine, jump/move speeds, air control, rigid-body restitution/friction/mass) are **not** the exe's exact numbers — the per-frame integrator (`hkpWorld::step`) and cinfo setup are VMX128/SSE and do not statically decode in either build; they are to be pinned by reading `hkpWorldCinfo` / the proxy cinfo / `hkpRigidBody` material fields live. Deferred: the Climbing / Ladder-Flying game states (ids 5 & 6, ladder-volume driven), a MOPP BV-tree broadphase, full rigid-body dynamics (rotation/inertia, body↔body contacts), and dynamic-body entity attribution. See `DEFERRED.md`.

## Seams

- **Implements** `mercs2_core::physics_query::PhysicsQuery` (`RayHit` / `ClosestPoint` / `move_character`) — the shared query layer the vehicle / combat / anim systems consume. Uses `mercs2_core::glam` types.
- **Consumed by** [mercs2_engine](mercs2_engine), which re-exports the whole crate as `mercs2_engine::physics`; its `player` controller and `camera` boom drive the `soup` API directly.
- **Downstream of the seam:** [mercs2_combat](mercs2_combat) (hitscan / swept-ray / explosion tests), [mercs2_vehicle](mercs2_vehicle) and [mercs2_anim](mercs2_anim) all query through `&dyn PhysicsQuery` — never against this crate directly.

Build a world, hand it to a controller, step:

```rust
use mercs2_core::glam::Vec3;
use mercs2_core::physics_query::PhysicsQuery;
use mercs2_physics::{CharacterController, CharacterInput, StaticSoupPhysics};

let phys = StaticSoupPhysics::new(tris);              // or ::with_heightmap(tris, hm)
let hit = phys.raycast(Vec3::new(0.0, 5.0, 0.0), -Vec3::Y, 100.0).unwrap();

let mut cc = CharacterController::new(Vec3::ZERO, 0.3, 1.8);
cc.step(&phys, CharacterInput { move_dir: Vec3::X, jump: false }, 1.0 / 60.0);
```

### Gotchas

- **No broadphase.** Every query is a linear scan with a cheap proximity cull (retail uses `hkpMoppBvTreeShape`). Fine at current triangle counts; swap in a BVH when they grow.
- **The two culls tune differently.** The root `StaticSoupPhysics` culls by distance to a triangle's *first vertex* — tuned for the game's **small** world triangles; feed it huge quads and the ground probe can miss them. The `soup` module culls by triangle **bbox** and is large-triangle-safe — that vertex-distance cull was the "fell through the floor after moving" bug when a player stood in the middle of a big floor triangle.
- **Static geometry only.** `RayHit::entity` / `ClosestPoint::entity` are always `None`; dynamic `hkpRigidBody` props are not in the query world yet.
- **`closest_point`'s sign** (from the nearest triangle's wound normal) is meaningful only for consistently-wound closed shells — an open soup has no well-defined inside.
- **Walls vs floors.** A triangle is a *wall* when `|n.y| < 0.5`; walls block and slide, floors are owned exclusively by the downward ground probe (which owns Y).
- `RigidBody` is a sphere — no rotation/inertia tensor, no body↔body contacts (only body↔static soup).

## See also

- [mercs2_core](mercs2_core) — the `PhysicsQuery` seam, `RayHit`/`ClosestPoint`, `glam` types
- [mercs2_engine](mercs2_engine) — re-exports this as `mercs2_engine::physics`; player + camera drive the `soup` API
- [mercs2_combat](mercs2_combat), [mercs2_vehicle](mercs2_vehicle), [mercs2_anim](mercs2_anim) — seam consumers
- [havok_extract](havok_extract) — pulls the Havok collision geometry these queries run over
- [Architecture](Architecture)
