# loadprobe

World-load progress and forensic analyzer for Mercenaries 2's `pmc_blackbox.log` — it scores how far a run's world-load got and classifies how it ended.

**Kind:** library **and** binary (`loadprobe`). **Key deps:** `clap` (derive CLI), `serde`/`serde_json` (the `Report` JSON form), `colored` (the text dump); SHA-256 is hand-rolled in-crate with no dependency.

## What it is / why it exists

Point `loadprobe` at a `pmc_blackbox.log` and it answers two questions objectively: *how far did the world-load get*, and *how did the run end* — then dumps the forensics behind that answer.

A raw `pmc_blackbox.log` is thousands of lines of interleaved `[lua]`/`[pool]`/`[world]` noise, and eyeballing it gives the wrong answer. The classifier deliberately disagrees with a naive read: the trailing `0x00874E7D` fault that ends many logs is a texture-streaming worker faulting on process teardown — a hard-close artifact, **not** a load bug — so it never becomes a CRASH headline. Encoding that knowledge (and the rest of this project's crash findings) in one tool means every log gets read the same way.

Two moving parts:

* **A milestone ladder** — 21 ordered phases, `0 Process init` → `20 World fully loaded (GlobalExit)`, each matched by substrings in the log's message text. The ladder order is the observed chronology of a real deep load (GlobalEnter's entity-construction burst fires before mission-flow and the WAITFORSTREAMING cycles, which precede the portal enables and GlobalExit). The furthest phase reached becomes a `LOADED N%` headline. The table carries its own version, `LADDER_VERSION` (`2`), bumped only when the ladder changes; a unit test pins the table to it.
* **An end-state verdict** — exactly one of four, which is also the process exit code so scripts can branch on it:

  | verdict | exit | meaning |
  |---|---|---|
  | `ReachedWorld` | `0` | GlobalExit complete (a crash *after* this is a post-load crash and does not demote the verdict) |
  | `Crash` | `10` | faulting EIP that is not a known teardown site |
  | `Hang` | `11` | progress stopped and the tail is pool-dominated |
  | `Truncated` | `12` | log ends mid-load with no crash and no hang |

  (`2` is reserved for no-log-found / could-not-read-the-log / JSON errors.)

The ladder only measures what the log recorded. Every rung but Process init comes through the verbose-gated Lua hook, so a log with no `[lua]` or `[world]` line sets `Report::milestones_logged = false`, and the text dump prints `LOADED  n/a` ("how far the load got is unknown (run with PMC_VERBOSE_LOG=1 to log it)") instead of a `0%` bar; a crash in such a run is labelled "load stage unknown".

Beyond the verdict it dumps the phase timeline with inter-phase deltas, WAITFORSTREAMING enter/exit cycles and max refcount, progression (Staging Act / `CreatePlayerCharacter` / portal enables / faction job+contract module imports), texture-component pool health from `[cc]`/`[pool]` (distinct hashes vs pool cap, insert callers, GARBAGE keys, free min/final, BURST/REFILL), `[mtrl] OVERCOUNT` lines, `[stall]` dumps, high-signal Lua markers, the largest inter-line time gaps, and the end-of-log tail (with steady `[pool] free=` polls collapsed).

When pmc_bb reports the process's address space, an ADDRESS SPACE section shows it, from `Report::address_space` (`AddressSpace`): the `[blackbox] ADDRSPACE laa=… limit=…` line (large-address-aware flag and user-space limit), the count of periodic `[vmem]` samples, the sample with the fewest KiB free (`low`), the one with the smallest largest-hole (`tightest`), and the `vmem` line inside the crash block (`at_crash`). Each sample is a `VmSample { free_kib, largest_kib }`.

It also **binds a run to its bytes**: it SHA-256s the log it read and parses pmc_bb's `[blackbox] BUILD <kind>=<name> sha256|qsha256=<hex> size=<n>` lines into a BUILD/RUN IDENTITY block (exe / asi / pmc_bb.dll / WAD). `qsha256` is the head+tail+size quick hash used for files over 1 GiB. No BUILD lines ⇒ it warns the run is not self-attributing.

