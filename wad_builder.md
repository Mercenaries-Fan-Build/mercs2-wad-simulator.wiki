# wad_builder

The build side of asset injection: turn a raw or edited engine block into a valid, CSUM-correct block and patch it into a `vz-patch.wad`, with a byte-exact identity oracle that proves the parse/serialize model before any edit is applied.

**Kind:** binary crate (three CLI binaries: `wad_builder`, `override_base_blocks`, `stringdb_patch`). **Depends on:** [mercs2_formats](mercs2_formats) (patch-WAD I/O, sges (de)compression, CRC-32/JAMCRC, the `scripts_block` container model and the `model_edit` model editors) and `clap`.

## What it is / why it exists

`wad_builder` opens a decompressed engine block or a patch WAD, performs a surgical edit, re-serializes, and re-verifies. It started as a Lua-script swapper inside a multi-entry `scripts_vz` block and grew into model, texture, and whole-WAD surgery.

**`identity-test` is the correctness oracle.** It proves the container model reproduces a real, shipped block byte-for-byte (parse → verify every CSUM → re-serialize → assert equality). Every block-editing subcommand then re-parses its own output and re-verifies all container CSUMs before the file is written, and every subcommand writes a fresh `--out` rather than editing in place. An edit the model cannot round-trip fails with an error instead of producing a block that validates and is wrong.

## Where it fits

