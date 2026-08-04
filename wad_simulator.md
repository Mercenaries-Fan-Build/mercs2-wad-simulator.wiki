# wad_simulator

An engine-accurate simulator of how the Mercenaries 2 engine consumes a WAD: it walks the same load path the game does and reports what would break — before it breaks on the target machine.

**Kind:** library *and* binary (a `[lib]` plus the `wad_simulator` CLI and ~18 focused RE tools under `src/bin/`). **Maturity:** mature — a real, RE-derived implementation whose predicates are used in production; the linter [mercs2_quartermaster](mercs2_quartermaster) depends on this crate rather than reimplementing its checks. **Key dependencies:** [mercs2_formats](mercs2_formats) (WAD/FFCS/SGES/UCFX parsing), [mercs2_audio](mercs2_audio) (decode-only, no output device), [ucfx_byteswap](ucfx_byteswap), plus `clap`, `rayon`, `flate2`, `serde`.

## What it is / why it exists

`wad_simulator` opens a WAD (optionally overlaid on a base WAD), decompresses every referenced block, parses the containers, and hands each asset to a **consumer** that mirrors what the engine's handler for that asset type actually reads. Anything the engine would choke on comes back as a diagnostic instead of a crash — or worse, a silent world-load hang — on someone else's machine.

The checks are not guesswork. Each structural invariant was derived by disassembling the corresponding handler in the retail executable (`output/patched/Mercenaries2.exe`, image base `0x00400000`) and confirmed against retail `game-files/vz.wad`. That provenance is the whole point: the simulator is only useful to a mod author because a "pass" here means the engine's own code path accepts your data.

Two passes run by default:

1. **ASET hash-ownership validation** — confirms every ASET row's `asset_hash` really exists in the block that row claims. Rows split into *verified*, *misrouted* (the hash lives in a different block — remappable) and *true ghost* (the hash exists in no block at all).
2. **Engine asset consumption** — prefetches and decompresses the referenced SGES blocks in parallel (Rayon), parses each UCFX container, dispatches per type (model, texture, animation, material, script, layer/placement, action table, wavebank, soundbank, resident singletons) and aggregates everything into a `SimulateReport`, exportable as JSON.

The report separates **fatal** findings from **advisory** ones, and only fatal findings set the exit code — so a single command can gate a build or a CI job.

## Where it fits

This is a **For Mod Authors** tool: the last line of defence between "my Shipment built" and "it loads in the game". It sits downstream of the build and validation flow — see [Shipment-Authoring](Shipment-Authoring) and the [Quartermaster-Workflow](Quartermaster-Workflow).

- **Depends on** [mercs2_formats](mercs2_formats) for the archive stack (FFCS archive index → SGES compressed blocks → UCFX containers), [mercs2_audio](mercs2_audio) for IMA/wave decode, and [ucfx_byteswap](ucfx_byteswap).
- **Depended on by** [mercs2_quartermaster](mercs2_quartermaster): the Quartermaster's linter calls this crate's predicates directly (notably `texture::texture_buffer_too_small`) so the two copies of the rule cannot drift. This is why `wad_simulator` is registered as a workspace library, not just a binary.
- **Complements** [wad_builder](wad_builder) (which produces the overlay WAD you then simulate) and [mercs2_smuggler](mercs2_smuggler) / [densify](densify) in the authoring toolset. For a runnable end-to-end example see [mercs2_poc](mercs2_poc).

## Usage (CLI)

Synopsis:

```
wad_simulator --wad <WAD> [--base-wad <WAD>] [--base-wad-dir <DIR>]
              [--audios-dir <DIR>] [--audio-manifest <JSON>]
              [--rainbow-table <JSON>] [--json-output <JSON>]
              [--skip-aset] [--skip-assets] [--skip-audio] [--audio-only]
              [--limit N] [--asset-limit N] [--jobs N] [--progress-interval N]
```

Validate a patch WAD against the base game, resolving cross-references into the sibling WADs, and write a JSON report:

```bash
cargo run --release -p wad_simulator -- \
  --wad output/data/vz-patch.wad \
  --base-wad output/data/vz.wad \
  --base-wad-dir output/data \
  --json-output build/validation.json
```

`--base-wad-dir` scans a game `data/` directory and loads the ASET of every non-patch WAD it finds (English, shell, Loading, vz), so a reference into a sibling WAD does not false-report as unresolved. The patch (`--wad`) and the primary base (`--base-wad`) are skipped rather than reloaded.

ASET hash-ownership only, no asset consumption:

```bash
cargo run --release -p wad_simulator -- \
  --wad output/data/vz-patch.wad --skip-assets
```

