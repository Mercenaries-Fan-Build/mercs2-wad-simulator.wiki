# mercs2_vehicle

The vehicle actor family of the Mercenaries 2 reimplementation: the game's custom raycast drive model, the command-ring control transport, and the vehicle/on-foot camera modes.

**Kind:** library (leaf)

## Scope

The crate owns everything a drivable vehicle is in the reimplemented engine: the vehicle ECS component set, the drive simulation, the command transport that carries control input to it, the data-driven camera modes, the hijack/turret lifecycle, and the engine-side bodies behind the `Vehicle.*` / `Camera.*` Lua namespaces.

The drive model is decoded from the retail PC exe (`docs/reverse_engineer/vehicle_code_map.md` + `camera_code_map.md`) as a **custom raycast car/tank/boat/heli sim built from nine `hkpUnaryAction`-derived actor classes — not the Havok Vehicle Kit** (there are zero `hkpVehicle*` classes on PC). Wheel rays go through the `mercs2_core::PhysicsQuery` seam, so the crate never depends on a physics-engine crate.

`drive_step_system` steps `Car` / `Bike` (`CarActor`) and `Tank` (`TankActor`). Entities of class `Boat`, `Helicopter` and `Jet` are skipped by the drive step; the ring pump still routes boat and helicopter commands into their `VehicleControls` (`handle_command` returns `false` for `Jet`), and every class selects a camera mode.

## Modules

