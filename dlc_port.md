# dlc_port

All-Rust porter that turns a console Mercenaries 2 DLC package — a PS3 `.pkg`, an Xbox 360 RAR or STFS/DOH, or a PS3 big-endian `SCFF` WAD — into PC form: either a `vz-patch.wad` overlay with its streams, or a Shipment's components that `qm build` compiles into a level.

**Kind:** library + binary (the `dlc_port` executable; the library exposes the `components` and `xbox_doh_oracle` modules so integration tests can drive them). **Key dependencies:** [mercs2_formats](mercs2_formats) (STFS and PS3 package readers, BE FFCS/INDX/ASET/PTHS parsers, sges codec, UCFX entry table, texture and stream tables, patch-WAD assembler) and [ucfx_byteswap](ucfx_byteswap) (BE→LE block conversion and the ECS class layouts); `clap` for the CLI. The only external program is the RAR extractor a `--x360-rar` input needs (`UnRAR.exe` or `bsdtar`, named on the command line).

## What it is / why it exists

The console DLC ships as a big-endian FFCS archive — the same on-disk shape as the retail game WAD, byte-swapped for the console's PowerPC target and structured as a patch. On Xbox 360 it sits in a signed STFS package (sometimes wrapped in a RAR); on PS3 it sits in a PSN `.pkg` as an NPDRM-encrypted EDAT. `dlc_port` reads either container, converts every block from big-endian to little-endian PC form, and writes the result in one of two shapes:

- **A patch WAD** (`--output`): an FFCS patch WAD that overlays the retail install, with the package's streams re-encoded into `Audios/` beside it.
- **Shipment components** (`--shipment <folder>`): one PC-form file per asset rung under `src/level`, the streams under `src/level/Audios`, and generated `add_level` / `level_asset` rows in the Shipment's `manifest.yaml`. [mercs2_quartermaster](mercs2_quartermaster) compiles those.

It reimplements the core of `tools/dlc_port.py::port_x360_dlc`. None of the format work is re-derived here: the crate sequences the primitives in [mercs2_formats](mercs2_formats) and [ucfx_byteswap](ucfx_byteswap). Its own value is the *pipeline* — the ordering, the round-trip safety gate, the content-based ASET routing, the second-archive substitution for PS3 chunks the converter refuses, and the carried-chunk rule for Shipment output.

## Where it fits

Part of **Porting & Extraction** — the tools that lift assets out of the console games and land them in a PC-loadable form. It sits at the top of that stack: it consumes the low-level format readers and codecs and produces a finished artifact.

- **Depends on** [mercs2_formats](mercs2_formats) for every format touchpoint (`dlc_stfs` for STFS / PS3 package / raw archive loading, `dlc_input` for the BE FFCS/INDX/ASET/PTHS parsers and `read_be_block`, `sges`, `ucfx`, `be_to_le::texture::TextureTable`, `be_to_le::audio::StreamTable`, and `patch_wad::build_patch_wad_multi`) and on [ucfx_byteswap](ucfx_byteswap) for `convert_block` and `ecs::ComponentSchemas`.
- **PS3 decryption** is in `mercs2_formats` (`ps3_pkg`, `ps3_edat`, `ps3_keys`): `dlc_stfs::load_stfs_or_doh_with_streams` recognises a PS3 `.pkg`, takes its one `.EDAT`, decrypts it with the DLC01 klicensee, and collects its `.PWS` files. [ps3_dlc_crypt](ps3_dlc_crypt) is the stand-alone CLI over the same modules.
- **Nothing depends on it** — `publish = false`, excluded from the crates.io release set. Inspect a patch WAD it writes with [wad_simulator](wad_simulator).

## Usage

