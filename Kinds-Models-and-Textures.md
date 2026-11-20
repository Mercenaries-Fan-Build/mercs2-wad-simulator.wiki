# Models and Textures

The Data-layer kinds that put meshes, skins, textures and collision into the game: a wardrobe outfit,
a model of your own on a donor's rig, an added or replaced texture (including the `vfx` effects atlas), and a
model's collision swapped in place. For the full list of kinds see
[Contribution-Kinds](Contribution-Kinds); for where contributions sit in a manifest see
[Shipment-Authoring](Shipment-Authoring).

Anywhere a field references an existing asset (`target`, `donor`), a **name** (hashed with
`pandemic_hash_m2`) and a bare **`0xHHHHHHHH`** hash are both legal; both go through one resolver
(`asset_hash`, `src/manifest.rs`). When a name table is loaded, the linter offers the name back for a
hash it can reverse in `replace_texture.target` and in `donor` (M0130) — a suggestion, not an error.

Every `src/` path below is checked by M0110 (the file does not exist), M0111 (absolute, or escapes the
Shipment root) and M0112 (not under `src/`, a warning). Each model, texture or collision block these
kinds emit carries one primary, single-block ASET row (both LOD rung halves at their sentinels) and
ships at `blocks\VZ\mod_<hash>.block` in the Shipment overlay. The one exception is a repaint of the
`vfx` atlas, which is written into the resident block (see [replace_texture](#replace_texture)).

---

## add_outfit

**Data + Script, additive.** A wardrobe outfit. Two forms, decided by whether a `model` file is given:

- **With `model`**: a novel mesh is injected onto a donor hero's rig under `name`, and its wardrobe row
  is added — the custom-skin path.
- **Without `model`**: nothing is injected and no hash is minted. `name` is a model the game already
  ships, and the contribution adds only the wardrobe row, so the player can wear an existing character.

Both forms produce the same Script half, which the link generates for the whole installed set
(`src/outfits.rs`). The wardrobe (`_tOutfits` in `wifpmcinterior`) saves the picked row `i` as the
costume byte `i - 1`, and the join puts that byte back on through the player script's character map
(`mrxplayer`), whose entry `k` is the model of row `k + 1`. Both are lists by position, so `qm link`
reads the level's retail wardrobe and character map from the bytecode it is linking and generates them
for the set:

- **One list per hero, per level.** The retail rows in retail order, then each installed outfit offered
  to that hero, in load order (a Shipment's own outfits in manifest order). The character map is
  regenerated to match and installed with the player script's `SetCharacterMap`, with the retail map's
  models that no wardrobe row offers after the added ones. The same set gives the same lists on every
  machine.
- **Always listed.** An added outfit is listed whatever the unlock count; retail outfits keep their
  unlock order.
- **Saves remember which outfit.** A save also records the worn outfit by name (the retail `Name`, or the
  Shipment and `slug`), and loading it puts the costume byte back where that outfit is in the set's
  lists; an outfit no longer installed restores as the hero's own model.
- **Refusals.** `qm link` refuses a `slug` equal to a retail outfit's `Name` for a hero it is offered to,
  and the same `slug` twice from one Shipment for one hero (`outfits::generate`). Two Shipments may share
  a slug: a row's identity is its Shipment and slug.

The generated code is spliced onto `wifpmcinterior`, `mrxplayer` and the level's master script, and an
outfit claims those three scripts (`src/blast.rs`). A `briefing_safe: false` outfit in a level whose
wardrobe has no `IsCostumeBriefingSafe` (`vz`) also gets a briefing guard spliced onto `mrxbriefing`; in
a level whose briefing honours `bNoBriefing` (`dlc01`), the row carries the flag and the level's own
guard acts on it (`src/outfits.rs`). Because the outfit code is linked into `vz.wad`'s
scripts, building either form needs the game install and the decompiled Lua corpus (`--corpus` /
`--workshop-data`).

With `model`, the Data half lowers in one of two ways:

- **with `retarget:`** — the skinned path: the source rig is re-posed onto the donor's, and `textures:`
  becomes the outfit's own skin. Each supplied map ships as its own resident texture
  `<name>_dm` / `<name>_sm` / `<name>_nm` and every donor material's hash at that MTRL slot is
  repointed onto it. With no `textures:` and no `single_group`, the glTF's own embedded per-material
  diffuse maps ship instead (`<name>_m<N>_dm`, plus a shared matte specular `<name>_matte_sm`).
- **without `retarget:`** — the rigid path: the mesh is hosted in donor draw group 0 and wears the
  donor's materials. `textures:` is refused on this path (the build error says to add `retarget:` or drop
  `textures:`), because no MTRL repoint happens here and the outfit would silently wear the donor's skin.

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → `_tOutfits.Model`, what `Player.SetOutfit` receives. With `model`, the name of the minted asset; without it, the name of a model the game ships. |
| `slug` | yes | `_tOutfits.Name`: with the Shipment's name, the outfit's identity in a save. Unique among one Shipment's outfits for a hero, and never a retail outfit's `Name` for a hero it is offered to; two Shipments may share one (retail reuses `Original` and `ChickenSuit` across heroes). |
| `display` | yes | `_tOutfits.PlayerVisibleName`, the text the wardrobe shows. |
| `wearer` | yes | The heroes whose wardrobe offers it: one hero (`wearer: mattias`) or a list (`wearer: [chris, jen, mattias]`). Each is `mattias`, `chris`, `jen` or `jennifer` (case-insensitive); `jen` and `jennifer` are one hero, the runtime key `_tOutfits.jennifer`. A list names each hero, so a hero added later is not offered it. |
| `chatter` | no | The chatter set the hero speaks with while wearing it (`Human.SetChatterSet`), one of qm's `data/chatter_sets.tsv`. Set on the join and on a wardrobe change; changing to an outfit without one gives the hero its own set back. |
| `levels` | no | The levels whose wardrobes offer it: `vz` or a level a Shipment of the set adds with [add_level](Kinds-World#add_level). Omitted: the main campaign (`vz`) alone. |
| `briefing_safe` | no, default `true` | `false`: before a briefing cutscene the hero is put back in its own model, and in the outfit again after, as the DLC does for its costumes (`bNoBriefing`). |
| `model` | no | `src/`-relative model file to inject. Omit to wear a model the game already ships. |
| `donor` | no | The hero model whose rig and materials are borrowed (read, never written). Omit to auto-pick `pmc_hum_<wearer>` (`pmc_hum_mattias`, `pmc_hum_chris`, `pmc_hum_jen`) — for a list, the first listed hero's — which the build checks is in the game. Injection only. |
| `textures` | no | The outfit's own skin, `src/`-relative PNGs; see [Textures](#textures). Needs `retarget:`. Injection only. |
| `retarget` | no | Cross-rig bone remap; selects the skinned path. See [Retarget](#retarget). Injection only. |
| `single_group` | no, default `false` | Skinned path only. Put the whole mesh in one donor draw group wearing the source's own retargeted weights, instead of the multi-group split. For a dense foreign rig (50+ bones) that renders unstably on the split; it trades per-material textures for placement stability. With no `textures:`, the glTF's diffuse maps are baked into one atlas `<name>_dm`. |

```yaml
# With a model: inject a custom skin onto Mattias's rig.
- kind: add_outfit
  name: sean_devlin
  slug: SeanDevlin
  display: Sean Devlin
  wearer: mattias
  model: src/sean/sean.glb
  donor: pmc_hum_mattias
  retarget: { from: valve }
  textures:
    diffuse: src/sean/sean_d.png
    normal: src/sean/sean_n.png

# Without a model: a wardrobe row for a model the game already ships, offered to two heroes,
# kept out of briefings.
- kind: add_outfit
  name: pmc_hum_mattias_v3
  slug: QmMetalHead
  display: MetalHead
  wearer: [mattias, chris]
  briefing_safe: false
```

**Lint:** `M0140` — a listed `wearer` is not a wardrobe hero (the row would land in a table nothing
reads). `M0141` — `wearer` is an empty list, or names one hero twice (`jen` and `jennifer` are one).
`M0142` — `chatter` is not a set in qm's `data/chatter_sets.tsv` (`Human.SetChatterSet` takes any name,
and an unknown one does nothing). `M0143` — `levels` is an empty list or names a level twice. `M0130` —
`donor` written as a hash the name table can name. In the load plan (`src/compat.rs`): `M0263` — a level
in `levels` that is neither `vz` nor a level a Shipment of the set adds; `M0264` — a `chatter` outfit
when no Shipment of the set declares `Human.SetChatterSet` in a `native_hook`'s `touches`, a binding the
game does not register.

**When:** an extra selectable costume — a mesh you built, or an in-game character the player normally
cannot wear.

---

## add_model

**Data, additive.** Injects a mesh under `name` into a copy of a donor model's container — its
rig, materials and state machine — without adding a wardrobe row. The model exists as an asset for
other systems (or Lua) to reference by name.

The build reads the donor from the game install. `qm build` refuses an `add_model` with no `donor:` and
asks for one explicitly: the donor decides the rig, materials and state machine, so a wrong pick fails
quietly.

Like `add_outfit`, `retarget:` selects the skinned path; without it the rigid path runs:

- **Rigid** (no `retarget:`): the mesh goes into donor draw group `group` (0 when omitted). A rigid
  group draws one u16-indexed strip, so a mesh too dense for it gets a decimated render copy (the build
  log says so); `follow_geometry` collision is still built from the full mesh. `textures:` repoints
  the hashes the **host group's** materials name at each slot; every such material must carry the
  textured flag `0x0080`, and the build refuses a host whose materials lack it.
- **Skinned** (`retarget:`): as for `add_outfit` — every donor material's hash at a slot is repointed
  onto the supplied map. The mesh is split one draw group per source part, and `group` is the first of
  them: a mesh the split keeps in one group goes into it whole, and one split across several starts in it
  and continues in the donor's largest other groups. Omit `group` for the largest groups alone.

A `group` the donor does not draw is a build error.

A supplied map that ends up with nothing to repoint onto is a build error, not a texture shipped
unused. The build also resolves each host group's vertex, shadow and pixel shaders from the retail
convention (or from `extras.vertex_shader` / `extras.shadow_vertex_shader` / `extras.pixel_shader` in
the glTF, which may name the Shipment's own [add_shader](Kinds-Shaders-and-FX#add_shader)
registrations) and refuses a model that does not resolve, under `M0235` / `M0236` / `M0238` (and
`M0248` on a TINY host).

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → `pandemic_hash_m2(name)`. |
| `model` | yes | `src/`-relative glTF (`.glb` / `.gltf`). |
| `donor` | yes at build | Model whose container is copied (read, never written). Optional in the schema, refused at build when absent. |
| `group` | no | The donor draw group (0..=63) that hosts the mesh. Rigid: omit for group 0. Skinned: the first group of the split; omit for the donor's largest groups. |
| `textures` | no | The model's own skin; see [Textures](#textures). Empty means it wears the donor's materials — right for a prop. |
| `retarget` | no | Cross-rig remap; selects the skinned path. See [Retarget](#retarget). |
| `collision` | no, default `donor` | Where the static collision comes from; see [CollisionSource](#collisionsource). Rigid path only. |

### CollisionSource

| value | meaning |
|---|---|
| `donor` | Keep the donor's `PHY2` chunk byte-for-byte: the added prop collides with the donor's shape. Correct when the donor's footprint matches the mesh. |
| `follow_geometry` | Regenerate static collision from this model's own mesh and replace the donor's `PHY2` body with it (the donor's 48-byte `PHY2` prefix is kept, apart from the packfile size). The mesh is split into `WpMeshShape16` shapes of at most 8,000 triangles each, sharing one vertex pool, so every shape's MOPP stays inside its 16-bit jump budget. Only `PHY2` changes; `SEGM`, `INDX`, `HIER` and the render chunks are untouched, because collision binds through the packfile's `WpArray`, not through `SEGM`. The donor must have a `PHY2` chunk. |

The regenerated `PHY2` ships inside the model's own block, so it adds no claim of its own.

```yaml
- kind: add_model
  name: qm_test_prop
  model: src/prop.glb
  donor: oc_veh_helicopter_md500
  group: 0
  collision: follow_geometry

- kind: add_model
  name: my_custom_helipad
  model: src/helipad/pad.glb
  donor: oc_veh_helicopter_md500
  group: 3
  textures:
    diffuse: src/helipad/pad_d.png
```

**Lint:** `M0202` — `collision: follow_geometry` together with `retarget:` (the skinned path never
regenerates static collision, so the setting would be ignored). `M0130` — `donor` written as a hash the
name table can name.

**When:** an added mesh in the world that is not a wardrobe outfit — a prop, a building piece, a model
your Lua spawns.

---

## add_texture

**Data, additive.** A standalone, fully resident texture under a name you choose — the hash a material
can be repointed onto. The lowering reads nothing from the game, though `qm build` still opens the
game stack (pass `--game` or have a discoverable install). Distinct from [replace_texture](#replace_texture),
which is same-hash and can only overwrite a texture retail ships.

The image is encoded with its full mip chain: BC1 (DXT1) when every pixel is opaque, BC3 (DXT5) when
any pixel has alpha, and DXT5nm when `normal_map` is set. Two Shipments adding the same `name` are a
hard conflict: the chunk registry keeps the first and the second would silently be absent.

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → `pandemic_hash_m2(name)`. |
| `image` | yes | `src/`-relative PNG. Width and height must each be a non-zero multiple of 4 (block compression). |
| `normal_map` | no, default `false` | Encode as a normal map: DXT5nm with this project's `R=1, G=ny, B=1, A=nx` swizzle. A PNG cannot say it is a normal map, and the wrong choice gives subtly inverted lighting rather than an error, so you declare it. |

```yaml
- kind: add_texture
  name: my_custom_decal
  image: src/decals/decal.png
  normal_map: false
```

**When:** a named texture that stands on its own or is shared between contributions — something the
inline `textures:` of `add_model` / `add_outfit` (which always name their maps after the model) cannot
express.

---

## replace_texture

**Data, same-hash, fully resident.** Overwrites a texture retail ships. The base WAD is never modified;
the overlay carries a replacement under the same hash. The build reads the target's own width, height
and format from the game: the image must have exactly those dimensions, and is encoded in the target's
format (BC1 or BC3) with its full mip chain, in one block with a primary row. Needs the game install.

Two Shipments replacing the same texture is a load-order question, not a conflict: the WAD stack is
last-mounted-wins.

**The `vfx` atlas.** A `target` that resolves to `0x89E211AF` (the name `vfx` or the bare hash) is the
atlas every particle effect samples, and it lowers differently: it repaints the atlas. The image must be
the atlas's own size (a 2048 × 2048 DXT5 of 10 mips on retail, in the resident block); its mip chain is
box-filtered and encoded whole. That repaint is the **base** onto which `qm build` and `qm link` draw
every installed Shipment's [add_fx_sprite](Kinds-Shaders-and-FX#add_fx_sprite), and it is written into
the resident block together with the sprites rather than as a block of its own. Sprites compose with a
repaint; only one Shipment of an installed set may repaint the atlas, and two repaints are refused,
naming both.

| field | required | meaning |
|---|---|---|
| `target` | yes | The shipped texture to shadow, by name or `0xHHHHHHHH`. |
| `image` | yes | `src/`-relative PNG at the target's exact dimensions. |

```yaml
- kind: replace_texture
  target: pmc_hum_mattias_v3_ub
  image: src/textures/pmc_hum_mattias_v3_ub.png

# Repaint the effects atlas that add_fx_sprite draws onto.
- kind: replace_texture
  target: vfx
  image: src/fx/vfx_atlas.png
```

**Lint:** `M0130` — `target` written as a hash the name table can name. With the game (`qm lint
--with-game`, and always in `qm build`): `M0007` — the target is a streamed texture whose ASET row names
finer LOD rungs; a fully resident replacement stops it streaming. `M0009` — the target has no primary
ASET row, so the replacement mints one and every asset that shares the texture gets your version.
For the atlas, `M0307` measures the sprites' free square against the repaint.

**When:** re-skinning something the game already ships. For a texture under a name of your own use
[add_texture](#add_texture).

---

## replace_phy2

**Data, same-hash.** Swaps the collision (`PHY2`) chunk of a shipped model and leaves its meshes,
materials and skeleton as they are. The build reads the target's model container from the game, splices
the supplied `PHY2` body over the retail one, and ships the whole container under the model's own hash,
so every entity that uses the model picks up the replacement collision. Needs the game install; the target must be a
model with a `PHY2` chunk.

The file is the `PHY2` body verbatim: the Havok 5.5 packfile plus the trailing collision wrapper when the
model had one — the shape `mercs2_formats::phy2_build::build_phy2_multi` emits. Two Shipments replacing
the same model's collision are a hard conflict.

| field | required | meaning |
|---|---|---|
| `target` | yes | The model, by name or `0xHHHHHHHH`. |
| `phy2` | yes | `src/`-relative `PHY2` body, copied verbatim. |

```yaml
- kind: replace_phy2
  target: merida_bld_plazachurch
  phy2: src/phy2/merida_bld_plazachurch_empty.phy2
```

**When:** changing how a shipped model collides without touching how it looks. For an added prop whose
collision should follow its own mesh, use `collision: follow_geometry` on [add_model](#add_model).

---

## Shared field types

### Textures

The inline skin of `add_outfit` and `add_model`. Every key is optional; each is a `src/`-relative PNG,
width and height multiples of 4, encoded fully resident.

| field | MTRL slot | shipped as | encoding |
|---|---|---|---|
| `diffuse` | 0 | `<name>_dm` | BC1, or BC3 when the image has alpha |
| `specular` | 1 | `<name>_sm` | BC1, or BC3 when the image has alpha |
| `normal` | 2 | `<name>_nm` | DXT5nm |

### Retarget

| field | required | meaning |
|---|---|---|
| `from` | yes | The source rig's convention: `cod`, `valve`, `mixamo`, `unreal`, `pandemic` or `generic`. A record and a sanity check: the build detects the convention from the bone names in the file, and logs it when that disagrees with `from`. |
| `bones` | no | The resolved bone map: source bone name → target bone name (or `0xHHHHHHHH` name hash), or `~` to drop the bone. When present it is applied as written, and an entry naming a bone the model or donor does not have is a build error. When absent, the build derives the map from the detected convention's table, the same map the Workshop previews. |

A source on the game's own rig (`pandemic`) keeps the author's weights.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm link`
- [Kinds-Shaders-and-FX](Kinds-Shaders-and-FX) — `add_shader`, `add_fx_sprite` and the effects kinds
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
