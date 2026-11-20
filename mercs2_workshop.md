# mercs2_workshop

A native developer workshop on the same `mercs2_engine` renderer the game boots. It browses every asset of a Mercenaries 2 install (models, textures, animation clips, effects, voice-over, UI movies, FaceFX, fonts and string tables, placement layers) and previews each one through the engine's own paths. It edits `.profile` saves, lifts mission Lua into an editable node graph and debugs a live run of it, mirrors a running game read-only, and assembles Shipments for [mercs2_quartermaster](mercs2_quartermaster). Every workbench action also has a headless flag, so the same code paths are scriptable.

**Kind:** binary (`cargo run -p mercs2_workshop`): a winit 0.30 / wgpu 30 desktop app painted with egui 0.37, plus a set of headless CLI modes.

## Scope

The workshop opens the engine's `Scene` directly rather than exporting to a neutral format, so a preview goes through the real material, skinning, LOD and destruction paths. When the preview and the game disagree, the cause is in the data, not in an export approximation, and the offscreen renderer (`--render`) is how "looks right here" becomes something a script can check.

It is a *host*: like [mercs2_game](mercs2_game) it stands up the engine, but for inspection and authoring rather than play. It writes Shipments; it does not install them.

The element-by-element contracts for the pages live in the code repo under `docs/modernization/workshop_pages/` (`inspect.md`, `inspect_tabs.md`, `audio.md`, `settings.md`, `live.md`, `missions.md`); the full flag and failure reference is `docs/cli/mercs2_workshop.md` in the code repo.

## The window

Launching with no mode flag opens the window. The rail lists **Inspect · Saves · Driving · Missions · Systems · Shipment · Settings** (`Workbench::ALL`), with **Live** and **Log** pinned at its foot. The Retarget and Fit benches are not rail pages: they act on one Shipment contribution and light the Shipment cell.

When the game-archive chain or the reference-data chain has no answer, the window opens on Settings with that chain in red and every other page disabled; fixing it there loads the game without a restart.

### Inspect

The asset browser. A tab strip lists `MODELS · TEXTURES · ANIMATIONS · EFFECTS · AUDIO · UI / GFX · FACEFX · FONTS & TEXT · WORLD LAYERS` (`index::Kind::ALL`), each with its live row count.

