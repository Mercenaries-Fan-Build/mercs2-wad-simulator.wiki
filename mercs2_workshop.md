# mercs2_workshop

A native asset workshop that runs on the *same* renderer the game boots: browse every model, texture, layer and audio clip in a Mercenaries 2 install, preview them faithfully (materials, skinning, animation clips, LOD and destruction visibility), edit saves, author mission scripts as node graphs, and assemble a Shipment, all without launching the game.

- **Kind:** binary (`cargo run -p mercs2_workshop`): a winit/wgpu desktop app with a large set of headless CLI modes.
- **Most important dependencies:** [mercs2_engine](mercs2_engine) (the renderer + `Scene`, WAD I/O), [mercs2_formats](mercs2_formats) (hashing, texture/MTRL, orchestrator, model injection, retarget core, saves, `game_paths`), [mercs2_quartermaster](mercs2_quartermaster) (the Shipment format/linter/builder behind the Shipment page), [mercs2_luac](mercs2_luac) (the Missions page's Compile), [mercs2_core](mercs2_core), [mercs2_bridge](mercs2_bridge), [mercs2_destruction](mercs2_destruction), [mercs2_audio](mercs2_audio); plus `wgpu`/`winit`/`egui`, `gltf`, `full_moon`, `png`, `arboard`, `rfd`, `trash`, and `ureq` + `zip` (reference-bundle download).

## What it is / why it exists

The workshop opens the engine's `Scene` directly rather than exporting to a neutral format, so a preview goes through the real material, skinning, LOD and destruction paths. That is what makes it a diagnostic: when the preview and the game disagree, the cause is in the data, not in an export approximation.

Around that renderer sit pages: Inspect (browse and preview), Saves (read and edit `.profile` files), Missions (a Blueprint editor over mission Lua), Systems (the framework scripts), and Shipment (the Quartermaster front end, with the Retarget and Fit benches). Most workbench actions also have a headless flag, so the same code paths are scriptable, and the offscreen renderer is how "looks right here" becomes something a script can check.

## Where it fits

It is a *host*: like [mercs2_game](mercs2_game) it stands up the engine, but for authoring and inspection rather than play.

- **Feeds** the Quartermaster pipeline: a Shipment written here is what `qm` and [mercs2_quartermaster](mercs2_quartermaster) build. Its `--mod-new` / `--mod-skel` modes emit patch WADs directly; [wad_simulator](wad_simulator) validates them.
- **Shares** the `char_import` glTF reader with [mercs2_poc](mercs2_poc).
- **Related tools:** [wad_builder](wad_builder), [mercs2_smuggler](mercs2_smuggler), [densify](densify).

## The window

Launching with no mode flag opens the window. The left rail holds the pages **Inspect · Saves · Driving · Missions · Systems · Shipment · Settings**, with **Live** and **Log** pinned at its foot.

- **Inspect** browses the catalog by category (Models, Textures, Animations, Effects, Audio, UI / GFX, FaceFX, Fonts & Text, World layers), with names resolved from the reference bundle. On the Models tab a Lens row narrows the list to **World**, **Characters** or **Weapons**. Character-kit spawn templates appear as their own model rows, labelled by the template's `Name`. A model previews with its real materials, textures, orbit camera and animation clips; the inspector shows the HIER bone tree, per-material draw groups (isolate or hide individual sub-strips) and full-screen texture plates. The Audio tab is a captioned clip browser by bank; ▶ streams a line from the game's own `vo_stream.english.pws`.
- **Right-click an asset** to load it in the viewport (Enter), export it (F10, OBJ + textures), view a texture plate, copy its name, hash or manifest reference, or **Add to Shipment**. A model can also be used as a donor: **Retarget a rig onto this** and **Fit an import to this** open that bench with the model as donor, lit under Shipment with a `SHIPMENTS › shipment › contribution › bench` breadcrumb. The bench writes into your Shipment when it saves; the donor itself is never written.
- **Driving** is Inspect narrowed to vehicles (every model with a vehicle class).
- **Missions** is a Blueprint editor over a mission script's Lua: the script list (scripts whose inherit chain reaches the base task), a palette built from the corpus, a zoomable canvas where each function is a graph of nodes on exec wires, and an inspector. Editing the canvas edits the Lua; **Compile** emits the script and compiles it with the game's Lua 5.1 (`mercs2_luac`); **Add to Shipment** stages the result as a `replace_lua` contribution.
- **Systems** lists the framework scripts it governs from the decompiled Lua corpus; click one to read it in the Lua viewer, or right-click to add a contribution seeded with its name.
- **Shipment** is the UI front end to [mercs2_quartermaster](mercs2_quartermaster): the contribution queue on the left, the selected contribution in the middle, and the gate, linter and build on the right. The add-menu offers every contribution kind (see [Contribution-Kinds](Contribution-Kinds)). Build is disabled while anything blocks, and the strip says why. Red is blocking, amber advisory, green built and verified. The Retarget (rig onto donor) and Fit (import onto donor) benches are reached from here and from the donor menu.
- **Saves** browses the `.profile` files in `$MERCS2_SAVES_DIR`, else `Documents/My Games/Mercenaries 2/SaveGames` under the home directory, or any file through a picker. It renders the save's hero in an orbitable viewport and edits the hero, upgrade tier, unlocked-costume count, cash, fuel, fuel capacity and active contract; WARDROBE previews an outfit in the viewport without writing it. The PROGRESSION tabs (All missions, Flow keys, Available, Fired bindings, World layers) show the save's flow state; right-click a mission chip to move it to Completed, In progress, Offered or Not unlocked. Contract changes run the shipped mission, reward and flow scripts on the game's Lua VM, are shown for confirmation, and only then applied to the pending save. **Write** serialises through `mercs2_formats::save_write`; **Back up** copies the file into `<saves>/Backups/` verified by sha256; **Delete** moves it to the OS trash; **Inspect** opens a readable account of every table in the save.
- **Settings** holds the two paths the tool cannot discover on every platform: the game archive (`vz.wad`) and the reference-bundle folder. Its Download button installs the latest released bundle. The file lives at `<config>/mercs2-workshop/settings.json` (`%APPDATA%`, `~/Library/Application Support`, or `$XDG_CONFIG_HOME` / `~/.config`).
- **Live**: its rail dot is lit while the game's lua-bridge (`127.0.0.1:27050`) accepts a connection, polled every 3 seconds off the frame loop.
- **Log** toggles a window with the session's status history.

`--shipment <dir>` configures the window run: it opens that Shipment into the Shipment page.

## Choosing the game archive

All modes except `--gpu-check` and `--pack-data` need `vz.wad`. Resolution order:

1. `--wad <path>`: an install root, its `data/` folder, or the file. An unresolvable `--wad` is kept as typed, so the later open fails naming the path you gave.
2. The saved setting.
3. Co-location: an install the binary is sitting inside (its own directory, then the working directory, each counted only when it holds `Mercenaries2.exe`).
4. `$MERCS2_GAME_DIR` / `$VZ_WAD`.
5. The Windows registry install key.

When nothing resolves, a headless run exits with code `2` and `workshop: no vz.wad found (install not in registry) — pass --wad <path>`; the window instead asks once with a native picker, validates the choice and remembers it.

The overlay stack is the auto-loaded `vz-patch.wad` sitting next to the base (as the retail exe does; `--no-auto-patch` disables it), then every `--overlay <path>` in argument order. Later overlays win on hash collisions (last-opened wins).

## Headless modes

There is no `--help`; arguments are hand-parsed. Exactly one mode runs, chosen by a fixed priority order (not argument position):

```
--gpu-check → --pack-data → --dump-bindings → --list → --inventory → --mod-new → --mod-skel →
--export → --export-bundle → --hash → --dump-mtrl → --block-strings → --hash-file → --states →
--import-check → --tex-check → --tex-scan → --tex-scan-blocks → --tex-png-block → --tex-png →
--export-shipment → --faithful → --shot → --render → --rebind-check → --bones → --check → (window)
```

`<name|0xHASH>` takes a raw m2 hash or an asset name hashed with `pandemic_hash_m2` (most modes strip one leading `_` first).

### Catalogue, hashing and names

```bash
mercs2_workshop --list motorcycle            # every model then every texture, substring-filtered
mercs2_workshop --inventory helicopter       # models grouped by vehicle class; optional class filter
mercs2_workshop --dump-bindings > b.tsv      # one TSV row per model: resolves, bones, verts, tris, textures
mercs2_workshop --hash pmc_hum_mattias wpn_pistol_fire   # 0x0BBA3066, 0x8BC8ABF3
mercs2_workshop --hash-file exe_strings.txt  # hash every non-empty line
mercs2_workshop --block-strings 3154         # printable ASCII (>= 5 chars) from one base-WAD block
```

`--dump-bindings` reports a model that does not resolve as `resolves=0` rather than skipping it: no geometry in any open WAD is itself the finding for a name hunt. `--list` also lists the character-kit template rows.

### Inspect one asset

```bash
mercs2_workshop --check pmc_hum_mattias      # load end-to-end: geometry, textures, clips, bones, LOD tiers,
                                             # destruction state machine, ActionTable coverage
mercs2_workshop --states pmc_bld_watertower  # destruction state machine, names resolved, + HIER/SEGM tiers
mercs2_workshop --bones pmc_hum_mattias      # HIER bone names and positions in index order
mercs2_workshop --dump-mtrl pmc_hum_mattias  # a donor's MTRL records and per-slot texture hashes
mercs2_workshop --tex-check pmc_veh_motorcycle_r71_dm
mercs2_workshop --tex-png  pmc_veh_motorcycle_r71_dm out.png   # full mip chain
mercs2_workshop --tex-png-block 1234 0x1A2B3C4D out.png        # one block's texture chunk (one mip level)
mercs2_workshop --tex-scan                   # dims/format of every texture ASET
mercs2_workshop --tex-scan-blocks            # every texture CHUNK per block (ground truth when ASET dedups)
mercs2_workshop --import-check outfit.glb    # what a foreign .obj/.gltf/.glb would import, and its rig
```

The `--tex-*` modes read the base WAD only (no overlays): to inspect a texture in a patch WAD, pass that patch as `--wad`.

### Export

```bash
# OBJ + MTL + PNG textures -> workshop_export/<name>/
mercs2_workshop --export pmc_veh_motorcycle_r71

# Lossless bundle: editable glTF + PNG skins + every LOD rung's original bytes + manifest.
# Takes a name/hash, a whole vehicle class, or a kit template's outfit ("<template>"#n, n from 1).
mercs2_workshop --export-bundle class:helicopter --out bundles/
mercs2_workshop --export-bundle "Night Vision Elite#5" --out bundles/
```

### Offscreen render

These need a wgpu adapter; `--gpu-check` reports which adapters (hardware and software fallback) this machine offers.

```bash
# Render a WAD asset to <out>_front/_side/_threeq.png through the engine's draw gate,
# optionally posed by a clip sampled at --render-t (fraction of its duration, default 0.35).
mercs2_workshop --render pmc_hum_mattias --render-clips                 # list the clips this rig binds
mercs2_workshop --render pmc_hum_mattias --render-clip 0x… --render-out mattias
mercs2_workshop --render pmc_hum_mattias --render-flat                  # pure white geometry
mercs2_workshop --render pmc_hum_mattias --render-flip-green            # test the normal-map Y convention
mercs2_workshop --render pmc_hum_mattias --render-view-state 0x02       # force an LOD tier

# Character kits: list each template's outfits, render one (number from 1, default 1).
mercs2_workshop --render 0x4D4F42B5 --render-outfits
mercs2_workshop --render 0x4D4F42B5 --render-outfit "Jungle Elite#1" --render-out jungle

# Foreign-import previews and diagnostics
mercs2_workshop --shot outfit.glb --rebind-target pmc_hum_jen_v2 [--shot-clip 0x…] [--shot-out shot]
mercs2_workshop --faithful outfit.glb --rebind-target pmc_hum_mattias [--faithful-clip 0x…] [--faithful-t 0.35]
mercs2_workshop --rebind-check outfit.glb --rebind-target pmc_hum_jen_v2 [--rebind-clip 0x…]
```

`--render` prints each draw group it considered, with its LOD mask, node, segment and diffuse status, and marks any group that is `GATED OUT, invisible in game`.

### Inject new content / write a Shipment

```bash
# Publish a NOVEL new-hash model into a patch WAD on a donor's real skeleton; each imported
# material gets its own donor draw group and its own diffuse/specular/normal textures.
# Default output vz-mod.wad next to the base WAD; SHA-256 and a load self-test are printed.
mercs2_workshop --mod-new my_bike pmc_veh_motorcycle_r71 my_bike.glb --mod-out vz-mod.wad

# Conform a multi-part model onto a FRESH skeleton (one new HIER node per part) under a new hash.
# Default output vz-mod-skel.wad; reports per-slot resolved texture counts.
mercs2_workshop --mod-skel my_heli pmc_veh_littlebird my_heli.glb

# Write a Shipment the Quartermaster builds (the scriptable half of the GUI's Export Shipment).
mercs2_workshop --export-shipment outfit.glb --rebind-target pmc_hum_mattias \
  --shipment-name my_outfit --shipment-wearer mattias --shipment-out shipment/
# then:  qm build shipment/ --corpus <mercs2-luacd/src>
```

`--export-shipment` scaffolds the folder when it is not already a Shipment, copies the source model in, and adds an `add_outfit` contribution whose `retarget.bones` map is the one the lowering uses, written as bone names. Built from the file alone, it carries only the derivable bone map; hand adjustments made in the Retarget bench are recorded by the GUI's Export Shipment.

## Reference bundle

Everything the workshop consults that is not a game file comes from one `workshop_data/` folder: `names.bin`, the registry rows, the spawnable templates, the ECS schemas, the decompiled-Lua corpora, the Ess API reference (`ess_api.json`, `ess_natives.json`, `ess_nodes.json`), the ECS component registry (`ecs_registry.tsv`) and the captioned audio inventory (`audio_manifest.json`). A folder counts only when it holds the `manifest.json` that `--pack-data` writes last; a repo checkout's committed, partial `workshop_data/` never does. Lookup order:

1. `MERCS2_WORKSHOP_DATA`
2. the Settings data folder
3. `workshop_data/` next to the executable
4. `workshop_data/` in the working directory or any parent
5. the copy downloaded into the user's cache directory

When none is found, the workshop downloads `mercs2-workshop-data.zip` from the latest release and installs it as step 5. When that fails too, the run stops with an error giving the release page and the folder to unpack the zip into. A complete bundle missing one of the five Ess / ECS / audio files, or holding a malformed one, stops the boot with an error naming the file.

Names are the bundle's `names.bin` overlaid by a curated ASET dictionary compiled into the binary (`data/aset_names.tsv`, regenerated with `wad_simulator`'s `aset_export --embed-tsv`).

