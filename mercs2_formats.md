# mercs2_formats

The asset-format layer of the whole workspace: readers, writers and authoring tools for the Mercenaries 2 WAD/`sges`/UCFX container stack and everything inside it — meshes, textures, terrain, world placements, Havok collision and animation, `.profile` saves and Scaleform movies.

**Crate kind:** library **plus** a fleet of CLI tools (19 binaries in `src/bin/`, 5 examples). **Maturity:** mature — real, shipping implementation used by nearly every other crate in the repo, with fixture-backed tests and a wavelet animation decoder gated against live x32dbg captures. **Key dependencies:** `flate2` (deflate) and `gltf` (built with `default-features = false`, `features = ["utils", "names"]`) for the skinned-character import path; `serde_json` in dev only.

## What it is / why it exists

`mercs2_formats` is the crate every other crate in the workspace parses bytes with. It contains **no rendering, no simulation and no I/O policy — just format code**, reverse-engineered from the retail PC build and its console siblings.

The archive path is always the same three steps: read the FFCS tables, inflate the block an asset lives in, then walk the UCFX containers inside it. Everything above that (`extract_texture`, `parse_texture_container`, the anim/skeleton/placement decoders) is a decoder layered on those three primitives, and everything on the write side (`model_inject`, `placement_build`, `patch_wad`, `save_write`) is the inverse.

Provenance is recorded in the source per-module and is worth trusting:

- **Faithful ports of the project's earlier Python tools** — placements, terrain + UCFX mesh codec, the Xbox 360 DLC I/O, the FFCS patch-WAD assembler, the Pandemic hash, and the ASET type-id map — kept faithful rather than "improved".
- **The decompiled exe.** `tag_registry` is seeded from a scan of `cmp eax, <imm32>` tag comparisons in the plaintext image (base `0x00400000`): 232 distinct FourCCs, each with the dispatch address it was found at. `orchestrator` mirrors the destruction state machine `FUN_004cf340`; `fxdict` mirrors the container/effect loaders; the wavelet animation decode is a direct port of a `FUN_009f5b90 → …` chain plus `StRecomposeW`.
- **Live x32dbg captures.** The wavelet decoder is gated by integration tests that replay a captured frame and must reproduce the engine's own coefficients.
- **Havok 5.5.0-r1** little-endian packfiles as shipped in `PHY2` (collision) and the animation blocks.

## Where it fits

Section: **Formats & Codecs**, alongside [mercs2_mesh](mercs2_mesh), [mercs2_luac](mercs2_luac) and [ucfx_byteswap](ucfx_byteswap).

It sits at the bottom of the dependency graph. It depends on almost nothing external (`flate2`, `gltf`), and in turn nearly everything depends on it:

- **Mod-author tooling** — [wad_simulator](wad_simulator), [wad_builder](wad_builder), [mercs2_quartermaster](mercs2_quartermaster), [mercs2_smuggler](mercs2_smuggler), [densify](densify) — all reach through this crate to read and write WAD contents.
- **Porting & extraction** — [dlc_port](dlc_port) builds on `dlc_input`/`dlc_stfs`; [havok_extract](havok_extract) and [destruction_extract](destruction_extract) share the `havok` and `orchestrator` readers.
- **Diagnostics** — [loadprobe](loadprobe), [mercs2_probe](mercs2_probe), [mercs2_reassemble](mercs2_reassemble) parse containers with it.
- Related but distinct: [ucfx_byteswap](ucfx_byteswap) is a BE→LE **rewriter** for PS3 packfiles, not a reader — see the gotcha below.

## Usage

### As a library

Open `vz.wad`, resolve an asset by name hash, and pull a texture ready for a `wgpu` BC upload. The `extract_*` helpers fold the three archive steps into one call:

```rust
use std::fs::File;
use mercs2_formats::{ffcs, hash, texture};

let mut f = File::open("vz.wad")?;
let size = f.metadata()?.len();
let archive = ffcs::load_ffcs_archive(&mut f, size)?;   // INDX + ASET + PTHS + endian

let name = hash::pandemic_hash_m2("pmc_hum_mattias_v2_dm");
let tex  = texture::extract_texture(&mut f, &archive, name)?;   // raw DXT/BC, wgpu-ready
println!("{}x{} {:?}, {} mips, {} bytes",
         tex.width, tex.height, tex.format, tex.mip_count, tex.all_mips.len());
# Ok::<(), Box<dyn std::error::Error>>(())
```

For anything the `extract_*` helpers don't cover, do the three steps by hand for any block:

```rust
use mercs2_formats::{sges, types, ucfx};

let entry = archive.aset.iter()
    .find(|a| a.asset_hash == name && a.type_id == types::TYPE_ID_TEXTURE)
    .expect("not in ASET");
let block = sges::decompress_block(&mut f, &archive.indx, entry.block_index())?;
let (parsed, issues) = ucfx::walk_decompressed_block(&block, "vz.wad");
let container = ucfx::get_container_by_type_hash(
    &parsed, types::TYPE_HASH_TEXTURE, Some(name),
).expect("no texture container");
assert!(issues.is_empty());
let _ = texture::parse_texture_container(&container)?;
```

