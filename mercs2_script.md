# mercs2_script

The engine's Lua **script host**: the VM, the `import`/`inherit` module system, and the engine binding tables (`Sys.*`, `Pg.*`, `Object.*`, `Event.*`, …) that the game's Mercenaries Lua runs on top of.

**Kind:** library crate. **Maturity:** mature — a real, tested implementation the engine links; it runs the shipped 370-module corpus as authored, installs all 1092 required cfuncs, and gates coverage in CI. **Key dependencies:** [mercs2_luac](mercs2_luac) (the vendored Lua 5.1.5 VM), plus the leaf crates the bindings drive through the host seam — [mercs2_ui](mercs2_ui), [mercs2_player](mercs2_player), [mercs2_core](mercs2_core), [mercs2_formats](mercs2_formats), and [mercs2_ai](mercs2_ai) (dev-only, backing the test harness).

## What it is / why it exists

This is the **engine** side of scripting, and only that side. It provides three things:

* **The VM.** `ScriptHost` runs the game's *own* **Lua 5.1.5** — `mercs2_luac`, vendored with Pandemic's three patches including a float `lua_Number`, and built from source by the same `cc` toolchain wgpu uses (no system Lua required). Because it genuinely *is* 5.1.5, there is **no compatibility prelude**: `unpack`, `loadstring`, `table.getn`, `getfenv`/`setfenv` and friends are native. What remains of the `PRELUDE` is engine setup only — `ASSERT`, the `math.randi(n)`/`math.randi(a,b)` extension, the capitalized `Math` namespace aliased onto `math`, and the `_MODULES` registry.
* **The module system.** `import(name)` / `dynamic_import(name)` resolve a module name to a `.lua` file under the configured roots (indexed by **lowercased file stem**; first root wins), execute it in its own environment table whose metatable `__index` chains to `_G`, cache it in `_MODULES`, and bind it as a global. `inherit(base)` loads `base` and points the currently-defining module's `__index` at it. A module's parameterless `Init()` is auto-invoked by the loader, **deferred**: all modules load first, then the queued `Init`s run in load order.
* **The binding surface.** 37 engine namespaces — one `src/bindings/<ns>.rs` per `luaL_Reg` table — covering the required cfuncs the game Lua calls. Each file declares its `NAMESPACE`, `GLOBAL`, `TABLE_VA`, the full `REQUIRED` cfunc list (with per-name corpus call counts), and an `install()` that wires this build's bodies.

The crate is **asset-agnostic** — it knows nothing about Mercenaries. The game's `Mrx*` / mission / contract modules are *game* Lua and arrive from the decompiled corpus through `import`, not from here. That split is deliberate: it realizes the modernization charter's embedded-Lua goal (run migrated scripts validated against the live "Surface B" binding trace) and the engine/game separation.

Why the game's own VM and not a modern Lua? Two reasons that are not preferences:

* `mlua-sys` hardcodes `lua_Number = c_double`; this VM is built `LUA_NUMBER float`, so mlua would push 8 bytes everywhere the VM reads 4.
* Lua 5.4 cannot run the shipped corpus at all. `resident/mrxtaskjob{destroy,verify}set.lua` use the implicit vararg `arg` table — a hidden local the 5.1 VM materialises per call that no Lua-level shim can synthesise. On 5.4 those scripts throw when executed.

There is exactly **one Lua in the workspace**, shared with the bytecode compiler in [mercs2_luac](mercs2_luac). Two Lua builds in one binary would export the same unprefixed `lua_*` symbols and run one implementation's `lua_State` through the other's functions — a SIGSEGV, not a link error.

## Where it fits

Section: **Engine — core & hosts.** `mercs2_script` sits between the VM and the rest of the engine.

* **Depends on** [mercs2_luac](mercs2_luac) (the VM + `rt` re-export), and on the leaf crates its binding bodies drive: [mercs2_ui](mercs2_ui) (`Hud.*`/`Gui.*` → `WidgetTree`/`MarkerSet`), [mercs2_player](mercs2_player) (the 107 `Player.*` cfuncs → `PlayerWorld`), [mercs2_core](mercs2_core) (`Atmosphere`/`Bloom`/`Graphics`/`Fade` → `RenderSettings`, plus the `ObjectFilter`/render-state types), and [mercs2_formats](mercs2_formats) (the `pandemic_hash_m2` name hash `String.GetHash` funnels into). Dev-only, [mercs2_ai](mercs2_ai) backs the test harness so `Ai.*` hooks hit the real action ring.
* **Depended on by** the engine host [mercs2_engine](mercs2_engine), which implements the `EngineHost` trait and hands it in — so the dependency points *into* this crate, never out. [mercs2_game](mercs2_game) drives the host per frame, and [mercs2_bridge](mercs2_bridge) reaches the same VM for the live REPL.

