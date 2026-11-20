# mercs2_anim

The human animation runtime for the Mercenaries 2 reimplementation — data-driven clip selection, per-entity playback with crossfade, two-bone foot-placement IK, and the skeleton side of the ragdoll handoff.

**Kind:** library.

## Scope

`mercs2_anim` owns the *runtime* half of human animation. It sits on top of the wavelet/Havok clip **decode** in [mercs2_formats](mercs2_formats)`::anim` and turns decoded clips into a running system: resolve a gameplay state to a clip, play it per-entity with crossfade, sample and blend the pose, and write each entity's `SkinPalette`. It also carries the analytic foot-placement IK and the physics-free glue between a posed skeleton and the ragdoll simulation in [mercs2_physics](mercs2_physics). It does not touch the renderer or the loader — assets arrive through a trait, ground through a physics-query trait.

It also solves a FaceFX actor's face bones under an anim's curves (`facefx`, the PC solve `FUN_00686ce0`); no ECS component plays a FaceFX anim on an entity. The `AnimationTransition` per-transition crossfade table is not part of this crate.

## Modules

| Module | Owns |
| --- | --- |
| `select` | `ClipPicker`, `StateKey`, `ResolvedClip` — the forward `(character, StateKey) → clip hash` resolver composed from the `ActionTable` / `AnimationLookup` / `ASTO` tables parsed by [mercs2_formats](mercs2_formats)`::anim_select::AnimSelector`. `StateKey` is the ActionTable's key columns (Stance / Action / AimState / Tandem / Seat / Target / ActionDirection); `ANY` is the wildcard sentinel on either side; resolution picks the most-specific matching row. No hardcoded clip constants — every clip comes out of WAD data. |
| `controller` | `HumanAnimationSet` + `AnimController` ECS components, the `AnimAssets` / `SampledPose` asset seam, `sample_controller_palette`, and the fixed-tick `animation_system`, which resolves state → clip, crossfades on clip changes, advances playback (looping wrap / one-shot clamp, bounded by the lookup row's Min/MaxTimeScale), blends the pose, and writes `mercs2_core::SkinPalette`. |
| `pose` | `BoneRig` and the `hkQsTransform` math: `bind_qs`, `model_poses`, `skin_palette`, `havok_palette` / `havok_palette_in_place` / `havok_palette_blend_in_place`, `qs_blend`, `clip_root_speed`, `flatten`, `mat_to_qs`, `qs_to_local`. Ported from `mercs2_engine::pose` so the crate never depends on the renderer. |
| `ik` | `solve_two_bone` (law-of-cosines) plus `FootPlacementIk` / `LegChain` / `IkResult`, planting the ankle onto ground obtained via `mercs2_core::PhysicsQuery`. |
| `ragdoll` | `body_seeds` (alive → ragdoll snap: read each ragdoll bone's animated model-space transform as `(pos, rot)`) and `write_back_model_pose` (ragdoll → skin: overwrite the driven bones' model matrices), plus `model_matrix_to_pos_rot` / `pos_rot_to_model_matrix`. Speaks only bone name-hashes and `(Vec3, Quat)`, matched to `mercs2_physics::Ragdoll::{spawn_with, bone_transforms}`. |
| `facefx` | `FaceRig` — an actor's face graph (from [mercs2_formats](mercs2_formats)`::facefx::Actor`) with each link's input resolved, and its master bones with every bone-pose node's contribution. `FaceRig::bind(&Anim)` → `BoundAnim` binds each curve to the node of its exact name (`BoundAnim::bound_and_unbound` lists both sets); `solve(&BoundAnim, t)` → `Vec<FaceBonePose>` (each face bone's name and local `QsTransform`); `hold(node)` solves one node at weight 1; `reference_pose()` solves every node at 0; `bone_names` / `pose_names` list the master bones and bone-pose nodes. `curve_value(&Curve, t)` evaluates a curve (held at the first and last key; Hermite for interpolation 0, linear for 1). |

Named state constants in `select`: `STANCE_UPRIGHT` (`0x12C07B18`), `ACTION_FIDGET` (`0x0C0A7FA6`), `FIDGET_HANDLE` (`0x700D4DE0`), and retail's Upright locomotion handles `UPRIGHT_IDLE_HANDLE` (`0x2403F715`), `UPRIGHT_WALK_HANDLE` (`0x695F945A`), `UPRIGHT_RUN_HANDLE` (`0xB99AD3B3`), `UPRIGHT_SPRINT_HANDLE` (`0xF71C4238`), `UPRIGHT_FULL_SPRINT_HANDLE` (`0x5CC77D41`) — the locomotion handles have no ActionTable rows; the exe hands the Upright locomotion controller a static handle list (`push 0x00CFFE58` at `0x00689CD1`). The three merc `CharacterName` keys are `pandemic_hash_m2(name)`: mattias `0x030E6C38`, chris `0xD64BB122`, jennifer `0xF3144C8E` (`ClipPicker::character_name`).

The crate re-exports `AnimClip`, `QsTransform` (from `mercs2_formats::anim`) and `AnimSelector` (from `mercs2_formats::anim_select`) so downstream reaches them through this crate.

## Usage