| module | owns |
|---|---|
| `components` | the vehicle ECS component set: `Vehicle`, `ChassisBody`, `WheelSet`/`Wheel`, `VehicleControls`, `VehicleRuntime`, `VehicleTuning`, `Seating`/`Seat`, `DEFAULT_VEHICLE_HEALTH` |
| `drive` | raycast → suspension → per-axle friction → traction/torque + donut math; `VehicleActor`, `CarActor`, `TankActor`, `DriveSim` |
| `command` | bounded multi-consumer **broadcast** rings (car/tank `0x011C0230` cap 0x200, boat/heli `0x011C2478` cap 100), the `cmd` command ids, and the per-class `handle_command` switch |
| `camera` | `CameraMode` (selected by the ridden vehicle's class), per-mode `CameraPreset`, and `chase_pose` → `CameraPose` (eye / target / FOV, speed-widened) |
| `lua_surface` | the bodies behind `Vehicle.*`/`Camera.*`: `spawn_vehicle`, `default_car_seating`, `enter`/`exit`, driver/rider queries, `set_parts`, `camera_mode`, `vehicle_camera_pose` |
| `hijack` | `HijackFsm`/`HijackState` lifecycle + `TurretAim` |
| `system` | `pump_car_ring` / `pump_boat_heli_ring` and `drive_step_system` |
| `tuning` | `VehicleTuning`/`AxleTuning`, the `_CarPhysicsV2` (0x18c / 99 dwords) and `_TankPhysics` (0x78 / 30 dwords) dword → actor-field scatter map, and `tuning::schema` with the recovered schema-default blocks |
| `lut` | `DonutLut` — the donut/turn sine LUT (`DAT_00cf2900`, 8192 entries, `& 0x1fff`) |
| `rotor` | `PgRotorBoneController` and the helicopter's rotor speed: `RotorController` (one per `Rotor` record of the template, [mercs2_formats](mercs2_formats)`::rotor::RotorRecord`; builder `FUN_00683D70`, update `0x00638000`) with `update` / `shows` → `RotorShows { blur, blades }`, `record` into `mercs2_formats::orchestrator::NodeEnableRecords`, and `on_controller_event`; `spin_subtree` turns the hub's palette subtree about the hub's local +Y (slot 5 `0x006381F0`; the source marks the order of the turn against the local rotation as unconfirmed); `HeliRotor` (`HelicopterPhysics+0x3C` speed, 0..1) with `step` (applyAction `0x00453760`) and `on_controller_event`; `decay` (`0x00453B30`); `wrap_pi`; constants `BLUR_ON_ABOVE` 0.3, `BLADES_BELOW` 0.9, `SPIN_RATE` 30.0 rad/s, `SPIN_UP_PER_SECOND` 0.25, `ROTOR_KILL_EVENTS` `[0xB4A26AA7, 0x6CCBB80A]` |

## Usage

```rust
use mercs2_vehicle::{cmd, drive_step_system, pump_car_ring, lua_surface, ChassisBody, CommandRecord,
    CommandRing, DonutLut, Vehicle, VehicleClass, VehicleControls, VehicleRuntime, VehicleTuning,
    Wheel, WheelSet};

let car = lua_surface::spawn_vehicle(
    &mut world,
    Transform::from_translation(Vec3::new(0.0, 0.85, 0.0)),
    Vehicle::new(VehicleClass::Car, 0x1000),          // gameplay handle (uGuid)
    ChassisBody::new(1200.0),
    VehicleControls::default(),
    WheelSet(vec![ /* Wheel::new(hardpoint, front, steered, powered) × 4 */ ]),
    VehicleTuning::default(),
    VehicleRuntime::new(),
    lua_surface::default_car_seating(),
);

let mut ring = CommandRing::car();
let channel = ring.subscribe().expect("free subscriber slot");   // once, not per frame
ring.enqueue(CommandRecord::new(0x1000, cmd::TURN, 0.25));

let lut = DonutLut::new();
pump_car_ring(&mut world, &mut ring, channel);                  // pump FIRST
drive_step_system(&mut world, phys, &lut, 1.0 / 60.0);           // phys: &dyn PhysicsQuery
```

## Tuning values

`tuning::schema` carries the `_CarPhysicsV2` / `_TankPhysics` schema defaults read from the field-by-field stream loaders (`FUN_00658f60` car, `FUN_00659a80` tank), in engine units: `CAR_BLOCK` (92 floats), `TANK_BLOCK` (30), and named car fields (`CAR_MAX_SPEED` 150.0, `CAR_MAX_SPEED_REVERSE` 0.8, `CAR_DONUT_BOOST` 1.0, `CAR_DONUT_SIDE_POWER` 8.0, `CAR_MASS` 1500.0, `CAR_WHEEL_RADIUS` 0.42). A test pins each named field to its `CAR_BLOCK` slot.

`VehicleTuning::default()` uses the schema values for mass, centre-of-mass offset `(0,0,0)`, donut boost / side power and wheel radius. The drive model runs in m/s / kg / N·m, so speed, suspension, friction, brake and drive-torque fields hold model-scale values whose doc comments cite the engine-unit default; the source marks that unit bridge, the per-slot names inside the wheel blocks, the tank field map, and the camera preset floats as `CONFIRM-LIVE`. The schema gear/engine table `[0x4c..0x5b]` is all zero — per-vehicle torque is authored in the per-vehicle WAD stream.

## Seams

- **Consumes [mercs2_core](mercs2_core)** — the `World`/`hecs` ECS substrate, `Transform`, and the `PhysicsQuery` trait: all wheel raycasts land on a `&dyn PhysicsQuery`. `spawn_vehicle` attaches a `mercs2_core::Health` of `DEFAULT_VEHICLE_HEALTH` (600.0) and no `Human` marker, so [mercs2_combat](mercs2_combat)'s hit/blast selectors see vehicles as damageable non-people.
- **Depends on [mercs2_formats](mercs2_formats)** (workspace), plus `glam` 0.27 and `hecs` 0.11 pinned to the versions `mercs2_core` uses.
- **Lua binding seam** — `lua_surface` holds the engine bodies; the cfunc tables live in [mercs2_script](mercs2_script) (`bindings/vehicle.rs`, table VA `0xB98918`, 40 cfuncs; `bindings/camera.rs`, `0xB9A530`, 7 cfuncs).
- **Tick ordering (load-bearing):** pump the rings **first**, then run `drive_step_system` — that mirrors where `FUN_00532f80` sits relative to the drive step in the master tick. [mercs2_engine](mercs2_engine) re-exports the crate as `mercs2_engine::vehicle`.
- **Rotor seam** — `rotor` is reached as `mercs2_vehicle::rotor::…` (not re-exported at the crate root) and is not driven by `drive_step_system`; [mercs2_workshop](mercs2_workshop) and `mercs2_engine`'s `tests/rotor_retail.rs` drive it.
- **At 0 HP** a vehicle's health pool is empty and nothing in this crate reacts; the wreckage/detach chain is [mercs2_destruction](mercs2_destruction)'s domain.

## Gotchas

- **The rings are broadcast.** Every subscriber sees every record once; a record is compacted only when no subscriber still carries its bit. Subscribe once (`CommandRing::subscribe`) and keep the channel id.
- **Records whose target handle matches no vehicle are dropped** by the pump, as the exe does.
- **Command IDs are used verbatim** (`cmd::TURN = 0x3483DBF1`, …). They are bit-identical Xbox↔PC and are exactly what the ring compares against; the hash that produced them is unknown.
- **Wheel raycasts are amortised** (one wheel/frame when slow), mirroring the exe's round-robin scheduler `FUN_0044d9b0`.
- **`CameraMode::for_class` maps `Jet` to the car chase mode**; `CameraPreset::for_mode` gives `Boat` the car preset.
- **The rotor blur swap is two strict thresholds with no hysteresis or fade.** Blur discs show above 0.3, blades below 0.9, so between them both show; a NaN speed, the physics actor's kill byte (`+0x15`) or a latched `RotorController::killed` hides both. The latch is set by `ROTOR_KILL_EVENTS` whose node is the hub or an ancestor or descendant of it, and nothing clears it. A blur or blade node the model does not have is skipped.
- **`HeliRotor::step` reads the previous step's mode and contact timers**: under positive vertical control the speed spins up at 0.25/s (the control value 5.0 sets it outright); with no input it holds in the air and runs down after 0.5 s of ground contact; a lost main rotor (`0xB4A26AA7`) runs it down even under input. Modes 2 and 3 latch a forced run-down; `0x9CC8AF58` sets mode 2, and nothing in the crate sets mode 3 (in the game an object the step looks up by key `0x2001` does).
- **Canonical space is game space** (left-handed, +Y up, +Z forward) — see the `forward_axis_is_plus_z` test.

## See also

- [mercs2_core](mercs2_core) — ECS, `Transform`, and the `PhysicsQuery` seam the wheels ride on
- [mercs2_script](mercs2_script) — the `Vehicle.*` / `Camera.*` cfunc binding tables
- [mercs2_physics](mercs2_physics) — general physics; this crate does **not** depend on it
- [mercs2_combat](mercs2_combat) — reads the `Health` this crate attaches to vehicles
- [mercs2_destruction](mercs2_destruction) — the 0-HP → wreckage chain
- [mercs2_water](mercs2_water) — buoyancy and water-drag force math
- [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game) — the host tick that pumps rings then steps the drive
- [Architecture](Architecture)
