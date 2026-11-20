# World kinds

The kinds that change the placed world: move or re-model entities a layer already places, add new
entities or whole new layers, switch a layer on, add a far-distance TINY stand-in, swap a terrain
cell, rewrite a destructible's destruction state machine, and add a whole level the game boots by
name, or single assets of the main campaign, from PC-form containers. Several of them start from a
baseline
that `qm` extracts from the game (`qm extract-world`, `qm extract-states`, `qm extract-tiny`), which
the author edits and points the contribution at. Every kind is listed in
[Contribution-Kinds](Contribution-Kinds); where contributions sit in a manifest is
[Shipment-Authoring](Shipment-Authoring).

**Two ways a layer is named.** `edit_world`, `add_placement` and `add_layer` find their block by a
**PTHS-path needle**: the first PTHS path that contains the string, compared case-insensitively,
searching the top-mounted WAD first. A needle that is a prefix of another layer's name can match that
one first — `vz_state_pmc` matches `vz_state_pmccon004` before `vz_state_pmc_P000`, so write enough of
the path to be unique. `add_tiny_geometry` and `activate_layer` name a layer by its **name**, hashed
to the layer's ASET row.

**Placement YAML is the game's own space:** positions are left-handed Y-up metres (X east–west, Y
up, Z north–south), rotations are unit quaternions `[x, y, z, w]`.

---

## edit_world

**Data, same-hash.** Moves, rotates or re-models entities a placement layer already places, in
place.

The build loads the whole layer block the needle resolves to, applies each edit to the entity's
`Transform` and/or `ModelName` record, and re-emits the block as an overlay at the base block's own
PTHS path with its ASET rows restated, so it shadows the base. An entity is addressed by its key (a
bare `0xKEY`) or by its name in the layer's `Name` records (the name without its trailing
` 0x<key>`); where several placements share a name the lookup lands on one of them, so address by key
when names repeat. The build refuses an entity it cannot resolve, a `pos`/`quat` edit of an entity
with no `Transform`, a `model` edit of one with no `ModelName`, and an edits file that leaves the
block byte-identical to the base.

The claim is exclusive on the layer, keyed on the hash of the `layer` string as written: another
Shipment's `edit_world`, `add_placement` or `add_tiny_geometry` naming the same layer, or `add_layer`
naming it as its `template`, conflicts, since
the overlay replaces the whole block and the other's change would be absent. `qm link` does not merge
layer blocks.

| field | required | meaning |
|---|---|---|
| `layer` | yes | PTHS-path needle of the layer block: `vz_state_pmccon004`, `layers_static`, `vz_state_pmc_P000`. |
| `edits` | yes | `src/`-relative YAML edits file (below). |

**The edits file** — one mapping with one key, both levels closed to unknown fields:

| field | required | meaning |
|---|---|---|
| `edits` | yes | List of entity edits, applied in order. |
| `edits[].entity` | yes | The target: a bare `0xKEY` (the `Transform` record key) or the entity's name in this layer. |
| `edits[].pos` | no | New world position `[x, y, z]`. Absent: position unchanged. |
| `edits[].quat` | no | New rotation, unit quaternion `[x, y, z, w]`. Absent: rotation unchanged. |
| `edits[].model` | no | New model for the entity's `ModelName`: an asset name or a bare `0xHASH`. Absent: model unchanged. |

Only the fields present are written, so the file is a sparse patch: an entry with only `pos` moves
without rotating.

```yaml
- kind: edit_world
  layer: vz_state_pmc_P000
  edits: src/world/pmc_edits.yaml
```

```yaml
# src/world/pmc_edits.yaml
edits:
  - entity: "0x0012B686"   # _pmcoutpost_statuethinker: move and turn
    pos: [2555.26, -13.719806, -926.25]
    quat: [0.0, 0.92368335, 0.0, 0.38315672]
  - entity: _pmcoutpost_bld_hangar   # by name: turn only
    quat: [0.0, 0.92387953, 0.0, 0.38268343]
```

**Baseline:** `qm extract-world <layer> [--game <dir>] [--names <file>]` prints an edits file for the
layer the needle resolves to: every placement as an `entity: "0xKEY"` entry (its name as a trailing
comment) with its current `pos`, `quat` and, where it has one, `model` (a name where the name table
reverses the hash, else `0xHASH`). Redirect it to a file under `src/`, delete the entries you are not
changing, and edit the rest. It exits non-zero when no PTHS path matches or the block has no readable
placements.

