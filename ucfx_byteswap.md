# ucfx_byteswap

Converts one *decompressed* Mercenaries 2 UCFX block from the Xbox 360 big-endian WAD format to the PC little-endian format — a structure-aware library with a thin CLI on top.

**Kind:** library + binary (both named `ucfx_byteswap`). **Maturity:** mature — a full, structure-aware converter with byte-for-byte round-trip tests against real shipped BE/LE fixtures, driven in-process by [dlc_port](dlc_port). **Key dependencies:** [mercs2_formats](mercs2_formats) (chunk tags, type hashes, schema parsing, Mercs2 CRC32, texture size math) and `clap 4.5`. Two external runtime tools are needed only on specific payload paths: `ffmpeg` (XMA audio) and a JRE + unluac (`BINN` Lua bytecode).

## What it is / why it exists

The Xbox 360 disc and the PC disc ship the **same** assets baked for opposite endianness. That makes the console WAD the oracle for anything the PC bake dropped — but only if you can flip a console block into the shape the PC engine expects. `ucfx_byteswap` is that flip.

The crucial point, stated up front in both the README and the module doc: **this is not a blind `swap_bytes` sweep.** Several embedded payloads inside a UCFX block change *shape*, not just byte order. A flat u32 swap corrupts them in ways that pass a size check but crash the loader (the Havok classname case below is the canonical example). So the converter is structure-aware: it parses the entry table and descriptor tables, dispatches on chunk tag, swaps ECS component fields at their *schema-declared* widths, and re-encodes the payloads that genuinely need rebuilding.

Just as important, anything it *couldn't* convert with a typed swap is surfaced loudly rather than swapped silently — unknown schema type codes, `schm` parse failures, catch-all u32 fallbacks, and registered-but-unvalidated tags all flow into a [coverage report](#the-coverage-report-is-the-honest-signal-channel). A body that took a fallback path may well be converted *wrong*; the design choice is to make that visible.

This crate is the Rust port of the Python pipeline that first proved the conversion. The module headers name their sources: `convert.rs` ports `tools/ucfx_be_to_le.py`; `havok.rs` ports its `_convert_havok_be_to_le` plus `tools/hk_class_layouts.py`; `audio.rs` ports `tools/pws_xbox_to_pc.py`; `aset.rs` ports `tools/dlc_port.py`.

## Where it fits

Part of the **Formats & Codecs** group, alongside [mercs2_formats](mercs2_formats), [mercs2_mesh](mercs2_mesh), and [mercs2_luac](mercs2_luac).

- **Depends on** [mercs2_formats](mercs2_formats) for the shared vocabulary — chunk tags, type hashes, schema parsing, Mercs2 CRC32, and texture size math — and reuses its `chunk_validate` for `DEPS`/`FXDICT`/`WATR` payload checks.
- **Depended on by** [dlc_port](dlc_port), the Xbox DLC → PC WAD driver, which calls `convert::convert_block` directly rather than spawning the CLI. That in-process path is the main consumer.
- **Sits below the WAD layer.** Input must already be decompressed; WAD-level container decompression and reassembly belong to [wad_simulator](wad_simulator) / [wad_builder](wad_builder). This crate takes raw block bytes and returns raw block bytes.

Conceptually adjacent porting/extraction crates it complements: [havok_extract](havok_extract) (Havok asset extraction), [dlc_port](dlc_port) (the driver), and [securom_unwrap](securom_unwrap) / [destruction_extract](destruction_extract) in the broader Xbox-to-PC pipeline. See [Xbox-to-PC-Porting](Xbox-to-PC-Porting).

## Usage

### Library

The public entry point is `convert::convert_block`:

```rust
pub fn convert_block(
    be_data: &[u8],
    dry_run: bool,
    report: Option<&mut SchemaCoverageReport>,
) -> Result<Vec<u8>, String>
```

Convert a block and check the result:

```rust
use ucfx_byteswap::{convert, validate};

let be_block: Vec<u8> = std::fs::read("block_be.bin")?;

// dry_run = false, no coverage report
let le_block = convert::convert_block(&be_block, false, None)?;

for err in validate::validate_converted_block(&le_block) {
    eprintln!("{:?}", err);
}
std::fs::write("block_le.bin", &le_block)?;
```

With a schema coverage report (the honest-signal channel):

```rust
use ucfx_byteswap::{convert, report::SchemaCoverageReport};

let mut rpt = SchemaCoverageReport::default();
let le_block = convert::convert_block(&be_block, false, Some(&mut rpt))?;
rpt.print_report();
```

