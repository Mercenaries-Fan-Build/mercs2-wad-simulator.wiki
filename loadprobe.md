# loadprobe

World-load progress and forensic analyzer for Mercenaries 2's `pmc_blackbox.log` — it scores how far a run's world-load actually got and classifies how it ended.

**Kind:** library **and** binary (`loadprobe`). **Maturity:** mature — six real modules, an accreted crash-EIP table drawn from this project's reverse-engineering, and integration tests that lock four real captures. **Key deps:** `clap` (derive CLI), `serde`/`serde_json` (the `Report` JSON form), `colored` (the text dump); SHA-256 is hand-rolled in-crate with no dependency.

## What it is / why it exists

Point `loadprobe` at a `pmc_blackbox.log` and it answers two questions objectively: *how far did the world-load get*, and *how did the run end* — then dumps the forensics behind that answer.

It exists because a raw `pmc_blackbox.log` is thousands of lines of interleaved `[lua]`/`[pool]`/`[world]` noise, and eyeballing it gives the wrong answer. The classifier deliberately disagrees with a naive read: the trailing `0x00874E7D` fault that ends many logs is a texture-streaming worker faulting on process teardown — a hard-close artifact, **not** a load bug — so it never becomes a CRASH headline. Encoding that knowledge (and the rest of this project's crash findings) in one tool means every log gets read the same, correct way.

Two moving parts:

* **A milestone ladder** — 21 ordered phases, `0 Process init` → `20 World fully loaded (GlobalExit)`, each matched by substrings in the log's message text. The ladder order is the observed chronology of a real deep load (GlobalEnter's entity-construction burst fires before mission-flow and the WAITFORSTREAMING cycles, which precede the portal enables and GlobalExit). The furthest phase reached becomes a `LOADED N%` headline.
* **An end-state verdict** — exactly one of four, which is also the process exit code so scripts can branch on it:

  | verdict | exit | meaning |
  |---|---|---|
  | `ReachedWorld` | `0` | GlobalExit complete (a crash *after* this is a post-load crash and does not demote the verdict) |
  | `Crash` | `10` | faulting EIP that is not a known teardown site |
  | `Hang` | `11` | progress stopped and the tail is pool-dominated |
  | `Truncated` | `12` | log ends mid-load with no crash and no hang |

  (`2` is reserved for could-not-read-the-log / JSON errors.)

Beyond the verdict it dumps the phase timeline with inter-phase deltas, WAITFORSTREAMING enter/exit cycles and max refcount, progression (Staging Act / `CreatePlayerCharacter` / portal enables / faction job+contract module imports), texture-component pool health from `[cc]`/`[pool]` (distinct hashes vs pool cap, insert callers, GARBAGE keys, free min/final, BURST/REFILL), `[mtrl] OVERCOUNT` lines, `[stall]` dumps, high-signal Lua markers, the largest inter-line time gaps, and the end-of-log tail (with steady `[pool] free=` polls collapsed).

It also **binds a run to its bytes**: it SHA-256s the log it read and parses pmc_bb's `[blackbox] BUILD <kind>=<name> sha256|qsha256=<hex> size=<n>` lines into a BUILD/RUN IDENTITY block (exe / asi / pmc_bb.dll / WAD). `qsha256` is the head+tail+size quick hash used for files over 1 GiB. No BUILD lines ⇒ it warns the run is not self-attributing.

Finally it refuses to silently pass unknown content: a source tag not in `phases::KNOWN_SOURCES` is surfaced as `UNKNOWN SOURCE`, a faulting EIP not in `phases::KNOWN_EIPS` is loudly called out as `UNRECOGNIZED` (a candidate new crash site), and lines that don't match `[ts] [source] msg` are counted as unparsed raw continuations.

## Where it fits

loadprobe sits in **Diagnostics & Analysis**. It is the read-side counterpart to the black-box instrumentation: it consumes the log written by `tools/pmc_blackbox` (`[HH:MM:SS.mmm] [source] message`; the Lua hook adds a trailing `  @script:line`; `[world]` echoes are prefixed `>>> `; the crash handler writes each frame as `module.dll+0xOFFSET`).

