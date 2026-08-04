# Contribution Kinds

A Shipment's `contributions` is one ordered list, every entry tagged by `kind`. This is the
reference for **every** kind the format knows — what it does, its fields, a small example, and when
to reach for it. For where contributions sit in a manifest see
[Shipment-Authoring](Shipment-Authoring); for building and linking see
[Quartermaster-Workflow](Quartermaster-Workflow).

Anywhere a field references an existing asset, a **name** (hashed for you) and a bare
**`0xHHHHHHHH`** hash are both legal — names are preferred and the linter offers one back when it
can (M0130), but the base game ships hashes so neither is forbidden.

The fifteen kinds, by layer:

| layer | kinds |
|---|---|
| **Data** | [add_model](#add_model) · [add_texture](#add_texture) · [add_sound](#add_sound) · [add_movie](#add_movie) · [replace_texture](#replace_texture) · [edit_world](#edit_world) · [edit_stringdb](#edit_stringdb) · [edit_state_machine](#edit_state_machine) |
| **Script** | [patch_lua](#patch_lua) · [activate_layer](#activate_layer) |
| **Data + Script** | [add_outfit](#add_outfit) · [add_ui](#add_ui) |
| **Code** | [native_hook](#native_hook) · [place_file](#place_file) |
| **escape hatch** | [raw](#raw) |

---

## add_outfit

**A wardrobe outfit — two sides of one coin, decided by whether you supply a `model` file.**

- **With `model`** (a `src/`-relative model file): a novel mesh is injected onto a donor hero rig,
  and its wardrobe row is added. This is the **custom-skin** path — Data (the new model) + Script
  (the `_tOutfits` entry).
- **Without `model`**: no injection, no new hash minted. `name` is the name of a model the game
  **already ships**, and the contribution only adds the `_tOutfits` wardrobe row so the player can
  *wear an existing character* — the base-game re-skin. This is Script-only.

The key fact: **both forms produce the same reconciled wardrobe row.** The Script half is the same
`_tOutfits` append on `wifpmcinterior` either way, and the linker reconciles it across the installed
set — so outfits of both kinds compose instead of clobbering. The injection-only fields
(`donor`/`textures`/`retarget`/`single_group`) simply do nothing in the no-`model` form.

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → `_tOutfits.Model`; what `Player.SetOutfit` receives. With `model`, the minted new asset's name; without it, an existing model's name. |
| `slug` | yes | `_tOutfits.Name`, the unlock/tracking key. The merge key is `(wearer, slug)`, not `slug` alone — retail reuses `Original` and `ChickenSuit` across all three heroes. |
| `display` | yes | `_tOutfits.PlayerVisibleName`. |
| `wearer` | yes | Which hero's wardrobe: `chris` \| `jennifer` \| `mattias`. |
| `model` | no | The `src/`-relative model file to inject. **Omit to wear a model the game already ships** (named by `name`). |
| `donor` | no | Host hero whose rig/materials are *borrowed* (read-only). Omit to auto-pick from `wearer`. Injection-only. |
| `textures` | no | `diffuse` / `normal` / `specular`, `src/`-relative. Injection-only; **requires `retarget`** (the skinned path is the only one that repoints materials — otherwise the outfit silently wears the donor's skin, so it is refused). |
| `retarget` | no | Cross-rig bone remap; selects the skinned lowering. See [add_model](#add_model) for the `from` / `bones` fields. |
| `single_group` | no | Force the whole mesh into one donor draw group wearing the source's own retargeted weights. Set it for a **dense foreign-rig** import (50+ bones) that renders unstably on the multi-group split — it trades skin fidelity for placement stability. |

```yaml
# With a model: inject a custom skin.
- kind: add_outfit
  name: obama
  slug: Obama
  display: "Obama"
  wearer: chris
  model: src/obama.glb
  retarget: { from: mixamo }
  textures: { diffuse: src/obama_dm.png }

# Without a model: let Jennifer wear a model the game already ships.
- kind: add_outfit
  name: ch_civ_female_businesswoman_a
  slug: Businesswoman
  display: "Businesswoman"
  wearer: jennifer
```

**When:** you want a new selectable costume — whether that is a mesh you built or an existing
in-game character the player normally can't play as.

---

## add_model

**Data, additive.** Injects a new mesh under a name you choose onto a donor's rig and materials.
Unlike `add_outfit` it mints no wardrobe row — the model just exists as an asset for other systems
(or a `patch_lua`) to reference.

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → `pandemic_hash_m2`. |
| `model` | yes | `src/`-relative model file. |
| `donor` | no | Host whose rig/materials are borrowed (read-only). Omit to auto-pick. |
| `group` | no | Donor draw group to inject into (0..=63). Omit to let the builder pick. |
| `textures` | no | The model's own skin (`diffuse`/`normal`/`specular`). Empty means it wears the donor's materials — right for a prop, wrong for a novel character. |
| `retarget` | no | `from:` names the source rig convention (`cod`, `valve`, `mixamo`, `unreal`, `pandemic`, `generic`) — documentation and a sanity check, not the instruction (detection runs off the bone names in the file). `bones:` is the *resolved* source→target bone map (`~` drops a bone); carry it so the build reproduces exactly what was previewed. |

```yaml
- kind: add_model
  name: my_prop_crate
  model: src/crate.glb
  donor: pmc_hum_mattias
  group: 0
```

**When:** you need a new mesh in the world that is not a wardrobe outfit — a prop, a vehicle part,
a character other Lua drives.

---

## add_texture

**Data, additive.** A standalone texture under a name you choose — the hash a material can repoint
onto. Distinct from [replace_texture](#replace_texture), which is same-hash and can only overwrite
something retail already ships.

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → `pandemic_hash_m2`. |
| `image` | yes | `src/`-relative PNG. Both dimensions must be multiples of 4 (block compression). |
| `normal_map` | no | Encode as DXT5nm with this project's normal-map swizzle. Not inferable from a PNG, and getting it wrong gives *subtly inverted lighting* rather than an error — so you declare it. |

```yaml
- kind: add_texture
  name: my_billboard_dm
  image: src/billboard.png
```

**When:** you want a named texture shared between contributions or standing on its own — something
`add_outfit`'s inline `textures:` slots could never express.

---

## add_sound

**Data, additive.** An audio bank under a name you choose. The container is an opaque `data`
wrapper, so the bytes ship **verbatim** — nothing here encodes or validates audio; `bank` must
already be a table the game accepts.

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → `pandemic_hash_m2`. |
| `bank` | yes | `src/`-relative bank file, copied verbatim. |
| `sound` | yes | Which table: `wavebank` \| `soundbank` \| `sounddb`. Not inferable from the bytes, and the type id decides which loader runs — so you declare it. |

```yaml
- kind: add_sound
  name: my_ambient_bank
  bank: src/ambient.wavebank
  sound: wavebank
```

**When:** you have a bank the game will accept and need it as a WAD asset.

---

## add_movie

**Data, additive.** A Scaleform GFx movie added as a `cfx_pack` asset, so Lua can point
`SetSwfFile` at it. The movie is validated by parsing, then injected **verbatim** — retail ships
both compressed `CFX` and uncompressed `GFX`, so neither is re-encoded.

Notably, this is the one Data kind that needs **no game stack**: a movie is self-contained (no
donor rig, no target dimensions to match), so it builds in template CI where the retail WADs will
never exist.

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → what Lua passes to `SetSwfFile` / `GetShellGfxFilename`. A *name*, not a filename — retail's are bare (`topbar`, `pause_menu`), no extension, no path. |
| `movie` | yes | `src/`-relative `.gfx`, copied verbatim. |

```yaml
- kind: add_movie
  name: my_hud_element
  movie: src/hud.gfx
```

**When:** you want a movie asset in the WAD and will wire up the display yourself. If you want the
display generated for you, use [add_ui](#add_ui).

---

## add_ui

**Data (movie) + Script (the Lua that shows it).** The easy face over `add_movie` + `patch_lua`:
`add_movie` mints the `cfx_pack`, but nothing displays it until Lua binds it to a `FlashWidget` —
this kind generates that binding, so a whole custom UI element is one contribution.

The show is hooked into `wifpmcinterior`'s `_OnEnter` — the moment the player enters the PMC HQ,
GUI fully up, every session — because that is the one resident script the linker is proven to merge.
The Script half is baked into a Quartermaster-owned loader (`qm_modloader`) reached by a one-line
trampoline, so the resident block does **not** grow with mod count. A once-guard means the widget
is created a single time. The generated Lua is a working default, not a finished HUD — where the
widget sits and when it hides are yours to tune afterward.

| field | required | meaning |
|---|---|---|
| `name` | yes | The movie asset name minted as a `cfx_pack` and passed to `SetSwfFile`. |
| `movie` | yes | `src/`-relative `.gfx`, verbatim, exactly like `add_movie`. |

```yaml
- kind: add_ui
  name: my_hud_element
  movie: src/hud.gfx
```

**When:** you want a custom on-screen element and want the movie asset *and* the display wiring in
one step.

---

## replace_texture

**Data, same-hash, fully resident.** Overwrites a texture retail already ships. Non-destructive
means the base WAD is never modified — *not* that the appearance is preserved. Because it is
same-hash, arbitration is last-mounted-wins.

| field | required | meaning |
|---|---|---|
| `target` | yes | The existing texture asset (name or `0x…`) to shadow. |
| `image` | yes | `src/`-relative PNG. |

```yaml
- kind: replace_texture
  target: ch_hum_chris_dm
  image: src/chris_recolor.png
```

**When:** re-skinning something the game already ships. To ship a *new* named texture instead, use
[add_texture](#add_texture).

---

## patch_lua

**Script.** A **declared mutation**, not a finished block: you supply source to append to a target
script, and the Quartermaster links `scripts_vz` (and, when the target lands there, the resident
block) across the whole installed set at deploy — so two Shipments patching Lua do not annihilate
each other.

| field | required | meaning |
|---|---|---|
| `target` | yes | The script to append to. Resolved against both script blocks: `scripts_vz` (content scripts) and `resident` (framework modules). |
| `append` | yes | `src/`-relative `.lua` whose source is appended. |

```yaml
- kind: patch_lua
  target: wifpmcinterior
  append: src/my_patch.lua
```

**When:** any gameplay-script change. Note that patching a script whose composition is not reversed
makes the Shipment **exclusive** (M0141) — it can no longer safely coexist with another touching the
same target. See the composition discussion in [mercs2_quartermaster](mercs2_quartermaster).

---

## activate_layer

**Script.** Turns a normally-hidden world-state layer **on** — the permanent, whole-mission
counterpart to [edit_world](#edit_world)'s in-place edits. A `vz_state` overlay is switched at
runtime by `MrxLayerManager.MarkForAddition` (and `MarkForRemoval` for whatever it supersedes) —
the exact calls a vanilla contract makes.

The registration is baked into `qm_modloader` and reached by the same trampoline `add_ui` uses, so
N activations merge cleanly and the resident script never grows with mod count. Each mark runs under
`pcall`, so a mistyped layer name cannot wedge the loader (it silently does nothing; M0194 warns).

| field | required | meaning |
|---|---|---|
| `layer` | yes | The layer to `MarkForAddition`, e.g. `vz_state_pmccon004_destroyed`. **Case-sensitive** — the name hashes to a UCFX block, and wrong case reaches no layer. |
| `replaces` | no | Layers to `MarkForRemoval` first — the pristine / prior overlay this one supersedes. Omit to only add. |

```yaml
- kind: activate_layer
  layer: vz_state_pmccon004_destroyed
  replaces: [vz_state_pmccon004_pristine]
```

**When:** you want a world-state overlay permanently on for the whole playthrough.

---

## edit_world

**Data.** Edit a placement **layer** in place — move / rotate / re-model its entities. `layer` is a
PTHS-path needle; `edits` is a `src/`-relative YAML of per-entity changes. Emitted as an overlay
that shadows the base layer block. Pull a baseline first with `qm extract-world <layer>`.

| field | required | meaning |
|---|---|---|
| `layer` | yes | PTHS-path needle: `vz_state_pmccon004`, `layers_static`, … |
| `edits` | yes | `src/`-relative YAML of per-entity position / rotation / model changes. |

```yaml
- kind: edit_world
  layer: layers_static
  edits: src/moved_props.yaml
```

**When:** repositioning or re-modeling placed entities. For turning a whole layer on/off instead,
use [activate_layer](#activate_layer).

---

## edit_stringdb

**Data, same-hash.** Correct or localize strings in a shipped string table. Last-wins, like
`replace_texture`: the overlay carries an edited copy of the target `stringdb` and mount order
decides. Arbitrary-length edits are supported — the heap is rebuilt and descriptors repointed.

| field | required | meaning |
|---|---|---|
| `target` | yes | The string-table asset: `english`, `french`, `english_dlc01`, … |
| `strings` | yes | `src/`-relative file mapping bracket keys (`[Menu.Play]`) to new text. |

```yaml
- kind: edit_stringdb
  target: english
  strings: src/fixes.txt
```

**When:** fixing or translating in-game text. Trap: a shared UI string lives in **both** `shell.wad`
and `vz.wad`'s english table, served at different times — editing one is a half-fix, and the linter
warns when the target is one of those shared tables.

---

## edit_state_machine

**Data.** Rewrites a destructible model's destruction state machine (SWIT/STAT/CHDR/CEXE). Pull a
baseline with `qm extract-states <target>`, edit it, and point `states:` at it.

| field | required | meaning |
|---|---|---|
| `target` | yes | The destructible model (name or `0x…`). |
| `states` | yes | `src/`-relative states file. |

> ⚠ **Not yet lowerable.** This is the one kind `qm build` cannot emit today: it returns
> `Unsupported` **with the reason** rather than being quietly skipped — a dropped contribution
> produces a WAD that looks fine and does nothing. The machine can be *read* and cannot yet be
> *written* (three of the four blockers live outside this crate). The refusal points you at
> [raw](#raw), which can carry a hand-built block today with a declared blast radius.

**When:** changing how a destructible breaks — but expect to fall back to `raw` for now.

---

## native_hook

**Code.** A prebuilt ASI plugin placed in `pmc_bb.dll`'s search path. The Quartermaster reads the
PE headers the loader will `LoadLibrary` (rejecting a non-i386 or non-DLL image before it can fail
silently at runtime) and records the addresses it hooks, so two plugins fighting over one target is
a conflict rather than filesystem-enumeration roulette.

There is **no `dest` field** — the author cannot name a path, which is exactly what keeps
`Mercenaries2.exe` and `data\vz.wad` unreachable by construction rather than by a suppressible lint.

| field | required | meaning |
|---|---|---|
| `target` | yes | `retail` or `reimpl` (an ASI on a reimpl target is M0160). |
| `plugin` | no | `src/`-relative `.asi`. |
| `symbol` | no | A hooked symbol. A hook supplying neither a plugin nor a symbol does nothing (M0161). |
| `touches` | no | Declared blast radius (addresses hooked). |

```yaml
- kind: native_hook
  target: retail
  plugin: src/my_hook.asi
```

**To *depend* on someone else's ASI, do not vendor it** — use `load.requires` with a pinned sha256
digest instead (see [Shipment-Authoring](Shipment-Authoring#load)).

**When:** shipping your own native code.

---

## place_file

**Code.** A companion file placed in the game folder beside the plugins that read it — the `.ini`
next to an `.asi`, a Lua framework's `.lua` files. The gap it closes: an `.asi` whose `.ini` can't
ship is useless.

Two fields, and **neither is a path into the game**:

| field | required | meaning |
|---|---|---|
| `file` | yes | `src/`-relative source. Supplies both the bytes and the filename — you cannot rename on the way out, and `.wad`/`.exe`/`.dll` plus the loader's reserved name are refused. |
| `dest` | yes | A **named destination from a closed set**, never a path: `game_root`, `scripts`, `plugins`, `update`, `on_boot`, `on_load`, `on_key`. |

```yaml
- kind: place_file
  file: src/my_hook.ini
  dest: scripts
```

The closed `dest` set is the design: there is no spelling of `dest:` that is a path, so `..`,
`C:\Windows` and a symlink do not *get rejected* — they do not *parse*. An `.asi` is deliberately
**not** placeable this way (M0162) — it goes through [native_hook](#native_hook), which reads its PE
headers and records its hooks; a companion route that produced a loadable plugin would skip all of
that.

**When:** shipping the non-plugin files a plugin or Lua framework reads.

---

## raw

**The open lower bound.** Opaque payload plus a **declared blast radius**, so the linter and the
conflict system can reason about a Shipment without understanding its bytes. It is the one kind with
no encoder behind it, so the lowering checks everything structural it can and *refuses* rather than
warns — the declared `touches` must match the payload's own entry table exactly, because that
declaration is the only thing that can mint the ASET rows.

| field | required | meaning |
|---|---|---|
| `description` | no | Human note. |
| `payload` | yes | `src/`-relative opaque bytes. |
| `target_layer` | yes | Which layer this touches: `data` \| `script` \| `code` \| `runtime`. |
| `touches` | yes | The declared blast radius (write-set). A `raw` with no touches is M0150. |

```yaml
- kind: raw
  description: "hand-built destruction block"
  payload: src/block.bin
  target_layer: data
  touches: [my_destructible_model]
```

**When:** something no typed kind expresses yet — including a destruction machine while
[edit_state_machine](#edit_state_machine) is still unlowerable.

---

## See also

- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — building, linking, and the exit-code contract
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
