# Animation kinds

The two kinds that ship Havok animation clips: an added clip under a name you choose, and a
same-hash replacement of a clip the game ships. Both build the container every retail Havok clip
uses from three source files. For the full list of kinds see
[Contribution-Kinds](Contribution-Kinds); for where contributions sit in a manifest see
[Shipment-Authoring](Shipment-Authoring).

The container both kinds build (`mercs2_formats::anim_container::build_clip_container`) is a packed
UCFX leaf of four chunks, written in this order:

| chunk | body |
|---|---|
| `info` | the two bytes `01 00` |
| `data` | the `clip` file, verbatim: a Havok 5.5 packfile carrying one `hka*Animation` |
| `trnm` | the `trnm` file, verbatim: `[u16 count][u16 flags][u32 lead][count × u32 HIER bone name-hash]` — the track→bone binding, one bone per transform track |
| `evnt` | the `events` file, verbatim, only when `events` is given: `[u32 count]`, then per event `[f32 seconds][name, NUL-terminated ASCII][category, NUL-terminated ASCII]` |

The three sources must belong together, and the same check runs in `qm lint` (M0213) and again in
`qm build`:

- the clip starts with the Havok packfile magic `57 E0 E0 57 10 C0 C0 10` and its `hkaAnimation`
  header reads;
- the `trnm` is exactly `8 + 4 × count` bytes, and `count` equals the clip's `numTransformTracks`;
- the `evnt`, when present, parses with no trailing bytes, and its event times are finite,
  non-negative and in non-decreasing order. Times are not bounded by the clip's duration — retail
  ships events that fire after the clip ends.

Retail uses `evnt` events for sound cues, voice lines and gameplay markers (`opendoor`); the
category is free text to the container (retail uses `sound`, `sound_surface`, `vo`, `camera`,
`sound_weapon`, `magazineA` and empty).

---

## add_animation

**Data, additive.** An `animation` asset (ASET type id 16) under `pandemic_hash_m2(name)`, the
key the engine's animation lookups use. The lowering reads nothing from the game, though `qm build`
still opens the game stack. A second Shipment adding the same name is a conflict.

| field | required | meaning |
|---|---|---|
| `name` | yes | The clip name; its hash is the asset key. |
| `clip` | yes | `src/`-relative Havok 5.5 packfile carrying one `hka*Animation` — what the Havok content tools emit. |
| `trnm` | yes | `src/`-relative `trnm` chunk body (layout above). |
| `events` | no | `src/`-relative `evnt` chunk body (layout above). Omit for a clip with no events. |

```yaml
- kind: add_animation
  name: my_laugh_fb
  clip: src/anim/laugh_fb.hkx
  trnm: src/anim/laugh_fb.trnm
  events: src/anim/laugh_fb.evnt
```

**Lint:** `M0213` — the clip, `trnm` and `events` do not belong together (rules above).

**When:** a clip nothing in the game has. Nothing in retail picks an added clip on its own; your Lua
plays it by name (the `qm-showcase` Shipment plays its added clip with `Human.PlayRawAnimation`).

---

## replace_animation

**Data, same-hash.** The same container `add_animation` builds, shipped under the hash of a clip
the game ships, so every model that looks the clip up by name gets the replacement data. A second Shipment
replacing the same clip is a hard conflict, not a load-order question.

`qm build` reads the target out of the game stack, so this kind needs the retail WADs. The target
must be an `animation` asset in the game, and it must be a Havok clip: the 29 retail `animation`
assets that are `MANM` keyframe animations (`MANM` / `MINF` / `TRCK` chunks, no Havok packfile) are
refused by name, because these sources cannot express one and writing a clip over one would change
the asset's kind.

| field | required | meaning |
|---|---|---|
| `target` | yes | The shipped clip, by name or bare `0xHHHHHHHH` hash. |
| `clip` | yes | As `add_animation`. |
| `trnm` | yes | As `add_animation`. |
| `events` | no | As `add_animation`. Omitting it ships the clip with no `evnt`, whether or not the clip it replaces had one. |

```yaml
- kind: replace_animation
  target: "0x16ADA7C0"
  clip: src/anim/taunt_fb.hkx
  trnm: src/anim/taunt_fb.trnm
```

**Lint:** `M0213` — as `add_animation`.

**When:** you want an animation the game already plays to look different, wherever the game
plays it.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Shipment-Authoring](Shipment-Authoring) — the manifest around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm link`
- [havok_extract](havok_extract) — reading the Havok packfiles the game ships
- [mercs2_anim](mercs2_anim) — the engine-side animation crate