`--vz-wad` is **always required**: it names the player's PC `vz.wad`, whose `schm` chunks lay out the DLC's compact ECS containers (`ComponentSchemas::from_vz_wad`) and whose texture list decides which pixel-less DLC textures the base game serves (`archive_textures`). One of `--x360-rar` / `--x360-stfs` (alias `--package`) is required. `--x360-rar` also needs exactly one RAR extractor, `--unrar` or `--bsdtar`. `--output` is required unless you pass `--list-blocks` or `--shipment`; `--shipment` and `--output` cannot be given together.

A PS3 package into a Shipment, with the Xbox 360 package as the second source:

```
dlc_port --package <ps3.pkg> --vz-wad <game>/data/vz.wad \
  --xbox-doh-oracle <xbox package> --shipment <shipment folder>
```

From an Xbox 360 DLC RAR (RAR → STFS → `DLC01.doh`) to a patch WAD:

```
cargo run -p dlc_port -- --x360-rar DLC01.rar --unrar /path/to/UnRAR.exe \
  --vz-wad /path/to/vz.wad --output vz-patch.wad
```

From an STFS container, a raw `DLC01.doh`, a PS3 `.pkg` or a PS3 BE `SCFF` file:

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh --vz-wad /path/to/vz.wad --output vz-patch.wad
```

Inspect the block table without converting anything — prints page count, packed field and path per block, then exits:

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh --vz-wad /path/to/vz.wad --list-blocks
```

Convert only a slice of the block range while iterating (patch-WAD output only):

```
cargo run -p dlc_port -- --x360-stfs DLC01.doh --vz-wad /path/to/vz.wad \
  --start-block 100 --max-blocks 20 -o test.wad
```

| Flag | Meaning |
| --- | --- |
| `--x360-rar <X360_RAR>` | Xbox 360 DLC RAR archive (needs exactly one of `--unrar` / `--bsdtar`). |
| `--unrar <UNRAR_PATH>` / `--bsdtar <BSDTAR_PATH>` | The program that extracts `--x360-rar`. |
| `--vz-wad <VZ_WAD>` | Required. The player's PC `vz.wad`. |
| `--x360-stfs <PATH>` / `--package <PATH>` | PS3 `.pkg`, STFS container, raw `DLC01.doh`, or PS3 BE `SCFF` file. |
| `-o, --output <OUTPUT>` | Output `vz-patch.wad` path; streams go to `Audios/` beside it. |
| `--shipment <FOLDER>` | Write the DLC into this Shipment as components instead of a WAD. Conflicts with `--output`. |
| `--level <NAME>` | The level the Shipment adds: its master script and `<name>_base` layer (default `dlc01`). |
| `--display <LABEL>` | The label a level selector shows (default `Blow It Up Again`). |
| `--list-blocks` | List blocks and exit. |
| `--start-block <S>` / `--max-blocks <N>` | Convert blocks `S..` only, at most `N` of them (patch-WAD output). |
| `--xbox-doh-oracle <PATH>` | The second source for chunks or blocks the PS3 converter refuses as `PS3 compact decl detected`. |
| `-v, --verbose` | Accepted; not read by the conversion path. |

### The pipeline, in run order

`src/main.rs` runs a fixed sequence:

1. **Read the class layouts and the base texture list** from `--vz-wad`.
2. **Load the archive and its streams** — `extract_stfs_from_rar` (RAR → STFS → `DLC01.doh` and its `.pws`) or `load_stfs_or_doh_with_streams` (an STFS container and its `.pws`; a PS3 `.pkg`, decrypted, and its `.PWS`; or a raw `SCFF` archive, which brings no streams).
3. **Load the Xbox side oracle** (patch-WAD output with `--xbox-doh-oracle` only) — eagerly, so a bad path fails before block conversion starts.
4. **Parse the BE FFCS header** — `parse_be_ffcs` yields the chunk rows; `INDX`, `ASET`, `PTHS` and `CSUM` are pulled out by tag. `--list-blocks` stops here.
5. **Read the texture rungs and re-encode the streams.** `TextureTable::from_doh` reads every block first, because a texture's `INFO` sits in one block and its rungs in others. `StreamTable::read` re-encodes each `.pws`: MP3 decoded in Rust (`nanomp3`), IMA ADPCM written the way a retail `.pws` lays it out, and each bank's records rewritten to match. A bank finds its file by hash (`vo_stream_dlctest.english.pws` is the entry `vo_stream_dlctest.english`); a streamed bank with no file, or a file no bank claims, fails the run.

