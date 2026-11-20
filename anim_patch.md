# anim_patch

Exports a single base-game animation block (by default the player's rig) out of `vz.wad`, optionally modifies its clips — freeze, splice in an external Havok packfile, or round-trip every clip through Havok's AssetCc2 — and repacks it into a `vz-patch.wad` overlay for controlled Mercenaries 2 animation modding.

**Kind:** binary (single `[[bin]]`, no library surface). **Key dependencies:** [mercs2_formats](mercs2_formats) (`ffcs`, `sges`, `animgroup`, `patch_wad`, and the clip passes in `anim::perturb`), `clap`, and `winreg` on Windows.

## What it is / why it exists

`anim_patch` is a headless CLI that takes one animgroup block from the shipped `vz.wad`, runs it through the real modding pipeline, and emits a minimal patch WAD that overrides just that block. It makes **animation** modding tractable and *safe to trust* — every pack path re-decompresses the block it just compressed and asserts byte-exact equality before writing, so the identity round-trip is checkable before anyone changes a single coefficient.

On top of the shared WAD pipeline it does three things:

1. **Locates the human-rig animgroup block** for a character — non-trivial because clip hashes such as the player idle `0x24F8C8E6` are shared across every character's rig.
2. **Modifies clips in place** on the decompressed bytes, through `mercs2_formats::anim::perturb`: `freeze_clip` zeroes a clip's dynamic wavelet coefficient stream to hold a static / near-bind pose; `replace_clip` splices an external Havok packfile into a clip's region.
3. **Drives AssetCc2** (`--assetcc`), the period-correct Havok 5.5 content tool, to rebuild every clip of the block from source and splice each back.

Everything else — reading FFCS, decompressing blocks, `compress_sges`, wrapping a `PatchBlock`, `build_patch_wad_multi` — is reused from [mercs2_formats](mercs2_formats): source the target block via its ASET entry, copy its exact `path_string` and *all* of its ASET entries, compress, wrap, assemble.

## Where it fits

Part of **Diagnostics & Analysis**: like [mercs2_probe](mercs2_probe) and [mercs2_reassemble](mercs2_reassemble), it reads the retail archive and reasons about a specific asset class, but it also *produces* a loadable overlay, so it straddles into authoring territory alongside [mercs2_poc](mercs2_poc).

- **Depends on** [mercs2_formats](mercs2_formats) for the entire WAD read/write path (`ffcs::load_ffcs_archive`, `sges::{compress_sges, decompress_block, decompress_sges}`, `animgroup::parse_animgroup`, `patch_wad::build_patch_wad_multi`) and the clip passes (`anim::perturb::{freeze_clip, replace_clip}`).
- **Deploys into** the game's `data/vz-patch.wad`, the same overlay slot the rest of the shipment tooling targets (see [Shipment-Authoring](Shipment-Authoring)); the engine-side counterpart is the [mercs2_anim](mercs2_anim) runtime.
- **Nothing depends on it** — it is a leaf CLI (`publish = false`).
- Its game-directory resolver reproduces (rather than imports) `mercs2_engine::paths::resolve_game_dir`, as [mercs2_quartermaster](mercs2_quartermaster) does, to avoid pulling wgpu + winit into a headless tool.

## Usage

```
anim_patch [--wad <PATH>] [-o|--out <PATH> | --deploy]
           [--anim-name <SUBSTR> | --block-index <N> | --clip <HEX>]
           (--roundtrip | --freeze | --replace-clip <HEX> --replace-file <PATH> | --assetcc <AssetCc2.exe> | --list | --dump <PATH>)
```

| Flag | Meaning |
| --- | --- |
| `--wad <WAD>` | Source `vz.wad`. Defaults to the discovered game `vz.wad` (see Game discovery). |
| `-o, --out <OUT>` | Output patch WAD path (default `crates/anim_patch/out/vz-patch.wad`). |
| `--anim-name <SUBSTR>` | Select the animation block whose path contains this substring (case-insensitive). Default `characternameanimgroup_mattias`. |
| `--block-index <N>` | Select the block by explicit index (overrides `--anim-name` / `--clip`). |
| `--clip <HEX>` | Select the first animgroup block containing this clip name-hash (overrides `--anim-name`). |
| `--roundtrip` | Identity pass: recompress the block unmodified and assert a byte-exact round-trip before packing. |
| `--freeze` | Zero every clip's dynamic wavelet coefficient data (static / near-bind pose). |
| `--replace-clip <HEX>` + `--replace-file <PATH>` | Splice the external Havok packfile into the region of the clip with this hash. Given together. |
| `--assetcc <PATH>` | Round-trip every clip through this `AssetCc2.exe` (`--xml`, then `--strip --rules4101` native LE) and splice each back. |
| `--deploy` | Write to the discovered install's `data/vz-patch.wad` instead of the default output. Refused together with `--out`. |
| `--list` | Print the selected block's clips (`clip[i] 0xHASH @0xOFFSET`) and exit. |
| `--dump <PATH>` | Write the selected block's decompressed bytes and exit. |

Block selection precedence is **`--block-index` > `--clip` > `--anim-name`**. A block only qualifies if it owns an ASET entry with `type_id == TYPE_ID_ANIMATION` (16). Every run first prints the selected block, its path, ASET entry count, clip count, and whether the player-idle clip `0x24F8C8E6` is present.

Report which block the player rig lives in and list its clips:

```sh
cargo run -p anim_patch -- --list
```

Identity pass — prove a block survives decompress → recompress → pack byte-exact into the default output. **Run this first; nothing else is trusted until it passes:**

```sh
cargo run -p anim_patch -- --roundtrip
```

Freeze every clip in a specific character's animgroup and write it into the game:

```sh
cargo run -p anim_patch -- --anim-name characternameanimgroup_mattias --freeze --deploy
```

Freeze everything, then restore one clip from an externally built packfile — leaving that clip the only one that still animates:

```sh
cargo run -p anim_patch -- --freeze --replace-clip 0x24F8C8E6 --replace-file idle_rt.bin
```

Rebuild every clip of the block through the Havok 5.5 toolchain:

```sh
cargo run -p anim_patch -- --assetcc "C:/HCT55/AssetCc2.exe"
```

Explicit WAD, explicit block index (as printed by `--list`), dump the decompressed bytes for inspection:

```sh
cargo run -p anim_patch -- --wad "D:/Games/Mercs2/data/vz.wad" --block-index 1234 --dump out/block.bin
```

Select by clip hash instead of by name (see the gotcha):

```sh
cargo run -p anim_patch -- --clip 0x24F8C8E6 --list
```

**Mode rules.** `--roundtrip` and `--freeze` are mutually exclusive; `--roundtrip` cannot combine with `--replace-clip`; `--replace-clip` and `--replace-file` must be given together. Without `--list` or `--dump`, at least one of `--roundtrip`, `--freeze`, `--replace-clip`, `--assetcc` is required. When several apply they run in this order: `--assetcc`, then `--freeze`, then `--replace-clip`.

### Game discovery

The source `vz.wad` (when `--wad` is absent) and the `--deploy` target resolve from, in order: `$MERCS2_GAME_DIR`, `$VZ_WAD`, then the EA Games registry key `HKLM\SOFTWARE\WOW6432Node\EA Games\Mercenaries 2 World in Flames` → `Install Dir`. Both env vars accept the install root, its `data` folder, or a WAD file inside it and normalise to the root, so `vz.wad` and `vz-patch.wad` always come from the **same** install. The registry lookup is Windows-only. `--deploy` writes only to the discovered install: when none of the three resolves, the run fails (`set MERCS2_GAME_DIR or VZ_WAD, or drop --deploy and pass --out`). `--deploy` and `--out` name two different destinations, so clap refuses the pair at parse time (`conflicts_with = "out"`) before anything is read; use `--out` for any path other than the install's.

## Key concepts / gotchas

- **`--clip` is not a character selector.** Shared clip hashes such as the player-idle `0x24F8C8E6` exist in *every* character's rig, so `--clip` grabs whichever copy appears first in the archive (jennifer's, in practice). `--anim-name` is the intended selector because the player (Mattias) loads a *different* block than the one the shared clip hash first lands in.
- **The `--anim-name` default is scoped** to `characternameanimgroup_mattias`, not a bare `mattias`, because `mattias` alone also matches the chopper / briefing animgroups. An ambiguous `--anim-name` is an error, and the tool prints the matching candidate blocks so you can narrow it.
- **Clip passes are bounded to the clip's region** `[havok_offset, next clip's havok_offset)` (or the block end), so a miss can never spill into an adjacent clip.
- **`--freeze` skips clips it cannot read.** Clips with no locatable wavelet `quantData` (interleaved / delta / spline, or `quantDataSize == 0`) are skipped; if *no* clip could be frozen the run fails rather than packing an unchanged block. The wavelet struct finder scans the whole packfile slice and accepts a struct only when `animType == 3` with a finite duration in 0.001..=600.0, a track count in 1..=500, and a block size of 2/4/8/16/32/64.
- **Freezing zeroes only the dynamic per-frame coefficient blob.** The header, static/dynamic masks, block index, static DOFs, and quantization descriptors are left intact — that is why the result is a static / near-bind pose rather than garbage.
- **`--replace-clip` must fit.** A replacement packfile larger than the clip's region is an error. `replace_clip` writes the new packfile at the start of the region and leaves the region's remaining bytes as they were (they are not zeroed).
- **`--assetcc` skips clips AssetCc2 does not round-trip.** A clip whose `--xml` or native output file does not appear, or whose output does not fit its region, is counted as skipped; if no clip round-trips, the run fails. Scratch files go to the system temp dir (`anim_assetcc_batch`).
- **Every pack path re-decompresses what it just compressed and asserts equality before writing.** `sges` is lossless, so a mismatch means the pipeline is broken, not the data. `--roundtrip` additionally asserts the working bytes equal the original (nothing was changed).
- **ASET entries are preserved verbatim.** The block is repacked with its exact `path_string` and *all* of its ASET entries; each row passes the original low 16 bits of `packed_block_ref` because `build_patch_wad_multi` re-derives the block index into the high bits from the block's position. The packed page count is `(decompressed_len + 0x7FFF) / 0x8000`.
- **The CSUM row's value is the source WAD's; its `meta` is computed.** `write_wad` passes the source `CSUM` value to `build_patch_wad_multi`, which sets `meta` to the block's entry count (`patch_wad::csum_meta_for`) — the value the engine sizes its block-entry install ring from.

## See also

- [mercs2_formats](mercs2_formats) — the WAD/FFCS/sges/animgroup pipeline this crate builds on; owns the wavelet layout and the `anim::perturb` passes.
- [mercs2_anim](mercs2_anim) — the engine-side animation runtime.
- [mercs2_quartermaster](mercs2_quartermaster) — reproduces the same game-directory resolver for the same headless reason.
- [mercs2_probe](mercs2_probe), [mercs2_reassemble](mercs2_reassemble) — sibling Diagnostics & Analysis tools over the retail archive.
- [Kinds-Animation](Kinds-Animation) — the Shipment kinds for animation content.
- [Shipment-Authoring](Shipment-Authoring), [Getting-Started](Getting-Started) — where the `vz-patch.wad` overlay fits in the modding workflow.
