# mercs2_workshop

A native asset workshop that runs on the *same* renderer the game boots: browse every model and texture in a Mercenaries 2 install, preview them faithfully (materials, skinning, animation clips), inspect their internals, retarget and inject new content, and assemble a Shipment — all without launching the game.

- **Kind:** binary (`cargo run -p mercs2_workshop`) — a winit/wgpu desktop app with a very large set of headless CLI modes.
- **Maturity:** mature. `main.rs` alone is ~2,200 lines of real, load-bearing code driving dozens of shipping subsystems (asset index, egui inspector, glTF import, retarget, texture codec, publish/self-test, Quartermaster dock). It has a parity test that runs against the retail WAD. This is the project's primary hands-on tool, not a scaffold.
- **Most important dependencies:** [mercs2_engine](mercs2_engine) (the renderer + `Scene`), [mercs2_formats](mercs2_formats) (hashing, texture/MTRL/orchestrator parsing, model injection, retarget core), [mercs2_quartermaster](mercs2_quartermaster) (the Shipment format/linter/builder behind the dock), [mercs2_core](mercs2_core) (ECS world types), [mercs2_bridge](mercs2_bridge), [mercs2_destruction](mercs2_destruction), [mercs2_audio](mercs2_audio); plus `wgpu`/`winit`/`egui`, `gltf`, `png`, `arboard`, `rfd`, `ureq`+`zip` (self-service reference bundle).

## What it is / why it exists

The workshop is "the engine's first dedicated developer tool." Everything the game can render, it can render — because it opens the engine's `Scene` directly rather than exporting to a neutral format and hoping the export is faithful. That single decision is the whole point: a preview that goes through the real material, skinning, LOD and destruction paths *disagrees with the game only when the game disagrees with itself*, which is what makes it a diagnostic instead of a pretty picture.

Around that renderer it grows workbenches: browse/inspect assets, an editable sandbox scene (`workshop_scene.json`), foreign-model import and retargeting onto a game skeleton, texture inspection/encode, mod publishing with a load self-test, and a Quartermaster dock that assembles a [Shipment](Shipment-Authoring). The charter roadmap (`docs/modernization/workshop_charter.md`) adds mission design, model import/fix, AV replacement, and unlock auditing.

Crucially, **every workbench action also has a headless flag**, so the same code paths are scriptable — a preview you can eyeball in the window you can also assert on in CI, and the offscreen renderer/self-tests are how "looks right here" is turned into "verified."

## Where it fits

Section: **Engine — core & hosts.** It is a *host*: like [mercs2_game](mercs2_game) it stands up the engine, but for authoring and inspection rather than play.

- **Depends on:** [mercs2_engine](mercs2_engine) for the renderer and WAD I/O; [mercs2_formats](mercs2_formats) for the on-disk formats (hash, texture/MTRL, orchestrator/state-machine, `model_inject`, retarget core, `game_paths`); [mercs2_quartermaster](mercs2_quartermaster) for the Shipment scaffold/linter/build that the dock and `--export-shipment` drive; [mercs2_core](mercs2_core) for `World`/`Transform`/`SkinPalette`; [mercs2_audio](mercs2_audio) for VO/IMA-ADPCM playback; [mercs2_destruction](mercs2_destruction) and [mercs2_bridge](mercs2_bridge).
- **Feeds:** the Quartermaster pipeline — a Shipment produced here is what `qm` and [mercs2_quartermaster](mercs2_quartermaster) consume, and what tools like [wad_builder](wad_builder) / [wad_simulator](wad_simulator) ship. Its injection modes emit patch WADs directly.
- **Related hosts/tools:** [mercs2_smuggler](mercs2_smuggler), [densify](densify), [mercs2_poc](mercs2_poc).

## Usage

```
cargo run -p mercs2_workshop            # open the window (GUI)
cargo run -p mercs2_workshop -- <flags> # headless mode (runs and exits)
```

### WAD selection (all modes)

- `--wad <path>` — override the registry-discovered `vz.wad`. Accepts an install root, its `data/` folder, or the file itself. An unresolvable `--wad` is kept *as typed* so the later open fails naming the path you gave, not silently against a different install.
- `--overlay <path>` (repeatable) — open patch WADs *on top of* the base (last-opened wins), the game's own `vz-patch.wad` mechanism. A `vz-patch.wad` sitting next to the base is auto-loaded exactly as the retail exe does; `--no-auto-patch` disables that.
- `--names <csv>` — override the name corpus used to resolve hashes to readable labels.

