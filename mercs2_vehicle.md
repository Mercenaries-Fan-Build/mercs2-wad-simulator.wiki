# mercs2_vehicle

The vehicle actor family of the Mercenaries 2 reimplementation: the game's custom raycast drive model, the command-ring control transport, and the vehicle/on-foot camera modes.

Kind: **library** crate (leaf). Maturity: **functional for its shipped scope** — cars/bikes and tanks are fully simulated and covered by tests; boats, helicopters and jets are recognised but not yet simulated. There are **no `todo!()`/`unimplemented!()` stubs**, but the authored *numbers* (tuning constants, camera preset floats, vehicle HP) are structural placeholders marked `CONFIRM-LIVE`, not decoded oracle values. Roughly 2.3k LOC across nine modules.

## Scope

The crate owns everything a drivable vehicle is in the reimplemented engine: the vehicle ECS component set, the drive simulation, the command transport that carries control input to it, the data-driven camera modes, the hijack/turret lifecycle, and the engine-side bodies behind the `Vehicle.*` / `Camera.*` Lua namespaces.

The drive model is decoded from the retail PC exe (the oracle; `docs/reverse_engineer/vehicle_code_map.md` + `camera_code_map.md`) as a **custom raycast car/tank/boat/heli sim built from nine `hkpUnaryAction`-derived actor classes — NOT the Havok Vehicle Kit** (there are zero `hkpVehicle*` classes on PC). Wheel rays go through the `mercs2_core::PhysicsQuery` seam, so the crate never depends on a physics-engine crate.

## Current state

| module | LOC | state |
|---|---|---|
| `components` | 298 | vehicle ECS component set (`Vehicle`, `ChassisBody`, `WheelSet`/`Wheel`, `VehicleControls`, `VehicleRuntime`, `VehicleTuning`, `Seating`/`Seat`) — implemented |
| `drive` | 406 | decoded raycast → suspension → per-axle friction → traction/torque + donut math; `CarActor` (car/bike) and `TankActor` implemented |
| `command` | 251 | bounded multi-consumer **broadcast** rings + per-class `handle_command` switch — implemented |
| `camera` | 169 | data-driven `CameraMode` + per-mode `CameraPreset` + `chase_pose`; pose math is placeholder |
| `lua_surface` | 314 | real bodies behind `Vehicle.*`/`Camera.*` (spawn, enter/exit, seats, parts, camera pose) — implemented |
| `hijack` | 211 | `HijackFsm`/`HijackState` lifecycle + `TurretAim` — implemented |
| `system` | 82 | `pump_car_ring` / `pump_boat_heli_ring` then `drive_step_system` — implemented |
| `tuning` | 142 | `_CarPhysicsV2` (0x18c) / `_TankPhysics` (0x78) dword→field scatter map; values placeholder |
| `lut` | 58 | donut/turn sine LUT (`DAT_00cf2900`, 8192 entries, `& 0x1fff`) — implemented |

Only `Car`/`Bike` and `Tank` run their `applyAction` sim today. `Boat`/`Helicopter`/`Jet` are routed by the command pump and select camera modes, but their sims are a later pass (`DEFERRED.md`). Tests exercise grounding/suspension, accel-to-MaxSpeed clamp, LUT steering (and its sign symmetry), tank track-differential yaw, ring broadcast + pump-to-controls, enter/exit seating, part toggles, and camera mode/pose selection.

## Seams

- **Consumes `mercs2_core`** — `World`/`hecs` ECS substrate, `Transform`, and crucially the `PhysicsQuery` trait: all wheel raycasts land on a `&dyn PhysicsQuery` rather than a physics engine. Spawned vehicles also carry `mercs2_core::Health` (so [mercs2_combat](mercs2_combat)'s hit/blast selectors see them) and deliberately no `Human` marker.
- **Depends on `mercs2_formats`** (workspace) for shared format types.
- **Lua binding seam** — `lua_surface` holds the real engine bodies; the thin cfunc tables live in [mercs2_script](mercs2_script) (`bindings/vehicle.rs`, table VA `0xB98918`, 40 cfuncs; `bindings/camera.rs`, `0xB9A530`, 7 cfuncs).
- **Tick ordering (load-bearing):** pump the rings **first**, then run `drive_step_system` — that mirrors where `FUN_00532f80` sits relative to the drive step in the master tick. See [mercs2_engine](mercs2_engine) / [mercs2_game](mercs2_game) for the host tick.
- **Downstream (deferred):** vehicles reach 0 HP but currently just sit there; the wreckage/detach chain belongs to [mercs2_destruction](mercs2_destruction), not this crate.

## Gotchas

- **Numbers are structural, not authored.** Tuning defaults, camera preset floats, look-axis/pitch-clamp math, and `DEFAULT_VEHICLE_HEALTH` are placeholders (field names/strings are stripped on PC). Everything unread is `CONFIRM-LIVE` in-source and tracked in `DEFERRED.md`; recover by breaking `0x00449460` and diffing the 0x18c block.
- **The rings are broadcast.** Every subscriber sees every record once; a record is compacted only when no subscriber still carries its bit. Subscribe once (`CommandRing::subscribe`) and keep the channel id — do not re-subscribe per frame.
- **Command IDs are used verbatim** (`cmd::TURN = 0x3483DBF1`, …). They are bit-identical Xbox↔PC and are exactly what the ring compares against; the hash that produced them is unknown but irrelevant.
- **Wheel raycasts are amortised** (one wheel/frame when slow), mirroring the exe's round-robin scheduler rather than raycasting every wheel every frame.
- **Canonical space is game space** (left-handed, +Y up, +Z forward) — see the `forward_axis_is_plus_z` test.

## See also

- [mercs2_core](mercs2_core) — ECS, `Transform`, and the `PhysicsQuery` seam the wheels ride on
- [mercs2_script](mercs2_script) — the `Vehicle.*` / `Camera.*` cfunc binding tables
- [mercs2_physics](mercs2_physics) — general physics; note this crate deliberately does **not** depend on it
- [mercs2_combat](mercs2_combat) — reads the `Health` this crate attaches to vehicles
- [mercs2_destruction](mercs2_destruction) — the deferred 0-HP → wreckage chain
- [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game) — the host tick that pumps rings then steps the drive
- [Architecture](Architecture)
