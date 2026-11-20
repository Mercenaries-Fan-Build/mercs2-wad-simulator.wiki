# mercs2_player

The **player concern** of the Mercenaries 2 reimplementation: the per-slot player object, the persistent profile/economy singleton, possession, disguise, the play-area fence, PDA/satellite mode, and on-foot locomotion.

**Kind:** library (no binaries). Reconstructed against `docs/reverse_engineer/player_code_map.md`, which has all 107 `Player` cfunc bodies read. One module — `locomotion` — is a declared modern stand-in for the retail Havok controller, sized to be swapped out behind a `mercs2_core` seam.

## Scope

`Player` earns its own crate because it is the **2nd-highest-traffic Lua namespace** (107 cfuncs, `luaL_Reg` table `0x00B98FC0`) and spans economy *and* the player-controller, cutting across vehicle and faction alike. It owns:

- the **player object** (per-slot: viewport, character link, control source, reticle, locks, modes),
- the **profile/economy singleton** (cash/fuel/capacity/character/upgrade/costume),
- **possession**, **disguise**, the **boundary** fence, **PDA/satellite** mode, and the on-foot **locomotion** controller.

The one thing to internalise first:

> **A player is not a character, and there are two objects, not one.** `PlayerObject` is per-slot (≤2, session-lived); `PlayerProfile` is a single global shared by the co-op pair and persisted to `.profile`. Merging them is the most consequential mistake here — cash is not per-player, a viewport is not persistent.

| | `PlayerObject` | `PlayerProfile` |
|---|---|---|
| retail | the ≥`0x465`-byte record in the `Players` container `0x00DF9B90` | the singleton `[0x01176054]` |
| cardinality | one per occupied slot, **≤2** | exactly **one**, shared by the co-op pair |
| lifetime | the session | persisted to `.profile` |

`Human.Inventory` is **not** owned here — it lives on the character entity and belongs to [mercs2_combat](mercs2_combat). This crate reaches weapons through the character GUID.

## Modules

- **`object`** — `PlayerObject` + `BoundaryState` / `ReticleState` / `PdaMapMode` / `SatelliteScan` / `SurvivalState` / `PlayerDisguise` / `PlayerMode`. Each field carries its offset *and* the VA it was read from.
- **`roster`** — `PlayerRoster` as a **scan keyed on `+0x2C`** (not an array indexed by slot), and the independent player counts retail reports (`ROSTER_CAP`, `REPORTED_MAX_PLAYERS`, `MAX_LOCAL_PLAYERS_CONST`, `CURRENT_LOCAL_PLAYERS_CONST`, `current_players()`), plus `ANY_CHARACTER_SENTINEL`.
- **`profile`** — `PlayerProfile` (cash/fuel signed `i32`), `NON_DIRTYING_SETTERS`, the autosave dirty flag (`autosave_due`).
- **`possession`** — `attach_to_character` / `detach_from_character`, the bind trio (`bind_to_local` / `bind_to_remote` / `unbind`), `CheatFlags` named by hash (`CHEAT_FLAG_HASHES`).
- **`boundary`** — `Boundary` / `BoundarySet` / `NetAuthority`; mutation is server-authoritative.
- **`pda`** — `PdaMapModeRequest` (the nine-argument `SetPDAMapMode` engage) + satellite scan.
- **`disguise`** — `DisguiseRequest` and the two-mechanism split.
- **`callbacks`** — `CallbackRegistry`: opaque `CallbackId`s the script layer keys retained Lua functions on.
- **`components`** — the four reflection components (`ControllerPlayer`, `VehicleDisguiseScale`, `GrappleParameters`, `ModelMixerProfile`) + `CONTROL_BINDING_TYPES`, the six-entry `Controller*` probe order.
- **`locomotion`** — `PlayerController` / `LocomotionInput` / `LocomotionClips`, `WALK_SPEED` / `RUN_SPEED`.
- **`system`** — `player_roster_system` (retail roster passes A and B) and `is_boundary_death_due`.

