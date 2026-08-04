# mercs2_luac

Compile Lua 5.1 source into the **exact** bytecode dialect the Mercenaries 2 VM loads — and run that same VM from Rust.

**Kind:** library. **Maturity:** mature — a real, verified implementation: the compiler is proven byte-for-byte against the bytecode retail actually shipped, and the crate is the workspace's single Lua, driven by both the bytecode toolchain and the engine's script host. **Key dependencies:** none at runtime; it vendors Lua 5.1.5 (patched) as C and builds it with the [`cc`](https://crates.io/crates/cc) build-dependency. Tests reach [mercs2_formats](mercs2_formats) to diff against a real WAD.

## What it is / why it exists

The game does not run stock Lua 5.1. Its VM was built with `LUA_NUMBER float` — a 4-byte single-precision `lua_Number`, not the usual 8-byte double — and reads string lengths as 32-bit. A chunk from a stock `luac` therefore has the wrong header and is rejected outright. The bytes the game wants start with:

```text
1b 4c 75 61  51 00 01 04  04 04 04 00
│           │  │  │  │  │  │  │  └─ integral flag  (0 = floating point)
│           │  │  │  │  │  └──────── sizeof(lua_Number) = 4   ← float, not double
│           │  │  │  │  └─────────── sizeof(Instruction) = 4
│           │  │  │  └────────────── sizeof(size_t)      = 4   ← forced by the vendored lundump.c
│           │  │  └───────────────── sizeof(int)         = 4
│           │  └──────────────────── little-endian
│           └─────────────────────── version 5.1, format 0
└─────────────────────────────────── "\x1bLua"
```

`compile` produces exactly that from any host — 32- or 64-bit — and **verifies the header before returning**, so a chunk in the wrong dialect can never reach a WAD.

The crate is **more than a compiler**. It also exposes the whole vendored VM: as raw FFI ([`sys`]) and as a safe, mlua-shaped binding ([`rt`]). This is deliberate, and it is why the crate exists instead of a dependency. Two builds of Lua in one binary export the same unprefixed `lua_*` symbols and put one implementation's `lua_State` through the other's functions — a SIGSEGV, not a link error. So the workspace owns **one** Lua, and the bytecode compiler and the engine's script host share it rather than each vendoring their own.

## Where it fits

This is a **Formats & Codecs** crate: it owns the on-disk LuaQ bytecode format the `scripts_vz` block carries, and the VM that reads and writes it.

- **Vendored source.** `vendor/` is upstream Lua 5.1.5 with three patches applied (from `tools/lua51-mercs2/patches/`): `luaconf.h` makes `lua_Number` a `float`; `ldump.c` dumps string lengths as `uint32_t`; `lundump.c` reads them as 4 bytes and hard-codes `sizeof(size_t) = 4` in the header. Patches (2) and (3) are what let a **64-bit** host emit bytecode the 32-bit game accepts — the shipped `tools/lua51-mercs2` build sidesteps them by compiling with a 32-bit mingw gcc; the Rust host is x86_64, so the patches are load-bearing here.
- **Downstream.** Feed compiler output to `mercs2_formats::scripts_block::ScriptsBlock::replace_lua` (and `extract_lua` reads chunks back). [mercs2_script](mercs2_script) runs *this* crate's VM as the engine's script host — that is what collapsed the old two-Lua symbol collision — and `mercs2_engine/tests/one_lua.rs` links the runtime and the compiler side by side to keep the workspace at one Lua. Any Lua linker that concatenates mod source onto a base script and recompiles the block builds on `compile`.

## Usage

### Compiling to LuaQ

```rust
use mercs2_luac::compile;

// `chunk_name` is what the VM reports in a traceback — pass the script's real
// name (no `@`, no `.lua`) so a mod author's error points somewhere useful.
let bytes = compile(source, "wifpmcinterior")
    .map_err(|msg| /* Lua's own message, with a line number on syntax errors */)?;

// bytes[..12] == mercs2_luac::MERCS2_LUAQ_HEADER, guaranteed.
// Hand it to mercs2_formats::scripts_block::ScriptsBlock::replace_lua.
```

A syntax error comes back as `Err(String)` carrying Lua's own message (chunk name + line number) — surface it to the mod author. `MERCS2_LUAQ_HEADER` is the 12-byte constant `compile` checks its output against.

The bundled example writes a chunk to disk for diffing against the reference `luac.exe`:

```text
cargo run -p mercs2_luac --example golden -- in.lua out.luac
```

### Running the VM from Rust ([`rt`])

The `rt` module is "what `mlua` would be if it could describe this Lua." Its API deliberately mirrors mlua's shape so the script host ports by changing imports, not logic:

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

## Key concepts / gotchas

- **There is no integer.** Lua 5.1 has a single numeric type and this build makes it `f32`. `Value` has no `Integer` variant — port matches to `Value::Number`. `lua_Integer` converts *through* `lua_Number`, so it is **not** a 64-bit channel: anything above 2^24 silently loses precision. **Handles (the engine's GUIDs) must travel as `LightUserData`** (lightuserdata, tag 2), which is lossless for a full pointer — never through `lua_pushinteger`.
- **The chunk name is stored verbatim in the header.** Retail used the **bare script name** — no `@` prefix, no `.lua`. This is not cosmetic: passing `@name.lua` shifts every chunk by a constant 5 bytes. Match the toolchain that made the block you're editing.
- **`longjmp` does not run Rust destructors.** Lua 5.1 raises errors by unwinding with `longjmp`. Any Rust frame holding a `Drop` value must not be live across a call that can raise — every `luaL_*check*`, `lua_error`, `lua_call`, a `lua_gettable` with a metamethod, allocation under memory pressure. Route fallible calls through `lua_pcall`; the `rt` layer's raising paths drop their Rust values *before* they jump.
- **Every FFI declaration is `extern "C-unwind"`, not `extern "C"` — and this is not stylistic.** Plain `extern "C"` **aborts the process** on Windows. `longjmp` on MSVC is an SEH *forced unwind* that walks frames; Rust marks `extern "C"` frames `nounwind`, which plants an abort shim on that walk, so a binding that merely returned `Err` died with `panic in a function that cannot unwind` / `STATUS_STACK_BUFFER_OVERRUN`. `C-unwind` (RFC 2945) is the ABI that lets the foreign (forced) unwind pass through.
- **Panics must not unwind into C.** The `rt` callback trampoline and the `__gc` hook wrap all Rust work in `catch_unwind` and convert a panic into a Lua error.
- **A bad input can take the process down with SIGSEGV**, not an `Err` — the compiler is vendored C. Tooling that batch-compiles should log each file's name *before* the call so the last line printed identifies the culprit.
- **Stack balance is asserted in debug builds.** A layer that leaks one stack slot per call passes every unit test and then dies hours into a session with `stack overflow`; `rt`'s `Balance` guard checks each entry point restores the stack, and compiles to nothing in release.
- **`luaL_openlibs` opens `debug`, `io` and `os` on purpose** — the host runs trusted decompiled game Lua, and the corpus itself calls `os.*` and `io.*`. The 5.1 module-environment primitive `lua_setfenv` is available (via `Chunk::set_environment`) — the real thing the original engine's `_SYS._IMPORT` used, not a 5.4 `_ENV` shim. Deliberately absent: coroutines, user-facing userdata, async, `RegistryKey` — the host uses none and the corpus contains zero `coroutine.*`/`debug.*` call sites.

## Verification

The claim that codegen matches the shipping toolchain is not documentation-only. `tests/parity.rs` compiles the decompiled corpus and diffs each chunk against the bytecode extracted from a retail `scripts_vz` block: **every corpus script present in the block compiles, every chunk is the exact length retail shipped, and 0 bytes differ outside line-number debug info** (the corpus is decompiled, so `unluac`'s line breaks differ from the original author's — a companion test proves the only differences fall inside the line-info map). `tests/vendor_integrity.rs` guards the transcribed `sys` declarations against drift in the vendored headers, and the `sys` unit tests pin the single fact the whole crate turns on: `size_of::<lua_Number>() == 4`.

## See also

- [mercs2_formats](mercs2_formats) — owns the `scripts_vz` `ScriptsBlock` (`replace_lua` / `extract_lua`) that consumes and produces LuaQ chunks
- [mercs2_script](mercs2_script) — the engine's script host, now running this crate's VM
- [mercs2_mesh](mercs2_mesh), [ucfx_byteswap](ucfx_byteswap) — sibling Formats & Codecs crates
- [Shipment-Authoring](Shipment-Authoring), [Quartermaster-Workflow](Quartermaster-Workflow) — where recompiled Lua enters a shipment
