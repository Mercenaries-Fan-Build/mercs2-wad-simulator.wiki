# havok_extract

Stage-2 Havok collision extractor: an exact little-endian packfile decode that finds every Havok packfile embedded in a blob and writes real `.bin` slices, convex-hull OBJs, and a structured manifest.

**Kind:** binary (no library target). **Key dependencies:** [mercs2_formats](mercs2_formats) (all the packfile parsing lives in its `havok` module) and `serde_json` (manifest emission).

## What it is / why it exists

`havok_extract` pulls PC-retail `PHY2` collision data out of the game's blocks — Havok 5.5.0-r1 32-bit little-endian packfiles as they ship inside decompressed WAD blocks and model containers. It is a thin CLI wrapper: it takes an arbitrary blob, asks [mercs2_formats](mercs2_formats)'s `havok::find_packfiles` to locate and decode every embedded packfile, and then handles the file emission (slices, OBJs, JSON) around that decoded result.

It replaces `tools/havok_extractor.py`, a heuristic guesser that sliced Havok regions at a fixed 256 KiB cap and reconstructed convex hulls by scanning for the `longest_vec3_run` of bytes — producing denormal-garbage vertices and truncated or over-long regions. This binary walks the packfile structure: section headers → virtual fixups (object → class name) → local fixups (pointer relocation) → class instances, and pulls `hkpConvexVerticesShape` vertices (FourVectors SoA) and plane equations out of the resolved `hkArray`s. Packfile bounds come from the section headers, and hull vertices are decoded rather than byte-scanned.

## Where it fits

This is a **Porting & Extraction** tool. It sits between the raw block data and the webapp / downstream tooling that ingests collision geometry.

- **Depends on** [mercs2_formats](mercs2_formats) — `mercs2_formats::havok` (`find_packfiles`, `ConvexHull`, `Shape`). All parsing is there; this crate only formats output. If the decode is wrong, fix it in `mercs2_formats`, not here.
- **Consumed by** the notes repo's `scripts/stage2_parallel.sh`, which invokes it as `HAVOK_BIN` (default `tools/wad_simulator/target/release/havok_extract`) and falls back to the legacy Python extractor when that binary is not built.
- **Manifest consumers**: the `manifest.json` (schema `mercs2_havok/2`) is shaped for the webapp to ingest for viewing collision shapes.

Sibling extraction tools in the same section: [dlc_port](dlc_port), [destruction_extract](destruction_extract), [securom_unwrap](securom_unwrap).

## Usage

```
cargo run --release -p havok_extract -- <blob> --out-dir <dir> [--emit-convex-obj]
```

As the stage-2 pipeline runs it:

```
./target/release/havok_extract block_1234.bin --out-dir out/havok_1234 --emit-convex-obj
```

This prints e.g. `havok_extract: 1 packfile(s), 6 convex hull(s) from block_1234.bin` and fills `out/havok_1234/` with the outputs below.

### CLI

The arguments are parsed by hand (no clap): `--help` is not a flag — any run without both a blob and `--out-dir` prints the usage line and exits 2.

| arg | meaning |
| --- | --- |
| `<blob>` (positional, required) | file to scan for Havok packfiles (the first non-flag argument) |
| `--out-dir <dir>` (required) | output directory, created if absent |
| `--emit-convex-obj` | also write `convex_hull_NNNN.obj` per convex hull |
| `--max-len <n>` | **accepted and ignored** — kept for CLI parity with the Python tool; the real packfile size from the section headers is always used |

Unrecognised arguments are ignored. Exit codes: `0` ok, `1` I/O error (reading the blob, creating `--out-dir`, writing `manifest.json`), `2` bad usage.

### Outputs (per packfile, in `--out-dir`)

- **`havok_NNNN_Havok.bin`** — the packfile's true byte range, sliced at its real size from the section headers (not a fixed byte cap).
- **`convex_hull_NNNN.obj`** — one OBJ per `hkpConvexVerticesShape`, only when `--emit-convex-obj` is passed. Vertices are the exact decoded hull vertices; faces are reconstructed from the plane equations (verts on each plane, ordered around the plane normal, fan-triangulated) and are advisory for viewing — **the vertices are the authoritative decode, the faces are not.**
- **`manifest.json`** — schema `mercs2_havok/2`, `extractor: "mercs2_formats::havok"`, one `havok_slices[]` entry per packfile carrying its `file`, `offset`, `size_written`, Havok `version`, `has_convex_hull` / `convex_hull_filename`, per-class instance census (`class_counts`), and a `shapes[]` array. Each shape has a `kind`:

| `kind` | Havok class | extra fields |
| --- | --- | --- |
| `convex` | `hkpConvexVerticesShape` | `index`, `obj` (filename or `null`), `vertices`, `planes` |
| `box` | `hkpBoxShape` | `half_extents` |
| `capsule` | `hkpCapsuleShape` | `radius`, `half_len` (half the endpoint distance) |
| `sphere` | `hkpSphereShape` | `radius` |
| `mopp` | `hkpMoppBvTreeShape` / `hkpMoppCode` | — |
| `mesh` | `WpMeshShape16` (Pandemic's 16-bit-indexed static mesh) | `tris` (triangle count), `verts`, `xz_span` (model-local XZ extent of the mesh AABB) |
| `other` | any other recognised `*Shape*` class | `class` |

## Key concepts / gotchas

- **The packfile magic is searched for, not assumed at offset 0.** There is a u32 prefix before the magic, so the decoder scans the whole blob. Overlapping magics found inside an already-parsed packfile are skipped, so nested-looking matches don't produce phantom duplicates.
- **Real size, always.** The `.bin` slice length comes from the packfile's section headers, so `--max-len` is deliberately inert. Don't rely on it to bound output.
- **The manifest names the first hull even without `--emit-convex-obj`.** `has_convex_hull` / `convex_hull_filename` are populated for any packfile that has a convex hull. When OBJs weren't requested, the per-shape `obj` field is `null` and no OBJ file is written — so `convex_hull_filename` can name a file that does not exist on disk.
- **Slice and OBJ write errors are not checked.** Only the blob read, the `--out-dir` creation and the `manifest.json` write return exit 1.
- **A `mesh` with `tris: 0` did not resolve.** `WpMeshShape16` keeps its quantized vertex pool in the PHY2 engine wrapper *beyond* the packfile, found by a bounded scan; an empty index list means that decode did not resolve, so treat the shape as an undecoded static mesh.
- **Hull faces are inset from their planes by the convex radius.** Havok stores hull vertices pushed inward from the shape's planes by the (uniform) convex radius. So a face's vertices do **not** sit at `n·v + w ≈ 0`; they sit at that plane's *maximum* `n·v + w`. Face selection picks the verts within an epsilon of that per-plane maximum, which is radius-agnostic. This is why the OBJ faces are only advisory — if you re-triangulate, replicate this max-selection rather than a zero-crossing test.

## See also

- [mercs2_formats](mercs2_formats) — the `havok` module that does all the packfile decoding; the home of any parsing fix.
- [destruction_extract](destruction_extract), [dlc_port](dlc_port), [securom_unwrap](securom_unwrap) — sibling Porting & Extraction tools.
- [mercs2_mesh](mercs2_mesh) — geometry decoding on the visual-mesh side.
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting), [Getting-Started](Getting-Started).
