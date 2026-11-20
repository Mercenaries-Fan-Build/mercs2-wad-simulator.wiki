# mercs2_probe

Headless diagnostic, export and investigation toolkit — it interrogates the retail `vz.wad` (and console archives, saves, memory captures, profiler sessions and the running game) and prints or emits what is actually there, and never opens a window. It is the workspace's single home for probe / mint / forge / verify tools.

**Kind:** binary-only crate — one multiplexed `mercs2_probe` CLI plus single-purpose bins in `src/bin/`. **Depends on:** [mercs2_engine](mercs2_engine) (the diagnostics live in `mercs2_engine::diag`, plus `wad`/`mesh`/`worldutil`/`asset`), [mercs2_formats](mercs2_formats), [mercs2_core](mercs2_core) (the streaming fold behind `overlays`), [mercs2_luac](mercs2_luac) (`ess-menu-check`), [mercs2_bridge](mercs2_bridge) (`ess-live`, `lua-debug`), [mercs2_exemap](mercs2_exemap) (`prof-samples`, and the `dump-*` v1.0 build check), [mercs2_quartermaster](mercs2_quartermaster) (`qm_cycle_gate`, `template_form`), [mercs2_bink](mercs2_bink) (`bink-*`), plus `png`, `flate2`, `glam`, `serde`/`serde_json`, `sha2`, `rayon` (`clip-names`), `minidump` (`dump-*`) and `unicorn-engine` (`splice-emulate`).

## What it is / why it exists

`mercs2_probe` is where diagnostics go instead of cluttering the engine or the format library. Each subcommand and bin reads its input and prints or emits its analysis, then exits — no renderer, no window, runnable over SSH.