It refuses to silently pass unknown content: a source tag not in `phases::KNOWN_SOURCES` is surfaced as `UNKNOWN SOURCE`, a faulting EIP not in `phases::KNOWN_EIPS` is called out as `UNRECOGNIZED` (a candidate new crash site), and lines that don't match `[ts] [source] msg` are counted as unparsed raw continuations.

## Where it fits

loadprobe sits in **Diagnostics & Analysis**. It is the read-side counterpart to the black-box instrumentation: it consumes the log written by `tools/pmc_blackbox` (`[HH:MM:SS.mmm] [source] message`; the Lua hook adds a trailing `  @script:line`; `[world]` echoes are prefixed `>>> `; the crash handler writes each frame as `module.dll+0xOFFSET`).

* **Depends on:** nothing in the workspace — it is deliberately standalone. It *reproduces* the install-resolution env vars instead of pulling in [mercs2_formats](mercs2_formats): `default_log()` probes `MERCS2_GAME_DIR` then `VZ_WAD` to find `<install>/pmc_blackbox.log`, mirroring `mercs2_formats::game_paths::GAME_DIR_VARS` by hand.
* **Depended on by:**
  * [mercs2_formats](mercs2_formats) — its `load_ladder` module exposes `phases::LADDER` to `m2-sdk.dll`'s load triggers (and writes the C header `m2/load_ladder.gen.h`), so the DLL and loadprobe agree on every phase index. See [mercs2_mod_runtime](mercs2_mod_runtime).
  * [mercs2_workshop](mercs2_workshop) — its Live page reads `pmc_blackbox.log` with `loadprobe::parse::parse_log` and takes the furthest rung from `phases::LADDER` (`live_log.rs`), so the page and loadprobe agree on both.
  * the modkit, which links the library and uses `parse`, `report`, and `sha256` to score `pmc_blackbox.log` in its UI and to hash deployed artifacts.

The dual target matters: a bin-only crate cannot be linked (`use loadprobe::{parse, report, sha256};` fails even though the version resolves and downloads fine). `lib.rs` is a thin re-export (`pub mod parse/phases/report/sha256/symbolize` plus `pub use phases::LADDER_VERSION`) while the binary keeps its own private `mod` declarations.

## Usage

### As a binary

```
loadprobe [OPTIONS] [LOG]
```

`[LOG]` defaults to the deployed game's `pmc_blackbox.log`, resolved from `MERCS2_GAME_DIR` / `VZ_WAD` (each may name the install root, its `data` folder, or a file inside `data`); if none resolves and no path is given, it errors with exit `2`.

```bash
# analyze the deployed game's log (path resolved from the install env vars)
cargo run -p loadprobe

# a specific capture, machine-readable
cargo run -p loadprobe -- --json --no-color crates/loadprobe/tests/fixtures/pmc_blackbox-second-baseline.log

# print the milestone ladder and exit
cargo run -p loadprobe -- --milestones

# name the frames in the [crash] block
cargo run -p loadprobe -- --symbolize --exe-symbols annotations.json "/path/to/Mercenaries 2 World in Flames/pmc_blackbox.log"

# branch on the verdict in a script (0 reached-world, 10 crash, 11 hang, 12 truncated)
loadprobe --no-color mylog.log; echo "verdict exit = $?"
```

Flags (all optional):

| flag | default | meaning |
|---|---|---|
| `[LOG]` (positional) | resolved from `MERCS2_GAME_DIR`/`VZ_WAD` | log file to analyze |
| `--routine` | `lua,pool` | comma-separated sources treated as routine (suppressed from the line dump) |
| `--hang-secs` | `10` | steady-pool seconds with no progress before classifying a HANG |
| `--top-gaps` | `5` | how many largest inter-line time gaps to report |
| `--signals` | `###!,###,!!!,##@,@@@,***,=-=` | high-signal Lua message prefixes |
| `--json` | off | emit the whole `Report` as JSON instead of the text dump |
| `--no-color` | off | disable ANSI colors |
| `--milestones` | off | print the milestone ladder (phase / name / match substrings) and exit |
| `--symbolize` / `-S` | off | resolve `module+0xOFFSET` in the `[crash]` block to `function+0xN` |
| `--exe-symbols` | `$MERCS2_EXE_SYMBOLS` | curated exe VA→name map for `--symbolize` |
| `--module-dir` | — | extra dir to search for `.asi`/`.dll` (repeatable); the log's dir and its `scripts/` are always searched |

