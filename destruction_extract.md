# destruction_extract

Stage-2 extractor that reads one decompressed WAD block and writes a `destruction.json` describing each model's HIER/SWIT destruction states.

**Kind:** binary (single CLI). **Depends on:** [mercs2_formats](mercs2_formats) (the `ucfx` block walker + the `orchestrator` module) and `serde_json`.

## What it is / why it exists

A destructible model in Mercenaries 2 is not one mesh — it is a small state machine: a `HIER` node tree, a `SWIT` switch list that groups nodes into breakable pieces, and `SEGM`/`INDX` tables mapping sub-objects to segments to nodes, plus PHY2 collision hulls. `destruction_extract` is the pipeline step that pulls that structure out of a decompressed block and serializes it so the rest of the toolchain (and the web workbench) can reason about "which pieces exist and what state is each in".

It is a CLI wrapper: it walks the block, and for every container that looks like a model it emits one record. The format knowledge, the node classification and the hull grounding all live in `mercs2_formats::orchestrator`. This crate contributes the CLI surface and the on-disk JSON schema (`mercs2_destruction/1`).

A "model container" is any container carrying an `INDX` (sub-object → segment map) and/or a `SWIT` (destruction switch list). Geometry blocks carry `INDX` but no `SWIT`; the *orchestrator* container carries both. The extractor emits either, so a downstream join can wire mesh → node → state back together.

## Where it fits

Section: **Porting & Extraction**. It sits alongside [havok_extract](havok_extract) and [dlc_port](dlc_port) as a stage-2 asset-pipeline extractor.

- **Depends on** [mercs2_formats](mercs2_formats): `ucfx::walk_decompressed_block` splits the block into containers; `orchestrator::{parse_indx, classify, grounded_hulls}` do the parsing and state inference.
- **Driven by** the notes repo's asset pipeline — `scripts/stage2_parallel.sh` runs it per block as `DESTRUCTION_BIN` (default `tools/wad_simulator/target/release/destruction_extract`; set `STAGE2_SKIP_DESTRUCTION=1` to skip it); `make build-destruction-extract` builds it.
- **Feeds** `tools/destruction_join.py`, which maps a stripped geometry block's submeshes onto its orchestrator's `destruction.json` by model hash + HIER node, so the workbench can display one destruction state at a time.
- **Conceptually related to** the engine-side [mercs2_destruction](mercs2_destruction) crate, the runtime home of the same state-machine vocabulary.

## Usage

```
destruction_extract <blob> --out-dir <dir>
```

Both arguments are required. Arguments are parsed by hand: the first non-flag argument is the blob, unrecognised arguments are ignored, and missing either required argument prints the usage line and exits `2`. A read error, a failure creating `--out-dir`, or a failure writing the manifest exits `1`; success exits `0` and prints the model count.

As the pipeline invokes it:

```sh
cargo build --release -p destruction_extract     # or: make build-destruction-extract
./target/release/destruction_extract path/to/block_1234.bin --out-dir output/review/1234
# -> output/review/1234/destruction.json
# stdout: "destruction_extract: N destructible model(s) from path/to/block_1234.bin"
```

The output manifest is always written, even for a block with no switching models:

```json
{
  "schema": "mercs2_destruction/1",
  "extractor": "mercs2_formats::orchestrator",
  "orchestrated": false,
  "orchestrated_models": [ ... ]
}
```

Each element of `orchestrated_models`:

- `model_hash` — the block-table entry's name hash for that container (`0x%08X`).
- `nodes` — one entry per HIER node: `hier_node`, `parent`, `hash`, `destruction_state` (`intact` / `break_piece` / `static`), `switch_group`. **Only populated for the `SWIT`-bearing orchestrator container**; `INDX`-only geometry containers get an empty `nodes` list.
- `indx` — the container's `INDX` table (the orchestrator's own if present, else a standalone parse).
- `hulls` — grounded PHY2 convex hulls `{node, vertices}`, placed in model space via the owning HIER node's world transform (hull → node from `SEGM`). For the viewer overlay only.
- `switch_group_count`, `hull_count`, `warnings`.

`orchestrated` at the top level is `true` only if some container yielded classified nodes. The printed count is the number of `orchestrated_models` entries, which includes `INDX`-only models.

## Key concepts / gotchas

- **The `intact` / `break_piece` / `static` labels come from a heuristic.** The binary calls `orchestrator::classify`, which infers states purely from `SWIT` sibling structure (the break root is the switch-group root with the most descendants also in `SWIT`). It has no notion of health, states or messages, and its "static = always rendered" category is misleading — a node the machine never names is still hidden as a *child* of a governed parent. `mercs2_formats::orchestrator` also carries the recovered engine state machine (`parse_state_machine` + `machine_node_enable`, mirroring `FUN_004cf340`; `PristineState` `0xACB51200` / `DestroyedState` `0x7687DF41`), which this binary does not call. **Treat `destruction_state` in the JSON as a label, not ground truth**; use `parse_state_machine` from [mercs2_formats](mercs2_formats) for engine-accurate states.
- **`INDX` is not a mesh → node map.** It is keyed by *sub-object ordinal* and yields a `seg_id` into `SEGM`, whose `bone` field is the actual node. Do not read `INDX` entries as node indices (see `docs/modernization/vehicle_model_spec.md` §2 in the notes repo).
- **PHY2 hulls are for display only.** They are emitted so the viewer can draw collision volumes; they are *not* used to assign per-node states, because hull → piece bbox containment is ambiguous.
- **The manifest is unconditional.** A block with no switching models still writes `destruction.json` with `orchestrated: false`, and it may still list `INDX`-only models. Absence of the file means the tool did not run; it does not mean "no models".
- **Block-walk issues are discarded.** The issues list `walk_decompressed_block` returns is not reported; a malformed container that the walker skips simply does not appear.

## See also

- [mercs2_formats](mercs2_formats) — the `ucfx` walker and the `orchestrator` module that hold all the parsing and the recovered state machine.
- [mercs2_destruction](mercs2_destruction) — the engine-side runtime crate for the same destruction state vocabulary.
- [havok_extract](havok_extract), [dlc_port](dlc_port) — sibling stage-2 extractors in Porting & Extraction.
- [Architecture](Architecture) — where the asset pipeline stages fit together.
