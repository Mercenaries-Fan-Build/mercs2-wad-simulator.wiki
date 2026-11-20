# Contribution Kinds

A Shipment's `contributions` is one ordered list. Every entry is tagged by `kind`, and the rest of
the entry is that kind's fields — the same shape in `manifest.yaml`, `.json` and `.toml`. A field the
kind does not have is a parse error rather than something silently dropped. Cross-kind apply order
within a Shipment is preserved.

This page is the index: every kind the format knows, its layer, whether it mints an identity or
replaces something the game already ships, and where its full reference lives. For where
contributions sit in a manifest see [Shipment-Authoring](Shipment-Authoring); for building and
linking see [Quartermaster-Workflow](Quartermaster-Workflow).

The kinds below are the variants of the `Contribution` enum in `src/manifest.rs`, the list the
manifest parser accepts. `qm kinds` prints `Contribution::ALL_KINDS`, the list the conformance
fixtures and the Workshop's add menu are tested against:

```sh
qm kinds            # one kind per line
qm kinds --json     # {"format":2,"kinds":[...]}
```

`format` is the manifest format, `FORMAT_VERSION`.

## Names and hashes

Anywhere a field references an asset the game already ships, a **name** (hashed for you with
`pandemic_hash_m2`) and a bare **`0xHHHHHHHH`** hash are both legal. A `0x…` reference *is* that
hash; anything else is a name. Names are preferred — M0130 offers the name back for a bare hash it
can reverse in `replace_texture.target`, `edit_state_machine.target`, an `add_model` / `add_outfit`
`donor`, `raw.touches`, and the bank, wavebank, cue or line of `replace_sound_bank`,
`replace_sound_cue` and `replace_sound_wave` (`src/names.rs`) — but the base game ships hashes, so
neither is forbidden. Fields that mint an identity are names: `add_sound` refuses a bare-hash bank or
cue (M0215), and `load_sound` loads by name (M0222).

Quote a bare hash in YAML. Unquoted, `0x6F84F6A3` is read as an integer and the manifest fails to
parse with `invalid type: integer ..., expected a string`.

## Every kind, by layer

The layer is what a kind touches, and it decides how two Shipments compose. **Data** is WAD
content; **Script** is Lua that loads from a scripts block and is reconciled across the installed set
by `qm link`; **Code** is a file placed in the game folder; `raw` declares its own.