A full flag-combination and failure reference is `docs/cli/loadprobe.md` in the code repo.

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
* `report::analyze(...) -> report::Report` — the analysis. `Report` (all `Serialize`) carries `verdict`, `log_sha256`, the `build: Vec<BuildArtifact>` identity block, `ladder_version`, `milestones_logged`, `PhaseHit`s, `StreamSummary`, `PoolHealth`, `CrashInfo`, `address_space: AddressSpace`, `SourceGroup`s, `SignalMarker`s and `Gap`s. `report::print_text(&Report)` renders the colored dump.
* `report::CrashInfo` — `eip`, `eip_label`, `code`, `av` (e.g. `READ target=F011157A`), the typed `module` (faulting module basename) and `offset` (offset *within* that module), the raw `block` lines (at most 80, `CRASH_BLOCK_MAX`, ending before the first `raw+` stack-dump line), `terminal`, and `since_world_load_ms`.
* `phases::LADDER` / `LADDER_VERSION` / `REACHED_WORLD_IDX` (20) / `ENTERED_WORLD_IDX` (11), `phases::KNOWN_SOURCES` + `is_known_source`, `phases::KNOWN_EIPS` + `eip_label` / `is_teardown_eip`, `phases::is_job_module` — the static vocabulary everything classifies against. `LADDER_VERSION` is also re-exported at the crate root.
* `sha256::sha256_hex(&[u8]) -> String` — dependency-free FIPS 180-4 SHA-256.
* `symbolize::Symbolizer` (`new`, `has_any_source`, `rewrite_line`) + `parse_pe_symbols` — the COFF/exe-map crash-frame namer.

## Key concepts / gotchas

