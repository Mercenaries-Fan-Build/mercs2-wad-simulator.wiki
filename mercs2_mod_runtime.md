# mercs2_mod_runtime

The crate that builds **`m2-sdk.dll`** — "the one runtime every Mercenaries 2 mod shares in the game
process". Native mods (`.asi` plugins) link against it instead of compiling their own copy of the
shared machinery: one MinHook instance, one subscription to the game's log stream, one set of
world-load triggers, one queue into the game's shader registry, one Lua host with its debugger, the
game's render sites, and per-module log files.

**Kind:** library (`cdylib`, produces `m2-sdk.dll`) · Rust edition 2024 · 32-bit Windows only

## What it is

`m2-sdk.dll` is loaded into `Mercenaries2.exe` as a load-time import of every `.asi` that links it.
Its crate doc states the reason it is one DLL rather than a static library: it "owns the process-wide
state that only works as a single instance: MinHook, the log-stream subscription, the load ladder,
the shader queue, the Lua host (detours, captured states, namespaces, the chunk executor) and the
per-module log files."

The C ABI — the headers mods `#include` — lives in the **m2-sdk Shipment** repository
(`Mercenaries-Fan-Build/mercs2-sdk`), under `m2/`. This crate is the implementation behind those
headers; the Shipment repository holds the headers, `sdk.mk`, the tests, the release, and the
`manifest.yaml` that installs the DLL.

There is no `DllMain`: every facility initialises on its first call. The DLL keeps its thread
notifications, because the Rust runtime's thread-local destructors run on them (`lib.rs`).

## The pieces

| module | facility | header |
|---|---|---|
| `version.rs` | `m2_version_num` (MAJOR·10000 + MINOR·100 + PATCH) and `m2_version_string`, baked from `M2_VERSION` at build time | `m2_version.h` |
| `hook.rs` | `m2_hook_init` / `m2_hook_attach` over the one MinHook instance in the process; an already-initialised MinHook counts as success | `m2_hook.h` |
| `ini.rs` | `m2_ini_parse` (callback per `key = value`; files up to 1 MiB), `m2_ini_bool`, `m2_ini_int` | `m2_ini.h` |
| `log.rs` | per-module logs: `m2_log_init(module)` opens `<module>.log` next to the module, keyed by its `HMODULE` (up to 32 modules); `m2_logf_mod`, `m2_log_close_mod`, `m2_module_path` | `m2_log.h` |
| `rt_log.rs` | the runtime's own `m2-sdk.log` beside the DLL: what it resolved, hooked and refused | — |
| `loghook.rs` | one log-stream subscription fanned out to up to 16 listeners; `m2_loghook_add_listener`, `m2_loghook_set_active`, `m2_loghook_install` | `m2_loghook.h` |
| `loadtrigger.rs` | callbacks fired once when the world load first reaches a phase of the load ladder (up to 32 triggers); `m2_loadtrigger_on_phase`, `_install`, `_current_phase`, `_phase_name` | `m2_loadtrigger.h` |
| `shader.rs` | the shader registry: queue new pixel / vertex shaders from `DllMain` and register them after the game's own; `m2_shader_add_pixel`, `_add_vertex`, `_outcome`, `_status_name` | `m2_shader.h` |
| `lua_host.rs` | the Lua host: namespaces added to every Lua state, state and tick callbacks, a chunk executor, and push/raise helpers for Lua C functions | `m2_lua.h` |
| `luastack.rs` | argument reads off a Lua C function's stack, every read guarded by `VirtualQuery` | `m2_luastack.h` |
| `debug.rs` | the retail host of the Lua debugger (`mercs2_formats::lua_debug`): installs the Lua hook, detours `luaU_undump` and `luaD_poscall`, carries requests to the game thread, blocks it while paused; `m2_lua_debug_*` | `m2_lua_debug.h` |
| `live.rs` | the read-only `M2Live` Lua namespace, registered when the Lua host installs | — |
| `render.rs` | the game's render sites a fix detours or writes (billboard trees, display modes), plus the display-mode filter and picker; `m2_render_*` | `m2_render.h` |
| `sites.rs` | finds the Lua, debugger, shader-registry, tree and display-mode code sites in the mapped game image | — |
| `stub.rs` | the one detour on the game's shared log stub, serving both the log listeners and the Lua host's tick | — |

## The exported C API

`m2-sdk.def` names the DLL `m2-sdk.dll` and exports 57 functions. Every export and every callback is
`cdecl`.