* **Depends on:** nothing in the workspace at build time — it is deliberately standalone. Notably it *reimplements* the install-resolution logic instead of pulling in [mercs2_formats](mercs2_formats): `default_log()` probes `MERCS2_GAME_DIR` / `VZ_WAD` to find `<install>/pmc_blackbox.log`, mirroring `mercs2_formats::game_paths::GAME_DIR_VARS` by hand rather than taking the dependency ("the tail wagging the dog" for three lines of path probing).
* **Depended on by:** the modkit, which links the library and consumes `parse`, `report`, and `sha256` to score `pmc_blackbox.log` in its UI and to hash deployed artifacts. Symbolization also reads the curated exe map maintained alongside the crash work that feeds [mercs2_probe](mercs2_probe) and [mercs2_reassemble](mercs2_reassemble).

The dual target is load-bearing history: v1.0 exposed a library, v2.0 shipped bin-only and silently broke every downstream consumer (a bin-only crate cannot be linked — `use loadprobe::{parse, report, sha256};` fails even though the version resolves and downloads fine). v2.1 restored `lib.rs` as a thin re-export (`pub mod parse/phases/report/sha256/symbolize`) while the binary keeps its own private `mod` declarations, so the binary's behaviour is unchanged.

## Usage

### As a binary

```
loadprobe [OPTIONS] [LOG]
```

`[LOG]` defaults to the deployed game's `pmc_blackbox.log`, resolved from `MERCS2_GAME_DIR` / `VZ_WAD`; if neither is set and no path is given, it errors with exit `2`.

```bash
# analyze the deployed game's log (path resolved from the install env vars)
cargo run -p loadprobe

# a specific capture, machine-readable
cargo run -p loadprobe -- --json --no-color storage/pmc_blackbox-vanilla-boot-into-game.log

# print the milestone ladder and exit
cargo run -p loadprobe -- --milestones

# name the frames in the [crash] block
cargo run -p loadprobe -- --symbolize "C:/.../Mercenaries 2 World in Flames/pmc_blackbox.log"

# branch on the verdict in a script (0 reached-world, 10 crash, 11 hang, 12 truncated)
loadprobe --no-color mylog.log; echo "verdict exit = $?"
```

Flags (all optional):

| flag | default | meaning |
|---|---|---|
| `[LOG]` (positional) | resolved from `MERCS2_GAME_DIR`/`VZ_WAD` | log file to analyze |
| `--routine` | `lua,pool` | comma-separated sources treated as routine (suppressed from the flagged-source dump) |
| `--hang-secs` | `10` | seconds of no progress before classifying a HANG |
| `--top-gaps` | `5` | how many largest inter-line time gaps to report |
| `--signals` | `###!,###,!!!,##@,@@@,***,=-=` | high-signal Lua message prefixes |
| `--json` | off | emit the whole `Report` as JSON instead of the text dump |
| `--no-color` | off | disable ANSI colors |
| `--milestones` | off | print the milestone ladder and exit |
| `--symbolize` / `-S` | off | resolve `module+0xOFFSET` in the `[crash]` block |
| `--exe-symbols` | `$MERCS2_EXE_SYMBOLS` | curated exe VA→name map for `--symbolize` |
| `--module-dir` | — | extra dir to search for `.asi`/`.dll` (repeatable); the log's dir and its `scripts/` are always searched |

### As a library

The pipeline is: `parse::parse_log` → `sha256::sha256_hex` → `report::analyze` → consume the `Report`.

```rust
use loadprobe::{parse, report, sha256};

let text = std::fs::read_to_string("pmc_blackbox.log")?;
let lines = parse::parse_log(&text);
let log_sha256 = sha256::sha256_hex(text.as_bytes());

let rep = report::analyze(
    "pmc_blackbox.log", // file label
    log_sha256,
    &lines,
    &["lua".into(), "pool".into()],                 // routine sources
    &["###!".into(), "###".into(), "!!!".into()],   // high-signal prefixes
    10,  // hang_secs
    5,   // top_gaps
);

match rep.verdict {
    report::Verdict::ReachedWorld { post_load_crash, .. } => { /* loaded; maybe a post-load crash */ }
    report::Verdict::Crash { eip, label, .. }             => { /* real crash at eip / label */ }
    report::Verdict::Hang  { stuck_ms, .. }               => { /* stalled */ }
    report::Verdict::Truncated { furthest, .. }           => { /* cut short at phase furthest */ }
}
```

Key public surface:

