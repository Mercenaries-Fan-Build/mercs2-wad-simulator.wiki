# mercs2_script

The engine's Lua **script host**: the VM, the `import`/`inherit` module system, and the engine binding tables (`Sys.*`, `Pg.*`, `Object.*`, `Event.*`, …) that the game's Mercenaries Lua runs on top of. It also ships the decompiled game-script corpus, an EmmyLua stub + Markdown docs generator for the binding surface, and two learn-by-breaking example harnesses.

**Kind:** library + binary (`emmylua-gen`). **Key dependencies:** [mercs2_luac](mercs2_luac) (the vendored Lua 5.1.5 VM), plus the leaf crates the bindings drive through the host seam — [mercs2_ui](mercs2_ui), [mercs2_player](mercs2_player), [mercs2_core](mercs2_core), [mercs2_formats](mercs2_formats), and [mercs2_ai](mercs2_ai) (dev-only, backing the test harness).

## What it is / why it exists

This is the **engine** side of scripting. It provides three things:

* **The VM.** `ScriptHost` runs the game's *own* **Lua 5.1.5** — `mercs2_luac`, vendored with Pandemic's three patches including a float `lua_Number`, and built from source by the same `cc` toolchain wgpu uses (no system Lua required). Because it genuinely *is* 5.1.5, there is **no compatibility prelude**: `unpack`, `loadstring`, `table.getn`, `getfenv`/`setfenv` and friends are native. What remains of the `PRELUDE` is engine setup only — `ASSERT`, the `math.randi(n)`/`math.randi(a,b)` extension, the capitalized `Math` namespace aliased onto `math`, and the `_MODULES` registry.
* **The module system.** `import(name)` / `dynamic_import(name [, fCallback [, tArgs]])` resolve a module name, execute it in its own environment table whose metatable `__index` chains to `_G`, cache it in `_MODULES`, and bind it as a global. `inherit(base)` loads `base` and points the currently-defining module's `__index` at it. `dynamic_remove(nameOrModule)` drops a loaded module (by name string or by the module table) so a later `import` re-runs its body. A module's parameterless `Init()` is auto-invoked by the loader, **deferred**: all modules load first, then the queued `Init`s run in load order.
* **The binding surface.** 37 engine namespaces / 1092 required cfuncs — one `src/bindings/<ns>.rs` per `luaL_Reg` table — covering the cfuncs the game Lua calls. Each file declares its `NAMESPACE`, `GLOBAL`, `TABLE_VA`, the full `REQUIRED` cfunc list (with per-name corpus call counts), and an `install()` that wires this build's bodies. The `coverage_report` test pins those two totals.

The crate is **asset-agnostic** — it knows nothing about Mercenaries. The game's `Mrx*` / mission / contract modules are *game* Lua and arrive through `import`, not from here. That split realizes the modernization charter's embedded-Lua goal (run migrated scripts validated against the live "Surface B" binding trace) and the engine/game separation.

Why the game's own VM and not a modern Lua? Two reasons that are not preferences:

* `mlua-sys` hardcodes `lua_Number = c_double`; this VM is built `LUA_NUMBER float`, so mlua would push 8 bytes everywhere the VM reads 4.
* Lua 5.4 cannot run the shipped corpus at all. `resident/mrxtaskjob{destroy,verify}set.lua` use the implicit vararg `arg` table — a hidden local the 5.1 VM materialises per call that no Lua-level shim can synthesise. On 5.4 those scripts throw when executed.

There is exactly **one Lua in the workspace**, shared with the bytecode compiler in [mercs2_luac](mercs2_luac) and re-exported as `mercs2_script::mercs2_luac` so hosts build Lua values against the same runtime. Two Lua builds in one binary would export the same unprefixed `lua_*` symbols and run one implementation's `lua_State` through the other's functions — a SIGSEGV, not a link error.

## Where it fits

Section: **Engine — core & hosts.** `mercs2_script` sits between the VM and the rest of the engine.

