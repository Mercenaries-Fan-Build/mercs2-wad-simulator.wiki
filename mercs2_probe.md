# mercs2_probe

Headless WAD diagnostic and export tool — it interrogates the retail `vz.wad` and prints or emits what is actually on disk, and never opens a window.

**Kind:** binary-only crate (one multiplexed CLI plus dozens of single-purpose dev bins). **Maturity:** mature — a large, actively-used investigation toolkit with real, cross-referenced diagnostics, not stubs. **Depends on:** [mercs2_engine](mercs2_engine) (the diagnostics themselves live in `mercs2_engine::diag`, plus `wad`/`mesh`/`worldutil`), [mercs2_formats](mercs2_formats) (`orchestrator`, `placement`, `save`, `hash`, `ucfx`), [mercs2_core](mercs2_core) (the streaming fold used by `overlays`), plus `png` and `serde_json`.

## What it is / why it exists

`mercs2_probe` is where the diagnostics that used to clutter the engine's `main.rs` went to live. They were carved out of `mercs2_engine`, made render-agnostic, and re-exposed here as subcommands: each reads the WAD and prints or emits its analysis, then exits — no renderer, no window, runnable in CI or over SSH.

The guiding principle is stated in the README: **`vz.wad` is the oracle.** Nothing in this crate reimplements exe behavior; it *interrogates the data the exe consumes*. When a format claim needs settling, you point a probe at the retail archive and read back the ground truth. Many of the dev bins exist precisely to falsify or confirm a specific documented claim (`indx_dump` was written to falsify a line in `accessory_bone_binding_B.md`; `mesh_probe` cross-references the UCFX tag registry).

Two kinds of executable ship from the crate:

1. **`mercs2_probe` itself** (`src/main.rs`) — one subcommand per diagnostic. Most delegate straight to a `mercs2_engine::diag::*` entry point; a handful (`extract`, `dump-block`, `find-placement`, `hier`, `bone-census`, `overlays`, `save-dump`) are implemented in `main.rs`.
2. **Dozens of dev bins** under `src/bin/` — each a standalone investigation of one question, run with `cargo run -p mercs2_probe --bin <name>`.

## Where it fits

This is a **Diagnostics & Analysis** crate. It sits downstream of the engine and formats libraries and consumes them read-only:

- **Depends on** [mercs2_engine](mercs2_engine) for `diag` (the subcommand bodies), `wad` (archive open / block decompress / container extract / `resolve_vz_wad`), `worldutil` (hash parsing, rainbow names, overlay fold), `mesh`, and `asset::AssetSource`; [mercs2_formats](mercs2_formats) for `orchestrator` (HIER/SWIT/destruction parsing), `placement`, `save`, `hash`, and `ucfx`; [mercs2_core](mercs2_core) for the `StreamingManager` catalog fold behind `overlays`.
- **Nothing depends on it** — it is a leaf tool, not a library. It has no `[lib]`; every entry point is a binary.

It is the interactive sibling of [loadprobe](loadprobe) (which analyses a game *log* after the fact) and a peer of [mercs2_reassemble](mercs2_reassemble) and [anim_patch](anim_patch). Where the mod-authoring tools ([wad_builder](wad_builder), [mercs2_quartermaster](mercs2_quartermaster), [wad_simulator](wad_simulator)) *write* archives, `mercs2_probe` is the instrument you point at one to see what it really contains.

## Usage

`vz.wad` auto-discovers from the EA Games registry key; override it on the main binary with `--wad <path>` (accepts the install root, its `data` folder, or the `vz.wad` file itself), or set `VZ_WAD` — which the dev bins honor too, via `wad::resolve_vz_wad`.

```
HKLM\SOFTWARE\WOW6432Node\EA Games\Mercenaries 2 World in Flames\Install Dir
```

### The multiplexed binary

