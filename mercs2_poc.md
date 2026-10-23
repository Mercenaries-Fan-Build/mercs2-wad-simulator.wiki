# mercs2_poc

The character-injection workbench: bring a novel, externally-authored skinned character (Mixamo / glTF) into Mercenaries 2 in the shipped format, plus the probes that measure each step.

- **Kind:** binary crate (twelve `src/bin/*` CLIs, eleven of which share one `gltf.rs` adapter module; no library target). `publish = false`.
- **Most important dependency:** [mercs2_formats](mercs2_formats). Everything here is a thin CLI over `char_skin`, `char_import`, `model_inject`, `skeleton` and `model_cubeize`. The only other dependency is `serde_json`.

## What it is / why it exists

The hard problem in character modding is not getting a mesh into a block; it is getting the **skinning** into the *shipped format* so the engine animates it instead of tearing it. Retail characters skin as palette-relative `BLENDINDICES` against a per-group `INFO(56)` range table, over a rig that has been direction-aligned (re-posed) to the target skeleton. Inheriting a Mixamo rig's own weights does not produce that.

`inject_character` is the one-step tool for it: it takes a rigged `.glb` and a real NPC **donor block** and writes an injected model block with shipped-format skinning. The donor is both the injection target and the source of the target skeleton (its `HIER` is the 84/100-bone rig the import is re-posed onto).