* **Depends on** [mercs2_luac](mercs2_luac) (the VM + `rt` re-export), and on the leaf crates its binding bodies drive: [mercs2_ui](mercs2_ui) (`Hud.*`/`Gui.*` → the HUD widget tree + marker set), [mercs2_player](mercs2_player) (the `Player.*` cfuncs → `PlayerWorld`), [mercs2_core](mercs2_core) (`Atmosphere`/`Bloom`/`Graphics`/`Fade` → `RenderSettings`, plus the `ObjectFilter` types), and [mercs2_formats](mercs2_formats) (the `pandemic_hash_m2` name hash `String.GetHash` funnels into). Dev-only, [mercs2_ai](mercs2_ai) backs the test harness so `Ai.*` hooks hit the real action ring.
* **Depended on by** the engine host [mercs2_engine](mercs2_engine), which implements the `EngineHost` trait (its `script_host::GameScriptHost`) and re-exports this crate as `mercs2_engine::script`. The engine runs two kinds of VM on it: the resident mission VM over the vendored corpus (`script_host::resident_script_host`), and the front end's VM, built with `ScriptHost::with_module_source` over the scripts `shell.wad` ships (`shell::Shell::open`). [mercs2_game](mercs2_game) drives the resident host per frame and answers the live REPL ([mercs2_bridge](mercs2_bridge)) on the same VM.

The seam is **inversion of control**: the bindings never call the engine directly. The engine implements `EngineHost`, registers it via `ScriptHost::register_engine`, and the binding closures call that trait — the same shape as the original `Sys.*` C-binding table calling into the native engine. Adding an engine service means adding an `EngineHost` method; the leaf-crate accessors (`hud()`, `player_world()`, `render_state()`, …) let the leaf crate own its state so widening a namespace never re-widens the trait.

## Usage

```rust
use std::cell::RefCell;
use std::rc::Rc;
use mercs2_core::GuidMap;
use mercs2_script::{EngineHost, ScriptHost, SpawnArgs};

/// Minimal host: only these ten `EngineHost` methods have no default body.
#[derive(Default)]
struct MyHost { guids: Rc<RefCell<GuidMap>> }
impl EngineHost for MyHost {
    fn log(&mut self, _source: &str, msg: &str) { println!("[lua] {msg}"); }
    fn get_level_name(&self) -> String { "vz".into() }
    fn guid_by_name(&mut self, _name: &str) -> u64 { 0 }        // 0 → Lua nil
    fn guids(&self) -> Rc<RefCell<GuidMap>> { self.guids.clone() }
    fn object_activation_state(&self, guid: u64) -> Option<u8> {
        self.guids.borrow().state(u32::try_from(guid).ok()?)
    }
    fn pg_spawn(&mut self, _spawn: &SpawnArgs) -> Result<u64, String> {
        Ok(u64::from(self.guids.borrow_mut().mint_runtime()))
    }
    fn object_set_name(&mut self, _guid: u64, _name: &str) {}
    fn object_set_position(&mut self, _guid: u64, _pos: [f32; 3]) {}
    fn object_set_yaw(&mut self, _guid: u64, _yaw: f32) {}
    fn teleport_hero(&mut self, _pos: [f32; 3]) {}
}

// Module roots: the vendored corpus, then its stand-ins (see "The vendored corpus").
let sh = ScriptHost::new(mercs2_script::corpus::roots())?;
sh.register_engine(Rc::new(RefCell::new(MyHost::default())))?;

// The real MrxUtil.SpawnActor recipe against the real Pg.* / Object.* bindings.
let guid: mercs2_script::Guid = sh.eval(r#"
    local uGuid = Pg.GetGuidByName("HqInterior")
    if not uGuid then uGuid = Pg.Spawn("PmcHqInterior", 0, 0, 0, 0, false, true) end
    Object.SetName(uGuid, "HqInterior")
    Object.SetPosition(uGuid, 3750, 450, -3840)
    return uGuid
"#)?;

// Advance the world-load state machine's Lua side.
sh.fire_state_change("WaitForStreaming", "enter")?;
```

### Key public API