The `PlayerWorld` facade ties these together (`roster` + one `profile` + the globals: the disguise gate, `cheats`, per-slot `boundaries`, `callbacks`, `net`, the player-start name) and exposes the cfunc-named methods the script host calls. `PlayerWorld::new()` is empty; `PlayerWorld::single_player(key)` has one joined local player in slot 0 whose player object is `key`, a runtime key the caller minted. `TeleportCamera` is the only `Player` verb that queues an intent rather than mutating state (`teleport_camera` / `take_camera_teleports`).

## Usage

```rust
use mercs2_player::{possession, CheatFlags, PlayerWorld};

let mut w = PlayerWorld::single_player(0x4000_0001); // one joined local player in slot 0 (a runtime key)
possession::attach_to_character(&mut w.roster, 0, 0xC0FFEE, CheatFlags::default());

// Possession is a field on the player, not a component on the character.
assert_eq!(w.roster.get(0).unwrap().character, 0xC0FFEE);

// The profile is ONE global, shared across the co-op pair.
w.profile.set_cash(75_000, false);
w.roster.create(1, || 0x4000_0002);                 // a slot INDEX, not a guid — and idempotent; a new record takes the minted key
assert_eq!(w.profile.cash, 75_000);                 // no second wallet for a second player

// ...and `SetCash` does not arm the autosave. That is retail's bug, reproduced on purpose.
assert!(!w.profile.autosave_due());
```

This block is compiled and run as the crate's `readme_example` test.

**Faithful bugs are reproduced on purpose, with tests asserting the wrong-looking behaviour** so a well-meaning fix fails loudly: five profile setters never arm the autosave (`NON_DIRTYING_SETTERS`); `SetCash`/`SetFuel` take an undocumented second boolean that suppresses the write; `GetCurrentLocalPlayers` always returns `1.0`; `GetAnyCharacter` does no lookup (pushes `0xF0000000`, 223 call sites); there is no native cash or fuel clamp.

Items whose producer or type is not statically recoverable are pinned as named unknowns rather than invented: the writer of `player+0x24` (control source, reached through `set_control_source`), the two unnamed hashes in the per-player world probe (`PROBE_FEATURE_HASH` `0x892CF579`, `PROBE_FILTER_HASH` `0x223F6FDA`), and the `player+0x66` mode enum beyond `PlayerMode::BOUNDARY_DEATH` (`4`).

## Traps

1. **The roster is a scan, not an array** — nothing may assume `records[i].slot == i`.
2. **Four counts, four different answers** — `ROSTER_CAP` (three compile-time immediates) ≠ `GetMaximumPlayers` (`REPORTED_MAX_PLAYERS`, a global nothing enforces) ≠ `GetMaximumLocalPlayers` (`2.0`) ≠ `GetCurrentLocalPlayers` (**always `1.0`**).
3. **Four cfuncs take a CHARACTER handle**, not a player handle (`IsBoundaryDeath`, `SetWaitForInGame`, `VehicleDisguise`, `GetVehicleDisguiseState`); typing them as player handles fails *silently*.
4. **`CreatePlayer`/`DestroyPlayer`/the attach-bind family take a SLOT INDEX**, not a GUID — and `create` is **idempotent and does not join**. `create(slot, mint)` gives a new record the runtime key `mint` returns; `mint` is not called for an occupied slot or one past the cap.
5. **Disguise is two mechanisms.** `Set/GetVehicleDisguise` read/write a *global* gate byte (`[0x01176106]`, `DISGUISE_GATE_VA`) and do no lookup; `VehicleDisguise`/`GetVehicleDisguiseState` are *per-player* and keyed by a character GUID. Conflating them is the documented trap.
6. **Boundary mutation is server-authoritative** — when `PlayerWorld::net` is `NetAuthority::Client`, `Add/Remove/RemoveAllBoundary` push `false` and do nothing. Single-player (`NetAuthority::Standalone`, the default) is *not* a client.
7. **A failed handle lookup returns nil and does not raise** — shipped Lua relies on `if Player.X(u) then`, so erroring on a bad handle breaks working scripts.
8. **`Object.IsPlayerControlled` answers with a handle, not a bool** — `player_for_controlled_object` returns the controlling player's GUID (or `0` → nil), because shipped Lua feeds the result straight into `Player.SetInputEnabled`.
9. **`locomotion` is a declared stand-in.** Retail is `hkpCharacterProxy` + the 5-state `hkpCharacterContext`; every constant in `PlayerController` is gameplay-derived from human scale, not read from the exe.
10. **`PlayerController` has no fixed clip hashes.** `PlayerController::clips` (`LocomotionClips { idle, walk, run }`) is resolved per character and equipment by the host when the avatar loads; it starts `None`, and `update` panics on a controller with an entity and no clips.
11. **`ANY_CHARACTER_SENTINEL` (`0xF0000000`) sits outside the runtime key class** (`mercs2_core::RUNTIME_KEY_BASE`, `0x40000000`), so no minted key can shadow it; a compile-time assertion holds the two apart.

