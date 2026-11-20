# mercs2_smuggler

Builds a `vz-patch.wad` overlay that overrides or adds Mercenaries 2 model / texture / script assets **by hash**, so custom content loads without touching `vz.wad` itself.

**Kind:** binary (one CLI, `smuggler`). **Depends on:** [mercs2_formats](mercs2_formats) (all the format work) and `clap` (derive CLI).

## What it is / why it exists

`smuggler` is the composition layer that turns parsed WAD internals into a shippable patch. It opens a source `vz.wad` (an FFCS archive), pulls out the block(s) you target, rebuilds their contents, sges-compresses the result, and emits a small patch WAD containing only the overridden/added blocks plus their ASET rows. The game loads that patch after the base WAD, and the by-hash override is **last-opened-wins**; nothing is written into `vz.wad`.

Overriding by hash means you never need an asset's *name*, only its hash: replacing a model is a matter of matching its hash, not reconstructing a filename.

It builds these, composable in a single run:

- **Model override.** `--inject-container <file.ucfx>` swaps the model container in each targeted donor block for a pre-built UCFX container (e.g. the output of `tools/gltf_to_ucfx_model.py`).
- **New asset.** `--inject-extra "0xHASH:TYPEID:file"` (repeatable) mints a single-asset override block (path `blocks\VZ\inject_<hash>.block`) from a raw UCFX container, with one primary ASET row. Accepted `TYPEID`s are the ones it maps to a UCFX type hash: `19` = model (`0x5B724250`), `27` = texture (`0xF011157A`), `35` = script (`0x42498680`). Pair with `--extra-only` to build *only* these and touch no donor block.
- **Raw block override.** `--inject-block "<path_substr>:<file>[:0xHASH:TYPEID …]"` (repeatable) looks a block up by path substring, carries its existing ASET rows and path forward, sges-compresses your raw decompressed block file, and overlays it. Trailing `HASH:TYPEID` pairs add primary ASET rows for **new** assets that live in the overlaid block (e.g. an appended resident script). Used for content-additive overrides (augmented `layers_static` placements, edited resident-script blocks).
- **Carried block.** `--carry-block "<path_substr>"` (repeatable) copies a source-WAD block into the patch unchanged, with its own ASET rows (see the LOD-rung note below).
- **Cube-ize.** The default when no `--inject-container` is given: reshapes the donor model's vertices into a cube (`--shape corner|clamp`). It proves the WAD/ASET/sges path works independently of any new geometry. `--no-cubeize` is the identity passthrough.