Batch callers should silence the per-entry diagnostics via the `QUIET` flag:

```rust
ucfx_byteswap::convert::QUIET.store(true, std::sync::atomic::Ordering::Relaxed);
```

ASET sub-entry recompute (the `packed_block_ref` computation, ported from `dlc_port`):

```rust
use ucfx_byteswap::aset::{AsetEntry, recompute_block_aset_subs};

let mut entries = vec![
    AsetEntry { asset_hash: 0x1234_5678, u32_2: 0, primary: false, in_base: true },
];
let counts = recompute_block_aset_subs(&le_block, &mut entries);
println!("{} preserved, {} resolved, {} unresolved",
         counts.preserved, counts.resolved, counts.unresolved);
```

Lower-level entry points exist for callers who already have an embedded payload in hand (this is how the integration tests drive things): `havok::convert_havok_be_to_le` / `havok::convert_phy2_be_to_le`, `audio::convert_wavebank_data` and friends, and `lua::convert_binn_be_to_le`.

### Module map

| Module | Owns |
| --- | --- |
| `convert` | Block-level BE→LE conversion. `convert_block` is the public entry point; also exposes `untile_tiled_dxt_body` and the `QUIET` diagnostics flag. |
| `validate` | Post-conversion checks on an LE block; returns `Vec<ValidationError>`. |
| `havok` | Havok 5.5.0-r1 (HK550) packfile conversion: `convert_havok_be_to_le`, `convert_phy2_be_to_le`, `validate_phy2`. |
| `audio` | Xbox wavebank → PC IMA ADPCM: `convert_wavebank_data`, `transcode_pws_xbox_to_pc`, `transcode_xma_to_pc_ima`, `normalize_embedded_wavebank_clip`. |
| `lua` | Lua 5.1 `BINN` bytecode BE→LE via the unluac disassemble/reassemble round-trip: `convert_binn_be_to_le`. |
| `aset` | ASET `packed_block_ref` sub-entry computation: `recompute_block_aset_subs`, `strip_xbox_sub_entry`, `AsetEntry`, `RecomputeCounts`. |
| `report` | `SchemaCoverageReport` — per-component schema field coverage, unknown type codes, fallback / needs-investigation tags. |

### CLI

```bash
# convert one decompressed BE block
ucfx_byteswap block_be.bin --output block_le.bin

# pipe mode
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

# ASET sub-entry recompute (stdin -> stdout, binary protocol; see gotchas)
ucfx_byteswap --stdin --aset-recompute < aset_protocol.bin > updated_u32_2.bin
```

## What the converter actually does per block

1. Read the BE entry table (`entry_count` u32, then N × 16-byte rows: name / type / size / field_c) and re-emit it LE.
2. Parse each entry's UCFX descriptor table (tag + offset/size/fields) and dispatch on the chunk tag.
3. Convert the bodies:
   - **ECS bodies** (`Layer` `0xE6B81A54`, `WorldEntityData` `0x5647C35D`, `GuidMap` `0x140E8728`): locate the COMP `info`/`schm`/`data` triplets and swap each field at its *schema-declared* width. Components with no `schm` fall back to a hardcoded handler or a u32 sweep — and the fallback is **reported, not silent**.
   - **Generic containers** (Texture, Mesh, Animation, Script, …): tag-aware dispatch.
4. Run the special-case re-encodes below.
5. Recompute container sizes, reframe offsets, and rewrite the `CSUM` trailers.

Special cases that **resize or rewrite** a body rather than swap it:

| Payload | What actually happens |
| --- | --- |
| Havok packfile (`ANIM`, `PHY2`) | Section-aware convert. A wholesale u32 swap scrambles the ASCII `__classnames__` strings; the loader then fails to find the class by name (`STATUS_OBJECT_NAME_NOT_FOUND` → access violation). `havok.rs` swaps the header / section headers / classname signatures as u32, leaves the classname strings and `__types__` raw, and converts `__data__` with per-class field widths (u32 pointers/floats/enums, u16 refcounts/indices, u8 QuantizationFormat bytes and compressed bitstreams). |
| Texture `BODY` | GPU-tiled DXT → linear untile, plus a rebuilt 34-byte PC `INFO`. Shrinks the body, so the container is reframed. |
| Wavebank | Codec transcode. Mono Xbox-ADPCM (`0x05`) is a lossless nibble-swap; stereo is a full decode → re-encode; XMA (`0x01`) is decoded via `ffmpeg` on PATH → PCM → PC IMA (`0x02`). |
| Lua bytecode (`BINN`) | Not a swap. unluac disassemble → flip `.endianness BIG`→`LITTLE` → reassemble. May resize. |
| Mesh vertex declaration | Xbox 12-byte element records → the 8-byte PC `D3DVERTEXELEMENT9` array. |
| Terrainmesh (`0x7C569307`) / low-res terrain (`0x1602815C`) | A genuine re-encode: `STRM` vertices widen, indices are de-stripped, the whole data area is rebuilt and reframed. |

