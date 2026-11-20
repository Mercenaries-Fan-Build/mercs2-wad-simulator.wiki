# mercs2_formats

The asset-format layer of the whole workspace: readers, writers and authoring tools for the Mercenaries 2 WAD/`sges`/UCFX container stack and everything inside it — models, textures, terrain, foliage and ground cover, world placements and templates, Havok collision and animation, FaceFX, fonts, scripts and string tables, shaders, saves, movies — plus the console readers and BE→LE converters, the Lua debug protocol, and the host-testable logic of the `m2-sdk.dll` mod runtime and its sibling ASIs.

**Kind:** library plus three CLI binaries (`src/bin/`) and five examples. Version 6.0.5. **Dependencies:** `flate2` (deflate); `nanomp3` (the MP3 clips of a PS3 wavebank, in `be_to_le::audio`); `aes` + `cmac` (the PS3 DLC decrypt chain — CTR/CBC/ECB are implemented locally in `ps3_crypto`); `gltf` with `default-features = false` and features `utils`, `names`, `extras` (rigid and skinned glTF import); [loadprobe](loadprobe) (its phase ladder, for `load_ladder`); `serde` (`shader_registry::Stage`, `load_plan`); `serde_json` + `sha2` (`lua_debug`'s JSON frames and module stamps). Windows only: `windows-sys` with `Win32_UI_Input_KeyboardAndMouse`, against which `keys` checks its virtual-key table at compile time. **Feature:** `retail` builds the game-gated test targets.

## Scope

`mercs2_formats` is the crate every other crate in the workspace parses bytes with. It contains **no rendering, no simulation and no I/O policy — just format code**, reverse-engineered from the retail PC build and its console siblings.

The archive path is always the same three steps: read the FFCS tables, inflate the block an asset lives in, then walk the UCFX containers inside it. Everything above that is a decoder layered on those three primitives, and the write side (`model`, `model_inject`, `placement_build`, `worldentity`, `scripts_block`, `stringdb`, `patch_wad`, `save_write`, …) is the inverse. Most typed codecs are **byte-exact**: decode then encode reproduces the shipped bytes, and game-gated tests check that over every retail container of the type.

Beyond assets, the crate holds the definitions that several programs must agree on, so each has one copy: the byte-signature site tables the in-game ASIs resolve against the game image (`*_sites`), the profiler's file and wire formats, the Quartermaster's `load-plan.json` types, and the Lua debug protocol every Lua host speaks.

Provenance is recorded in the source per module:

- **Ports of the project's earlier Python tools** — placements, terrain + UCFX mesh codec, the Xbox 360 DLC I/O, the FFCS patch-WAD assembler, the Pandemic hash, the ASET type-id map, the BE→LE converter, the PS3 decrypt scripts, `lzx`/`pws`/`watermap`/`lua_scan` — kept faithful rather than "improved".
- **The decompiled exe.** Loader functions are cited by address in the module docs (e.g. `orchestrator` mirrors the destruction state machine `FUN_004cf340`; `worldentity`'s loader is the CHDR dispatcher `FUN_00654940`; `foliage` follows `FUN_004a0c40` / `FUN_004a01e0`; `font` follows `FUN_004ac8e0`; `facefx` follows the FaceFX deserializers in the PS3 v1.00 and PC v1.0 images). `tag_registry` is seeded from a scan of `cmp eax, <imm32>` tag comparisons in the plaintext image (base `0x00400000`): 232 distinct FourCCs, each with the dispatch address it was found at.
- **Live x32dbg captures.** The wavelet animation decoder is gated by `tests/wavelet_*.rs`, which replay a captured frame and must reproduce the engine's own coefficients.
- **Havok 5.5.0-r1** little-endian packfiles as shipped in `PHY2` (collision) and the animation blocks.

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

For a typed container, `ucfx::parse_ucfx_tree` / `write_ucfx_tree` give the strict descriptor tree; the per-type codecs (`model`, `tiny_model`, `terrainmesh`, `scrub`, `foliage`, `anim_container`, `fxdict`, `worldentity`, `facefx`, …) sit on top of it.

### As tools

Three binaries are auto-discovered from `src/bin/`:

| Binary | Purpose |
| --- | --- |
| `inject_static` | Conform a novel rigid mesh into a real static/vehicle template container (one drawing group). |
| `inject_parts` | Conform a multi-part novel model into a real vehicle template (per-part materials and moving parts). |
| `model_forge` | Author a static model container from scratch from a raw mesh blob (`model_build`). |

The probes and forges built on this crate are `mercs2_probe` subcommands (`crates/mercs2_probe/src/main.rs`), among them `phy2-probe`, `shaderforge`, `worldentity-probe`, `probe-group`, `probe-mtrl`, `place-forge`, `place-lift`, `lod-neuter`, `block-neuter`, `c3-veg-forge`, `ragdoll-probe`, `survey-frankenstein`, `lua-vehicle-hashes` and the `jc2-*` trio — see [mercs2_probe](mercs2_probe).

```sh
# conform a novel rigid mesh into a real vehicle/static donor container
cargo run -p mercs2_formats --bin inject_static -- --help

# dump the collision hulls in a model container's PHY2 chunk
cargo run -p mercs2_probe --bin mercs2_probe -- phy2-probe <model_block.bin>

# assemble SM3 text into a .sho blob, and name the store record a registered .sho lives under
cargo run -p mercs2_probe --bin mercs2_probe -- shaderforge asm magenta.asm magenta.sho --target ps_3_0
cargo run -p mercs2_probe --bin mercs2_probe -- shaderforge store-id PgSkyFP          # shader3.bin
cargo run -p mercs2_probe --bin mercs2_probe -- shaderforge store-id PgSkyFP --low    # shader3Low.bin
```

The examples (`examples/`: `animgroup_dump`, `hdr_diag`, `segm_probe`, `tex_diag`, `texture_probe`) drive the decoders against a real `vz.wad`.

### Tests

`cargo test -p mercs2_formats` runs the hermetic tests (fixtures under `tests/fixtures` and `fixtures/`, including eight vendored retail saves and the MP3 tones the audio decode is held against). `cargo xtask retail-test` (or `cargo test -p mercs2_formats --features retail`) adds the game-gated tests, which read the retail archives named by the repo's `.mercs2-local.toml` (`vz_wad` and related keys) — among them the byte-exact round trips over every retail `model`, `TINY`, `terrainmesh`, `scrub`, `animation`, effect, `fxdict`, `worldentity`, placement and script container; `foliage_retail` and `facefx_retail`, which read every retail container to its last byte; the console conversions held against their PC twins (`texture_console_retail`, `ecs_console_retail`, `sound_console_retail`); and `type_ids_match_the_wad`.

## Modules

Every public module, with the purpose its module doc states. `ucfx_codec` is private.

**Archive and container**

| Module | Purpose |
| --- | --- |
| `ffcs` | FFCS WAD header + `INDX` / `ASET` / `PTHS` tables (`load_ffcs_archive`); LE on the PC bake, BE on console. |
| `sges` | Block compression/decompression: the segment stream, `sges` little-endian (PC) or `segs` big-endian (Xbox 360 / PS3); whole-block reads and `decompress_sges_head` (inflate only the first bytes of a stream). |
| `ucfx` | UCFX descriptor-tree walk, chunk-body extraction, `CSUM` verification; the strict tree reader/writer `parse_ucfx_tree` / `write_ucfx_tree`; wrapped-entry block builders; `block_chunk_spans`. |
| `chunk_validate` | Validators for documented UCFX chunk layouts (retail PC). |
| `tags` | `ChunkTag`, the enum of known UCFX descriptor tags. |
| `tag_registry` | Every FourCC the engine dispatches on, with handler address, subsystem and verification status. |
| `types` | ASET `type_id` and UCFX `type_hash` registry (retail `vz.wad`), including `TYPE_HASH_FOLIAGE`, `TYPE_HASH_SOUNDDB`, `TYPE_HASH_LINEREGION`, the two FaceFX hashes, and `type_by_name`. |
| `aset_type_ids` | UCFX `type_hash` → ASET `type_id` map. |
| `hash` | Pandemic FNV-1a hashing: `pandemic_hash` (Mercs 1), `pandemic_hash_m2` (Mercs 2), `pandemic_hash_m2_bytes` (the exe's `FUN_00824270` over any bytes), `pandemic_hash_m2_extend` (hash of name + suffix from the name's hash), and `is_identifier_shaped` (the shape test for names harvested from block bytes). |
| `crc32` | The `CSUM` CRC-32: init 0, no final XOR (poly `0xEDB88320` reflected). |
| `schema` | ECS `COMP` reflection: `schm` field type codes as the engine's per-field readers interpret them, component schemas. |
| `safe_slice` | Bounds-checked byte buffer that models engine pointer dereferences. |
| `game_paths` | Finds the game's archives from the environment (`MERCS2_GAME_DIR`, `VZ_WAD`) and from the repo's `.mercs2-local.toml` keys (`local_config_*`, e.g. `vz_wad`, `ps3_dlc_biua_pkg`, `biua_shipment_dir`, `lua51_src_dir`) — no hardcoded install paths. |

**Models, meshes and textures**

| Module | Purpose |
| --- | --- |
| `model` | The static/skinned model container (`0x5B724250`: `INFO`, `HIER`, `MTRL`, `BSHP`, `SEGM`, `PHY2`, `GEOM` with `MESH`/`SKIN` groups) and its `GEOM`-only LOD blocks: typed decode, byte-identical encode (`encode_mesh_group`, `encode_skin_group`, `encode_tiny_group`). |
| `tiny_model` | The TINY far-distance stand-in model container drawn by a `TinyGeometryObject` placement: full decode, byte-identical encode. |
| `mixr` | `MIXR` — a character kit model's part mixer (parts, which may show together, profiles a template draws from), the exe's outfit enumeration, outfit picks and slots (`pick_in`, `slots`, `nearest_pick`), and `kit_templates` (each kit template with its FactionMarker, FaceFXActor and riders). |
| `model_name` | The `ModelName` component, read by field name through its `schm`; a placed entity without one takes its template's. |
| `skeleton` | `HIER` rest pose: bone hierarchy → per-bone world rest transforms. |
| `texture` | `MTRL` materials (parsed with each loader's own count, `MtrlSource`), per-group material binding, a material's `materialData` constant block, `runtime_material_flags` (`FUN_0084ee70`) and the alpha test (`material_alpha_tested`, `MATERIAL_ALPHA_REF` = `0x4D`), texture container → raw DXT/BC incl. hi-res mip assembly. |
| `texsize` | DXT mip-chain sizing — the single source of truth for how the engine instantiates a texture's surfaces, and what `INFO`'s rung masks are. |
| `texture_encode` | RGBA → BC1/BC3 and back (`decode_dxt_surface`), and the fully-resident UCFX texture container the engine reads inline (port of the encoder that produced working game textures). |
| `font` | The bitmap `font` asset (type id 15, `0x99E77ACE`): `INFO`, the `CHAR` glyph records (UV box, advance, height, page), the `MTRL` pages (`parse_font`). |
| `mesh_import` | glTF/GLB → `ExternalMesh` for the **rigid** path (positions, normals, UVs, triangles; `_SWAY_WEIGHT` / `_TINY_SLOT` custom attributes). |
| `char_import` | glTF/GLB → `CharGlbData` for the **skinned character** path (node graph, joints, inverse binds, `JOINTS_0`/`WEIGHTS_0`). |
| `char_skin` | Character-skinning writer: per-group palette-relative `BLENDINDICES` + the `INFO(56)` range table, source-rig auto-mapper, re-pose onto the game skeleton (submodules `automap`, `build`, `donor_transfer`, `mat`, `transfer`, `validate`). |
| `char_lower` | One rigged `.glb` + one donor block → the injected character block — the single lowering the Workshop previews and the Quartermaster ships; `character_into_donor_at` takes a first host draw group. |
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
| `mopp` | Native Havok 5.5 MOPP bytecode compiler: `decode` / `decode_chunked` an existing BV-tree, `encode` / `encode_keyed` a new one over a triangle soup. |
| `phy2_moppswap` | Replace the baked `hkpMoppCode` in a real `PHY2` chunk with a freshly compiled MOPP and rebuild a valid packfile, offline; `rebake_phy2_mopps` rebakes every MOPP of a chunk. |
| `phy2_build` | Author a whole `PHY2` collision chunk (`WpMeshShape16` + MOPP + engine wrapper) from a triangle mesh. |
| `phy2_container` | Locate and splice the `PHY2` chunk inside a UCFX model container. |

**Animation and faces**

| Module | Purpose |
| --- | --- |
| `anim` | Havok 5.5.0-r1 animation-clip decoder (`hkaAnimation` → sampleable per-bone local pose: interleaved, wavelet and delta-compressed clips), the forward wavelet encoder, and `anim::perturb` (in-place `freeze_clip` / `replace_clip`). |
| `animgroup` | The `animation` WAD block (`0x18166555`): clips + track→bone mapping for GPU skinning. |
| `anim_container` | The `animation` asset container (type id 16), read and written byte-identically: Havok clips and `MANM`/`MINF`/`TRCK` keyframe animations. |
| `manm` | `MANM` material animations, the `animation` assets that are not Havok clips: groups of tracks of `(time, value)` keys (`parse_material_anim`), sampled as retail's `FUN_0068E9A0` does (`Track::sample`). |
| `anim_select` | Data-driven human animation selection — the engine's clip picker through the resident `animationtable` assets (`0x207359C7`): the `ActionTable`, the `AnimationLookup` and the `VehicleAnimationLookup` (in-vehicle clips keyed by vehicle and seat), plus the stance locomotion tables compiled into the PC v1.0 exe. |
| `facefx` | The `facefxactor` (`0x1CF649BB`) and `facefxanimationset` (`0x665EF13E`) assets: OC3 FaceFX SDK archives (`FACE`, version 1610) — face bones, the face graph and its bone poses, anim groups and curves (`parse_actor_container`, `parse_animset_container`). |

**World**

| Module | Purpose |
| --- | --- |
| `terrain` | Low-resolution world terrain loader; `lowres_tile_sphere` reads a low-res tile's bounding sphere from its single `BNDS` under a top-level `GEOM`. |
| `terrainmesh` | The 400 hi-res terrain cells (`0x7C569307`): byte-exact decode/encode, each draw's vertex shader and material, a pass group's tier fields, `TerrainFade`, the detail-layer projections, vertical displacement with normal/tangent/bounds recompute, triangle-strip codec (`destrip`, `stripify`), collision rebuild. |
| `scrub` | Ground cover (`0x600B904E`) beside the terrain cells: byte-exact decode/encode, each mesh's tuft geometry, fade and cull depths and wind, each instance's vertical shear, and `follow_ground` to keep instances on a displaced cell. |
| `foliage` | Tree foliage (`0x34612F86`, type id 20): the one chunk that places every tree of a level — per species a world template, a billboard and a quadtree of positions decoded into every tree with its yaw (`Foliage::decode`). |
| `placement` | `layers_static` world-placement loader (WAD block 29), in native game space; variable-length `PointLocation` records, each entity's component classes, `component_words`. |
| `placement_build` | Author new `SceneObject` placements into a decompressed placement block without disturbing existing entities (`append_placements` refuses two entities under one key); insert or remove one entity in an existing layer sub-block. |
| `worldentity` | The `worldentity` container (`0x5647C35D`) — the world's templates as component records: typed parse, byte-identical write, typed field decode/encode, fully declared `append_template`; the console compact form (CHDR bit 2, names as hashes) through `WorldEntity::parse_compact`. |
| `physical_link` | The `PhysicalLink` component: a child template an entity is spawned with, attached at one of its nodes (a jeep's mounted gun, an oil rig's modules), read from templates and from placed blocks in record order. |
| `rotor` | The `Rotor` component: one record per helicopter rotor or boat propeller, which the bone-controller builder turns into a `PgRotorBoneController`. |
| `spawner_record` | The authored `PopulationSimpleSpawner` record (112 bytes, schema 88), read by field name through its `schm`. |
| `unit_list` | Population unit lists — what a spawner spawns, as retail chooses it. |
| `hibernation_control` | The `HibernationControl` component (schema 83, 6 bytes), read by field name. |
| `render_node` | A render node's bounding sphere as its entity's activation creates it — the sphere the hibernation grid cells the entity with: the `INFO` sphere for a `TinyGeometryObject` model, the activation-posed box's sphere for any other model (`posed_sphere`, over the node-enable table `activation_enable` computes by running the state machine's `InitState` scripts), and point/spot light spheres. |
| `world_index` | Layer-1 world block index — class, LOD tier/variant, state overlay and spatial extent of every block. |
| `world` | World spatial constants for validation. |
| `watermap_codec` | Decode the resident water-heightfield singleton (`watr`, `0x4D7D30C4`). |
| `atmosphere` | The `Graphics.Atmosphere.*` sky / HDR / bloom parameter model. |
| `orchestrator` | Destruction: the per-model state machine (`parse_state_machine`, `SWIT` + `NODE`/`STAT`/`CHDR`/`CEXE`; `serialize_state_machine` regenerates it in retail's layout), template states (`template_states`), controller events, node-enable records, and the `classify` heuristic. |

**Effects, shaders, UI, movies, audio**

| Module | Purpose |
| --- | --- |
| `fxdict` | The resident `fxdict` (sprite rectangles of the `vfx` atlas) and the typed per-effect UCFX tree, both read and written. |
| `shader3` | The PC compiled-shader stores (`shader3*.bin`, `shaderVT*`, `shaderR2VB*`): parse, record ids (`store_id`), retail-layout `StoreBuilder`, the `vs_3_0` instancing splice. |
| `shader_registrations` | Every retail shader registration (`FUN_0084f130` and its sub-registrars, plus `PgCompositeFP`), from `data/registered_shaders.tsv`: per registration the configurations it is made in, a vertex shader's inputs and CTAB constants, a pixel shader's samplers and output alpha (`registered`, `retail_name`). |
| `sm3asm` | Direct3D 9 Shader Model 3 assembler + exact disassembler, `CTAB` included. |
| `gfx` | Scaleform GFx / SWF tag-stream parser and feature inventory. |
| `gfx_actions` | Edits to a GFx movie's action blocks, every other byte copied unchanged: `swap_constant` replaces one `ConstantPool` string in named blocks (`root:<frame>`, `sprite:<id>:<frame>`); `patch_actions` finds and replaces whole actions, remapping every branch and function size across the changed lengths; `check_decodes` parses and decodes the result. |
| `gfx_def` | The definitions of a GFx 2.0.48 movie a player needs: characters (shapes, morphs, sprites, edit text, fonts, external images) and a root `Timeline` (`MovieDef::decode`); a tag outside the set the retail movies use is an error. |
| `bink` | Bink 1 (`BIK*`) container parsing — header, audio-track table and frame index. |
| `pws` | Carve embedded RIFF/WAVE and OggS payloads out of a `.pws` (no decoding). |

**Scripts and strings**

| Module | Purpose |
| --- | --- |
| `luachunk` | Lua 5.1 precompiled chunks as the game stores them, in either byte order, and the script container's `INFO` record. |
| `script_meta` | A script container's `INFO` and `DEPS`, derived from its compiled Lua the way the retail script compiler derived them (`derive`, `deps_of`); `main_run` (top-level functions and the first early `RETURN`) and `top_level_uses`. |
| `scripts_block` | Build-side editing of a `scripts_vz`-style block: `extract_lua`, `replace_lua`, `append_lua`, `add_script`, `build_container`. |
| `lua_scan` | Instruction-boundary-aware Lua 5.1 bytecode scanner over arbitrary buffers. |
| `lua_linemap` | Retail Lua positions translated into the decompiled corpus's lines instruction for instruction (`LineMap::build`), and `pair_modules`, which pairs shipped scripts with corpus files. |
| `lua_proto` | The retail game's running Lua functions read out of its memory through `Mem`: a `Proto` tree, a function's `FunctionKey`, and the Lua frames on a state's call stack. |
| `lua_debug` | The Lua debug protocol: one set of `debug.*` JSON frames every host (the retail game through `m2-sdk.dll`, `mercs2_game`, [mercs2_autoplay](mercs2_autoplay)) speaks to the Workshop's Missions debugger; submodules `session` (`Debugger`: the one-holder rule, module filter, breakpoints, steps, event numbering), `retail` (what each retail hook event reports and when it pauses) and `host` (what a host does with each queued request). |
| `stringdb` | Stringdb (`KEYS`/`STRS`) codec — read and write localized string tables, edits of any length. |

**Saves**

| Module | Purpose |
| --- | --- |
| `save` | PC `.profile` save parser (13,404 bytes, zlib Lua payload at `0x468`); header `0x4E` is the upgrade tier (`upgrade_index`), `0x4F` the worn costume (`costume_index`). |
| `save_lua` | Lua AST + parser + serializer for the `.profile` payload dialect. |
| `save_write` | The inverse of `save::parse`: rebuild the container, stamp the upgrade and costume bytes, and stamp a correct `ProfileHash` (CRC-32/BZIP2 over bytes `[4:]`). |

**Patch WADs, console readers and BE→LE conversion**

| Module | Purpose |
| --- | --- |
| `patch_wad` | FFCS patch-WAD assembly — the serializer for a PC `vz-patch.wad` (`build_patch_wad_multi`, `read_patch_wad`, `merge_patch_wads`); `csum_meta_for` (the CSUM row's `meta`), `rung_chain`, `rebase_after`, and `validate_blocks_all` (every finding, not just the first). |
| `be_to_le` | Console BE → PC LE UCFX block converter (submodules `aset`, `audio`, `convert`, `ecs`, `foliage`, `havok`, `lua`, `ps3_model`, `ps3_native`, `ps3_scrub`, `report`, `texture`, `validate`, `watermap`); see [ucfx_byteswap](ucfx_byteswap) and the table below. |
| `dlc_input` | Big-endian console DLC readers: BE FFCS/INDX/ASET/PTHS, the BE `segs` decompressor, and `read_be_block` (one block by its INDX row). |
| `dlc_stfs` | STFS (Xbox 360 secure container) reader + RAR extraction through a caller-named `UnRAR.exe` or `bsdtar` (`RarExtractor`); `load_stfs_or_doh_with_streams` also returns a package's `.pws` streams. |
| `dlc_mount` | Where a level added to the PC game keeps the files its console scripts open from the DLC's own folder (`DLC\<level>` under the game folder): one definition shared by the Quartermaster and the `Net.DLCGetMountPoint` binding. |
| `lzx` | Microsoft LZX decompressor (the Xbox 360 XEX / WIM variant). |
| `ps3_pkg` | Retail PSN `.pkg` unpacker. |
| `ps3_edat` | NPDRM EDAT decryptor. |
| `ps3_self` | PS3 SCE SELF → plain ELF decryptor. |
| `ps3_klic` | Title-specific EDAT klicensee recovery by sliding-window AES-CMAC. |
| `ps3_crypto` | AES-128/256 CTR/CBC/ECB + AES-CMAC primitives for the PS3 chain. |
| `ps3_keys` | PS3 key material for the "Blow It Up Again" DLC decrypt chain. |

The `be_to_le` submodules that rebuild a chunk rather than swap it, per their module docs:

| Submodule | Converts |
| --- | --- |
| `ecs` | ECS containers (`worldentity`, layers) at the widths they are read; the compact form takes its class layouts from a PC `vz.wad` (`ComponentSchemas::from_vz_wad`). |
| `texture` | Xbox textures: each rung's masked mips untiled from 32-block macrotiles, the 42-byte `INFO` fold put back into `_P000`, normals re-encoded; `TextureTable` reads every block of an archive first; `untile_dxt_chain` untiles one body. |
| `audio` | Wavebanks to PC PCM16 (PCM byte-swapped, PS3 MP3 decoded by `nanomp3`; XMA and XMA2 refused naming the codec), streamed banks re-laid as a PC `.pws` (`StreamTable`), soundbanks and sounddbs field by field. |
| `lua` | `BINN` chunks decoded whole by `luachunk`, set little-endian and encoded again. |
| `ps3_model` | A PS3 `model` chunk rebuilt in PC form from its SPU segments (`SSPU` vertices, compressed `IBUF`). |
| `ps3_scrub` | A PS3 `scrub` chunk in PC form, each tuft written 16 times with its copy number in `TEXCOORD.z`. |
| `ps3_native` | The PS3 terrain and low-res terrain containers whose compact `decl` pattern maps one-to-one, from PS3 bytes alone. |
| `foliage` / `watermap` | A console `foliage` / `watermap` chunk swapped field by field at each field's width. |

**In-game runtime support** — the logic of `m2-sdk.dll` ([mercs2_mod_runtime](mercs2_mod_runtime)) and of the ASIs beside it, kept here so it is tested on any host. The `*_sites` modules find code sites in the game image by byte signature (the `lua_sites::Pattern` form), never by per-build address, and fail naming each site's match count.

| Module | Purpose |
| --- | --- |
| `mod_runtime` | `raw-dylib` bindings (32-bit Windows) a Rust mod calls the loaded `m2-sdk.dll` through, so nothing of the runtime is compiled into the mod; the `m2_lua_debug_*` calls, `m2_lua_arg_object`, and `compatible` (same major, no older than the built version). |
| `ini` | The INI reader behind `m2_ini_parse` / `m2_ini_bool` / `m2_ini_int`. |
| `lua_stack` | Argument reads off the game's Lua 5.1.2 float stack behind `m2_lua_nargs` / `m2_lua_arg_*`, including `arg_object` (a light userdata value or a full userdata payload address). |
| `lua_exec` | How `m2_lua_exec` reports a chunk's outcome (`[ok]` / `[runtime]` / `[compile]` result text) and which stack slots hold it. |
| `lua_sites` | The Lua host's code sites, found by signature and by `luaL_Reg` name; `FrameStep` (RunFrame's timestep compute); `resolve_debug` finds `luaU_undump` and `luaD_poscall` apart from the rest, so a miss costs only the debugger. |
| `live_reads` | The camera and residency reads behind m2-sdk's `M2Live` Lua namespace, over `Mem`; every pointer checked, anything unexpected an error. |
| `shader_registry` | The shader registry behind `m2_shader_*`: family table, pool key lookup, validation, queue, admission, outcome; `Stage` (de)serializes for the Quartermaster manifest. |
| `shader_sites` | The shader registry's functions, pool, ShaderLevel and 45 family vtables, found in the game image by signature and structure. |
| `load_ladder` | loadprobe's phase ladder for `m2_loadtrigger`, and the generated C header `m2/load_ladder.gen.h`. |
| `exe_image` | The game executable's sections, read from a file on disk or from the mapped image, addressed by virtual address; `is_code` and `code_ranges`. |
| `keys` | Key names and binding specs (`F5`, `ctrl+F5`, `numpad3`) resolved to Windows virtual-key codes, shared by the Lua bridge's `[OnKey]` bindings and the profiler's record hotkey. |
| `load_plan` | The `load-plan.json` types the Quartermaster writes (`PLAN_FORMAT` = 3; `qm link` places a copy at `scripts/load-plan.json`); every struct denies unknown fields and a reader calls `LoadPlan::check`. |
| `tree_sites` | The billboard-tree render loops the BUG-014 fix detours (the Z-prepass loop pushes no world matrix). |
| `display_mode_sites`, `display_mode` | The render state's mode-list filter, `ApplySettings`' two mode searches and the mode records, and the BUG-016 pick: the ini resolution, else the desktop's, each at the refresh rate closest to 60 Hz (the lower of two equally close), else nothing. |
| `chatter_sites` | The `ChatterSet` component's field writer and lookup, for a `Human.SetChatterSet` binding on PC. |
| `pmc_sites` | The game addresses `pmc_bb` reads or writes, with `c_header` writing them out as `pmc_sites.gen.h` for pmc_bb's own scanner (pmc_bb is C and cannot lean on `m2-sdk.dll`). |
| `profiler_sites` | The sites the profiler ASI detours or reads: `RunFrame`, the device bind, the Pimp job tables and wait, the cells change ring, and the frame stores (`FrameStores`). |
| `frame_capture` | The `M2FC` frame-capture file the profiler ASI writes: the frame's packets, display list, constant sidecar and world-matrix table. |
| `prof_samples` | The profiler's stack-sample file (`M2SAMPLE`, version 2), read offline by `mercs2_probe prof-samples`. |
| `profd` | The line protocol between the profiler ASI and the `mercs2_profd` capture service (`START` / `SAMPLES` / `STOP` / `STATUS`, `OK` / `ERR` replies). |

## Traps

- **No coordinate conversion is applied.** `anim` returns Havok values verbatim: right-handed, +Y up, metres, quaternions `(x,y,z,w)`. Game space is **left-handed, +Y up**; `placement` and `terrain` stay in native game space. The RH→LH conversion is the integrator's job.
- **One Havok packfile walker.** `anim` reuses `havok::parse_packfile_raw` for the section/classname/fixup pass and only adds the animation classes. Do not re-implement it. (`be_to_le::havok` is a different thing: a BE→LE *rewriter*.)
- **A block's storage follows its INDX compressed bit.** `sges::decompress_block` inflates a block flagged compressed (`sges` on PC, `segs` on console) and returns a block flagged stored as-is, its whole page count; a block whose bytes contradict its flag is an error. (The Japanese PS3 disc stores every block uncompressed; every other retail WAD compresses every block.)
- **Name collisions resolve last-wins inside a block.** `get_container_by_type_hash` walks entries in reverse, because the engine's asset map overwrites a re-encountered name hash — the later entry is the one that resolves in game.
- **The two ASET words are four block indices.** `packed_block_ref` = `[hi16 _P000 | lo16 _P001]`, `secondary_ref` = `[hi16 _P002 | lo16 _P003]`; `AsetEntry::lod_chain()` returns them coarsest first. `sub_entry()` (the low 16 bits) is the `_P001` block index, **not** a sub-entry ordinal. An asset is in one block only when `is_single_block()` (both words sentinel) — `is_primary()` alone misses `_P002`/`_P003`.
- **A patch WAD's CSUM `meta` must cover its largest block.** The engine sizes its block-entry install ring from the largest CSUM `meta` of every mounted WAD and retries a block with more entries than that ring forever (`docs/format_reference.md`, CSUM row). `build_patch_wad_multi` writes `csum_meta_for(blocks)` — the largest entry count of any block — and fails when a block's entry count cannot be read; the CSUM row's value is the `csum_value` the caller passes.
- **LOD rungs are carried by source index.** `build_patch_wad_multi` re-points every carried row's `_P001`–`_P003` through a source→patch map built from `PatchBlock::source_block_index`, and writes `0xFFFF` for a rung the patch does not carry (the asset draws at its coarse tier). A block with no `source_block_index` keeps an in-range rung and sentinels an out-of-range one. `merge_patch_wads` renumbers the added blocks past the existing WAD's first (`rebase_after`), refusing any index past `0xFFFE`. `validate_blocks_all` checks dangling rungs only at `BlockStage::Emitted`: at `PreRemap` the rungs are still source-relative.
- **`PatchBlock::new` leaves `packed_field` at 1.** That word sizes the engine's decompression buffer (`pages << 15`); `PatchBlock::from_decompressed` computes it, and an under-claim is a fatal `BlockFinding::PackedFieldUnderClaim`.
- **`CSUM` is CRC-32, init 0, no final XOR** (`crc32_mercs2`). Get this wrong on the write side and the engine rejects the container.
- **`MTRL` is parsed with the loader's own count.** `texture::parse_mtrl` takes an `MtrlSource` (model, terrainmesh, font, lowresterrain, scrub) and fails on an `MTRL` that does not fill its leaf exactly.
- **Alpha test is one flag bit.** A material is alpha-tested only when on-disk flag `0x008` is set (runtime bit `0x40`); retail then tests `ALPHAFUNC` GREATER against `ALPHAREF` 77.
- **Authoring a model container from scratch is the hard path.** The engine rejects a hand-built container's decl/material/shader bindings (`0x004CC064`), so `model_inject` / `model_cubeize` / `char_lower` conform novel geometry into a *real donor* container, touching only geometry, material hashes and the `CSUM`. `model_build` exists and is the path the engine fights.
- **Script containers are rebuilt, not patched.** `ScriptsBlock::replace_lua` and `add_script` build the container with `INFO` and `DEPS` derived from the bytecode (`script_meta::derive`). `replace_lua` refuses bytecode that no longer imports one of the script's retail `DEPS` (a dropped load dependency can wedge the world load). `add_script` refuses a duplicate name, expects the chunk compiled with the bare lowercase script name, and builds only the block entry — the caller must also emit the matching ASET row (type 35). `append_lua` is the exception that derives nothing from the old code: it takes the old chunk with `appended` spliced onto its end ([mercs2_luac](mercs2_luac)'s `splice::append_chunk`), keeps the entry's own `INFO` and `DEPS` and adds `appended`'s, because a level script's `import("x", false)` is not read as a dependency and a derived `DEPS` would lose it.
- **A compact ECS container needs a PC `vz.wad`.** Every console `worldentity` is in the compact form (CHDR bit 2): no `schm`, names stored as hashes. `WorldEntity::parse_compact` and `be_to_le::ecs` take the class layouts from the PC bake's `schm` (`ComponentSchemas::from_vz_wad`) and refuse the container without them. The form is read from CHDR alone — a compact `info` is valid UTF-8 often enough that its bytes cannot tell the two apart.
- **Stringdb bodies are little-endian on PC** (`KEYS` / `STRS`, UTF-16LE). A writer built on the big-endian reading produces silent garbage.
- **Hashing non-ASCII names.** `pandemic_hash_m2` folds `&str` bytes; `pandemic_hash_m2_bytes` reproduces the exe exactly over any bytes (each byte sign-extended before the `| 0x20` fold). They agree for ASCII.
- **Texture encoders differ.** `texture_encode` is the port of the encoder that produced working game textures, using `f32` deliberately to stay byte-comparable with the reference; the Workshop's own `texenc` is preview quality. `donor` bakes no encoder choice in — callers pass already-encoded data.
- **Console audio has no XMA decoder.** `be_to_le::audio` decodes PCM and PS3 MP3 in Rust and refuses an XMA or XMA2 clip, naming the codec, so an Xbox 360 wavebank holding them does not convert; the PS3 package is the input whose audio converts. Nothing in `be_to_le` runs an external program.
- **External programs are named by the caller.** `dlc_stfs` runs exactly the `RarExtractor` the caller names (`UnRar` or `Bsdtar` at an explicit path).
- **`atmosphere` is not a WAD chunk.** The world's Lua assembles the sky/HDR look through the named `Graphics.Atmosphere.*` key/value API bracketed by `Begin()`/`End()`; the module models that runtime namespace.
- **Prefer the state machine to `classify`.** `orchestrator::classify` is a heuristic; `parse_state_machine` + `machine_node_enable` in the same module are the engine-accurate path. The node-enable table an entity gets at activation, as retail builds it, is `render_node::activation_enable`: every node starts enabled, the `SWIT` participants are controlled and hidden with their subtrees, and each switch node, last to first, enters `InitState`, whose `Show` / `Hide` / `SetState` commands run from there (a saved destruction state is taken as `PristineState`).
- **`save_write` needs a template.** `write_profile` re-stamps fields over an existing parsed profile, so a real `.profile` supplies the constant bytes it does not model (the save format is written up in the crate's `SAVE_FORMAT.md`).
- **Debug-protocol events never skip a number.** `lua_debug::Sequence` fails on the first missing `seq`, and a position (`At`) is in the host's own line space — the retail game reports the original author's lines, the engine's hosts the decompiled corpus's — resolved through `lua_linemap::LineMap`. A frame is capped at `MAX_FRAME_BYTES`, so line tables go out split across `debug.lines` frames (`lines_frames`).

## Seams

- **Consumed by** almost every crate: the mod-author tools [wad_simulator](wad_simulator), [wad_builder](wad_builder), [mercs2_quartermaster](mercs2_quartermaster), [mercs2_smuggler](mercs2_smuggler), [densify](densify) and [mercs2_workshop](mercs2_workshop) read and write WAD contents through it; [mercs2_engine](mercs2_engine) and its mechanism crates, and [mercs2_mesh](mercs2_mesh), decode assets with it.
- **Porting and extraction** — [dlc_port](dlc_port) builds on `dlc_input` / `dlc_stfs` / `patch_wad` / `be_to_le`; [ucfx_byteswap](ucfx_byteswap) is a re-export shim over `be_to_le`; [havok_extract](havok_extract) and [destruction_extract](destruction_extract) use `havok` and `orchestrator`; [anim_patch](anim_patch) uses `anim::perturb`.
- **Diagnostics** — [mercs2_probe](mercs2_probe) parses containers with it and hosts the probe and forge subcommands built on it. The dependency on [loadprobe](loadprobe) runs the other way: `load_ladder` reads loadprobe's phase table.
- **Runtime** — [mercs2_mod_runtime](mercs2_mod_runtime) (`m2-sdk.dll`) keeps its testable logic here and Rust mods call the DLL through `mod_runtime`; the Lua bridge, profiler and `pmc_bb` ASIs share `keys`, the `*_sites` tables and the profiler formats.
- **Lua debugging** — `lua_debug` is the protocol between the Workshop's Missions debugger and its three hosts ([mercs2_mod_runtime](mercs2_mod_runtime) in the retail game, [mercs2_game](mercs2_game), `mercs2_autoplay`); `lua_linemap` is also exercised by [mercs2_luac](mercs2_luac)'s `line_map_retail` test.
- **Data shared with other crates** — `data/registered_shaders.tsv` (read by `shader_registrations`), the `load-plan.json` types the Quartermaster writes, and the FaceFX archive layout [mercs2_anim](mercs2_anim)'s evaluator reads.

## See also

- [mercs2_mesh](mercs2_mesh), [mercs2_luac](mercs2_luac), [ucfx_byteswap](ucfx_byteswap) — the rest of Formats & Codecs
- [wad_simulator](wad_simulator), [wad_builder](wad_builder), [mercs2_quartermaster](mercs2_quartermaster) — the WAD read/write tools built on this crate
- [havok_extract](havok_extract), [destruction_extract](destruction_extract), [dlc_port](dlc_port), [anim_patch](anim_patch) — extraction and porting paths
- [mercs2_probe](mercs2_probe), [loadprobe](loadprobe) — diagnostics
- [mercs2_mod_runtime](mercs2_mod_runtime) — `m2-sdk.dll`, whose logic lives in the runtime-support modules here
- [Kinds-Models-and-Textures](Kinds-Models-and-Textures), [Kinds-World](Kinds-World), [Kinds-Script](Kinds-Script), [Kinds-Strings-and-Language](Kinds-Strings-and-Language), [Kinds-Animation](Kinds-Animation), [Kinds-Shaders-and-FX](Kinds-Shaders-and-FX), [Kinds-Audio](Kinds-Audio) — the Shipment kinds these codecs serve
- [Architecture](Architecture), [Xbox-to-PC-Porting](Xbox-to-PC-Porting), [Shipment-Authoring](Shipment-Authoring)