**With `--shipment`**, the run then converts chunk by chunk (`components`, below) and writes the Shipment. **With `--output`**, it continues:

6. **Per-block convert** — `read_be_block` (`segs`-decompress, or pass a bare `XFCU` entry table through), then `convert_block` (BE→LE, with the class layouts and this block's texture rung and streams), `compress_sges`, and an immediate decompress-and-compare — a round-trip mismatch is a hard error. A block that fails to read or convert is recorded with its reason; after the range is tried, any recorded block fails the run, listing every one, so no WAD is written.
7. **Rebuild `packed_field`** — `(xbox_tier << 24) | ceil(size / 0x8000)`: keep the source block's tier byte, recompute the page count for the converted LE payload.
8. **Route ASET by content** — see the gotcha below.
9. **Synthesise missing ASET rows** — any `SCRIPT_TYPE_HASH` or `STRINGDB_TYPE_HASH` entry in a block's table with no ASET row gets one (`u1 = 0xFFFFFFFF`, `u2 = 0xFFFF`).
10. **Assemble** — `build_patch_wad_multi` with the source `CSUM` value and `FFCS_CERT_BLOB` (the CSUM `meta` is computed by `patch_wad` from the blocks), then each stream is written to `Audios/<bank entry>.pws` beside the output.

The summary line reports converted blocks split into `ps3-direct` and `xbox-doh-side-oracle`.

### Shipment output: `components`

`components::convert` converts every chunk of the archive on its own: each entry becomes a one-entry block, goes through `convert_block`, and its PC chunks are kept as `Chunk { name, ty, block, bytes }`, `block` being the source block's path stem (`c30457-c20204_P001_Q2`). A chunk refused as `PS3 compact decl detected` is recorded as a refused `(name, type)`; any other refusal is an error.

- **Refused chunks come from the second archive.** When any chunk is refused, `--xbox-doh-oracle` is required (`<n> chunks do not convert from this package (<kinds>) and no second archive was named`). That archive's chunks for the refused keys are converted and `components::substitute` replaces every chunk of each key with the second archive's, the whole rung chain together, so the two chains need not match. A refused key the second archive lacks fails the run.
- **Only carried chunks are written** (`components::carried`). A chunk is carried when the base `vz.wad` lacks its `(name, type)`, or when its type is one a level overrides — script, stance, cfx pack, guidmap, foliage, watermap, world-entity data, sounddb — and its bytes differ from every base chunk of that key. Models, textures, animations and paths the base holds are left to the base.
- **`components::write_shipment`** writes each chunk to `src/level/<type>/0x<NAME>.<rung>.ucfx`, each stream to `src/level/Audios/<name>`, and replaces the manifest's generated contributions: one `add_level` row (`name: <--level>`, `display: <--display>`, its `streams:`) and one `level_asset` row per asset listing its `rungs:` as `{ block, file }`. Rows above the line `  # dlc_port --package writes every row below this line.` (`GENERATED_MARKER`) are the Shipment's own and are kept; a manifest without the marker has everything after `contributions:` replaced and the marker added. A chunk whose type hash has no name fails the run.

## Key concepts / gotchas

- **Xbox `block_index` cannot be rebased arithmetically.** The DLC's blocks are not a contiguous run in the source index space, so the obvious `idx - min(idx)` remap misroutes — measured as **1045 texture rows landing on the wrong block**. Instead *every* ASET row (per-block rows and the `0xFFFF` "global" ones alike) is routed to the blocks that actually contain its `asset_hash`: the `_P000` block holding it gets the row, which names the blocks of `_P001`..`_P003` holding it up to the first gap (`patch_wad::rung_chain`). The owner map is built once from the converted blocks' entry tables; an asset found twice in one rung is an error.
- **The Xbox row is an oracle, not an input.** Its type must be the type of an entry holding the asset (`type_id_for_type_hash`), and each of its block indices — read as `[_P000, _P001, _P002, _P003]` with each word's halves the reverse of PC's (`xbox_row_rungs`, `docs/aset_format.md`) — must name the same converted block throughout, and be `0xFFFF` exactly where the content has no rung. Any disagreement fails the run, naming the hash and rung.
- **Rows owned by no shipped block are dropped, on purpose.** Those are rows for base-game assets that live in the retail WAD. Dropping them lets the base WAD resolve the asset instead of shadowing it with a dangling patch row.
- **The Xbox side oracle for PS3 blocks (patch-WAD output).** The PS3 DLC ships a non-interleaved multi-stream vertex layout on some blocks; `convert_block` refuses those with `PS3 compact decl detected`. With `--xbox-doh-oracle`, each such block is looked up in the Xbox archive by its primary `name_hash` and the Xbox block's LE body (converted at oracle-load time) is used in its place; each hit prints an `oracle-hit:` line on stderr. A rejected block whose `name_hash` the Xbox archive does not hold — or whose BE entry table is unreadable — fails the whole run, naming the hash and both container paths. The INDX tier byte still comes from the PS3 entry on an oracle hit; the page count is the Xbox LE body's. Design notes: `docs/_dlc_port_xbox_doh_side_oracle.md`, `docs/_descriptor_walker_oracle.md`.
- **Every block in the range converts, or no WAD is written.** Without `--xbox-doh-oracle`, a compact-decl refusal is recorded like any other failure, and any recorded failure ends the run with `N blocks did not convert, so no WAD was written:` and the list. No blocks converted is also an error.
- **Xbox 360 audio is refused.** The converter decodes PS3 MP3 in Rust; XMA and XMA2 are not decoded, so a bank holding them fails the run, naming the codec (`be_to_le::audio`). The PS3 package is the input whose audio converts.
- **Bootstrap / import-chain injection is intentionally omitted.** Those passes existed to graft the DLC contracts into the *vz* master script. The DLC ships its own master script (`dlc01`), so it boots as its own level via `LevelBootstrap.LoadLevel("dlc01", "dlc01")` rather than being injected into Venezuela. The binary prints `NOTE: bootstrap/import-chain injection intentionally omitted` on every run that assembles a patch WAD — this is expected output. `--list-blocks`, `--shipment` and failed runs exit before it.
- **The round-trip verify is a hard gate.** After recompressing a converted block with `compress_sges`, it is decompressed again and byte-compared; any mismatch aborts the whole run with `sges round-trip mismatch`.
- **`--verbose` is accepted but not read by the conversion path.** Per-block diagnostics from `convert_block` are suppressed unconditionally — `QUIET` is stored `true` before conversion begins.
- Any failure exits non-zero with `dlc_port: error: …`.

## See also

- [ucfx_byteswap](ucfx_byteswap) — the BE→LE block converter this crate drives
- [mercs2_formats](mercs2_formats) — STFS / PS3 package / FFCS / sges / UCFX readers and the patch-WAD assembler underneath the whole pipeline
- [ps3_dlc_crypt](ps3_dlc_crypt) — the PS3 decrypt chain as a stand-alone CLI
- [mercs2_quartermaster](mercs2_quartermaster) — compiles the Shipment components `--shipment` writes
- [securom_unwrap](securom_unwrap), [havok_extract](havok_extract), [destruction_extract](destruction_extract) — sibling Porting & Extraction tools
- [wad_simulator](wad_simulator) — inspect the `vz-patch.wad` this produces
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the broader porting story
