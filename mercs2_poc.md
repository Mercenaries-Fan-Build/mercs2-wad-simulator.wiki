# mercs2_poc

The character-injection workbench: bring a novel, externally-authored skinned character (Mixamo / glTF) into Mercenaries 2 the faithful, shipped-format way — plus the battery of probes that proved each step correct.

- **Kind:** binary crate (a set of `src/bin/*` CLIs sharing one `gltf.rs` adapter module; no library target). `publish = false`.
- **Maturity:** the flagship `inject_character` path is **mature** — it drives a byte-exact port that has produced in-game-confirmed characters. The rest of the crate is a **diagnostic workbench**: most of the twelve binaries are self-described "throwaway" measurement tools that back specific decisions. Treat `inject_character` as production; treat the others as investigation instruments.
- **Most important dependency:** [mercs2_formats](mercs2_formats) — everything here is a thin CLI shell over `char_skin`, `char_import`, `model_inject`, `skeleton`, and `model_cubeize`. The only other dep is `serde_json`.

## What it is / why it exists

The hard problem in character modding is not getting a mesh into a block — it is getting the **skinning** into the *shipped format* so the engine animates it instead of exploding it. Retail characters skin as palette-relative `BLENDINDICES` against a per-group `INFO(56)` range table, over a rig that has been direction-aligned (re-posed) to the target skeleton. Naively inheriting a Mixamo rig's own weights does not produce that.

`inject_character` is the one-step tool that does it correctly: it takes a rigged `.glb` and a real NPC **donor block**, and writes an injected model block with shipped-format skinning. The donor is doing double duty — it is both the injection target *and* the source of the target skeleton (its `HIER` is the 84/100-bone rig the import is re-posed onto).

