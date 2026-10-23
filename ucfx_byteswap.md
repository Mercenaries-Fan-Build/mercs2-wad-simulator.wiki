# ucfx_byteswap

Converts one *decompressed* Mercenaries 2 UCFX block from the Xbox 360 big-endian WAD format to the PC little-endian format. The converter itself lives in [mercs2_formats](mercs2_formats) as `mercs2_formats::be_to_le`; this crate re-exports it under its original module paths and puts a CLI on top.

**Kind:** library + binary (both named `ucfx_byteswap`). **Key dependencies:** [mercs2_formats](mercs2_formats) (the `be_to_le` converter, chunk tags, type hashes, schema parsing, Mercs2 CRC32, texture size math) and `clap 4.5`. Two external programs are needed only on specific payload paths: `ffmpeg` (console audio codecs) and a `java` executable + the unluac jar (`BINN` Lua bytecode).

## What it is / why it exists

The Xbox 360 disc and the PC disc ship the **same** assets baked for opposite endianness. That makes the console WAD the oracle for anything the PC bake dropped — but only if you can flip a console block into the shape the PC engine expects. This is that flip.

**It is not a blind `swap_bytes` sweep.** Several embedded payloads inside a UCFX block change *shape*, not just byte order. A flat u32 swap corrupts them in ways that pass a size check but crash the loader (the Havok classname case below is the canonical example). So the converter is structure-aware: it parses the entry table and descriptor tables, dispatches on chunk tag, swaps ECS component fields at their *schema-declared* widths, and re-encodes the payloads that genuinely need rebuilding.

Anything it couldn't convert with a typed swap is surfaced rather than swapped silently — unknown schema type codes, `schm` parse failures, catch-all u32 fallbacks, and registered-but-unvalidated tags all flow into a [coverage report](#notes--gotchas). A body that took a fallback path may well be converted *wrong*; the report makes that visible.

The code is the Rust port of the Python pipeline that first proved the conversion. The module headers name their sources: `convert` ports `tools/ucfx_be_to_le.py`; `havok` ports its `_convert_havok_be_to_le` plus `tools/hk_class_layouts.py`; `audio` ports `tools/pws_xbox_to_pc.py` + `_convert_wavebank_data`; `aset` ports `tools/dlc_port.py` and the final compose in `tools/ffcs_patch_wad.py`.

## Where it fits

Part of the **Formats & Codecs** group, alongside [mercs2_formats](mercs2_formats), [mercs2_mesh](mercs2_mesh), and [mercs2_luac](mercs2_luac).

- **The library is a re-export.** `src/lib.rs` is `pub use mercs2_formats::be_to_le::{aset, audio, convert, havok, lua, report, validate};`, so `use ucfx_byteswap::convert::…` and `use mercs2_formats::be_to_le::convert::…` name the same code. New code can depend on [mercs2_formats](mercs2_formats) directly.
- **In-process consumers.** [dlc_port](dlc_port) (the Xbox DLC → PC WAD driver) calls `convert::convert_block` directly rather than spawning the CLI.
- **Sits below the WAD layer.** Input must already be decompressed; WAD-level decompression and reassembly belong to [wad_simulator](wad_simulator) / [wad_builder](wad_builder) and `mercs2_formats::sges`. This crate takes raw block bytes and returns raw block bytes.

See [Xbox-to-PC-Porting](Xbox-to-PC-Porting) for the broader pipeline.

## Usage

### Library

The public entry point is `convert::convert_block`:

```rust
pub fn convert_block(
    be_data: &[u8],
    dry_run: bool,
    report: Option<&mut SchemaCoverageReport>,
    lua_tools: Option<&lua::LuaTools>,
) -> Result<Vec<u8>, String>
```

`lua_tools` is the `java` executable + unluac jar pair that converts `BINN` (Lua bytecode) chunks. A block holding a `BINN` chunk returns an error when it is `None`.

Convert a block and check the result:

```rust
use std::path::PathBuf;
use ucfx_byteswap::{convert, lua::LuaTools, validate};

let be_block: Vec<u8> = std::fs::read("block_be.bin")?;

// No Lua tools: fine for a block with no BINN chunk; a BINN block errors.
let le_block = convert::convert_block(&be_block, false, None, None)?;

// With Lua tools, for script blocks:
let tools = LuaTools { java: PathBuf::from("/path/to/java"), unluac: PathBuf::from("/path/to/unluac.jar") };
let le_script_block = convert::convert_block(&be_block, false, None, Some(&tools))?;

for err in validate::validate_converted_block(&le_block) {
    eprintln!("{:?}", err);
}
std::fs::write("block_le.bin", &le_block)?;
```

With a schema coverage report (printed to stderr):

```rust
use ucfx_byteswap::{convert, report::SchemaCoverageReport};

let mut rpt = SchemaCoverageReport::default();
let le_block = convert::convert_block(&be_block, false, Some(&mut rpt), None)?;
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

Lower-level entry points exist for callers who already have an embedded payload in hand (this is how the integration tests drive things): `havok::convert_havok_be_to_le` / `havok::convert_phy2_be_to_le`, `audio::convert_wavebank_data` and friends, and `lua::convert_binn_be_to_le`.

### Module map

| Module | Owns |
| --- | --- |
| `convert` | Block-level BE→LE conversion. `convert_block` is the public entry point; also exposes `untile_tiled_dxt_body` and the `QUIET` diagnostics flag. |
| `validate` | Post-conversion checks on an LE block; returns `Vec<ValidationError>`. |
| `havok` | Havok 5.5.0-r1 (HK550) packfile conversion: `convert_havok_be_to_le`, `convert_phy2_be_to_le`, `validate_phy2`. |
| `audio` | Console wavebank → PC wavebank (`convert_wavebank_data`, `normalize_embedded_wavebank_clip`), the ffmpeg decoders (`transcode_xma_to_pcm16`, `transcode_xma2_raw_to_pcm16`, `transcode_mp3_raw_to_pcm16`, `find_ffmpeg`), and the Xbox-ADPCM → MS-IMA transcoder for the PWS/VO path (`transcode_pws_xbox_to_pc`). |
| `lua` | Lua 5.1 `BINN` bytecode BE→LE via the unluac disassemble/reassemble round-trip: `convert_binn_be_to_le`, run with the caller's `LuaTools`. |
| `aset` | ASET `packed_block_ref` sub-entry computation: `recompute_block_aset_subs`, `strip_xbox_sub_entry`, `AsetEntry`, `RecomputeCounts`. |
| `report` | `SchemaCoverageReport` — per-component schema field coverage, unknown type codes, fallback / needs-investigation tags. |

### CLI

```bash
# convert one decompressed BE block (--java/--unluac are required when it holds Lua bytecode)
ucfx_byteswap block_be.bin --output block_le.bin --java /path/to/java --unluac /path/to/unluac.jar

# convert one decompressed BE block that holds no Lua bytecode
ucfx_byteswap block_be.bin --output block_le.bin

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

# ASET sub-entry recompute (stdin -> stdout, binary protocol; see gotchas)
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
| `--untile-tex` + `--tex-w`, `--tex-h`, `--tex-fourcc`, `--tex-mips` | Untile a raw tiled Xbox DXT BODY; requires all four plus `--output`. |
| `--java <JAVA_PATH>` / `--unluac <UNLUAC_JAR>` | The `java` executable and unluac jar for `BINN` blocks. clap requires each with the other. |

Mode selection is a fixed priority ladder: `--aset-recompute`, then `--untile-tex`, then `--validate-only`, then default conversion. The full flag reference, combination rules and failure table are in `docs/cli/ucfx_byteswap.md` in the code repo.

The crate also carries three terrain investigation binaries in `src/bin/` (`terrain_audit`, `terrain_count`, `terrain_provenance`) that check the terrainmesh re-encode documents against real Xbox-BE / PC-retail bytes.

