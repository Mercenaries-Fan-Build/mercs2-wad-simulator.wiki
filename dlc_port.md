# dlc_port

All-Rust porter that turns a console Mercenaries 2 DLC package — an Xbox 360 RAR or STFS/DOH, or a PS3 big-endian `SCFF` WAD — into a PC `vz-patch.wad` the game can load as an overlay.

**Kind:** library + binary (the `dlc_port` executable; the library exposes only the `xbox_doh_oracle` module so integration tests can drive it). **Key dependencies:** [mercs2_formats](mercs2_formats) (STFS reader, BE FFCS/INDX/ASET/PTHS parsers, sges codec, UCFX entry table, patch-WAD assembler) and [ucfx_byteswap](ucfx_byteswap) (BE→LE block conversion); `clap` for the CLI. External programs, named on the command line: a `java` executable + the unluac jar (Lua bytecode), and `UnRAR.exe` or `bsdtar` for a RAR input.

## What it is / why it exists

The Xbox 360 DLC ships as a signed container (an STFS package, sometimes wrapped in a RAR) whose payload is a big-endian FFCS index — the same on-disk archive shape as the retail game WAD, but byte-swapped for the console's PowerPC target and structured as a patch rather than a full WAD. `dlc_port` reads that container, converts every block from big-endian to little-endian PC form, and re-assembles the result as an FFCS **patch WAD** that overlays the retail install. The same loader accepts a decrypted PS3 BE `SCFF` WAD.

It is a Rust reimplementation of the core of `tools/dlc_port.py::port_x360_dlc`. None of the format work is re-derived here: the crate sequences the format primitives in [mercs2_formats](mercs2_formats) and the byte-swap logic in [ucfx_byteswap](ucfx_byteswap). Its own value is the *pipeline* — the ordering, the round-trip safety gate, the content-based ASET routing that the naive index-arithmetic approach got wrong, and the Xbox-DOH side oracle for PS3 blocks.

## Where it fits

Part of **Porting & Extraction** — the tools that lift assets out of the shipped console games and land them in a PC-loadable form. It sits at the top of that stack: it consumes the low-level format readers and codecs and produces a finished, loadable artifact.

- **Depends on** [mercs2_formats](mercs2_formats) for every format touchpoint (STFS/DOH loading, BE FFCS/INDX/ASET/PTHS parsing, the sges compressor/decompressor, the UCFX block entry table, and `build_patch_wad_multi`) and on [ucfx_byteswap](ucfx_byteswap) for `convert_block` (the BE→LE conversion).
- **Nothing depends on it** — `publish = false`, excluded from the crates.io release set. Its output, a `vz-patch.wad`, is consumed by the game as an overlay; inspect it with [wad_simulator](wad_simulator) or the diagnostic tooling.

## Usage

`--java` and `--unluac` are **always required** (clap rejects a run without them, including `--list-blocks`): they name the `java` executable and unluac jar that convert the DLC's Lua bytecode. One of `--x360-rar` / `--x360-stfs` is required. `--x360-rar` also needs exactly one RAR extractor, `--unrar` or `--bsdtar`. `-o/--output` is required unless you pass `--list-blocks`.

From an Xbox 360 DLC RAR (RAR → STFS → `DLC01.doh`):

```
cargo run -p dlc_port -- --x360-rar DLC01.rar --unrar /path/to/UnRAR.exe \
  --java /path/to/java --unluac /path/to/unluac.jar --output vz-patch.wad
```

From an STFS container, a raw `DLC01.doh`, or a PS3 BE `SCFF` file (passed straight through):

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh \
  --java /path/to/java --unluac /path/to/unluac.jar --output vz-patch.wad
```

A PS3 `SCFF` input with the Xbox DOH as side oracle (see below):

```
cargo run -p dlc_port -- --x360-stfs dlc01_ps3.scff --xbox-doh-oracle DLC01.doh \
  --java /path/to/java --unluac /path/to/unluac.jar --output vz-patch.wad
```

Inspect the block table without converting anything — prints page count, packed field and path per block, then exits:

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh \
  --java /path/to/java --unluac /path/to/unluac.jar --list-blocks
```

Convert only a slice of the block range while iterating:

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh \
  --java /path/to/java --unluac /path/to/unluac.jar --start-block 100 --max-blocks 20 -o test.wad