| Item | Purpose |
|---|---|
| `ScriptHost::new(roots)` / `bare()` | Build the VM. `new` indexes every `.lua` under `roots` recursively by **lowercased file stem** (first root wins on a collision); `bare()` = no module roots (bindings-only, for tests). |
| `ScriptHost::with_module_source(fetch)` | Build the VM with `import`/`inherit` taking each module's chunk from `fetch(name) -> Result<Vec<u8>, String>` — Lua source or LuaQ bytecode, e.g. the shipped scripts read out of the game's WADs. |
| `register_engine(host)` / `register_engine_reported(host)` | Install the binding tables backed by a `SharedHost`; the `_reported` form returns per-namespace `NsCoverage`. Also installs `host` as the attribution sink (below). |
| `import_module(name)` | Load + cache a module, returning its table. |
| `exec(src, name)` / `eval::<T>(src)` | Run a chunk in the globals; `eval` returns a typed result. |
| `lua()` | The raw VM (`mercs2_luac::rt::Lua`), for advanced wiring. |
| `enable_autostub(sink)` | Bring-up layer: unwired Capitalized globals resolve to logged no-op stubs; every touched name lands in `sink`. Call **after** `register_engine`. |
| `fire_state_change(state, phase)` / `fire_gui_state_change(state, action)` / `fire_object_death` / `fire_object_in_seat` | Fire the engine-driven `Event.*` handler families: `GameStateChange`, `GuiGameStateChange` (`action` `"Enter"` / `"Exit"`), `ObjectDeath`, `ObjectInSeat`. |
| `pump_events(dt)` | `Event.__pump(dt)`: advance the game clock and the `TimerRelative` handlers, and poll the `ObjectHibernation` conditions. |
| `pump_callbacks(host, dt)` | Run engine-completed callbacks: HUD movie-end callbacks, `Sound.LoadBankWithCallback` / `UnloadBankWithCallback` completions, and the `Player` boundary / PDA / satellite / disguise / join-leave callbacks. |
| `pump_widget_updates(host, dt)` / `fire_flash_now(callback, param)` | Run every awake widget's update callback; run a Flash event handler now, inside the movie action whose FSCommand sent it. |
| `poll_layer_requests()` | `Pg.__flush_layer_loads`: fire the callback of every `Pg.LoadLayer` / `ReloadLayer` / `UnloadLayer` request that has completed. |
| `live_event_handles()` | How many event handlers are registered (tooling). |
| `set_rng_seed(seed)` / `game_time()` | The VM's one RNG state and its game clock (see the determinism note). |
| `EngineHost` / `SharedHost` (`Rc<RefCell<dyn EngineHost>>`) | The IoC seam the engine implements. Required: `log`, `get_level_name`, `guid_by_name`, `guids`, `object_activation_state`, `pg_spawn`, `object_set_name`, `object_set_position`, `object_set_yaw`, `teleport_hero`; every other method has a default body. |
| `SpawnArgs` / `SpawnTemplate` | `Pg.Spawn(template, x, y, z, [yaw], …)` as read: the template by name or by handle, position, yaw in degrees, `remove_alpha_animation`, the `net` replication request, `collision_source`. |
| `Guid` (`mod guid`) | The Lua-boundary handle type — GUIDs cross into Lua as **lightuserdata**, the way retail pushes them, because ~114 shipped sites `type()`-check them. |
| `install_all`, `totals`, `coverage_json`, `NsCoverage`, `Totals` | The coverage harness. |
| `corpus` | Locates the vendored corpus: `root()`, `stubs()`, `roots()`, `skip_notice(who)`, `CORPUS_ENV`. |
| `stubs`, `docs` | The EmmyLua stub and Markdown docs generators (`generate()`, `generate_docs()`, `generate_index()`). |
| `attribution` | `call_attributed` and the `[mod-crash]` sink. |

### Generating editor stubs and binding docs — `emmylua-gen`

```text
cargo run -p mercs2_script --bin emmylua-gen [--stubs-out <dir>] [--docs-out <dir>] [--stubs-only | --docs-only]
```

Both outputs come from the same `bindings::NAMESPACES` table:

* **EmmyLua stubs** — one `---@meta` `.lua` file per engine Lua global (`Pg.lua`, `Player.lua`, …; namespaces that share a global merge into one file), plus a `.luarc.example.json` showing the `workspace.library` entry. Every function is declared `function Ns.Foo(...) end` with a doc comment carrying its corpus-call count and the retail table VA; argument types are not recorded. Default output: `output/emmylua/mercs2/` under the workspace. `--out` is an alias of `--stubs-out`.
* **Markdown pages** — one `.md` per Lua global (retail table VA, binding count, the namespaces sharing the global, one row per binding with its corpus-call count, links to the code map and the paired stub) plus an `index.md` sorted by binding count. Default output: `docs/modding/bindings/` in the parent research repo.

Unknown arguments are ignored. For writing scripts against these globals, see [Kinds-Script](Kinds-Script).

### Reports and tests

```
cargo test -p mercs2_script coverage_report      # rewrites binding_coverage.json
cargo test -p mercs2_script --test game_hooks    # rewrites hook_coverage.json
```

`tests/binding_smoke.rs` asserts every required cfunc resolves to a callable Lua function after `register_engine`; `tests/game_hooks.rs` runs real corpus hook patterns backed by a `HarnessHost` (using [mercs2_ai](mercs2_ai) so `Ai.*` hooks hit the real action ring); `tests/userdata_gates.rs` covers the lightuserdata GUID gates.

### Learn-by-breaking examples