This is a **For Mod Authors** tool, the low-level counterpart to [mercs2_quartermaster](mercs2_quartermaster) and [mercs2_smuggler](mercs2_smuggler). Where the Quartermaster builds a whole Shipment, `wad_builder` edits one block or one WAD. It sits alongside [wad_simulator](wad_simulator) (which validates a finished WAD against the engine's load invariants) and [densify](densify) (vegetation scatter).

- **Depends on** [mercs2_formats](mercs2_formats) for everything structural: `patch_wad` (read/build/merge patch WADs, `packed_field`), `sges` ((de)compression), `crc32::crc32_mercs2` (CRC-32/JAMCRC), `hash::pandemic_hash_m2` (name → hash), `scripts_block` (the `ScriptsBlock` / `Entry` container model) and `model_edit::{mtrl, reskin, unwrap, vertex}` (the model editors). Both live in the library so other consumers can use them without this binary crate.
- **Feeds** WADs that [wad_simulator](wad_simulator) validates and the retail engine loads.

## Usage

Run from the `tools/wad_simulator` workspace root. `wad_builder` takes one required subcommand; on any error it prints `wad_builder: error: <message>` and exits non-zero.

Commands split into three layers.

### 1. Decompressed-block edits

These operate on a **decompressed** block `.bin`. Use `dump-block` to get one out of a WAD and `replace-block` to put it back.

| Command | What it does |
| --- | --- |
| `identity-test --block <bin> [--inspect <script>]` | The oracle: parse a block, verify every container CSUM, re-serialize and assert byte-for-byte equality, then dump one script's container layout (default `wifpmcinterior`). Writes nothing. |
| `extract-lua --block --script --out` | Write one script's raw LuaQ bytecode. |
| `replace-lua --block --script --luac --out` | Swap one script's LuaQ bytecode inside a multi-entry `scripts_vz` block and re-emit the block (see the gotcha on DEPS). |
| `fix-model-mtrl --block --out` | Un-transpose the `[u16 flags][u16 count]` pair in MTRL material records `1..n` that `ucfx_byteswap::convert_mtrl` left swapped. |
| `fix-model-vertices --block --out` | Un-transpose FLOAT16 vertex positions in mixed-decl STRM streams that `apply_strm_vertex_fix` skips. |
| `unwrap-mesh --block --out [--drop-slots]` | Strip `AREA` chunks from static-`MESH` groups in a skinned model; `--drop-slots` removes the MESH slots entirely (drop the GEOM count, trim `INDX`). |
| `reskin-eyes --block --bone N [--bone N …] --out` | Re-rig static `MESH` eye slots into `SKIN` groups: decl 24→32 (insert BLENDINDICES + BLENDWEIGHT), INFO(60 PgMesh)→INFO(56 PgSkin), drop `AREA`, retag, fix sibling spans. One `--bone` per slot, in descriptor order. |
| `set-tex-specular --block --out` | Set the specular flag (`INFO byte[8] = 0x20`) on a single-texture block and recompute the CSUM; a block that already has it is copied unchanged. |
| `rebuild-resident-tex --block --page P003 --page P002 --page P001 --out` | Fill a streamed texture's resident body by concatenating its P-tier streaming page bodies in the order given (descending mip) and truncating to the resident body size. |
| `repoint-tex --block --remap OLD:NEW [--remap …] --out` | Rewrite MTRL texture hashes per 8-hex `OLD:NEW` pairs (`0x` optional; a repeated OLD keeps the last pair). |
| `build-atlas --block <bin> [--block …] --out` | Pack decompressed single-entry blocks into one multi-entry atlas block (count + entry table + UCFX bodies), entries in argument order. |

### 2. Patch-WAD edits

These operate on a `vz-patch*.wad` via `mercs2_formats::patch_wad`:

| Command | What it does |
| --- | --- |
| `list-blocks --patch-wad` | Print every block's path, compressed size, `packed_field` and ASET rows, plus the WAD's CSUM value. |
| `dump-block --patch-wad --path --out` | Decompress the first block whose path contains `--path`. |
| `replace-block --patch-wad --path --data --out` | sges-compress a new decompressed block, replace the first matching block, and set `packed_field` exactly from the decompressed size. |
| `filter-keep --patch-wad --keep S [--keep …] --out` | Rebuild keeping only blocks whose path contains a `--keep` substring. |
| `drop-blocks --patch-wad --drop S [--drop …] --out` | Rebuild without blocks whose path contains a `--drop` substring. |
| `merge-blocks --patch-wad <target> --from <source> --block S [--block …] --out` | Copy matching blocks from the source WAD into the target, preserving compressed data and ASET rows and replacing same-path blocks; raises an undersized `packed_field`. |

`filter-keep`, `drop-blocks` and `merge-blocks` fail when nothing matches.

### 3. End-to-end

`build-skin --patch-wad <wad> [--script <name>] --luac <luac> --out <wad>`: find the `scripts_vz` block in the WAD, decompress it, replace one script's LuaQ (default `wifpmcinterior`), re-verify CSUMs, sges-recompress with a decompress round-trip check, rebuild the WAD, then re-read the output and assert the edit is present. It keeps `packed_field`, so an edit that grows the decompressed block across a 32 KB page boundary goes through `dump-block` / `replace-lua` / `replace-block` instead.

### Examples

```sh
# Prove the container model round-trips a real block byte-for-byte.
cargo run -p wad_builder --release -- identity-test --block scripts_vz.bin

# What's in a patch WAD?
cargo run -p wad_builder --release -- list-blocks --patch-wad output/data/vz-patch.wad

# Swap a Lua script inside the patch WAD's scripts_vz block and rebuild the WAD.
cargo run -p wad_builder --release -- build-skin \
    --patch-wad vz-patch-human.wad \
    --script wifpmcinterior \
    --luac wifpmcinterior.luac \
    --out vz-patch.wad

# Pull a block out, fix it, put it back (page_count is recomputed for you).
cargo run -p wad_builder --release -- dump-block --patch-wad vz-patch.wad --path pmc_hum_sarah --out sarah.bin
cargo run -p wad_builder --release -- fix-model-mtrl --block sarah.bin --out sarah_fixed.bin
cargo run -p wad_builder --release -- replace-block --patch-wad vz-patch.wad \
    --path pmc_hum_sarah --data sarah_fixed.bin --out vz-patch-new.wad

# Copy blocks from one patch WAD into another (target = --patch-wad, source = --from).
cargo run -p wad_builder --release -- merge-blocks --patch-wad output/data/vz-patch.wad \
    --from output/parts/tank.wad --block pmc_veh_tank --out output/data/vz-patch.wad
```

## Key concepts / gotchas

- **`packed_field` sizes the engine's decompression buffer.** The INDX page count (`packed_field`) tells the engine to allocate `page_count << 15` (32 KB pages; engine `FUN_00875b00`) as the decompression destination. An undersized value when the new data is larger makes the decompressor overrun the destination into adjacent heap (observed as the `0x6B6FDA` render-singleton vtable crash). `replace-block` sets it exactly from the decompressed size; `merge-blocks` raises it when the source WAD carried an undersized value and never lowers it; `filter-keep` and `drop-blocks` copy surviving blocks verbatim.
- **A rebuilt WAD's CSUM `meta` is recomputed from its blocks.** Every command that writes a patch WAD (`replace-block`, `merge-blocks`, `build-skin`, `filter-keep`, `drop-blocks`, and both extra binaries) goes through `mercs2_formats::patch_wad::build_patch_wad_multi` (directly or via `merge_patch_wads`). It keeps the CSUM *value* it is given (the input WAD's; `0` for `override_base_blocks` and `stringdb_patch`) and sets `meta` to the largest entry count of any block (`csum_meta_for`). The engine sizes its block-entry install ring from the largest `meta` of every mounted WAD and never installs a block with more entries than that (`docs/format_reference.md`, CSUM row); [wad_simulator](wad_simulator) reports such a block.
- **Every UCFX container ends with an 8-byte `CSUM` trailer** = `"CSUM"` + CRC-32/JAMCRC (`crc32_mercs2`) over `[UCFX .. pre-CSUM]`. Script and model entries are found by `pandemic_hash_m2(name)`.
- **Block subcommands take a decompressed block.** They do not open a WAD. Go through `dump-block` / `replace-block`.
- **Path matching is a case-insensitive substring match** on the block's path (`--path`, `--keep`, `--drop`, and `--block` in `merge-blocks`), not an exact name. `--path` acts on the first match; `--keep`, `--drop` and `--block` act on every match, so a broad substring sweeps in neighbours.
- **`replace-lua` rebuilds the script container from the new bytecode.** The `--luac` must start with the `\x1bLua` signature. The container's INFO and DEPS chunks are derived from the new LuaQ the way the retail compiler derived them, and the replace fails when the new bytecode no longer imports every module the retail DEPS listed. When the new bytecode is byte-identical to the old, `replace-lua` additionally asserts the rebuilt block reproduces the input exactly.
- **Model editors skip entries they cannot apply to.** `fix-model-mtrl`, `fix-model-vertices`, `unwrap-mesh`, `reskin-eyes` and `repoint-tex` walk every container entry; an entry the edit does not apply to (no MTRL, too few `--bone`s, and so on) is reported per entry and left unchanged, and the run still writes `--out`. Read the per-entry lines and the final count.
- **`rebuild-resident-tex` needs `--page` in descending mip order** (P003 first) and errors when the concatenated page bodies are smaller than the resident body: that means a missing tier.
- **`set-tex-specular` and `rebuild-resident-tex` read one UCFX at offset 20.** They expect a single-entry texture block; a multi-entry block would be misread.
- **`unwrap-mesh` without `--drop-slots` only strips `AREA`.** The MESH wrapper still hides the subtree from the skinned-mesh walker; `reskin-eyes` is the edit that keeps all slots loadable.
- **Why `fix-model-mtrl` is a post-convert edit.** The engine writes `count` 12-byte `{hash, 0xF011157A, 0}` records into a fixed 10-slot array, so a transposed count overruns it and faults in `Mtrl_Parse`. The converter-side full-array fix in [ucfx_byteswap](ucfx_byteswap) changed world-load behaviour; on-demand assets (skins applied via `SetOutfit`) have no world-load, so the correction is applied here, after conversion.