Key entry points to know:

| Where | What |
| --- | --- |
| `ffcs::load_ffcs_archive` | Parse the 256-byte FFCS header + `INDX`/`ASET`/`PTHS` tables; detects endianness. |
| `sges::decompress_block` | Inflate a block — handles all three block forms (see gotcha). |
| `ucfx::walk_decompressed_block` / `get_container_by_type_hash` | Walk the descriptor tree; fetch a container by `type_hash`. |
| `hash::pandemic_hash_m2` / `pandemic_hash` | Pandemic FNV-1a name hashing (Mercs 2 / Mercs 1). |
| `texture`, `skeleton`, `anim`, `placement`, `world_index`, `save`, `havok`, `gfx`, … | Per-asset decoders. |
| `model_inject`, `model_cubeize`, `placement_build`, `patch_wad`, `save_write` | The write / authoring side. |

### As tools

The binaries are auto-discovered from `src/bin/` (probes, injectors, forges — e.g. `phy2_probe`, `gfx_golden`, `inject_static`, `model_forge`, `place_forge`, `shaderforge`, `worldentity_probe`, plus a `jc2_*` Just Cause 2 investigation set):

```sh
# dump the collision hulls in a model container's PHY2 chunk
cargo run -p mercs2_formats --bin phy2_probe -- <model_block.bin>

# inventory the extracted retail Scaleform movies into a golden reference set
cargo run -p mercs2_formats --bin gfx_golden

# conform a novel rigid mesh into a real vehicle/static donor container
cargo run -p mercs2_formats --bin inject_static -- --help
```

## Key concepts / gotchas

These are engine traps the crate documents and enforces — keep them in mind:

- **No coordinate conversion is applied.** `anim` returns Havok values verbatim: right-handed, +Y up, metres, quaternions `(x,y,z,w)`. Mercenaries 2 game space is **left-handed, +Y up**. The RH→LH conversion is the integrator's job, not this crate's.
- **One Havok packfile walker.** `anim` reuses `havok::parse_packfile_raw` for the section-header / classname / fixup pass and only adds the animation classes on top. Do **not** re-implement the walker. (`ucfx_byteswap::havok` is a different thing — a BE→LE *rewriter* for PS3 packfiles.)
- **Authoring a container from scratch is the hard path.** The engine rejects a hand-built model container's decl/material/shader bindings (checked at `0x004CC064`). That is why `model_inject` / `model_cubeize` conform novel geometry into a *real donor* container the engine already accepts, touching only geometry, material hashes and the `CSUM` — every byte not rewritten stays valid. `model_build` (from-scratch) exists but is the path the engine fights.
- **`decompress_block` handles all three block forms** — `sges` (deflate segments), a raw `UCFX` block, and a raw block — dispatching on the leading magic and truncating to the INDX decompressed page count.
- **Endianness is per-bake.** The PC bake is little-endian; console bakes are big-endian. `ffcs` detects it; the Xbox 360 DLC readers `dlc_input` / `dlc_stfs` are explicitly the big-endian path.
- **`dlc_stfs` shells out** to `UnRAR.exe` for RAR extraction, mirroring the subprocess pattern used elsewhere in the workspace.
- **`atmosphere` is not a WAD chunk.** The world's Lua assembles the sky/HDR look through the named `Graphics.Atmosphere.*` key/value API bracketed by `Begin()`/`End()`. The module models that runtime namespace, not a file layout.
- **`CSUM` is CRC-32, init 0, no final XOR** (`crc32`). Get this wrong on the write side and the engine rejects the container.
- Known non-blocking gaps are tracked in `DEFERRED.md` (e.g. `save_write` still needs a real `.profile` as a template to supply a handful of unexplained constant bytes). The save format itself is written up in `SAVE_FORMAT.md`.

## See also

- [mercs2_mesh](mercs2_mesh), [mercs2_luac](mercs2_luac), [ucfx_byteswap](ucfx_byteswap) — the rest of Formats & Codecs
- [wad_simulator](wad_simulator), [wad_builder](wad_builder) — the WAD read/write tools built on this crate
- [havok_extract](havok_extract), [destruction_extract](destruction_extract), [dlc_port](dlc_port) — extraction paths sharing `havok`, `orchestrator`, `dlc_*`
- [mercs2_probe](mercs2_probe), [mercs2_reassemble](mercs2_reassemble) — diagnostics that parse containers with it
- [Architecture](Architecture), [Xbox-to-PC-Porting](Xbox-to-PC-Porting), [Shipment-Authoring](Shipment-Authoring)