| group | exports |
|---|---|
| version | `m2_version_num`, `m2_version_string` |
| hooks | `m2_hook_init`, `m2_hook_attach` |
| INI | `m2_ini_parse`, `m2_ini_bool`, `m2_ini_int` |
| logging | `m2_log_init`, `m2_logf_mod`, `m2_log_close_mod`, `m2_module_path` |
| Lua stack reads | `m2_lua_nargs`, `m2_lua_arg_string`, `m2_lua_arg_type`, `m2_lua_arg_number`, `m2_lua_arg_bool`, `m2_lua_arg_object`, `m2_lua_join_strings` |
| log stream | `m2_loghook_add_listener`, `m2_loghook_install`, `m2_loghook_set_active` |
| load triggers | `m2_loadtrigger_on_phase`, `m2_loadtrigger_install`, `m2_loadtrigger_current_phase`, `m2_loadtrigger_phase_name` |
| shader registry | `m2_shader_add_pixel`, `m2_shader_add_vertex`, `m2_shader_outcome`, `m2_shader_status_name` |
| Lua host | `m2_lua_install`, `m2_lua_last_error`, `m2_lua_add_namespace`, `m2_lua_on_state`, `m2_lua_on_tick`, `m2_lua_exec`, `m2_lua_state_ok`, `m2_lua_in_exec`, `m2_lua_raise`, `m2_lua_push_nil`, `m2_lua_push_bool`, `m2_lua_push_number`, `m2_lua_push_string`, `m2_lua_ref`, `m2_lua_unref`, `m2_lua_push_ref`, `m2_lua_pcall`, `m2_lua_pop` |
| Lua debugger | `m2_lua_debug_set_sink`, `m2_lua_debug_on_paused`, `m2_lua_debug_paused`, `m2_lua_debug_request`, `m2_lua_debug_disconnected` |
| render sites | `m2_render_tree_sites`, `m2_render_display_mode_sites`, `m2_render_display_mode_filter`, `m2_render_pick_display_mode`, `m2_render_last_error` |

The headers add what is not an export: `m2_logf(...)` / `m2_log_close()` are macros that pass the
caller's own module (`M2_SELF_MODULE`, from `__ImageBase`), and `m2_abi_ok()` is an inline check
that the loaded DLL's `m2_version_num()` has the header's MAJOR and is at least the header's version.
The Windows loader binds imports by name only, so that check is how a mod built against a newer
header refuses to run on an older DLL.

## Behaviour worth knowing

**Finding the game's code.** The runtime does not use fixed addresses. `sites.rs` resolves the Lua
sites (`mercs2_formats::lua_sites`) and the shader registry's functions, pool, ShaderLevel byte and
45 family vtables (`mercs2_formats::shader_sites`) from the image Windows mapped, by byte signature
and structure; the debugger's `luaU_undump` / `luaD_poscall` sites (`lua_sites::resolve_debug`), the
billboard-tree render sites (`mercs2_formats::tree_sites`) and the display-mode sites
(`mercs2_formats::display_mode_sites`) the same way. SecuROM decrypts `.text` after the image is
mapped, so the Lua-, tree- and display-mode-site lookups retry every 50 ms for up to 30 s;
`m2_lua_install`, `m2_render_tree_sites` and `m2_render_display_mode_sites` wait for them and must not
be called from `DllMain`. The shader lookup does not wait, because the shader add functions run in a
mod's `DllMain`. What resolved, and what did not, goes to `m2-sdk.log`.

**The log stream.** `m2_loghook_install` subscribes to `pmc_bb.dll`'s in-process stream when
`pmc_bb` exports `pmc_log_subscribe`. Otherwise it detours the game's shared log stub — the no-op
function Lua `print`, `Debug.Printf` and the stripped subsystem loggers all call — and chains to
whatever detour was there first. `pmc_blackbox.log` is not a source. A paused listener receives no
lines, and with every listener paused the stub detour does not join the line at all.

**Load triggers.** `m2_loadtrigger_*` matches the log stream against the world-load ladder — 21
phases, the same table [loadprobe](loadprobe) scores logs with, reached through
`mercs2_formats::load_ladder`. A trigger registered for a phase the load already passed fires at
once; every trigger fires exactly once, on whichever thread gets there first. Once the ladder's last
phase is reached the trigger listener pauses itself. The build writes the ladder's C header,
`load_ladder.gen.h` (`M2_LADDER_COUNT`, `M2_PHASE_ENTERED_WORLD_IDX`, `M2_PHASE_REACHED_WORLD_IDX`),
beside the import library.

