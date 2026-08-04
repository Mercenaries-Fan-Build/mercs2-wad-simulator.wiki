# wad_builder

The build side of asset injection: turn a raw or edited engine block into a valid, CSUM-correct block and patch it into a `vz-patch.wad` — with a byte-exact identity oracle proving the parse/serialize model is right *before* any edit is applied.

**Kind:** binary crate (three CLI binaries). **Maturity:** mature — real, load-bearing implementation; every write path self-verifies (re-parse the output, re-verify every container CSUM) before touching disk, and the model surgery commands were derived from live x32dbg sessions on real crashes. **Depends on:** [mercs2_formats](mercs2_formats) (patch-WAD I/O, sges (de)compression, CRC-32/JAMCRC, the `ScriptsBlock` container model) and `clap`.

## What it is / why it exists

Jumping off from [dlc_port](dlc_port) and the old `cube_mod`, `wad_builder` adds the *editing* those tools lack. It opens a decompressed engine block or a patch WAD, performs a surgical edit, re-serializes, and re-verifies. It started life as a Lua-script swapper inside a multi-entry `scripts_vz` block (compile from source → re-wrap BINN/UCFX → fix CSUM + `chunk_size`) and grew into model, texture, and whole-WAD surgery.

The design principle that makes it trustworthy: **`identity-test` is the correctness oracle.** Before it edits anything, it can prove the container model reproduces a real, shipped block byte-for-byte (parse → verify every CSUM → re-serialize → assert equality). Every mutating subcommand then re-parses its own output and re-verifies all container CSUMs before the file hits disk. An edit that the model can't round-trip fails loudly instead of shipping a block that validates cleanly and is quietly wrong in someone's game.

## Where it fits