## What the converter does per block

1. Read the BE entry table (`entry_count` u32, then N × 16-byte rows: name / type / size / field_c) and re-emit it LE.
2. Parse each entry's UCFX descriptor table (tag + offset/size/fields) and dispatch on the chunk tag.
3. Convert the bodies:
   - **ECS bodies** (`Layer` `0xE6B81A54`, `WorldEntityData` `0x5647C35D`, `GuidMap` `0x140E8728`): locate the COMP `info`/`schm`/`data` triplets and swap each field at its *schema-declared* width. Components with no `schm` fall back to a hardcoded handler or a u32 sweep — and the fallback is **reported, not silent**.
   - **Generic containers** (Texture, Mesh, Animation, Script, …): tag-aware dispatch.
4. Run the special-case re-encodes below.
5. Recompute container sizes, reframe offsets, and rewrite the `CSUM` trailers.

Special cases that **resize or rewrite** a body rather than swap it:

| Payload | What happens |
| --- | --- |
| Havok packfile (`ANIM`, `PHY2`) | Section-aware convert. A wholesale u32 swap scrambles the ASCII `__classnames__` strings; the loader then fails to find the class by name (`STATUS_OBJECT_NAME_NOT_FOUND` → access violation). `havok` swaps the header / section headers / classname signatures as u32, leaves the classname strings and `__types__` raw, and converts `__data__` with per-class field widths (u32 pointers/floats/enums, u16 refcounts/indices, u8 QuantizationFormat bytes and compressed bitstreams). |
| Texture `BODY` | GPU-tiled DXT → linear untile, plus a rebuilt 34-byte PC `INFO`. Shrinks the body, so the container is reframed. |
| Wavebank | Each embedded clip is decoded by the codec byte at record `+0x06` and emitted as interleaved little-endian PCM16 with `format = 0x02` and `data_size = frames × channels × 2`: PCM (`0x00`) is a BE→LE byte swap; XMA (`0x01`), XMA2 (`0x05`, Xbox) and MP3 (`0x0C`, PS3) are decoded by ffmpeg. Streamed records carry their `.pws` offset forward with the PC 4-byte `.pws` header shift. |
| Lua bytecode (`BINN`) | Not a swap. unluac disassemble → flip `.endianness BIG`→`LITTLE` → reassemble, using the caller's `LuaTools`. May resize. |
| Mesh vertex declaration | Xbox 12-byte element records → the 8-byte PC `D3DVERTEXELEMENT9` array. A PS3 compact decl (`03 00 …`) is detected and fails with a PS3-specific error naming the pattern. |
| Terrainmesh (`0x7C569307`) / low-res terrain (`0x1602815C`) | A genuine re-encode: `STRM` vertices widen, indices are de-stripped, the whole data area is rebuilt and reframed. The PS3 containers of these two types that match one of the six 1-to-1 compact-decl patterns are converted natively from the PS3 bytes (`be_to_le::ps3_native`). |

After conversion, `validate` checks the output: entry-table integrity, `CSUM`, descriptor bounds, float sanity (NaN/Inf in `STRM`/`BNDS`), world-envelope on `BNDS`, `IBUF` index bounds, plus `DEPS`/`FXDICT`/`WATR` payload checks from `mercs2_formats::chunk_validate`.

## Notes / gotchas