| kind | layer | identity | reference |
|---|---|---|---|
| [add_outfit](Kinds-Models-and-Textures#add_outfit) | Data + Script | minted model (with `model:`), or an existing model; either way a wardrobe row the link generates | Models and textures |
| [add_model](Kinds-Models-and-Textures#add_model) | Data | minted name | Models and textures |
| [add_texture](Kinds-Models-and-Textures#add_texture) | Data | minted name | Models and textures |
| [replace_texture](Kinds-Models-and-Textures#replace_texture) | Data | same hash | Models and textures |
| [replace_phy2](Kinds-Models-and-Textures#replace_phy2) | Data | same hash (the model's collision) | Models and textures |
| [add_sound](Kinds-Audio#add_sound) | Data + Script | minted bank | Audio |
| [load_sound](Kinds-Audio#load_sound) | Script | none — loads a bank, wavebank or stream something else ships | Audio |
| [replace_sound_bank](Kinds-Audio#replace_sound_bank) | Data | same hash (a shipped bank) | Audio |
| [replace_sound_cue](Kinds-Audio#replace_sound_cue) | Data | same hash (one cue of a shipped bank) | Audio |
| [replace_sound_wave](Kinds-Audio#replace_sound_wave) | Data | same clip hash (one wave record of a shipped wavebank, wherever it plays) | Audio |
| [add_movie](Kinds-UI-and-Movies#add_movie) | Data | minted name (or a shipped movie's name, which replaces it) | UI and movies |
| [add_ui](Kinds-UI-and-Movies#add_ui) | Data + Script | minted movie, shown by generated Lua | UI and movies |
| [patch_lua](Kinds-Script#patch_lua) | Script | append to a shipped script | Script |
| [add_script](Kinds-Script#add_script) | Script | minted module name, optionally a library qm loads at a hook | Script |
| [replace_lua](Kinds-Script#replace_lua) | Script | same hash (a shipped script's bytecode) | Script |
| [edit_world](Kinds-World#edit_world) | Data | same hash (a placement layer, edited in place) | World |
| [add_placement](Kinds-World#add_placement) | Data | added entity in an existing layer | World |
| [add_layer](Kinds-World#add_layer) | Data | minted layer name | World |
| [activate_layer](Kinds-World#activate_layer) | Script | none — switches a layer on at runtime | World |
| [add_tiny_geometry](Kinds-World#add_tiny_geometry) | Data | minted stand-in model and placement | World |
| [replace_terrain_cell](Kinds-World#replace_terrain_cell) | Data | same hash | World |
| [edit_state_machine](Kinds-World#edit_state_machine) | Data | same hash (a destructible's state machine) | World |
| [edit_stringdb](Kinds-Strings-and-Language#edit_stringdb) | Data | same hash (a shipped string table) | Strings and language |
| [add_stringdb_keys](Kinds-Strings-and-Language#add_stringdb_keys) | Data | same hash table, added keys | Strings and language |
| [replace_stringdb_text](Kinds-Strings-and-Language#replace_stringdb_text) | Data | same hash table, text matched exactly | Strings and language |
| [add_language](Kinds-Strings-and-Language#add_language) | Data | added base WAD `data/<name>.wad` | Strings and language |
| [add_level](Kinds-World#add_level) | Data (per `manifest_format.md`) | added level `data/<name>-patch.wad` above a deploy-time copy of `vz.wad` as `data/<name>.wad`, its streams in `DLC\<name>\Data\Audios` | World |
| [level_asset](Kinds-World#level_asset) | Data | one asset of an `add_level`, or an additive asset of the main campaign (`level: vz`) | World |
| [fetch_package](Kinds-World#fetch_package) | Data | none — a package downloaded and converted at build, never shipped; `from:` rows name it | World |
| [add_animation](Kinds-Animation#add_animation) | Data | minted clip name | Animation |
| [replace_animation](Kinds-Animation#replace_animation) | Data | same hash | Animation |
| [add_shader](Kinds-Shaders-and-FX#add_shader) | Data + Code | added store records and registration names | Shaders and FX |
| [replace_shader](Kinds-Shaders-and-FX#replace_shader) | Data | same stem (a shipped store record) | Shaders and FX |
| [add_fx](Kinds-Shaders-and-FX#add_fx) | Data | minted effect and minted template | Shaders and FX |
| [replace_fx](Kinds-Shaders-and-FX#replace_fx) | Data | same hash (a shipped effect) | Shaders and FX |
| [add_fx_sprite](Kinds-Shaders-and-FX#add_fx_sprite) | Data | added sprite frame in the `vfx` atlas | Shaders and FX |
| [native_hook](Kinds-Code-and-Runtime#native_hook) | Code | a plugin file in `scripts/` | Code and runtime |
| [place_file](Kinds-Code-and-Runtime#place_file) | Code | a companion file under a named destination | Code and runtime |
| [add_runtime_dll](Kinds-Code-and-Runtime#add_runtime_dll) | Code | `<shipment.name>.dll` in the game root | Code and runtime |
| [add_shop_item](Kinds-Shop-and-Raw#add_shop_item) | Script | rows appended to the shop's catalog scripts | Shop and raw |
| [raw](Kinds-Shop-and-Raw#raw) | declared by `target_layer` | declared by `touches` | Shop and raw |

Notes on the layer column:

- The layers are the ones each kind's doc comment in `manifest.rs` states. `add_level`'s states none;
  its layer is the one `docs/modding/manifest_format.md` lists.
- `replace_sound_bank`, `replace_sound_cue` and `replace_sound_wave` are Data there. For a bank retail
  Lua loads, their waves ship in a wavebank of their own, which the Quartermaster's mod loader loads,
  so they also claim that loader's scripts; for a bank the engine loads, the waves are appended to the
  bank's own wavebank and no loader is involved (`src/sound.rs`, `src/blast.rs`).
- `add_outfit` without a `model:` injects nothing: it is only the Script half, a wardrobe row for a
  model the game already ships.
- `raw` declares `target_layer` (`data`, `script`, `code` or `runtime`); only `data` lowers, and the
  build refuses the other three by name.

## Pick a kind by goal

| you want to… | kind |
|---|---|
| add a selectable costume — your own mesh, or a character the game ships | [add_outfit](Kinds-Models-and-Textures#add_outfit) |
| add a mesh under your own name, borrowing a donor's rig and materials | [add_model](Kinds-Models-and-Textures#add_model) |
| add a named texture other contributions can point at | [add_texture](Kinds-Models-and-Textures#add_texture) |
| repaint a texture the game ships | [replace_texture](Kinds-Models-and-Textures#replace_texture) |
| swap the collision of a shipped model without touching its meshes | [replace_phy2](Kinds-Models-and-Textures#replace_phy2) |
| add a sound bank of your own, built from WAV cues | [add_sound](Kinds-Audio#add_sound) |
| load a bank or stream the game or your Shipment ships, in a session that does not load it | [load_sound](Kinds-Audio#load_sound) |
| replace every cue of a shipped bank | [replace_sound_bank](Kinds-Audio#replace_sound_bank) |
| replace one cue of a shipped bank | [replace_sound_cue](Kinds-Audio#replace_sound_cue) |
| replace one voice line or wave wherever it plays, keeping the cue's other takes | [replace_sound_wave](Kinds-Audio#replace_sound_wave) |
| add a Scaleform movie asset and wire up its display yourself | [add_movie](Kinds-UI-and-Movies#add_movie) |
| add a movie and have it shown on screen, in one contribution | [add_ui](Kinds-UI-and-Movies#add_ui) |
| add code to the end of a shipped script | [patch_lua](Kinds-Script#patch_lua) |
| ship a whole Lua module of your own the game can `import` by name, or a library qm loads at a hook | [add_script](Kinds-Script#add_script) |
| rewrite a shipped script outright | [replace_lua](Kinds-Script#replace_lua) |
| move, rotate or re-model entities already placed in a layer | [edit_world](Kinds-World#edit_world) |
| add one entity to an existing layer | [add_placement](Kinds-World#add_placement) |
| create a whole placement layer of your own | [add_layer](Kinds-World#add_layer) |
| turn a world-state layer on for the whole playthrough | [activate_layer](Kinds-World#activate_layer) |
| add a far-distance TINY stand-in for one 200 m cell | [add_tiny_geometry](Kinds-World#add_tiny_geometry) |
| replace one terrain cell with pre-encoded bytes | [replace_terrain_cell](Kinds-World#replace_terrain_cell) |
| change how a destructible breaks | [edit_state_machine](Kinds-World#edit_state_machine) |
| change the text of existing string keys | [edit_stringdb](Kinds-Strings-and-Language#edit_stringdb) |
| add string keys your mod's names and prompts use | [add_stringdb_keys](Kinds-Strings-and-Language#add_stringdb_keys) |
| fix a string by the text the player sees, not by its key | [replace_stringdb_text](Kinds-Strings-and-Language#replace_stringdb_text) |
| add a language the game never shipped | [add_language](Kinds-Strings-and-Language#add_language) |
| add a level the game boots by name | [add_level](Kinds-World#add_level), with its `level_asset` rows |
| add an asset of any type, in PC container form, to a level of your own or to the main campaign | [level_asset](Kinds-World#level_asset) |
| build a level or asset from a file the player downloads, which the Shipment may not carry | [fetch_package](Kinds-World#fetch_package) |
| add an animation clip of your own | [add_animation](Kinds-Animation#add_animation) |
| replace a shipped Havok clip | [replace_animation](Kinds-Animation#replace_animation) |
| register shaders of your own in the game's shader registry | [add_shader](Kinds-Shaders-and-FX#add_shader) |
| replace the bytecode of a shipped shader | [replace_shader](Kinds-Shaders-and-FX#replace_shader) |
| add a particle effect of your own and the template that starts it | [add_fx](Kinds-Shaders-and-FX#add_fx) |
| edit a particle effect the game ships | [replace_fx](Kinds-Shaders-and-FX#replace_fx) |
| add a sprite frame your effects can draw | [add_fx_sprite](Kinds-Shaders-and-FX#add_fx_sprite) |
| ship your own `.asi` plugin | [native_hook](Kinds-Code-and-Runtime#native_hook) |
| ship the `.ini` or `.lua` files a plugin or Lua framework reads | [place_file](Kinds-Code-and-Runtime#place_file) |
| ship a DLL other plugins import by name | [add_runtime_dll](Kinds-Code-and-Runtime#add_runtime_dll) |
| sell an item of your own in a faction shop | [add_shop_item](Kinds-Shop-and-Raw#add_shop_item) |
| ship a hand-built block no typed kind expresses | [raw](Kinds-Shop-and-Raw#raw) |

## The kind pages

- [Kinds-Models-and-Textures](Kinds-Models-and-Textures) — `add_outfit`, `add_model`, `add_texture`,
  `replace_texture`, `replace_phy2`
- [Kinds-Audio](Kinds-Audio) — `add_sound`, `load_sound`, `replace_sound_bank`, `replace_sound_cue`,
  `replace_sound_wave`
- [Kinds-UI-and-Movies](Kinds-UI-and-Movies) — `add_movie`, `add_ui`
- [Kinds-Script](Kinds-Script) — `patch_lua`, `add_script`, `replace_lua`
- [Kinds-World](Kinds-World) — `edit_world`, `add_placement`, `add_layer`, `activate_layer`,
  `add_tiny_geometry`, `replace_terrain_cell`, `edit_state_machine`, `add_level`, `level_asset`,
  `fetch_package`
- [Kinds-Strings-and-Language](Kinds-Strings-and-Language) — `edit_stringdb`, `add_stringdb_keys`,
  `replace_stringdb_text`, `add_language`
- [Kinds-Animation](Kinds-Animation) — `add_animation`, `replace_animation`
- [Kinds-Shaders-and-FX](Kinds-Shaders-and-FX) — `add_shader`, `replace_shader`, `add_fx`,
  `replace_fx`, `add_fx_sprite`
- [Kinds-Code-and-Runtime](Kinds-Code-and-Runtime) — `native_hook`, `place_file`, `add_runtime_dll`
- [Kinds-Shop-and-Raw](Kinds-Shop-and-Raw) — `add_shop_item`, `raw`

## Removed kinds

Two kinds the format once had are gone (`Contribution::REMOVED_KINDS`). A manifest that still names
one fails to parse with that reason, rather than with serde's bare "unknown variant", so an author
learns the kind was removed rather than misspelled:

```
contributions[0]: kind `add_schema` has been removed from the format: removed in qm 3.1.0. ...
```

| kind | reason |
|---|---|
| `add_ai_squad_template` | "removed in qm 3.1.0. It shipped author bytes under an author-supplied type id and type hash for an AI squad asset whose format and type id have not been reverse-engineered, so nothing about it could be checked. Opaque bytes with a declared blast radius are what `raw` is for." |
| `add_schema` | "removed in qm 3.1.0. A schema is the column layout of a component table inside a placement layer, not a standalone asset, and nothing loads one on its own." |

## See also

- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — building, linking, and the exit-code contract
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
