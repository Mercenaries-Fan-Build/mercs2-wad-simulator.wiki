# wad_simulator

An engine-accurate simulator of how the Mercenaries 2 engine consumes a WAD: it walks the same load path the game does and reports what would break, before it breaks on the target machine.

**Kind:** library + binaries (a `[lib]`, the `wad_simulator` CLI, and 18 reverse-engineering tools under `src/bin/`). **Key dependencies:** [mercs2_formats](mercs2_formats) (WAD/FFCS/SGES/UCFX parsing), [mercs2_audio](mercs2_audio) (decode only, no output device), [ucfx_byteswap](ucfx_byteswap), plus `clap`, `rayon`, `flate2`, `serde`.

## What it is / why it exists

`wad_simulator` opens a WAD (optionally overlaid on a base WAD), decompresses every referenced block, parses the containers, and hands each asset to a **consumer** that mirrors what the engine's handler for that asset type reads. Anything the engine would choke on comes back as a diagnostic instead of a crash, or a silent world-load hang, on someone else's machine.

The structural checks come from the retail executable: each chunk invariant names the handler it was read from (for example the renderable consumer at `0x004a4c40`, which reads each array chunk as `count * record` bytes), and the ASET layout was established against retail `vz.wad`. A "pass" means the data satisfies the checks the simulator models from the engine's own code paths.

Three stages run by default:

1. **Block-entry install ring.** Always runs first; no flag skips it. The engine sizes the ring it installs a streamed block's entries into from the largest FFCS header CSUM `meta` (header `+0x2C`) of every WAD mounted so far, and retries a block with more entries than that ring forever, so its level never starts (`install_ring.rs` module doc; `docs/format_reference.md`, CSUM row). `install_ring::check_install_ring` takes the ring as the largest `meta` among `--wad`, `--base-wad` and every `--base-wad-dir` sibling, then reads each block's entry count from the first word of its decompressed head. Every block past the ring prints `NEVER INSTALLED <block> in <wad>: N entries, more than the ring's M` and sets exit `1`; so does a WAD that cannot be read or has no CSUM row. Without `--base-wad` it prints that the ring is the given WADs' only, since the game also counts its base WADs'.
2. **ASET hash-ownership validation.** Confirms every ASET row's `asset_hash` exists in the block that row claims. Rows split into *verified*, *misrouted* (the hash lives in a different block, so the row can be remapped) and *true ghost* (the hash exists in no block at all).
3. **Engine asset consumption.** Prefetches and decompresses the referenced SGES blocks in parallel (Rayon), parses each UCFX container, dispatches per type (model, texture, animation, material, script, layer/placement, action table, wavebank, soundbank, resident singletons) and aggregates everything into a `SimulateReport`, exportable as JSON.

The report separates **fatal** findings from **advisory** ones. Only fatal findings, an install-ring overflow, and a misrouted or true-ghost ASET row set the exit code, so one command can gate a build or a CI job.

## Where it fits

This is a **For Mod Authors** tool: the check between "my Shipment built" and "it loads in the game". It sits downstream of the build; see [Shipment-Authoring](Shipment-Authoring) and the [Quartermaster-Workflow](Quartermaster-Workflow).

- **Depends on** [mercs2_formats](mercs2_formats) for the archive stack (FFCS archive index → SGES compressed blocks → UCFX containers), [mercs2_audio](mercs2_audio) for wavebank/soundbank and IMA decode, and [ucfx_byteswap](ucfx_byteswap).
- **Depended on by** [mercs2_quartermaster](mercs2_quartermaster): the Quartermaster's linter calls this crate's predicates directly (notably `texture::texture_buffer_too_small`) so the two copies of a rule cannot drift. That is why `wad_simulator` has a `[lib]` target and not only a binary.
- **Complements** [wad_builder](wad_builder) (which produces the overlay WAD you then simulate), [mercs2_smuggler](mercs2_smuggler) and [densify](densify).