- **Input must already be decompressed.** The crate takes raw UCFX block bytes; WAD-level decompression is somebody else's job ([wad_simulator](wad_simulator) / [wad_builder](wad_builder)).
- **A flat swap on Havok is not a shortcut — it is a crash.** Swapping every u32 mangles the ASCII `__classnames__`, so the loader can't resolve the class by name and dies with `STATUS_OBJECT_NAME_NOT_FOUND` → AV. The section-aware path in `havok` exists to avoid this.
- **Physics Havok classes are unregistered.** The class-layout registry (Havok 5.5.0-r1, 32-bit, HK550) covers the **animation** classes only. A `PHY2` collision packfile's `__data__` therefore degenerates to a u32 sweep plus an embedded-`layoutRules` repair — which is exactly what the Python did. Treat converted physics packfiles with corresponding suspicion.
- **Lua tools are explicit.** `lua` runs exactly the `java` executable and unluac jar the caller names in `LuaTools` (the CLI's `--java` / `--unluac`); nothing is searched for. A block holding `BINN` without them is an error.
- **ffmpeg is resolved, then required.** `audio::find_ffmpeg` takes, first hit wins: the `MERCS2_FFMPEG` env var; `tools/ffmpeg/bin/ffmpeg(.exe)` found by walking up from the current executable; `tools/ffmpeg/bin/ffmpeg(.exe)` relative to the working directory; `ffmpeg` on `PATH`. If none resolves, the clip conversion fails with an error saying where to put it. A PCM-only bank needs no ffmpeg.
- **Decompile-to-source is deliberately avoided for Lua.** unluac emits Lua 5.2+ `goto`/labels on complex control flow, which the 5.1 compiler rejects. The bytecode-level disassemble/assemble round-trip sidesteps that.
- **ASET field order is inverted between platforms.** PC/LE packs `{ block_index : hi16, sub : lo16 }`; the Xbox/BE source is `{ sub : hi16, block : lo16 }`. The Python pipeline mislabels these, which is the root of the recurring sub-field bugs — `aset` keeps the distinction explicit.
- **How `recompute_block_aset_subs` assigns each sub** (with `PRESERVE_PRIMARY_ASET_SUB = true`): a primary row, or one whose BE sub is `0xFFFF`, stays `0xFFFF`; a hash that exists in the base game is set to `0xFFFF` so the engine shares base's resident copy instead of allocating a duplicate texture cell (duplicates overflow the fixed 5120-slot pool → NULL pop at `0x4CC064` / streaming livelock); a DLC-new body-less stub keeps its BE sub-offset; a DLC-new row with a real local body gets its physical sub-entry index. The counts come back as `preserved` / `resolved` / `unresolved`.
- **The coverage report is the signal channel.** `--report-schema-coverage` lists unknown schema type codes, `schm` parse failures, components with no schema, non-ECS bodies that hit the catch-all u32 sweep, and registered-but-unvalidated tags flagged "REQUIRES DEEPER INVESTIGATION".
- **`--validate-only`** cannot be combined with `--dry-run`, `--report-schema-coverage`, or `--stdout`.
- **`--untile-tex` panics** (rather than exiting cleanly) when one of `--tex-w`/`--tex-h`/`--tex-fourcc`/`--tex-mips`/`--output` is missing.
- **`--aset-recompute` protocol** (stdin): `[u32 n_entries]`, then n × `[u32 asset_hash][u32 u32_2][u8 primary][u8 in_base]` (10 bytes/row), then the decompressed LE block bytes. Output: n × `[u32 updated_u32_2]`.
- **Fixture tests.** `tests/integration_test.rs` round-trips the Havok payloads of two real shipped BE/LE fixture pairs (`anim_ks750`, `phy2_resident2`) byte for byte.

## See also

- [mercs2_formats](mercs2_formats) — `be_to_le`, where the converter lives, and the type / tag / schema / CRC definitions it builds on.
- [dlc_port](dlc_port) — Xbox DLC → PC WAD driver; the in-process consumer of `convert_block`.
- [havok_extract](havok_extract) — Havok asset extraction, adjacent to the HK550 packfile handling here.
- [wad_simulator](wad_simulator) / [wad_builder](wad_builder) — the WAD container layer that decompresses blocks before they reach this crate.
- [mercs2_mesh](mercs2_mesh), [mercs2_luac](mercs2_luac) — sibling Formats & Codecs crates.
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the broader porting pipeline this converter serves.