Resolution order when no `--wad` is given: saved setting → co-located install (a folder containing `Mercenaries2.exe`) → `$MERCS2_GAME_DIR` / `$VZ_WAD` → Windows registry. On a machine with no install the GUI asks once (native picker) and remembers; a headless run instead fails with a script-readable message.

### Headless catalogue & hashing

```bash
# Catalogue dump, substring-filtered
mercs2_workshop --wad <vz.wad> --list motorcycle

# Models grouped by vehicle class (heli, tank, car, boat, …)
mercs2_workshop --wad <vz.wad> --inventory helicopter

# Name-recovery table: one TSV row per model with the textures it binds
mercs2_workshop --wad <vz.wad> --dump-bindings > bindings.tsv

# m2-hash names (hash-hunting); or hash every line of a file
mercs2_workshop --hash pmc_veh_motorcycle_r71 pmc_hum_mattias
mercs2_workshop --hash-file exe_strings.txt
```

### Inspect one asset

```bash
# Load a model end-to-end: geometry, textures, clips, bones, LOD tiers, destruction SM, ActionTable
mercs2_workshop --wad <vz.wad> --check pmc_hum_mattias

# Dump the destruction state machine (names resolved) + HIER/SEGM correlation
mercs2_workshop --wad <vz.wad> --states pmc_bld_watertower

# Texture dims/format/mips; decode to PNG (full mip chain)
mercs2_workshop --wad <vz.wad> --tex-check pmc_veh_motorcycle_r71_dm
mercs2_workshop --wad <vz.wad> --tex-png  pmc_veh_motorcycle_r71_dm out.png
```

### Export

```bash
# OBJ + MTL + PNG textures -> workshop_export/<name>/
mercs2_workshop --wad <vz.wad> --export pmc_veh_motorcycle_r71

# LOSSLESS bundle: editable glTF + PNG skins + every LOD rung's ORIGINAL bytes + manifest
# (a whole class or one asset). Nothing is discarded — undecoded chunks survive byte-exact in raw/.
mercs2_workshop --wad <vz.wad> --export-bundle class:helicopter --out bundles/
```

### Offscreen render (visual verification without opening the GUI)

```bash
# Render a WAD asset on the engine renderer to <out>_front/_side/_threeq.png,
# through the real PRMT draw gate + LOD/destruction visibility, optionally posed by a clip.
mercs2_workshop --wad <vz.wad> --render pmc_hum_mattias --render-clip 0x... --render-out mattias
mercs2_workshop --wad <vz.wad> --render pmc_hum_mattias --render-flat   # pure white geometry

# Retargeted foreign import previews / diagnostics
mercs2_workshop --wad <vz.wad> --shot outfit.glb --rebind-target pmc_hum_mattias
mercs2_workshop --wad <vz.wad> --faithful outfit.glb --rebind-target pmc_hum_mattias
mercs2_workshop --wad <vz.wad> --rebind-check outfit.glb   # numeric convention diagnosis
```

### Inject new content / author a Shipment

```bash
# Publish a NOVEL new-hash model into a patch WAD (conformed onto a donor's skeleton),
# with a load self-test on the produced WAD.
mercs2_workshop --wad <vz.wad> --mod-new my_bike pmc_veh_motorcycle_r71 my_bike.glb --mod-out vz-mod.wad

# Conform a multi-part model onto a FRESH skeleton of novel bones minted under a new hash.
mercs2_workshop --wad <vz.wad> --mod-skel my_heli pmc_veh_littlebird my_heli.glb

# Emit a Shipment the Quartermaster consumes (the scriptable half of "Export Shipment…").
mercs2_workshop --wad <vz.wad> --export-shipment outfit.glb --rebind-target pmc_hum_mattias \
  --shipment-name my_outfit --shipment-wearer mattias --shipment-out shipment/
# then:  qm build shipment/ --corpus <mercs2-luacd/src>
```

### GUI docks

Launching with no headless flag opens the window. `--shipment <dir>` *configures* the GUI run (it opens a Shipment into the Quartermaster dock) rather than replacing it. The Quartermaster page is the UI front end to [mercs2_quartermaster](mercs2_quartermaster) — the same work `qm` does, arranged so whatever blocks the build is what you see first.