**Shader registry.** The first `m2_shader_add_*` call checks that the game has not started building
its registry and installs a MinHook detour on the registry builder (`FUN_0084f130`). The detour runs
the game's own registration first, then registers every queued entry through the same engine call
retail uses (`FUN_0085ac90`). Each entry registers or fails on its own; its result is read back with
`m2_shader_outcome`, and a failed entry writes one line to the log of the module that queued it.
Pixel entries carry four light classes (plain, `_pl`, `_sl`, `_pl_sl`); classes 1–3 register only
when the game's ShaderLevel byte is non-zero, as retail does.

**Lua host.** `m2_lua_add_namespace` adds a global table of C functions to every Lua state the game
creates (before its scripts run) and every state a script runs on — up to 32 namespaces and 256
functions. `m2_lua_on_state` and `m2_lua_on_tick` take up to 16 callbacks each, called on the game
thread. `m2_lua_exec` runs a chunk shorter than 1 MiB (`MAX_CHUNK`) with the game's own `luaB_loadstring` / `luaB_pcall`
and writes one result line (`[ok]\t…`, `[runtime] …`, `[compile] "…"`, `[bridge] …`); it returns
0 ok, 1 compile error, 2 runtime error, 3 not run.

Besides the detours on the game's Lua code, `m2_lua_install` detours the game's per-frame step
(`Site::FrameStep`, RunFrame), so the tick also runs once a frame on the script host's state while no
Lua runs on it, independent of the game's Lua reaching a detour. A tick never runs on a null state
(the log stub's non-Lua callers pass 0). `m2_lua_state_ok` logs each kind of rejection once to
`m2-sdk.log`. `m2_lua_last_error` and `m2_render_last_error` keep their message per thread: another
thread's failure never replaces it.

**`m2_lua_arg_object`** reads an object argument as the game's own bindings do (PC v1.1
`FUN_0059FF40`, `mercs2_formats::lua_stack::arg_object`): a light userdata's value (the object's guid),
or a full userdata's payload address; 0 for any other type.

**`M2Live`.** `m2_lua_install` adds a read-only `M2Live` namespace (`live.rs`; the reads are
`mercs2_formats::live_reads`): `M2Live.CameraEye(camera)` (`camera` is `Player.GetCamera`'s value →
`x, y, z`), `M2Live.Residency()` (registered records, resident blocks), `M2Live.AssetStatus("name:type,…")`
(hexadecimal; `"status:refs,…"` in order, `-` for an absent asset), and `M2Live.Ticks()` (the Lua host's
ticks with a state, with none, and from the frame). A read that cannot be made raises a Lua error naming
why; it never returns zero.

**Lua debugger.** `debug.rs` is the retail host of `mercs2_formats::lua_debug`: what to report, when to
pause and what each request does are decided there (`lua_debug::session`, `::retail`, `::host`); this
module installs the hook and moves work between threads. A transport (the lua-bridge Shipment)
registers the one sink every event and answer goes through (`m2_lua_debug_set_sink`, one per
process), queues each client's `debug.*` JSON request (`m2_lua_debug_request`; 0 with the reason in
`m2_lua_last_error` when the frame is not a debug request), and reports a closed
client (`m2_lua_debug_disconnected`, which removes the hook and resumes a paused game if that client
held the debugger). Requests run on the game thread from the Lua host's tick, or from the pause loop.

- The hook is written into each captured `lua_State` at the fields `luaV_execute` and `luaD_callhook`
  read (`hookmask` +0x36, `basehookcount` +0x38, `hookcount` +0x3C, `hook` +0x40), with call | return,
  plus a count of 1 only while the running frame raises line events. Nothing is reported while an
  `m2_lua_exec` chunk runs. A state the game rebuilds at the same address carries no hook, so every
  tick puts it back while a client is attached.
- `luaU_undump` is detoured to stamp every chunk the game loads, and `luaD_poscall` to read an engine
  binding's results. Engine binding names come from the running executable's namespaced `luaL_Reg`
  rows (`mercs2_exemap::luareg`); the build reported in `debug.host` includes the executable's sha256
  (`sha2`).
- Pausing blocks the game thread inside the hook. A topmost notice window on its own thread says where
  it stopped and how to resume (its Continue button, or F8) without taking focus, and the game window's
  title says the same. While paused, the callbacks given to `m2_lua_debug_on_paused` run on the game
  thread over and over, so queued chunks still run; `m2_lua_debug_paused` is 1 meanwhile.
- The sink is called with the debugger's lock held: it must only queue the frame, never call back into
  `m2_lua_debug_*`.

