# mercs2_probe

Headless diagnostic, export and investigation toolkit — it interrogates the retail `vz.wad` (and saves, memory captures, and the running game) and prints or emits what is actually there, and never opens a window. It is the workspace's single home for probe / mint / forge / verify tools.

**Kind:** binary-only crate — one multiplexed `mercs2_probe` CLI plus 102 single-purpose bins in `src/bin/`. **Depends on:** [mercs2_engine](mercs2_engine) (the diagnostics live in `mercs2_engine::diag`, plus `wad`/`mesh`/`worldutil`/`asset`), [mercs2_formats](mercs2_formats), [mercs2_core](mercs2_core) (the streaming fold behind `overlays`), [mercs2_luac](mercs2_luac) (`ess-menu-check`), [mercs2_bridge](mercs2_bridge) (`ess-live`), plus `png`, `flate2`, `serde`/`serde_json`, `sha2` and `minidump` (`dump-*`), plus the workspace's exe build catalogue (the `dump-*` v1.0 build check).

## What it is / why it exists

`mercs2_probe` is where diagnostics go instead of cluttering the engine or the format library: the subcommands were carved out of `mercs2_engine`'s `main.rs`, made render-agnostic, and re-exposed here. Each reads its input and prints or emits its analysis, then exits — no renderer, no window, runnable over SSH.