```bash
# archive census
cargo run -p mercs2_probe -- wad-list
cargo run -p mercs2_probe -- comp-probe
cargo run -p mercs2_probe -- comp-dump HibernationControl

# a model's bone tree, names resolved, CSV alongside
cargo run -p mercs2_probe -- hier --model 0x39AF17DC --csv hier.csv

# pull one container / one block out to disk
cargo run -p mercs2_probe -- extract --model 0x39AF17DC model.bin
cargo run -p mercs2_probe -- dump-block 667 block667.bin

# hunt a hash / a string / a placement across every block
cargo run -p mercs2_probe -- scan-hash 0xA3CD72A7
cargo run -p mercs2_probe -- find-placement villa

# save files: header + decompressed Lua payload, and the vz_state overlay fold
cargo run -p mercs2_probe -- save-dump "C:/.../save0.profile" cash
cargo run -p mercs2_probe -- overlays "C:/.../save0.profile"

# Scaleform movies out of the WAD
cargo run -p mercs2_probe -- gfx-extract

# explicit WAD
cargo run -p mercs2_probe -- --wad D:/game/data/vz.wad comp-probe
```

The full subcommand set (matched in `main()`):

| subcommand | what it does |
|---|---|
| `c3-meta <out.ndjson>` | `diag::c3_meta` |
| `placement-hashes <out.json>` | `diag::placement_hashes` |
| `export-c3-obj [outdir]` | `diag::export_c3_obj` |
| `terrainmesh-probe [block]` | `diag::terrainmesh_probe` |
| `terrain-probe` / `terrain-consumer` | `diag::terrain_probe` / `diag::terrain_consumer_scan` |
| `wad-list` | `diag::wad_list` |
| `wad-meshes [--model H]` | `diag::wad_meshes` |
| `placement-probe` / `placement-names` | `diag::placement_probe` / `diag::placement_names` |
| `world-index` / `stream-probe` | `diag::world_index_probe` / `diag::stream_probe` |
| `animdiag` / `animcheck` / `skincheck` `[--model H] [--index I]` | the animation diagnostics |
| `trackmap [--model H] [--index I] [--clip H]` | `diag::trackmap` |
| `entity-find [0xKEY ...]` | `diag::entity_find` |
| `comp-probe` / `comp-dump [Name]` | reflection-component census / dump (`comp-dump` defaults to `HibernationControl`) |
| `block-grep <needle>` | `diag::block_grep` |
| `scan-hash <0xH ...>` / `find-ref <0xH ...>` | `diag::scan_hash` / `diag::find_ref` |
| `block-probe <index>` | `diag::block_probe` |
| `veg-census` / `tree-census` | foliage instancing censuses |
| `gfx-extract [outdir]` | `diag::gfx_extract` — dumps the Scaleform movies (default `output/gfx_movies`) |
| `ucfx-check <blk.bin> [--entry N]` | walk a decompressed block, report UCFX issues |
| `extract --model 0xHASH [out.bin]` | `wad::extract_container` → file |
| `dump-block <index> [out.bin]` | `wad::decompress_block_index` → file |
| `find-placement <name-substring>` | scans blocks `0..6000`, prints every placement whose name matches |
| `hier --model 0xHASH [names.txt] [--csv path]` | HIER bone tree with name resolution |
| `bone-census [names.txt] [--csv P] [--wads a.wad,b.wad] [--skeleton-csv P]` | every HIER node in every model, across a WAD stack |
| `overlays <profile-path>` | resolves a save's active `vz_state` layers and folds them through the real streaming catalog |
| `save-dump <profile-path> [grep-needle]` | parsed `.profile` header + the decompressed SaveSingleton Lua payload |

With no subcommand (or `-h` / `--help` / `help`) it prints usage and exits 2; a failing diagnostic exits 1.

### The dev bins

Each is a focused investigation, taking a **model name** (hashed with `pandemic_hash_m2`) or a `0xHASH`, positionally:

```bash
cargo run -p mercs2_probe --bin sm_dump      -- ch_veh_tank_ztz98
cargo run -p mercs2_probe --bin lod_chunks   -- ch_veh_tank_ztz98
cargo run -p mercs2_probe --bin node_witness -- ch_veh_tank_ztz98
cargo run -p mercs2_probe --bin gate_probe   -- oc_veh_helicopter_md500
cargo run -p mercs2_probe --bin charanim                          # defaults to pmc_hum_mattias_v3
cargo run -p mercs2_probe --bin aset_probe   -- 0x9FCAE910 0x89D8DE72
cargo run -p mercs2_probe --bin model_namer  -- --emit fragment.json
```

They cluster into:

