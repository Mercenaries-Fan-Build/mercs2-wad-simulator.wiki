# ucfx_byteswap

Converts one *decompressed* Mercenaries 2 UCFX block from a console big-endian WAD (Xbox 360 or PS3) to the PC little-endian format. The converter itself lives in [mercs2_formats](mercs2_formats) as `mercs2_formats::be_to_le`; this crate re-exports it under its original module paths and puts a CLI on top.

**Kind:** library + binary (both named `ucfx_byteswap`), version 3.0.2, plus three terrain investigation binaries. **Dependencies:** [mercs2_formats](mercs2_formats) (the `be_to_le` converter, chunk tags, type hashes, schema parsing, Mercs2 CRC32, texture size math) and `clap 4.5`. No external program is run on any path.

## Scope

The console discs and the PC disc ship the **same** assets baked for opposite endianness. That makes a console WAD the oracle for anything the PC bake dropped, and the source for console-only content (the DLC) — but only if a console block can be put into the shape the PC engine expects. This is that conversion.

**It is not a blind `swap_bytes` sweep.** Several embedded payloads inside a UCFX block change *shape*, not just byte order. A flat u32 swap corrupts them in ways that pass a size check but crash the loader (the Havok classname case below is the canonical example). So the converter is structure-aware: it parses the entry table and descriptor tables, dispatches on chunk tag and container type, swaps ECS component fields at their *schema-declared* widths, and re-encodes the payloads that genuinely need rebuilding.

Anything it couldn't convert with a typed swap is surfaced rather than swapped silently — unknown schema type codes, `schm` parse failures, catch-all u32 fallbacks, and registered-but-unvalidated tags all flow into the [coverage report](#traps). A body that took a fallback path may well be converted *wrong*; the report makes that visible.

The code began as the Rust port of the Python pipeline that first proved the conversion; the module headers name their sources (`convert` ← `tools/ucfx_be_to_le.py`; `havok` ← its `_convert_havok_be_to_le` plus `tools/hk_class_layouts.py`; `aset` ← `tools/dlc_port.py` and the final compose in `tools/ffcs_patch_wad.py`).

**Input must already be decompressed.** WAD-level decompression and reassembly belong to [wad_simulator](wad_simulator) / [wad_builder](wad_builder) and `mercs2_formats::sges`; this crate takes raw block bytes and returns raw block bytes.

## Usage

### Library

`src/lib.rs` is `pub use mercs2_formats::be_to_le::{aset, audio, convert, ecs, havok, lua, report, texture, validate};`, so `ucfx_byteswap::convert::…` and `mercs2_formats::be_to_le::convert::…` name the same code. A caller can depend on [mercs2_formats](mercs2_formats) directly; `be_to_le`'s `foliage`, `ps3_model`, `ps3_native`, `ps3_scrub` and `watermap` submodules are reached only through it.

The public entry point is `convert::convert_block`:

```rust
pub fn convert_block(
    be_data: &[u8],
    dry_run: bool,
    report: Option<&mut SchemaCoverageReport>,
    schemas: Option<&ComponentSchemas>,
    tables: Option<BlockTables>,
) -> Result<Vec<u8>, String>
```

- `schemas` — the PC bake's ECS class layouts (`ecs::ComponentSchemas::from_vz_wad(path)`). A block holding a compact ECS container (every console `worldentity`) errors when it is `None`.
- `tables` — what the block needs from the whole archive (`texture::BlockTables`): the archive's `TextureTable`, the rung the block's path names, and the archive's streamed banks (`audio::StreamTable`). A block holding a big-endian texture, a PS3 `SSPU` model (which takes its material flags from the table) or a streamed wavebank errors when it is `None`.

Convert a block and check the result:

```rust
use std::path::Path;
use ucfx_byteswap::{convert, ecs::ComponentSchemas, validate};

let be_block: Vec<u8> = std::fs::read("block_be.bin")?;
let schemas = ComponentSchemas::from_vz_wad(Path::new("vz.wad"))?;   // the PC vz.wad

// No archive tables: fine for a block with no texture, PS3 model or streamed bank.
let le_block = convert::convert_block(&be_block, false, None, Some(&schemas), None)?;

for err in validate::validate_converted_block(&le_block) {
    eprintln!("{:?}", err);
}
std::fs::write("block_le.bin", &le_block)?;
```

With a schema coverage report (printed to stderr):

```rust
use ucfx_byteswap::{convert, report::SchemaCoverageReport};

let mut rpt = SchemaCoverageReport::default();
let le_block = convert::convert_block(&be_block, false, Some(&mut rpt), Some(&schemas), None)?;
rpt.print_report();
```

Batch callers silence the per-entry diagnostics via the `QUIET` flag:

```rust
ucfx_byteswap::convert::QUIET.store(true, std::sync::atomic::Ordering::Relaxed);
```

ASET sub-entry recompute (the `packed_block_ref` computation, ported from `dlc_port.py`):

```rust
use ucfx_byteswap::aset::{AsetEntry, recompute_block_aset_subs};

let mut entries = vec![
    AsetEntry { asset_hash: 0x1234_5678, u32_2: 0, primary: false, in_base: true },
];
let counts = recompute_block_aset_subs(&le_block, &mut entries);
println!("{} preserved, {} resolved, {} unresolved",
         counts.preserved, counts.resolved, counts.unresolved);
```

Lower-level entry points exist for callers that already have an embedded payload in hand: `havok::convert_havok_be_to_le` / `havok::convert_phy2_be_to_le`, `audio::convert_wavebank_data` / `convert_soundbank` / `convert_sounddb`, `lua::convert_binn_be_to_le` / `luaq_be_to_le`, `texture::untile_dxt_chain`, and `convert::convert_ecs_container`.

### Module map

| Module | Owns |
| --- | --- |
| `convert` | Block-level BE→LE conversion: `convert_block`, `convert_ecs_container`, and the `QUIET` diagnostics flag. |
| `ecs` | ECS containers at the widths they are read: `ComponentSchemas` (the class layouts, `from_vz_wad`), `is_compact`, `read_records`, `ecs_containers`. |
| `texture` | Console textures: `TextureTable` (every texture of an archive, read before any block converts), `BlockTables`, the chunk listers `block_chunks` / `typed_chunks` / `texture_chunks`, and `untile_dxt_chain`. |
| `audio` | Console wavebank → PC PCM16 wavebank (`convert_wavebank_data`, `normalize_embedded_wavebank_clip`, `transcode_mp3_raw_to_pcm16`); streamed banks re-encoded as a PC `.pws` (`PcStream`, `StreamTable`); soundbanks and sounddbs field by field (`convert_soundbank`, `convert_sounddb`). |
| `havok` | Havok 5.5.0-r1 (HK550) packfile conversion: `convert_havok_be_to_le`, `convert_phy2_be_to_le`, `validate_phy2`. |
| `lua` | Lua 5.1 `BINN` bytecode BE→LE: `convert_binn_be_to_le` swaps the BINN metadata and converts the chunk with `luaq_be_to_le`; `luaq_offset` finds the chunk in a body. |
| `validate` | Post-conversion checks on an LE block; returns `Vec<ValidationError>`. |
| `aset` | ASET `packed_block_ref` sub-entry computation: `recompute_block_aset_subs`, `strip_xbox_sub_entry`, `AsetEntry`, `RecomputeCounts`. |
| `report` | `SchemaCoverageReport` — per-component schema field coverage, unknown type codes, fallback / needs-investigation tags. |

### CLI