After conversion, `validate.rs` checks the output: entry-table integrity, `CSUM`, descriptor bounds, float sanity (NaN/Inf in `STRM`/`BNDS`), world-envelope on `BNDS`, `IBUF` index bounds, plus `DEPS`/`FXDICT`/`WATR` payload checks from `mercs2_formats::chunk_validate`.

## Key concepts / gotchas

These are the traps the README documents. Do not soften them.

- **Input must already be decompressed.** The crate takes raw UCFX block bytes; WAD-level decompression is somebody else's job ([wad_simulator](wad_simulator) / [wad_builder](wad_builder)).
- **A flat swap on Havok is not a shortcut — it is a crash.** Swapping every u32 mangles the ASCII `__classnames__`, so the loader can't resolve the class by name and dies with `STATUS_OBJECT_NAME_NOT_FOUND` → AV. The section-aware path in `havok.rs` exists precisely to avoid this.
- **Physics Havok classes are unregistered.** The class-layout registry (targeting Havok 5.5.0-r1, 32-bit, HK550) covers the **animation** classes only. A `PHY2` collision packfile's `__data__` therefore degenerates to a u32 sweep plus an embedded-`layoutRules` repair — which is exactly what the Python did. Treat converted physics packfiles with corresponding suspicion.
- **External toolchain, per-payload.** `lua.rs` needs a JRE (`$JAVA`, `$JAVA_HOME/bin/java`, a bundled `tools/jdk21/*/bin/java`, or `java` on PATH) plus unluac (`$UNLUAC_JAR` or `tools/external/unluac/unluac.jar`). `audio.rs` needs `ffmpeg` on PATH for the XMA path **only**; the ADPCM/IMA paths are pure Rust.
- **Decompile-to-source is deliberately avoided for Lua.** unluac emits Lua 5.2+ `goto`/labels on complex control flow, which the 5.1 compiler rejects. The bytecode-level disassemble/assemble round-trip sidesteps that entirely.
- **ASET field order is inverted between platforms.** PC/LE packs `{ block_index : hi16, sub : lo16 }`; the Xbox/BE source is `{ sub : hi16, block : lo16 }`. The Python pipeline mislabels these, which is the root of the recurring sub-field bugs — `aset.rs` keeps the distinction explicit.
- **`aset.rs` reproduces a known Python bug on purpose.** The port targets byte-parity with the current Python output first (so the emitted WAD can be diffed), with the fix deferred to a later step. The bug: the faithful BE sub is not preserved — primaries got the physical index, then body-less stubs were forced to `0xFFFF`, clobbering real sub-offsets. This is intentional, documented parity, not an oversight.
- **The coverage report is the honest-signal channel.** `--report-schema-coverage` lists unknown schema type codes, `schm` parse failures, components with no schema, non-ECS bodies that hit the catch-all u32 sweep, and registered-but-unvalidated tags flagged "REQUIRES DEEPER INVESTIGATION". A body that took a fallback path may well be converted *wrong*; it is surfaced loudly rather than swapped silently.
- **`--validate-only`** cannot be combined with `--dry-run`, `--report-schema-coverage`, or `--stdout`.
- **`--aset-recompute` protocol** (stdin): `[u32 n_entries]`, then n × `[u32 asset_hash][u32 u32_2][u8 primary][u8 in_base]` (10 bytes/row), then the decompressed LE block bytes. Output: n × `[u32 updated_u32_2]`.

## See also

- [mercs2_formats](mercs2_formats) — the type / tag / schema / CRC definitions this crate builds on.
- [dlc_port](dlc_port) — Xbox DLC → PC WAD driver; the in-process consumer of `convert_block`.
- [havok_extract](havok_extract) — Havok asset extraction, adjacent to the HK550 packfile handling here.
- [wad_simulator](wad_simulator) / [wad_builder](wad_builder) — the WAD container layer that decompresses blocks before they reach this crate.
- [mercs2_mesh](mercs2_mesh), [mercs2_luac](mercs2_luac) — sibling Formats & Codecs crates for mesh and Lua handling.
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the broader porting pipeline this converter serves.