**Lint:** no kind-specific rule; the edits are checked by the build.

**When:** repositioning, rotating or re-modelling placed entities. To add an entity, use
[add_placement](#add_placement); to turn a whole layer on, [activate_layer](#activate_layer).

---

## add_placement

**Data, same-hash.** Adds new entities to the block of an existing placement layer.

The entities are not inserted among the layer's own records. The build appends one new layer
sub-block carrying them to the block the needle resolves to: its `Name`, `ModelName`, `Transform`
and `flgs` data are generated for the entities, and every other descriptor body (`CHDR`, `enum`, each
COMP's `info`/`schm`, `flgt`, the per-entity `flgs` payload) is cloned from the first layer sub-block
in that block that has `Name` + `ModelName` + `Transform` COMPs. The new sub-block's entry name is
`pandemic_hash_m2(layer)`. Every original sub-block is kept byte for byte; the whole block is
re-emitted at the base block's PTHS path with one primary ASET row for each sub-block it carries.
The build refuses when the needle matches no block or the block has no sub-block to clone from.

The claim is on the hash of the `layer` string, as a key: two Shipments adding to the same layer
conflict even when their entity keys differ, and an `edit_world` of the same layer, or an
`add_layer` naming it as its `template`, conflicts with it. `qm link` does not merge layer blocks.

| field | required | meaning |
|---|---|---|
| `layer` | yes | PTHS-path needle of the layer block to add to. Its hash is also the new sub-block's entry name. |
| `entity` | yes | `src/`-relative YAML entity file (below). |

**The entity file** — one entity mapping, or a list of them (at least one):

| field | required | meaning |
|---|---|---|
| `key` | yes | The entity key (`u32`), written into each record. Choose one no placement in the game uses. |
| `model` | yes | Model the entity renders: an asset name or a bare `0xHASH`. |
| `pos` | yes | World position `[x, y, z]`. |
| `quat` | no | Rotation, unit quaternion `[x, y, z, w]`. |
| `yaw` | no | Rotation about the vertical (Y) axis in degrees. A record gives `quat` or `yaw`, never both; with neither it is unrotated. |
| `name` | no | Gameplay name; the `Name` record stores `<name> 0x<key>`. Default `modent_<key as 8 lowercase hex digits>`. |

Each record is closed to unknown fields: a field outside the table (`position:`, `orientation:`)
is refused by name, and in a list the message gives the index of the record. A record with both `quat` and `yaw`, an
empty list, a file that is not YAML, and a document that is neither a mapping nor a list are
refused too; the build names the file.

```yaml
- kind: add_placement
  layer: vz_state_pmc_livedin
  entity: src/world/pmc_livedin_crate.yaml
```

```yaml
# src/world/pmc_livedin_crate.yaml
key: 0x0FF00011
name: qm_showcase_livedin_crate
model: vz_deliverycrate
pos: [2560.26, -13.18, -931.25]
yaw: 0
```

**Lint:** `M0198` (needs the game, error) — a key two records of the entity file share, or a key
the target layer's block already places in a `Transform`, `ModelName` or `Name` record. Retail
places every entity key once. `qm lint --with-game` and `qm build` both report it.

**When:** a few new props or objects in a layer the game already loads.

---

## add_layer

**Data, additive.** Mints a whole new placement layer, under a name of your choosing, carrying your
entities.

Built exactly like [add_placement](#add_placement), with two differences: `template` is the needle
of the block the new sub-block is appended to and cloned from, and the new sub-block's entry name is
`pandemic_hash_m2(name)`, with a layer ASET row under that hash. Pair it with
[activate_layer](#activate_layer), which marks the layer for addition by the same name.

Two claims, both keys: one on `name`, so two Shipments minting the same layer name conflict; and
one on the `template` string, claimed as an `add_placement`'s `layer` is, because the template's
whole block is re-emitted at its base PTHS path. Another Shipment's `add_placement`, `add_layer` or
`edit_world` on the same template string conflicts.

| field | required | meaning |
|---|---|---|
| `name` | yes | The new layer's name; `pandemic_hash_m2(name)` is its entry name and ASET key. |
| `template` | yes | PTHS-path needle of the existing layer block whose COMP scaffolding is cloned and to which the new sub-block is appended. `layers_static` is a common choice. |
| `entities` | yes | `src/`-relative YAML entity file, in [add_placement](#add_placement)'s format (one entity or a list). |

```yaml
- kind: add_layer
  name: vz_state_qm_showcase
  template: vz_state_pmccon040
  entities: src/world/qm_showcase_layer.yaml

- kind: activate_layer
  layer: vz_state_qm_showcase
```

```yaml
# src/world/qm_showcase_layer.yaml
- key: 0x0FF00010
  name: qm_showcase_crate
  model: vz_deliverycrate
  pos: [2565.26, -13.18, -926.25]
  yaw: 30
```

**Lint:** `M0198` (needs the game, error) — a key two records of the entity file share.

**When:** a self-contained set of placements that should be switched on as a unit — a mission's
props, an alternate state of an area.

---

## activate_layer

**Script.** Switches a world-state layer on for the whole playthrough, the way a vanilla contract
does: `MrxLayerManager.MarkForRemoval` for each layer it supersedes, then
`MrxLayerManager.MarkForAddition` for the layer.

There is no Data half and no append to a shipped script. The marks are baked into `qm_modloader`, a
script the Quartermaster mints in the scripts block beside `wifpmcinterior` (the same loader
[Kinds-UI-and-Movies](Kinds-UI-and-Movies#add_ui)'s `add_ui` uses). qm's world entry, spliced onto
the master script, loads `qm_modloader` as a library at qm's `world.scripts_loaded` hook. Each
activation is subscribed to qm's `world.begin` hook, when player-visible gameplay first starts in a
world, under the Shipment that declared it, and runs once per Lua VM: its `MarkForRemoval` calls
first, then its `MarkForAddition`. Nothing wraps a mark in `pcall` or tests that `MrxLayerManager`
exists: an error in a mark stops the game with a message naming the Shipment.

In `qm link` every Shipment's activations are baked into the one loader in load order, and within
one Shipment by `layer`. Because it links Lua, a Shipment with an `activate_layer` needs the corpus
at build time, like the [Kinds-Script](Kinds-Script) kinds.

Case does not matter in a layer name — `MrxLayerManager` lowercases it and the name hash folds case
— but the spelling must name a layer the game holds. `MarkForAddition` records any name, so a
misspelled one does nothing at runtime and reports nothing.

| field | required | meaning |
|---|---|---|
| `layer` | yes | The layer to mark for addition, by name: `vz_state_pmccon004_destroyed`. |
| `replaces` | no | Layers to mark for removal first — the pristine or prior state this one supersedes. Default: none. |

```yaml
- kind: activate_layer
  layer: vz_state_pmccon004_destroyed
  replaces: [vz_state_pmccon004_pristine]
```

**Lint:** `M0194` (needs the game, warning) — `layer` or a `replaces` entry has no layer ASET row
(type id 9) in the game stack, so the mark reaches nothing. An [add_layer](#add_layer) in the same
install can supply a layer this check does not see.

**When:** a world-state overlay that should be on for the whole game, or the switch for a layer
minted with [add_layer](#add_layer).

---

## add_tiny_geometry

**Data, additive.** Adds a TINY far-distance stand-in: one model drawn in place of the world objects
of one 200 m grid cell when they are far away, plus the `TinyGeometryObject` placement that loads it.

The grid is 40 × 40 cells of 200 m covering x and z from −4000 to 4000: `col = floor((x + 4000) /
200)`, `row = floor((z + 4000) / 200)`. Each primitive of the model is drawn while its object is
intact (role `intact`, shader `PgMeshTinyVP`) or ruined (role `ruined`, `PgMeshTinyVP_Ruin`), and
each vertex names, through its slot, which object of `objects` it belongs to.

The build:

- resolves each `objects` entry to a GUID — a bare `0xGUID`, or the name of exactly one placement of
  `layer` — and requires every object to be placed in the cell (by its placement in `layer` when it
  has one, otherwise by any layer's);
- plans the stand-in's slot list: the objects' GUIDs ascending, with filler GUIDs the game does not
  use at every slot ≡ 3 (mod 4), which the TINY shaders cannot read reliably;
- builds the TINY model from the glTF (positions, normals and texture coordinates stored as half
  floats) and ships it as a single-asset block under the name
  `<layer>_tinygeometry_tgr<RR>_tgc<CC>_0x<key>` (two-digit row and column, key as 8 lowercase hex
  digits);
- adds the placement — keyed `key`, named `tinygeometry_tgr<RR>_tgc<CC>`, at the cell's centre
  `(-3900 + 200·col, 0, -3900 + 200·row)`, unrotated — to the layer found by its ASET row, and
  re-emits that layer's block as an overlay at its PTHS path. All of one Shipment's stand-ins in one
  block share one overlay.

Each material's texture must be in the game or be an [add_texture](Kinds-Models-and-Textures#add_texture)
of the same Shipment.

The claims: the stand-in model's name (a key); the cell of the layer (exclusive — two stand-ins for
one cell draw its objects twice); and the layer itself, once per Shipment, so another Shipment's
`add_tiny_geometry`, `add_placement` or `edit_world` on the same layer conflicts.

| field | required | meaning |
|---|---|---|
| `layer` | yes | The layer the placement goes into, by name: `vz_pmc_tiny`, `vz_state_mar_city_pristine`. |
| `cell` | yes | The grid cell, `{ row, col }`, each 0..39 (`row` from z, `col` from x). |
| `key` | yes | The placement's entity key (`u32`). No placement in the game may already use it. |
| `objects` | yes | The world objects the stand-in draws, 1 to 192 of them, each a bare `0xGUID` or the name of one placement in `layer`. A vertex's slot indexes this list. |
| `model` | yes | `src/`-relative `.glb` / `.gltf` (below). |

**The model.** Per primitive and per material:

| element | requirement |
|---|---|
| primitive `extras.tiny_role` | `intact` or `ruined`. |
| primitive `_TINY_SLOT` attribute | Per vertex, the index into `objects` of the object it draws. Every vertex of a triangle carries the same slot. |
| primitive attributes | `NORMAL` and `TEXCOORD_0` present; at most 65,535 vertices; a material assigned. |
| material `alphaMode` | `OPAQUE` or `MASK` (alpha-tested). `BLEND` is refused. |
| material `extras.texture` | Required: the diffuse texture, a name or a bare `0xHASH`. |
| material `extras.pixel_shader` | Optional: the pixel shader name. Absent, the shader the naming convention gives a one-texture material is used. |
| materials | Every material is drawn by at least one primitive. |

```yaml
- kind: add_tiny_geometry
  layer: vz_pmc_tiny
  cell: { row: 15, col: 33 }
  key: 267386898
  objects: ["0x000AFFAC", "0x00126427"]
  model: src/tiny/vz_pmc_tiny_tgr15_tgc33.glb
```

**Baseline:** `qm extract-tiny <model> --out <shipment dir> [--game <dir>] [--names <file>]` takes a
game stand-in apart. `<model>` is the stand-in's model name
(`vz_state_pmc_pristine_tinygeometry_tgr15_tgc33_0x00143d9d`); the layer, cell and key are read from
it, and the layer must hold that placement. It writes `<out>/src/<model>.glb` — one triangle-strip
primitive per group with `_TINY_SLOT` and `extras.tiny_role`, each material with its `alphaMode`,
`extras.texture` and `extras.pixel_shader` — and prints the `add_tiny_geometry` contribution that
rebuilds it, with the objects as `0xGUID`s.

**Lint:** hermetic — `M0240` more than 192 objects, or none; `M0241` one object named twice; `M0242`
a vertex with no slot or a slot past the objects; `M0243` a triangle spanning two slots; `M0244` a
primitive with no role or another role; `M0249` a cell outside the 40 × 40 grid; `M0251` the model
does not read as a TINY source (shape and material requirements above). With the game — `M0245` an
object that does not resolve or is not placed in the cell, or a layer the game lacks; `M0246` more
stand-ins than the 1,400 slot lists the registry holds; `M0247` the layer already has a stand-in for
the cell; `M0250` the key is already a placement, or another stand-in's key in this Shipment.

**When:** an area changed far enough that its distant silhouette should change too, or a cell the
game leaves without a stand-in.

---

## replace_terrain_cell

**Data, same-hash.** Replaces one terrain cell the game ships with pre-encoded bytes you supply
(heightmap and MOPP-baked collision).

The file is shipped verbatim as the cell's container: a single-asset block
`blocks\VZ\mod_<hash>.block` with one primary ASET row of the terrain-mesh type (type id 32, type
hash `0x7C569307`), under `target`'s hash. Nothing is encoded and nothing is read from the game for
this kind. The emitted WAD's self-check does read the container — a file whose `MTRL` does not parse
as a UCFX container fails the build as `M0235` — so `cell` must be a real cell container, not raw
heightmap bytes. Two Shipments replacing the same cell conflict.

| field | required | meaning |
|---|---|---|
| `target` | yes | The terrain cell asset, by name or bare `0xHASH`. |
| `cell` | yes | `src/`-relative file: the complete cell container, copied verbatim. |

```yaml
- kind: replace_terrain_cell
  target: "0xFA850000"
  cell: src/terrain/r06_c16_empty_mopp.ucfx
```

**Lint:** no kind-specific rule.

**When:** you have produced an edited cell container with external tools (for example a re-baked
MOPP) and need it to shadow the shipped cell.

---

## edit_state_machine

**Data, same-hash.** Rewrites the destruction state machine of a destructible model: its switch
nodes, their named states, and each state's Enter and Exit command scripts.

The build reads the target's model container from the game, refuses a model that carries no
destruction family (`SWIT` / `NODE` / `STAT` / `CHDR` / `CEXE`), parses the states file and
regenerates the whole destruction family from it, in retail's canonical layout: an `INFO` with the
switch and node counts, per node a `NODE`, per state a `STAT` followed by a `CHDR` + `CEXE` for its
Enter list and then one for its Exit list, each only when that list is not empty, with the
container's checksum recomputed. `SWIT` goes right after `INFO` when the base has it there and last
otherwise; a base family with no `SWIT` gets none. Node and state counts may differ from the base,
so an edit can add or remove nodes and states. The edited container ships alone in a single-model
block `blocks\VZ\mod_<hash>.block`, with the base entry's `field_c` and the base ASET row's LOD chain
copied: `_P000` points at the new block and the finer rungs are remapped or set to the sentinel, so
none of the model's block-mates is carried and no rung dangles. An unchanged extracted file
reproduces the base container byte for byte.

A state's name hash is the address the engine's `SetState` transitions use, shared by every
destructible (`InitState`, `InitDestroyedState`, `InitDamagedState`, `PristineState`,
`DamagedState`, `StartDestroyedState`, `DestroyedState`, `GoneState`, plus three observed hashes
with no recovered name: `0x381BE6A4`, `0xCE603754`, `0xA530B827`). A state named outside that
vocabulary and outside the base model's own states ships, but the damage system never transitions
into it; the build logs a `WARNING (M0193)` line for each.

Two Shipments editing one model's machine conflict.

| field | required | meaning |
|---|---|---|
| `target` | yes | The destructible model, by name or bare `0xHASH`. |
| `states` | yes | `src/`-relative YAML states file (below). |

**The states file** — the top level is closed to unknown fields:

| field | required | meaning |
|---|---|---|
| `nodes` | yes | The switch nodes, in order. |
| `nodes[].name` | yes | The node's name: a token (below). |
| `nodes[].states` | yes | The node's states, in order. |
| `nodes[].states[].name` | yes | The state's name: a token. |
| `nodes[].states[].enter` | no | The Enter command script, a list of tokens. Default empty. |
| `nodes[].states[].exit` | no | The Exit command script, a list of tokens. Default empty. |
| `switch_slots` | no | The `SWIT` list, a list of tokens. Default empty. |

A **token** is a plain integer (the `1` / `2` / `3` script opcodes, or any small value) or a string:
a bare `0xHHHHHHHH` is that value, anything else is a name and is hashed with `pandemic_hash_m2`.
Quote a hex token (`'0x9B31491A'`) so YAML reads it as a string.

```yaml
- kind: edit_state_machine
  target: global_signstopa
  states: src/states/global_signstopa.yaml
```

```yaml
# src/states/global_signstopa.yaml (excerpt of an extracted baseline)
nodes:
- name: piece1a
  states:
  - name: InitState
    enter: [1, PristineState, 1, piece1a, 2, '0x9B31491A', 3]
    exit: []
  - name: DestroyedState
    enter: [1, 0, 1, piece1a_pristine, 2, '0x9228E8A2', 3]
    exit: [1, piece1a_pristine, 2, '0x07EAD185', 3]
switch_slots:
- piece1a_pristine
- piece1a_ruin
```

**Baseline:** `qm extract-states <target> [--game <dir>] [--names <file>]` prints the model's machine
as a states file: every node and state, command scripts as token lists, each value spelled as its
name where it reverses (the state vocabulary always, other hashes through the name table and only
when the name re-hashes to the value), as a plain integer below 256, and as a quoted `0xHHHHHHHH`
otherwise. Redirect it to a file under `src/` and edit it; start every edit from this baseline so the
shape and the state identities are the model's own. It exits non-zero for a target that is not a
model in the game stack or carries no destruction state machine.

**Lint:** `M0130` (warning) — `target` is a bare hash the name table can name. `M0193` (build log,
warning) — a state outside the vocabulary and the base model's states.

**When:** changing what a destructible does when it is damaged or destroyed — what it shows, hides
or spawns in each state.

---

## add_level

**Data, additive (two WADs of its own).** A level the game boots by name, compiled from the
Shipment's [level_asset](#level_asset) rows.

For a level `L` the engine opens `.\Data\L.wad`, then `.\Data\L-patch.wad` above it, and no other
level WAD. A level uses the base game's scripts and models, so `qm build` writes three placements:

| placement | what |
|---|---|
| `level_patch` → `data/<name>-patch.wad` | The compiled blocks of the level's rows, stamped with `vz.wad`'s `CSUM` row. |
| `stream_copy` `data/vz.wad` → `data/<name>.wad` | A copy of `vz.wad` the deploy step makes, recorded with the size and sha256 of the file the build read. The level's assets win over it; everything else resolves from it. |
| `game_folder` → `DLC/<name>/Data/Audios/<file>` | One per `streams` entry: the level's own folder, never the game's `data/Audios`. |

`vz.wad` itself is not changed. The engine mounts no `vz-patch.wad` in a level, so `qm link`
compiles each level's whole patch for the installed set: `vz.wad`'s scripts blocks are read with
the level's assets in place of their twins, the set's scripts, effects and templates are linked into
them, and qm's hooks are spliced onto the level's own master script `<name>` rather than onto `vz`'s.
The link fails, naming the hook, when the master does not define a function a hook wraps or returns
from its top level.

The build needs the game stack and refuses, listing each one:

- rows that hold no script `<name>` and no layer `<name>_base` — the two assets the level bootstrap
  loads first;
- a script a script's `DEPS` names, or a texture a model's `MTRL` names, that neither the rows nor
  the game stack holds;
- a pixel shader a material names, or a vertex shader a model's group or a terrain draw names, that
  retail does not register;
- a streamed wavebank with no file in `streams`, a file whose stem is no streamed wavebank's entry,
  and a stream the game ships (`music.pws`, `ambience.pws`, `vo_stream.<language>.pws`).

What Lua asks for by a name it computes is not visible to the build. Two Shipments adding the same
level name conflict.

| field | required | meaning |
|---|---|---|
| `name` | yes | The name the game boots it by: its master script and its `<name>_base` layer. A lowercase `[a-z0-9_]` token, not the name of a WAD the game ships (`vz`, `shell`, `loading`, `english`, `french`, `german`, `italian`, `spanish`, `japanese`, `russian`). |
| `display` | yes | The map name on the Extras page. Recorded in the placement; not written into the WAD. |
| `mission` | no | The line under the map name on the Extras page, literal text. Omitted, an empty line. |
| `details` | no | The description on the Extras page, literal text. Omitted, an empty line. |
| `date` | no | `YYYY-MM-DD`: the date the Extras page shows (`month/day/year`) and sorts by. Omitted, the page shows `//`. |
| `streams` | no | `src/`-relative `.pws` files, one per streamed wavebank of the level, each named for that wavebank's entry. Default none. |
| `from` | no | The `id` of a [fetch_package](#fetch_package) whose conversion is the whole level: every asset it carries becomes a `level_asset` row of this level and its streams the level's streams, at build. With it, `streams` is empty and no `level_asset` row of the level is written by hand. |

```yaml
- kind: add_level
  name: dlc01
  display: Blow It Up Again
  mission: Blow It Up Again Pack
  details: Blow it up again with four new explosive missions!
  date: 2008-11-25
  streams:
    - src/level/Audios/dlctest_streaming.pws
```

**The Extras page.** Extras ▸ Downloadable Content lists every installed level; picking one, then a
hero, starts it. `qm link` does this for the set, and a Shipment writes nothing for it:

- The page shows `display`, `date`, `mission` and `details`, and sorts the list itself (SHELL's
  `sortDLCbyDate` / `sortDLCbyName`), four entries to a screen.
- `qm link` edits the game's own `SHELL` movie, read from `shell.wad`, so the page is reachable on
  PC and its hero pick starts the level. The edit is qm's `data/shell_extras.tsv`; a `SHELL` that is
  not retail's fails the link. The edited `SHELL` ships in the shell patch, so an
  [add_movie](Kinds-UI-and-Movies#add_movie) or [add_ui](Kinds-UI-and-Movies#add_ui) of `SHELL`
  beside a level is refused.
- qm's front-end loader adds the entries when the page opens and starts the level chosen. A name it
  did not list fails, naming it.

**Lint:** `M0311` (error) — `name` is not a lowercase token or is a shipped WAD's name, a
`streams` file is not a `.pws` or is a stream the game ships, or `date` is not a `YYYY-MM-DD`
calendar date. `M0316` (error) — a `from` that names
no `fetch_package` of the Shipment, a `from` with `streams`, or a `from` with hand-written
`level_asset` rows.

**When:** shipping a level of its own — a ported DLC level, or one built from extracted assets.

---

## level_asset

**Data.** One asset of an [add_level](#add_level) of this Shipment, or of the main campaign
(`level: vz`), as the PC container form of its type. Its bytes are carried as written, so any type
the engine loads can be carried; nothing is re-encoded.

**Rungs.** `rungs` is the asset's LOD chain, coarsest first. Each rung names the block it streams
in by its path stem, and the stem's `_P00N` is the rung: rung *i* must be in a `_P00<i>` block, so a
chain starts at `_P000` and has no gap. Every asset naming one block ships in that block, as
`blocks\<level>\<stem>.block`; the build writes each rung's chunk table word (the bytes of the rungs
before it) and the asset's ASET row in the block of its first rung. A block may not hold one name and
type twice.

**Rows of an `add_level`** reach only that level, so they may use a name the base game also uses;
Venezuela keeps its own. They compile with their `add_level`.

**Rows of `level: vz`** need no `add_level`. The asset ships in the Shipment's overlay with its own
ASET row, its blocks numbered after the overlay's other blocks. It only adds: the build refuses,
listing each one, an asset whose name and type `vz.wad` holds, a script, texture or shader reference
that neither the Shipment's `level: vz` rows nor the game resolves, and a streamed wavebank that no
[load_sound](Kinds-Audio#load_sound) of the Shipment opens a stream for. A row whose block `vz.wad` already has
ships only through `qm link`, which adds it to its own copy of that block; a standalone `qm build`
logs that it leaves it out. Two Shipments adding one `level: vz` asset conflict.

**The worldentity row.** A `level: vz` row of `type: world_entity_data` ships no container. It lists
`templates` of its container to append to the game's worldentity, each under the key it has in the
container, so the links between the listed templates stay as the container wrote them; `edits` sets
fields of listed templates first, by template name, then class, then field, with values as the
[template form](Kinds-Shaders-and-FX#the-template-form) writes them. The container may be a console
level's compact one; it is read by the class layouts of `vz.wad`. The build and the link refuse,
listing each one: a template name the container has no template of, or more than one; a key the
game's worldentity or another Shipment's added template already uses; a template key that a record
of a listed template holds, that is not listed, and that the game does not hold under the same
name; an edit of a class the template holds no record of or more than one record of, or of a field
that record lacks. Each listed template is a key across the set, shared with
[add_fx](Kinds-Shaders-and-FX#add_fx)'s template names.

| field | required | meaning |
|---|---|---|
| `level` | yes | The `add_level` of this Shipment it belongs to, or `vz`. |
| `type` | yes | The asset type, as the WAD's type table names it: `model`, `texture`, `script`, `world_entity_data`, … |
| `name` | yes | The asset name, or a bare `0xHHHHHHHH` hash. |
| `rungs` | yes, unless `from` | The LOD chain, coarsest first, each `{ block, file }` (below). At least one. |
| `from` | no | The `id` of a [fetch_package](#fetch_package) whose conversion holds the asset: its rungs are that asset's rungs in the conversion, at build. With it, `rungs` is absent. |
| `templates` | `level: vz` worldentity: yes; otherwise absent | The template names to append. |
| `edits` | no | With `templates`: template name → class → field → value. |

Each rung — closed to other fields:

| field | required | meaning |
|---|---|---|
| `block` | yes | The block's path stem, one ASCII path component ending `_P00N_Qn`: `c30457-c20204_P001_Q2`. |
| `file` | yes | `src/`-relative chunk, in PC form. |

```yaml
- kind: level_asset
  level: dlc01
  type: model
  name: "0x86EDD514"
  rungs:
    - { block: dlc_al_veh_tank_m1a3_P000_Q3, file: src/level/model/0x86EDD514.0.ucfx }
    - { block: dlc_al_veh_tank_m1a3_P001_Q2, file: src/level/model/0x86EDD514.1.ucfx }

- kind: level_asset
  level: vz
  type: world_entity_data
  name: "0x50075B3B"
  rungs: [{ block: resident_P000_Q3, file: src/level/world_entity_data/0x50075B3B.0.ucfx }]
  templates:
    - DLC_M1A3
    - Vehicle Seat (DLC M1A3) (Driver)
```

An `edits` map has the shape `<template name>: { <class>: { <field>: <value> } }`; a field is a name
or a quoted `"0xHHHHHHHH"`.

**Lint:** `M0311` (error) — a `level` this Shipment does not add and that is not `vz`; a `type` the
type table does not name; no rungs and no `from`; a rung `block` that is not one path component ending `_P00N_Qn`,
or whose rung is not its place in the chain; a `level: vz` worldentity row without `templates`;
`templates` on any other row; a worldentity row of more than one rung; an empty template name or one
template named twice; `edits` of a template `templates` does not list. With the game, the
worldentity row's template refusals above are `M0311` as well; the other `level: vz` refusals are
build errors. `M0316` (error) — both `rungs` and `from`, or a `from` that names no `fetch_package`
of the Shipment.

**When:** carrying the assets of an [add_level](#add_level), or adding an asset or vehicle templates
to the main campaign from a container you already have in PC form.

---

## fetch_package

**Data, never shipped.** A package the player's machine downloads and converts at build. A `from:`
on an [add_level](#add_level) or a [level_asset](#level_asset) names it by `id`. Before build,
preflight and link see the Shipment, qm checks the row, fetches the file into its cache, checks its
size and sha256, converts it against the player's `vz.wad`, and rewrites every `from:` row into the
rows the conversion produced. A size or sha256 mismatch fails the build.

The cache is `QM_CACHE_DIR` when set, else the per-user cache folder (`%LOCALAPPDATA%` on Windows,
`~/Library/Caches` on macOS, `$XDG_CACHE_HOME` or `~/.cache` elsewhere). It holds the downloaded
file under its sha256 and each conversion keyed by qm's version, the package's sha256 and the
`vz.wad`'s sha256. `--package <id>=<path>` gives a local copy instead of downloading it; the copy is
checked against `size` and `sha256` like a download.

| field | required | meaning |
|---|---|---|
| `id` | yes | What `from:` names: a lowercase `[a-z0-9_]` token, unique in the Shipment. |
| `format` | yes | The converter that reads it. `ps3_dlc_pkg`: a PS3 PSN `.pkg` of a Mercenaries 2 DLC, converted by `dlc_port`. |
| `url` | yes | Where it is downloaded from: `http://` or `https://`, with a host. |
| `sha256` | yes | The file's sha256, 64 lowercase hex digits. |
| `size` | yes | The file's size in bytes, not zero. |

```yaml
- kind: fetch_package
  id: biua_ps3
  format: ps3_dlc_pkg
  url: http://zeus.dl.playstation.net/cdn/UP0006/BLUS30056_00/1ntHdj11R8gYK1qjpRcpRGHI3bEQBhL6i616GVXFV8bh78m4U6iSVyAiYJ4q9RNv6JnuURsk8CN8WWTLSdJU9cT631f4tHSHg7XBs.pkg
  sha256: d62081de1b9efbc484766fb586adba04b03edd5f8571ed03cf6e722bd70263e4
  size: 407578320

- kind: add_level
  name: dlc01
  display: Blow It Up Again
  from: biua_ps3
```

**Lint:** `M0316` (error) — an `id` that is not a lowercase token or is repeated, a `url` that is not
an `http(s)://` URL with a host, a `sha256` that is not 64 lowercase hex digits, a zero `size`, or a
package no `from:` names. Lint never touches the network.

**When:** a level or asset whose bytes the Shipment may not carry, converted from a file the player
downloads.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by family
- [Kinds-Script](Kinds-Script) — the Lua kinds, and what linking needs
- [Kinds-Models-and-Textures](Kinds-Models-and-Textures) — `add_texture` for a stand-in's texture, and the model kinds
- [Kinds-Shaders-and-FX](Kinds-Shaders-and-FX) — the template form a `level_asset`'s `edits` values follow
- [Kinds-Audio](Kinds-Audio) — `load_sound`, which opens a `level: vz` streamed wavebank's stream
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — building, linking, and the exit-code contract
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