### Bundled reference data

```bash
mercs2_workshop --pack-data workshop_data/   # build the redistributable reference bundle
```

`--pack-data` deliberately does **not** require the game: its names come from committed data, and the WAD is consulted only for the fallback trim. This is what a CI runner uses to publish `workshop_data/` (names, ECS schemas, Lua corpora) so a bare downloaded binary shows real bone names instead of `0x…` hashes. If none is installed, the app fetches the released bundle over the network on first run (`fetch`).

## Key concepts / gotchas

- **The preview is only worth trusting if it renders exactly what the engine draws.** The offscreen `--render` path (and the GUI) apply the engine's *own* draw gate — `FUN_004722a0` clauses 2 and 3 via `segment_visible`: an ANY-bit overlap of a group's `lod_mask` with the object's `view_state`, plus the destruction machine's node-enable table. A hand-rolled `lod_mask & 0x01` check modelled rung 0 only and clause 3 not at all, and once shipped a costume whose torso and arms rendered perfectly here but were **invisible in game** (the host group sat in the 0x02 tier and nothing looked). Use `--render-view-state 0x02` to force a tier so LOD rungs can be *seen*, not just reported.
- **Injection neutralises groups by zeroing their PRMT draw count.** `--render` filters those out (via `model_inject::group_draw_report`) and reports zero-count ranges separately; if it drew them you would see the donor's leftover head/hair/gear inside your import and quietly disagree with the game.
- **`--shot` vs `--render` pose differently on purpose.** `--render` poses a WAD model *in place* (its geometry already lives in its own rig's bind space). `--shot` previews a *foreign* import and must retarget **across** skeletons: the clip binds the target rig and its per-bone world-rotation deltas are transferred onto the import's bind pose. Mixing the two conventions is a left/right-swap / twist bug generator — hence `--rebind-check`, which rebinds both ways and prints where each body part's verts land vs where the target bone actually is.
- **The `--faithful` conform audit measures metres, not framing.** The renderer *frames* the bbox, so a wrongly-proportioned conform still fills the image and reads as correct. `--faithful` prints the conformed extent in metres, per-anatomical-band lateral extents against the target rig's joint positions, and the medial gap between the feet — a band inboard of its driving bone is invisible at bind and gross under a clip.
- **Normal-map green channel convention.** glTF authors +Y-up; a DX-era engine samples +Y-down. The mismatch inverts bump-as-dent along a limb and reads as a broken bone. `--render-flip-green` tests it.
- **An unrigged import silently sinks a character.** `--import-check` names it explicitly: an empty `skin_joints` means the Skeleton/Retarget workbench has nothing to retarget. Catch it before injection.
- **`--mod-new` keeps the donor's real skeleton; `--mod-skel` mints fresh bones under a new hash.** Neither overwrites the donor. `--mod-skel` reports per-slot resolved texture counts because a material whose slot stayed `None` silently keeps the *donor's* texture there.
- **A model that does not resolve is reported (`resolves=0`), not skipped**, in `--dump-bindings` — "no geometry in any open wad" is itself the finding for a name hunt.
- **egui is hand-bridged.** The GUI paints egui 0.28 through the engine's Scene overlay hook, with a hand-rolled winit-0.29 → egui event bridge in `gui.rs` (egui-winit 0.28 wants winit 0.30, which the engine is not on yet). That bridge also has to service clipboard (`PlatformOutput.copied_text`) itself via `arboard`.

## See also

- [mercs2_quartermaster](mercs2_quartermaster) — the Shipment format/linter/builder behind the dock and `--export-shipment`
- [mercs2_engine](mercs2_engine) — the renderer and `Scene` the window and offscreen modes run on
- [mercs2_formats](mercs2_formats) — hashing, texture/MTRL/orchestrator parsing, model injection, retarget core
- [mercs2_game](mercs2_game) — the play host that boots the same engine
- [Shipment-Authoring](Shipment-Authoring) · [Quartermaster-Workflow](Quartermaster-Workflow) — the authoring pipeline this feeds
- [mercs2_mesh](mercs2_mesh) · [mercs2_destruction](mercs2_destruction) · [mercs2_audio](mercs2_audio)