- **Sources.** Besides the `vz.wad` stack, every present `shell.wad`, `Loading.wad` and language WAD (`mercs2_quartermaster::game::side_wad_files`) is opened read-only and indexed. A missing side WAD never stops the archive from opening; the feature that needs it says which WAD is missing. A row found only in a side WAD carries that WAD's name as a suffix.
- **Level picker.** When a level other than the base's is found beside the base WAD (`levels::found`: a WAD holding the master script `<name>` and the layer `<name>_base`, named `<name>.wad` or `<name>-patch.wad`), a picker beside ASSETS mounts it on top of the stack and reloads. The choice is saved as `level` in `settings.json`; `--level <name>` chooses one for a run.
- **Models.** A Lens row narrows the list to **World**, **Characters** or **Weapons**; under a Lens, rows group by faction. Character-kit spawn templates appear as their own rows, labelled by the template's `Name`. A model previews with its real materials, textures and animation clips; the inspector shows the HIER bone tree, per-material draw groups, a character kit's outfits and slots, and the clips a character plays. An unnamed clip value can be named in place (see *Naming a value* below).
- **Row menu.** Load in viewport (Enter), Export… (F10: a dialog choosing *Lossless bundle* or *OBJ + MTL + PNG*, a name and a folder), Retarget a rig onto this, Fit an import to this, Add to Shipment ▸ (the routes `quartermaster::routes_for` offers for that kind), Start a Shipment from this…, Copy name, Copy hash, Copy as manifest reference. Model actions appear only on model rows.
- **ANIMATIONS** plays a clip on the *hero*, one model chosen through a picker that ranks models by how many of the clip's bone hashes their HIER holds (`heroidx`). The hero is kept in `settings.json` and shared with FACEFX. MANM material animations open a curve card instead of playing on a model.
- **EFFECTS** plays an effect on a pedestal in the engine's port of the retail particle sim (`mercs2_engine::fx_sim`), sprites from the `vfx` atlas, with Restart, Pause, scrub and speed (`vfxview`).
- **AUDIO** is the voice-over page (`audiopage`): clips listed by the soundbanks whose cues play them (routing read from `English.wad`, `audioroute`), search across every clip, selection, playback streamed from `Audios/vo_stream.english.pws`, an EXPORT card writing 16-bit WAVs plus `captions.csv`, and Add to Shipment routes (`replace_sound_wave`, `replace_sound_cue`, `replace_sound_bank`). With a level open, its wavebanks are the banks (`levelaudio`).
- **UI / GFX** lists the Scaleform movies (`shell.wad`'s included); a movie row has no preview.
- **FACEFX** opens an actor on its model with the face at the reference pose, or a set on the character the game's own scripts bind it to; a take plays with its voice line, found by `pandemic_hash_m2(<anim name>)` across every open wavebank (`voiceidx`).
- **FONTS & TEXT**: a string table opens every table of every present WAD side by side by key (`textpage`), with **Edit this text** adding an `edit_stringdb` contribution; a font shows its pages with every glyph's box. Japanese text draws with the bundle's `NotoSansJP-Regular.otf`.
- **WORLD LAYERS** places every entity of a layer in 3D at its position, models loaded a few a frame, `PhysicalLink` children at their parent's node, and a labelled marker for an entity with nothing to draw (`layerview`). **Frame layer** reframes it; the row menu routes to `activate_layer` / `edit_world`.

**Naming a value.** When a playing clip, or a table value that selects it, has no name, the Animation card shows a field: the words typed are tried in every order (up to five words), joined with nothing and with `_`, and only a form whose `pandemic_hash_m2` equals the value is listed. Proposals from the notes repo's `docs/data/clip_name_proposals.tsv` are listed with their evidence. **Accept** appends the name to both name homes, the notes repo's `docs/data/aset_discovered_names.json` and this crate's `data/aset_discovered_names.json`, and refuses when the two files differ (`statenamer`). A released binary has no homes and says so.

### Saves

Browses the `.profile` files in `$MERCS2_SAVES_DIR`, else `Documents/My Games/Mercenaries 2/SaveGames` under the home directory, or any file through a picker. It renders the save's hero in an orbitable viewport and edits the hero, upgrade tier, unlocked-costume count, cash, fuel, fuel capacity and active contract; WARDROBE previews an outfit without writing it. The PROGRESSION tabs (All missions, Flow keys, Available, Fired bindings, World layers) show the save's flow state, and a mission can be moved between Completed, In progress, Offered and Not unlocked. A contract change runs the game's own `WifMissionData`, `MrxRewardData` and `WifMissionFlow` scripts on the game's Lua VM with every other module recording calls instead of acting (`game_rules`), then maps those calls onto the save (`save_flow`). **Write** serialises through `mercs2_formats::save_write`; **Back up** copies the file into `<saves>/Backups/` verified by sha256; **Delete** moves it to the OS trash; **Inspect** opens a readable account of every table in the save (`save_inspect`).

### Driving and Systems

**Driving** is Inspect narrowed to vehicles. **Systems** lists the framework scripts of the decompiled Lua corpus (those whose file name contains `bootstrap`, `resident`, `mrxtask`, `mrxstate` or `sys`, case-insensitive: `Domain::governing_scripts`); a click opens one in the read-only Lua viewer (`luaview`), and its right-click Add to Shipment offers the domain's kinds (`native_hook`, `place_file`, `patch_lua`, `add_ui`, `raw`) seeded with the script's name.

### Missions

A Blueprint editor over a script's Lua. The script list switches between **Missions** (scripts whose inherit chain reaches the base task) and **Library** (every other corpus script). Each function is a canvas of nodes on exec wires; editing the canvas edits the Lua, and an unedited graph emits the bytes it was lifted from (`blueprint`, over the lossless `full_moon` AST in `lua_source`). The lower navigator pane holds **This script** (the script's members: functions grouped by how they are reached, variables, data, imports), **Palette**, **Breakpoints** (Debug mode) and **Saves**. **Compile** emits the script and compiles it with [mercs2_luac](mercs2_luac); **Add to Shipment** stages it as `replace_lua`. Nodes without a position are placed by `missions_layout` (feeders left of what they feed, the exec chain left to right, no wrapping).