It also reads without writing a patch: `--list` (print every block whose path matches `--target-name`), `--dump-container <file>` (write the donor model's raw UCFX bytes, the structural donor a mesh converter needs), and `--dump-block <file>` (write the whole raw decompressed block).

## Where it fits

`smuggler` lives in the mod-authoring toolchain and is the builder of asset overrides. Everything it knows about the format comes from [mercs2_formats](mercs2_formats): the FFCS archive + INDX block index, the sges block codec, the UCFX container entry table (`[u32 count][16-byte entries][containers]`), and the ASET asset table. `mercs2_formats::patch_wad` (`build_patch_wad_multi`, `PatchBlock`, `AsetEntry`) is where WAD emission and the CSUM/cert plumbing live.

In a shipment it is one stage: build each asset as its own part WAD with `smuggler`, merge the parts with [wad_builder](wad_builder) (`merge-blocks`), validate the combined WAD with [wad_simulator](wad_simulator), then verify it by sha256 before deploying. [mercs2_quartermaster](mercs2_quartermaster) runs that flow at a higher level; [densify](densify) and [mercs2_poc](mercs2_poc) are sibling authoring tools.

## Usage

```
smuggler --source-wad <vz.wad> [-o|--output <patch.wad>] [modes...]
```

`--source-wad` is always required. `--output` is required for every build and not needed by `--list`, `--dump-container` or `--dump-block`. On error it prints `smuggler error: <message>` and exits non-zero.

List candidate donors, dump one out, then override it:

```bash
# which blocks match?
smuggler --source-wad vz.wad --target-name deliverycrate,crateaid --list

# pull the donor model container out (structural donor for the mesh converter)
smuggler --source-wad vz.wad --block-index 3565 --dump-container donor.ucfx

# override that model with a converted container -> a part WAD
smuggler --source-wad vz.wad --block-index 3565 \
  --inject-container custom.ucfx --output output/parts/tank.wad
```

A full vehicle swap (an exact LOD rung, a bytecode-redirect script block, and a skin texture) in one patch WAD:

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

| Option | Purpose |
|--------|---------|
| `--source-wad` | Source `vz.wad` to read the target block(s) from |
| `-o, --output` | Output patch WAD (parent directories are created) |
| `--block-index N` | Explicit target block index (repeatable); overrides `--target-name` |
| `--target-name a,b` | Comma-separated path substrings selecting targets when no `--block-index` is given. Default `deliverycrate,crateaid` |
| `--exact-block` | Use `--block-index` verbatim instead of redirecting to the model's ASET-primary block |
| `--list` | Print blocks whose path matches `--target-name`, then exit |
| `--dump-container FILE` | Write the first target's donor model container, then exit |
| `--dump-block FILE` | Write the first target's raw decompressed block, then exit |
| `--inject-container FILE` | Replace each targeted model with this UCFX container |
| `--no-cubeize` | Copy the donor model unchanged |
| `--shape corner\|clamp` | Cube shape for cube-ize. Default `corner` |
| `--inject-extra SPEC` | `0xHASH:TYPEID:path`, repeatable |
| `--extra-only` | Skip the donor-block overrides |
| `--inject-block SPEC` | `<path_substr>:<file>[:0xHASH:TYPEID …]`, repeatable |
| `--carry-block SUBSTR` | Copy a source block into the patch unchanged, repeatable |
| `--strip-aset 0xH,0xH` | Hashes to drop from every `--inject-block`'s carried ASET |
| `-v, --verbose` | Per-model cube-ize stats |

## Key concepts / gotchas

**It edits the block the engine instantiates, not the one you named.** By default both `--dump-container` and `--inject-container` resolve the model's **ASET-primary block** rather than `--block-index` verbatim, so the HIER/structure the engine instantiates is the one you edit. `--exact-block` honours `--block-index` literally.

**A vehicle's geometry is spread across an LOD chain** (`_P000_Q3` resident → `_P001_` → `_P002_`), and pointing at a finer rung bounces you back to the resident under the default rule. `--exact-block` is how you reach those rungs, where a tank's animated tracks and full-res materials live. See `docs/modernization/vehicle_model_spec.md` §1.

**Some rungs are sub-entry models with no model ASET row at all** (the ztz98's `_P003_Q0` rung and its separate `resident2-..._tracks_*` chain; the Mi-26). `--dump-container` cannot reach them; `--dump-block` + `--inject-block` can. Leaving them alone leaves the donor's geometry streaming in at close range.

**Carry the blocks an LOD rung names.** When a block the patch carries has ASET rows whose `_P001`/`_P002`/`_P003` rungs name other base blocks, those rungs cannot be remapped unless the named blocks are in the patch; they get sentinelled and the asset silently drops to its coarse tier. `--carry-block` brings them along.

**Resident-block scripts double-register world singletons.** Overriding a resident block (e.g. 3185) purely for its scripts re-registers the streaming-critical world-container singletons `worldentity` (`0x50075B3B`), `guidmap` (`0x385EA82C`) and `foliage` (`0x27E02A15`), which wedges the open-world stream. Strip those three with `--strip-aset` so they resolve from base.

**Duplicate primary rows are de-duplicated.** A resident base block can carry more than one primary ASET row for the same hash; `--inject-block` and `--carry-block` keep the first, so the patch has one primary row per hash. Sub-entry rows are kept as they are.

**Inputs are checked as real UCFX containers.** Every `--inject-container` / `--inject-extra` input must start with the `UCFX` magic and be at least 20 bytes.

**Cube-ize is strict.** It fails if it changed the container length, or if the donor model has no vertex meshes.

**Overriding is per model hash.** Targets that resolve to the same model hash are emitted once.

**`--inject-block` refuses a block with no ASET rows** (after `--strip-aset`), since the overlay would be unreachable.

**Mode precedence.** `--list` runs first, then `--dump-block`, then `--dump-container`; each exits. `--shape` is validated and `--inject-container` is read before the source WAD is opened, so a bad value fails every mode.

**The patch WAD's block set is the contract, not its block count.** A vehicle swap is never only the model: the spawn-redirect script block and the model are two halves of one feature. Diff the block paths after a rebuild.

**The CSUM row: value carried, meta computed.** The patch WAD carries the source WAD's `CSUM` chunk value and a canned `FFCS_CERT_BLOB`. Its CSUM `meta` is not copied from the source: `mercs2_formats::patch_wad::build_patch_wad_multi` sets it to `csum_meta_for(blocks)`, the largest entry count of any block in the patch. The engine sizes its block-entry install ring from the largest `meta` of every mounted WAD, and a block with more entries than that is never installed (`docs/format_reference.md`, CSUM row). [wad_simulator](wad_simulator) checks this before any other pass.

## See also

- [mercs2_formats](mercs2_formats): the FFCS / INDX / sges / UCFX / ASET / patch_wad parsers this crate composes
- [wad_builder](wad_builder): merge part WADs (`merge-blocks`) into one patch
- [wad_simulator](wad_simulator): validate the combined WAD before deploy
- [mercs2_quartermaster](mercs2_quartermaster): builds Shipments end to end
- [Shipment-Authoring](Shipment-Authoring) · [Quartermaster-Workflow](Quartermaster-Workflow) · [Getting-Started](Getting-Started)