Audio and `.pws` only, against the PC streaming audio directory:

```bash
cargo run --release -p wad_simulator -- \
  --wad output/data/vz-patch.wad \
  --audios-dir "Data/Audios" \
  --audio-only
```

**Exit code:** `0` when no fatal finding was recorded, `1` otherwise — so the command can gate a build.

### Options

| Option | Purpose |
|--------|---------|
| `--wad` | Primary WAD; the patch, or the single WAD to analyse. Default `output/data/vz-patch.wad` |
| `--base-wad` | Base game WAD (`vz.wad`) for overlay simulation |
| `--base-wad-dir` | Game `data/` dir; every non-patch WAD there has its ASET loaded for cross-ref resolution |
| `--audios-dir` | External streaming audio dir (PC `Data/Audios`) |
| `--audio-manifest` | `dlc_audio_manifest.json` for streaming-clip → `.pws` mapping. Defaults to `output/analysis/dlc_audio_manifest.json` |
| `--rainbow-table` | `rainbow_table.json`, to annotate unresolved hashes with asset names |
| `--json-output` | Write the `SimulateReport` as JSON |
| `--skip-aset` | Skip the ASET hash-ownership pass |
| `--skip-assets` | Skip asset consumption (ASET-only mode) |
| `--skip-audio` | Skip wavebank/soundbank consumption |
| `--audio-only` | Only audio + PWS (skip mesh/texture/layer consumption) |
| `--limit` | Max ASET rows to validate in the hash-ownership pass (0 = all) |
| `--asset-limit` | Max non-audio assets to consume (0 = all) |
| `--jobs` | Parallel worker threads for block prefetch (0 = auto) |
| `--progress-interval` | Log progress every N assets (default 100) |
| `--oob-only` | **Vestigial no-op** — accepted but ignored (see gotchas) |

## Usage (library)

The simulation modules live in the crate's `[lib]` so a linter or another tool can call the checks instead of shelling out to the binary. The three a caller most often wants:

```rust
use wad_simulator::{aset_validate, chunk_invariants, texture};

// Does every ASET row's hash actually live in the block it claims?
let stats = aset_validate::run_aset_hash_validation(wad_path, 0 /* limit: 0 = all */)?;

// Per-chunk record alignment and minimum sizes, each derived from a disassembled handler.
let result = chunk_invariants::validate_chunk_invariants(container_bytes, "my_model");

// A texture BODY shorter than its dimension-derived mip chain — the check the linter reuses.
if let Some(why) = texture::texture_buffer_too_small(info_bytes, body_len, "my_texture") {
    eprintln!("fatal: {why}");
}
```

The whole pass is `simulate` (producing `SimulateReport`), and `simulate::simulate_exit_code(&report)` maps a report to the process exit code — the same logic the binary uses for its verdict.

### Module map

| Module | Owns |
|--------|------|
| `aset_validate` | ASET hash-ownership validation (verified / misrouted / true ghost) |
| `overlay` | Virtual disk: patch ASET wins over base (last-opened-file-wins) |
| `blocks` | Parallel SGES decompression + per-block UCFX container parse cache |
| `simulate` | Orchestrates the pipeline; builds and prints `SimulateReport`; exit-code verdict |
| `consume` | Per-asset-type consumer trait and result aggregation |
| `chunk_invariants` | Exe-derived structural invariants applied to every UCFX chunk |
| `model` | Model/mesh consumption (GEOM, STRM, IBUF, BNDS, HIER, PRMG) |
| `texture` | Texture consumption (INFO + BODY/DDS), incl. the DXT mip-chain buffer check |
| `material` | `material_params` / MTRL / PRMT structural checks |
| `animation` | Animation / Havok packfile structural validation |
| `script` | Script consumption (LuaQ / BINN) |
| `placement` | Layer/ECS_NODE Transform validation + `flgs` vz_state placement records |
| `action_table` | ActionTable 1024-slot overflow check (the world-load livelock) |
| `resident` | Resident singletons (watermap, fxdict) |
| `audio` | Wavebank + soundbank consumption, IMA ADPCM decode |
| `pws` | External `.pws` streaming audio audit |
| `names` | Rainbow-table hash → name resolver (`pandemic_hash_m2`) |
| `progress` | Progress lines, always flushed to stderr |

### Side binaries (RE / name recovery)