This is a **For Mod Authors** tool — the low-level counterpart to [mercs2_quartermaster](mercs2_quartermaster) and [mercs2_smuggler](mercs2_smuggler). Where the quartermaster orchestrates a whole shipment, `wad_builder` is the scalpel for one block or one WAD. It sits alongside [wad_simulator](wad_simulator) (which validates a finished WAD against the engine's load invariants) and [densify](densify) (world-cell surgery).

- **Depends on** [mercs2_formats](mercs2_formats) for everything structural: `patch_wad` (read/build/merge patch WADs, `packed_field`), `sges` ((de)compression + round-trip), `crc32::crc32_mercs2` (CRC-32/JAMCRC), `hash::pandemic_hash_m2` (name→hash), and the `scripts_block` container model itself. Note that `scripts_block` **now lives in `mercs2_formats`**, not here — so library consumers (e.g. the Modkit GUI) can edit Lua without pulling in this binary crate.
- **Feeds** the outputs consumed by [wad_simulator](wad_simulator) and loaded by the retail engine / [mercs2_poc](mercs2_poc) test harness.

## Usage

Run from the `tools/wad_simulator` workspace root. The main binary is `wad_builder`; two more specialized binaries ship alongside it (see [Extra binaries](#extra-binaries)).

Commands split into three layers.

### 1. Decompressed-block edits

These operate on a **decompressed** block `.bin` — use `dump-block` to get one out of a WAD and `replace-block` to put it back.

| Command | What it does |
| --- | --- |
| `identity-test` | The oracle: parse a block, verify every container CSUM, re-serialize and assert byte-for-byte equality, then dump one entry's container layout. |
| `extract-lua` / `replace-lua` | Pull out / swap one script's LuaQ bytecode inside a multi-entry `scripts_vz` block (fixes BINN `body_size`, the BINN metadata `bytecode_size`, the CSUM, and the entry's `chunk_size`). |
| `fix-model-mtrl` | Un-transpose the `[u16 flags][u16 count]` pair in MTRL material records `1..n` that `ucfx_byteswap::convert_mtrl` left swapped. |
| `fix-model-vertices` | Un-transpose FLOAT16 vertex positions in mixed-decl STRM streams that `apply_strm_vertex_fix` skips. |
| `unwrap-mesh` | Strip `AREA` chunks from static-`MESH` groups in a skinned model; `--drop-slots` removes the MESH slots entirely (drop GEOM count, trim `INDX`). |
| `reskin-eyes` | Re-rig static `MESH` eye slots into `SKIN` groups: decl 24→32 (insert BLENDINDICES + BLENDWEIGHT), INFO(60 PgMesh)→INFO(56 PgSkin), drop `AREA`, retag, fix sibling spans. One `--bone` per slot, in order. |
| `set-tex-specular` | Set the specular flag (`INFO byte[8] = 0x20`) on a texture block and recompute CSUM. |
| `rebuild-resident-tex` | Fill a streamed texture's empty resident body by concatenating its P-tier streaming page bodies in **descending** mip order (P003, P002, P001) and truncating to the resident body size. |
| `repoint-tex` | Rewrite MTRL texture hashes per repeatable `--remap OLD:NEW` (8-hex) pairs. |
| `build-atlas` | Pack N decompressed single-entry texture blocks into one multi-entry atlas block (count + entry table + UCFX bodies). |

### 2. Patch-WAD edits

These operate on a `vz-patch*.wad` via `mercs2_formats::patch_wad`:

`list-blocks`, `dump-block` (decompress one block out), `replace-block` (sges-recompress new decompressed bytes back in), `filter-keep`, `drop-blocks`, `merge-blocks` (copy blocks from a source patch WAD into a target, preserving compressed data + ASET rows).

### 3. End-to-end

`build-skin` — open a patch WAD, decompress its `scripts_vz` block, replace one script's LuaQ, re-verify CSUMs, sges-recompress (with a decompress round-trip check), rebuild the WAD, then re-read the output and assert the edit is present.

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

These are engine traps the tool exists to navigate — do not work around them, honor them.

- **`packed_field` sizes the engine's decompression buffer.** The INDX page count (`packed_field`) tells the engine to allocate `page_count << 15` (32 KB pages; engine `FUN_00875b00`) as the decompression destination. `replace-block` and `merge-blocks` recompute it *exactly* from the decompressed size. A stale/undersized value when the new data is larger makes the decompressor overrun the dest buffer into adjacent heap — observed as the `0x6B6FDA` render-singleton vtable crash. Too-large is harmless but leaves INDX inconsistent with the body (the wad_simulator P2-8 flag), so the tool sets it exactly.
- **Every UCFX container ends with an 8-byte `CSUM` trailer** = `"CSUM"` + CRC-32/JAMCRC (`mercs2_formats::crc32::crc32_mercs2`) over `[UCFX .. pre-CSUM]`. Names are matched by `pandemic_hash_m2`. Layout provenance: `docs/modding_deep_dive.md` §4.6 / §5.2 / §5.3.
- **Block subcommands take a *decompressed* block.** They will not open a WAD directly. Go through `dump-block` / `replace-block`.
- **Path matching is a case-insensitive *substring* match** on the block's path string (`--path`, `--keep`, `--drop`, `--block`), not an exact name — a too-broad substring can match more blocks than you meant.
- **`replace-lua` refuses non-LuaQ bytecode:** the `--luac` must start with the `\x1bLua` signature. If the new bytecode is byte-identical to the old, it additionally asserts the rebuilt block reproduces the input exactly (an identity guard on the edit path).
- **`rebuild-resident-tex` needs `--page` in *descending* mip order** (P003 first) and errors out if the concatenated page bodies are smaller than the resident body — that means a missing tier, not something to pad around.
- **`unwrap-mesh` without `--drop-slots` is a primitive, not a fix.** It only strips `AREA`; the source records that this is *insufficient on its own* — the MESH wrapper still hides the subtree from the skinned-mesh walker. `reskin-eyes` is the actual fix, and it keeps all slots.
- **Why `fix-model-mtrl` lives here and not in the shared converter:** the converter-side full-array fix in [ucfx_byteswap](ucfx_byteswap) changed world-load behaviour and is parked. On-demand assets (skins applied via `SetOutfit`) have no world-load, so the post-convert correction is safe *here* but not there.

### Where the model surgery comes from

The mesh/skin commands are not guesses — they were derived from a live x32dbg session (2026-06-29) on Sarah's model. Static `MESH` eye slots inside a skinned character are stepped over by the skinned-mesh consumer `MeshSkin_ConsumeChunk` (`FUN_004796f0`), so their vertex buffer is built zero-size, D3D `CreateVertexBuffer` returns null, and the game dies at `0x0085C8D0`. The working all-skinned `pmc_hum_obama` model supplied the INFO(56) PgSkin byte template (`OBAMA_EYE_INFO56`; shaders `PgSkinNoTangentVP` `0x4e8f3ae1` / `PgSkinShadowVP` `0x0f8fae93`). Likewise `fix-model-mtrl` exists because the engine writes `count` 12-byte records into a *fixed 10-slot* array — a transposed count overruns it and faults in `Mtrl_Parse`.

## Extra binaries

Two additional binaries build patch WADs for cases `replace-block` cannot cover:

- **`override_base_blocks`** — build a patch WAD that overrides **resident base-game** blocks. This matters because the shipped `vz-patch.wad` carries only `dlc01` blocks, and hosting an injected character there is *wrong*: a DLC costume is not resident, so selecting it takes the on-demand load path and wedges on the unreleased `STATE_WAITFORGAME` refcount (a hang, or the `0x0052A10E` AV when an injected model sits resident-but-inactive). Base costumes work precisely *because* they are already resident, so an injected character must replace a resident base block — meaning a patch WAD whose block paths match `vz.wad`'s own, relying on last-wins WAD-overlay resolution to shadow the base block in place. `--replace name_or_0xHASH=block.bin` swaps a block; `--add-layer H` appends a new layer ASET row (type 9) so a freshly appended sub-block's name becomes resolvable to the asset system.

  ```sh
  cargo run -p wad_builder --release --bin override_base_blocks -- \
      --base-wad vz.wad --out vz-patch.wad \
      --replace pmc_hum_sarah=sarah_injected.bin
  ```

- **`stringdb_patch`** — the text-delivery path for the unofficial fix pack. It lifts a `stringdb` block out of a base WAD, rewrites individual strings, re-stamps the container CSUM, and emits a single-block patch WAD. The output **name matters**: WAD overlay is last-mounted-wins, and `shell.wad` and `vz.wad` share the single `<level>.wad` mount slot while shipping a byte-identical `English` stringdb — so patching one fixes only half the game. `English-patch.wad` mounts last in *every* session, so it can override both. By default only **equal-length** rewrites are accepted (keeps the layout byte-identical); `--allow-resize` re-lays-out the container and is gated on `--selftest-resize`, which re-lays-out the shipped container substituting nothing and demands a byte-exact result — so any layout logic the tool fails to model surfaces as a diff rather than a quietly-wrong container.

  ```sh
  cargo run -p wad_builder --release --bin stringdb_patch -- \
      --source-wad vz.wad --out English-patch.wad \
      --set-text "Old exact text=New text"
  ```

## Internal module map

Binary crate — no public library API (the reusable container model was promoted to [mercs2_formats](mercs2_formats)). Internal modules:

- `mercs2_formats::scripts_block` — the `ScriptsBlock` / `Entry` container model: `parse`, `serialize`, `verify_csums`, `find_by_name` (by `pandemic_hash_m2`), `extract_lua`, `replace_lua`, and `parse_container` for one entry's UCFX/BINN/LuaQ/CSUM layout. The parse/re-emit spine every edit reuses.
- `model_mtrl` — MTRL material-array walker: `fix_container_mtrl` (count transposition), `repoint_container_textures` (hash remap).
- `model_vertex` — `fix_container_vertices`: un-transpose FLOAT16 STRM vertex positions.
- `model_unwrap` — `unwrap_container_mesh` (strip `AREA`) and `drop_container_mesh_slots` (remove the whole static-MESH slot, fix GEOM count + `INDX`).
- `model_reskin` — `reskin_container_eyes`: static `MESH` → skinned `SKIN` group conversion.

## See also

- [mercs2_quartermaster](mercs2_quartermaster) — orchestrates a full shipment; the layer above this
- [wad_simulator](wad_simulator) — validates a finished WAD against the engine's load invariants
- [mercs2_smuggler](mercs2_smuggler), [densify](densify), [mercs2_poc](mercs2_poc) — sibling mod-author tools
- [mercs2_formats](mercs2_formats) — the container/WAD/hash/CSUM/sges library this is built on
- [ucfx_byteswap](ucfx_byteswap) — the Xbox→PC converter whose parked MTRL fix `fix-model-mtrl` compensates for
- [dlc_port](dlc_port) — the extraction/port tool this crate jumped off from
- [Shipment-Authoring](Shipment-Authoring), [Quartermaster-Workflow](Quartermaster-Workflow)