**Render sites.** `m2_render_tree_sites(&m2_tree_sites)` fills the billboard-tree render loops' sites
(Z-prepass and shadow loops, the identity matrix, the matrix copy, the world-matrix index, draw-record,
batch count, matrix counter and table). `m2_render_display_mode_sites(&m2_display_mode_sites)` fills the
display-mode sites (the mode-list refresh test with its skip and keep targets, the loop index's
location, the mode search and fallback calls, `SetMode`, the pending state, the four settings fields,
and the device's list / count / adapter offsets). The caller sets each struct's `size` field; a size
below the struct's first release is refused. `m2_render_display_mode_filter` assembles replacement code
for a chosen address that drops modes above a refresh rate or enumeration index and keeps the rest
without the aspect test, plus the 9-byte patch that jumps there from the refresh test.
`m2_render_pick_display_mode` picks, from the game's 8-byte mode records, the requested resolution or
else the desktop's, each at the refresh rate closest to 60 Hz, and returns its position (−1 when
neither is listed). The two site calls return 0 and the filter returns 0 on failure, with
`m2_render_last_error` set; the filter also fails when the display-mode sites have not resolved yet.

## Building it

The crate is its **own workspace**, excluded from the wad_simulator workspace (`exclude =
["crates/mercs2_mod_runtime"]` — "m2-sdk.dll builds for i686-pc-windows-gnu only"), so the
workspace-wide host builds and tests never see it. Both `build.rs` and `lib.rs` refuse any target but
32-bit Windows.

Build it from the crate directory, where `rust-toolchain.toml` (rustc 1.94.1 with the
`i686-pc-windows-gnu` target) and `.cargo/config.toml` (the `i686-w64-mingw32-gcc` linker) apply:

```sh
cd crates/mercs2_mod_runtime
bash scripts/fetch_mingw_libs.sh          # once per rustc: the rust-mingw libraries, sha256-checked
M2_VERSION=<MAJOR.MINOR.PATCH> cargo build --release --target i686-pc-windows-gnu
# -> target/i686-pc-windows-gnu/release/mercs2_mod_runtime.dll  (the DLL named m2-sdk.dll by m2-sdk.def)
```

- `scripts/fetch_mingw_libs.sh` downloads the `rust-mingw` component matching the active `rustc`
  from static.rust-lang.org, verifies it against the published sha256, and places its libraries in
  `toolchain/i686-mingw/` with a `VERSION` stamp. `build.rs` refuses to build when that stamp names
  another `rustc`. Linking against these rather than the host MinGW's libraries keeps the DLL on
  `msvcrt.dll`.
- `M2_VERSION` (`MAJOR.MINOR.PATCH`, MINOR and PATCH under 100) is the version the DLL reports; a
  build without it reports 0.0.0.
- `M2_IMPLIB` names where the import library `libm2-sdk.dll.a` is written (default: the build's
  `OUT_DIR`); `load_ladder.gen.h` is written beside it.