```

| Flag | Meaning |
| --- | --- |
| `--x360-rar <X360_RAR>` | Xbox 360 DLC RAR archive (needs exactly one of `--unrar` / `--bsdtar`). |
| `--unrar <UNRAR_PATH>` / `--bsdtar <BSDTAR_PATH>` | The program that extracts `--x360-rar`. |
| `--java <JAVA_PATH>` / `--unluac <UNLUAC_JAR>` | Required. The Lua-bytecode conversion toolchain. |
| `--x360-stfs <X360_STFS>` | STFS container, raw `DLC01.doh`, or PS3 BE `SCFF` file. |
| `-o, --output <OUTPUT>` | Output `vz-patch.wad` path. |
| `--list-blocks` | List blocks and exit. |
| `--max-blocks <N>` | Only process the first N blocks. |
| `--start-block <N>` | Start at block N (default 0). |
| `--xbox-doh-oracle <XBOX_DOH_PATH>` | Resolve PS3 compact-decl rejections against this Xbox DOH. |
| `-v, --verbose` | Accepted; not read by the conversion path. |

### The pipeline, in run order

`src/main.rs` runs a fixed sequence:

1. **Load DOH bytes** — `extract_stfs_from_rar` (RAR → STFS → `DLC01.doh`, unpacked with the named `RarExtractor::UnRar` or `RarExtractor::Bsdtar`) or `load_stfs_or_doh` (an STFS container, or a raw `.doh` / `SCFF` passed through).
2. **Load the side oracle** (only with `--xbox-doh-oracle`) — eagerly, so a bad path fails before block conversion starts.
3. **Parse the BE FFCS header** — `parse_be_ffcs` yields the chunk rows; `INDX`, `ASET`, `PTHS` and `CSUM` are pulled out by tag. `--list-blocks` stops here.
4. **Per-block convert** — each block is either `segs`-decompressed (`decompress_be_sges`) or, when it is a bare `XFCU` entry table, passed through (trailing zeros trimmed, length rounded up to 4). The bytes go through `convert_block` (BE→LE, with the `LuaTools` from `--java`/`--unluac`), are recompressed with `compress_sges`, and are **immediately decompressed again and compared** — a round-trip mismatch is a hard error. Blocks that fail to decompress or convert are counted as *skipped*, not fatal — except a PS3 compact-decl rejection when an oracle is supplied (below).
5. **Rebuild `packed_field`** — `(xbox_tier << 24) | ceil(size / 0x8000)`: keep the source block's tier byte, recompute the page count for the converted LE payload.
6. **Route ASET by content** — see the gotcha below. Each row's `type_id` is refined from the owning entry's `type_hash` via `type_id_for_type_hash` rather than trusting the source row.
7. **Synthesise missing ASET rows** — any `SCRIPT_TYPE_HASH` or `STRINGDB_TYPE_HASH` entry in a block's table with no ASET row gets one (`u1 = 0xFFFFFFFF`, `u2 = 0xFFFF`).
8. **Assemble** — `build_patch_wad_multi` with the source `CSUM` value/meta and `FFCS_CERT_BLOB`.

The run summary reports converted blocks split into `ps3-direct` (converted by `convert_block`) and `xbox-doh-side-oracle`, plus the skipped count.

## Key concepts / gotchas

- **Xbox `block_index` cannot be rebased arithmetically.** The DLC's blocks are not a contiguous run in the source index space, so the obvious `idx - min(idx)` remap misroutes — measured as **1045 texture rows landing on the wrong block**. Instead *every* ASET row (per-block rows and the `0xFFFF` "global" ones alike) is routed to whichever converted block actually contains its `asset_hash`. The owner map is built once by decompressing the converted blocks and parsing each entry table.
- **Rows owned by no shipped block are dropped, on purpose.** Those are rows for base-game assets that live in the retail WAD. Dropping them lets the base WAD resolve the asset instead of shadowing it with a dangling patch row.
- **The Xbox-DOH side oracle for PS3 input.** The PS3 DLC ships a non-interleaved multi-stream vertex layout on some blocks; `convert_block` refuses those with the `PS3 compact decl detected` error. With `--xbox-doh-oracle`, each such block is looked up in the Xbox DOH by its primary `name_hash` and the Xbox block's LE body (converted at oracle-load time) is used in its place; each hit prints an `oracle-hit:` line on stderr. A rejected block whose `name_hash` the Xbox DOH does not hold — or whose BE entry table is unreadable — **fails the whole run**, naming the hash and both container paths. Without the flag, such blocks are skipped like any other conversion failure. The INDX tier byte still comes from the PS3 entry on an oracle hit; the page count is the Xbox LE body's.
- **Bootstrap / import-chain injection is intentionally omitted.** Those passes existed to graft the DLC contracts into the *vz* master script. The DLC ships its own master script (`dlc01`), so it boots as its own level via `LevelBootstrap.LoadLevel("dlc01", "dlc01")` rather than being injected into Venezuela. The binary prints `NOTE: bootstrap/import-chain injection intentionally omitted` on every run that assembles an output WAD — this is expected output. `--list-blocks` and failed runs exit before it.
- **The round-trip verify is a hard gate.** After recompressing a converted block with `compress_sges`, it is decompressed again and byte-compared; any mismatch aborts the whole run with `sges round-trip mismatch`.
- **The Xbox ASET sub-entry field is normalised on the way in:** `(u2 & 0xFFFF_0000) | 0xFFFF` (`strip_xbox_sub_entry`).
- **`--verbose` is accepted but not read by the conversion path.** Per-block diagnostics from `convert_block` are suppressed unconditionally — `QUIET` is stored `true` before the loop begins.
- **No blocks converted is an error** (`No blocks converted`), and the process exits non-zero with `dlc_port: error: …` on any failure.

## See also

- [ucfx_byteswap](ucfx_byteswap) — the BE→LE block converter this crate drives
- [mercs2_formats](mercs2_formats) — STFS/FFCS/sges/UCFX readers and the patch-WAD assembler underneath the whole pipeline
- [securom_unwrap](securom_unwrap), [havok_extract](havok_extract), [destruction_extract](destruction_extract) — sibling Porting & Extraction tools
- [wad_simulator](wad_simulator) — inspect the `vz-patch.wad` this produces
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the broader porting story