How a function is reached comes partly from data compiled into the binary (`engine_calls`): which functions the game's executables call by name (`data/engine_lua_calls.tsv`), which names are engine bindings (`data/pc-v10.luareg.tsv`), and the argument positions, types and names of each binding's pins (`data/binding_args.tsv`, `data/binding_names.tsv`).

**Debug mode** (the Edit / Debug switch) lays a live run over the graph (`missions_debug`). One worker owns a `mercs2_bridge::debug::DebugClient` on the bridge port and speaks the `mercs2_formats::lua_debug` protocol to whichever host answers there (the retail game through the lua-bridge Shipment on `m2-sdk.dll`, [mercs2_game](mercs2_game), or [mercs2_autoplay](mercs2_autoplay)). The run watches the open script and every script with a breakpoint; each watched script needs a line map (`mercs2_formats::lua_linemap`) pairing the retail chunk with this crate's compile of the corpus text, so a retail position (original line) lands on the corpus line a node was lifted from. Breakpoints can be set on a node's line, on a function's entry, or on an engine binding by name; nodes that ran are lit with their run count.

### Shipment

The UI front end to [mercs2_quartermaster](mercs2_quartermaster): the contribution queue on the left, the selected contribution in the middle, and the gate, linter and build on the right. The add-menu offers every contribution kind (see [Contribution-Kinds](Contribution-Kinds)). Build is disabled while anything blocks, and the strip says why: red is blocking, amber advisory, green built and verified. The Retarget bench (rig onto donor) and the Fit bench (import onto donor) are reached from a contribution and from the donor menu; the bench writes into the Shipment when it saves, never into the donor.

### Settings

Sections: Game archive · Reference data · Shipments library · Shortcuts · About & diagnostics. The Game archive and Reference data sections draw each chain row by row (in use, broken with its reason, not set, not found, not reached, not on this platform), list what the archive opened (the overlays and each side WAD, or "not present", or "unreadable"), and offer **Choose…** (saved), **Use for this run only…** (not saved) and **Clear saved**; a change reloads the archive or the bundle in place. Reference data also offers **Download** when no explicit source is set. The file is `<config>/mercs2-workshop/settings.json` (`%APPDATA%`, `~/Library/Application Support`, or `$XDG_CONFIG_HOME` / `~/.config`) and holds `wad_path`, `data_dir`, `hero` and `level`.

### Live

A read-only mirror of a running game. One worker (`live_link::Link`) owns the lua-bridge connection at the address in `<install>/scripts/lua_bridge.ini` (`[repl] host`, `port`; `mercs2_bridge::DEFAULT_ADDR` otherwise) and asks in tiers, each waiting for the last reply: pose every 100 ms, entities every 500 ms, mission every 1 s, world, stock and asset residency every 2 s, statics once. While the page is closed it only checks reachability every 3 s, which lights the rail dot. Every chunk is a constant that only reads: a test fails on any call off the `ALLOWED` list, and a guid is never carried from one chunk to the next. Each reply ends in a `$` sentinel; a reply without it is an error.

The page streams the world around the reported hero on the workshop's renderer (`live_world`, the engine's streaming executor with the hero as viewer and the game's reported layers), with four camera modes (Free orbit, Chase hero, Top-down, Mirror in-game), a mini-map on `vz_lrterrain` (`live_map`), overlays from the loaded layers (terrain, collision, patrol paths, trigger volumes, spawn radii, audio emitters; `live_overlay`), a mission card, an entity inspector, and a tail of `pmc_blackbox.log` parsed by [loadprobe](loadprobe) (`live_log`). **Snapshot** writes a JSON and **Record** a `.replay` (NDJSON of the raw replies) into `mercs2_workshop_live` under the temp directory; a recording plays back through the same link.

