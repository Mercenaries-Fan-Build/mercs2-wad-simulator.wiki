# anim_patch

Exports a single base-game player-animation block out of `vz.wad`, optionally perturbs its clips, and repacks it into a `vz-patch.wad` overlay for controlled Mercenaries 2 animation modding.

**Kind:** binary (single `[[bin]]`, no library surface). **Maturity:** mature for its scope — a real, working tool with a hard byte-exact verify gate on every pack, robust block selection, and registry/env game discovery; the perturbation surface is deliberately narrow (one pass, `--freeze`, with room for more). **Key dependencies:** [mercs2_formats](mercs2_formats) (`ffcs`, `sges`, `animgroup`, `patch_wad`, `anim`), `clap`, and `winreg` on Windows.

## What it is / why it exists

`anim_patch` is the animation counterpart to the cube-mod proof of concept: a headless CLI that takes one animgroup block from the shipped `vz.wad`, runs it through the real modding pipeline, and emits a minimal patch WAD that overrides just that block. It exists to make **animation** modding tractable and *safe to trust* — every path re-decompresses the block it just compressed and asserts byte-exact equality before writing, so the identity round-trip is provable before anyone perturbs a single coefficient.

It does two genuinely new things on top of the existing pipeline:

1. **Locates the human-rig animgroup block** that owns the player-idle clip `0x24F8C8E6` — non-trivial because that clip hash is shared across every character's rig.
2. **Perturbs clips in place** on the decompressed bytes (`perturb.rs`), currently the `--freeze` pass that zeroes each clip's dynamic wavelet coefficient stream to hold a static / near-bind pose.

Everything else — reading FFCS, decompressing blocks, `compress_sges`, wrapping a `PatchBlock`, `build_patch_wad_multi` — is reused verbatim from [mercs2_formats](mercs2_formats), following the same block-build pattern documented for the cube_mod PoC.

## Where it fits

Part of **Diagnostics & Analysis**: like [mercs2_probe](mercs2_probe) and [mercs2_reassemble](mercs2_reassemble), it reads the retail archive and reasons about a specific asset class, but it also *produces* a shippable overlay, so it straddles into authoring territory alongside [mercs2_poc](mercs2_poc).

- **Depends on** [mercs2_formats](mercs2_formats) for the entire WAD read/write path (`ffcs::load_ffcs_archive`, `sges::{compress_sges, decompress_block, decompress_sges}`, `animgroup::parse_animgroup`, `patch_wad::build_patch_wad_multi`). Its private wavelet offsets intentionally mirror `mercs2_formats::anim`'s `W_OFF_*` constants and `find_wavelet_struct` — see the gotcha below.
- **Deploys into** the game's `data/vz-patch.wad`, the same overlay slot the rest of the shipment tooling targets (see [Shipment-Authoring](Shipment-Authoring)); the frozen animation is then loaded by the engine's [mercs2_anim](mercs2_anim) runtime.
- **Nothing depends on it** — it is a leaf CLI, not a library.
- Its game-directory resolver deliberately reproduces (rather than imports) `mercs2_engine::paths::resolve_game_dir`, exactly as [mercs2_quartermaster](mercs2_quartermaster) does, to avoid pulling wgpu + winit into a headless tool. Keep the three in step.

## Usage

Synopsis:

```
anim_patch [--wad <PATH>] [--out <PATH>]
           [--anim-name <SUBSTR> | --block-index <N> | --clip <HEX>]
           (--roundtrip | --freeze | --list | --dump <PATH>)
           [--deploy]
```

