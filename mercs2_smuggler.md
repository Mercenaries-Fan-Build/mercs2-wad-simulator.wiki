# mercs2_smuggler

Builds a `vz-patch.wad` overlay that overrides or adds Mercenaries 2 model / texture / script assets **by hash**, so custom content loads without ever touching `vz.wad` itself.

**Kind:** binary (one CLI, `smuggler`). **Maturity:** mature — the full inject/dump/list surface is implemented and is the tool the [asset-injection playbook](Shipment-Authoring) drives end to end. **Depends on:** [mercs2_formats](mercs2_formats) (does all the format work) and `clap` (derive CLI).

## What it is / why it exists

`smuggler` is the composition layer that turns parsed WAD internals into a shippable patch. It opens a source `vz.wad` (an FFCS archive), pulls out the block(s) you target, rebuilds their contents, sges-compresses the result, and emits a small patch WAD containing only the overridden/added blocks plus their ASET rows. The game loads that patch after the base WAD, and the by-hash override is **last-opened-wins** — nothing is injected into `vz.wad`.

The by-hash strategy is deliberate: it sidesteps the unsolved ASET name-hash problem (modding deep-dive Open Q#6). You never need to know an asset's *name*, only its hash — so replacing a model is a matter of matching its hash, not reconstructing a filename.

It builds four things, composable in a single run:

- **Model override** — `--inject-container <file.ucfx>` swaps the model container in a donor block for a pre-built UCFX container (e.g. the output of `tools/gltf_to_ucfx_model.py`).
- **New asset** — `--inject-extra "0xHASH:TYPEID:file"` (repeatable) mints an extra single-asset override block from a raw UCFX container. Supported `TYPEID`s are those it can map to a UCFX type hash: `19` = model (`0x5B724250`), `27` = texture (`0xF011157A`), `35` = script (`0x42498680`). Pair with `--extra-only` to build *only* these and touch no donor block.
- **Raw block override** — `--inject-block "<path_substr>:<file>"` (repeatable) looks a block up by path substring, carries its existing ASET entries and path forward, sges-compresses your raw decompressed block file, and overlays it. For content-additive overrides (augmented `layers_static` placements, edited resident-script blocks).
- **Cube-ize** — the original proof-of-concept mode, still the default when no `--inject-container` is given: reshapes the donor model's vertices into a cube (`--shape corner|clamp`). Kept for plumbing bisection — it proves the WAD/ASET/sges path works independently of any new geometry. `--no-cubeize` is the identity passthrough.

It also reads without writing a patch: `--list` (list model-bearing blocks matching `--target-name`), `--dump-container` (write the donor model's raw UCFX bytes — the structural donor a mesh converter needs), and `--dump-block` (write the whole raw decompressed block out).

## Where it fits

`smuggler` lives in the mod-authoring toolchain and is the *builder* of a single asset override. Everything it knows about the format comes from [mercs2_formats](mercs2_formats): the FFCS archive + INDX block index, the sges block codec, the UCFX container entry table (`[u32 count][16-byte entries][containers]`), and the ASET asset table. `smuggler` is only the composition on top of those parsers — `mercs2_formats::patch_wad` (`build_patch_wad_multi`, `PatchBlock`, `AsetEntry`) is where the WAD-emission and CSUM/cert plumbing actually live.

In a real shipment it is one stage of a pipeline: build each asset as its own part WAD with `smuggler`, merge the parts with [wad_builder](wad_builder) (`merge-blocks`), validate the combined WAD with [wad_simulator](wad_simulator), then verify by sha256 before deploying. [mercs2_quartermaster](mercs2_quartermaster) orchestrates that flow at a higher level; [densify](densify) and [mercs2_poc](mercs2_poc) are sibling authoring tools. Structural donors for the model path typically come out of [dlc_port](dlc_port) / mesh conversion.

## Usage

```
smuggler --source-wad <vz.wad> [--output <patch.wad>] [modes...]
```

List candidate donors, dump one out, then override it:

```bash
# what can I target?
smuggler --source-wad vz.wad --target-name deliverycrate,crateaid --list

# pull the donor model container out (structural donor for the mesh converter)
smuggler --source-wad vz.wad --block-index 3565 --dump-container donor.ucfx

# override that model with a converted container -> a part WAD
smuggler --source-wad vz.wad --block-index 3565 \
  --inject-container custom.ucfx --output output/parts/tank.wad
```

A full vehicle swap — an exact LOD rung, a bytecode-redirect script block, and a skin texture, in one patch WAD:

```bash
smuggler --source-wad vz.wad --exact-block --block-index 3565 \
  --inject-container ct.ucfx \
  --inject-block "scripts_vz:scripts_vz_ztz.bin" \
  --inject-extra "0x21A2AFD1:27:skin.bin" \
  --output output/parts/ztz98.wad
```

A from-scratch asset that overrides nothing existing:

```bash
smuggler --source-wad vz.wad --extra-only \
  --inject-extra "0xDEADBEEF:19:model.bin" --output output/parts/new_model.wad
```

Defaults worth knowing: `--target-name` is `deliverycrate,crateaid`, `--shape` is `corner`. `--output` is required unless you are dumping.

Two more flags matter for LOD-complete vehicle work:

- `--carry-block "<path_substr>"` (repeatable) copies a source-WAD block into the patch *unchanged* and sets its source index so downstream remapping can find it. Use it when a block the patch already carries has ASET rows whose `_P001`/`_P002`/`_P003` LOD rungs name **other** base blocks: without those blocks present the rungs get sentinelled — the asset still loads but silently degrades to its coarse tier, losing base-game detail.
- `--strip-aset "0xHASH,..."` removes specific asset hashes from an `--inject-block`'s carried ASET so they resolve from base instead of the patch. Required when overriding a resident block (e.g. 3185) purely for its scripts — see the resident-block trap below.

## Key concepts / gotchas

**It edits the block the engine actually instantiates, not the one you named.** By default both `--dump-container` and `--inject-container` resolve the model's **ASET-primary block** rather than `--block-index` verbatim, so the HIER/structure the engine instantiates is the one you edit. `--exact-block` honours `--block-index` literally.

**A vehicle's geometry is spread across an LOD chain** (`_P000_Q3` resident → `_P001_` → `_P002_`), and pointing at a finer rung just bounces you back to the resident under the default rule. `--exact-block` is the only way to reach those rungs — where a tank's animated tracks and full-res materials live. See `docs/modernization/vehicle_model_spec.md` §1.

**Some rungs are sub-entry models with no model ASET row at all** (the ztz98's `_P003_Q0` rung and its separate `resident2-..._tracks_*` chain; the Mi-26). `--dump-container` cannot reach them — that is what `--dump-block` + `--inject-block` are for. Leaving them alone leaves the *donor's* geometry streaming in at close range.

**Inputs are validated as real UCFX containers.** Every `--inject-container` / `--inject-extra` input must carry the `UCFX` magic and be ≥20 bytes; the tool refuses otherwise.

**Cube-ize is strict.** It fails if it changed the container length, or if the donor model has no vertex meshes.

**Overriding is per model hash.** Duplicate targets that resolve to the same model hash are emitted once.

**`--inject-block` refuses a block with no ASET entries** — the overlay would be unreachable.

**Resident-block scripts double-register world singletons.** Overriding a resident block (e.g. 3185) purely for its scripts re-registers the streaming-critical world-container singletons — `worldentity` (0x50075B3B), `guidmap` (0x385EA82C), `foliage` (0x27E02A15) — which double-registers them and wedges the open-world stream. Strip those three with `--strip-aset` so they resolve from base. (See `render_view_handle_crash_analysis.md`.)

**The patch WAD's block *set* is the contract, not its block count.** A vehicle swap is never just the model — the spawn-redirect script block and the model are two independent halves of one feature. Diff the block *paths* after a rebuild, not the count.

**CSUM / cert plumbing is carried, not invented.** The patch WAD carries the source WAD's `CSUM` chunk value/meta and a canned `FFCS_CERT_BLOB`; that logic lives in `mercs2_formats::patch_wad`.

## See also

- [mercs2_formats](mercs2_formats) — the FFCS / INDX / sges / UCFX / ASET / patch_wad parsers this crate composes
- [wad_builder](wad_builder) — merge part WADs (`merge-blocks`) into one patch
- [wad_simulator](wad_simulator) — validate the combined WAD before deploy
- [mercs2_quartermaster](mercs2_quartermaster) — orchestrates the build → merge → validate flow
- [Shipment-Authoring](Shipment-Authoring) · [Quartermaster-Workflow](Quartermaster-Workflow) · [Getting-Started](Getting-Started)