Besides `wad_simulator` itself, the crate ships focused reverse-engineering tools, run with `cargo run -p wad_simulator --bin <name>`. Most mod authors will not touch these — they exist to mine and crack the asset names the PC WAD strips — but they are the source of the entries in `tools/rainbow_table.json` that make everything else readable. Notable ones: `aset_export` (dump ASET rows with name candidates), `sfx_namecrack` / `sfx_route_probe` (recover and trace SFX cue routing), `vo_extract` / `vo_stream_extract` / `vo_console` (pull spoken VO), and `wavebank_scan` / `wavebank_layout_probe` (find and lay out wavebanks by walking blocks rather than trusting ASET).

## Key concepts / gotchas

These are engine traps, verified against retail. They bite reimplementations and, in a couple of cases, they bit this one first.

- **ASET rows key on a small `type_id`, not the type hash.** Each 16-byte row is `{ asset_hash, secondary_ref, packed_ref, type_id }`, where `packed_ref = { block_index:hi16, sub_offset:lo16 }` on PC/LE. Filtering `arch.aset` by a type *hash* like `0xE5273C14` matches **nothing, silently** — `sounddb` is `type_id == 13`, `wavebank` is `6`. This once read a 1198-route cue catalog as zero routes with no error anywhere.

- **`sub_offset` is a byte offset, not an index.** `sub_offset == 0xFFFF` marks a PRIMARY entry (resolve by hash in `block_index`); otherwise `sub_offset` is the **byte offset** of the asset's sub-resource descriptor inside the *decompressed* block. The authoritative check is hash-ownership. The old "OOB" validator treated the low 16 bits as an entry-table index and flagged `sub >= entry_count` as heap corruption — on retail `vz.wad` that model held for **10 of 10,798** non-primary entries, i.e. it false-flagged ~10,788 perfectly good rows. It has been removed.

- **`--oob-only` is vestigial.** It is still accepted on the command line but nothing reads it; the validator it drove is gone (see above). Do not build tooling that relies on it.

- **`texture_buffer_too_small` has two retail-verified false-positive gates — do not reimplement the predicate.** A texture BODY shorter than its dimension-derived mip chain makes the streaming worker over-read and hangs the world load. But retail ships **9,562 legitimately short *streamed* bodies** (the in-WAD block is a small descriptor; the pixels live in an external stream), and the two gates exist to not flag those. Call `texture::texture_buffer_too_small`; a second copy is how the rule drifts.

- **The ActionTable 1024-slot livelock.** The engine builds a fixed 1024-slot per-row hash table (open addressing, mask `0x3FF`) for type `0x207359C7` (type_id 11). A table with more than 1024 rows fills it, and the next linear probe spins forever — a deterministic, silent world-load hang. `action_table` exists specifically to catch this before it ships.

- **92 retail sub-entries point past the end of their block — and that is fine.** All are streaming textures (type 27): the in-WAD block is a small descriptor and `sub_offset` indexes the *external* texture stream, so it is not bounded by the block (the texture analogue of codec-`0x04` audio → `.pws`). Counted as informational, not a defect.

- **Fatal vs advisory drives the exit code.** Only fatal findings set exit `1`: access violations, decode errors, `texture_buffer_too_small`, position/vertex/bounds/structural violations, unresolved cross-references (**only** when `--base-wad` was supplied), and UCFX issues naming codec `0x05`, codec `0x01`, XMA or a streaming clip. The heuristic `*_advisory`, `needs_investigation` and `dlc_texture_provenance` results are reported but excluded from the verdict.

- **Unresolved cross-references are only fatal with `--base-wad`.** A patch analysed alone is *expected* to reference hashes it does not ship; supply the base WAD (and `--base-wad-dir` for siblings) before treating unresolved refs as errors.

- **Asset names are not in the PC WAD.** The WAD stores only `pandemic_hash_m2(name)`. Names come back via `--rainbow-table`, whose entries are mined and cracked by the side binaries. If a hash shows up unnamed, it is missing from the table, not missing from the WAD.

- **`mercs2_audio` is decode-only here.** It is pulled in with `default-features = false`: these CLIs never open an output device, and linking `cpal → alsa-sys` breaks the 32-bit cross-build outright and would give the shipped CLI a runtime ALSA dependency it never calls.

## See also

- [mercs2_quartermaster](mercs2_quartermaster) — the Shipment linter/builder that reuses this crate's predicates
- [wad_builder](wad_builder) — produces the overlay WAD you feed to the simulator
- [mercs2_formats](mercs2_formats) — the FFCS/SGES/UCFX parsing stack underneath everything here
- [mercs2_audio](mercs2_audio) — wavebank/soundbank decode used by the audio pass
- [Shipment-Authoring](Shipment-Authoring) · [Quartermaster-Workflow](Quartermaster-Workflow) · [Getting-Started](Getting-Started)