`--pack-data [dir]` builds the bundle (default `workshop_data`) without needing the game. In-repo sources are read from the checkout the binary was built from: names from `data/production_names.json`, and the five Ess / ECS / audio files from the committed `workshop_data/`. The rest is copied from the notes repo's `docs/` named by `notes_docs_dir` in `.mercs2-local.toml`; when `production_names.json` is absent, names are merged from the raw corpora, which also reads the `rainbow_table` and `jul08_strings` keys. A missing key or source file stops the pack with an error naming it (exit `1`).

## Key concepts / gotchas

- **Gate scripts on output, not the exit code.** Most headless modes print a failure (`workshop: cannot open …`, `--check '…': …`) to stderr and still exit `0`. The exceptions that exit non-zero: no game archive (`2`), a reference bundle that cannot be found or read (`1`), a `--pack-data` failure (`1`), `--render-outfit(s)` errors (`1`), and an unreadable `worldentity` in `--list` / `--export-bundle` (`1`).
- **The preview renders what the engine draws.** `--render` and the window apply the engine's own draw gate, `FUN_004722a0` clauses 2 and 3 via `segment_visible`: an ANY-bit overlap of a group's `lod_mask` with the object's `view_state`, plus the destruction machine's node-enable table. A hand-rolled `lod_mask & 0x01` check once let a costume render perfectly here while its torso and arms were invisible in game (the host group sat in the 0x02 tier). Use `--render-view-state 0x02` to see an LOD tier, not only report it.
- **Injection neutralises groups by zeroing their PRMT draw count.** `--render` reads the draw counts per LOD block (keyed by rung and group, since every LOD block numbers its groups from 0) and skips zero-count groups; drawing them would show the donor's leftover head, hair and gear inside your import.
- **Loading a model always walks the LOD-block chain.** A model whose near geometry lives in a finer rung has nothing drawable in its resident block; `civ_hum_beachfemale_a`'s resident container holds only mask-0x08 (far) geometry. `--check`, `--render`, the preview and the exporters all load the full chain.
- **`--shot` and `--render` pose differently on purpose.** `--render` poses a WAD model in place (its geometry already lives in its own rig's bind space). `--shot` previews a *foreign* import and retargets across skeletons: the clip binds the target rig and its per-bone world-rotation deltas are transferred onto the import's bind pose. `--rebind-check` rebinds both ways and prints where each body part's vertices land against the target bone.
- **`--faithful` measures metres, not framing.** The renderer frames the bounding box, so a wrongly proportioned conform still fills the image. `--faithful` prints the conformed extent in metres, per-band lateral extents against the target rig's joint positions, and the medial gap between the feet.
- **Normal-map green channel.** glTF authors +Y up; a DX-era engine samples +Y down, and the mismatch inverts bump-as-dent along a limb. `--render-flip-green` tests it.
- **An unrigged import cannot be retargeted.** `--import-check` prints `rig: NONE (unrigged)` when the source carries no skin joints.
- **`--mod-new` keeps the donor's real skeleton; `--mod-skel` mints fresh bones under a new hash.** Neither overwrites the donor. `--mod-skel` reports per-slot resolved texture counts because a material whose slot stayed empty keeps the donor's texture there.
- **Nothing is discarded on bundle export.** A container holds chunks the editable view cannot carry (Havok `PHY2` hulls, the `CHDR`/`CEXE` destruction scripts, `SWIT`/`STAT`/`NODE`, `MTRL` shader params), so the bundle keeps every LOD rung's original bytes in `raw/*.ucfx` beside the glTF, and its geometry is node-local so moving a rotor node in Blender moves the rotor.
- **Skinning is not imported for static previews.** Imported meshes preview baked to their bind pose; imported textures are BC-compressed on the fly under synthetic `m2(<file>#<n>)` hashes.
- **egui is hand-bridged.** The GUI paints egui 0.28 through the engine's Scene overlay hook with a hand-rolled winit-0.29 → egui event bridge in `gui.rs` (egui-winit 0.28 targets winit 0.30). The bridge services clipboard (`PlatformOutput.copied_text`) itself via `arboard`.

## Tests

- The `retail` feature builds two game-gated integration tests that read the `vz.wad` named by `vz_wad` in the repo-root `.mercs2-local.toml` and fail when it is missing: `anim_export_parity` (each exported bone's model-space position, composed the glTF way, matches the engine's pose) and `outfit_render` (the allied elite kit `0x4D4F42B5` renders its close-up body, lists the exe's outfits, and a template bundle holds only its outfit). Run them with `cargo test -p mercs2_workshop --features retail`.
- The corpus gates in `lua_source`, `blueprint` and `missions` parse, lift and emit every script in the bundle's Lua byte-identical. They are pinned to the v0.17.0 release bundle (675 scripts in `lua/`, 39 in `lua_dlc/`); a different bundle fails them on the count.

## Modules

Binary crate; these are private modules, listed for orientation.

- `app`: the window (winit loop over the engine `Scene`, the rail and its pages, the benches, the OBJ/PNG exporter).
- `gui`: egui host, the hand-rolled event bridge, the rail glyphs and the type scale.
- `domain`: the six domains (World, Characters, Weapons, Driving, Missions, Systems); World/Characters/Weapons serve as Inspect's Lenses, the rest are rail pages.
- `index`: asset catalog, reference-bundle resolution and name resolution. `fetch`: downloads and installs the release bundle. `settings`: the persisted game-archive and bundle paths.
- `quartermaster` / `shipment`: the Shipment page and the manifest writer. `retarget`: preview-side rebind matrices over `mercs2_formats::retarget`. `import`: foreign `.obj`/`.gltf`/`.glb` import.
- `missions` / `blueprint` / `lua_source`: the Missions page, the Lua-as-graph model, and the lossless `full_moon` Lua model under it. `luaview`: the read-only Lua viewer.
- `saves` / `save_tables` / `save_inspect` / `save_flow` / `game_rules`: the Saves page, its readable table views, the Inspect window, contract state changes, and the shipped mission/reward/flow scripts run on the game's VM.
- `live`: the Live page and its lua-bridge probe.
- `audioidx` / `audioplay` / `vostream`: the captioned VO inventory, one-shot playback, and streaming PCM from `vo_stream.english.pws`.
- `essapi` / `ecsreg`: the Ess API reference and the ECS component registry from the bundle.
- `bundle`: the lossless export bundle. `publish`: background-threaded mod publishing (inject, compress, SHA-256, load self-test). `shot`: offscreen rendering (the CLI's three-angle PNGs and the Saves hero viewport).
- `texenc` / `texpng`: CPU BC1/BC3 encode and decode + PNG write.

## See also

- [mercs2_quartermaster](mercs2_quartermaster): the Shipment format/linter/builder behind the Shipment page and `--export-shipment`
- [Contribution-Kinds](Contribution-Kinds): what each contribution kind in the add-menu does
- [mercs2_engine](mercs2_engine): the renderer and `Scene` the window and offscreen modes run on
- [mercs2_formats](mercs2_formats): hashing, texture/MTRL/orchestrator parsing, model injection, retarget core, saves
- [mercs2_game](mercs2_game): the play host that boots the same engine
- [mercs2_luac](mercs2_luac): the Lua 5.1.5 compiler behind Compile
- [Shipment-Authoring](Shipment-Authoring) · [Quartermaster-Workflow](Quartermaster-Workflow): the authoring pipeline this feeds
- [mercs2_mesh](mercs2_mesh) · [mercs2_destruction](mercs2_destruction) · [mercs2_audio](mercs2_audio)