* `parse::LogLine` + `parse::parse_log(&str) -> Vec<LogLine>` — the line parser (timestamp with midnight-wrap correction, source tag, message, Lua `@script:line`, `>>> ` world echo, file line number). `LogLine::signal_prefix` matches a line against high-signal prefixes.
* `report::analyze(...) -> report::Report` — the analysis. `Report` (all `Serialize`) carries `verdict`, `log_sha256`, the `build: Vec<BuildArtifact>` identity block, `PhaseHit`s, `StreamSummary`, `PoolHealth`, `CrashInfo`, `SourceGroup`s, `SignalMarker`s and `Gap`s. `report::print_text(&Report)` renders the colored dump.
* `phases::LADDER` / `REACHED_WORLD_IDX` / `ENTERED_WORLD_IDX`, `phases::KNOWN_SOURCES` + `is_known_source`, `phases::KNOWN_EIPS` + `eip_label` / `is_teardown_eip`, `phases::is_job_module` — the static vocabulary everything classifies against.
* `sha256::sha256_hex(&[u8]) -> String` — dependency-free FIPS 180-4 SHA-256.
* `symbolize::Symbolizer` (`new`, `has_any_source`, `rewrite_line`) + `parse_pe_symbols` — the COFF/exe-map crash-frame namer.

## Key concepts / gotchas

* **Do not eyeball the log.** The classifier is built to override a naive read; the trailing `0x874E7D` fault is a hard-close teardown artifact, not a load bug.
* **`phases` is the single extension point.** The milestone `LADDER`, `KNOWN_SOURCES`, the `INSTRUMENTATION`/`INIT_NOISE` source classes, `KNOWN_EIPS` (with `teardown` flags), and the faction job/contract module-name test all live in `src/phases.rs`. Extend there, not in `report`.
* **Teardown EIPs never demote the verdict.** `KNOWN_EIPS` maps a faulting EIP to a subsystem label (e.g. MTRL 128-byte record size, `Mtrl_Parse` = `FUN_00858790`, the shader-registry NULL slot in draw loop `FUN_00855420`, the null-DXT1 texture BODY deref); each entry's comment states its own evidence. A `teardown`-flagged EIP is a hard-close artifact. An EIP absent from the table is reported as `UNRECOGNIZED` — a candidate new crash site to be triaged, not swallowed.
* **HANG is a conjunction, not a timeout.** A HANG is declared only if progress stopped for `--hang-secs` **and** the tail after the last `[lua]`/`[world]` line is pool-dominated (more than half the remaining records are `[pool]`). A quiet-but-not-pool-dominated tail is not a hang.
* **"World entities online" is content-keyed, not index-keyed.** Phase 18 is matched on `Enabling …` + `portal` in the content, so reordering the ladder can't silently break it.
* **Symbolization is post-analysis and out of the crash path by design.** The game's crash handler stays allocation-free; naming happens here where symbols are safe. `--symbolize` resolves against two offline sources — un-stripped `.asi`/`.dll` COFF symbol tables parsed directly by `symbolize.rs` (no `nm`, no external crate) and the curated `Mercenaries2.exe` VA→name map (image base `0x00400000`). The exe map is sparse, so a nearest match further than `0x4000` bytes is dropped rather than mislabelled. If it finds no symbol source it warns to stderr and leaves the crash block untouched.
* **The exe annotation map must be named explicitly.** It lives in a sibling research repo whose location this crate cannot derive, so it comes from `--exe-symbols` or `$MERCS2_EXE_SYMBOLS`. An absent map is not fatal — the COFF symbols beside the log are an independent source and either alone is useful.
* **`build: []` means the run is not self-attributing.** Without pmc_bb's `[blackbox] BUILD` lines the metrics can't be bound to the exact artifacts that produced them, and the tool says so.

## See also

* [mercs2_probe](mercs2_probe) — static probing of the game binary; the crash findings behind `KNOWN_EIPS` come from the same work.
* [mercs2_reassemble](mercs2_reassemble) — reassembly/annotation work that feeds the exe VA→name map used by `--symbolize`.
* [anim_patch](anim_patch) — sibling diagnostics/patch tool.
* [mercs2_formats](mercs2_formats) — owns `game_paths::GAME_DIR_VARS`, whose install-resolution logic loadprobe mirrors by hand.
* [wad_simulator](wad_simulator) — the offline load simulator the black-box captures come from exercising.
* [Getting-Started](Getting-Started), [Architecture](Architecture)