- **Model assembly / LOD**: `lod_chunks`, `lodchain_probe`, `model_blocks`, `segm_join`, `assembly_probe`, `assembly_check`, `overlap_probe`, `stray_probe`, `viewstate_probe`, `header_diff`, `rigid_probe`.
- **Node binding** (which HIER node places which mesh): `indx_dump`, `segfix_probe`, `segm_probe2`, `node_witness`, `place_probe`, `hier_dump`, `hier_chain`.
- **Destruction / draw gate**: `sm_dump`, `gate_probe`, `govern_probe`, `seedcmp`, `mesh_probe`.
- **Animation**: `action_table_probe`, `charanim`, `clipbind`, `swim_clip_probe`.
- **Textures / materials / FX / lights**: `tex_dump`, `texcmp`, `mtrl_probe`, `fx_probe`, `light_probe`.
- **Archive / naming**: `aset_probe`, `model_namer`.
- **Water**: `watermap_probe`.

## Key concepts / gotchas

- **`--wad` is a main-binary flag only.** The multiplexed binary parses `--wad`; the dev bins do not. But every dev bin now resolves the archive through `wad::resolve_vz_wad(None)`, so **`VZ_WAD` overrides them all** (install root, its `data` folder, or the file itself). This is why they became runnable off Windows and from copied-off installs — they previously hit the EA Games registry key directly and panicked without it.
- **Flags are positional-value pairs.** `flag_val` reads the token *immediately after* `--wad` / `--model` / `--index` / `--clip` / `--csv`, and `first_positional` skips exactly those flags and their values. A flag value that itself starts with `--` is rejected.
- **`aset_probe` exists because `extract_container` resolves only one ASET row** (primary, else any) and slices one span from one block. If an asset's rows span several blocks, that call returns a *fragment, not the asset* — `aset_probe` enumerates every row a name-hash owns.
- **`model_namer` never asks "is this hash anywhere in ASET".** 32-bit `pandemic_hash_m2` collides freely, so a global lookup would fabricate names. It only tests whether a candidate generated from *this model's own materials* hashes to *this model's* hash — a few hundred candidates against one target.
- **`hier` name resolution is rainbow-table first, then an optional plain-text candidate file** (one string per line, hashed with `pandemic_hash_m2`, accepted only if the hash is actually present in this model's HIER). Unresolved nodes print `?`.
- **`find-placement` brute-scans blocks `0..6000`** and stops after 96 consecutive decompress failures.
- **`tex_dump` writes uncompressed BMP on purpose** (no extra deps) and lives in its own binary so it isn't locked by a running game.
- **`watermap_probe`'s Layer 0 × Layer 1 cross-tab is a regression guard on the 44-byte `watr` header.** Read the header as 36 bytes and two header floats get consumed as height samples, sliding the whole field two cells against the wet mask — nothing errors, the census still looks plausible, and ~4,681 shoreline cells (7% of the map) silently land on the wrong side of the waterline. The invariant is: a cell is wet **iff** its height is not the dry sentinel; the misalignment rows must read `0`. The same singleton only resolves via `AssetSource::extract_singleton` — its ASET row is named for the resident group, and asking for `pandemic_hash_m2("watermap")` *as a name* is the miss that once printed "no watermap in WAD (swim disabled)" on an archive that ships one. (That value is the TYPE hash, never an asset name.)
- **`health_probe` was removed (2026-07-26)** and replaced by `seedcmp`. It assembled geometry from the resident block alone — which for a vehicle is the far-LOD proxy (the "371-triangle tank") — so its per-health-band counts described the coarse stand-in, not what the engine draws, and read as a phantom destruction bug. Measure through the full LOD chain (`Model::load`, as `govern_probe` does) and the shape is correct. If a per-health probe is wanted again, name it for what it measures and load the LOD chain.

## See also

- [loadprobe](loadprobe) — the log-side counterpart: quantifies how far a game boot got from `pmc_blackbox.log`.
- [mercs2_reassemble](mercs2_reassemble), [anim_patch](anim_patch) — sibling Diagnostics & Analysis tools.
- [mercs2_engine](mercs2_engine) — home of `diag`, `wad`, `worldutil`; the probes are thin CLI wrappers over it.
- [mercs2_formats](mercs2_formats) — `orchestrator`, `placement`, `save`, `hash`, `ucfx` parsers the probes read through.
- [mercs2_destruction](mercs2_destruction) — the state machine `sm_dump` / `gate_probe` / `seedcmp` interrogate.
- [Architecture](Architecture), [Getting-Started](Getting-Started).