### Log

A window with the session's status history.

## Headless modes

There is no `--help`; arguments are hand-parsed. Exactly one mode runs, chosen by a fixed priority order (not argument position), and a second mode flag is dropped without a diagnostic:

```
--gpu-check → --pack-data → (archive required from here) → --dump-bindings → --list →
--inventory → --mod-new → --mod-skel → --audio-export → --export → --export-bundle → --hash →
--dump-mtrl → --block-strings → --hash-file → --states → --import-check → --tex-check →
--tex-scan → --tex-scan-blocks → --tex-png-block → --tex-png → --export-shipment → --faithful →
--shot → --render → --rebind-check → --bones → --check → (window)
```

`--wad`, `--overlay`, `--no-auto-patch`, `--shipment`, `--ui-state` and `--level` configure a run rather than choosing a mode. `<name|0xHASH>` takes a raw m2 hash or an asset name hashed with `pandemic_hash_m2` (most modes strip one leading `_` first).

### Catalogue, hashing and names

```bash
mercs2_workshop --list motorcycle            # every model then every texture, substring-filtered
mercs2_workshop --inventory helicopter       # models grouped by vehicle class; optional class filter
mercs2_workshop --dump-bindings > b.tsv      # one TSV row per model: resolves, bones, verts, tris, textures
mercs2_workshop --hash pmc_hum_mattias wpn_pistol_fire   # consumes every following argument
mercs2_workshop --hash-file exe_strings.txt  # hash every non-empty line
mercs2_workshop --block-strings 3154         # printable ASCII (>= 5 chars) from one base-WAD block
```

`--dump-bindings` reports a model that does not resolve as `resolves=0` rather than skipping it. `--list` also lists the character-kit template rows.

### Inspect one asset

```bash
mercs2_workshop --check pmc_hum_mattias      # geometry, textures, clips, bones, LOD tiers,
                                             # destruction state machine, ActionTable coverage
mercs2_workshop --states pmc_bld_watertower  # destruction state machine, names resolved, + HIER/SEGM tiers
mercs2_workshop --bones pmc_hum_mattias      # HIER bone names and positions in index order
mercs2_workshop --dump-mtrl pmc_hum_mattias  # a donor's MTRL records and per-slot texture hashes
mercs2_workshop --tex-check pmc_veh_motorcycle_r71_dm
mercs2_workshop --tex-png  pmc_veh_motorcycle_r71_dm out.png   # full mip chain
mercs2_workshop --tex-png-block 1234 0x1A2B3C4D out.png        # one block's texture chunk (one mip level)
mercs2_workshop --tex-scan                   # dims/format of every texture ASET
mercs2_workshop --tex-scan-blocks            # every texture CHUNK per block
mercs2_workshop --import-check outfit.glb    # what a foreign .obj/.gltf/.glb would import, and its rig
```

### Export

```bash
# OBJ + MTL + PNG textures -> workshop_export/<name>/
mercs2_workshop --export pmc_veh_motorcycle_r71

# Lossless bundle: editable glTF + PNG skins + every LOD rung's original bytes + manifest.
# Takes a name/hash, a whole vehicle class, or a kit template's outfit ("<template>"#n, n from 1).
mercs2_workshop --export-bundle class:helicopter --out bundles/
mercs2_workshop --export-bundle "Night Vision Elite#5" --out bundles/

# Voice-over as WAVs + captions.csv under <dir>/<bank or search_query>/: a bank by the name the
# Audio page lists, else every clip matching every word of the query. --level reads a level's banks.
mercs2_workshop --audio-export vo_Jen out/
```

### Offscreen render