The guiding principle: **the shipped data is the oracle.** Nothing in this crate reimplements exe behaviour; it *interrogates the data the exe consumes* (and, for the `dump-*` commands, the memory the exe built). When a format claim needs settling, you point a probe at the retail archive or a capture and read back the ground truth. Many bins exist to confirm or falsify one specific documented claim (`aset_decode` settles what an ASET row's `packed_block_ref` / `secondary_ref` encode).

Every probe, mint, forge or verify binary in the workspace lives here — never as a `src/bin/` in `mercs2_game` or `mercs2_formats`.

## Where it fits

This is a **Diagnostics & Analysis** crate. It sits downstream of the engine and formats libraries:

- **Depends on** [mercs2_engine](mercs2_engine) for `diag` (the subcommand bodies), `wad` (archive open / block decompress / container extract / `resolve_vz_wad`), `worldutil` (hash parsing, rainbow names, overlay fold), `mesh`, `model`, and `asset::AssetSource`; [mercs2_formats](mercs2_formats) for every format reader and writer; [mercs2_core](mercs2_core) for the `StreamingManager` catalog fold behind `overlays`; [mercs2_exemap](mercs2_exemap) for the build catalogue and Ghidra exports.
- **Nothing depends on it** — it has no `[lib]`; every entry point is a binary.

It is the interactive sibling of [loadprobe](loadprobe) (which analyses a game *log* after the fact) and a peer of [mercs2_reassemble](mercs2_reassemble), [mercs2_exemap](mercs2_exemap), [mercs2_autoplay](mercs2_autoplay) and [anim_patch](anim_patch). Where the mod-authoring tools ([wad_builder](wad_builder), [mercs2_quartermaster](mercs2_quartermaster), [wad_simulator](wad_simulator)) *write* archives, `mercs2_probe` is the instrument you point at one to see what it really contains — and `aset_refcheck` is the gate every patch-WAD build should pass.

## The multiplexed binary

```
mercs2_probe <subcommand> [args] [--wad <path>]
```

The package has many binaries and no `default-run`, so `cargo run` needs `--bin mercs2_probe` (`cargo run -p mercs2_probe --bin mercs2_probe -- <subcommand> …`); without it Cargo refuses with "could not determine which binary to run". Run with no arguments to print the usage summary (exit 2). The subcommands fall into three dispatch tiers (`src/main.rs`), and the tier decides whether `--wad` means anything:

1. **Explicit inputs** — every input is a path argument (a console archive, a PC WAD, a capture, a movie, a profile session). Dispatched before `vz.wad` is resolved; `--wad` is ignored, and no install is needed.
2. **Standalone tools** — each parses the arguments after its name itself and opens its own inputs; `--wad` does not apply.
3. **Resolved `vz.wad`** — everything else. `vz.wad` resolves through `mercs2_engine::wad::resolve_vz_wad`: `--wad <path>` (the install root, its `data` folder, or the `vz.wad` file), else `$MERCS2_GAME_DIR`, else `$VZ_WAD` (each taking the same three forms), else the Windows-only EA Games registry key `HKLM\SOFTWARE\WOW6432Node\EA Games\Mercenaries 2 World in Flames\Install Dir`.

```bash
# archive census
cargo run -p mercs2_probe --bin mercs2_probe -- wad-list
cargo run -p mercs2_probe --bin mercs2_probe -- comp-probe
cargo run -p mercs2_probe --bin mercs2_probe -- comp-dump HibernationControl

# a model's bone tree, names resolved, CSV alongside
cargo run -p mercs2_probe --bin mercs2_probe -- hier --model 0x39AF17DC --csv hier.csv

# pull one container / one block out to disk
cargo run -p mercs2_probe --bin mercs2_probe -- extract --model 0x39AF17DC model.bin
cargo run -p mercs2_probe --bin mercs2_probe -- dump-block 667 block667.bin

# hunt a hash / a string / a placement across every block
cargo run -p mercs2_probe --bin mercs2_probe -- scan-hash 0xA3CD72A7
cargo run -p mercs2_probe --bin mercs2_probe -- find-placement villa

# save files: header + decompressed Lua payload, and the vz_state overlay fold
cargo run -p mercs2_probe --bin mercs2_probe -- save-dump "/path/to/save0.profile" cash
cargo run -p mercs2_probe --bin mercs2_probe -- overlays "/path/to/save0.profile"

# Scaleform movies out of the WADs, then the golden reference set (no WAD needed)
cargo run -p mercs2_probe --bin mercs2_probe -- gfx-extract output/gfx_movies --wad <game>/data/vz.wad
cargo run -p mercs2_probe --bin mercs2_probe -- gfx-golden output/gfx_movies --md gfx_golden_set.md --json gfx_golden_set.json

# explicit WAD
cargo run -p mercs2_probe --bin mercs2_probe -- --wad D:/game/data/vz.wad comp-probe
```

### Subcommands, by purpose

Each group names its tier; "resolved" means tier 3.

**Archive and block census** (resolved)

| subcommand | what it does |
|---|---|
| `wad-list` | `diag::wad_list` |
| `block-probe <index>` | `diag::block_probe` |
| `block-grep <needle>` | `diag::block_grep` — greps block **path names**, not contents (use the `block_content_grep` bin for contents) |
| `scan-hash <0xH ...>` / `find-ref <0xH ...>` | `diag::scan_hash` / `diag::find_ref` |
| `extract --model 0xHASH [--type 0xT] [out.bin]` | `wad::extract_container` → file (default `<HASH>.bin`); with `--type`, `wad::extract_container_typed` reads the chunk of that CHDR type instead of the model (a character's model and its `facefxactor` share a name) |
| `dump-block <index> [out.bin]` | `wad::decompress_block_index` → file (default `block_<index>.bin`) |
| `ucfx-check <blk.bin> [--entry N]` | walk a decompressed block file, report UCFX issues (first 12) and one entry's header words |
| `comp-probe` / `comp-dump [Name]` | reflection-component census / dump (`comp-dump` defaults to `HibernationControl`) |
| `entity-find [0xKEY ...]` | `diag::entity_find` |
| `we-template <name\|0xKEY>...` · `--class <Class>` · `--uses <0xU32>` · `--enums` | the retail `worldentity`, resolved through the WAD stack (patch overlays included): a template's component records, a class's schema (field names through the `rainbow_table` key of `.mercs2-local.toml`) and records, every record holding a value at a 4-aligned offset, or the enum tables |

**Models, meshes and skeletons** (resolved)

| subcommand | what it does |
|---|---|
| `wad-meshes [--model H]` | `diag::wad_meshes` |
| `hier --model 0xHASH [names.txt] [--csv path]` | HIER bone tree with name resolution, SWIT membership and destruction state per node |
| `bone-census [names.txt] [--csv P] [--wads a.wad,b.wad] [--skeleton-csv P]` | every HIER node in every model, across a WAD stack; animgroup `trnm` bindings mark animated nodes |

**Animation and FaceFX** (resolved)

| subcommand | what it does |
|---|---|
| `animdiag` / `animcheck` / `skincheck` `[--model H] [--index I]` | the animation diagnostics |
| `trackmap [--model H] [--index I] [--clip H]` | `diag::trackmap` |
| `anim-table <name\|0xH> [--handle 0xH] [--list <column>]` | an `animationtable` as the loader holds it, resolved through the WAD stack: dims, columns, defaults row and data rows (numbered from 0); `--handle` keeps the data rows whose first column is that value, and `--list <column>` adds the `ASTO` list (`[count][clips]`) each row's cell in that column points at |
| `clip-pose --model H --clip H --bones 0xA,0xB.. --ref 0xR [--frames N]` | a clip posed on a model as the engine poses it: per-frame model-space bone positions and positions in the reference bone's frame (default 9 frames) |
| `clip-names <review.tsv>` | proposes names for AnimationLookup clips from the rows that list them (character, equipment, stance, action) and writes a review file; it merges nothing. Words come from the animation tables, the named clips, and the `rainbow_table`, `notes_docs_dir` (`data/aset_discovered_names.json`) and `jul08_strings` keys of `.mercs2-local.toml`. Each proposal carries its expected chance-match count |
| `facefx <name\|0xH>` · `--all` | a FaceFX actor and anim set of that name (face bones, face-graph nodes, anims and curves); `--all` reads every FaceFX container of every mounted WAD, prints the census, and fails when any container fails |

**World, terrain, placements and layers** (resolved)

| subcommand | what it does |
|---|---|
| `c3-meta [out.ndjson]` | `diag::c3_meta` (default `c3_meta.ndjson`) |
| `placement-hashes [out.json]` | `diag::placement_hashes` (default `placement_hashes.json`) |
| `export-c3-obj <outdir>` | `diag::export_c3_obj` |
| `terrainmesh-probe [block]` | `diag::terrainmesh_probe` |
| `terrain-probe` / `terrain-consumer` | `diag::terrain_probe` / `diag::terrain_consumer_scan` |
| `terrain-cell <0xH> [--at <cx> <cz> <x> <z>]` | one hi-res terrain cell as `mercs2_formats::terrainmesh` reads it: its materials and, with `--at`, every draw group of the patch holding the point, with each group's vertex stream and `PRMT` records |
| `placement-probe` / `placement-names` | `diag::placement_probe` / `diag::placement_names` |
| `world-index` / `stream-probe` | `diag::world_index_probe` / `diag::stream_probe` |
| `find-placement <name-substring>` | scans blocks `0..6000`, prints every placement whose name matches |
| `veg-census <out.json>` | understory coverage; writes the vegetation tag-set JSON |
| `tree-census <out.json>` | c3-cell canopy trees; writes the per-instance list JSON |
| `layer <name\|0xH> [--overlay <wad>]` | a placement layer's entities: key, name, template, model and component classes |
| `layer --all` | every layer read; how many entities draw a model and which classes the rest carry; fails when a layer does not read |
| `layer --near <x> <z> <radius>` | every placed entity of every layer within the radius of the XZ point, nearest first |
| `layer --catalog <out.tsv> [--also <archive,archive>] [--overlay <wad>]` | one row per layer of the mounted stack (archive, block path, entities, models, link children, class counts); `--overlay` mounts a level such as the DLC above the base |
| `layer --frames <capture>` / `layer --loaded <capture>` | placed `Transform`s (and `PhysicalLink` children through their parent chain) against a v1.0 capture's live SceneObject positions / which layers a capture holds, as `live/placed` |
| `foliage` | every tree species of the `foliage` chunk: template, atlas, range, billboard words, textures, leaf flags |
| `foliage-check <capture>` | every tree entity a capture holds, against the decoded foliage chunk |

**Saves** (resolved)

| subcommand | what it does |
|---|---|
| `save-dump <profile> [grep-needle]` | parsed `.profile` header (character `0x4D`, costume `0x4F`, unlocked costumes `0x24A`, `0x24B`, flags `0x4C`, the raw `header[0x240..0x260]`) + the decompressed SaveSingleton Lua payload, optionally filtered |
| `overlays <profile>` | resolves a save's active `vz_state` layers to blocks and folds them, on top of `layers_static`, through the real streaming catalog: placed entities from `layers_static` and from the overlays, how many have a model, and the overlays ranked by entities added |
| `stockpile-restore <profile> --expect restored\|dropped` | runs the `--wad`'s `wifpmcinterior` script in the game's exact Lua 5.1.5 VM on the save's HQ stockpile mark (BUG-015, `docs/fixpack/bug_register.md`) and judges whether every category is shown at its saved mark or at the live 0 |

**UI movies and Bink video** (explicit paths, except `gfx-extract`, which is resolved)

| subcommand | what it does |
|---|---|
| `gfx-extract <outdir>` | every `cfx_pack` movie of `--wad`, verbatim |
| `gfx-golden <movies_dir> --md <report.md> --json <index.json>` | inventories extracted movies into the GFx golden reference set (for each SWF/GFx feature, the shipping movie that demonstrates it); a movie that does not parse fails the run |
| `gfx-decode <movies_dir>` | decodes every movie's definitions; any failure fails the run |
| `gfx-run <movies_dir> <frames>` | plays every movie; reports script failures and the library calls the scripts reached for that do not exist |
| `gfx-render <movie.gfx> <frames> <out.png> [--fonts <font.gfx>] [--goto <label>] <images.wad>...` | plays a movie and writes its last frame; images come from the WADs |
| `gfx-shell <out.png> <width>x<height> [step]... <wad>...` | boots the shipped shell headless and walks it at 60 frames a second; steps are `wait:<frames>`, `down:<button>`, `up:<button>`, `mouse:<x>,<y>,<buttons>`, `call:<name>`, `key:<id>`, `pad:<vendor>,<product>,<name>`, `held:<input>,...`, `get:<path>`; WADs are listed last mounted first |
| `gfx-actions <movie.gfx> <out.txt>` / `gfx-tags <movie.gfx> <out.txt>` | a movie's ActionScript as text / its display lists per frame (places, removes, scripts, labels) |
| `gfx-swap-constant <in.gfx> <out.gfx> <from> <to> <target>...` | replaces one `ConstantPool` string in each named action block (`root:<frame>` or `sprite:<id>:<frame>`) with `mercs2_formats::gfx_actions::swap_constant`; the written movie must decode |
| `gfx-patch-actions <in.gfx> <out.gfx> <patches.tsv>` | finds and replaces whole actions in named action blocks, remapping branches and function sizes (`gfx_actions::patch_actions`); the written movie must decode |
| `retail-movies <out.tsv> <wad>...` | one row per (movie, WAD) for every `cfx_pack` movie the given WADs ship: name hash, rainbow name or `-`, WAD file name — the table qm routes `add_movie` with. Read from the ASET tables; a `-patch.wad` is refused |
| `bink-audio <movie.bik> <track> <out.s16> [<other.s16>]` | decodes one audio track to 16-bit PCM; given another decode, says how far apart they are |
| `bink-video <movie.bik> <frames> <reference.yuv>` | decodes the first frames and compares Y, U, V with a raw `yuv420p` decode; fails when any plane differs |
| `bink-frame <movie.bik> <frame> <out.png>` | one frame as the game's movie widget converts it, with mean decode and conversion times |

**Live game and Lua frameworks**

| subcommand | what it does |
|---|---|
| `ess-live [--addr host:port] [--menu <path>] [--spawn <template>] [--spawn-dist <m>]` | (explicit; no WAD) checks the Ess Lua framework (and a menu built on it) on the **running** game through the lua-bridge REPL (default `127.0.0.1:27050`): each check is one Lua chunk whose reply is parsed and judged. Exit 0 only when every check passes; 2 when the bridge is unreachable. |
| `ess-menu-check --ess <Ess.lua> <menu.lua> [...]` | (explicit; no WAD) runs Ess and menu scripts headless on the game's exact Lua 5.1 ([mercs2_luac](mercs2_luac)) with the engine stubbed; activates every menu entry through Ess's own key path and toggles the menu. Any access to an un-stubbed global is recorded and fails, even inside Ess's own `pcall`. |
| `lua-debug [--addr host:port] [--module <name> [--bank resident\|vz\|shell] [--line <corpus line>]...] [--engine <binding>]... [--then continue\|wait\|disconnect] [--repl] [--seconds S]` · `--bindings` | (resolved: line tables come from the WAD) drives the Workshop Missions debugger's protocol (`mercs2_formats::lua_debug`, client `mercs2_bridge::debug`) against a live host on the bridge port and prints every debug frame as one JSON line. With no `--line` it records which functions ran; `--engine` breaks on a binding call; `--bindings` lists the bindings the host can break on. Exit 0 when every step happened as the protocol says, 1 when one did not, 2 for usage or no host |

**Retail memory captures** (explicit; no WAD)

| subcommand | what it does |
|---|---|
| `dump-read <capture> <0xVA> [len]` | hex dump of retail memory (default 0x40 bytes) |
| `dump-chain <capture> <0xVA> <0xOFF>...` | follows `[[VA]+o0]+o1…` (the last offset is added, not read) |
| `dump-find <capture> <0xU32>...` | every 4-aligned captured address holding one of the values |
| `dump-find-vec3 <capture> <x> <y> <z> [--tol T]` | every 4-aligned address where three consecutive f32 lie within T (default 0.0005) |
| `dump-containers <capture>` | every live component container: name, class, type id, live count, stride |
| `dump-pool <capture> <name\|0xVA> [--key 0xK] [--bytes N] [--limit N]` | one container's live records: key, address, bytes |
| `dump-entity <capture> <0xKEY>` | every live component record of one key, across all containers |
| `dump-near <capture> <x> <y> <z> <radius>` | every `SceneObject` within the radius, nearest first: key, position, template |
| `dump-model <capture> <0xHASH>` | a runtime model's LOD fields and every render object drawing it (flags, rung, `view_state`) |
| `dump-render <capture>` | what the last frame rendered with: the live camera, frame time, the atmosphere's wind, the ground cover's `WindMatrix`, and the tree species batches |
| `dump-hibernation <capture>` | the hibernation grid (`0x0179C7B0`), its rows read through each SceneObject's block index: prints the row count and grid scale, each viewer's position and whether it is local, and how many rows are awake (mask set) |
| `dump-spawnlists <capture>` | the runtime unit lists the game built from `PopulationList` data (`0x016E51F0`): each list's key, entry count, weight total, and units with weights in stored order |

`<capture>` is a capture folder (`<build>/<state>/` with `process.dmp`, `SHA256SUMS.txt`, `capture.log`) or a `<yyyymmdd>_<label>.dmp` listed in a sibling `MANIFEST.md`. The `dump-*` commands refuse a dump whose bytes do not match the recorded sha256, a folder capture whose exe is not a catalogued v1.0 build, and any dump whose own image fails the v1.0 code-byte test of `docs/reverse_engineer/pc_exe_build_fingerprints.md` — only v1.0 shares the Ghidra decomp's addresses. An address the capture did not hold is an error, never zeros.

**Executable and profiler** (explicit; no WAD)

| subcommand | what it does |
|---|---|
| `splice-emulate <image.bin> <start VA> [--reg name=value]... [--arg value]... [--byte address=value]... [--dword address=value]... [--steps N]` | runs a SecuROM splice through a decrypted memory dump (raw virtual layout from `0x400000`) with sentinel registers, and reports what the hidden code read, wrote, called and returned |
| `prof-samples <session.samples> --exports <ghidra exports dir> [--top N] [--folded <out.txt>] [--also <image_id>] [--pair <va>]...` | where the game's threads spent their time in a profiler session (see [mercs2_profd](mercs2_profd)): one report per sampled thread, then what the other threads did in the ticks the main thread was outside game code. The exe is found by its sha256 in the [mercs2_exemap](mercs2_exemap) catalogue, its code from the `canonical_dir` key of `.mercs2-local.toml`, and its functions from `<exports>/<image>.functions.jsonl` |
| `frame-capture <mercs2_profiler_frame_N.bin> <matrices.tsv>` | a profiler frame capture's world matrices, the abnormal ones listed with the packets that draw with them |

**Console ports: converter against PC** (explicit; no WAD)

| subcommand | what it does |
|---|---|
| `ecs-survey <big-endian archive> <out.tsv> [--raw <dir>]` | every `worldentity`, layer and guidmap container as stored |
| `ecs-compare <archive a> <archive b> <out.tsv> --vz-wad <pc vz.wad> [--diffs <file>]` | two archives' ECS containers, converted, record by record |
| `ecs-names <archive> <out.tsv> --vz-wad <pc vz.wad>` | every Name string of an archive's named containers, with its hash and container |
| `chunk-compare <big-endian archive> <out.tsv> --vz-wad <pc vz.wad> [--only <type>]` | every chunk converted against its PC twin, row by row under its UCFX path |
| `chunk-rows <big-endian archive> <0xNAME> <out dir>` | every UCFX row of one big-endian chunk, one file per row |
| `pc-diff <converted wad> <pc vz.wad> <out.tsv> [--type 0xHASH]` | every chunk of a converted archive that PC also holds, row by row against the closest PC chunk of its key |
| `type-compare <big-endian archive> <pc wad> <type name>` | every chunk of one type, converted alone, against its PC twin byte for byte |
| `model-compare <big-endian archive> <pc vz.wad> <out.tsv>` | every model converted against PC over its whole rung chain |
| `vs-compare <big-endian archive> <pc vz.wad> <out.tsv>` | every converted model's vertex shaders, group by group, against PC |
| `scrub-compare <big-endian archive> <pc vz.wad> <out.tsv>` | every scrub converted against PC |
| `clip-compare <converted wad> <pc vz.wad> <out.tsv>` | every clip of a converted DLC archive against PC's, decoded, with its largest pose difference |
| `phy2-diff <big-endian PHY2 body> <PC body or container>` | a collider converted, its differences by region |
| `lua-convert-check <big-endian archive>` | every Lua chunk's conversion against unluac's disassemble/assemble round-trip (`java_binary` + `unluac_jar` keys of `.mercs2-local.toml`); exit 0 only when at least one chunk was checked and every one matched |
| `tex-compare <xbox archive> <out.tsv> --vz-wad <pc vz.wad> [--ps3 <ps3 archive>]` | textures converted and decoded mip by mip against their twins: mean absolute difference per channel |
| `tex-rungs <big-endian archive> <out.tsv> --vz-wad <pc vz.wad> [--raw <dir> --hash <0xHASH>]` | every texture chunk of both bakes, one row per block (path, tags, `INFO`, `BODY` size and CRC) |
| `tex-info <big-endian archive> <pc vz.wad> <out.tsv>` | every texture `INFO` as stored, beside its PC twin's |
| `decl-table <ps3 archive> <converted wad> <out.tsv>` | PS3 vertex streams as stored beside the PC stream of the same group in a converted WAD |
| `dlc-census <big-endian dlc archive> <big-endian retail wad> <pc vz.wad> <out.tsv>` | every chunk of a DLC archive against the retail build of the same platform: `new`, `same` or `changed`, with the differing rows |
| `tiny-slots <input>... <out.tsv>` | every TINY stand-in of each input (a PC archive, a directory of `.ucfx`, or `--be <big-endian archive>`) and how its vertices use the slot list |
| `pixel-shaders <dir of model .ucfx> <pc wad>` | every material pixel shader the containers name, against the set PC's models name |
| `stfs-list <stfs package>` | the files of an Xbox STFS package |
| `pws-survey <stfs package> <out.tsv> [--extract <dir>]` | every wavebank of an Xbox DLC package, each streamed record against the `.pws` bytes it names |

**PC archive surveys** (explicit; no WAD)

| subcommand | what it does |
|---|---|
| `rung-words <pc wad>` | per type, the multi-chunk assets and whether each chunk's third table word holds the byte sum of the rungs before it |
| `terrain-compare <wad a> <wad b> <out.tsv>` | every terrain chunk two WADs share, as sets of triangles and points, and by area |
| `terrain-vertex-compare <pc wad> <pc wad> <out.tsv>` | two conversions of one archive's terrain, vertex by vertex per stream shape and `decl` element |
| `terrain-draw-ranges <pc wad> <out.tsv>` | every terrain `PRMT` draw record against the strip it draws (`docs/terrain_cell_format.md`) |
| `terrain-alt-strips <pc wad> <out.tsv>` | per terrain draw group, the alt draw records' triangles against the other records' |
| `terrain-decls <pc wad> <out.tsv>` | every terrain group's stream shape (`STRM` stride, `decl`) and the vertex shaders its records name, tallied |
| `terrain-position-w <pc wad> <out.tsv>` / `terrain-half-tally <pc wad> <decl usage> <component 0-3> <out.tsv>` | the POSITION `w` half / one half-float component of one usage, tallied per stream shape |
| `terrain-bounds <pc wad \| dir> <out.tsv>` | each `terrainmesh` and `lowresterrain` cell's vertex extents; a directory holds `terrainmesh/` and `lowresterrain/` |
| `model-bounds <dir of model .ucfx> <out.tsv>` | each model's vertex reach past its own `INFO` box, and non-finite vertices |
| `ucfx-tree <container .ucfx> [bytes per row, default 64]` | every row of a little-endian container, each leaf read as hex, u16 and f32 |
| `water-at <watermap .ucfx \| pc wad> <x> <z>` | the watermap at a world point and the 5 × 5 cells around it, with the header and wet height range |
| `pws-pc <pc wad> <Audios dir> <out.tsv>` | every streamed record of a PC archive with the first bytes its range holds in the `.pws` |

**Standalone tools** (their own arguments and inputs; `--wad` does not apply)

| subcommand | what it does |
|---|---|
| `block-neuter <block.bin> <out.bin>` | collapses every UCFX container's drawing groups in a raw block (positions to the origin, `PRMT` draw-counts zeroed), size-preserving, CSUM recomputed |
| `lod-neuter <rung.ucfx> <out.ucfx> --name-hash 0xH` | empties every drawing group of a finer LOD rung |
| `phy2-probe <container.ucfx>` | a container's `PHY2` collision shapes |
| `probe-group <block.bin> <ord>...` | DECL64 groups: weights, dominant bones, Y range |
| `probe-mtrl <block.bin>` | MTRL materials and each PRMG group's material |
| `survey-frankenstein <block.bin>...` | every drawing group of each block with its bones |
| `place-forge <in.bin> <out.bin> --template <sub> --name <n> --model 0x<h> --pos X,Y,Z [--quat X,Y,Z,W] [--layer-name <layer> \| --layer-hash 0x<H>]` · `--list <block.bin> [--near X,Z] [--radius R]` | appends a SceneObject placement to a decompressed placement block and round-trip-verifies it |
| `place-lift <in.bin> <out.bin> --key 0xKEY [--key ...] --dy <f32>` · `<in.bin> --list --key 0xKEY` | raises or lowers the Y of `Transform` records by entity key, in place |
| `c3-veg-forge --base-wad <vz.wad> --out <overlay.wad> [--x X --z Z --radius M] [--donor-cell ID] [--model 0xH] [--max-cells N] [--advertise]` | injects a cluster vegetation model into c3 streaming cells as a patch-WAD overlay |
| `jc2-blockrt [vz.wad]` / `jc2-script-probe [vz.wad\|block.bin] [name ...\|--summary]` / `jc2-template-mint [vz.wad]` | worldentity block round-trip; resident-script INFO/DEPS/BINN structure; mint of a vehicle spawn template into the worldentity resident singleton |
| `worldentity-probe [vz.wad] [0xHANDLE ...]` | worldentity COMP groups and template recipes |
| `ragdoll-probe [--hashes] [--extract-fixture]` | Havok physics and ragdoll class instances across `vz.wad` |
| `lua-vehicle-hashes [out.csv]` | vehicle names in the decompiled Lua corpora with their `pandemic_hash_m2`; run from the notes repo root |
| `shaderforge list\|static-vs\|consts\|splice\|bundle\|disasm\|roles <shader3.bin> ...` · `asm <in.asm> <out.sho> [--target vs_3_0\|ps_3_0]` · `store-id <stem> [--low]` | inspects `shader3.bin` and performs the instancing splice (`docs/reverse_engineer/density_render_instancing_design.md` §2.1); `store-id` prints the record id a registered `<stem>.sho` is stored under |

**Exit codes.** Most usage errors exit 2 (`find-placement` with no substring instead prints `find-placement failed: usage: …` and exits 1, as does a missing `vz.wad`); a failing diagnostic prints `<cmd> failed: …` and exits 1. `block-grep`, `scan-hash`, `find-ref`, `block-probe` and `placement-names` print their findings and do not report failure through the exit code.

## The bins (`src/bin/`)

Run each with `cargo run -p mercs2_probe --bin <name> -- …`. Most model probes take a **model name** (hashed with `pandemic_hash_m2`) or a `0xHASH` positionally; tools that read or write files take paths. How each finds `vz.wad` varies: many resolve it through `wad::resolve_vz_wad` (a `--wad` value where the bin takes one, else `$MERCS2_GAME_DIR` / `$VZ_WAD`, then the registry key), some read the `vz_wad` / `rainbow_table` / `notes_docs_dir` keys of the repo's `.mercs2-local.toml`, and the rest take the WAD path as an argument.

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
| `aset_refcheck <wad>...` | Verify every ASET row's LOD block references (`_P000`–`_P003`) resolve inside the WAD's own block table, and that each block a chain names holds that asset exactly once; exit 1 on any violation. Gate every patch-WAD build with it. |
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
| `overlap_probe` / `stray_probe` | Whether two rungs draw the same node at one tier (each contested draw with its segment, row, mask, triangles, diffuse and bounds, and same-diffuse draws on other nodes); segments whose mask belongs to a neighbouring band. |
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
| `health_draws [model ...]` | Drawn / total draw groups of real models at full, half and zero health, through the full LOD-block chain and the node-enable table retail's state machine gives (`orchestrator::machine_node_enable`). |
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
| `mesh_prep --in <obj> --out <glb> ...` | Turn a high-poly OBJ into a game-ready rigid GLB for the `add_model` path. |
| `tex_build <model.glb> <image-index> <name> <out.ucfx> [--size N] [--kind diffuse\|normal\|specular] [--dump-dds f.dds]` | Build a texture asset from a glTF's embedded atlas. |

**Animation**

| bin | purpose |
|---|---|
| `action_table_probe` | Dumps the base-game ActionTable and cross-references its AnimationHandles against character animgroups, resolving each handle's clips through `mercs2_formats::anim_select::AnimSelector`. |
| `anim_codec_census [--wad <vz.wad>]... [--list <codec>]` | Every clip of every animgroup block by the Havok class it is stored as and whether its frames decode, plus the clips no animgroup lists; `--list` prints one codec's clips (`interleaved`, `wavelet`, `delta`, `spline`, `unreadable`, `unlisted`). Exit 1 when a block or clip does not parse. |
| `charanim` | What a character gives an animation export: skinning + clips. |
| `clipbind` / `clipbones` | A clip's `trnm` track→bone binding; which clips drive given bones. |
| `swim_clip_probe` | Finds swimming clips through the real ActionTable + AnimationLookup, listing every clip a `(Stance, Action)` gives a CharacterName. |
| `humanstate_probe` | Locates and dumps every HumanStateTable asset. |

**Textures, materials, FX, lights**

| bin | purpose |
|---|---|
| `tex_dump <0xHASH> <out_dir>` | Decode a model's diffuse textures (resident and hi-res) to BMP. |
| `texcmp` | A model's textures resident vs hi-res. |
| `tex_users` / `tex_orphans` | Every model whose `MTRL` cites a texture (`--unnamed-models`, `--all`, `--raw-all`, `--tsv`); every texture no `MTRL` of any loader cites. Names come from `docs/data/aset_names.csv` under the `notes_docs_dir` key. |
| `mtrl_probe` | Each MTRL material's flags, preamble floats and texture hashes. |
| `model_materials <name\|0xHASH> [names.txt...]` | Every draw of one model with the material that draws it: rung, SEGM row, HIER node, LOD mask, flags, blend mode, alpha test and multiplier, pixel shader, diffuse texture. Candidate names label node hashes and pixel-shader keys. |
| `mtrl_census [names.txt]` | Every retail model material's `flags@104` low three bits against its pixel-shader key, with the bits that ride along and one example per (value, shader). Exit 1 when a model or MTRL fails to read. |
| `fx_probe` | The PMC interior's `global_particle_*` placements and each effect's typed tree. |
| `light_probe` / `light_type_probe` | LightObject harvest near the PMC villa spawn; `LightObject.light_type` and its cone/spot parameters. |

**Templates and naming**

| bin | purpose |
|---|---|
| `model_namer [--emit fragment.json] [--limit N]` | Names an unnamed model from the textures it uses; can emit a rainbow-table fragment. |
| `kit_templates <model\|0xHASH>... [--components] [--profiles]` · `--all-kits` · `--factions` `[--wad <path>]` | The world templates that wear a model and, for a kit, which outfits each can show; `--factions` prints every template with a `ModelName` as `model hash · FactionMarker hash (or -) · template name`. |
| `template_form --game <vz.wad> [--level <worldentity ucfx>] NAME...` | Templates printed as qm's template form (JSON), from `vz.wad`'s resident worldentity or a level's (a console level's compact container is read by `--game`'s class layouts). Exit 2 on any error. |
| `veh_template_probe` | Decodes a retail boat vehicle template on disk. |
| `landingcraft_mint <overlay.wad> <out.wad> [vz.wad]` | Mint a static-prop spawn template into the worldentity resident singleton. |
| `worldentity_template_block <vz.wad> <out.wetb> [--donor 0xH] [--name N] [--model 0xH]` | Author a minimal standalone worldentity COMP block carrying one spawn template, for `m2-sdk`'s post-load replay. |

**Collision (PHY2 / MOPP)**

| bin | purpose |
|---|---|
| `mopp_swap --out <DIR> [--block N \| --body FILE] [--mopp IDX] [--identity\|--return-all\|--empty\|--spatial]` | Replace a cell's baked `hkpMoppCode` with a freshly compiled MOPP and prove it offline (re-parse, re-decode, sha256). |
| `mopp_overlay_forge` | Wrap a MOPP-swapped PHY2 cell in a `vz-patch.wad` overlay that overrides exactly that block. |
| `lc_verify` | Offline gate for a `follow_geometry` collision overlay against the built WAD. |
| `phy2_census` / `segm_collision_census` / `segm_collision_analyze` | Per-container collision census; WAD-wide census of how collision shapes bind to SEGM, and its analysis. |
| `meshobj_dump` / `pool_locate` / `wrapper_dump` / `wrapper_reverse` / `wrapper_shaperef` | `WpMeshShape16` objects and fixups; vertex-pool location; the PHY2 trailing engine wrapper, byte by byte and per-leaf record. |

**Lua and scripts**

| bin | purpose |
|---|---|
| `script_meta_report <wad>...` | Compares every script container's stored INFO/DEPS with what `mercs2_formats::script_meta::derive` computes; exit 0 only when all match. |
| `script_deps_cycles <wad> <pths-substring>...` | The DEPS graph of the scripts in the blocks whose PTHS path contains a substring: strongly connected components (`scc`), unresolved DEPS entries, each script's DEPS in order, and totals. Exit 2 when the WAD or a block cannot be read or a substring matches no block. |
| `script_info_forge <in.wad> <out.wad> <script>=<u16>...` | Set the INFO globals count of named scripts in a patch WAD, for live tests of that field. |
| `qm_cycle_gate --game <vz.wad> --out <dir> [--mark <list>] <shipment-dir>...` | Forges a live-gate `vz-patch.wad` whose scripts carry DEPS cycles: links the Shipments' Lua with qm's own link, prints every import finding (M0209, M0313, M0314) instead of refusing on it, splices each `patch_lua` append onto the retail bytecode, and writes the blocks with qm's own emitter and WAD assembler. `--mark` appends a `print("[qmcyc] body <name>")` to each listed script. Only `add_script` and `patch_lua` are handled. Prints the WAD's size and sha256; exit 2 on any error. |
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
| `ps3_dlc_reject_classify --scff <path> --vz-wad <path> [--out <dir>] [--limit-fixtures N]` | Classify every PS3 SCFF block `convert_block` rejects; component schemas come from `--vz-wad`. |
| `ps3_native_converge` / `ps3_native_dumpdiff` | Compare PS3→PC against Xbox-DOH→PC output for matching blocks; dump one pair side by side. |
| `ps3_decl_census` / `ps3_decl_dump` / `ps3_xbox_decl_pair` | Census, dump, and Xbox pairing of PS3 `decl` bodies. |

**Mod runtime support**

| bin | purpose |
|---|---|
| `pmc_sites_header` | Prints `pmc_sites.gen.h`, the site table pmc_bb's C scanner compiles, from `mercs2_formats::pmc_sites` (redirect it into the pmc_bb repository). |

**Water**

| bin | purpose |
|---|---|
| `watermap_probe` | Resolves the `watr` singleton through the asset layer and reports grid, world extent, wet/dry census, waterline range and the Layer 0 × Layer 1 cross-tab. |

### Retail tests

The `retail` feature builds the game-gated tests; run them with `cargo xtask retail-test` (or `cargo test -p mercs2_probe --features retail`). They read the retail `vz.wad` named by the `vz_wad` key of the repo-root `.mercs2-local.toml`, and the capture tests its `memory_dumps_dir` key; a missing key fails the test rather than skipping it.

- The four integration tests (`audio_wad_probe`, `hardpoint_probe`, `spawn_marker_probe`, `watermap_wad_probe`).
- `dump`: the profile singleton's hero, cash and fuel equal the loaded save's header; the container census and hero state; costume at singleton `+0x63` / header `0x4F`; live node matrices equal the `+16` chain; retail's skin palette gives `mercs2_mesh`'s inverse binds; a v1.1 capture and an uncaptured address are refused.
- `dump-hibernation`: the captured grid rows against `mercs2_core::hibernation`, the live node-enable tables against `mercs2_formats::render_node::activation_enable`, and the placed rows against the engine's placed-entity catalog.
- `dump-spawnlists`: every captured runtime unit list against the list `mercs2_formats::unit_list` builds from the shipped `PopulationList` data.
- `clip-names`: Mattias's locomotion clips crack from their rows.
- `stockpile-restore`: retail `wifpmcinterior` drops the saved mark (BUG-015).

## Key concepts / gotchas

- **`--help` needs a WAD.** The multiplexed binary resolves `vz.wad` before it matches `-h`/`--help`/`help`, so with no resolvable WAD those print the "no vz.wad found" error and exit 1. Run it with no arguments to see the usage summary without a WAD. The explicit-input and standalone tiers are dispatched before resolution and never need one.
- **The usage summary is not the full list.** The `terrain-*` surveys, `pixel-shaders`, `vs-compare`, `type-compare`, `frame-capture`, `terrain-bounds`, `model-bounds`, `ucfx-tree`, `water-at`, `tiny-slots`, `chunk-rows`, `decl-table`, `tex-info`, `pc-diff`, `clip-compare`, `dlc-census`, `pws-pc`, `pws-survey`, `stfs-list`, `tex-compare`, `tex-rungs` and `prof-samples` are dispatched but not printed by `usage()`; each prints its own usage line when its arguments are missing. `ucfx-check` is not printed either, and has no usage line: with no path it tries to read `""` and fails with exit 1.
- **Flags are positional-value pairs.** `flag_val` reads the token *immediately after* the flag; a value that itself starts with `--` is rejected. `first_positional` skips `--wad`, `--wads`, `--model`, `--index`, `--clip`, `--csv`, `--skeleton-csv`, `--md`, `--json`, `--type` and their values.
- **Some arguments are recognised by suffix.** `gfx-shell` and `gfx-render` take their WADs as the arguments ending in `.wad`; any other argument is a step (`gfx-shell`) or ignored (`gfx-render`). `dump-block` takes its output path as the last argument ending in `.bin`; without one it writes `block_<index>.bin`.
- **`block-grep` is not a content search.** It walks block path names; a string that only exists inside a block reports "0 blocks match". Use the `block_content_grep` bin.
- **`aset_probe` exists because `extract_container` resolves only one ASET row** (primary, else any) and slices one span from one block. If an asset's rows span several blocks, that call returns a *fragment, not the asset*.
- **`model_namer` never asks "is this hash anywhere in ASET".** 32-bit `pandemic_hash_m2` collides freely, so a global lookup would fabricate names. It only tests whether a candidate generated from *this model's own materials* hashes to *this model's* hash. `model_materials` and `mtrl_census` label by hash the same way: a match labels, it does not prove.
- **`hier` name resolution is rainbow-table first** (the `rainbow_table` key of `.mercs2-local.toml`), **then an optional plain-text candidate file** (one string per line, accepted only if its hash is in this model's HIER). Unresolved nodes print `?`.
- **`find-placement` brute-scans blocks `0..6000`** and stops at the 97th consecutive block that fails to decompress (`miss > 96`), once at least one block has decompressed.
- **`tex_dump` writes uncompressed BMP on purpose** (no extra deps) and lives in its own binary so it isn't locked by a running game.
- **`watermap_probe`'s Layer 0 × Layer 1 cross-tab is a regression guard on the 44-byte `watr` header.** Read the header as 36 bytes and two header floats get consumed as height samples, sliding the whole field two cells against the wet mask — nothing errors, and ~4,681 shoreline cells silently land on the wrong side of the waterline. A cell is wet **iff** its height is not the dry sentinel; the misalignment rows must read `0`. The singleton only resolves via `AssetSource::extract_singleton` — `pandemic_hash_m2("watermap")` is the TYPE hash, never an asset name.
- **Measure destruction through the full LOD chain.** A vehicle's resident block is its far-LOD proxy; per-health counts taken from it alone describe the coarse stand-in, not what the engine draws. `health_draws` and `govern_probe` load the chain (`Model::load`).
- **`jc2-blockrt` and `jc2-template-mint` use the literal path `../../output`**, resolved against the working directory: `jc2-template-mint` reads `mrxrewarddata_edited.luaq` and `mrxsupportdata_edited.luaq` from it and writes `jc2_block3185_minted.bin`; `jc2-blockrt` writes `block3185_original.bin`.

## See also

- [loadprobe](loadprobe) — the log-side counterpart: quantifies how far a game boot got from `pmc_blackbox.log`.
- [mercs2_reassemble](mercs2_reassemble), [mercs2_exemap](mercs2_exemap), [mercs2_autoplay](mercs2_autoplay), [anim_patch](anim_patch) — sibling Diagnostics & Analysis tools.
- [mercs2_profd](mercs2_profd) — writes the `.samples` files `prof-samples` reads.
- [mercs2_engine](mercs2_engine) — home of `diag`, `wad`, `worldutil`; most resolved subcommands are thin wrappers over it.
- [mercs2_formats](mercs2_formats) — the format readers and writers the probes read through.
- [mercs2_bridge](mercs2_bridge) — the live REPL `ess-live` and `lua-debug` drive.
- [mercs2_destruction](mercs2_destruction) — the state machine `sm_dump` / `gate_probe` / `health_draws` interrogate.
- [Architecture](Architecture), [Getting-Started](Getting-Started).
