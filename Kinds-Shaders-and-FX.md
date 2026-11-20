# Shader and effect kinds

The kinds that add or change shaders and particle effects: new shader registrations and their
bytecode, in-place shader bytecode replacement, new effects with the world template that starts
them, in-place effect edits, and new sprite frames in the effects atlas. Every one of them writes
into a resource the whole installed set shares — the two shader stores, the effects block, the
`worldentity`, the `fxdict` and the `vfx` atlas — so `qm link` merges them across the set. For the
full list of kinds see [Contribution-Kinds](Contribution-Kinds); for where contributions sit in a
manifest see [Shipment-Authoring](Shipment-Authoring).

---

## add_shader

**Data + Code, additive.** Registers new shaders in the engine's shader registry and adds their
bytecode to the shader stores. Each class's `stem` becomes a new store record: `<stem>_3.sho` in
`data/shader3.bin` (the `shader` source) and `<stem>_3l.sho` in `data/shader3Low.bin` (the
`shader_low` source, which the engine loads with the ShaderLevel setting off). Classes that share a
stem share one record, and their sources must assemble to the same bytes.

The registration happens at runtime, not in a WAD. `qm build` writes `<shipment.name>.shaders.h`
into its output directory: one `m2_shader_class` table and family define per `add_shader`, exactly
as declared. Your own ASI includes it and queues each table from `DllMain` with the m2-sdk calls
`m2_shader_add_pixel` / `m2_shader_add_vertex` (`m2_shader.h`). Because that API comes from the
m2-sdk runtime, a Shipment with an `add_shader` must declare
`load.requires: [{capability: shader-registry}]` (M0231) — the `m2-sdk` Shipment provides that
capability. See [mercs2_mod_runtime](mercs2_mod_runtime).

`qm build` and `qm link` need `--original-data <dir>`, a directory holding the game's own
`shader3.bin` and `shader3Low.bin`; the stores are read only from there, never from the game folder.
Both write the edited stores as `data/shader3.bin` and `data/shader3Low.bin` placements; `qm link`
applies every installed Shipment's shader edits to the originals, in load order. A store record
(keyed by `pandemic_hash_m2(stem)`) and a registration name (keyed by `pandemic_hash_m2(name)`) are
each exclusive across the set.