The work lives in [mercs2_formats](mercs2_formats)`::char_skin` (the Rust port of Logan's `mercs2-mesher`) and `model_inject::inject_character_into_donor_block`; this crate is the CLI front door onto them.

The other binaries measure specific steps of the import (how joint-mapping quality is lost, whether weight transfer is valid, whether a conformed forearm corkscrews, whether the injected block decodes back to the bones `char_skin` intended).

## Where it fits

This is an end-of-chain **For Mod Authors** tool. It sits downstream of the format library and produces an injected block you then package:

- **Depends on** [mercs2_formats](mercs2_formats) for all real work.
- **Nothing depends on it as a library.** Its consumers are people and the Quartermaster workflow, which performs the equivalent injection when a Shipment's `add_outfit` injects a model (see [mercs2_quartermaster](mercs2_quartermaster) and [Contribution-Kinds](Contribution-Kinds)).
- **One glTF reader.** `gltf.rs` is an 18-line adapter over `mercs2_formats::char_import::load_char_glb`, the same reader [mercs2_workshop](mercs2_workshop) uses, so the CLIs and the Workshop import a character's rigid bone-parented parts (eyes, teeth, equipment packs) the same way. Every tool that reads a `.glb` (all but `bind_agree`, which reads only a block) pulls it in with `#[path = "../gltf.rs"] mod gltf;`.

To go from an injected block to something the game loads, see [wad_builder](wad_builder) / [wad_simulator](wad_simulator) and [Shipment-Authoring](Shipment-Authoring).

## Usage

Build the binaries with `cargo build -p mercs2_poc --release`. The main tool:

```
inject_character --glb <model.glb> --donor <block.bin> --group <n[,n2,...]> --out <out.bin>
                 [--name <hex>] [--repoint <from_hex>:<to_hex>]... [--container-verts <tsv>]
```

Example: inject a Mixamo character over an NPC donor group, renaming the model and repointing a material hash:

```
inject_character \
  --glb 50cent.glb \
  --donor mattias_block.bin \
  --group 3 \
  --name 0x1A2B3C4D \
  --repoint 0xDEADBEEF:0xCAFEF00D \
  --container-verts mattias_group3.tsv \
  --out 50cent_injected.bin
```

What it prints, and why you read it:

- The donor skeleton summary (`N HIER bones, rest height X m`): confirms you loaded the rig you meant to.
- The retarget line and whether the transform is `Estimated` (see the first gotcha).
- The **validation battery**: `char_skin::validate` emits named checks (each with an engine-reference note) plus hard limits, then an overall worst status. This is the go/no-go before packaging.
- The write line: target group, vertex/strip counts, and which groups were emptied.

The other binaries take positional arguments:

| Binary | Arguments | Purpose |
| --- | --- | --- |
| `inject_character` | flags above | The one-step shipped-format import. |
| `verify_skin_roundtrip` | `<model.glb> <donor.block> <injected.bin> <group>` | Does the injected block decode back to the bones `char_skin` intended? Compares `model_cubeize::read_model_meshes` (which expands the per-group `INFO(56)` palette to global HIER indices as the engine does) against the mapping `char_skin` meant to write. |
| `map_census` | `<model.glb> <donor.block>` | Where joint-mapping quality is lost: counts direct vs *inherited* (collapsed) joints and names the collapse points. |
| `xfer_probe` | `<model.glb> <donor.block>` | Precondition for weight transfer: do the shipped donor mesh and the conformed import occupy the same space? |
| `xfer_apply` | `<model.glb> <donor.block> <out.bin> [--name 0xHASH] [--group N] [-k N] …` | Sample the shipped donor's skinning onto a conformed import and write the injected block; also carries the sub-object triangle→group partition. |
| `bind_agree` | `<block.bin>` | Does a model's `HIER` stored inverse-bind (`+80`) agree with its chained local matrices (`+16`)? |
| `char_diag` | `<model.glb> <skeleton.json>` | Dump the per-bone re-pose for the neck/head chain plus the validation battery against a JSON target skeleton. |
| `arm_sims` | `<model.glb> <donor.block>` | Per-target-bone conform similarity for the arm chain plus the LBS seam gap. |
| `armfit_dump` | `<model.glb> <donor.block> <b0,b1,…>` | Swing/twist decomposition of each bone's re-pose along a chain. |
| `armtwist` | `<model.glb> <donor.block> <elbow> <wrist>` | Whether the conformed forearm has a roll gradient (corkscrew) the source limb does not. |
| `handaudit` | `<model.glb> <donor.block>` | Conformed palm-frame orientation against the donor skeleton's own palm frame. |
| `strip_budget` | `<model.glb> [<model.glb> …]` | The real per-model index/vertex budget against the `u16` ceiling, naive vs adjacency strips. |

## Key concepts / gotchas

- **Estimated vs supplied transform.** Without `--container-verts`, the model→container transform is *estimated* from bone correspondences, which is fine for preview; `inject_character` prints `NOTE: transform ESTIMATED` when that happens. For the exact placement, supply a `dump_group_verts` TSV of the grafted donor group (`# comment` lines, an `idx\tx\ty\tz` header, then rows) via `--container-verts`.
- **A wrong bone binding is invisible at rest.** At bind pose every bone transform is identity, so a mis-skinned character looks correct standing and tears the instant animation moves a bone. Round-trip the injected block with `verify_skin_roundtrip` rather than trusting a bind-pose preview.
- **Automap fallback collapses vertices to rigid.** The joint automap is name-pattern matching with an "inherit from the nearest mapped ancestor" fallback. An inherited joint is merged into an ancestor's palette slot, so several source joints share one slot, their weights sum, one dominates, and the vertex goes rigid. Run `map_census` to see where.
- **Spatial weight transfer needs matching bind poses.** Nearest-vertex weight transfer between meshes that are offset (e.g. a Z-up source against a Y-up donor) produces confident garbage. `xfer_probe` measures the shared-bind-pose precondition instead of assuming it.
- **Injected normals are conformed, not source.** Conforming re-poses the geometry, so the source glTF's normals stop describing the surface. `inject_character` ships the conformed normals (`cs.nrm`) and only falls back to the source normals when conforming produced none.
- **Multi-group changes the joint-index space.** Passing `--group a,b,...` takes the multi-group path, where each host group computes its own palette + `INFO(56)` table from the bones *it* uses, so the joints must carry **global donor HIER indices**. `inject_character` expands the palette slots back through the model palette (`char_skin::expand_ranges`) before calling `inject_character_multi_into_donor_block`.
- **Dense foreign rigs.** A draw group holds about 48 distinct bones / 8 palette ranges, so a dense import is forced onto the multi-group split. The Quartermaster's `add_outfit` `single_group: true` puts the whole mesh in one donor group on the source's own retargeted weights instead (see [mercs2_quartermaster](mercs2_quartermaster)).

## Seams

The only real boundary is [mercs2_formats](mercs2_formats): `char_import::load_char_glb` (the glTF reader), `char_skin::{build_character, validate, expand_ranges, TargetSkeleton, Mode}`, `skeleton::Skeleton`, `model_inject::{inject_character_into_donor_block, inject_character_multi_into_donor_block, ExternalMesh, MtrlRepoint}`, and `model_cubeize::read_model_meshes` (the decoder used to verify round-trips).

## See also

- [mercs2_formats](mercs2_formats): the format library this crate is a CLI over (`char_skin`, `char_import`, `model_inject`)
- [mercs2_quartermaster](mercs2_quartermaster): the packaging workflow; `add_outfit` performs the equivalent skin injection
- [mercs2_workshop](mercs2_workshop): shares the `char_import` glTF reader
- [wad_simulator](wad_simulator) / [wad_builder](wad_builder): turn the injected block into a loadable shipment
- [mercs2_mesh](mercs2_mesh): mesh-level format details
- [Shipment-Authoring](Shipment-Authoring), [Quartermaster-Workflow](Quartermaster-Workflow): the end-to-end mod-authoring path