* **Do not eyeball the log.** The classifier is built to override a naive read; the trailing `0x874E7D` fault is a hard-close teardown artifact, not a load bug.
* **`phases` is the single extension point.** The milestone `LADDER`, `KNOWN_SOURCES` (which includes `vmem`, pmc_bb's address-space samples, and `qm`, pmc_bb's `FATAL-NODIALOG` stop for a Quartermaster failure), the `INSTRUMENTATION`/`INIT_NOISE` source classes, `KNOWN_EIPS` (with `teardown` flags), and the faction job/contract module-name test all live in `src/phases.rs`. Extend there, not in `report`. Any edit to `LADDER` must bump `LADDER_VERSION`, or `ladder_version_pins_the_table` fails.
* **A consumer reporting a `phase_idx` must report `LADDER_VERSION` with it.** The crate version cannot stand in for it: a patch release that never touches the table still bumps the crate version.
* **The Process-init rung is version-independent.** It matches `PMC Blackbox v` (any banner version), and it is the only rung logged without `PMC_VERBOSE_LOG=1` — every other marker comes through the verbose-gated Lua hook.
* **The crash record is found by the banner's shape.** pmc_blackbox writes a fault from two handlers (`==== VEH EXCEPTION …`, first-chance, and `==== UNHANDLED EXCEPTION …`, fatal, which carries the module resolution). loadprobe anchors on `==== … EXCEPTION …` and the last banner in the file wins — for a fatal fault, the UNHANDLED one. The block it keeps stops at the `raw+` lines (the raw stack, for a person reading the log) or 80 lines, and the text dump prints all of it.
* **"Terminal" depends on whether milestones were logged.** With `[lua]`/`[world]` lines, a crash is terminal when none follows it. Without them, an `UNHANDLED` record is terminal, and a first-chance record is terminal only when no non-`[crash]` line follows it — a later line such as a `[vmem]` sample shows the process lived on.
* **`module`/`offset` have three states.** `name+0xN` resolved (both set); `?+0xN` — inside a module the handler could not name: `offset` set, `module` `None`, and that offset is **not comparable to anything**, so drop the pair when aggregating; and `unknown module` (both `None`). A module name containing a path separator or whitespace is rejected. Use these fields rather than scraping `block[]`, which also holds a dump of process memory.
* **Teardown EIPs never demote the verdict.** `KNOWN_EIPS` maps a faulting EIP to a subsystem label — among them the D3D pool's three resource trackers reached with a failed, unchecked `CreateTexture` / `CreateIndexBuffer` / `CreateVertexBuffer` (BUG-013; `0x0085C779` / `0x0085C830` / `0x0085C8D0` on v1.0 code, `0x0085C999` / `0x0085CA50` / `0x0085CAF0` on v1.1; `EAX=8007000E` is out of memory), the MTRL 128-byte record size in `Mtrl_Parse` (`FUN_00858790`), `Mtrl_Parse` called from the foliage species reader `FUN_004A0C40` on a transposed foliage material (`0x00859028`), the terrain draw loop `FUN_004AAAB0` running past a draw group whose pass-group u16s were transposed (`0x004AADBA`), the shader-registry NULL slot in draw loop `FUN_00855420`, the null-DXT1 texture BODY deref, the Havok PHY2 wrapper relocator (`0x0248C0E9` / `0x0248C15A`, an authored-collision format fault), a broken external `lua_pcall` hook (`0x00868AEA` / `0x00868611`), and `_SYS._IMPORT` of a script no mounted WAD holds (`0x005AE362` v1.1 / `0x005AE372` v1.0). Each entry's comment states its evidence. Only a `teardown`-flagged EIP is a hard-close artifact. An EIP absent from the table is reported as `UNRECOGNIZED` — a candidate new crash site to triage.
* **HANG is a conjunction, not a timeout.** A HANG is declared only if progress stopped for `--hang-secs` **and** the tail after the last `[lua]`/`[world]` line is pool-dominated (at least half the remaining timestamped records are `[pool]`). When every `[pool] free=` value in that tail is the same, it is reported as the steady free count. A quiet-but-not-pool-dominated tail is not a hang.
* **"World entities online" is content-keyed, not index-keyed.** Phase 18 is matched on `Enabling …` + `portal` in the content, so reordering the ladder can't silently break it.
* **Symbolization is post-analysis and out of the crash path by design.** The game's crash handler stays allocation-free; naming happens here. `--symbolize` resolves against two offline sources — un-stripped `.asi`/`.dll` COFF symbol tables parsed directly by `symbolize.rs` (no `nm`, no external crate) and the curated `Mercenaries2.exe` VA→name map (image base `0x00400000`). The exe map is sparse, so a nearest match further than `0x4000` bytes is dropped rather than mislabelled.
* **The exe annotation map is named explicitly, and is optional.** It lives in a sibling research repo whose location this crate cannot derive, so it comes from `--exe-symbols` or `$MERCS2_EXE_SYMBOLS`. Without it, `--symbolize` names only `.asi`/`.dll` frames from the COFF symbols beside the log; only when neither source exists does it warn on stderr and leave the crash block untouched.
* **`build: []` means the run is not self-attributing.** Without pmc_bb's `[blackbox] BUILD` lines the metrics can't be bound to the exact artifacts that produced them, and the tool says so.
* **The classifier is locked by committed captures.** `tests/fixtures.rs` runs the binary with `--json` over five real `pmc_blackbox.log` captures in `tests/fixtures/`; a missing fixture fails the suite rather than skipping.

## See also

* [mercs2_formats](mercs2_formats) — `load_ladder` (the ladder exported to `m2-sdk.dll`) and `game_paths::GAME_DIR_VARS`, whose env vars loadprobe mirrors.
* [mercs2_mod_runtime](mercs2_mod_runtime) — `m2-sdk.dll`, whose load triggers share this ladder.
* [mercs2_probe](mercs2_probe) — static probing of the game's data and binary.
* [mercs2_reassemble](mercs2_reassemble) — subsystem attribution over the decompiled exe.
* [anim_patch](anim_patch) — sibling diagnostics/patch tool.
* [wad_simulator](wad_simulator) — the offline structural WAD checker; loadprobe is the in-game gate after it.
* [Getting-Started](Getting-Started), [Architecture](Architecture)
