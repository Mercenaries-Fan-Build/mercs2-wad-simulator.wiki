# mercs2_player

The **player concern** of the Mercenaries 2 reimplementation: the per-slot player object, the persistent profile/economy singleton, possession, disguise, the play-area fence, PDA/satellite mode, and on-foot locomotion.

Kind: **library**. Maturity: a **mature-within-its-scope** reimplementation — ~3,600 lines of real, tested behaviour (no `todo!()`/`unimplemented!()`), reconstructed against a code map with all 107 `Player` cfunc bodies read. It is not yet wired into a live host, and a handful of writers/return-types are still blocked on runtime capture (see [DEFERRED.md](https://github.com/) / Seams). One subsystem — `locomotion` — is an honest stand-in for Havok, sized to be swapped out.

## Scope

`Player` earns its own crate because it is the **2nd-highest-traffic Lua namespace** (107 cfuncs, `luaL_Reg` table `0x00B98FC0`) and spans economy *and* the player-controller, cutting across vehicle and faction alike. It owns:

- the **player object** (per-slot: viewport, character link, control source, reticle, locks, modes),
- the **profile/economy singleton** (cash/fuel/capacity/character/upgrade/costume),
- **possession**, **disguise**, the **boundary** fence, **PDA/satellite** mode, and the on-foot **locomotion** controller.

The one thing to internalise first:

> **A player is not a character, and there are two objects, not one.** `PlayerObject` is per-slot (≤2, session-lived); `PlayerProfile` is a single global shared by the co-op pair and persisted to `.profile`. Merging them is the most consequential mistake here — cash is not per-player, a viewport is not persistent.

`Human.Inventory` is **not** owned here — it lives on the character entity and belongs to [mercs2_combat](mercs2_combat). This crate reaches weapons through the character GUID.

## Current state

Everything the module list advertises is implemented and unit-tested:

- **`object`** — `PlayerObject` + `BoundaryState`/`ReticleState`/`PdaMapMode`/`SatelliteScan`/`SurvivalState`/`PlayerDisguise`. Each field carries its offset *and* the VA it was read from.
- **`roster`** — `PlayerRoster` as a **scan keyed on `+0x2C`** (not an array indexed by slot), and the four independent player counts retail actually reports.
- **`profile`** — `PlayerProfile`, `NON_DIRTYING_SETTERS`, the autosave dirty flag.
- **`possession`** — `attach_to_character`/`detach_from_character`, the bind trio, `CheatFlags` named by hash.
- **`boundary`** — `Boundary`/`BoundarySet`/`NetAuthority`; mutation is server-authoritative.
- **`pda`** — nine-argument map mode + satellite scan.
- **`disguise`** — `DisguiseRequest` and the two-mechanism split.
- **`callbacks`** — `CallbackRegistry`: opaque ids the script layer keys retained Lua functions on.
- **`components`** — the four reflection components + the `Controller*` probe order.
- **`locomotion`** — `PlayerController`/`LocomotionInput`; a declared modern stand-in.
- **`system`** — `player_roster_system` (retail passes A and B).

The `PlayerWorld` facade ties these together (`roster` + one `profile` + globals) and exposes the cfunc-named methods the script host calls. `TeleportCamera` is the **only** verb that still queues an intent (`take_camera_teleports`); the other 24 record-all verbs were retired.

**Faithful bugs are reproduced on purpose, with tests asserting the wrong-looking behaviour** so a well-meaning fix fails loudly: five profile setters never arm the autosave; `SetCash`/`SetFuel` take an undocumented second boolean that suppresses the write; `GetCurrentLocalPlayers` always returns `1.0`; `GetAnyCharacter` does no lookup (pushes `0xF0000000`, 223 call sites); there is no native cash or fuel clamp.

Still blocked on live capture (behaviour pinned, producer/type not statically recoverable): the writer of `player+0x24` (control source, routed through `set_control_source`), two unnamed hashes in the per-player world probe, the `player+0x66` mode enum beyond `== 4`, `GetVehicleDisguiseState`'s exact return type, and `SetOutfit`'s three streaming calls (the engine-side confirmation of the `STATE_WAITFORGAME` wardrobe wedge).

## Traps

1. **The roster is a scan, not an array** — nothing may assume `records[i].slot == i`.
2. **Four counts, four different answers** — `ROSTER_CAP` ≠ `GetMaximumPlayers` (nothing enforces it) ≠ `GetMaximumLocalPlayers` (`2.0`) ≠ `GetCurrentLocalPlayers` (**always `1.0`**).
3. **Four cfuncs take a CHARACTER handle**, not a player handle (`IsBoundaryDeath`, `SetWaitForInGame`, `VehicleDisguise`, `GetVehicleDisguiseState`); typing them as player handles fails *silently*.
4. **`CreatePlayer`/`DestroyPlayer`/the attach-bind family take a SLOT INDEX**, not a GUID — and `create` is **idempotent and does not join**.
5. **Disguise is two mechanisms.** `Set/GetVehicleDisguise` read/write a *global* gate byte (`[0x01176106]`, `DISGUISE_GATE_VA`) and do no lookup; `VehicleDisguise`/`GetVehicleDisguiseState` are *per-player* and keyed by a character GUID. Conflating them is the documented trap.
6. **Boundary mutation is server-authoritative** — on a client, `Add/Remove/RemoveAllBoundary` push `false` and do nothing. Single-player is *not* a client.
7. **A failed handle lookup returns nil and does not raise** — shipped Lua relies on `if Player.X(u) then`, so erroring on a bad handle breaks working scripts.

## Seams

- **Depends on [mercs2_core](mercs2_core) + [mercs2_formats](mercs2_formats) only** — never another leaf crate. The two edges that would otherwise be needed cross through `mercs2_core` traits instead.
- **`mercs2_core::LocomotionQuery`** — how the `locomotion` controller reads the world, so a Havok-faithful [mercs2_physics](mercs2_physics) implementation can replace `PlayerController` behind the same seam.
- **`PlayerWorld::set_control_source`** — the push-in seam for the seat/ride path: [mercs2_vehicle](mercs2_vehicle) calls this on enter/exit rather than this crate depending on it (the carve rule forbids that edge). This is where the unrecovered `player+0x24` writer is stubbed.
- **`PlayerWorld` facade** — owned by the engine's **script host** (Lua is its primary driver), consumed by the `Player.*` binding bodies in [mercs2_script](mercs2_script)/[mercs2_bridge](mercs2_bridge); method names track their cfunc so the mapping is mechanical.
- **`CallbackRegistry`** — this side holds only opaque `CallbackId`s; the binding layer retains the actual `mlua::Function`s.
- **`player_roster_system`** — the tick entry point invoked by the engine's gameplay systems ([mercs2_engine](mercs2_engine)).
- **`Net` authority / boundary** — reads a net-session role published each frame; boundary mutations early-out for a `NetAuthority::Client` (see [mercs2_net](mercs2_net)).
- **Not owned:** `Human.Inventory` → [mercs2_combat](mercs2_combat); `.profile` disk layout and viewport arrays are described by their own code maps, not reimplemented here yet.

## See also

- [mercs2_combat](mercs2_combat) — owns `Human.Inventory` and weapon state on the character entity
- [mercs2_vehicle](mercs2_vehicle) — the seat/ride system that drives `set_control_source`
- [mercs2_physics](mercs2_physics) — the Havok controller that the `locomotion` stand-in is sized to replace
- [mercs2_core](mercs2_core), [mercs2_engine](mercs2_engine), [mercs2_script](mercs2_script), [mercs2_bridge](mercs2_bridge) — the host and script seams
- [mercs2_net](mercs2_net) — boundary/authority role source
- [Architecture](Architecture) — the crate carve and dependency rules