## Usage (CLI)

Synopsis (there are no positional arguments):

```
wad_simulator [--wad <WAD>] [--base-wad <WAD>] [--base-wad-dir <DIR>]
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

`--base-wad-dir` scans a game `data/` directory and loads the ASET hash set of every `*.wad` it finds, so a reference into a sibling WAD (English, shell, Loading, vz) does not report as unresolved. It skips the patch (`--wad`), the primary base (`--base-wad`), and any file whose name contains `patch`. The assets of those sibling WADs are not consumed.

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

**Exit code:** `0` when no fatal finding was recorded, `1` otherwise. The install-ring check sets `1` on a block past the ring or a WAD it cannot read; the ASET pass sets `1` when it finds a misrouted or true-ghost row, or cannot run.

### Options

| Option | Purpose |
|--------|---------|
| `--wad` | Primary WAD: the patch, or the single WAD to analyse. Default `output/data/vz-patch.wad` |
| `--base-wad` | Base game WAD (`vz.wad`) for overlay simulation. Setting it makes unresolved cross-references fatal |
| `--base-wad-dir` | Game `data/` dir; every non-patch WAD there has its ASET hash set loaded for cross-ref resolution, and its CSUM `meta` counted toward the install ring |
| `--audios-dir` | External streaming audio dir (PC `Data/Audios`); its `.pws` files are audited |
| `--audio-manifest` | `dlc_audio_manifest.json` for streaming-clip → `.pws` mapping. When omitted, `output/analysis/dlc_audio_manifest.json` is tried; a missing or unparseable manifest leaves the map empty without an error |
| `--rainbow-table` | `rainbow_table.json`, to annotate unresolved hashes with asset names. A file that fails to load is an error (exit `1`) |
| `--json-output` | Write the `SimulateReport` as pretty JSON (only when the consumption pass runs) |
| `--skip-aset` | Skip the ASET hash-ownership pass |
| `--skip-assets` | Skip asset consumption (ASET-only mode) |
| `--skip-audio` | Skip wavebank/soundbank consumption |
| `--audio-only` | Only audio + PWS (skip mesh/texture/layer consumption and the texture-buffer sweep) |
| `--limit` | Max ASET rows checked in the hash-ownership pass (0 = all) |
| `--asset-limit` | Max non-audio assets to consume (0 = all). A low limit also shrinks the texture-buffer sweep |
| `--jobs` | Parallel worker threads for block prefetch (0 = Rayon default) |
| `--progress-interval` | Log progress every N assets (default 100) |
| `--oob-only` | Accepted and never read (see gotchas) |

## Usage (library)

The simulation modules live in the crate's `[lib]`, so a linter or another tool can call the checks instead of shelling out to the binary. The three a caller most often wants:

```rust
use wad_simulator::{aset_validate, chunk_invariants, texture};

// Does every ASET row's hash actually live in the block it claims?
let stats = aset_validate::run_aset_hash_validation(wad_path, 0 /* limit: 0 = all */)?;

// Per-chunk record alignment and minimum sizes, each read from a disassembled handler.
let result = chunk_invariants::validate_chunk_invariants(container_bytes, "my_model");