The seam is **inversion of control**: the bindings never call the engine directly. The engine implements `EngineHost`, registers it via `ScriptHost::register_engine`, and the binding closures call that trait — the same shape as the original `Sys.*` C-binding table calling into the native engine. Adding an engine service means adding an `EngineHost` method; the many leaf-crate accessors (`hud()`, `player_world()`, `render_state()`, …) let the leaf crate own its state so widening a namespace never re-widens the trait.

## Usage

```rust
use std::cell::RefCell;
use std::rc::Rc;
use mercs2_script::{EngineHost, ScriptHost};

/// Minimal host: only these nine `EngineHost` methods have no default body.
struct MyHost;
impl EngineHost for MyHost {
    fn log(&mut self, _source: &str, msg: &str) { println!("[lua] {msg}"); }
    fn get_level_name(&self) -> String { "vz".into() }
    fn guid_by_name(&mut self, _name: &str) -> u64 { 0 }        // 0 → Lua nil
    fn pg_spawn(&mut self, _t: &str, _p: [f32; 3], _yaw: f32, _hi: bool) -> u64 { 1 }
    fn object_set_name(&mut self, _guid: u64, _name: &str) {}
    fn object_set_position(&mut self, _guid: u64, _pos: [f32; 3]) {}
    fn object_set_yaw(&mut self, _guid: u64, _yaw: f32) {}
    fn teleport_hero(&mut self, _pos: [f32; 3]) {}
    fn add_layers(&mut self, _layers: &[String]) {}
}

// Roots are the corpus dirs `import`/`inherit` resolve against.
// `ScriptHost::bare()` = no roots, bindings only.
let sh = ScriptHost::new(vec!["docs/mercs2-luacd/src".into()])?;
sh.register_engine(Rc::new(RefCell::new(MyHost)))?;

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
| `ScriptHost::new(roots)` / `bare()` | Build the VM. `bare()` = no module roots (bindings-only, for tests). |
| `register_engine(host)` / `register_engine_reported(host)` | Install the binding tables backed by a `SharedHost`; the `_reported` form returns per-namespace `NsCoverage`. |
| `import_module(name)` | Load + cache a corpus module, returning its table. |
| `exec(src, name)` / `eval::<T>(src)` | Run a chunk in the globals; `eval` returns a typed result. |
| `lua()` | The raw VM (`mercs2_luac::rt::Lua`), for advanced wiring. |
| `enable_autostub(sink)` | Bring-up layer: unwired Capitalized globals resolve to logged no-op stubs; every touched name lands in `sink`. Call **after** `register_engine`. |
| `fire_state_change` / `fire_object_hibernation` / `fire_object_death` / `fire_object_in_seat` | Fire the engine-driven `Event.*` handler families the world-load and streaming systems depend on. |
| `pump_events(dt)` / `pump_callbacks(host, dt)` / `take_streamed_layers()` / `live_event_handles()` | Per-frame pumps: advance `TimerRelative`, drain engine-completed callbacks (HUD movie-end, Player boundary/PDA/…), report streamed layers, count live handlers. |
| `EngineHost` / `SharedHost` (`Rc<RefCell<dyn EngineHost>>`) | The IoC seam the engine implements. |
| `Guid` (`mod guid`) | The Lua-boundary handle type — GUIDs cross into Lua as **lightuserdata**, the way retail pushes them, because ~114 shipped sites `type()`-check them. |
| `install_all`, `totals`, `coverage_json`, `NsCoverage`, `Totals` (re-exported from `bindings`) | The coverage harness. |

Regenerate the reports:

```
cargo test -p mercs2_script coverage_report      # rewrites binding_coverage.json
cargo test -p mercs2_script --test game_hooks    # rewrites hook_coverage.json
```

`tests/binding_smoke.rs` asserts every required cfunc resolves to a callable Lua function after `register_engine`; `tests/game_hooks.rs` runs real corpus hook patterns backed by a `HarnessHost` (using [mercs2_ai](mercs2_ai) so `Ai.*` hooks hit the real action ring).

## Key concepts / gotchas

* **Single-threaded by design.** `SharedHost = Rc<RefCell<dyn EngineHost>>` — the VM and the engine live on the same thread (the render loop is `pollster::block_on` on main), so nothing here is `Send`.
* **The VM runs trusted Lua.** It is created with the full 5.1 standard library including `debug`/`io`/`os` — the same set retail opened, and the corpus calls into all three. This host runs trusted decompiled game Lua; do not point it at untrusted input.
* **`Pg` and `Camera` each span two `luaL_Reg` tables** (`pg` `0x00b99328` + `pg_world` `0x00b99e28`; `camera` `0x00b9a530` + `camera_fx` `0x00b9a7d8`). They are separate coverage keys but install into the *same* Lua global — a later fill must **merge** into the existing table, not overwrite it. A `pg_world` install once clobbered `Pg.GetGuidByName`/`Spawn`; `tests/binding_smoke.rs` exists to name that failure immediately.
* **`stub` is not "done."** It means the engine system behind the binding isn't built yet (or the retail cfunc is genuinely stripped). Every required cfunc is *installed and callable*; the real/stub split is the honest burn-down. The `coverage_report` test asserts exact `EXPECTED_REAL`/`EXPECTED_STUB` baselines, so landing a body requires bumping them — they move in opposite directions, and `remaining` (= required − real) only ever goes **down**. The `Movie.{Start,Stop,Pause,Resume}` stubs are the one place `stub` does *not* mean "retail also does nothing" — retail has real bodies there; we simply have no movie/Bink path yet.
* **Deferred two-phase `Init`.** Running a module's `Init()` eagerly would fire it while a dependency is still half-loaded (e.g. `MrxShop.Init` before `MrxFactionManager` finished). The loader queues them and flushes only when the whole import chain settles; an `Init` that itself imports appends to the same queue and is drained too.
* **`BOOTSTRAP_GLUE` runs after the bindings.** The engine's recovered Lua glue (`ASSERT = Debug.Assert`, `print = Debug.Printf`, `StringToGuid = Sys.StringToGuid`, `tostring = Sys.ToStringL`, …) aliases namespace members into `_G`, so it cannot run in `PRELUDE` — those namespaces don't exist until `install_all` has run. Each alias is guarded on its source existing, because our surface is a subset of retail's; without the `StringToGuid` alias, `mrxguihudvehicledisguise` was the one module of 370 that failed to import.
* **`0` GUID maps to Lua `nil`.** Bindings that return a handle push `nil` for `0`, so the game's `if not uGuid` control flow stays authentic. Watch the `Is`-prefixed liars this documents: `Object.IsPlayerControlled` returns the *controlling player's GUID* (0 = none), not a bool — 74 call sites feed it straight into `Player.SetInputEnabled`.
* **Some installed global names are best-effort labels** pending a confirm-live read of the `luaL_register` registrar (`ObjectFilter`, `Report`, `Timer`, `Lti`, `Fade`, `Bloom`, `CameraFx`) — see `DEFERRED.md`. The `NAMESPACE` keys and `TABLE_VA`s are exact regardless.
* **`Debug.Printf` is a deliberate divergence.** Retail routes it to the `0x006D5640` return-0 stub, but the `[lua]` log stream is load-bearing during bring-up, so it gets a real body. The other five `Debug.*` are faithful no-ops.
* **Scaleform/GFx ActionScript-2 tables are out of scope.** The ~18 GFx method tables in the live trace belong to a separate VM the game Lua does not call directly; the harness scopes to the 35 engine namespaces the game Lua binds against.

## See also

* [mercs2_luac](mercs2_luac) — the vendored Lua 5.1.5 VM and bytecode compiler this host links.
* [mercs2_engine](mercs2_engine) — implements `EngineHost` and owns the world the bindings drive.
* [mercs2_game](mercs2_game) — the runtime that pumps the host each frame.
* [mercs2_bridge](mercs2_bridge) — the live REPL that reaches the same VM.
* [mercs2_ui](mercs2_ui), [mercs2_player](mercs2_player), [mercs2_core](mercs2_core), [mercs2_ai](mercs2_ai) — the leaf crates the binding bodies drive through the seam.
* [Architecture](Architecture) — the engine/game split and where scripting sits.
