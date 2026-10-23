# mercs2_formats

The asset-format layer of the whole workspace: readers, writers and authoring tools for the Mercenaries 2 WAD/`sges`/UCFX container stack and everything inside it — models, textures, terrain, world placements and templates, Havok collision and animation, scripts and string tables, shaders, saves, movies — plus the console DLC readers and the host-testable logic of the `m2-sdk.dll` mod runtime.

**Kind:** library **plus** CLI tools (19 binaries in `src/bin/`, 5 examples). **Key dependencies:** `flate2` (deflate); `aes` + `cmac` (the PS3 DLC decrypt chain — CTR/CBC/ECB modes are implemented locally in `ps3_crypto`); `gltf` with `default-features = false` and features `utils`, `names`, `extras` (rigid and skinned glTF import); [loadprobe](loadprobe) (its phase ladder, for `load_ladder`). Dev-only: `serde_json`, `sha2`.

## What it is / why it exists

`mercs2_formats` is the crate every other crate in the workspace parses bytes with. It contains **no rendering, no simulation and no I/O policy — just format code**, reverse-engineered from the retail PC build and its console siblings.

The archive path is always the same three steps: read the FFCS tables, inflate the block an asset lives in, then walk the UCFX containers inside it. Everything above that is a decoder layered on those three primitives, and the write side (`model`, `model_inject`, `placement_build`, `worldentity`, `scripts_block`, `stringdb`, `patch_wad`, `save_write`, …) is the inverse. Most typed codecs are **byte-exact**: decode then encode reproduces the shipped bytes, and game-gated tests check that over every retail container of the type.

Provenance is recorded in the source per module:

- **Ports of the project's earlier Python tools** — placements, terrain + UCFX mesh codec, the Xbox 360 DLC I/O, the FFCS patch-WAD assembler, the Pandemic hash, the ASET type-id map, the BE→LE converter, the PS3 decrypt scripts, `lzx`/`pws`/`watermap`/`lua_scan` — kept faithful rather than "improved".
- **The decompiled exe.** Loader functions are cited by address in the module docs (e.g. `orchestrator` mirrors the destruction state machine `FUN_004cf340`; `worldentity`'s loader is the CHDR dispatcher `FUN_00654940`; `shader3` is cross-checked against `FUN_0085b3f0`). `tag_registry` is seeded from a scan of `cmp eax, <imm32>` tag comparisons in the plaintext image (base `0x00400000`): 232 distinct FourCCs, each with the dispatch address it was found at.
- **Live x32dbg captures.** The wavelet animation decoder is gated by `tests/wavelet_*.rs`, which replay a captured frame and must reproduce the engine's own coefficients.
- **Havok 5.5.0-r1** little-endian packfiles as shipped in `PHY2` (collision) and the animation blocks.

## Where it fits

Section: **Formats & Codecs**, alongside [mercs2_mesh](mercs2_mesh), [mercs2_luac](mercs2_luac) and [ucfx_byteswap](ucfx_byteswap).

It sits at the bottom of the dependency graph, and nearly everything depends on it:

- **Mod-author tooling** — [wad_simulator](wad_simulator), [wad_builder](wad_builder), [mercs2_quartermaster](mercs2_quartermaster), [mercs2_smuggler](mercs2_smuggler), [densify](densify), [mercs2_workshop](mercs2_workshop) read and write WAD contents through it.
- **Porting & extraction** — [dlc_port](dlc_port) builds on `dlc_input`/`dlc_stfs`/`patch_wad`; [ucfx_byteswap](ucfx_byteswap) is a re-export shim over `be_to_le`; [havok_extract](havok_extract) and [destruction_extract](destruction_extract) use `havok` and `orchestrator`; [anim_patch](anim_patch) uses `anim::perturb`.
- **Diagnostics** — [mercs2_probe](mercs2_probe) parses containers with it. (The dependency on [loadprobe](loadprobe) runs the other way: `load_ladder` reads loadprobe's phase table.)
- **The engine** — [mercs2_engine](mercs2_engine) and its mechanism crates, and [mercs2_mesh](mercs2_mesh).
- **The mod runtime** — [mercs2_mod_runtime](mercs2_mod_runtime) (`m2-sdk.dll`) keeps its testable logic here (`ini`, `lua_stack`, `lua_exec`, `lua_sites`, `shader_registry`, `shader_sites`, `load_ladder`, `exe_image`), and Rust mods call the DLL through `mod_runtime`.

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

For anything the `extract_*` helpers don't cover, do the three steps by hand:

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

For a typed container, `ucfx::parse_ucfx_tree` / `write_ucfx_tree` give the strict descriptor tree; the per-type codecs (`model`, `tiny_model`, `terrainmesh`, `scrub`, `anim_container`, `fxdict`, `worldentity`, …) sit on top of it.

### Module map

Every public module, with the purpose its module doc states.

**Archive and container**

| Module | Purpose |
| --- | --- |
| `ffcs` | FFCS WAD header + `INDX` / `ASET` / `PTHS` tables (`load_ffcs_archive`); LE on the PC bake, BE on console. |
| `sges` | Block compression/decompression: the segment stream, `sges` little-endian (PC) or `segs` big-endian (Xbox 360 / PS3); whole-block and head-only reads. |
| `ucfx` | UCFX descriptor-tree walk, chunk-body extraction, `CSUM` verification; the strict tree reader/writer `parse_ucfx_tree` / `write_ucfx_tree`; wrapped-entry block builders; `block_chunk_spans`. |
| `chunk_validate` | Validators for documented UCFX chunk layouts (retail PC). |
| `tags` | `ChunkTag`, the enum of known UCFX descriptor tags. |
| `tag_registry` | Every FourCC the engine dispatches on, with handler address, subsystem and verification status. |
| `types` | ASET `type_id` and UCFX `type_hash` registry (retail `vz.wad`). |
| `aset_type_ids` | UCFX `type_hash` → ASET `type_id` map. |
| `hash` | Pandemic FNV-1a hashing: `pandemic_hash` (Mercs 1), `pandemic_hash_m2` (Mercs 2), `pandemic_hash_m2_bytes` (the exe's `FUN_00824270` over any bytes), `pandemic_hash_m2_extend` (hash of name + suffix from the name's hash). |
| `crc32` | The `CSUM` CRC-32: init 0, no final XOR (poly `0xEDB88320` reflected). |
| `schema` | ECS `COMP` reflection: `schm` field type codes as the engine's per-field readers interpret them, component schemas. |
| `safe_slice` | Bounds-checked byte buffer that models engine pointer dereferences. |
| `game_paths` | Finds the game's archives from the environment (`MERCS2_GAME_DIR`, `VZ_WAD`) and from the repo's `.mercs2-local.toml` keys — no hardcoded install paths. |

**Models, meshes and textures**

| Module | Purpose |
| --- | --- |
| `model` | The static/skinned model container (`0x5B724250`: `INFO`, `HIER`, `MTRL`, `BSHP`, `SEGM`, `PHY2`, `GEOM` with `MESH`/`SKIN` groups) and its `GEOM`-only LOD blocks: typed decode, byte-identical encode. |
| `tiny_model` | The TINY far-distance stand-in model container drawn by a `TinyGeometryObject` placement: full decode, byte-identical encode. |
| `mixr` | `MIXR` — a character kit model's part mixer (parts, which may show together, profiles a template draws from) and the exe's outfit enumeration. |
| `model_name` | The `ModelName` component, read by field name through its `schm`; a placed entity without one takes its template's. |
| `skeleton` | `HIER` rest pose: bone hierarchy → per-bone world rest transforms. |
| `texture` | `MTRL` materials (parsed with each loader's own count, `MtrlSource`), per-group material binding, texture container → raw DXT/BC incl. hi-res mip assembly. |
| `texsize` | DXT mip-chain sizing — the single source of truth for how the engine instantiates a texture's surfaces. |
| `texture_encode` | RGBA → BC1/BC3 and back, and the fully-resident UCFX texture container the engine reads inline (port of the encoder that produced working game textures). |
| `mesh_import` | glTF/GLB → `ExternalMesh` for the **rigid** path (positions, normals, UVs, triangles; `_SWAY_WEIGHT` / `_TINY_SLOT` custom attributes). |
| `char_import` | glTF/GLB → `CharGlbData` for the **skinned character** path (node graph, joints, inverse binds, `JOINTS_0`/`WEIGHTS_0`). |
| `char_skin` | Character-skinning writer: per-group palette-relative `BLENDINDICES` + the `INFO(56)` range table, source-rig auto-mapper, re-pose onto the game skeleton (submodules `automap`, `build`, `donor_transfer`, `mat`, `transfer`, `validate`). |
| `char_lower` | One rigged `.glb` + one donor block → the injected character block — the single lowering the Workshop previews and the Quartermaster ships. |
| `retarget` | Maps a foreign rig (ValveBiped, Mixamo, Unreal mannequin) onto a Mercs2 HIER skeleton by bone role. |
| `donor` | Donor resolution and patch-block framing shared by every publisher. |
| `model_build` | Author a static model container from scratch (no donor). |
| `model_inject` | Inject external mesh geometry into a real model donor container. |
| `model_cubeize` | Rewrite a real model container's geometry in place (positions + `PRMG` bounds + `CSUM` only); also the mesh/SEGM readers other modules use. |
| `model_edit` | Model container editors that mutate one aspect in place and recompute `CSUM`: `mtrl`, `reskin` (static → SKIN), `unwrap`, `vertex`. |
| `veg` | Vegetation classifier — "is this an instanceable vegetation mesh", by descriptor token. |

**Collision and Havok**

| Module | Purpose |
| --- | --- |
| `havok` | Little-endian Havok 5.5 packfile reader — the `PHY2` collision path (convex hulls, boxes, capsules, spheres, MOPP, `WpMeshShape16`). |
| `havok_write` | Win32-LE Havok 5.5.0-r1 packfile serializer — the write half of the native animation encoder. |
| `mopp` | Native Havok 5.5 MOPP bytecode compiler: `decode` an existing BV-tree, `encode` a new one over a triangle soup. |
| `phy2_moppswap` | Replace the baked `hkpMoppCode` in a real `PHY2` chunk with a freshly compiled MOPP and rebuild a valid packfile, offline. |
| `phy2_build` | Author a whole `PHY2` collision chunk (`WpMeshShape16` + MOPP + engine wrapper) from a triangle mesh. |
| `phy2_container` | Locate and splice the `PHY2` chunk inside a UCFX model container. |

**Animation**

| Module | Purpose |
| --- | --- |
| `anim` | Havok 5.5.0-r1 animation-clip decoder (`hkaAnimation` → sampleable per-bone local pose), the forward wavelet encoder, and `anim::perturb` (in-place `freeze_clip` / `replace_clip`). |
| `animgroup` | The `animation` WAD block (`0x18166555`): clips + track→bone mapping for GPU skinning. |
| `anim_container` | The `animation` asset container (type id 16), read and written byte-identically: Havok clips and `MANM`/`MINF`/`TRCK` keyframe animations. |
| `anim_select` | Data-driven human animation selection — the engine's clip picker through the resident `animationtable` assets (`0x207359C7`). |

**World**

| Module | Purpose |
| --- | --- |
| `terrain` | Low-resolution world terrain loader; `lowres_tile_sphere` reads a low-res tile's bounding sphere from its single `BNDS` under a top-level `GEOM`. |
| `terrainmesh` | The 400 hi-res terrain cells (`0x7C569307`): byte-exact decode/encode, vertical displacement with normal/tangent/bounds recompute, triangle-strip codec, collision rebuild. |
| `scrub` | Ground cover (`0x600B904E`) beside the terrain cells: byte-exact decode/encode, and `follow_ground` to keep instances on a displaced cell. |
| `placement` | `layers_static` world-placement loader (WAD block 29), in native game space. |
| `placement_build` | Author new `SceneObject` placements into a decompressed placement block without disturbing existing entities; insert or remove one entity in an existing layer sub-block. |
| `worldentity` | The `worldentity` container (`0x5647C35D`) — the world's templates as component records: typed parse, byte-identical write, typed field decode/encode, fully declared `append_template`. |
| `spawner_record` | The authored `PopulationSimpleSpawner` record (112 bytes, schema 88), read by field name through its `schm`. |
| `unit_list` | Population unit lists — what a spawner spawns, as retail chooses it. |
| `hibernation_control` | The `HibernationControl` component (schema 83, 6 bytes), read by field name. |
| `render_node` | A render node's bounding sphere as its entity's activation creates it — the sphere the hibernation grid cells the entity with: the `INFO` sphere for a `TinyGeometryObject` model, the activation-posed box's sphere for any other model (`posed_sphere`, over the node-enable table `activation_enable` computes by running the state machine's `InitState` scripts), and point/spot light spheres. |
| `world_index` | Layer-1 world block index — class, LOD tier/variant, state overlay and spatial extent of every block; the foundation of streaming. |
| `world` | World spatial constants for validation. |
| `watermap_codec` | Decode the resident water-heightfield singleton (`watr`, `0x4D7D30C4`). |
| `atmosphere` | The `Graphics.Atmosphere.*` sky / HDR / bloom parameter model. |
| `orchestrator` | Destruction: the per-model state machine (`parse_state_machine`, `SWIT` + `NODE`/`STAT`/`CHDR`/`CEXE`; `serialize_state_machine` regenerates it in retail's layout), plus the legacy `classify` heuristic. |

**Effects, shaders, UI, movies, audio**

| Module | Purpose |
| --- | --- |
| `fxdict` | The resident `fxdict` (sprite rectangles of the `vfx` atlas) and the typed per-effect UCFX tree, both read and written. |
| `shader3` | The PC compiled-shader stores (`shader3*.bin`, `shaderVT*`, `shaderR2VB*`): parse, record ids (`store_id`), retail-layout `StoreBuilder`, the `vs_3_0` instancing splice. |
| `sm3asm` | Direct3D 9 Shader Model 3 assembler + exact disassembler, `CTAB` included. |
| `gfx` | Scaleform GFx / SWF tag-stream parser and feature inventory. |
| `bink` | Bink 1 (`BIK*`) container parsing — header, audio-track table and frame index. |
| `pws` | Carve embedded RIFF/WAVE and OggS payloads out of a `.pws` (no decoding). |

**Scripts and strings**

| Module | Purpose |
| --- | --- |
| `luachunk` | Lua 5.1 precompiled chunks as the game stores them, in either byte order, and the script container's `INFO` record. |
| `script_meta` | A script container's `INFO` and `DEPS`, derived from its compiled Lua the way the retail script compiler derived them. |
| `scripts_block` | Build-side editing of a `scripts_vz`-style block: `extract_lua`, `replace_lua`, `add_script`, `build_container`. |
| `lua_scan` | Instruction-boundary-aware Lua 5.1 bytecode scanner over arbitrary buffers. |
| `stringdb` | Stringdb (`KEYS`/`STRS`) codec — read and write localized string tables, edits of any length. |

**Saves**

| Module | Purpose |
| --- | --- |
| `save` | PC `.profile` save parser (13,404 bytes, zlib Lua payload at `0x468`). |
| `save_lua` | Lua AST + parser + serializer for the `.profile` payload dialect. |
| `save_write` | The inverse of `save::parse`: rebuild the container and stamp a correct `ProfileHash` (CRC-32/BZIP2 over bytes `[4:]`). |

**Patch WADs and console ports**

| Module | Purpose |
| --- | --- |
| `patch_wad` | FFCS patch-WAD assembly — the serializer for a PC `vz-patch.wad` (`build_patch_wad_multi`, `read_patch_wad`, `merge_patch_wads`). |
| `be_to_le` | Xbox 360 / PS3 BE → PC LE UCFX block converter (submodules `aset`, `audio`, `convert`, `havok`, `lua`, `ps3_native`, `report`, `validate`); see [ucfx_byteswap](ucfx_byteswap). |
| `dlc_input` | Big-endian Xbox 360 DLC readers: BE FFCS/INDX/ASET/PTHS and the BE `segs` decompressor. |
| `dlc_stfs` | STFS (Xbox 360 secure container) reader + RAR extraction through a caller-named `UnRAR.exe` or `bsdtar`. |
| `lzx` | Microsoft LZX decompressor (the Xbox 360 XEX / WIM variant). |
| `ps3_pkg` | Retail PSN `.pkg` unpacker. |
| `ps3_edat` | NPDRM EDAT decryptor. |
| `ps3_self` | PS3 SCE SELF → plain ELF decryptor. |
| `ps3_klic` | Title-specific EDAT klicensee recovery by sliding-window AES-CMAC. |
| `ps3_crypto` | AES-128/256 CTR/CBC/ECB + AES-CMAC primitives for the PS3 chain. |
| `ps3_keys` | PS3 key material for the "Blow It Up Again" DLC decrypt chain. |

**Mod runtime (`m2-sdk.dll`)** — see [mercs2_mod_runtime](mercs2_mod_runtime)

| Module | Purpose |
| --- | --- |
| `mod_runtime` | `raw-dylib` bindings (32-bit Windows) a Rust mod calls the loaded `m2-sdk.dll` through, so nothing of the runtime is compiled into the mod. |
| `ini` | The INI reader behind `m2_ini_parse` / `m2_ini_bool` / `m2_ini_int`. |
| `lua_stack` | Argument reads off the game's Lua 5.1.2 float stack behind `m2_lua_nargs` / `m2_lua_arg_*`. |
| `lua_exec` | How `m2_lua_exec` reports a chunk's outcome (`[ok]` / `[runtime]` / `[compile]` result text) and which stack slots hold it. |
| `lua_sites` | The Lua host's code sites found in the game image by byte signature and by `luaL_Reg` name, never by per-build address. |
| `shader_registry` | The shader registry behind `m2_shader_*`: family table, pool key lookup, validation, queue, admission, outcome. |
| `shader_sites` | The shader registry's functions, pool, ShaderLevel and 45 family vtables, found in the game image by signature and structure. |
| `load_ladder` | loadprobe's phase ladder for `m2_loadtrigger`, and the generated C header `m2/load_ladder.gen.h`. |
| `exe_image` | The game executable's sections, read from a file on disk or from the mapped image, addressed by virtual address. |

### As tools

The binaries are auto-discovered from `src/bin/`:

| Binary | Purpose |
| --- | --- |
| `inject_static` | Conform a novel rigid mesh into a real static/vehicle template container (one drawing group). |
| `inject_parts` | Conform a multi-part novel model into a real vehicle template (per-part materials and moving parts). |
| `model_forge` | Author a static model container from scratch from a raw mesh blob (`model_build`). |
| `lod_neuter` | Empty every drawing group in a model's finer LOD rung. |
| `block_neuter` | Hide the donor geometry in every UCFX container inside a raw decompressed block. |
| `c3_veg_forge` | Inject a cluster vegetation model into existing c3 streaming cells. |
| `place_forge` | Append a new `SceneObject` placement to a decompressed placement block and round-trip-verify it. |
| `place_lift` | Raise or lower the Y of existing `Transform` records in a placement block, by entity key. |
| `shaderforge` | Shader-store tool: `list`, `static-vs`, `consts`, `splice` (the M4 instancing splice), `bundle`, `disasm`, `roles` over a `shader3.bin`; `asm` (SM3 text → `.sho`, `--target` refuses a profile mismatch); `store-id <stem> [--low]` (`pandemic_hash_m2(stem + "_3.sho")`, or `"_3l.sho"`). |
| `phy2_probe` | Dump the collision shapes in a model container's `PHY2` chunk. |
| `worldentity_probe` | Read-only inspection of the worldentity master ECS container. |
| `probe_group` / `probe_mtrl` | Decode one DECL64 group's stats; MTRL materials + per-group material binding. |
| `ragdoll_probe` | Scan the retail WAD for Havok physics/ragdoll class instances. |
| `survey_frankenstein` | Per-group survey of three character models for a kitbash. |
| `lua_vehicle_hashes` | CSV of vehicle names referenced by the decompiled Lua corpora, with their `pandemic_hash_m2`. |
| `jc2_blockrt` / `jc2_script_probe` / `jc2_template_mint` | Block-3185 round-trip check; resident-script chunk dump; mint a novel vehicle spawn template. |

```sh
# dump the collision hulls in a model container's PHY2 chunk
cargo run -p mercs2_formats --bin phy2_probe -- <model_block.bin>

# conform a novel rigid mesh into a real vehicle/static donor container
cargo run -p mercs2_formats --bin inject_static -- --help

# assemble SM3 text into a .sho blob, and name the store record a registered .sho lives under
cargo run -p mercs2_formats --bin shaderforge -- asm magenta.asm magenta.sho --target ps_3_0
cargo run -p mercs2_formats --bin shaderforge -- store-id PgSkyFP          # shader3.bin
cargo run -p mercs2_formats --bin shaderforge -- store-id PgSkyFP --low    # shader3Low.bin
```

The examples (`examples/`: `animgroup_dump`, `hdr_diag`, `segm_probe`, `tex_diag`, `texture_probe`) drive the decoders against a real `vz.wad`.

### Tests

`cargo test -p mercs2_formats` runs the hermetic tests (fixtures under `tests/fixtures` and `fixtures/`, including eight vendored retail saves). `cargo test -p mercs2_formats --features retail` adds the game-gated tests, which read the retail archives named by the repo's `.mercs2-local.toml` (`vz_wad` and related keys) — among them the byte-exact round trips over every retail `model`, `TINY`, `terrainmesh`, `scrub`, `animation`, effect, `fxdict`, `worldentity`, placement and script container, and `type_ids_match_the_wad`.

## Key invariants / gotchas

- **No coordinate conversion is applied.** `anim` returns Havok values verbatim: right-handed, +Y up, metres, quaternions `(x,y,z,w)`. Game space is **left-handed, +Y up**; `placement` and `terrain` stay in native game space. The RH→LH conversion is the integrator's job.
- **One Havok packfile walker.** `anim` reuses `havok::parse_packfile_raw` for the section/classname/fixup pass and only adds the animation classes. Do not re-implement it. (`be_to_le::havok` is a different thing: a BE→LE *rewriter*.)
- **A block's storage follows its INDX compressed bit.** `sges::decompress_block` inflates a block flagged compressed (`sges` on PC, `segs` on console) and returns a block flagged stored as-is, its whole page count; a block whose bytes contradict its flag is an error. (The Japanese PS3 disc stores every block uncompressed; every other retail WAD compresses every block.)
- **Name collisions resolve last-wins inside a block.** `get_container_by_type_hash` walks entries in reverse, because the engine's asset map overwrites a re-encountered name hash — the later entry is the one that resolves in game.
- **The two ASET words are four block indices.** `packed_block_ref` = `[hi16 _P000 | lo16 _P001]`, `secondary_ref` = `[hi16 _P002 | lo16 _P003]`; `AsetEntry::lod_chain()` returns them coarsest first. `sub_entry()` (the low 16 bits) is the `_P001` block index, **not** a sub-entry ordinal. An asset is in one block only when `is_single_block()` (both words sentinel) — `is_primary()` alone misses `_P002`/`_P003`.
- **`CSUM` is CRC-32, init 0, no final XOR** (`crc32_mercs2`). Get this wrong on the write side and the engine rejects the container.
- **`MTRL` is parsed with the loader's own count.** `texture::parse_mtrl` takes an `MtrlSource` (model, terrainmesh, font, lowresterrain, scrub) and fails on an `MTRL` that does not fill its leaf exactly.
- **Authoring a model container from scratch is the hard path.** The engine rejects a hand-built container's decl/material/shader bindings (`0x004CC064`), so `model_inject` / `model_cubeize` / `char_lower` conform novel geometry into a *real donor* container, touching only geometry, material hashes and the `CSUM`. `model_build` exists and is the path the engine fights.
- **Script containers are rebuilt, not patched.** `ScriptsBlock::replace_lua` and `add_script` build the container with `INFO` and `DEPS` derived from the bytecode (`script_meta::derive`). `replace_lua` refuses bytecode that no longer imports one of the script's retail `DEPS` (a dropped load dependency can wedge the world load). `add_script` refuses a duplicate name, expects the chunk compiled with the bare lowercase script name, and builds only the block entry — the caller must also emit the matching ASET row (type 35).
- **Stringdb bodies are little-endian on PC** (`KEYS` / `STRS`, UTF-16LE). A writer built on the big-endian reading produces silent garbage.
- **Hashing non-ASCII names.** `pandemic_hash_m2` folds `&str` bytes; `pandemic_hash_m2_bytes` reproduces the exe exactly over any bytes (each byte sign-extended before the `| 0x20` fold). They agree for ASCII.
- **Texture encoders differ.** `texture_encode` is the port of the encoder that produced working game textures, using `f32` deliberately to stay byte-comparable with the reference; the Workshop's own `texenc` is preview quality. `donor` bakes no encoder choice in — callers pass already-encoded data.
- **External programs are named by the caller.** `be_to_le::lua` runs exactly the `java` + unluac jar in the caller's `LuaTools`; `dlc_stfs` runs the `RarExtractor` the caller names (`UnRar` or `Bsdtar`). `be_to_le::audio` locates ffmpeg (`MERCS2_FFMPEG`, the bundled `tools/ffmpeg/bin`, then `PATH`) and fails if none resolves.
- **`atmosphere` is not a WAD chunk.** The world's Lua assembles the sky/HDR look through the named `Graphics.Atmosphere.*` key/value API bracketed by `Begin()`/`End()`; the module models that runtime namespace.
- **The destruction `classify` heuristic is superseded** by `parse_state_machine` + `machine_node_enable` in the same module; use those for anything engine-accurate. The node-enable table an entity gets at activation, as retail builds it, is `render_node::activation_enable`: every node starts enabled, the `SWIT` participants are controlled and hidden with their subtrees, and each switch node, last to first, enters `InitState`, whose `Show` / `Hide` / `SetState` commands run from there (a saved destruction state is taken as `PristineState`).
- **`save_write` needs a template.** `write_profile` re-stamps fields over an existing parsed profile, so a real `.profile` supplies the constant bytes it does not model (the save format is written up in `SAVE_FORMAT.md`).

## See also

- [mercs2_mesh](mercs2_mesh), [mercs2_luac](mercs2_luac), [ucfx_byteswap](ucfx_byteswap) — the rest of Formats & Codecs
- [wad_simulator](wad_simulator), [wad_builder](wad_builder), [mercs2_quartermaster](mercs2_quartermaster) — the WAD read/write tools built on this crate
- [havok_extract](havok_extract), [destruction_extract](destruction_extract), [dlc_port](dlc_port), [anim_patch](anim_patch) — extraction and porting paths
- [mercs2_probe](mercs2_probe), [loadprobe](loadprobe) — diagnostics
- [mercs2_mod_runtime](mercs2_mod_runtime) — `m2-sdk.dll`, whose logic lives in the mod-runtime modules here
- [Kinds-Models-and-Textures](Kinds-Models-and-Textures), [Kinds-World](Kinds-World), [Kinds-Script](Kinds-Script), [Kinds-Strings-and-Language](Kinds-Strings-and-Language), [Kinds-Animation](Kinds-Animation), [Kinds-Shaders-and-FX](Kinds-Shaders-and-FX) — the Shipment kinds these codecs serve
- [Architecture](Architecture), [Xbox-to-PC-Porting](Xbox-to-PC-Porting), [Shipment-Authoring](Shipment-Authoring)
