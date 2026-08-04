# dlc_port

All-Rust porter that turns an Xbox 360 Mercenaries 2 DLC package (RAR or STFS/DOH) into a PC `vz-patch.wad` the game can load as an overlay.

**Kind:** binary (single `dlc_port` executable). **Maturity:** mature — a complete, working pipeline that runs the full extract → convert → assemble path end to end, with a round-trip verification gate and content-routed ASET resolution; the only omission (bootstrap/import-chain injection) is deliberate, not unfinished. **Key dependencies:** [mercs2_formats](mercs2_formats) (STFS reader, BE FFCS/INDX/ASET/PTHS parsers, sges codec, UCFX entry table, patch-WAD assembler) and [ucfx_byteswap](ucfx_byteswap) (BE→LE block conversion); `clap` for the CLI.

## What it is / why it exists

The Xbox 360 DLC ships as a signed container (an STFS package, sometimes wrapped in a RAR) whose payload is a big-endian FFCS index — the same on-disk archive shape as the retail game WAD, but byte-swapped for the 360's PowerPC target and structured as a patch rather than a full WAD. `dlc_port` reads that container, converts every block from big-endian to little-endian PC form, and re-assembles the result as an FFCS **patch WAD** that overlays the retail install.

It is a faithful Rust reimplementation of the core of `tools/dlc_port.py::port_x360_dlc`. None of the format work is re-derived here: the crate is glue that sequences the format primitives already discovered and implemented in [mercs2_formats](mercs2_formats) and the byte-swap logic in [ucfx_byteswap](ucfx_byteswap). Its own value is the *pipeline* — the ordering, the round-trip safety gate, and the content-based ASET routing that the naive index-arithmetic approach got wrong.

## Where it fits

Part of **Porting & Extraction** — the tools that lift assets out of the shipped Xbox 360 game and land them in a PC-loadable form. It sits at the top of that stack: it consumes the low-level format readers and codecs and produces a finished, loadable artifact.

- **Depends on** [mercs2_formats](mercs2_formats) for every format touchpoint (STFS/DOH loading, BE FFCS/INDX/ASET/PTHS parsing, the sges compressor/decompressor, the UCFX block entry table, and `build_patch_wad_multi`) and on [ucfx_byteswap](ucfx_byteswap) for `convert_block` (the BE→LE conversion).
- **Nothing depends on it** — it is a leaf binary (`publish = false`, excluded from the crates.io release set). Its output, a `vz-patch.wad`, is consumed by the game as an overlay; you can inspect that output with [wad_simulator](wad_simulator) or the diagnostic tooling.

## Usage

One of `--x360-rar` / `--x360-stfs` is required. `-o/--output` is required unless you pass `--list-blocks`.

From an Xbox 360 DLC RAR (RAR → STFS → `DLC01.doh`):

```
cargo run -p dlc_port -- --x360-rar DLC01.rar --output vz-patch.wad
```

From an STFS container or a raw `DLC01.doh` (passed straight through):

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh --output vz-patch.wad
```

Inspect the block table without converting anything — prints page count, packed field and path per block, then exits:

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh --list-blocks
```

Convert only a slice of the block range while iterating:

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh --start-block 100 --max-blocks 20 -o test.wad
```

Full flag set: `--x360-rar`, `--x360-stfs` (exactly one required), `-o/--output`, `--list-blocks`, `--max-blocks N`, `--start-block N`, `-v/--verbose`.

### The pipeline, in run order

`src/main.rs` runs a fixed sequence:

1. **Load DOH bytes** — `extract_stfs_from_rar` (RAR → STFS → `DLC01.doh`) or `load_stfs_or_doh` (an STFS container, or a raw `.doh` passed through).
2. **Parse the BE FFCS header** — `parse_be_ffcs` yields the chunk rows; `INDX`, `ASET`, `PTHS` and `CSUM` are pulled out by tag. `--list-blocks` stops here.
3. **Per-block convert** — each block is either sges-decompressed (`decompress_be_sges`) or, when it is a bare `XFCU` entry table, passed through (trailing zeros trimmed, length rounded up to 4). The bytes go through `convert_block` (BE→LE), are recompressed with `compress_sges`, and are **immediately decompressed again and compared** — a round-trip mismatch is a hard error. Blocks that fail to decompress or convert are counted as *skipped*, not fatal.
4. **Rebuild `packed_field`** — `(xbox_tier << 24) | ceil(size / 0x8000)`: keep the source block's tier byte, recompute the page count for the converted LE payload.
5. **Route ASET by content** — see the gotcha below. Each row's `type_id` is refined from the owning entry's `type_hash` via `type_id_for_type_hash` rather than trusting the Xbox row.
6. **Synthesise missing ASET rows** — any `SCRIPT_TYPE_HASH` or `STRINGDB_TYPE_HASH` entry in a block's table with no ASET row gets one (`u1 = 0xFFFFFFFF`, `u2 = 0xFFFF`).
7. **Assemble** — `build_patch_wad_multi` with the source `CSUM` value/meta and `FFCS_CERT_BLOB`.

## Key concepts / gotchas

- **Xbox `block_index` cannot be rebased arithmetically.** The DLC's blocks are not a contiguous run in the source index space, so the obvious `idx - min(idx)` remap misroutes — measured as **1045 texture rows landing on the wrong block**. Instead *every* ASET row (per-block rows and the `0xFFFF` "global" ones alike) is routed to whichever converted block actually contains its `asset_hash`. The owner map is built once by decompressing the converted blocks and parsing each entry table.
- **Rows owned by no shipped block are dropped, on purpose.** Those are Xbox rows for base-game assets that live in the retail WAD. Dropping them lets the base WAD resolve the asset instead of shadowing it with a dangling patch row.
- **Bootstrap / import-chain injection is intentionally omitted.** Those passes existed to graft the DLC contracts into the *vz* master script. The DLC ships its own master script (`dlc01`), so it boots as its own level via `LevelBootstrap.LoadLevel("dlc01", "dlc01")` rather than being injected into Venezuela. The binary prints a note (`NOTE: bootstrap/import-chain injection intentionally omitted`) on every run — this is expected output, not a warning.
- **The round-trip verify is a hard gate.** After recompressing a converted block with `compress_sges`, it is decompressed again and byte-compared; any mismatch aborts the whole run with `sges round-trip mismatch`. This catches codec asymmetries before they reach the output WAD.
- **The Xbox ASET sub-entry field is normalised on the way in:** `(u2 & 0xFFFF_0000) | 0xFFFF` (`strip_xbox_sub_entry`).
- **`--verbose` is accepted but not read by the conversion path.** Per-block diagnostics from `convert_block` are suppressed unconditionally — `QUIET` is stored `true` before the loop begins.

## See also

- [ucfx_byteswap](ucfx_byteswap) — the BE→LE block converter this crate drives
- [mercs2_formats](mercs2_formats) — STFS/FFCS/sges/UCFX readers and the patch-WAD assembler underneath the whole pipeline
- [securom_unwrap](securom_unwrap), [havok_extract](havok_extract), [destruction_extract](destruction_extract) — sibling Porting & Extraction tools
- [wad_simulator](wad_simulator) — inspect the `vz-patch.wad` this produces
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the broader porting story
