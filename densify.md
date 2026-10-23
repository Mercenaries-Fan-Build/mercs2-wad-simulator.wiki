# densify

Add vegetation density to Mercenaries 2 by authoring **novel** placements the retail engine renders: a mixed canopy + understory scatter around existing treed areas, ground-snapped and water/road/slope/building aware, emitted as an overlay WAD plus a coverage report. The base `vz.wad` is never touched.

**Kind:** binary crate (single `densify` CLI; `publish = false`, a workspace-local tool). **Depends on:** [mercs2_engine](mercs2_engine) (vz.wad discovery, block decompression) and [mercs2_formats](mercs2_formats) (placement read/author, veg classifier, hashing, patch-WAD build).

## What it is / why it exists

`densify` makes the jungle thicker without editing a retail byte. It reads where vegetation already exists in the world, then scatters *additional* plants around those treed areas: one veg model per plantable candidate, snapped to real ground height, kept off water, roads and building footprints, spaced apart, capped, and species-picked deterministically from a seeded hash of the position. The result is authored into a new layer inside a copy of the world block and written as an **overlay WAD** that mounts last (last-wins) over the shipped game. It does not deploy the overlay; it writes it and reports coverage so you can inspect it first.

The pipeline:

1. Resolve `vz.wad` and decompress the `layers_static` block: the block hosting the primary layer ASET row `0xB41FC710`.
2. Read existing veg positions (the treed anchors) and non-veg model footprints (the exclusion discs) from it.
3. Scatter one veg model per plantable candidate: within `--radius` of existing veg, on land, off-road, on gentle slope, clear of building discs, `--spacing` apart, ground-snapped, deterministic yaw and species, capped at `--cap`.
4. Author the placements into a new layer (`vz_densitypatch` = `0xCEDC9142`), gate with `ucfx-check`, build the overlay WAD (replace `0xB41FC710` with the densified block, add the new layer row), and verify it re-parses to 174 layer rows.

Species, jitter and yaw all come from an FNV-1a-64 hash of the seed and the millimetre-quantized `(x,z)`, with no wall-clock RNG, so the same flags always produce the same forest.

## Where it fits

This is a **For Mod Authors** world-content tool. Where [mercs2_quartermaster](mercs2_quartermaster) builds a whole Shipment and [wad_builder](wad_builder) edits one block or WAD, `densify` owns the read-scatter-author-verify loop for the `layers_static` block. Its overlay WAD is what [wad_simulator](wad_simulator) validates against the engine's load invariants.

- **Depends on** [mercs2_engine](mercs2_engine) for `wad::resolve_vz_wad` / `open` / `decompress_block_index` (vz.wad discovery + block decompression).
- **Depends on** [mercs2_formats](mercs2_formats) for `placement` (`load_placements` global Name↔Transform join, `entity_key_set`), `placement_build::append_placements` (`NewEntity` authoring), `veg::classify` (the vegetation classifier), `hash::pandemic_hash_m2`, `ucfx::walk_decompressed_block` (the gate), and `patch_wad::build_patch_wad_multi` (the overlay build, the same path `override_base_blocks` in [wad_builder](wad_builder) uses).

## Usage

Run from the `tools/wad_simulator` workspace root. `--heightmap` is required.

```
densify --heightmap <dir> [options]

  --radius <m>          plant within this radius of existing veg   (default 60)
  --spacing <m>         min spacing between added plants            (default 6)
  --cap <n>             max plants added                           (default 2000)
  --seed <n|0xHEX>      deterministic scatter seed          (default 0x5EED1234)
  --max-slope <r>       reject slope > this (rise/run)   (default 1.2 ~= 50 deg)
  --exclude-radius <m>  building/prop exclusion disc radius          (default 8)
  --region xmin,zmin,xmax,zmax   limit scatter to one area (world units)
  --wad <path>          override vz.wad discovery
  --heightmap <dir>     Wally heightmap-data dir (heights.bin/tiers.bin); required
  --out-dir <dir>       output dir                        (default output/foliage)
```

Without `--wad`, `vz.wad` is found through the `MERCS2_GAME_DIR` / `VZ_WAD` environment variables (each may hold the install root, its `data` folder, or the file), then the Windows registry install key.