Block selection precedence is **`--block-index` > `--clip` > `--anim-name`** (default `characternameanimgroup_mattias`, the player's rig). A block only qualifies if it owns an ASET entry with `type_id == TYPE_ID_ANIMATION` (16).

Report which block the player rig lives in and list its clips:

```sh
cargo run -p anim_patch -- --list
```

Identity pass — prove a block survives decompress → recompress → pack byte-exact into the scratch output. **Run this first; nothing else is trusted until it passes:**

```sh
cargo run -p anim_patch -- --roundtrip
```

Freeze every clip in a specific character's animgroup and write it into the live game:

```sh
cargo run -p anim_patch -- --anim-name characternameanimgroup_mattias --freeze --deploy
```

Explicit WAD, explicit block index (as printed by `--list`), dump the decompressed bytes for inspection:

```sh
cargo run -p anim_patch -- --wad "D:/Games/Mercs2/data/vz.wad" --block-index 1234 --dump out/block.bin
```

Select by clip hash instead of by name (legacy — see the gotcha):

```sh
cargo run -p anim_patch -- --clip 0x24F8C8E6 --list
```

Output goes to `--out` (default `crates/anim_patch/out/vz-patch.wad`); the game's real `data/vz-patch.wad` is written **only** when `--deploy` is passed. `--roundtrip` and `--freeze` are mutually exclusive, and one of the four modes is required.

### Game discovery

The source `vz.wad` and the deploy target resolve from, in order: `$MERCS2_GAME_DIR`, `$VZ_WAD`, then the EA Games registry key `HKLM\SOFTWARE\WOW6432Node\EA Games\Mercenaries 2 World in Flames` → `Install Dir` + `data\vz.wad`. Both env vars accept the install root, its `data` folder, or a WAD file inside it and normalise to the root, so `vz.wad` and `vz-patch.wad` always come from the **same** install. Registry discovery is Windows-only; elsewhere `--wad` is mandatory and `--deploy` requires an explicit `--out`.

## Key concepts / gotchas

- **`--clip` is not a character selector.** Shared clip hashes such as the player-idle `0x24F8C8E6` exist in *every* character's rig, so `--clip` grabs whichever copy appears first in the archive (jennifer's, in practice). `--anim-name` is the intended selector because the player (Mattias) loads a *different* block than the one the shared clip hash first lands in.
- **The `--anim-name` default is scoped** to `characternameanimgroup_mattias`, not a bare `mattias`, because `mattias` alone also matches the chopper / briefing animgroups. An ambiguous `--anim-name` is a hard error, and the tool prints the matching candidate blocks so you can narrow it.
- **`--freeze` bounds each clip's wavelet search** to `[havok_offset, next clip's havok_offset)` so a miss can never spill into and corrupt an adjacent clip. Clips with no locatable wavelet `quantData` (interleaved / delta / spline, or `quantDataSize == 0`) are skipped; if *no* clip could be frozen the run fails rather than packing an unchanged block.
- **Freezing zeroes only the dynamic per-frame coefficient blob.** The header, static/dynamic masks, block index, static DOFs, and quantization descriptors are left intact — that is why the result is a static / near-bind pose rather than garbage.
- **Every pack path re-decompresses what it just compressed and asserts equality before writing.** `sges` is lossless, so a mismatch means the pipeline is broken, not the data. `--roundtrip` additionally asserts the working bytes equal the original (nothing was perturbed).
- **The wavelet on-disk offsets are a duplicated invariant.** `perturb.rs` hard-codes the `hkaWaveletSkeletalAnimation` layout (Havok 5.5.0-r1, 32-bit LE): `W_OFF_ANIM_TYPE` 8, `W_OFF_DURATION` 12, `W_OFF_NUM_TT` 16, `W_OFF_BLOCK_SIZE` 40, `W_OFF_QUANT_DATA_IDX` 80, `W_OFF_QUANT_DATA_SIZE` 84, struct size 96. These intentionally mirror the private `W_OFF_*` constants in `mercs2_formats::anim`, and the struct finder mirrors `anim::find_wavelet_struct`. If the format layout in [mercs2_formats](mercs2_formats) changes, this copy must change with it.
- **The struct finder scans the whole packfile slice**, not the 4096-byte heuristic window `anim::find_wavelet_struct` uses, so larger/differently-laid-out clips are also caught. The gate — `animType == 3` plus a plausible finite duration (0.001..=600.0), track count (1..=500), and block size (one of 2/4/8/16/32/64) — is strict enough to make a false positive vanishingly unlikely.
- **ASET entries are preserved verbatim.** The block is repacked with its exact `path_string` and *all* of its ASET entries; `to_patch_aset` re-passes the original sub-entry (low 16 bits of `packed_block_ref`) because `build_patch_wad_multi` re-derives the block index into the high bits from the block's position. The packed page count is `(decompressed_len + 0x7FFF) / 0x8000`.

## Status

Working and trustworthy within a deliberately narrow scope. What is complete: FFCS load, all four modes (`--list`, `--dump`, `--roundtrip`, `--freeze`), block selection with disambiguation, the byte-exact verify gate, and Windows/env game discovery. What is scaffolded for growth: `perturb.rs` is structured so new perturbation passes (retime, mask-zero, bind-pose swap, …) drop in next to `freeze_clip` without touching the WAD-build plumbing in `main.rs` — the module boundary is the seam.

The other seam is against [mercs2_formats](mercs2_formats): this crate treats the format library as the single source of truth for the WAD pipeline, but *copies* the wavelet field offsets and struct-finder heuristic rather than depending on the private `anim` internals. That duplication is intentional (it keeps the pass self-contained) but is the one place drift can bite.

## See also

- [mercs2_formats](mercs2_formats) — the WAD/FFCS/sges/animgroup pipeline this crate builds on; owns the canonical `anim` wavelet layout.
- [mercs2_anim](mercs2_anim) — the engine-side animation runtime that consumes the patched block.
- [mercs2_poc](mercs2_poc) — the cube_mod proof of concept whose block-build pattern this follows.
- [mercs2_quartermaster](mercs2_quartermaster) — reproduces the same game-directory resolver for the same headless reason.
- [mercs2_probe](mercs2_probe), [mercs2_reassemble](mercs2_reassemble) — sibling Diagnostics & Analysis tools over the retail archive.
- [Shipment-Authoring](Shipment-Authoring), [Getting-Started](Getting-Started) — where the `vz-patch.wad` overlay fits in the modding workflow.