- MinHook is compiled in from the 32-bit sources vendored under `minhook/` (with its own licence).
- Its workspace dependencies come from crates.io, not paths into the workspace: `mercs2_formats =
  "6.0.4"` (the library and the build script; 6.0.4 carries `mod_runtime::namespace_add_refused`)
  and `mercs2_exemap = "1.1"` (the debugger's binding names, `luareg`). `sha2` hashes the running
  executable for the debugger; `windows-sys` adds the GDI, keyboard-and-mouse and windows-and-messaging
  features the pause notice uses.

The m2-sdk Shipment's `make build VERSION=x.y.z` does the same from the published crate: it fetches
the `mercs2_mod_runtime` release its Makefile pins (`RUNTIME_VERSION`) from crates.io (checked against
the index's sha256), builds it with `--locked`, copies the DLL to `build/m2-sdk.dll`, and fails if its committed
`m2/load_ladder.gen.h` differs from the one the build wrote.

## Host-testable logic in mercs2_formats

Everything the DLL does that needs no Windows lives in [mercs2_formats](mercs2_formats), where it is
tested on any host; the DLL supplies only the process memory, the hooks and the engine calls:

| `mercs2_formats` module | what it holds |
|---|---|
| `ini` | the INI rules behind `m2_ini_*` (`;` / `#` comments, `[section]` lines skipped, split on the first `=`) |
| `lua_stack` | Lua 5.1 stack reads behind `m2_lua_nargs` / `m2_lua_arg_*` / `m2_lua_join_strings`, over a `Mem` trait the DLL backs with `VirtualQuery` |
| `lua_exec` | the result-line format and stack layout of `m2_lua_exec` (`MAX_CHUNK` = 1 MiB) |
| `lua_sites` | finding the Lua host's code sites in the game image without per-build addresses |
| `shader_registry` | the family table, call-time validation, the queue, the admission decision and per-name outcomes |
| `shader_sites` | finding the shader registry's functions and data in the game image |
| `load_ladder` | loadprobe's `phases::LADDER` and the generated `load_ladder.gen.h` text |
| `exe_image` | PE section headers, from a file or from the mapped image |
| `lua_debug` | the debug protocol, session, retail hook policy and request handling behind `m2_lua_debug_*` |
| `live_reads` | the reads behind `M2Live` |
| `tree_sites` | finding the billboard-tree render sites |
| `display_mode`, `display_mode_sites` | the mode-record pick and finding the display-mode sites, the filter code and its patch |
| `mod_runtime` | `LastError`, the per-thread last-error slot behind `m2_lua_last_error` / `m2_render_last_error` |

## Depending on it from a Shipment

Players get the DLL from the **m2-sdk Shipment**, whose one contribution is an
[add_runtime_dll](Kinds-Code-and-Runtime#add_runtime_dll) that places `m2-sdk.dll` in the game
root — where Windows looks first for the DLLs a plugin imports by name. `add_runtime_dll` requires
the file to be named `<shipment.name>.dll`, so only the Shipment named `m2-sdk` can ship
`m2-sdk.dll`. Its manifest:

```yaml
format: 2
shipment:
  name: m2-sdk
  version: <MAJOR.MINOR.PATCH>
  target: retail
load:
  provides: [shader-registry]
contributions:
  - kind: add_runtime_dll
    dll: src/m2-sdk.dll
```

A Shipment whose `.asi` links `m2-sdk.dll` does not ship its own copy; it requires the Shipment:

```yaml
load:
  requires:
    - { shipment: m2-sdk, version: "^0.6.1" }
```

`qm preflight` and `qm link` then refuse the installed set (M0204) when m2-sdk is missing or outside
the range, and order m2-sdk before the Shipments that require it. Ranges use Cargo's semver grammar,
so `^0.6.1` means `>=0.6.1, <0.7.0`.

### Capabilities

`load.provides` tokens are free-form strings, and `load.requires: [{ capability: <token> }]` is
satisfied by any Shipment in the set that provides the token. The one token the Quartermaster itself
names is **`shader-registry`** (`shader::CAPABILITY`), which the m2-sdk Shipment provides: a Shipment
with an [add_shader](Kinds-Shaders-and-FX#add_shader) contribution must declare

```yaml
load:
  requires:
    - { capability: shader-registry }
```

or lint reports **M0231**. Its `.asi` registers the shaders at runtime through `m2_shader_add_*`,
using the tables `qm build` writes to `<shipment>.shaders.h`.

## Notes / gotchas

- **The DLL is a load-time dependency.** If `m2-sdk.dll` is missing or the wrong architecture, a mod
  that imports it does not load at all — `LoadLibrary` fails before any of its code runs, so the mod
  cannot report it.
- **Call `m2_abi_ok()` in `DllMain`** and refuse to load when it fails; a mismatched signature
  otherwise corrupts the stack with no diagnostic.
- **Registration is lock-free on purpose.** Listener, trigger and callback slots are claimed with
  atomics because mods register from `DllMain`, under the loader lock.
- **`m2_lua_install`, `m2_render_tree_sites` and `m2_render_display_mode_sites` are never called
  from `DllMain`** — they wait for the game's code to decrypt. The
  `m2_shader_add_*` functions are called *only* from `DllMain`, before the renderer builds its
  registry; after that they return `M2_SHADER_ERR_TOO_LATE`.
- **Shader name and sho strings must live for the process**: they are read when the registry is
  built, after `DllMain` returns.

## See also

- [mercs2_formats](mercs2_formats) — the host-testable logic behind every export
- [loadprobe](loadprobe) — the world-load ladder the load triggers share
- [Kinds-Code-and-Runtime](Kinds-Code-and-Runtime) — `add_runtime_dll`, `native_hook`, `place_file`
- [Kinds-Shaders-and-FX](Kinds-Shaders-and-FX) — `add_shader` and the `shader-registry` capability
- [Shipment-Authoring](Shipment-Authoring) — `load.requires` and `load.provides`
- [mercs2_quartermaster](mercs2_quartermaster) — the tool that builds and links Shipments