### Where the model surgery comes from

The mesh/skin commands come from a live x32dbg session on Sarah's model. Static `MESH` eye slots inside a skinned character are stepped over by the skinned-mesh consumer `MeshSkin_ConsumeChunk` (`FUN_004796f0`), so their vertex buffer is built zero-size, D3D `CreateVertexBuffer` returns null, and the game dies at `0x0085C8D0`. The all-skinned `pmc_hum_obama` model supplied the INFO(56) PgSkin byte template (`OBAMA_EYE_INFO56` in `main.rs`; shaders `PgSkinNoTangentVP` `0x4e8f3ae1` / `PgSkinShadowVP` `0x0f8fae93`).

## Extra binaries

Two more binaries build patch WADs for cases `replace-block` cannot cover. Both take hand-parsed arguments (there is no `--help`; an unknown argument is an error).

- **`override_base_blocks`** builds a patch WAD that overrides **resident base-game** blocks. `replace-block` edits blocks already in a patch WAD, and hosting an injected character in a non-resident block takes the on-demand load path, which wedges on the `STATE_WAITFORGAME` refcount (a hang, or the `0x0052A10E` AV when an injected model sits resident-but-inactive). Base costumes work because they are already resident, so an injected character replaces a resident base block: a patch WAD whose block paths match `vz.wad`'s own, relying on last-wins WAD overlay to shadow the base block in place. Every ASET row pointing at the replaced block is carried over, and the page count is recomputed.

  - `--base-wad <vz.wad>` and `--out <patch.wad>` are required, plus at least one `--replace <name_or_0xHASH>=<block.bin>`; the name must have a primary ASET row in the base WAD.
  - `--add-layer <name_or_0xHASH>` (after a `--replace`) appends a new layer ASET row (type 9, primary, single-block) to that block, so a freshly appended layer sub-block's name becomes resolvable. It refuses a hash the block already advertises.

  ```sh
  cargo run -p wad_builder --release --bin override_base_blocks -- \
      --base-wad vz.wad --out vz-patch.wad \
      --replace pmc_hum_sarah=sarah_injected.bin
  ```