* `cargo run -p mercs2_script --example lua_lab -- crates/mercs2_script/examples/lessons/01_the_engine_calls_you.lua` — runs an object script against a miniature engine (two objects sharing the script, both `OnActivate`s while asleep, a stream-out and back in) and prints a timeline that marks every call the engine silently dropped, with the reason, plus a scorecard. Lessons `01`–`06` in `examples/lessons/`.
* `cargo run -p mercs2_script --example mission_lab -- 01_you_forgot_the_parent` — drives the real decompiled `MrxTask` base class (`Create → Configure → Activate → … → Cleanup`) with a mission module named by module name, not path. Lessons `01`–`03` in `examples/mission_lessons/`.

## The vendored corpus

`crates/mercs2_script/corpus/` holds the decompiled Lua the shipped game runs (`unluac` on the float bytecode, 370 of 382 scripts; `mercs2-luacd/src/{resident,vz,shell}`) plus `stubs/`, this crate's stand-ins for shipped modules the decompile lacks. It lives **inside the package** so registry users get it with the dependency. `corpus::roots()` returns the corpus root first and `stubs/` second, so a real module always shadows its stand-in. `MERCS2_LUA_CORPUS` overrides the corpus root verbatim — a wrong override reports a missing corpus rather than falling back. When the corpus is absent, `root()` returns `None` and corpus-driven tests print `skip_notice` and return.

## Key concepts / gotchas