```bash
# convert one decompressed BE block; --vz-wad (the PC vz.wad) is needed when it holds a compact ECS container
ucfx_byteswap block_be.bin --output block_le.bin --vz-wad /path/to/pc/vz.wad

# pipe mode (suppresses the informational progress lines on stdout)
cat block_be.bin | ucfx_byteswap --stdin --stdout > block_le.bin

# parse + report, write nothing
ucfx_byteswap block_be.bin --dry-run

# validate an already-LE block (stage-2 / retail blobs); no conversion
ucfx_byteswap block_le.bin --validate-only

# schema field coverage report (stderr)
ucfx_byteswap block_be.bin --output out.bin --report-schema-coverage

# validation errors are fatal (exit 2, nothing written)
ucfx_byteswap block_be.bin --output out.bin --strict

# skip the post-conversion validation pass
ucfx_byteswap block_be.bin --output out.bin --no-validate

# untile a raw tiled Xbox DXT BODY into a PC-linear mip chain
ucfx_byteswap tiled_body.bin --untile-tex \
    --tex-w 512 --tex-h 512 --tex-fourcc DXT5 --tex-mips 10 --output linear.bin

# ASET sub-entry recompute (stdin -> stdout, binary protocol; see traps)
ucfx_byteswap --stdin --aset-recompute < aset_protocol.bin > updated_u32_2.bin
```

| Flag | Meaning |
| --- | --- |
| `[INPUT]` | Input decompressed BE block file (omit with `--stdin`). |
| `-o, --output <OUTPUT>` | Output LE block file (omit with `--stdout`). |
| `--stdin` / `--stdout` | Read input from stdin / write output to stdout. |
| `--dry-run` | Parse and report without writing output. |
| `--no-validate` | Skip validation of the converted output. |
| `--strict` | Validation errors are fatal (exit 2, nothing written). |
| `--report-schema-coverage` | Print the schema field coverage report after conversion. |
| `--validate-only` | Validate an existing PC LE block; no conversion. |
| `--aset-recompute` | ASET sub-entry recompute mode (stdin → stdout). |
| `--untile-tex` + `--tex-w`, `--tex-h`, `--tex-fourcc`, `--tex-mips` | Untile a raw tiled Xbox DXT BODY (`DXT1`, `DXT3` or `DXT5`); requires all four plus `--output`. |
| `--vz-wad <VZ_WAD>` | The PC `vz.wad` whose `schm` chunks lay out compact ECS containers. |

Mode selection is a fixed priority ladder: `--aset-recompute`, then `--untile-tex`, then `--validate-only`, then default conversion. The flag reference, combination rules and failure table are in `docs/cli/ucfx_byteswap.md` in the code repo.

The crate also carries three terrain investigation binaries in `src/bin/` (`terrain_audit`, `terrain_count`, `terrain_provenance`) that check the terrainmesh re-encode against real Xbox-BE / PC-retail bytes.

## What the converter does per block

1. Read the BE entry table (`entry_count` u32, then N × 16-byte rows: name / type / size / field_c) and re-emit it LE.
2. Route whole containers by type first: a texture through the archive's `TextureTable`; a `model` or `scrub` carrying PS3 `SSPU` segments through `ps3_model` / `ps3_scrub`; `foliage`, `watermap`, soundbank and sounddb through their field-by-field converters.
3. Otherwise parse each entry's UCFX descriptor table and dispatch on the chunk tag:
   - **ECS bodies** (`Layer` `0xE6B81A54`, `WorldEntityData` `0x5647C35D`, `GuidMap` `0x140E8728`): each field swapped at its *schema-declared* width — from the container's own `schm`, or for the compact form from the PC layouts in `ComponentSchemas`.
   - **Generic containers** (Mesh, Animation, Script, effects, …): tag-aware dispatch, including a `stringdb`'s `STRS` and a `lineregion` polygon.
4. Run the special-case re-encodes below.
5. Recompute container sizes, reframe offsets, and rewrite the `CSUM` trailers.

Special cases that **resize or rewrite** a body rather than swap it:

| Payload | What happens |
| --- | --- |
| Havok packfile (`ANIM`, `PHY2`) | Section-aware convert. A wholesale u32 swap scrambles the ASCII `__classnames__` strings; the loader then fails to find the class by name (`STATUS_OBJECT_NAME_NOT_FOUND` → access violation). `havok` swaps the header / section headers / classname signatures as u32, leaves the classname strings and `__types__` raw, and converts `__data__` with per-class field widths. A `PHY2` chunk's trailing collision wrapper is swapped as u32 after the packfile. |
| Texture | Each rung's `BODY` holds exactly the mips its `INFO` mask names; Xbox surfaces are untiled from 32-block macrotiles (mips under 32 texels share one tail surface), a 42-byte Xbox `INFO`'s fold of `_P000` into `_P001` is put back, normals are re-encoded, and a 34-byte PC `INFO` is written. Needs the archive's `TextureTable`, since a rung's mips can live in another block. |
| Wavebank | Each embedded clip is decoded by the codec byte at record `+0x06` and emitted as interleaved little-endian PCM16 (`format = 0x02`, `data_size = frames × channels × 2`): PCM (`0x00`) is a BE→LE byte swap; MP3 (`0x0C`, PS3) is decoded in Rust by `nanomp3`; XMA (`0x01`) and XMA2 (`0x05`, Xbox 360) are refused, naming the codec. A streamed bank's records are replaced by those of its `PcStream`: every clip of its console `.pws` decoded and re-encoded as PC lays out a `.pws`. |
| Lua bytecode (`BINN`) | Not a swap in place: the chunk is decoded whole by `mercs2_formats::luachunk`, set little-endian and encoded again. May resize. |
| Mesh vertex declaration | Xbox 12-byte element records → the 8-byte PC `D3DVERTEXELEMENT9` array. A PS3 compact decl (`03 00 …`) outside the native terrain path fails with a PS3-specific error naming the pattern. |
| PS3 model / scrub | A PS3 group draws as SPU segments with half-float positions and compressed indices; `ps3_model` rebuilds one interleaved vertex buffer and one strip per group. `ps3_scrub` writes each tuft 16 times with its copy number in `TEXCOORD.z`, as the PC instanced draw expects. |
| Terrainmesh (`0x7C569307`) / low-res terrain (`0x1602815C`) | A genuine re-encode: `STRM` vertices widen, indices are de-stripped, the whole data area is rebuilt and reframed. The PS3 containers of these two types that match one of the one-to-one compact-decl patterns are converted from the PS3 bytes alone (`ps3_native`). |
| `foliage`, `watermap` | Swapped field by field at each field's width: a word swap of the body transposes the `foliage` material's u16 pairs and scrambles the water mask bytes. |

After conversion, `validate` checks the output: entry-table integrity, `CSUM`, descriptor bounds, float sanity (NaN/Inf in `STRM`/`BNDS`), world-envelope on `BNDS`, `IBUF` index bounds, plus `DEPS`/`FXDICT`/`WATR` payload checks from `mercs2_formats::chunk_validate`.

## Traps

