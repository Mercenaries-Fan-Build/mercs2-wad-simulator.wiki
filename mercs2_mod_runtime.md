# mercs2_mod_runtime

The crate that builds **`m2-sdk.dll`** — "the one runtime every Mercenaries 2 mod shares in the game
process". Native mods (`.asi` plugins) link against it instead of compiling their own copy of the
shared machinery: one MinHook instance, one subscription to the game's log stream, one set of
world-load triggers, one queue into the game's shader registry, one Lua host, and per-module log
files.

**Kind:** library (`cdylib`, produces `m2-sdk.dll`) · version 0.4.0 · 32-bit Windows only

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

There is no `DllMain`: every facility initialises on its first call.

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
| `sites.rs` | finds the Lua and shader-registry code sites in the mapped game image | — |
| `stub.rs` | the one detour on the game's shared log stub, serving both the log listeners and the Lua host's tick | — |

## The exported C API

`m2-sdk.def` names the DLL `m2-sdk.dll` and exports 41 functions. Every export and every callback is
`cdecl`.

| group | exports |
|---|---|
| version | `m2_version_num`, `m2_version_string` |
| hooks | `m2_hook_init`, `m2_hook_attach` |
| INI | `m2_ini_parse`, `m2_ini_bool`, `m2_ini_int` |
| logging | `m2_log_init`, `m2_logf_mod`, `m2_log_close_mod`, `m2_module_path` |
| Lua stack reads | `m2_lua_nargs`, `m2_lua_arg_string`, `m2_lua_arg_type`, `m2_lua_arg_number`, `m2_lua_arg_bool`, `m2_lua_join_strings` |
| log stream | `m2_loghook_add_listener`, `m2_loghook_install`, `m2_loghook_set_active` |
| load triggers | `m2_loadtrigger_on_phase`, `m2_loadtrigger_install`, `m2_loadtrigger_current_phase`, `m2_loadtrigger_phase_name` |
| shader registry | `m2_shader_add_pixel`, `m2_shader_add_vertex`, `m2_shader_outcome`, `m2_shader_status_name` |
| Lua host | `m2_lua_install`, `m2_lua_last_error`, `m2_lua_add_namespace`, `m2_lua_on_state`, `m2_lua_on_tick`, `m2_lua_exec`, `m2_lua_state_ok`, `m2_lua_in_exec`, `m2_lua_raise`, `m2_lua_push_nil`, `m2_lua_push_bool`, `m2_lua_push_number`, `m2_lua_push_string` |

The headers add what is not an export: `m2_logf(...)` / `m2_log_close()` are macros that pass the
caller's own module (`M2_SELF_MODULE`, from `__ImageBase`), and `m2_abi_ok()` is an inline check
that the loaded DLL's `m2_version_num()` has the header's MAJOR and is at least the header's version.
The Windows loader binds imports by name only, so that check is how a mod built against a newer
header refuses to run on an older DLL.

## Behaviour worth knowing

**Finding the game's code.** The runtime does not use fixed addresses. `sites.rs` resolves the Lua
sites (`mercs2_formats::lua_sites`) and the shader registry's functions, pool, ShaderLevel byte and
45 family vtables (`mercs2_formats::shader_sites`) from the image Windows mapped, by byte signature
and structure. SecuROM decrypts `.text` after the image is mapped, so a Lua-site lookup retries every
50 ms for up to 30 s; `m2_lua_install` waits for it and must not be called from `DllMain`. The shader
lookup does not wait, because the shader add functions run in a mod's `DllMain`. What resolved, and
what did not, goes to `m2-sdk.log`.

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
M2_VERSION=0.4.0 cargo build --release --target i686-pc-windows-gnu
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
- `mercs2_formats` is a crates.io dependency (`mercs2_formats = "5.0"`, for the library and for the
  build script), not a path into the workspace.

The m2-sdk Shipment's `make build VERSION=x.y.z` does the same from the published crate: it fetches
the pinned `mercs2_mod_runtime` release from crates.io (checked against the index's sha256), builds it
with `--locked`, copies the DLL to `build/m2-sdk.dll`, and fails if its committed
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
  version: 0.4.0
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
    - { shipment: m2-sdk, version: "^0.4.0" }
```

`qm preflight` and `qm link` then refuse the installed set (M0204) when m2-sdk is missing or outside
the range, and order m2-sdk before the Shipments that require it. Ranges use Cargo's semver grammar,
so `^0.4.0` means `>=0.4.0, <0.5.0`.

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
- **`m2_lua_install` is never called from `DllMain`** — it waits for the game's code to decrypt. The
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