// A texture BODY shorter than its dimension-derived mip chain: the check the linter reuses.
if let Some(why) = texture::texture_buffer_too_small(info_bytes, body_len, "my_texture") {
    eprintln!("fatal: {why}");
}
```

The whole pass is `simulate::run_simulate_with_options` (producing `SimulateReport`), and `simulate::simulate_exit_code(&report)` maps a report to the exit code, the same function the binary uses for its verdict. `names::RainbowTable::load` reads one table; `RainbowTable::load_many` merges several (earlier files win) and names the file that failed to load. `RainbowTable::load_harvested(path, rejected)` reads a table of names harvested from block bytes, keeping only identifier-shaped names (`mercs2_formats::hash::is_identifier_shaped`) and dropping every `(hash, name)` pair the `rejected` table lists; a rejected entry whose name does not hash to its key is an error. `RainbowTable::merge` adds another table's names for hashes not yet present (existing entries win). `install_ring::check_install_ring(&[&Path])` returns `Result<RingReport, String>`, the `RingReport` being (`ring`, `ring_from`, `blocks`, `overflows: Vec<Overflow { wad, block, entries }>`).

### Module map

| Module | Owns |
|--------|------|
| `install_ring` | The block-entry install-ring check: every block's entry count against the largest CSUM `meta` of the WADs given |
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
| `action_table` | ActionTable row-count check against the 1024-slot table (see gotchas) |
| `resident` | Resident singletons (watermap, fxdict) |
| `audio` | Wavebank + soundbank consumption, IMA ADPCM decode (a block is 64 frames per channel, the engine's `FUN_0083efd0` / `FUN_0083f110`) |
| `pws` | External `.pws` streaming audio audit (a clip is whole 36-byte mono or 72-byte stereo IMA blocks from a 16-byte boundary, so the file has no fixed stride) |
| `names` | Rainbow-table hash → name resolver (`pandemic_hash_m2`), the harvested-name filter and table merge |
| `progress` | Progress lines, always flushed to stderr |

### Game-gated tests

The `retail` feature builds two integration tests that read the retail `vz.wad` named by `vz_wad` in the repo-root `.mercs2-local.toml` (written by `scripts/find-vz-wad.sh --write`) and fail when it is missing: `effect_chunk_invariants` (every retail effect container passes the chunk invariants) and `xref_fan_in_measurement`. Run them with `cargo test -p wad_simulator --features retail`.

## Side binaries (RE / name recovery)

Besides `wad_simulator` itself, the crate ships focused reverse-engineering tools, run with `cargo run --release -p wad_simulator --bin <name> -- …`. They mine and crack the asset names the PC WAD strips, and extract audio. Every name they emit is a verified preimage (its `pandemic_hash_m2` lands on a real hash), and the recovered names belong in the shared rainbow table.

| Binary | Purpose |
|--------|---------|
| `aset_export` | Export every ASET row of one or more WADs (default the retail PC set under `game-files/`) with rainbow-table name candidates, an unresolved-hash CSV and a per-hash name dictionary. `--embed-tsv <path>` also writes the dictionary as `0xHASH<TAB>name`, the format of the Workshop's compiled-in `aset_names.tsv` |
| `aset_external_mine` | Mine asset-name preimages from sources outside the PC WAD (console WADs, ISOs, strings dumps); `--roster` crosses roster CSVs with the `<faction>_veh_<class>_<name>` grammar |
| `aset_namehunt` | Brute-force template names for the build-generated ASET hashes the rainbow table cannot resolve |
| `aset_target_crack` | Crack one unnamed hash at a time from the corpus vocabulary; prints the expected-collision count for every run. Bodies concatenate up to `--depth` words (default 3); `--anchor` forces one body word |
| `asset_gap_probe` | Find assets whose textures shipped but whose model did not, using the `X` / `X_dm` / `X_nm` / `X_sm` naming convention |
| `block_string_harvest` | Harvest plaintext identifiers from decompressed block payloads and hash them against unresolved ASET hashes |
| `name_expand` | Expand confirmed names into unknown siblings via slot grammars, run to a fixpoint |
| `registry_hash_dump` | Decode an x32dbg dump of the engine's global name-hash registry (`0x00DF6B88`) to CSV: `registry_hash_dump <dump_dir> <rainbow_table.json> <out.csv> [extra_names.txt]` |
| `sfx_extract` | Extract embedded SFX wavebanks (weapons/vehicles/ambience) to named `.wav`; `--list` reports without writing |
| `sfx_namecrack` | Brute-force SFX cue names from the `<bank>_<action>[_nn][_npc]` grammar; `--emit` writes a rainbow-table fragment |
| `sfx_route_probe` | Dump one block's full cue → track → sound-group → wave routing |
| `vo_extract` | Extract spoken VO from the PC build to named `.wav` (`--wad` and `--audios` required) |
| `vo_stream_extract` | Extract the streamed VO out of `vo_stream.<lang>.pws` (`--wad` and `--pws` required) |
| `vo_console` | Extract per-line VO for every language from the console (big-endian) build |
| `cue_probe` | For each wavebank the cues reach, the highest wave index its groups name |
| `soundbank_probe` | Parse a VO character soundbank and find its wave table into the `.pws` (`--wad` and `--pws` required) |
| `wavebank_scan` | Find every wavebank (or, with `--type-hash`, other) container in a WAD by walking blocks rather than trusting ASET (`--wad` required) |
| `wavebank_layout_probe` | Score the candidate wavebank clip-record layouts against every shipped bank |

`aset_export` (without `--rainbow`), `sfx_extract`, `sfx_namecrack`, `vo_extract`, `vo_stream_extract` and `wavebank_scan` assemble their name tables from three homes:

- the `rainbow_table` key of the nearest `.mercs2-local.toml`;
- the name fragments committed in the Workshop crate, `crates/mercs2_workshop/data/` (`aset_discovered_names.json` for all six; `aset_expanded_names.json` for `vo_extract` and `vo_stream_extract`; `aset_export` adds `aset_expanded_names.json`, `aset_external_names.json`, `aset_roster_names.json` and `aset_variant_names.json`);
- `data/aset_block_strings.json` under the `.mercs2-local.toml` `notes_docs_dir` key, read through `RainbowTable::load_harvested` against `crates/mercs2_workshop/data/rejected_names.json`, so only identifier-shaped names that are not rejected are kept.

`cue_probe` loads only the `rainbow_table` key and the unfiltered `data/aset_block_strings.json` under `notes_docs_dir`. A missing key, or a table in the set that does not load, is an error naming it. A table file without a `pandemic_hash_m2` object is an error. `aset_external_mine` and `name_expand` write by default into `crates/mercs2_workshop/data/` (`aset_external_names.json`, `aset_expanded_names.json`). `aset_export` fails on a `--wad` path that is not a file.

### SFX routing

Weapon, vehicle and ambience banks ship their samples inside their own block (IMA-ADPCM or PCM16). A wave is named through the cue that plays it, found the way the engine finds it: `sounddb` entry `{guid, soundbank, cue index}` → the `soundbank` cue → its tracks' sounds → the sound group → the group's waves. Reading `sounddb` alone misses most waves; the group table in the `soundbank` (`0x9F8BCA10`) is what reaches them.

```bash
cargo run --release -p wad_simulator --bin sfx_route_probe -- --block wpn_pistol
cargo run --release -p wad_simulator --bin sfx_namecrack -- --wad game-files/vz.wad --filter wpn_ --emit output/sfx_names.json
cargo run --release -p wad_simulator --bin sfx_extract -- --wad game-files/vz.wad --filter wpn_ --names output/sfx_names.json
```

`sfx_extract` names unresolved cues `cue_<hash>` rather than dropping them; `--global-cues` (default `true`) routes through every `sounddb` and `soundbank` in the WAD, since a group may play another block's waves.

## Key concepts / gotchas

These are engine traps the simulator models.

- **ASET rows key on a small `type_id`, not the type hash.** Each 16-byte row is `{ asset_hash, secondary_ref, packed_ref, type_id }`, where `packed_ref = { block_index:hi16, sub_offset:lo16 }` on PC/LE. Filtering ASET rows by a type *hash* like `0xE5273C14` matches nothing, silently: `sounddb` is `type_id == 13`, `wavebank` is `6`. The hashes are what appear on the UCFX entries inside a block.

- **`sub_offset` is a byte offset, not an index.** `sub_offset == 0xFFFF` marks a PRIMARY entry (resolve by hash in `block_index`); otherwise it is the **byte offset** of the asset's sub-resource descriptor inside the decompressed block. The authoritative check is hash-ownership. An earlier validator read the low 16 bits as an entry-table index; on retail `vz.wad` that model held for 10 of 10,798 non-primary entries and flagged the rest falsely, so it was removed.

- **`--oob-only` is a no-op.** It is still parsed but nothing reads it; the validator it drove is the one described above.

- **Streaming textures may point past their block.** 92 retail sub-entries have a `sub_offset` past the end of their decompressed block. All are streaming textures (type 27): the in-WAD block is a small descriptor and `sub_offset` indexes the external texture stream. They are counted as informational.

- **Call `texture_buffer_too_small`; do not reimplement it.** A fully-resident texture must carry, inline in BODY, the mip chain its claimed mip count (`INFO[6]`) implies. The engine's reader does not check BODY's size, so a shorter one over-reads the block buffer into whatever follows (`texture.rs`, the function's doc). Retail ships 9,562 legitimately short *streamed* bodies, and the predicate's two gates exist to not flag those.

- **The ActionTable check is a row-count heuristic.** For type `0x207359C7` (type_id 11), the `ActionTable` table (`0x6802C321`) is flagged when its INFO row count exceeds 1024. The engine's `FUN_0067cfb0` builds a fixed 1024-slot table (mask `0x3FF`) per **key column**, inserting that column's distinct values, so the livelock at `0x0067D130` needs a single key column with more than 1024 distinct values; a large row count alone does not trigger it. The finding is counted as a structural violation and therefore sets exit `1`; confirm distinct values per key column before treating it as a blocker. The module header records a live per-call trace of `FUN_0067cfb0` during the dlc01 boot in which no table overflowed (the DLC ActionTable: 1035 rows, two key columns of about 303 distinct values each).

- **Fatal vs advisory drives the exit code.** Fatal: access violations (including a block that fails to decompress), decode errors, `texture_buffer_too_small`, position/vertex/bounds/structural violations, unresolved cross-references (**only** with `--base-wad`), and UCFX issues naming codec `0x05`, codec `0x01`, XMA or a streaming clip. The heuristic `*_advisory`, `needs_investigation` and `dlc_texture_provenance` results are reported but excluded.

- **Unresolved cross-references are only fatal with `--base-wad`.** A patch analysed alone is expected to reference hashes it does not ship. A hash counts as resolved when it is a top-level ASET asset in the overlay, in any `--base-wad-dir` sibling's ASET, or the name hash of a parsed block's internal entry. Cross-reference sources come from the non-audio consumption pass, so `--audio-only` and `--skip-assets` remove the check and `--asset-limit` shrinks it.

- **Colliding name hashes resolve last-wins.** When one block carries two assets under one name hash, the type the simulator dispatches on is the last one loaded, matching the engine's resident asset map, which overwrites on insert.

- **Asset names are not in the PC WAD.** The WAD stores only `pandemic_hash_m2(name)`. Names come back via `--rainbow-table`, whose entries the side binaries mine and crack. An unnamed hash is missing from the table, not from the WAD. The rainbow table changes labels only, never counts, findings or the exit code.

- **`mercs2_audio` is decode-only here.** It is pulled in with `default-features = false`: these CLIs never open an output device, and linking `cpal → alsa-sys` breaks the 32-bit cross-build and would give the CLI a runtime ALSA dependency it never calls.

## See also

- [mercs2_quartermaster](mercs2_quartermaster): the Shipment linter/builder that reuses this crate's predicates
- [wad_builder](wad_builder): produces the overlay WAD you feed to the simulator
- [mercs2_formats](mercs2_formats): the FFCS/SGES/UCFX parsing stack underneath everything here
- [mercs2_audio](mercs2_audio): wavebank/soundbank decode used by the audio pass
- [Shipment-Authoring](Shipment-Authoring) · [Quartermaster-Workflow](Quartermaster-Workflow) · [Getting-Started](Getting-Started)