```rust
use mercs2_anim::{animation_system, AnimController, ClipPicker, HumanAnimationSet, StateKey};

// `resident` = the decompressed WAD block holding the AnimationLookup (container 0xE00B080C).
let chris = ClipPicker::character_name("chris");
let picker = ClipPicker::from_resident_block(&resident, &[chris])?   // Err: tables don't parse
    .expect("block carries the AnimationLookup");                    // None: not this block
let resolved = picker.resolve_indexed(chris, StateKey::idle()).unwrap();

world.spawn((
    mercs2_core::ModelRef { model: model_hash },
    HumanAnimationSet::new(chris),      // state defaults to StateKey::idle()
    AnimController::default(),
));
animation_system(&mut world, Some(&picker), &assets, dt); // assets: your AnimAssets impl
```

The AnimationLookup lives in exactly one ASET row of type `animationtable`; resolve its block through that row rather than scanning blocks.

Tests: `cargo test -p mercs2_anim` runs the hermetic suite. The end-to-end test `live_clip_picker_if_wad_present` is built only with `--features retail`: it reads the `vz.wad` named by the repo-root `.mercs2-local.toml` (write it with `scripts/find-vz-wad.sh --write`) and panics if that is missing. It finds the single AnimationLookup ASET row, requires type `animationtable` and a single block, decompresses that block, builds a picker for the three mercs, resolves Chris's idle, and asserts the live x32dbg-captured Chris idle `0xED37BC56` is in Chris's clip set.

## Seams

The only dependencies are [mercs2_core](mercs2_core) and [mercs2_formats](mercs2_formats) — no renderer, no loader, no leaf→leaf edge to the physics crate.

* **Consumes** decoded clips + the parsed selection tables from [mercs2_formats](mercs2_formats), and from [mercs2_core](mercs2_core) the `World`/ECS, `ModelRef`, `SkinPalette`, and the `PhysicsQuery` trait (the ground-raycast seam that decouples IK from the physics system).
* **Exposes** the `AnimAssets` trait (`rig` / `clip_duration` / `sample`) as the asset seam — callers supply their own impl.
* **Driven by** the host: re-exported as `mercs2_engine::anim`; [mercs2_game](mercs2_game) adapts its asset store to `AnimAssets` and calls `animation_system` each fixed tick (with `picker: None`, which advances and samples whatever clip each controller already holds).
* **FaceFX:** [mercs2_workshop](mercs2_workshop) and [mercs2_probe](mercs2_probe) build a `FaceRig` through `mercs2_engine::anim::facefx`. The solve's step-by-step addresses (PC v1.0, PS3 v1.00) are tabled in `facefx.rs`'s module docs and `docs/reverse_engineer/animation_code_map.md` §6b.
* **Ragdoll handoff:** a death integrator feeds `body_seeds` into `mercs2_physics::Ragdoll::spawn_with` and writes `Ragdoll::bone_transforms` back with `write_back_model_pose`.

### Gotchas

* `resolve_indexed` takes `&self` and only sees characters pre-computed in the constructor; `resolve` takes `&mut self` and lazily builds a character's index. `animation_system` takes `&ClipPicker` — **pre-seed every character you intend to animate**, or entities whose character was not pre-computed keep their current clip.
* `from_resident_block` returns `Result<Option<_>, String>`: `Ok(None)` means the block does not carry the lookup, `Err` means its tables failed to parse.
* `foot_lock` (default `true`) strips the root bone's animated translation back to bind-local, so striding clips play in place and the entity `Transform` carries the ground motion. Set `false` for authored root motion. While a crossfade is active, `sample_controller_palette` blends with `havok_palette_blend_in_place` regardless of `foot_lock`.
* Crossfade duration is the per-entity `HumanAnimationSet::crossfade`, defaulting to `ANIM_BLEND_SEC = 0.2 s`.
* `FootPlacementIk` plants the ankle *position*; it does not orient the foot to the surface normal or lower the pelvis.
* `body_seeds` returns `None` for any requested bone hash missing from the rig; the ragdoll-to-skeleton mapping is by name-hash identity (the retail WAD ships no serialized `hkaSkeletonMapper`).
* A `FaceBonePose` is the face bone's **local** transform in the clip's (Havok) space with X mirrored, as the game writes it over that bone's slot of the local pose buffer — it replaces whatever the body clip gives the bone.
* `FaceRig::new` refuses a node whose input operation is neither sum (0) nor multiply (1), a link from a node the actor does not have, and any link function other than `linear`. A curve whose name is no node of the actor is evaluated and drives nothing, and past the anim's end (`Anim::bounds`) every node is 0, so the bones sit at the reference pose. No node gets the game's register "user values" (`0x7276f0`).
* All matrices are row-major / row-vector (`world = local · world_parent`), matching `mercs2_formats::skeleton`.

## See also

* [mercs2_formats](mercs2_formats) — the wavelet/Havok clip decode and the ActionTable/AnimationLookup/ASTO parse
* [mercs2_core](mercs2_core) — ECS `World`, `SkinPalette`, and the `PhysicsQuery` seam
* [mercs2_physics](mercs2_physics) — the ground query and the ragdoll simulation
* [mercs2_engine](mercs2_engine) / [mercs2_game](mercs2_game) — the hosts that call `animation_system` each tick
* [anim_patch](anim_patch) — animation-adjacent tooling
* [Kinds-Animation](Kinds-Animation) — shipping animation content as a mod
* [Architecture](Architecture)
