# mercs2_luac

Compile Lua 5.1 source into the **exact** bytecode dialect the Mercenaries 2 VM loads, splice one chunk onto the end of another at the bytecode level — and run that same VM from Rust.

**Kind:** library, version 1.3.1. **Dependencies:** none at runtime; it vendors Lua 5.1.5 (patched) as C and builds it with the [`cc`](https://crates.io/crates/cc) build-dependency. Tests reach [mercs2_formats](mercs2_formats) to read a real WAD. **Feature:** `retail` builds the tests that read trees outside the repository (the retail `vz.wad`, the pristine Lua 5.1 source).

## Scope

The game does not run stock Lua 5.1. Its VM was built with `LUA_NUMBER float` — a 4-byte single-precision `lua_Number`, not the usual 8-byte double — and reads string lengths as 32-bit. A chunk from a stock `luac` therefore has the wrong header and is rejected outright. The bytes the game wants start with:

```text
1b 4c 75 61  51 00 01 04  04 04 04 00
│            │  │  │  │   │  │  │  └───────── integral flag  (0 = floating point)
│            │  │  │  │   │  │  └──────────── sizeof(lua_Number) = 4   ← float, not double
│            │  │  │  │   │  └─────────────── sizeof(Instruction) = 4
│            │  │  │  │   └────────────────── sizeof(size_t)      = 4   ← forced by the vendored lundump.c
│            │  │  │  └────────────────────── sizeof(int)         = 4
│            │  │  └───────────────────────── little-endian
│            │  └──────────────────────────── format 0
│            └─────────────────────────────── version 5.1
└──────────────────────────────────────────── "\x1bLua"
```

`compile` produces exactly that from any host — 32- or 64-bit — and **verifies the header before returning**, so a chunk in the wrong dialect can never reach a WAD.

The crate is **more than a compiler**. It also exposes the whole vendored VM: as raw FFI (`sys`) and as a safe, mlua-shaped binding (`rt`). Two builds of Lua in one binary export the same unprefixed `lua_*` symbols and put one implementation's `lua_State` through the other's functions — a SIGSEGV, not a link error. So the workspace owns **one** Lua, and the bytecode compiler and the engine's script host share it rather than each vendoring their own.

**Vendored source.** `vendor/` is upstream Lua 5.1.5 with three patches applied (from `tools/lua51-mercs2/patches/`): `luaconf.h` makes `lua_Number` a `float`; `ldump.c` dumps string lengths as `uint32_t`; `lundump.c` reads them as 4 bytes and hard-codes `sizeof(size_t) = 4` in the header. Patches (2) and (3) are what let a **64-bit** host emit bytecode the 32-bit game accepts — the `tools/lua51-mercs2` build sidesteps them by compiling with a 32-bit mingw gcc; the Rust host is x86_64, so the patches are load-bearing here.

## Usage

### Compiling to LuaQ

```rust
use mercs2_luac::{compile, CompileError};

// `chunk_name` is what the VM reports in a traceback — pass the script's real
// name (no `@`, no `.lua`) so a mod author's error points somewhere useful.
match compile(source, "wifpmcinterior") {
    Ok(bytes) => {
        // bytes[..12] == mercs2_luac::MERCS2_LUAQ_HEADER, guaranteed.
        // Hand it to mercs2_formats::scripts_block::ScriptsBlock::replace_lua.
    }
    Err(CompileError::Syntax(msg)) => { /* Lua's own message: chunk name + line number */ }
    Err(CompileError::Header { got, want }) => { /* the vendored Lua lost a Mercs2 patch */ }
    Err(CompileError::Internal(msg)) => { /* no Lua state, NUL in the chunk name, lua_dump failed, the VM refused a chunk */ }
}
```

`compile` returns a typed `CompileError` with three variants, which a caller treats differently: `Syntax` is the author's to fix (surface it), `Header` means this toolchain lost one of its Mercs2 patches, and `Internal` means the compiler could not run or produced a chunk the VM refuses. `CompileError` implements `Display` and `std::error::Error`.

`check_header(chunk)` is the same 12-byte check `compile` runs on every chunk it returns. It is public so a caller that writes bytecode out and reads it back (`qm compile-lua --out-dir`) checks the bytes on disk with the same rule. `MERCS2_LUAQ_HEADER` is the 12-byte constant both check against.

`check_loads(chunk)` loads a binary chunk on the game's VM — which runs Lua's bytecode verifier over it — without running it, and returns `CompileError::Internal` naming the VM's refusal.

The bundled example writes a chunk to disk for diffing against the reference `luac.exe`:

```text
cargo run -p mercs2_luac --example golden -- in.lua out.luac
```

### Appending one chunk to another (`splice`)

`splice::append_chunk(base, appended, name)` runs `appended` at the end of `base`, both whole chunks in the game's dialect, without touching `base`'s code. It is the route for a script whose source cannot be recompiled: unluac decompiles a stripped chunk's control flow to `goto`, which Lua 5.1 refuses. The appended chunk's main function becomes a new child of the base's, and two instructions run it just before the base's final `RETURN`:

```text
CLOSURE  r, child
CALL     r, 1, 1
```

- `r` is one past the base's stack, so no live register moves; a base whose main function already uses the whole stack (`MAXSTACK` 250) is refused.
- `OP_CLOSURE` gives the closure its creator's environment, so the appended code sees the module the base runs in.
- The instructions go in at the index of the `RETURN`, so a jump to that `RETURN` runs the appended code too; an early `return` skips it, as it skips source written after it.
- The base's locals are out of reach: a name the appended code uses that the base holds in a local resolves as a global.
- A stripped `base` has no source name and takes `name`, because a script container's own name must equal its chunk's.
- Every chunk it makes passes `check_loads` before it is returned.

The [mercs2_quartermaster](mercs2_quartermaster) linker splices Shipment Lua onto a retail script this way and hands the result to `mercs2_formats::scripts_block::ScriptsBlock::append_lua`.

### Running the VM from Rust (`rt`)

The `rt` module's API mirrors mlua's shape so the script host ports by changing imports, not logic:

```rust
use mercs2_luac::rt::Lua;

let lua = Lua::new()?;                       // full 5.1 stdlib (incl. debug/io/os)
let globals = lua.globals();
globals.set("answer", 42.0)?;                // Table::get / set honour metatables

let f = lua.create_function(|_, (a, b): (f32, f32)| Ok(a + b))?;
globals.set("add", f)?;

// luaL_loadbuffer dispatches on the "\x1bLua" signature, so `load` takes
// either Lua text OR a precompiled LuaQ chunk — the same 32-bit/float chunks
// retail shipped in scripts_vz load directly, because our lundump reads them.
let n: f32 = lua.load("return add(answer, 1)").eval()?;
```

Key public surface: `Lua` (cheap to clone; the state closes when the last handle drops), `Table`, `Function`, `LuaString`, `Value`, `LightUserData`; the conversion traits `FromLua`/`IntoLua` and `FromLuaMulti`/`IntoLuaMulti` with `MultiValue`/`Variadic`; `Chunk` (the `load`/`set_name`/`set_environment`/`exec`/`call`/`eval` builder); and the typed `Error` enum. `sys` under it is the raw, entirely-`unsafe` FFI transcribed from the vendored headers.

## Traps

- **There is no integer.** Lua 5.1 has a single numeric type and this build makes it `f32`. `Value` has no `Integer` variant — port matches to `Value::Number`. `lua_Integer` converts *through* `lua_Number`, so it is **not** a 64-bit channel: anything above 2^24 silently loses precision. **Handles (the engine's GUIDs) must travel as `LightUserData`** (lightuserdata, tag 2), which is lossless for a full pointer — never through `lua_pushinteger`.
- **The chunk name is stored verbatim in the header.** Retail used the **bare script name** — no `@` prefix, no `.lua`. This is not cosmetic: passing `@name.lua` shifts every chunk by a constant 5 bytes. `ScriptsBlock::add_script` also expects the chunk to be compiled with the bare lowercase script name.
- **`longjmp` does not run Rust destructors.** Lua 5.1 raises errors by unwinding with `longjmp`. Any Rust frame holding a `Drop` value must not be live across a call that can raise — every `luaL_*check*`, `lua_error`, `lua_call`, a `lua_gettable` with a metamethod, allocation under memory pressure. Route fallible calls through `lua_pcall`; the `rt` layer's raising paths drop their Rust values *before* they jump.
- **Every FFI declaration is `extern "C-unwind"`, not `extern "C"` — and this is not stylistic.** Plain `extern "C"` **aborts the process** on Windows. `longjmp` on MSVC is an SEH *forced unwind* that walks frames; Rust marks `extern "C"` frames `nounwind`, which plants an abort shim on that walk, so a binding that merely returned `Err` died with `panic in a function that cannot unwind` / `STATUS_STACK_BUFFER_OVERRUN`. `C-unwind` (RFC 2945) is the ABI that lets the foreign (forced) unwind pass through.
- **Panics must not unwind into C.** The `rt` callback trampoline and the `__gc` hook wrap all Rust work in `catch_unwind` and convert a panic into a Lua error.
- **A bad input can take the process down with SIGSEGV**, not an `Err` — the compiler is vendored C. Tooling that batch-compiles should log each file's name *before* the call so the last line printed identifies the culprit.
- **Stack balance is asserted in debug builds.** A layer that leaks one stack slot per call passes every unit test and then dies hours into a session with `stack overflow`; `rt`'s `Balance` guard checks each entry point restores the stack, and compiles to nothing in release.
- **`luaL_openlibs` opens `debug`, `io` and `os` on purpose** — the host runs trusted decompiled game Lua, and the corpus itself calls `os.*` and `io.*`. The 5.1 module-environment primitive `lua_setfenv` is available (via `Chunk::set_environment`) — the real thing the original engine's `_SYS._IMPORT` used, not a 5.4 `_ENV` shim. Deliberately absent: coroutines, user-facing userdata, async, `RegistryKey` — the host uses none and the corpus contains zero `coroutine.*`/`debug.*` call sites.
- **A splice keeps the base's line records consistent.** `append_chunk` gives the two inserted instructions the line of the moved `RETURN`, and extends to it any local whose scope reached that `RETURN`; a base whose line-record count disagrees with its instruction count is refused as malformed.

## Verification

- `tests/parity.rs` (hermetic) compiles the vendored decompiled corpus and checks every chunk carries the game's dialect header.
- `tests/parity_retail.rs` (`retail`) compiles each corpus script against the bytecode in the retail `scripts_vz` block and fails unless more than 90% of the scripts present in the block compile; a companion test proves, on `allcon001`, that every byte where our chunk differs from retail's lies inside line-number debug info (the corpus is decompiled, so `unluac`'s line breaks differ from the original author's).
- `tests/line_map_retail.rs` (`retail`) pairs every corpus file with the shipped script it was decompiled from in `vz.wad` and `shell.wad` and builds its `mercs2_formats::lua_linemap::LineMap`, failing on every file that pairs with no script and every function that does not map.
- `tests/retail_bytecode.rs` (hermetic) round-trips this compiler's output through this runtime; `tests/retail_bytecode_retail.rs` (`retail`) loads the chunks retail shipped.
- `tests/vendor_integrity.rs` (hermetic) reads `vendor/` alone: the three patched files carry each documented change, and `LUA_COMPAT_VARARG` is on.
- `tests/vendor_upstream_retail.rs` (`retail`) checks every file the patches do not touch is byte-identical to the pristine Lua 5.1 tree named by the `lua51_src_dir` key of the repo-root `.mercs2-local.toml` (modulo line endings); a missing config or key fails the test naming the key.
- The `sys` unit tests pin the fact the whole crate turns on: `size_of::<lua_Number>() == 4`. The `splice` unit tests run spliced chunks on this VM.

```sh
cargo test -p mercs2_luac          # hermetic tests
cargo xtask retail-test            # adds the retail-WAD and upstream-tree tests (the `retail` feature)
```

## Seams

- **Downstream of the compiler.** Feed `compile` output to `mercs2_formats::scripts_block::ScriptsBlock::replace_lua` (edit an existing script) or `ScriptsBlock::add_script` (a new one), and `append_chunk` output to `ScriptsBlock::append_lua`; `extract_lua` reads chunks back. `replace_lua` and `add_script` rebuild the script container with its `INFO` and `DEPS` derived from the bytecode (`mercs2_formats::script_meta`).
- **The script host.** [mercs2_script](mercs2_script) runs *this* crate's VM as the engine's script host, and `mercs2_engine/tests/one_lua.rs` links the runtime and the compiler side by side to keep the workspace at one Lua. [mercs2_quartermaster](mercs2_quartermaster), [mercs2_workshop](mercs2_workshop), [mercs2_engine](mercs2_engine) and [mercs2_probe](mercs2_probe) also depend on it.

## See also

- [mercs2_formats](mercs2_formats) — owns the `scripts_vz` `ScriptsBlock` (`replace_lua` / `append_lua` / `add_script` / `extract_lua`), `script_meta`, and `lua_linemap`, which consume and produce LuaQ chunks
- [mercs2_script](mercs2_script) — the engine's script host, running this crate's VM
- [mercs2_quartermaster](mercs2_quartermaster) — the linker that splices Shipment Lua onto retail scripts
- [mercs2_mesh](mercs2_mesh), [ucfx_byteswap](ucfx_byteswap) — sibling Formats & Codecs crates
- [Kinds-Script](Kinds-Script) — the Shipment kinds that compile Lua into a script container
- [Shipment-Authoring](Shipment-Authoring), [Quartermaster-Workflow](Quartermaster-Workflow) — where recompiled Lua enters a shipment