These need a wgpu adapter; `--gpu-check` reports which adapters (hardware and software fallback) this machine offers.

```bash
# Render a WAD asset to <out>_front/_side/_threeq.png through the engine's draw gate,
# optionally posed by a clip sampled at --render-t (fraction of its duration, default 0.35).
mercs2_workshop --render pmc_hum_mattias --render-clips                 # list the clips the export ships
mercs2_workshop --render pmc_hum_mattias --render-clip 0x… --render-out mattias
mercs2_workshop --render pmc_hum_mattias --render-flat                  # pure white geometry
mercs2_workshop --render pmc_hum_mattias --render-flip-green            # test the normal-map Y convention
mercs2_workshop --render pmc_hum_mattias --render-view-state 0x02       # force the draw gate's view state

# Character kits: list each template's outfits, render one (number from 1, default 1).
mercs2_workshop --render 0x4D4F42B5 --render-outfits
mercs2_workshop --render 0x4D4F42B5 --render-outfit "Jungle Elite#1" --render-out jungle

# Foreign-import previews and diagnostics
mercs2_workshop --shot outfit.glb --rebind-target pmc_hum_jen_v2 [--shot-clip 0x…] [--shot-out shot]
mercs2_workshop --faithful outfit.glb --rebind-target pmc_hum_mattias [--faithful-clip 0x…] [--faithful-t 0.35]
mercs2_workshop --rebind-check outfit.glb --rebind-target pmc_hum_jen_v2 [--rebind-clip 0x…]
```

`--render` prints each draw group it considered, with its LOD mask, node and segment, and marks any group that is `GATED OUT, invisible in game`.

### Inject content / write a Shipment

```bash
# Publish a novel-hash model into a patch WAD on a donor's real skeleton; each imported
# material gets its own donor draw group and its own diffuse/specular/normal textures.
# Default output vz-mod.wad next to the base WAD; sha256 and a load self-test are printed.
mercs2_workshop --mod-new my_bike pmc_veh_motorcycle_r71 my_bike.glb --mod-out vz-mod.wad

# Conform a multi-part model onto a fresh skeleton (one HIER node per part) under its own hash.
# Default output vz-mod-skel.wad.
mercs2_workshop --mod-skel my_heli pmc_veh_littlebird my_heli.glb

# Write a Shipment the Quartermaster builds (the scriptable half of the GUI's Export Shipment).
mercs2_workshop --export-shipment outfit.glb --rebind-target pmc_hum_mattias \
  --shipment-name my_outfit --shipment-wearer mattias --shipment-out shipment/
```

`--export-shipment` scaffolds the folder when it is not a Shipment, copies the source model in, and upserts an outfit contribution whose `retarget.bones` map is the derivable one. Hand adjustments made in the Retarget bench exist only in the running window, so only the GUI's Export Shipment carries them (`shipment`).

### Window capture

`--ui-state <file.json>` opens the window in a named state, captures the presented frame to the file's `capture` PNG after `settle_frames` frames (default 8), and exits 0. Keys (`ui_state::UiState`, unknown keys refused): `page`, `settings_section`, `tab`, `lens`, `filter`, `load`, `hero`; `face_pose` / `face_time` (FACEFX), `fx_time` (EFFECTS), `entity` (WORLD LAYERS); `bank`, `clip`, `search`, `select` (AUDIO); `live_replay`, `live_camera` (Live); `shipment` + `contribution`; `bench` + `donor`; `script` + `function` (Missions); `run_wad`, `run_data`, `pick_level` (applied after the first load, captured after the reload). A name that does not resolve exits 2. The committed states are in `crates/mercs2_workshop/ui_states/`.

## Choosing the game archive

Every mode but `--gpu-check` and `--pack-data` needs `vz.wad`, including `--hash` and `--hash-file`, which never read it. The chain (`chains::game`), first match wins:

1. `--wad <path>`: an install root, its `data/` folder, or the file.
2. This run's choice (Settings, "Use for this run only…").
3. The saved setting (`wad_path`).
4. Beside the exe: an install the binary sits inside (its own directory, then the working directory, each counted only when it holds `Mercenaries2.exe`).
5. `$MERCS2_GAME_DIR` / `$VZ_WAD`, the first one set.
6. The Windows registry key (not on other platforms).

A source a person set (steps 1, 2, 3, 5) that is broken stops the chain; it is never passed over for the next one. A headless run with no answer exits `2`, printing `workshop: the game archive is not set and was not found` (or `… is not usable: <step> — <why>`) and one line per step.

The overlay stack is the `vz-patch.wad` beside the base (as the retail exe does; `--no-auto-patch` drops it), then every `--overlay <path>` in argument order, then the chosen level's WAD. Later overlays win on hash collisions.

## Reference bundle

Everything the workshop consults that is not a game file comes from one `workshop_data/` folder: `names.bin`, `live_registry_hashes.csv`, `spawnable_templates.csv`, `ecs_schemas/`, the decompiled Lua corpora `lua/` and `lua_dlc/`, `audio_manifest.json` (the captioned voice-over inventory), `NotoSansJP-Regular.otf` with `NotoSansJP-OFL.txt`, and `manifest.json`, written last. A folder counts only when it holds `manifest.json`; a repo checkout's committed, partial `workshop_data/` does not. The chain (`chains::data`):

1. This run's choice (Settings).
2. `MERCS2_WORKSHOP_DATA`.
3. The saved setting (`data_dir`).
4. `workshop_data/` beside the exe.
5. `workshop_data/` in the working directory or a parent.
6. The downloaded copy in the user's cache, used only when its `installed_pin.env` names the pinned bundle.

With nothing set and nothing found, the workshop downloads the bundle pinned at compile time by `crates/mercs2_workshop/data/workshop_data_pin.env` (`BUNDLE_URL`, `BUNDLE_SHA256`; `fetch::PINNED`), checks its sha256 before unpacking, and installs it as step 6. When that fails the run stops with the URL, its sha256 and the folder to unpack it into.

`--pack-data [dir]` builds the bundle (default `workshop_data`) without needing the game. Names come from this crate's `data/production_names.json`; without that file they are merged from the raw corpora (this crate's name fragments plus the `rainbow_table` and `jul08_strings` keys of `.mercs2-local.toml`). The rest is copied from the notes repo's `docs/` named by `notes_docs_dir`, and `audio_manifest.json` and the Noto font files from the repo's committed `workshop_data/`. A missing key or source file stops the pack before anything is written.

## Data files

`crates/mercs2_workshop/data/` (its `README.md` names the tool that makes each):

