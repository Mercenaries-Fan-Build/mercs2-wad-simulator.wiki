# mercs2_net

The game-side `Net*` replication / RPC layer of Mercenaries 2, reimplemented: replicated event messages, the two-player session model, the host replicate gate, and the join-time Lua module pull.

**Kind:** library (no binaries). It models Layer 1 of the networking stack — the deterministic replication *decision* and the session spine — and marks where the real bytes are SecuROM-virtualized.

## Scope

The engine's networking splits into three layers. This crate owns **Layer 1 only** — the deterministic game-side mechanism that decides *what leaves the host* and *what a joining client must pull first*:

- the replicated event record (name-hash + typed args),
- the host/client session with its recovered **max-2** player slots,
- the host gate (`should_replicate`) that routes a message local-vs-wire,
- the join-time module pull that syncs a client's Lua module state before events deliver.

Layers 2 and 3 — the Winsock peer mesh, FESL/EA services, OpenSSL-0.9.8 TLS — are dead transports the code map marks *replace-don't-port*. This crate does **not** contain, depend on, or reimplement them; the online-restore mod stands in for that surface. The crate has no transport of its own: the caller owns the socket and feeds bytes to `receive`.

## Modules

- `message` — `NetMessage` / `NetArg` / `WireError`. The recovered record: 32-bit name-hash, a category nibble, and ≤ 7 typed args (`Str`/`Int`/`Float`/`Handle`, type tags `0..3`). `marshal`/`unmarshal` round-trip every field, including bit-exact floats. `MAX_ARGS` (7), `FRAME_SLOT_CAP` (`0x801`).
- `session` — `Session` / `Role` / `MAX_PLAYERS` (2) and `should_replicate`, the host gate (host *and* 2 active slots). The slot table refuses a third peer and a duplicate join.
- `replicate` — `route` / `deliver` / `Dispatch` / `frame_has_room`: the local-post-always, wire-marshal-if-hosting branch, plus the byte-recovered frame-capacity check.
- `category` — `NetCategory` (`Primary` + 7 sub-cats: `FriendOrFoe`, `IsImportant`, `Inventory`, `SeatLink`, `PoweredGate`, `NodeHealth`, `Health`; `NetCategory::ALL: [NetCategory; 8]`) / `NetChannel` (`NetCommand`/`NetNotify`) and the `NetCategoryInfo` registrar constants (`CATEGORY_POOL_SIZE` `0x100`, `CATEGORY_HASH_SEED` `0x9e3779b9`).
- `module_pull` — `ModulePullState` / `pull_request` / `IMPORT_MODULE_REGISTRY_HASH` (`0x762c8f61`): the join-time sync gate.

The crate root adds `NetWorld` (session + module state — the world-global net spine the `Net.*` Lua surface maps onto) and `Received`:

```rust,ignore
let mut host = NetWorld::host(0x1000);
host.session.join(0x2000);
// Net.SendCustomEvent("MrxFactionManager", 42, { handle })
match host.send_custom_event("MrxFactionManager", 42, &[NetArg::Handle(0xBEEF)])? {
    Dispatch::Wire(bytes) => { /* host + client → replicated */ }
    Dispatch::LocalOnly   => { /* solo host → stays on the local bus */ }
}
```

`send_custom_event` hashes the channel name with `pandemic_hash_m2` for the event name-hash and sends the `NETEVENT_*` id as the first `Int` arg, ahead of the caller's args. `NetWorld::client(host, local)` builds the joining side, and `mark_module_synced` opens the pull gate once a module's host snapshot has been applied.

**Boundaries — modeled, not fabricated:**

- The **exact PC on-wire bytes are not recovered.** The routing predicate and the encode/emit steps of the marshal core `FUN_005a0cc0` are SecuROM-virtualized VM residue, readable only live. `NetMessage::marshal` emits a *marshal boundary* — a self-consistent, round-trippable byte form (`[name_hash u32 LE][header u8]` then per-arg `[tag u8][word u32 LE]`, where the header is `(category << 4) | (argc << 1)`) — not a claim about the virtualized encoding.
- The **category nibble → `NetSubCat*` mapping is not recovered.** The Xbox `.rdata` gives the sub-cat names; the data table behind `FUN_00644510` that assigns their numeric nibbles is not. `NetMessage` therefore carries a raw 4-bit `category` field and `NetCategory` exposes no nibble.

## Seams

- **Consumes `mercs2_formats`** — event/channel/module names are keyed by `pandemic_hash_m2` (`send_custom_event` hashes the channel name; `NetCategory::name_hash` hashes the symbol). See [mercs2_formats](mercs2_formats).
- **Consumes `mercs2_core`** — a linkage-only dependency (a `Time` test keeps it exercised). See [mercs2_core](mercs2_core).
- **Not a dependency of the engine.** No other workspace crate depends on `mercs2_net`. The [mercs2_script](mercs2_script) `Net` namespace answers the session getters (`IsServer`, `IsClient`, `IsActive`, `IsMultiplayer`, `IsLobby`, `GetHostName`) from the [mercs2_engine](mercs2_engine) script host's own `NetState` (a single-player boot is its own offline server), and installs the replication and lobby cfuncs (`SendCustomEvent`, `SendEvent_*`, `StartServer`, `ConnectToServer`, …) as single-player no-ops. `NetWorld` is the session model those cfuncs map onto; its receive path is shaped to re-drive decoded messages onto the local event bus, exactly as `Event.Post` would.
- **Per-object replicated properties live elsewhere.** Health / inventory / node-health ride on ECS components in the `World`; the `NetCategory` sub-cats only *name* them. This crate is the session-level spine, not the component store.

Gotchas the code enforces: **argc is hard-capped at 7** (`WireError::TooManyArgs`); **only the host replicates** (`route` on a client or a solo host is always `Dispatch::LocalOnly`); an unknown arg tag on decode is `WireError::BadTag`; and `NetWorld::receive` runs the module-pull gate *before* delivery, matching `NetEventCallback`, which calls `SynchNetImportModule` first — an event for an unsynced module returns `Received::PullFirst { pull, deferred }` and is held back.

## See also

- [mercs2_script](mercs2_script) — the `Net` binding namespace and the local event bus a replicated op re-drives
- [mercs2_engine](mercs2_engine) / [mercs2_game](mercs2_game) — the host that owns the `Net.*` session state
- [mercs2_formats](mercs2_formats) — `pandemic_hash_m2`, the name-hash used throughout
- [mercs2_faction](mercs2_faction) — friend-or-foe state, one of the replicated sub-cats
- [mercs2_destruction](mercs2_destruction) — node-health sync (both peers simulate locally with corrections)
- [Architecture](Architecture)