## Seams

- **Depends on [mercs2_core](mercs2_core) + [mercs2_formats](mercs2_formats) only** — never another leaf crate. The two edges that would otherwise be needed cross through `mercs2_core` traits and a push-in method instead.
- **`mercs2_core::LocomotionQuery`** — how `PlayerController` reads the world (collision, terrain heightfield, watermap), so a Havok-faithful [mercs2_physics](mercs2_physics) controller can replace it behind the same seam. The engine's implementation runs over the `mercs2_physics::broadphase` functions.
- **`PlayerWorld::set_control_source`** — the push-in seam for the seat/ride path: the seat side pushes a `SeatLink` GUID in on enter and `0` on exit rather than this crate depending on [mercs2_vehicle](mercs2_vehicle) (the carve rule forbids that edge). The `Player.ClaimSeat` / `Player.UnClaimSeat` bindings call it.
- **`PlayerWorld` facade** — owned by the [mercs2_engine](mercs2_engine) script host (Lua is its primary driver), which boots it as `PlayerWorld::single_player(player_key)` with the hero possessed, and resolves `ANY_CHARACTER_SENTINEL` to a concrete character. The [mercs2_script](mercs2_script) `Player` binding namespace installs all 107 `Player.*` cfuncs against it through the `EngineHost::player_world()` seam; method names track their cfunc so the mapping is mechanical.
- **`CallbackRegistry`** — this side holds only opaque `CallbackId`s; the binding layer retains the actual Lua functions and dispatches fires.
- **`player_roster_system`** — the tick entry point the engine's gameplay systems call each frame. It takes a `resolve` closure (character GUID → entity) because the GUID map belongs to the caller, and returns how many players are due for boundary death.
- **Re-exported** by [mercs2_engine](mercs2_engine) as `mercs2_engine::player`; [mercs2_game](mercs2_game) drives `mercs2_engine::player::PlayerController` for the on-foot hero.
- **Not owned:** `Human.Inventory` → [mercs2_combat](mercs2_combat); the `.profile` disk layout and the viewport arrays are described by their own code maps (`save_serialize_code_map.md`, `camera_code_map.md`).

## See also

- [mercs2_combat](mercs2_combat) — owns `Human.Inventory` and weapon state on the character entity
- [mercs2_vehicle](mercs2_vehicle) — the seat/ride system on the other side of `set_control_source`
- [mercs2_physics](mercs2_physics) — the Havok-side controller and the broadphase the engine's `LocomotionQuery` runs on
- [mercs2_core](mercs2_core), [mercs2_engine](mercs2_engine), [mercs2_script](mercs2_script) — the host and script seams
- [mercs2_net](mercs2_net) — the networking session model the `NetAuthority` role mirrors
- [Architecture](Architecture) — the crate carve and dependency rules