| File | Read by |
|---|---|
| `production_names.json` | `--pack-data` builds `names.bin` from it; `qm` and the release workflow read it too |
| `aset_discovered_names.json`, `aset_expanded_names.json`, `aset_external_names.json`, `aset_model_names.json`, `aset_roster_names.json`, `aset_variant_names.json` | the raw-corpora path of `--pack-data` (`index::ASET_NAME_FRAGMENTS`); Accept appends to `aset_discovered_names.json` |
| `rejected_names.json` | dropped from every read of the block-string harvest and from `production_names.json` |
| `aset_names.tsv` | compiled in (`include_str!`) and applied over `names.bin` |
| `engine_lua_calls.tsv`, `pc-v10.luareg.tsv`, `binding_args.tsv`, `binding_names.tsv` | compiled in; `engine_calls` (the Missions page's reach and pin labels) |
| `workshop_data_pin.env` | compiled in; `fetch::PINNED` |

## Traps

- **Gate scripts on output, not the exit code.** Most headless modes print a failure (`workshop: cannot open …`, `--check '…': …`) to stderr and exit `0`. Non-zero exits: no game archive (`2`), a reference bundle that cannot be found, downloaded or read (`1`), `--pack-data` (`1`, or `2` for a broken archive source), an unreadable `worldentity` in `--list` / `--export-bundle` (`1`), a bad `#n` in `--export-bundle` (`1`), `--audio-export` (`2`), `--render` without a readable `shader3.bin` (`2`), `--render-outfit(s)` (`1`), and a `--ui-state` that cannot be loaded or captured (`2`).
- **`shader3.bin` must sit beside `vz.wad`.** The window and `--render` read the retail pixel shaders' samplers from it (`mercs2_engine::render::pixel_samplers`) to know what each material slot binds.
- **An overlay that will not open is skipped**, with `[workshop] overlay <p>: <err> (skipped)` on stderr; the run continues without it.
- **The `--tex-*` modes read the base WAD only.** To inspect a texture in a patch WAD, pass that patch as `--wad`. `--block-strings` opens the stack but reads only the base. An unparseable block index in `--tex-png-block` or `--block-strings` becomes block `0`.
- **Names change labels, not your input.** A `<name|0xHASH>` argument is hashed independently, so it resolves the same with or without the bundle; only how results are displayed changes.
- **The preview renders what the engine draws.** `--render` and the window apply the engine's draw gate, `FUN_004722a0` clauses 2 and 3 via `segment_visible`: an ANY-bit overlap of a group's `lod_mask` with the object's view state, plus the destruction machine's node-enable table. A hand-rolled `lod_mask & 0x01` check once rendered a costume perfectly here while its torso and arms were invisible in game. Use `--render-view-state 0x02` to see a tier.
- **Groups with a zero PRMT draw count are skipped.** Injection neutralises a donor's groups that way; drawing them would show the donor's leftover parts inside the import.
- **Loading a model walks the LOD-block chain.** A model whose near geometry lives in a finer rung has nothing drawable in its resident block (`civ_hum_beachfemale_a`'s holds only mask-0x08 geometry); `--check`, `--render`, the preview and the exporters all load the full chain.
- **`--shot` and `--render` pose differently.** `--render` poses a WAD model in its own rig's bind space; `--shot` retargets a foreign import across skeletons. `--faithful` prints the conformed extents in metres, since the renderer frames the bounding box and a wrongly proportioned conform still fills the image.
- **An unrigged import cannot be retargeted.** `--import-check` prints `rig: NONE (unrigged)` when the source carries no skin joints.
- **Accept needs a checkout.** Naming a value writes to both name homes and refuses when they differ; a released binary has neither.
- **The Live page cannot change the game, and the debugger can pause it.** Live's chunks are read-only by test; Missions' Debug mode pauses the game thread at a breakpoint until Continue.
- **egui is hand-bridged.** `gui.rs` holds a hand-rolled winit → egui event bridge painted through the engine's `Scene` overlay hook, and services clipboard output itself via `arboard`.

## Tests

- The `retail` feature builds two game-gated integration tests that read the `vz.wad` named by the repo-root `.mercs2-local.toml` and fail when it is missing: `anim_export_parity` and `outfit_render`. Run them with `cargo xtask retail-test`.
- The corpus gates in `lua_source`, `blueprint` and `missions` parse, lift and emit every script in the bundle's Lua byte-identical. They are tied to the pinned bundle's counts (`index::PINNED_CORPUS`: 675 scripts in `lua/`, 39 in `lua_dlc/`); a different bundle fails them on the count.
- `elk-layout` is a dev-dependency: a test lays the corpus's canvases out with ELK Layered as a yardstick beside `missions_layout`.

## Modules

Binary crate; these are private modules, listed for orientation.

- **Window and host:** `app` (the winit loop over the engine `Scene`, the rail, Inspect, the benches, the OBJ/PNG exporter, `WadStack`), `gui` (egui host, event bridge, theme and type scale), `ui_state` (`--ui-state`), `domain` (the six domains: World, Characters and Weapons as Inspect's Lenses; Driving, Missions and Systems as rail pages).
- **Sources and settings:** `chains` (both resolution chains), `settings` (`settings.json`), `settingspage`, `fetch` (the pinned bundle download), `index` (catalog, name resolution, `names.bin`), `levels`.
- **Inspect tabs:** `heroidx` (every model's bone set, for the hero picker), `layerview`, `vfxview`, `textpage`, `statenamer`, `bundle` (the lossless export), `import` (`.obj`/`.gltf`/`.glb`), `texenc` / `texpng` (CPU BC1/BC3 encode, decode and PNG write).
- **Audio:** `audioidx` (the captioned inventory), `audioroute`, `audiopage`, `audioplay` (playback on a cpal device thread), `audioexport`, `vostream` (PCM from `vo_stream.english.pws`), `voiceidx`, `levelaudio`.
- **Missions:** `missions`, `blueprint`, `lua_source`, `missions_layout`, `missions_debug`, `engine_calls`, `luaview`.
- **Saves:** `saves`, `save_tables`, `save_inspect`, `save_flow`, `game_rules`.
- **Live:** `live`, `live_link`, `live_world`, `live_cam`, `live_map`, `live_overlay`, `live_log`.
- **Shipments and publishing:** `quartermaster` (the Shipment page), `shipment` (the manifest writer with the live retarget map), `retarget` (preview-side rebind matrices over `mercs2_formats::retarget`), `publish` (inject, compress, sha256, load self-test on a worker), `shot` (offscreen rendering: the CLI's three-angle PNGs and the Saves hero viewport).

## Seams

- **Consumes** [mercs2_engine](mercs2_engine): `Scene` and the renderer, `wad`, `render::pixel_samplers`, `fx_sim` and `particles`, `facecast`, `game_world` and the streaming world behind Live's mirror.
- **Consumes** [mercs2_formats](mercs2_formats): hashing, textures, MTRL, the destruction orchestrator, MIXR kits, animation selection, `save` / `save_lua` / `save_write`, `stringdb`, `font`, `facefx`, `manm`, `physical_link`, `model_inject`, `char_import`, `retarget`, `game_paths`, and the debugger's `lua_debug` and `lua_linemap`.
- **Consumes** [mercs2_quartermaster](mercs2_quartermaster): the manifest, linter and builder behind the Shipment page; `sound::wavebank_players` for the Audio routing; `game::side_wad_files`; `level::holds_level`.
- **Consumes** [mercs2_bridge](mercs2_bridge): `Bridge`, `reachable` and `reply::parse_reply` for Live, `debug::DebugClient` for Missions' Debug mode.
- **Consumes** [mercs2_script](mercs2_script) through `mercs2_engine::script` (`ScriptHost`, the VM `game_rules` runs the game's own scripts on), [mercs2_luac](mercs2_luac) (Compile), [mercs2_audio](mercs2_audio) (`backend::CpalSink`, `wav::write_pcm16_wav`), and [loadprobe](loadprobe) (`parse`, `phases::LADDER` for Live's log tail).
- **Feeds** the Quartermaster pipeline: a Shipment written here is what `qm` and [mercs2_quartermaster](mercs2_quartermaster) build; `--mod-new` / `--mod-skel` emit patch WADs that [wad_simulator](wad_simulator) validates.
- **Shares** `mercs2_formats::char_import` with [mercs2_poc](mercs2_poc).

## See also

- [mercs2_quartermaster](mercs2_quartermaster): the Shipment format, linter and builder behind the Shipment page and `--export-shipment`
- [Contribution-Kinds](Contribution-Kinds): what each kind in the add-menu does
- [Shipment-Authoring](Shipment-Authoring) · [Quartermaster-Workflow](Quartermaster-Workflow): the authoring pipeline this feeds
- [mercs2_engine](mercs2_engine): the renderer the window and offscreen modes run on
- [mercs2_formats](mercs2_formats): the format readers and writers behind every page
- [mercs2_bridge](mercs2_bridge): the bridge client behind Live and the debugger
- [mercs2_game](mercs2_game): the play host that boots the same engine
- [mercs2_luac](mercs2_luac) · [mercs2_audio](mercs2_audio) · [loadprobe](loadprobe)