- **`stringdb_patch`** is the text-delivery path for the unofficial fix pack. It lifts a `stringdb` block out of a WAD, rewrites individual strings, re-stamps the container CSUM, validates the container, and emits a single-block patch WAD. The output **name matters**: WAD overlay is last-mounted-wins, and `shell.wad` and `vz.wad` share the single `<level>.wad` mount slot while shipping a byte-identical `English` stringdb, so patching one fixes only half the game. `English-patch.wad` mounts last in every session, so it overrides both.

  - `--source-wad` and `--out` are required; `--asset` names the stringdb (default `English`).
  - `--set-text "Old exact text=New text"` and `--set 0xHASH=New text` (both repeatable) rewrite by exact text or by key hash. A rewrite that matches nothing is an error.
  - By default only edits that keep the KEYS/STRS chunk sizes are accepted, which keeps the layout byte-identical; `--allow-resize` re-lays-out the container and updates the entry table's `chunk_size`.
  - `--selftest-resize` re-lays-out the shipped container substituting nothing and requires a byte-identical result; run it before relying on `--allow-resize`. `--dump-layout` prints the container's chunks. Both exit without writing.

  ```sh
  cargo run -p wad_builder --release --bin stringdb_patch -- \
      --source-wad vz.wad --out English-patch.wad \
      --set-text "Old exact text=New text"
  ```

## See also

- [mercs2_quartermaster](mercs2_quartermaster): builds a full Shipment; the layer above this
- [wad_simulator](wad_simulator): validates a finished WAD against the engine's load invariants
- [mercs2_smuggler](mercs2_smuggler), [densify](densify), [mercs2_poc](mercs2_poc): sibling mod-author tools
- [mercs2_formats](mercs2_formats): the container/WAD/hash/CSUM/sges library and model editors this is built on
- [ucfx_byteswap](ucfx_byteswap): the Xbox→PC converter whose MTRL output `fix-model-mtrl` corrects
- [dlc_port](dlc_port): the extraction/port tool
- [Shipment-Authoring](Shipment-Authoring), [Quartermaster-Workflow](Quartermaster-Workflow)