- **The CLI converts one block with no archive tables.** It always passes `tables = None`, so a block holding a big-endian texture, a PS3 `SSPU` model or a streamed wavebank fails from the CLI. Those need an archive-level driver such as [dlc_port](dlc_port), which builds the `TextureTable` and `StreamTable` across every block.
- **A compact ECS container needs the PC layouts.** Every console `worldentity` is compact (CHDR bit 2: no `schm`, names as hashes). Without `--vz-wad` (library: `schemas`), such a block fails to convert. The form is read from CHDR only.
- **No XMA decoder.** An Xbox 360 wavebank holding XMA or XMA2 fails to convert, naming the codec. The PS3 package is the input whose audio converts.
- **A flat swap on Havok is not a shortcut — it is a crash.** Swapping every u32 mangles the ASCII `__classnames__`, so the loader can't resolve the class by name and dies with `STATUS_OBJECT_NAME_NOT_FOUND` → AV.
- **Physics Havok classes are mostly unregistered.** The class-layout registry covers the animation classes plus `hkpMoppCode` (its `m_data` bytecode is a u8 array and must not be word-swapped) and `WpMeshShape16`; any other physics class in a `PHY2` packfile's `__data__` takes the u32 sweep. Treat other converted physics classes with corresponding suspicion.
- **Lua is converted at the bytecode level, never through source.** unluac emits Lua 5.2+ `goto`/labels on complex control flow, which the 5.1 compiler rejects. `mercs2_probe lua-convert-check` compares the Rust conversion against unluac's disassemble/assemble round-trip.
- **ASET field order is inverted between platforms.** PC/LE packs `{ block_index : hi16, sub : lo16 }`; the Xbox/BE source is `{ sub : hi16, block : lo16 }`. The Python pipeline mislabels these, which is the root of the recurring sub-field bugs — `aset` keeps the distinction explicit.
- **How `recompute_block_aset_subs` assigns each sub** (with `PRESERVE_PRIMARY_ASET_SUB = true`): a primary row, or one whose BE sub is `0xFFFF`, stays `0xFFFF`; a hash that exists in the base game is set to `0xFFFF` so the engine shares base's resident copy instead of allocating a duplicate texture cell (duplicates overflow the fixed 5120-slot pool → NULL pop at `0x4CC064` / streaming livelock); a DLC-new body-less stub keeps its BE sub-offset; a DLC-new row with a real local body gets its physical sub-entry index. The counts come back as `preserved` / `resolved` / `unresolved`.
- **The coverage report is the signal channel.** `--report-schema-coverage` lists unknown schema type codes, `schm` parse failures, components with no schema, non-ECS bodies that hit the catch-all u32 sweep, and registered-but-unvalidated tags flagged "REQUIRES DEEPER INVESTIGATION".
- **`--validate-only`** cannot be combined with `--dry-run`, `--report-schema-coverage`, or `--stdout`.
- **`--untile-tex` panics** (rather than exiting cleanly) when one of `--tex-w`/`--tex-h`/`--tex-fourcc`/`--tex-mips`/`--output` is missing; a FourCC other than `DXT1`/`DXT3`/`DXT5` exits 1 with an error naming it.
- **`--aset-recompute` protocol** (stdin): `[u32 n_entries]`, then n × `[u32 asset_hash][u32 u32_2][u8 primary][u8 in_base]` (10 bytes/row), then the decompressed LE block bytes. Output: n × `[u32 updated_u32_2]`.
- **Fixture tests.** `tests/integration_test.rs` round-trips the Havok payloads of two real shipped BE/LE fixture pairs (`anim_ks750`, `phy2_resident2`) byte for byte. The retail console conversions are gated in [mercs2_formats](mercs2_formats) (`texture_console_retail`, `ecs_console_retail`, `sound_console_retail`).

## Seams

- **Wraps** [mercs2_formats](mercs2_formats)`::be_to_le` — every line of conversion logic is there.
- **Consumed by** [dlc_port](dlc_port), the console DLC → PC WAD driver, which calls `convert::convert_block` in-process with the archive's tables rather than spawning the CLI.
- **Sits below the WAD layer** — [wad_simulator](wad_simulator) / [wad_builder](wad_builder) decompress blocks before they reach it.

## See also

- [mercs2_formats](mercs2_formats) — `be_to_le`, where the converter lives, and the type / tag / schema / CRC definitions it builds on.
- [dlc_port](dlc_port) — console DLC → PC WAD driver; the in-process consumer of `convert_block`.
- [havok_extract](havok_extract) — Havok asset extraction, adjacent to the HK550 packfile handling here.
- [wad_simulator](wad_simulator) / [wad_builder](wad_builder) — the WAD container layer that decompresses blocks before they reach this crate.
- [mercs2_mesh](mercs2_mesh), [mercs2_luac](mercs2_luac) — sibling Formats & Codecs crates.
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the broader porting pipeline this converter serves.
