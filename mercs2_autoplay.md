# mercs2_autoplay

Runs the shipped Mercenaries 2 game Lua headless, the way a player's session runs it, on the engine's own script host against the real world data from `vz.wad`, and records every call the Lua makes as NDJSON.

**Kind:** library + binary (`mercs2_autoplay`). **Depends on:** [mercs2_engine](mercs2_engine) (the script host, boot flow, streaming world and `worldutil`), [mercs2_core](mercs2_core) (`World`, `GuidMap`, streaming config), [mercs2_formats](mercs2_formats) (`game_paths`), `serde_json`. Not published.

## Scope

The game's progression, missions and objectives are all Lua. This crate boots a new game through the real `vz` master script — the sequence `mercs2_game` runs at world setup, minus everything that draws — and reads and records what the scripts do: the live task tree, and every engine-binding call, cross-module Lua call and touch of an unbound engine name. It drives the engine host; it re-implements no engine behaviour (the waits the scripts park on are resolved by the host's own pump).

It is the execution-based alternative to reading the decompiled Lua: what a script does is what it calls when run.

## Command

```
cargo run -p mercs2_autoplay -- boot --trace <out.ndjson> [--hero mattias|jennifer|chris] [--vz-wad <path>]
```

`boot` boots a new game as the hero (default `chris`; `jen` is accepted for `jennifer`), writes the call trace, then prints the record counts and the live task tree (each node's state and lineage).

Without `--vz-wad` the archive comes from `MERCS2_GAME_DIR`, then `VZ_WAD` (each the install root, its `data` folder, or the archive itself), then the first `.mercs2-local.toml` at or above the working directory whose `vz_wad` key names an existing file (`mercs2_formats::game_paths::vz_wad`; write it with `scripts/find-vz-wad.sh --write`, run from `tools/wad_simulator`). There is no registry fallback and no world-less mode.

Exit codes: 0 booted; 1 the boot ran but the world load did not reach `GlobalExit`, or the task tree could not be read; 2 could not run (bad arguments, no archive, an archive or script host that would not start, a trace that could not be written).

## Modules

- **`boot`** — `boot_new_game(vz_wad, hero, trace_out) -> Result<Session, BootError>`: builds the streaming world from `vz.wad` with no layer loaded, starts the resident script host, installs the recorder before any game module loads, and runs `script_host::run_boot_flow`; between pumps the world performs the scripts' layer requests and, once the hero exists, steps headless around it. Returns a `Session` (`ScriptHost`, `GameScriptHost`, `StreamingWorld`, `Hero`, `Tracer`) only once every layer request is fulfilled and `GlobalExit` is reached; otherwise `BootError::DidNotSettle` with both flags and the `[lua]` line count. `Hero` (`Mattias`, `Jennifer`, `Chris`) is the identity label the shipped Lua branches on.
- **`tasks`** — `snapshot(&Session) -> Vec<TaskNode>`: the live `MrxTask` tree under `MrxMissionFlow._oParent`, each node's dotted lineage and `TaskState` (`Latent`, `Active`, `Completed`, `Cancelled`), sorted by lineage. It calls only the read-only accessors `GetLineage`, `_GetState` and `GetChildren`, with recording suspended.
- **`trace`** — `Tracer`: the recorder. Three record kinds in one NDJSON stream, in call order (`seq`):
  - `engine` — a call into an engine binding; same fields as `mods/lua_trace_asi`'s retail `lua_trace.ndjson` (`fn`, `argc`, `caller_src`, `args`) plus `ns`, so a harness trace and a retail capture can be diffed call for call;
  - `lua` — a Lua function called from a different module than its own (`caller_src`, `callee`, `fn` as defined, `called_as`, `via` C frames, `args`); an empty `caller_src` is a call the engine made with no Lua frame above it;
  - `stub` — a touch of an engine name with no binding at all, answered by the host's auto-stub layer.

  `counts()` gives records by kind; `suspended(f)` runs harness reads unrecorded; `finish()` flushes the stream.

## Traps

- **A Lua error mid-boot panics.** The engine's `run_boot_flow` panics by design on a script error (a script that errors mid-transition strands the state machine), and so does a failed world step; neither is an exit code.
- **The trace must be deterministic.** Two boots of the same hero write byte-identical traces (a game-gated test). Arguments are encoded so they can be: tables one level deep with keys sorted and the first 32 entries kept (`n` gives the full count), functions as their `@module:line` definition site, engine guids as hex, and Lua `tostring` addresses inside strings masked to `<addr>`. An unordered container or wall-clock read under the boot breaks it.
- **`caller_src` lowercases the module.** The loader names each chunk after the spelling its importer used, which is not stable across importers.
- **The Lua→Lua half is a `debug.sethook` call hook, which is per Lua thread.** The shipped corpus uses no coroutines, so the main thread sees every call.
- **Calls inside one module are not recorded** as `lua` records.

## Seams

- **Consumes** [mercs2_engine](mercs2_engine) — `script_host::resident_script_host`, `run_boot_flow`, `GameScriptHost`, `game_world::load_streaming_world_data`, `asset::AssetSource`, `worldutil::TemplateRecords`.
- **Oracle** — the retail `lua_trace.ndjson` of the `lua_trace_asi` mod, whose field shape the `engine` records share.
- **Game-gated tests** (`retail` feature, `cargo xtask retail-test`) read the `vz_wad` key of the repo-root `.mercs2-local.toml` and fail when it is absent: a new game reaches the opening contract's first objective in the task tree, the trace carries all three call shapes each pinned to a shipped source line, and two boots write byte-identical traces.

## See also

- [mercs2_script](mercs2_script) — the Lua host the scripts run on.
- [mercs2_engine](mercs2_engine) · [mercs2_game](mercs2_game) — the boot flow this crate drives without drawing.
- [mercs2_probe](mercs2_probe) — the static diagnostics; [mercs2_bridge](mercs2_bridge) — the live REPL into the running retail game.