The guiding principle: **`vz.wad` is the oracle.** Nothing in this crate reimplements exe behaviour; it *interrogates the data the exe consumes*. When a format claim needs settling, you point a probe at the retail archive and read back the ground truth. Many bins exist to confirm or falsify one specific documented claim (`indx_dump` was written to falsify a line in `accessory_bone_binding_B.md`; `aset_decode` settles what an ASET row's `packed_block_ref` / `secondary_ref` encode).

Every probe, mint, forge or verify binary in the workspace lives here — never as a `src/bin/` in `mercs2_game` or `mercs2_formats`.

## Where it fits

This is a **Diagnostics & Analysis** crate. It sits downstream of the engine and formats libraries:

- **Depends on** [mercs2_engine](mercs2_engine) for `diag` (the subcommand bodies), `wad` (archive open / block decompress / container extract / `resolve_vz_wad`), `worldutil` (hash parsing, rainbow names, overlay fold), `mesh`, `model`, and `asset::AssetSource`; [mercs2_formats](mercs2_formats) for every format reader and writer; [mercs2_core](mercs2_core) for the `StreamingManager` catalog fold behind `overlays`.
- **Nothing depends on it** — it has no `[lib]`; every entry point is a binary.

It is the interactive sibling of [loadprobe](loadprobe) (which analyses a game *log* after the fact) and a peer of [mercs2_reassemble](mercs2_reassemble) and [anim_patch](anim_patch). Where the mod-authoring tools ([wad_builder](wad_builder), [mercs2_quartermaster](mercs2_quartermaster), [wad_simulator](wad_simulator)) *write* archives, `mercs2_probe` is the instrument you point at one to see what it really contains — and `aset_refcheck` is the gate every patch-WAD build should pass.

## The multiplexed binary

```
mercs2_probe <subcommand> [args] [--wad <path>]
```

Run with no arguments to print the usage summary (exit 2). `vz.wad` resolves through `mercs2_engine::wad::resolve_vz_wad`: `--wad <path>` (the install root, its `data` folder, or the `vz.wad` file), else `$MERCS2_GAME_DIR`, else `$VZ_WAD` (each taking the same three forms), else the Windows-only EA Games registry key `HKLM\SOFTWARE\WOW6432Node\EA Games\Mercenaries 2 World in Flames\Install Dir`.

```bash
# archive census
cargo run -p mercs2_probe -- wad-list
cargo run -p mercs2_probe -- comp-probe
cargo run -p mercs2_probe -- comp-dump HibernationControl

# a model's bone tree, names resolved, CSV alongside
cargo run -p mercs2_probe -- hier --model 0x39AF17DC --csv hier.csv

# pull one container / one block out to disk
cargo run -p mercs2_probe -- extract --model 0x39AF17DC model.bin
cargo run -p mercs2_probe -- dump-block 667 block667.bin

# hunt a hash / a string / a placement across every block
cargo run -p mercs2_probe -- scan-hash 0xA3CD72A7
cargo run -p mercs2_probe -- find-placement villa

# save files: header + decompressed Lua payload, and the vz_state overlay fold
cargo run -p mercs2_probe -- save-dump "/path/to/save0.profile" cash
cargo run -p mercs2_probe -- overlays "/path/to/save0.profile"

# Scaleform movies out of the WADs, then the golden reference set (no WAD needed)
cargo run -p mercs2_probe -- gfx-extract output/gfx_movies --wad <game>/data/vz.wad
cargo run -p mercs2_probe -- gfx-golden output/gfx_movies --md gfx_golden_set.md --json gfx_golden_set.json

# explicit WAD
cargo run -p mercs2_probe -- --wad D:/game/data/vz.wad comp-probe
```

### Subcommands, by purpose

**Archive and block census**

| subcommand | what it does |
|---|---|
| `wad-list` | `diag::wad_list` |
| `block-probe <index>` | `diag::block_probe` |
| `block-grep <needle>` | `diag::block_grep` — greps block **path names**, not contents (use the `block_content_grep` bin for contents) |
| `scan-hash <0xH ...>` / `find-ref <0xH ...>` | `diag::scan_hash` / `diag::find_ref` |
| `extract --model 0xHASH [out.bin]` | `wad::extract_container` → file (default `<HASH>.bin`) |
| `dump-block <index> [out.bin]` | `wad::decompress_block_index` → file (default `block_<index>.bin`) |
| `ucfx-check <blk.bin> [--entry N]` | walk a decompressed block file, report UCFX issues (first 12) and one entry's header words |
| `comp-probe` / `comp-dump [Name]` | reflection-component census / dump (`comp-dump` defaults to `HibernationControl`) |
| `entity-find [0xKEY ...]` | `diag::entity_find` |
| `we-template <name\|0xKEY>...` · `--class <Class>` · `--uses <0xU32>` · `--enums` | the retail `worldentity`, resolved through the WAD stack (patch overlays included): a template's component records, a class's schema (field names through the `rainbow_table` key of `.mercs2-local.toml`) and records, every record holding a value at a 4-aligned offset, or the enum tables |

**Models, meshes and skeletons**

| subcommand | what it does |
|---|---|
| `wad-meshes [--model H]` | `diag::wad_meshes` |
| `hier --model 0xHASH [names.txt] [--csv path]` | HIER bone tree with name resolution, SWIT membership and destruction state per node |
| `bone-census [names.txt] [--csv P] [--wads a.wad,b.wad] [--skeleton-csv P]` | every HIER node in every model, across a WAD stack |

**Animation**

| subcommand | what it does |
|---|---|
| `animdiag` / `animcheck` / `skincheck` `[--model H] [--index I]` | the animation diagnostics |
| `trackmap [--model H] [--index I] [--clip H]` | `diag::trackmap` |
| `anim-table <name\|0xH> [--handle 0xH] [--list <column>]` | an `animationtable` as the loader holds it, resolved through the WAD stack: dims, columns, defaults row and data rows (numbered from 0); `--handle` keeps the data rows whose first column is that value, and `--list <column>` adds the `ASTO` list (`[count][clips]`) each row's cell in that column points at |
| `clip-pose --model H --clip H --bones 0xA,0xB.. --ref 0xR [--frames N]` | a clip posed on a model as the engine poses it: per-frame model-space bone positions and positions in the reference bone's frame (default 9 frames) |

**World, terrain, placements, streaming**

| subcommand | what it does |
|---|---|
| `c3-meta [out.ndjson]` | `diag::c3_meta` (default `c3_meta.ndjson`) |
| `placement-hashes [out.json]` | `diag::placement_hashes` (default `placement_hashes.json`) |
| `export-c3-obj <outdir>` | `diag::export_c3_obj` |
| `terrainmesh-probe [block]` | `diag::terrainmesh_probe` |
| `terrain-probe` / `terrain-consumer` | `diag::terrain_probe` / `diag::terrain_consumer_scan` |
| `placement-probe` / `placement-names` | `diag::placement_probe` / `diag::placement_names` |
| `world-index` / `stream-probe` | `diag::world_index_probe` / `diag::stream_probe` |
| `find-placement <name-substring>` | scans blocks `0..6000`, prints every placement whose name matches |
| `veg-census <out.json>` | understory coverage; writes the vegetation tag-set JSON |
| `tree-census <out.json>` | c3-cell canopy trees; writes the per-instance list JSON |

**Saves**

| subcommand | what it does |
|---|---|
| `save-dump <profile> [grep-needle]` | parsed `.profile` header (character `0x4D`, upgrade `0x4F`, unlocked costumes `0x24A`, `0x24B`, flags `0x4C`, the raw `header[0x240..0x260]`) + the decompressed SaveSingleton Lua payload, optionally filtered |
| `overlays <profile>` | resolves a save's active `vz_state` layers to blocks and folds them, on top of `layers_static`, through the real streaming catalog: placed entities from `layers_static` and from the overlays, how many have a model, and the overlays ranked by entities added |

**UI movies (no WAD for `gfx-golden`)**

| subcommand | what it does |
|---|---|
| `gfx-extract <outdir>` | every `cfx_pack` movie of `--wad`, verbatim |
| `gfx-golden <movies_dir> --md <report.md> --json <index.json>` | inventories extracted movies into the GFx golden reference set (for each SWF/GFx feature, the shipping movie that demonstrates it) |

**Live game and Lua frameworks (no WAD)**

| subcommand | what it does |
|---|---|
| `ess-live [--addr host:port] [--menu <path>] [--spawn <template>] [--spawn-dist <m>]` | checks the Ess Lua framework (and a menu built on it) on the **running** game through the lua-bridge REPL (default `127.0.0.1:27050`): each check is one Lua chunk whose reply is parsed and judged. Exit 0 only when every check passes; 2 when the bridge is unreachable. |
| `ess-menu-check --ess <Ess.lua> <menu.lua> [...]` | runs Ess and menu scripts headless on the game's exact Lua 5.1 ([mercs2_luac](mercs2_luac)) with the engine stubbed; activates every menu entry through Ess's own key path and toggles the menu. Any access to an un-stubbed global is recorded and fails, even inside Ess's own `pcall`. |

**Retail memory captures (no WAD)**

| subcommand | what it does |
|---|---|
| `dump-read <capture> <0xVA> [len]` | hex dump of retail memory (default 0x40 bytes) |
| `dump-chain <capture> <0xVA> <0xOFF>...` | follows `[[VA]+o0]+o1…` (the last offset is added, not read) |
| `dump-find <capture> <0xU32>...` | every 4-aligned captured address holding one of the values |
| `dump-find-vec3 <capture> <x> <y> <z> [--tol T]` | every 4-aligned address where three consecutive f32 lie within T (default 0.0005) |
| `dump-containers <capture>` | all 334 live component containers: name, class, type id, live count, stride |
| `dump-pool <capture> <name\|0xVA> [--key 0xK] [--bytes N] [--limit N]` | one container's live records: key, address, bytes |
| `dump-hibernation <capture>` | the hibernation grid (`0x0179C7B0`), its rows read through each SceneObject's block index: prints the row count and grid scale, each viewer's position and whether it is local, and how many rows are awake (mask set) |
| `dump-spawnlists <capture>` | the runtime unit lists the game built from `PopulationList` data (`0x016E51F0`): each list's key, entry count, weight total, and units with weights in stored order |

`<capture>` is a capture folder (`<build>/<state>/` with `process.dmp`, `SHA256SUMS.txt`, `capture.log`) or a `<yyyymmdd>_<label>.dmp` listed in a sibling `MANIFEST.md`. The `dump-*` commands refuse a dump whose bytes do not match the recorded sha256, a folder capture whose exe is not a catalogued v1.0 build, and any dump whose own image fails the v1.0 code-byte test — only v1.0 shares the Ghidra decomp's addresses. An address the capture did not hold is an error, never zeros.

**Exit codes.** Most usage errors exit 2 (`find-placement` with no substring instead prints `find-placement failed: usage: …` and exits 1, as does a missing `vz.wad`); a failing diagnostic prints `<cmd> failed: …` and exits 1. `block-grep`, `scan-hash`, `find-ref`, `block-probe` and `placement-names` print their findings and do not report failure through the exit code.

## The bins (`src/bin/`)

Run each with `cargo run -p mercs2_probe --bin <name> -- …`. Most model probes take a **model name** (hashed with `pandemic_hash_m2`) or a `0xHASH` positionally; tools that read or write files take paths. How each finds `vz.wad` varies: 45 resolve it through `wad::resolve_vz_wad` (a `--wad` value where the bin takes one, else `$MERCS2_GAME_DIR` / `$VZ_WAD`, then the registry key), some read the `vz_wad` / `rainbow_table` / `java_binary` / `unluac_jar` keys of the repo's `.mercs2-local.toml`, and the rest take the WAD path as an argument.

```bash
cargo run -p mercs2_probe --bin aset_refcheck -- out/vz-patch.wad      # exit 1 on any dangling LOD rung
cargo run -p mercs2_probe --bin stringdb_dump -- --wad <game>/data/shell.wad --filter english --out strings.tsv
cargo run -p mercs2_probe --bin sm_dump       -- ch_veh_tank_ztz98
cargo run -p mercs2_probe --bin charanim                               # defaults to pmc_hum_mattias_v3
cargo run -p mercs2_probe --bin model_namer   -- --emit fragment.json
```

**Archive integrity, ASET and patch WADs**

| bin | purpose |
|---|---|
| `aset_refcheck <wad>...` | Verify every ASET row's LOD block references (`_P000`–`_P003`) resolve inside the WAD's own block table; exit 1 on any violation. Gate every patch-WAD build with it. |
| `heal_lod_rungs <patch.wad> <base.wad> <out.wad>` | Repair a patch WAD's dangling LOD rungs by carrying the referenced base blocks in (non-lossy, unlike sentinelling them). |
| `aset_closure <base.wad> <seed_block>...` | How many base blocks a patch must carry to keep every LOD chain it claims intact. |
| `aset_probe` | Every ASET row a name-hash owns, plus a census of model hashes striped across multiple blocks. |
| `aset_decode` | Settles what `secondary_ref` / `packed_block_ref` encode. |
| `wad_dupes --wad <wad>... [--out tsv]` | Cross-WAD / intra-WAD duplicate ASET inventory with byte-level payload comparison, in mount order. |
| `block_content_grep` | Greps the **decompressed contents** of every block. |
| `block_magic_census <wad>...` | Tallies the first four bytes of every INDX block per WAD, with stored-vs-compressed page counts. |
| `guidmap_decode <vz.wad>` | Read-only structural map of the guidmap CHDR body. |
| `lc_merge --overlay <qm.wad> --into <live.wad> --out <merged.wad>` | Merge a Quartermaster overlay's blocks into a live `vz-patch.wad` (last-wins). |
| `wad_fold_globals <vz.wad> <dlc01.wad> <out>` | Build a `dlc01-patch.wad` supplying the base global container blocks the DLC arena needs. |
| `docaudit <ffcs\|layers\|census\|vzstate\|hash> [wad]` | Measures the numeric claims of two format docs against retail `vz.wad`. |

**Model assembly and LOD**

| bin | purpose |
|---|---|
| `lod_chunks` | Which chunks each LOD rung of a model contains. |
| `lodchain_probe` | Verifies `wad::extract_model_lods`: the real LOD chain and the finest rung's pristine vs destroyed draw. |
| `model_blocks` | Whether a model's geometry is spread across blocks the way a texture's mips are. |
| `segm_join` | Resolves each rung's INDX against the resident SEGM (the master segment table for the chain). |
| `assembly_probe` / `assembly_check` | Disassembles the mesh assembly; acceptance test for `mercs2_engine::model::Model` across rungs × {intact, wrecked}. |
| `overlap_probe` / `stray_probe` | Whether two rungs draw the same node at one tier; segments whose mask belongs to a neighbouring band. |
| `viewstate_probe` | Sweeps every candidate `view_state` and reports what clause 2 + clause 3 draw. |
| `header_diff` | Dumps the 72-byte model header across models to hunt the on-disk `minLOD`. |
| `rigid_probe` | Rigid (MESH) vs skinned (SKIN) meshes per rung, with the bone each binds to. |
| `drawgate_scan` / `group_drawn` | How many retail groups a PRMT draw-count filter would drop; which groups the engine actually draws. |

**Node binding** (which HIER node places which mesh)

| bin | purpose |
|---|---|
| `indx_dump` / `segm_probe2` | Raw INDX rows; all raw SEGM records `{i16 node, u8 seg_id, u8 mask}`. |
| `segfix_probe` / `place_probe` / `node_witness` | Compare `SEGM[INDX[i]]` against `SEGM[i]` and against the HIER node whose own bbox matches the mesh. |
| `hier_dump` / `hier_chain` / `bonepos` | Every HIER node with world position; one node's parent chain; a bone's parent chain from a block's skeleton. |

**Destruction and draw gate**

| bin | purpose |
|---|---|
| `sm_dump` | A model's destruction state machine in readable form, states named from the cracked vocabulary. |
| `gate_probe` | Per draw group, everything the three-clause draw gate tests. |
| `govern_probe` | What the destruction machine does not govern (e.g. on a tank). |
| `seedcmp` | Compares the two `NodeSeed` variants across real models at each health band, through the full LOD chain. |
| `mesh_probe` | A container's SEGM/SWIT/STAT draw-group state machinery. |

**Characters: rig and skinning**

| bin | purpose |
|---|---|
| `bindtrans` / `stretchrig` | Whether clips carry bone lengths; lengthen a character's leg bones to settle it in game. |
| `bind_witness` / `rotcheck` | Which bind pose geometry was authored against; whether a donor exposes bind orientations. |
| `skin_census` / `skin_reconstruct` / `xfer_selftest` | Skinning coarseness; engine-exact skinning of a shipped block under a synthetic bend; weight-transfer quality against the donor's ground truth. |
| `arm_profile` / `bind_outliers` / `stretch_scan` / `region_bones` / `limb_girth` | Weight hand-off along an arm; vertices bound to distant bones; stretch-prone vertices; per-region bone influence; limb girth along the bone axis. |
| `regen_automap_fixture <rig.json> <out.json>` | Regenerate an automap parity fixture from the current classifier. |

**Export and authoring prep**

| bin | purpose |
|---|---|
| `char_export` | Export a rigged character + all its animation clips to glTF 2.0 (`.glb`). |
| `pose_export <block.bin> <out.obj> [--pose N] [--amp DEG]` / `block_obj` | A model's drawn geometry as OBJ, optionally posed; a block's skinned mesh as OBJ. |
| `mesh_prep` | Turn a high-poly OBJ into a game-ready rigid GLB for the `add_model` path. |
| `tex_build <model.glb> <image-index> <name> <out.ucfx> [--size N] [--kind diffuse\|normal\|specular]` | Build a texture asset from a glTF's embedded atlas. |

**Animation**

| bin | purpose |
|---|---|
| `action_table_probe` | Dumps the base-game ActionTable and cross-references its AnimationHandles against character animgroups. |
| `charanim` | What a character gives an animation export: skinning + clips. |
| `clipbind` / `clipbones` | A clip's `trnm` track→bone binding; which clips drive given bones. |
| `swim_clip_probe` | Finds swimming clips through the real ActionTable + AnimationLookup. |
| `humanstate_probe` | Locates and dumps every HumanStateTable asset. |

**Textures, materials, FX, lights**

| bin | purpose |
|---|---|
| `tex_dump <0xHASH> <out_dir>` | Decode a model's diffuse textures (resident and hi-res) to BMP. |
| `texcmp` | A model's textures resident vs hi-res. |
| `tex_users` / `tex_orphans` | Every model whose `MTRL` cites a texture (`--unnamed-models`, `--all`, `--raw-all`); every texture no `MTRL` of any loader cites. Names come from `docs/data/aset_names.csv` under the `notes_docs_dir` key. |
| `mtrl_probe` | Each MTRL material's flags, preamble floats and texture hashes. |
| `fx_probe` | The PMC interior's `global_particle_*` placements and each effect's typed tree. |
| `light_probe` / `light_type_probe` | LightObject harvest near the PMC villa spawn; `LightObject.light_type` and its cone/spot parameters. |

**Templates and naming**

| bin | purpose |
|---|---|
| `model_namer [--emit fragment.json]` | Names an unnamed model from the textures it uses; can emit a rainbow-table fragment. |
| `kit_templates` | The world templates that wear a model and, for a kit, which outfits each can show (`--components`, `--profiles`, `--all-kits`). |
| `veh_template_probe` | Decodes a retail boat vehicle template on disk. |
| `landingcraft_mint <overlay.wad> <out.wad> [vz.wad]` | Mint a novel static-prop spawn template into the worldentity resident singleton. |
| `worldentity_template_block <vz.wad> <out.wetb> [--donor 0xH] [--name N] [--model 0xH]` | Author a minimal standalone worldentity COMP block carrying one new spawn template, for `m2-sdk`'s post-load replay. |

**Collision (PHY2 / MOPP)**

| bin | purpose |
|---|---|
| `mopp_swap --out <DIR> [--block N \| --body FILE] [--identity\|--return-all\|--empty\|--spatial]` | Replace a cell's baked `hkpMoppCode` with a freshly compiled MOPP and prove it offline (re-parse, re-decode, sha256). |
| `mopp_overlay_forge` | Wrap a MOPP-swapped PHY2 cell in a `vz-patch.wad` overlay that overrides exactly that block. |
| `lc_verify` | Offline gate for a `follow_geometry` collision overlay against the built WAD. |
| `phy2_census` / `segm_collision_census` / `segm_collision_analyze` | Per-container collision census; WAD-wide census of how collision shapes bind to SEGM, and its analysis. |
| `meshobj_dump` / `pool_locate` / `wrapper_dump` / `wrapper_reverse` / `wrapper_shaperef` | `WpMeshShape16` objects and fixups; vertex-pool location; the PHY2 trailing engine wrapper, byte by byte and per-leaf record. |

**Lua and scripts**

| bin | purpose |
|---|---|
| `script_meta_report <wad>...` | Compares every script container's stored INFO/DEPS with what `mercs2_formats::script_meta::derive` computes; exit 0 only when all match. |
| `script_info_forge <in.wad> <out.wad> <script>=<u16>...` | Set the INFO globals count of named scripts in a patch WAD, for live tests of that field. |
| `lua_chunk_scan` | Census of every Lua 5.1 chunk in every block of a WAD (PC or console). |
| `lua_structural_dump` | Canonical JSON structural signature of a Lua 5.1 bytecode file, comparable across PC / Xbox / PS3 encodings. |
| `lua_trace_filter` | Filters the `lua_trace.ndjson` written by the `lua_trace_asi` mod. |

**Strings**

| bin | purpose |
|---|---|
| `stringdb_dump --wad <wad> [--filter <path-substr>] [--out <tsv>]` | Every localized string out of a WAD's `stringdb` containers. |
| `stringdb_roundtrip --wad <wad> [--filter <path-substr>]` | Rebuilds each retail stringdb with no edits and requires identical bytes. |

**Saves**

| bin | purpose |
|---|---|
| `save_inspect <profile>...` | Structured facts from a `.profile`'s Lua AST (`mercs2_formats::save_lua`). |
| `save_rollback <in.profile> <out.profile>` | Trim a `.profile` back to just before Act 2. |

**Console ports (PS3 / Xbox 360)**

| bin | purpose |
|---|---|
| `ps3_dlc_reject_classify` | Classify every PS3 SCFF block `convert_block` rejects. |
| `ps3_native_converge` / `ps3_native_dumpdiff` | Compare PS3→PC against Xbox-DOH→PC output for matching blocks; dump one pair side by side. |
| `ps3_decl_census` / `ps3_decl_dump` / `ps3_xbox_decl_pair` | Census, dump, and Xbox pairing of PS3 `decl` bodies. |

**Water**

| bin | purpose |
|---|---|
| `watermap_probe` | Resolves the `watr` singleton through the asset layer and reports grid, world extent, wet/dry census, waterline range and the Layer 0 × Layer 1 cross-tab. |

### Retail tests

`cargo test -p mercs2_probe --features retail` builds four game-gated probes (`audio_wad_probe`, `hardpoint_probe`, `spawn_marker_probe`, `watermap_wad_probe`) that read the retail `vz.wad` named by the repo's `.mercs2-local.toml`; the `dump-*` tests read its `memory_dumps_dir` key. The `dump-spawnlists` test checks every captured runtime unit list against the list `mercs2_formats::unit_list` builds from the shipped `PopulationList` data; the `dump-hibernation` tests check the captured grid rows against `mercs2_core::hibernation` and the engine's placed-entity catalog, and the live node-enable tables against `mercs2_formats::render_node::activation_enable`.

## Key concepts / gotchas

- **`--help` needs a WAD.** The multiplexed binary resolves `vz.wad` before it matches `-h`/`--help`/`help`, so with no resolvable WAD those print the "no vz.wad found" error and exit 1. Run it with no arguments to see the usage summary without a WAD. The subcommands that need no WAD (`ess-live`, `ess-menu-check`, `gfx-golden`, `dump-*`) are dispatched before resolution.
- **Flags are positional-value pairs.** `flag_val` reads the token *immediately after* the flag; a value that itself starts with `--` is rejected. `first_positional` skips `--wad`, `--wads`, `--model`, `--index`, `--clip`, `--csv`, `--skeleton-csv`, `--md`, `--json` and their values.
- **`block-grep` is not a content search.** It walks block path names; a string that only exists inside a block reports "0 blocks match". Use the `block_content_grep` bin.
- **`aset_probe` exists because `extract_container` resolves only one ASET row** (primary, else any) and slices one span from one block. If an asset's rows span several blocks, that call returns a *fragment, not the asset*.
- **`model_namer` never asks "is this hash anywhere in ASET".** 32-bit `pandemic_hash_m2` collides freely, so a global lookup would fabricate names. It only tests whether a candidate generated from *this model's own materials* hashes to *this model's* hash.
- **`hier` name resolution is rainbow-table first** (the `rainbow_table` key of `.mercs2-local.toml`), **then an optional plain-text candidate file** (one string per line, accepted only if its hash is in this model's HIER). Unresolved nodes print `?`.
- **`find-placement` brute-scans blocks `0..6000`** and stops at the 97th consecutive block that fails to decompress (`miss > 96`), once at least one block has decompressed.
- **`tex_dump` writes uncompressed BMP on purpose** (no extra deps) and lives in its own binary so it isn't locked by a running game.
- **`watermap_probe`'s Layer 0 × Layer 1 cross-tab is a regression guard on the 44-byte `watr` header.** Read the header as 36 bytes and two header floats get consumed as height samples, sliding the whole field two cells against the wet mask — nothing errors, and ~4,681 shoreline cells silently land on the wrong side of the waterline. A cell is wet **iff** its height is not the dry sentinel; the misalignment rows must read `0`. The singleton only resolves via `AssetSource::extract_singleton` — `pandemic_hash_m2("watermap")` is the TYPE hash, never an asset name.
- **Measure destruction through the full LOD chain.** A vehicle's resident block is its far-LOD proxy; per-health counts taken from it alone describe the coarse stand-in, not what the engine draws. `seedcmp` and `govern_probe` load the chain (`Model::load`).

## See also

- [loadprobe](loadprobe) — the log-side counterpart: quantifies how far a game boot got from `pmc_blackbox.log`.
- [mercs2_reassemble](mercs2_reassemble), [anim_patch](anim_patch) — sibling Diagnostics & Analysis tools.
- [mercs2_engine](mercs2_engine) — home of `diag`, `wad`, `worldutil`; most subcommands are thin wrappers over it.
- [mercs2_formats](mercs2_formats) — the format readers and writers the probes read through.
- [mercs2_bridge](mercs2_bridge) — the live REPL `ess-live` drives.
- [mercs2_destruction](mercs2_destruction) — the state machine `sm_dump` / `gate_probe` / `seedcmp` interrogate.
- [Architecture](Architecture), [Getting-Started](Getting-Started).