| field | required | meaning |
|---|---|---|
| `family` | yes | The record family the engine constructs for the shader ([ShaderFamily](#shaderfamily)). It decides the registry (pixel or vertex), the constants the engine binds and the draw code that reaches it. |
| `classes` | yes | Exactly **4** entries for a pixel family, in light-class order — base, `_pl`, `_sl`, `_pl_sl` (the material's index plus the light class selects the pixel shader) — or exactly **1** for a vertex family (M0234). Each is a [ShaderClass](#shaderclass). |

### ShaderClass

| field | required | meaning |
|---|---|---|
| `name` | yes | The registration name; the registry keys it by `pandemic_hash_m2(name)`, so names that differ only in case collide. Not empty, no surrounding whitespace. |
| `stem` | yes | The `.sho` file name without `.sho`: printable ASCII, no path separator, `<stem>.sho` at most 128 characters. |
| `shader` | yes | The `shader3.bin` bytecode, a [ShaderSource](#shadersource). |
| `shader_low` | yes | The `shader3Low.bin` bytecode, a [ShaderSource](#shadersource). |

A pixel family's class at index *i* registers under light class *i*. Light class 0 is registered in
every configuration; classes 1–3 only with ShaderLevel on.

### ShaderSource

A one-key map — exactly one of:

| form | meaning |
|---|---|
| `{asm: <path>}` | `src/`-relative SM3 assembly text (`sm3asm` syntax), assembled at build time. |
| `{blob: <path>}` | `src/`-relative compiled `vs_3_0` / `ps_3_0` blob. Accepted only when its disassembly assembles back to the same bytes. |

Either way the bytecode must pass the store's blob check (at most `0x8000` bytes, the version token
of its stage, an end token) and carry a `CTAB`, because the engine reads constants by name. The
stage comes from the version token and must be the family's (M0230).

### ShaderFamily

The 45 record families, one per shader record vtable in the retail exe. Pixel families (4 classes):
`pixel`, `adaptive_luminance_pixel`, `anti_aliasing_pixel`, `billboard_tree_pixel`,
`blob_shadow_pixel`, `blur_pixel`, `cloud_gen_pixel`, `cloud_render_pixel`, `composite_pixel`,
`decal_pixel`, `down_sample_pixel`, `fx_pixel`, `hdr_flare_pixel`, `motion_blur_pixel`, `rain_pixel`,
`ribbon_pixel`, `scaleform_cxform_pixel`, `scaleform_solid_color_pixel`, `scaleform_strip_pixel`,
`scaleform_text_texture_pixel`, `shimmer_pixel`, `sky_pixel`, `tone_mapping_pixel`,
`water_height_map_pixel`, `water_pixel`, `water_wake_pixel`.

Vertex families (1 class): `vertex`, `billboard_tree_instance_vertex`, `billboard_tree_vertex`,
`blob_shadow_vertex`, `cloud_render_vertex`, `decal_vertex`, `fx_vertex`, `mesh_combiner_vertex`,
`rain_vertex`, `ribbon_vertex`, `road_vertex`, `scaleform_glyph_vertex`, `scaleform_strip_vertex`,
`scrub_vertex`, `sky_vertex`, `sun_vertex`, `terrain_mesh_vertex`, `water_vertex`,
`water_wake_vertex`.

The engine sets a new shader's constants only through its family's binder, so every `CTAB` constant
must be one the family binds (M0237). The m2-sdk enumerator for a family is
`M2_SHADER_FAMILY_<NAME>` (`blur_pixel` → `M2_SHADER_FAMILY_BLUR_PIXEL`).

```yaml
load:
  requires:
    - capability: shader-registry

contributions:
  - kind: add_shader
    family: blur_pixel
    classes:
      - { name: MyGlowFP,       stem: MyGlow, shader: { asm: src/shaders/glow_ps.asm }, shader_low: { asm: src/shaders/glow_ps_low.asm } }
      - { name: MyGlowFP_pl,    stem: MyGlow, shader: { asm: src/shaders/glow_ps.asm }, shader_low: { asm: src/shaders/glow_ps_low.asm } }
      - { name: MyGlowFP_sl,    stem: MyGlow, shader: { asm: src/shaders/glow_ps.asm }, shader_low: { asm: src/shaders/glow_ps_low.asm } }
      - { name: MyGlowFP_pl_sl, stem: MyGlow, shader: { asm: src/shaders/glow_ps.asm }, shader_low: { asm: src/shaders/glow_ps_low.asm } }

  - kind: add_shader
    family: vertex
    classes:
      - name: MyGlowVP
        stem: MyGlowVP
        shader: { asm: src/shaders/glow_vs.asm }
        shader_low: { asm: src/shaders/glow_vs_low.asm }
```

For a Shipment named `my-glow`, `qm build` writes `my-glow.shaders.h` with
`MY_GLOW_SHADER_0_FAMILY` / `MY_GLOW_SHADER_0_CLASSES[4]` for the first contribution and
`MY_GLOW_SHADER_1_FAMILY` / `MY_GLOW_SHADER_1_CLASSES[1]` for the second — the macro prefix is the
Shipment name uppercased with every non-alphanumeric character turned into `_`, and the number is
the contribution's index.

**Lint:** `M0231` — no `shader-registry` capability required. `M0234` — wrong class count for the
family, an empty or repeated name, or a stem that is not a `.sho` name. `M0230` — a source does not
load, its stage is not the family's, or classes sharing a stem differ. With the game and
`--original-data`: `M0233` — a store id some resident store already holds, a name whose key a
retail or added registration already has, or stores reaching the engine's `0x1200`-slot id table;
`M0237` — a constant the family's binder does not resolve; `M0239` (HANG) — a configuration
registering more than `0x800` pixel or `0x100` vertex names.

**When:** a material or primitive group needs a shader the game does not have. An
[add_model](Kinds-Models-and-Textures#add_model) glTF can name an added registration in its
`extras` when it is registered in every configuration.

---

## replace_shader

**Data, same-hash.** Replaces the bytecode of a shipped shader's store record in place. `target` is
the registered `.sho` stem; `shader` replaces `<target>_3.sho` in `shader3.bin` and `shader_low`
replaces `<target>_3l.sho` in `shader3Low.bin`. Each source's stage comes from its version token
and must be the record's. It registers nothing, so it needs no capability. Like `add_shader`, it
needs `--original-data` and writes the two stores; a second Shipment replacing the same stem is a
hard conflict.

| field | required | meaning |
|---|---|---|
| `target` | yes | The registered `.sho` stem, e.g. `PgMeshVP` for `PgMeshVP.sho`. |
| `shader` | yes | The new `shader3.bin` bytecode, a [ShaderSource](#shadersource). |
| `shader_low` | exactly when `shader3Low.bin` has the stem | The new `shader3Low.bin` bytecode, a [ShaderSource](#shadersource). |

```yaml
- kind: replace_shader
  target: PgMeshVP
  shader: { asm: src/shaders/mesh_vs.asm }
  shader_low: { asm: src/shaders/mesh_vs_low.asm }
```

**Lint:** `M0230` — a source does not load. With the game and `--original-data`: `M0232` — the
stem has no record of that stage, no retail registration loads it, or `shader_low` is present when
`shader3Low.bin` lacks the stem (or absent when it has it); `M0237` — a constant the family's binder
does not resolve and the retail record does not already declare.

**When:** changing how something the game already draws is shaded. Start from the retail record's
own disassembly.

---

## add_fx

**Data, additive.** A new particle effect and the world template that starts it. The effect is
declared whole in an [effect form](#the-effect-form) file and appended to the game's effects block
(`blocks\VZ\effects_P000_Q3.block`) under `pandemic_hash_m2(name)`. The template is declared inline
in the [template form](#the-template-form) and appended to the game's `worldentity` (in the
resident block) under the key its name derives, so `Pg.Spawn` and `ObjectState.StartEmitter` find
it by name. A Shipment's own build re-emits both blocks; `qm link` applies every installed
Shipment's `add_fx` in load order into one effects block and one resident block.

The template must declare exactly one `RedEffectComponent`, and that record's `name` names the
effect the template starts — an effect the game ships or one this Shipment adds. The effect name,
the template name and the template's derived key are each a key across the installed set; the
template name shares its key space with the templates a
[level_asset](Kinds-World#level_asset) worldentity row appends.

| field | required | meaning |
|---|---|---|
| `name` | yes | The effect name; its hash is the effect's asset hash. Must not be an effect the game already has (use `replace_fx`). |
| `effect` | yes | The [effect form](#the-effect-form) file, `src/`-relative: `.yaml`, `.yml`, `.json` or `.toml`. |
| `template` | yes | The template, declared inline in the [template form](#the-template-form). |

```yaml
- kind: add_fx
  name: my_spark
  effect: src/fx/my_spark.yaml
  template:
    name: my_spark_emitter
    name_flag: 1
    components:
      EffectTemplate:
        "0xB9D95A23": "0x00000000"
      HibernationControl:
        "0xCBE8ED58": 500
        "0x74E63261": 160
        "0xDEA888CE": 60
        "0x2332033F": 20
        "0x3CE51772": true
        "0x3F1DA641": false
      RedEffectComponent:
        name: my_spark
        "0x4D7D459B": 1.0
        "0x62C7746E": 0.0
        "0xE8DABAE6": 1.0
        "0x216E8465": 10.0
        "0x3902F594": 0.0
        "0xE351CA81": "0x00000001"
        "0xB9BA2DFE": 0.0
        "0xF88C32BA": "0x00000001"
        "0x95323A93": "0x00000000"
        "0xE8764CF8": "0x00000000"
        "0xA87B6266": -2.0
        "0x4E4CCD85": 10.0
        "0x87519019": 30
      SoundEffect:
        "0x2EB62242": "0x56B83982"
        "0xC43322C3": 0
        "0x29F15442": 1
        "0x4E97DE03": 1.0
        "0x14A67FA6": "0x00000000"
        "0xD932985B": 0
        "0x11957817": 50.0
```

The template above is the one the `qm-showcase` Shipment ships (with its own names): four
component classes, every field of each declared.

**Lint:** `M0252` — the effect form is missing, does not parse or does not lower. `M0253` — the
template name is empty, longer than `0x7F` bytes, or carries a NUL. `M0255` — the template does not
declare exactly one `RedEffectComponent`. `M0309` — an emitter has no shape table the engine can
sample. With the game: `M0256` — the template does not lower against the `worldentity`'s component
schemas; `M0257` — its name hash or derived key is taken; `M0258` — the effect name is an effect
the game has; `M0259` — a frame names nothing, or the `RedEffectComponent` names an effect neither
the game nor this Shipment has; `M0309` — an effect with an emitter without `GEOM` is started with
a non-zero `RedEffectComponent` per-distance factor (`0x62C7746E`).

**When:** a new particle effect placed or started by name. To change an effect the game ships, use
[replace_fx](#replace_fx).

### The effect form

One document, readable as YAML, JSON or TOML (from the file extension). **Nothing has a default**:
every position of every node is declared exactly once.

| key | type | meaning |
|---|---|---|
| `shapes` | list of shape tables | The `EMTR` shape tables, in order; an emitter's `geom.shape` indexes this list. At least one. Each table is a list of 13-float records, each a triangle particles spawn on: float 0 is `|A × B|`, floats 1–3 a unit vector along `±(A × B)`, floats 4–6 the vertex `P`, floats 7–9 the edge `A`, floats 10–12 the edge `B`. |
| `emitters` | list of [emitters](#emitter) | At least one. |
| `forces` | list of [forces](#force) | May be empty. |

#### emitter

| key | type | meaning |
|---|---|---|
| `transform` | 4 × 4 numbers | The `TRFM` matrix, rows as stored. |
| `channels` | map | The nine `TRFM` channels, each an [attribute](#attribute): `posx`, `posy`, `posz`, `rotx`, `roty`, `rotz`, `sclx`, `scly`, `sclz`. |
| `geom` | `{shape, word}` or `none` | `shape` indexes `shapes`; `word` is how many of that shape's records the engine samples, from 1 to the shape's record count (at most 32,767). `none` is accepted only for an emitter whose `rate` is a constant at or below 0 with `ratevar` 0 — otherwise the engine divides by zero picking a spawn record (M0309). |
| `particle` | map | The `PTYP` node, below. |

`particle`:

| key | type | meaning |
|---|---|---|
| `flags` | integer | Only bits 0 and 1 are read by the loader; any other bit is refused. With bit 1 set, at most 100 frames (the loader reserves two stream words per frame, of 200). |
| `attributes` | map | All 32 `PTYP` attributes, each an [attribute](#attribute), keyed by name or `0xHHHHHHHH` (table below). |
| `colour` | list | Exactly 100 keys over the particle's life, each `{rgba: [red, green, blue, alpha], half: <integer or "0xHHHH">}`. The container stores each key blue, green, red, alpha; you write red, green, blue, alpha. `half` is a binary16 bit pattern carried verbatim (`0x3C00` is 1.0). |
| `frames` | list | The `TEXT` sprite frames, at least one, each the key of an `fxdict` record by name or `0xHHHHHHHH`: a record of the game's `fxdict`, an [add_fx_sprite](#add_fx_sprite) of this Shipment, or one of a Shipment it requires. A frame the loader does not find draws the whole atlas (M0259). |

The 32 `PTYP` attributes, in file order. Positions with no recovered name are keyed by hash.

| attribute | value | curve |
|---|---|---|
| `name` | u32 (name or hash) | no |
| `size` | f32 | yes |
| `sizevar`, `mass`, `massvar` | f32 | no |
| `life`, `lifevar` | f32 | yes |
| `0x497A1895` | f32 | yes |
| `0x1792B524`, `0x10831673`, `0xB6197EFE`, `0x6CF0BE14`, `0xBE968D3B`, `0xC558C9D8`, `0xD80DF37F`, `0x720F22F8`, `0x4712719F`, `0xB3DBB6C0`, `0x4C49B137` | f32 | no |
| `0xC3592BB7`, `scale` | u32 | no |
| `rate`, `spread`, `spreadvar`, `speed`, `speedvar`, `inheritvel`, `inheritvelvar` | f32 | yes |
| `ratevar` | f32 | no |
| `0x35ACBAB7` | f32 | yes |
| `0x1B878602` | f32 | no |
| `emissiondir` | u32 | no |

All nine `TRFM` channels are f32 and take a curve.

#### force

| key | type | meaning |
|---|---|---|
| `params` | map tagged by `kind` | `{kind: gravity, magnitude, direction: [x, y, z]}`, `{kind: drag, magnitude}`, `{kind: wind, magnitude, direction}`, `{kind: attractor, magnitude, flag_13c, param_130, param_134, vector_104}` or `{kind: vortex, magnitude, flag_13c, param_130, param_134, param_138, vector_104, vector_110, vector_11c}`. Every number finite; `flag_13c` is an integer. |
| `attributes` | map | The seven common attributes `ampl`, `posx`, `posy`, `posz` (f32, take a curve) and `rotx`, `roty`, `rotz` (f32, no curve), then the kind's extras: none for `gravity` and `wind`; `0x2F68CD8F` (f32) for `drag`; `local` (u32), `range`, `decay` (f32) for `attractor`; those three plus `radial` (f32) for `vortex`. No extra takes a curve. |

#### attribute

Every attribute — channel, `PTYP` attribute or force attribute — is the same map:

| key | meaning |
|---|---|
| `value` | An f32 position takes a finite number (an integer is accepted when it is exactly an f32). A u32 position takes an integer, `0xHHHHHHHH`, or a name, hashed with `pandemic_hash_m2`. |
| `curve` | `none`, or a list of at least one `[time, value]` key. Refused at a position that takes no curve (tables above). |
| `options` | A list of `bit7`, `resample`, `bit9`, each at most once; `[]` for none. Only an f32 position takes options. `resample` sets bit 8, which makes the loader resample a `TRFM` curve to 100 words; `bit7` and `bit9` set bits 7 and 9. |

A minimal effect form — one emitter spawning on one triangle, drawing the sprite `my_spark_dot`,
no forces. The `colour` list is exactly 100 keys; a YAML anchor (`&k`) and its aliases (`*k`)
repeat one key:

```yaml
shapes:
  - - [0.5, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0]
emitters:
  - transform: [[1, 0, 0, 0], [0, 1, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]]
    channels:
      posx: { value: 0.0, curve: none, options: [] }
      posy: { value: 0.0, curve: none, options: [] }
      posz: { value: 0.0, curve: none, options: [] }
      rotx: { value: 0.0, curve: none, options: [] }
      roty: { value: 0.0, curve: none, options: [] }
      rotz: { value: 0.0, curve: none, options: [] }
      sclx: { value: 1.0, curve: none, options: [] }
      scly: { value: 1.0, curve: none, options: [] }
      sclz: { value: 1.0, curve: none, options: [] }
    geom: { shape: 0, word: 1 }
    particle:
      flags: 0
      attributes:
        name: { value: my_spark_particle, curve: none, options: [] }
        size: { value: 0.3, curve: [[0, 0.3], [100, 0.0]], options: [] }
        sizevar: { value: 0.0, curve: none, options: [] }
        mass: { value: 1.0, curve: none, options: [] }
        massvar: { value: 0.0, curve: none, options: [] }
        life: { value: 1.0, curve: none, options: [] }
        lifevar: { value: 0.2, curve: none, options: [] }
        '0x497A1895': { value: 0.0, curve: none, options: [] }
        '0x1792B524': { value: 0.0, curve: none, options: [] }
        '0x10831673': { value: 1.0, curve: none, options: [] }
        '0xB6197EFE': { value: 0.0, curve: none, options: [] }
        '0x6CF0BE14': { value: 1.0, curve: none, options: [] }
        '0xBE968D3B': { value: 0.0, curve: none, options: [] }
        '0xC558C9D8': { value: 1.0, curve: none, options: [] }
        '0xD80DF37F': { value: 0.0, curve: none, options: [] }
        '0x720F22F8': { value: 1.0, curve: none, options: [] }
        '0x4712719F': { value: 0.0, curve: none, options: [] }
        '0xB3DBB6C0': { value: 1.0, curve: none, options: [] }
        '0x4C49B137': { value: 0.0, curve: none, options: [] }
        '0xC3592BB7': { value: 2, curve: none, options: [] }
        scale: { value: 1, curve: none, options: [] }
        rate: { value: 20.0, curve: none, options: [] }
        ratevar: { value: 0.0, curve: none, options: [] }
        spread: { value: 45.0, curve: none, options: [] }
        spreadvar: { value: 0.0, curve: none, options: [] }
        speed: { value: 3.0, curve: none, options: [] }
        speedvar: { value: 0.0, curve: none, options: [] }
        inheritvel: { value: 0.0, curve: none, options: [] }
        inheritvelvar: { value: 0.0, curve: none, options: [] }
        '0x35ACBAB7': { value: 0.0, curve: none, options: [] }
        '0x1B878602': { value: 360.0, curve: none, options: [] }
        emissiondir: { value: 0, curve: none, options: [] }
      colour: [&k { rgba: [255, 160, 32, 255], half: '0x3C00' },
        *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k,
        *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k,
        *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k,
        *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k, *k,
        *k, *k, *k]
      frames: [my_spark_dot]
forces: []
```

Every one of the 314 retail effects expresses as this form, reads back and re-encodes to its own
bytes, so a retail effect is the most direct template for a new one.

### The template form

Declared inline under `add_fx`'s `template:`, checked against the game's `worldentity` component
schemas. **There are no defaults** and nothing is copied from another template.

| key | type | meaning |
|---|---|---|
| `name` | string | The template name `Pg.Spawn` and `ObjectState.StartEmitter` look it up by. Its key is derived from it. |
| `name_flag` | integer 0–255 | The `Name` record's flag byte. |
| `components` | map | Every component, by class name. A value is one map of fields, or a list of maps for a class held more than once. `Name` is not a class here — the name and its flag are `name` and `name_flag`. |

A field key is the field's name (hashed with `pandemic_hash_m2`) or its hash as `0xHHHHHHHH`. Every
field of the class's schema is given exactly once; a missing, unknown or repeated field is an error.
A value is checked against the field's schema type:

| field | value |
|---|---|
| bit field, 1 bit wide | `true` / `false` |
| bit field, *w* bits wide | an integer below 2^*w* |
| `Byte`, `U8` (codes 1, 2) | an integer 0–255 |
| `Short`, `U16` (codes 3, 4) | an integer 0–65535 |
| `Int` (code 5) | an integer in the `i32` range |
| `Hash`, `Enum` (codes 6, 9) | a name (hashed) or `0xHHHHHHHH` |
| `F32` (code 7) | a finite number |
| `Vec3` (code 10) | three finite numbers |
| `Blob32` (code 11) | eight finite numbers |
| `PointLocation`'s text, an inline string | a string |

`RedEffectComponent`'s `name` field (`0x1DE5C824`) names the effect; its per-distance factor
(`0x62C7746E`) must be 0 when the effect has an emitter without `GEOM` (M0309).

---

## replace_fx

**Data, same-hash.** Edits an effect the game ships, in place. `target` names the effect directly
or through a template that starts it (the effect named by that template's one
`RedEffectComponent`), and `edits` is an [edits form](#the-edits-form) file applied in order. After
the last edit the effect is checked against every rule the effect writer enforces.

Two `replace_fx` that resolve to one effect are a hard conflict, whether either names it directly
or through a template: inside one Shipment that is `M0120`, across the installed set `qm link`
refuses it (`M0207`). An effect or template another Shipment's `add_fx` adds is a target only when
this Shipment requires that Shipment.

| field | required | meaning |
|---|---|---|
| `target` | yes | A one-key map ([FxTarget](#fxtarget)). |
| `edits` | yes | The edits form file, `src/`-relative: `.yaml`, `.yml`, `.json` or `.toml`. |

### FxTarget

| form | meaning |
|---|---|
| `{effect: <name or 0xHHHHHHHH>}` | The effect itself. |
| `{template: <name>}` | The effect the named template starts. The template must be registered under one key and carry exactly one `RedEffectComponent`. |

```yaml
- kind: replace_fx
  target: { template: global_particle_fire_carhood }
  edits: src/fx/fire_edits.yaml
```

### The edits form

A document with one key, `edits`: an ordered, non-empty list of operations, each tagged by `op`.
Emitters, forces and shapes are addressed by index.

| `op` | fields | what it does |
|---|---|---|
| `attribute` | `emitter`, `attribute`, and any of `value`, `curve`, `options` | edit one `PTYP` attribute |
| `channel` | `emitter`, `channel`, and any of `value`, `curve`, `options` | edit one `TRFM` channel |
| `colour_rgb` | `emitter`, `rgb` (red, green, blue) | set the red, green and blue of all 100 `COLR` keys, keeping each key's alpha and `half` |
| `colour_keys` | `emitter`, `keys` (100 `{rgba, half}`) | replace the `COLR` keys |
| `frames` | `emitter`, `frames` | replace the `TEXT` frames |
| `transform` | `emitter`, `transform` | replace the `TRFM` 4×4 |
| `flags` | `emitter`, `flags` | replace the `PTYP` flags |
| `geom` | `emitter`, `geom` (`{shape, word}` or `none`) | replace the emitter's `GEOM` |
| `force_params` | `force`, `params` | replace a force's parameters; the kind may change only to one that takes the same attributes (otherwise `remove_force` + `add_force`) |
| `force_attribute` | `force`, `attribute`, and any of `value`, `curve`, `options` | edit one `FRCE` attribute |
| `shape` | `shape`, `records` | replace one `EMTR` shape table |
| `add_emitter` | `at`, `emitter` (a whole emitter, as the effect form writes one) | insert an emitter before index `at` (`at` = the count appends) |
| `remove_emitter` | `emitter` | remove an emitter |
| `add_force` | `at`, `force` | insert a force |
| `remove_force` | `force` | remove a force |
| `add_shape` | `at`, `records` | insert a shape table; every `GEOM` naming a shape at or after `at` moves up one |
| `remove_shape` | `shape` | remove a shape table no `GEOM` names; every `GEOM` naming a later shape moves down one |

In an attribute edit an absent `value`, `curve` or `options` keeps the attribute's own, and at
least one must be given; `curve: none` removes the curve. Values, curves and options follow the
[attribute](#attribute) rules.

```yaml
edits:
  - { op: colour_rgb, emitter: 0, rgb: [0, 64, 255] }
  - { op: attribute, emitter: 0, attribute: size, value: 0.8 }
  - { op: attribute, emitter: 0, attribute: rate, curve: none }
  - { op: channel, emitter: 0, channel: posy, value: 0.5 }
  - op: add_force
    at: 0
    force:
      params: { kind: drag, magnitude: 0.5 }
      attributes:
        ampl: { value: 1.0, curve: none, options: [] }
        posx: { value: 0.0, curve: none, options: [] }
        posy: { value: 0.0, curve: none, options: [] }
        posz: { value: 0.0, curve: none, options: [] }
        rotx: { value: 0.0, curve: none, options: [] }
        roty: { value: 0.0, curve: none, options: [] }
        rotz: { value: 0.0, curve: none, options: [] }
        '0x2F68CD8F': { value: 0.0, curve: none, options: [] }
```

**Lint:** `M0254` — the edits form is missing, does not parse, or is empty. With the game: `M0260`
— the target resolves to no effect; `M0261` — an edit addresses a node the effect does not have, or
leaves it breaking a writer rule; `M0259` — a new frame names nothing; `M0309` — the edits leave an
emitter without `GEOM` in an effect a template starts with a non-zero per-distance factor.

**When:** recolouring, resizing or re-timing an effect the game ships, or adding emitters and
forces to it.

---

## add_fx_sprite

**Data, additive.** A new sprite frame for effects: `image` is drawn into the free square of the
`vfx` atlas `0x89E211AF` (the one texture every particle samples), and an `fxdict` record under
`pandemic_hash_m2(name)` names its rectangle. An effect's `frames` names the sprite by `name`.

Packing is deterministic — the same set of sprites gives the same bytes in any load order:

- **The free square** is the largest square of the base atlas, aligned to its own side, that no
  `fxdict` record lies over and whose every texel has alpha 0; on the game's atlas it is the 512²
  square at (1536, 0). The base atlas is the set's
  [replace_texture](Kinds-Models-and-Textures#replace_texture) of `vfx` when it has one, else the
  game's.
- **Placement:** each sprite is allocated the square of its larger side; sprites are placed largest
  first, then by key, each into the smallest free quadtree cell that holds it. Sprites that need
  more than the square holds are an error listing every sprite and the space left.
- **Drawing:** the sprites are composed onto transparent black over the square, its mips are
  box-filtered from it alone, and each level is BC3-encoded over the atlas body, which keeps its
  length.

`qm link` packs every installed Shipment's sprites into the one atlas and the one `fxdict`. A
Shipment names another Shipment's sprite as a frame only when it requires that Shipment.

| field | required | meaning |
|---|---|---|
| `name` | yes | The sprite name; its hash is the frame key. Not empty, and not written as `0xHHHHHHHH`. |
| `image` | yes | `src/`-relative PNG with straight (unpremultiplied) alpha, whose width and height are each a power of two from 4 to 512. |

```yaml
- kind: add_fx_sprite
  name: my_spark_dot
  image: src/fx/my_spark_dot.png
```

**Lint:** `M0304` — the image is missing, not a PNG, does not decode, or has a side that is not a
power of two from 4 to 512. `M0305` — the name is empty or written as a hash. With the game:
`M0306` — the key is already a record of the game's `fxdict`, or another Shipment's sprite;
`M0307` — the set's sprites do not fit the free square.

**When:** an effect needs a particle image the game's atlas does not have.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Kinds-Models-and-Textures](Kinds-Models-and-Textures) — `replace_texture` (including the `vfx` atlas repaint) and `add_model`
- [mercs2_mod_runtime](mercs2_mod_runtime) — the m2-sdk runtime whose `shader-registry` API registers `add_shader`'s tables
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm link`
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