* **Single-threaded by design.** `SharedHost = Rc<RefCell<dyn EngineHost>>` — the VM and the engine live on the same thread, so nothing here is `Send`.
* **The VM runs trusted Lua.** It is created with the full 5.1 standard library including `debug`/`io`/`os` — the same set retail opened, and the corpus calls into `os.*` and `io.*`. This host runs trusted decompiled game Lua; do not point it at untrusted input.
* **Callback errors are attributed.** Native calls *into* Lua (timer callbacks, `dynamic_import` continuations, the event pump, …) go through `attribution::call_attributed`: when one throws, a `[mod-crash] <site>: <error>` line goes to `EngineHost::log_mod_crash` (default: `log("mod-crash", …)`) **before** the error propagates. The active host is a thread-local set by `register_engine`; with no host registered the call is a plain call. Attribution is to the call site (e.g. `Event.TimerRelative`, `DynamicImport.Callback`), not to a specific Shipment.
* **`Camera` spans two `luaL_Reg` tables** (`camera` `0x00b9a530` + `camera_fx` `0x00b9a7d8`). They are separate coverage keys (`Camera`, `CameraFx`) but install into the *same* Lua global, so the second table's install must **merge** into the existing global table, not overwrite it; `tests/binding_smoke.rs` fails with the list of any required binding a shared-global sibling clobbered. `Pg` is a single table (`0x00b99328`); the `0x00b99e28` table in `bindings/pg_world.rs` is the separate `Junk` global, not part of `Pg`.
* **`real` vs `stub`.** Every required cfunc is *installed and callable*. A `stub` body models a retail deliberate no-op (on retail every `Debug.*` routes to the `0x006D5640` return-0 stub) or marks a binding with no engine-backed body in this build. The `coverage_report` test asserts exact real/stub counts, so changing a body means updating them. The `Movie.{Start,Stop,Pause,Resume}` stubs are the case where retail has real bodies (`0x005C6510` / `0x005C6480` / `0x005C64B0` / `0x005C64E0`); no shipped script calls `Movie.*`.
* **Deferred two-phase `Init`.** Running a module's `Init()` eagerly would fire it while a dependency is still half-loaded (e.g. `MrxShop.Init` before `MrxFactionManager` finished). The loader queues them and flushes only when the whole import chain settles; an `Init` that itself imports appends to the same queue and is drained too.
* **`dynamic_import`'s callback order is load-bearing.** The continuation is invoked as `fCallback(unpack(tArgs), module)` — `MrxTask.Activate` drives task instantiation through `dynamic_import(sModuleName, self._ModuleLoaded, {self})`.
* **`dynamic_remove` takes two shapes.** `MrxTask.Cleanup` passes the module name; `MrxGuiCinematic.SubtitleImportCallback` passes the module table. Both are accepted.
* **`BOOTSTRAP_GLUE` runs after the bindings.** The engine's recovered Lua glue (`ASSERT = Debug.Assert`, `print = Debug.Printf`, `StringToGuid = Sys.StringToGuid`, `tostring = Sys.ToStringL`, …) aliases namespace members into `_G`, so it cannot run in `PRELUDE` — those namespaces don't exist until `install_all` has run. Each alias is guarded on its source existing.
* **`0` GUID maps to Lua `nil`.** Bindings that return a handle push `nil` for `0`, so the game's `if not uGuid` control flow stays authentic. Watch the `Is`-prefixed liars: `Object.IsPlayerControlled` returns the *controlling player's GUID* (0 = none), not a bool — 74 call sites feed it straight into `Player.SetInputEnabled`.
* **`Object.Attach` takes the parent first.** The retail order (cfunc `0x5D1060`) is `Object.Attach(parent, hardpoint, child)`, as shipped `mrxactionhijack.lua` calls it; the binding reads the hardpoint name (a string, or absent) but does not model it, returns no values (that call site reads two), and hands the host `EngineHost::object_attach(child, parent)` — note that trait method's own argument order is child first.
* **`Event.ObjectHibernation` is a polled condition, not a fired event.** `Event.__pump` tests every registered condition each tick against the host and fires the ones that hold. The arguments are `{[layer name], [guid], [phase], [detail]}`: a guid gives the entity test (`EngineHost::object_hibernation_passes` — the activation state from `object_activation_state` must equal the wanted state), a layer name alone gives the layer form (`layer_hibernation_passes` — true once the layer failed, else every entity the layer placed must pass). The wanted state is awake (2) when the phase's first letter is `a` or the phase is absent, asleep (0) for anything else — so the one `"asleep"` call site waits for **awake**, as in retail. A `detail` argument panics: the model-detail gate is not modelled. A full-userdata guid is an error.
* **Layer requests go through the `GuidMap`.** `Pg.LoadLayer` / `ReloadLayer` / `UnloadLayer` call `EngineHost::layer_request`, whose default queues the request on [mercs2_core](mercs2_core)'s `GuidMap` (`guids()`); a refused request pushes nil. The engine performs the queued requests, and `poll_layer_requests` fires each request's callback once `layer_request_status` reports it complete.
* **Front-end answers.** `Net.AutoServer` / `AutoClient` / `AutoLobby` answer false, which routes `gamebootstrap.Start()` to the shell / `LoadLevel` path instead of auto-connecting or auto-hosting; `Sys.PlayIntroMovies` answers true and `Sys.LTIGetPrecacheBypass` answers 1. The `LTILibName` video and control page calls and `LTIPauseItemChanged` go to the host's option pages (`EngineHost::options_call` / `options_item_changed`).
* **Some installed global names are labels** derived from the dominant corpus prefix (`ObjectFilter`, `Report`, `Timer`, `Fade`, `Bloom`). The `NAMESPACE` keys and `TABLE_VA`s are exact regardless.
* **`Debug.Printf` is a deliberate divergence.** Retail routes it to the `0x006D5640` return-0 stub, but the `[lua]` log stream is load-bearing, so it gets a real body. The other five `Debug.*` are faithful no-ops.
* **Deterministic by construction.** No binding reads the wall clock or the process RNG. Every `Sys` time binding (`MainTime`, `RealTime`, `*TimeStamp*`, `TimeStampGetElapsed`, `Clock`, `Time`, `Date`) reads the VM's game clock, which only `Event.__pump(dt)` advances — the same tick that counts `TimerRelative` down. `Math.randi`/`Math.randf` and the stdlib `math.random`/`math.randomseed` share one per-VM LCG state (`set_rng_seed`), so two VMs in one process never share a sequence.
* **Scaleform/GFx ActionScript-2 tables are out of scope.** The ~18 GFx method tables in the live trace belong to a separate VM the game Lua does not call directly; that VM is [mercs2_gfx](mercs2_gfx). The Lua side reaches a movie only through the `Hud` namespace's Flash-widget bindings (installed into the `_GuiInternal` global), and a movie reaches Lua through the handlers the shipped `FlashWidget:SetFlashEventHandler` registers, which `fire_flash_now` runs.

## See also

* [mercs2_luac](mercs2_luac) — the vendored Lua 5.1.5 VM and bytecode compiler this host links.
* [mercs2_engine](mercs2_engine) — implements `EngineHost` and owns the world the bindings drive.
* [mercs2_game](mercs2_game) — the runtime that pumps the host each frame.
* [mercs2_bridge](mercs2_bridge) — the live REPL that reaches the same VM.
* [Kinds-Script](Kinds-Script) — authoring Lua for a Shipment.
* [mercs2_ui](mercs2_ui), [mercs2_player](mercs2_player), [mercs2_core](mercs2_core), [mercs2_ai](mercs2_ai) — the leaf crates the binding bodies drive through the seam.
* [Architecture](Architecture) — the engine/game split and where scripting sits.