The heavy lifting lives in [mercs2_formats](mercs2_formats)`::char_skin` (the Rust port of Logan's `mercs2-mesher`, itself byte-exact to the Python that produced two in-game-confirmed characters). This crate is the CLI front door onto it, plus `inject_character_into_donor_block` for the graft.

The other binaries exist because each faithful step was contested and had to be *measured* rather than argued. They are kept in-tree as the evidence trail: how joint-mapping quality is lost, whether weight transfer is valid, whether a conformed forearm corkscrews, whether the injected block round-trips back to the bones `char_skin` intended.

## Where it fits

This is an end-of-chain **For Mod Authors** tool. It sits downstream of the format library and produces an injected block you then package:

- **Depends on** [mercs2_formats](mercs2_formats) for all real work. Nothing else.
- **Nothing depends on it as a library** — it exposes no lib target. Its consumers are humans and the modkit/quartermaster workflow, which perform the equivalent injection when you run [mercs2_quartermaster](mercs2_quartermaster) `add_outfit` with a model to inject.
- **Sibling reader:** `gltf.rs` used to be a 436-line hand-rolled GLB parser — a second implementation of what [mercs2_workshop](mercs2_workshop)`::import` already did. They drifted (only the Workshop copy grew the rigid bone-parented-part pass, so these CLIs silently dropped eyes, teeth and equipment packs). Both copies are gone; `mercs2_formats::char_import` is now the single reader, and `gltf.rs` is an 18-line adapter over it. The twelve tools keep their `#[path = "../gltf.rs"] mod gltf;` line unchanged.

To go from an injected block to something the game loads, see [wad_simulator](wad_simulator) / [wad_builder](wad_builder) and [Shipment-Authoring](Shipment-Authoring).

## Usage

Build the binaries with `cargo build -p mercs2_poc`. The flagship:

```
inject_character --glb <model.glb> --donor <block.bin> --group <n[,n2,...]> --out <out.bin>
                 [--name <hex>] [--repoint <from_hex>:<to_hex>]... [--container-verts <tsv>]
```

Real example — inject a Mixamo character over an NPC donor group, renaming the model and repointing a material hash:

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

What it prints as it runs, and why you read it:

- The donor skeleton summary (`N HIER bones, rest height X m`) — confirms you loaded the rig you meant to.
- The retarget line (`verts, tris, palette slots over runs, mode`) and, crucially, whether the transform is `Estimated`. See the gotcha below.
- The **validation battery** — `char_skin::validate` emits named checks (with an engine-reference note per check) plus hard limits, then an overall worst-status. This is your go/no-go before packaging.
- The write line — target group, vertex/strip counts, and which groups were emptied.

The other binaries all take positional args (they are workbench tools, not polished CLIs):

| Binary | One-line purpose |
| --- | --- |
| `inject_character` | **The faithful one-step import** (above). |
| `verify_skin_roundtrip` | Does the *injected* block decode back to the bones `char_skin` intended? Compares the proven reader (`model_cubeize::read_model_meshes`, which expands the per-group `INFO(56)` palette to global HIER indices exactly as the engine does) against the mapping `char_skin` meant to write. |
| `map_census` | Where joint-mapping quality is lost: counts direct vs *inherited* (collapsed) joints and names the collapse points. |
| `xfer_probe` | Precondition check for weight transfer: do the shipped donor mesh and the conformed import actually occupy the same space? |
| `xfer_apply` | Experiment: sample the *shipped* donor's skinning onto a conformed import (also hosts the faithful sub-object triangle→group partition, not yet promoted into `inject_character`). |
| `bind_agree` | Does a model's `HIER` stored inverse-bind (`+80`) agree with its chained local matrices (`+16`)? |
| `char_diag` | Dump the per-bone re-pose for the neck/head chain + the validation battery, against a JSON target skeleton. |
| `arm_sims`, `armfit_dump`, `armtwist`, `handaudit` | Geometry probes for arm/hand conform quality (LBS seam gap, swing/twist decomposition, corkscrew roll gradient, palm-frame orientation). |
| `strip_budget` | Recompute the real per-model index/vertex budget against the `u16` ceiling instead of trusting a hardcoded triangle cap. |

## Key concepts / gotchas

- **Estimated vs proven transform — the single most important flag.** Without `--container-verts`, the model→container transform is *estimated* from bone correspondences. That is fine for preview only; `inject_character` prints a `NOTE: transform ESTIMATED` when it happens. For the exact, in-game-proven placement, supply a `dump_group_verts` TSV of the grafted donor group (`# comment` lines, an `idx\tx\ty\tz` header, then rows) via `--container-verts`.
- **A wrong bone binding is invisible at rest.** At bind pose every bone transform is identity, so a mis-skinned character *looks correct standing* and explodes the instant animation moves a bone — the classic "looks right standing, explodes when animated". This is exactly why `verify_skin_roundtrip` exists: never trust the bind-pose preview, round-trip the injected block.
- **Automap fallback collapses vertices to rigid.** The joint automap is name-pattern matching with an "inherit from the nearest mapped ancestor" fallback — and that fallback is *not* neutral. An inherited joint is merged into an ancestor's palette slot rather than getting its own, so several source joints share one slot, their weights sum, one dominates, and the vertex goes rigid. Measured: 85.4% of 50 Cent's vertices bound to exactly one bone vs 17.2% / 6.7% in shipped characters. Run `map_census` to see where.
- **Spatial weight transfer is a trap *unless* bind poses match.** Nearest-vertex weight transfer produces "confident garbage" when the two meshes are offset (e.g. CesiumMan Z-up vs Mattias Y-up). It is only valid once a *shared bind pose* is established, which is precisely what `char_skin` is supposed to guarantee — so `xfer_probe` measures that precondition instead of assuming it.
- **Injected normals are conformed, not source.** Conforming re-poses the geometry, so the source glTF's normals stop describing the surface (measured mean dot -0.01). `inject_character` ships `cs.nrm` (conformed) and only falls back to the source normals if conforming produced none.
- **Multi-group changes the joint-index space.** Passing `--group a,b,...` takes the multi-group path, where each host group computes its own palette + `INFO(56)` table from the bones *it* uses — so `mesh.joints` must carry **global donor HIER indices**, not whole-model palette slots. `inject_character` expands the slots back through the model palette (`expand_ranges`) before calling the multi-group injector. The multi-group split is even-by-triangle-order; the faithful sub-object partition still lives in `xfer_apply` and has not been promoted.
- **Dense foreign rigs.** Rigs above ~48 bones force the buggy multi-group split path; the single-group path is the proven one. (See [mercs2_quartermaster](mercs2_quartermaster) `single_group` handling.)

## Status

The crate is deliberately two-tier and will stay that way:

- **`inject_character` is mature.** It is the reference implementation of the faithful import and drives the same `char_skin` code that produced in-game-confirmed characters. Its one honest gap is that the sub-object triangle→group partition for multi-group injection is still in `xfer_apply`, not yet lifted into the main tool.
- **The probes are intentionally throwaway.** `char_diag`, `arm_sims`, `armfit_dump`, `armtwist`, `bind_agree`, `handaudit`, `map_census`, `strip_budget`, `xfer_probe`, and `xfer_apply` are measurement instruments that back specific correctness claims. They take positional args, print rather than return, and are not stabilized. Keep them as evidence, not as API.

**Seams against other crates.** The only real boundary is [mercs2_formats](mercs2_formats): `char_import::load_char_glb` (the single glТF reader), `char_skin::{build_character, validate, expand_ranges, TargetSkeleton, Mode}`, `skeleton::Skeleton`, `model_inject::{inject_character_into_donor_block, inject_character_multi_into_donor_block, ExternalMesh, MtrlRepoint}`, and `model_cubeize::read_model_meshes` (the proven decoder used to verify round-trips). `gltf.rs` is the seam that used to be duplicated against [mercs2_workshop](mercs2_workshop)`::import` and is now a thin re-export so both binary crates share one reader.

## See also

- [mercs2_formats](mercs2_formats) — the format library this crate is a CLI over (`char_skin`, `char_import`, `model_inject`).
- [mercs2_quartermaster](mercs2_quartermaster) — the packaging workflow; `add_outfit` performs the equivalent skin injection.
- [mercs2_workshop](mercs2_workshop) — hosts the sibling glTF importer now unified into `char_import`.
- [wad_simulator](wad_simulator) / [wad_builder](wad_builder) — turn the injected block into a loadable shipment.
- [mercs2_mesh](mercs2_mesh) — mesh-level format details.
- [Shipment-Authoring](Shipment-Authoring), [Quartermaster-Workflow](Quartermaster-Workflow) — end-to-end mod-authoring path.