Four more flags switch to a second mode (see [Line-fill mode](#line-fill-mode-runway-carpet)): `--line x1,z1,x2,z2`, `--half-width <m>`, `--model <0xHASH>`, `--y <ground>`.

### Scatter mode (the default)

```sh
# Densify the whole world around existing trees with defaults.
cargo run -p densify --release -- --heightmap path/to/heightmap-data

# Denser thicket in one area, tighter spacing, a distinct seed.
cargo run -p densify --release -- \
    --heightmap path/to/heightmap-data \
    --region -800,-1200,-200,-600 \
    --radius 80 --spacing 4 --cap 4000 --seed 0xC0FFEE

# Point it at an explicit vz.wad and write elsewhere.
cargo run -p densify --release -- \
    --wad "path/to/Mercenaries 2 World in Flames" \
    --heightmap path/to/heightmap-data \
    --out-dir output/foliage
```

Scatter mode writes `<out-dir>/vz-density-patch.wad` (the overlay) and `vz-density-layers_static.bin` (the densified block), and prints a **coverage report**: totals by tier, species and world quadrant; rejection tallies (unscanned / water / road / slope / building / spacing / over-cap); and the three densest 100 m cells with a representative `x y z` you can fly to.

### Line-fill mode (runway carpet)

Passing `--line x1,z1,x2,z2` switches to a dense, regular grid of **one** model over a strip between two points, `±--half-width` each side of the centerline, at `--spacing` in both axes, with no veg-anchor scan. Built for carpeting a runway or a defined corridor. The two endpoints must differ.

```sh
# Palm a 5 m-wide strip between two world points, 3 m grid, flat ground.
cargo run -p densify --release -- \
    --heightmap path/to/heightmap-data \
    --line -100,400,300,400 --half-width 5 --spacing 3 \
    --model 0x799C0CA2 --y -14.5
```

Line-fill writes `<out-dir>/vz-runway.wad`. `--model` defaults to `global_env_palmtree01` (`0x799C0CA2`); `--y` sets a flat ground height, otherwise each palm snaps to the heightmap (falling back to `-14.5` where unscanned).

### The scatter algorithm, briefly

The candidate lattice is finer than the target spacing (`step = max(spacing * 0.4, 1)`) and fully jittered, so raw candidate positions are near-random rather than grid-aligned. A greedy min-spacing accept in deterministic priority-hash order thins them into a blue-noise / Poisson-disk scatter. Species are weighted understory 60% / midstory-palm 30% / canopy 10%, equal within a tier.

## Key concepts / gotchas

These are engine and format traps the tool honours.

- **Veg is found by a global Name↔Transform join, not per sub-block.** In `layers_static` an entity's Name COMP and its Transform COMP can live in different sub-blocks. `load_placements` does the global join and `densify` classifies by name; the per-sub-block ModelName join (`load_model_placements`) misses nearly all veg.
- **The base block is identified by its ASET row, not a fixed index.** It resolves the block hosting the primary `0xB41FC710` row, so it stays correct if block ordering shifts.
- **The layer name hash is asserted at startup.** `pandemic_hash_m2("vz_densitypatch")` must equal `0xCEDC9142`; a mismatch panics rather than authoring an unresolvable layer.
- **Three gates stand between authoring and disk; failing any one aborts the emit.** Gate A: `ucfx-check` reports 0 UCFX issues on the densified block. Gate B: `entity_key_set` shows exactly +N unique keys with zero collisions against pre-existing keys. Gate C: the rebuilt overlay re-parses to **174 layer rows** and contains `0xCEDC9142`.
- **New entity keys live in a reserved band and skip reserved low bytes.** Keys start at `0x00F00000`; any key whose low byte is `0x00` or `0x01` is skipped, as are keys already present in the block.
- **Off-grid and unscanned terrain is unplantable, and off-grid counts as water.** Ground height is `None` for the `-32768` never-scanned sentinel or any point outside the 500×500 grid. Ground snap uses the stored height `value / 10`, and sea level is `-35`.
- **Slope is the max abs delta to the four cardinal neighbours over one cell.** Off-grid or unscanned neighbours are skipped.
- **Axes: x is west-positive, z is north-positive, y is up.** The coverage report's quadrant tallies and the heightmap indexing both follow this; keep it in mind when writing `--region` and `--line` coordinates.
- **The heightmap is Wally's terrain tensor with fixed grid constants.** `--heightmap` must point at a dir holding `heights.bin` (int16 LE) and `tiers.bin` (uint8, tier `5` = road). The loader assumes grid 500×500, `cell = 16`, origin cell `-250` (world ±4000), `sea_level = -35`, and errors if either file is the wrong size.
- **The overlay is written, not deployed.** To try it, mount the output WAD last (last-wins) as `data/vz-patch.wad`. Validate it first with [wad_simulator](wad_simulator).

## See also

- [mercs2_quartermaster](mercs2_quartermaster): builds full Shipments
- [wad_builder](wad_builder): block/WAD editing; its `override_base_blocks` uses the same overlay-build path
- [wad_simulator](wad_simulator): validate the overlay against the engine's load invariants before mounting
- [mercs2_formats](mercs2_formats): placement read/author, veg classifier, hashing, patch-WAD build
- [mercs2_engine](mercs2_engine): vz.wad discovery + block decompression
- [mercs2_poc](mercs2_poc), [mercs2_smuggler](mercs2_smuggler): sibling mod-author tools
- [Shipment-Authoring](Shipment-Authoring), [Quartermaster-Workflow](Quartermaster-Workflow)
