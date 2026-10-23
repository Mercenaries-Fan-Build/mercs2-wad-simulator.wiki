# Audio

The kinds that add and replace game sound: a new sound bank encoded from WAV files, a whole shipped
bank replaced, or one cue of a shipped bank replaced. All three are authored as cues — a WAV plus the
group and cue fields the engine reads — and Quartermaster encodes the bank tables itself; no bank file
is supplied. For the full list of kinds see [Contribution-Kinds](Contribution-Kinds); for where
contributions sit in a manifest see [Shipment-Authoring](Shipment-Authoring).

Bank, cue and category fields are **names**, never bare hashes: a sound name is what its guid is the
hash of, and a `0xHHHHHHHH` there is refused (M0215).

A bank named `N` is three tables — soundbank (ASET type 21), sounddb (13) and wavebank (6) — each a
single-`data` UCFX container, all three entries of one block under `pandemic_hash_m2(N)`
(`src/sound.rs`). A cue plays only once its bank is loaded. Where a bank needs loading, Quartermaster
generates the loader: each session's mod loader calls `MrxSoundBanks.LoadWaveBank` (and, for an
`add_sound` bank, `LoadSoundBank`) — the calls retail makes for its own banks — and the mirror unloads
on the way out. The loaders and their trampolines are shared by every installed Shipment and rebuilt by
`qm link`; see [Sessions](#loadsession).

Every `cues[].wave` / `cue.wave` path is checked by M0110 (missing), M0111 (absolute or escaping) and
M0112 (outside `src/`, a warning).

---

## add_sound

**Data + Script, additive.** A new sound bank. Each authored cue becomes one wave, one single-wave group
and one single-track cue — the shape of retail `ui_PDA_Open_01_st` — and the three tables ship in one
block under `pandemic_hash_m2(bank)`. The block ships to the WAD of every session in `load_in`, and that
session's mod loader loads the bank's wavebank and soundbank. Code then plays a cue by name
(`Sound.CueSound`).

Across an installed set, the bank name and every cue name are keys: two Shipments adding the same bank
or the same cue name conflict, because `FindCue` answers with the first loaded table that has the guid
and the other would never play. A cue named like a cue the game already has is refused for the same
reason (M0220) — to change a game cue, use [replace_sound_cue](#replace_sound_cue).

| field | required | meaning |
|---|---|---|
| `bank` | yes | The bank name: the entry-name hash of all three tables and the name the loader loads. Must not start with `vo_` — retail Lua appends the language to such a name before loading it. |
| `category` | yes | The category every cue's group is filed under. One of the game's category names: `ambience`, `chatter`, `collision`, `explosion`, `foley`, `music`, `Non_Action_Hijack`, `non_ui`, `sfx`, `source`, `ui`, `vehicle`, `vo`, `weapon` (`mercs2_audio::encode::RETAIL_CATEGORY_NAMES`). Compared by hash, which folds case. |
| `cues` | yes | The cues, in bank order — at least one. Each is a [SoundCue](#soundcue). |
| `load_in` | yes | The sessions whose loader loads the bank: a list of [LoadSession](#loadsession), at least one, each at most once. |

```yaml
- kind: add_sound
  bank: qm_showcase_sounds
  category: ui
  load_in: [gameplay, front_end]
  cues:
    - name: qm_showcase_chirp_up
      wave: src/sound/chirp_up.wav
      group_gain_db: -4
      cue_gain_db: -6
      pitch_semitones: 0
      positional: false
      min_distance: 10
      max_distance: 1000
      distance_exponent: 1
      doppler_scale: 1
      start_limit: 0
      sound_id: 0x5F593520
      priority: 0.95
      group_20: 1
      cue_16: 0
      clip_hash: 0x5F593520
```

**Lint:** `M0214` — a cue's WAV is not uncompressed 16-bit mono or stereo PCM. `M0215` — an empty,
whitespace-padded or bare-hash bank or cue name, a `vo_` bank name, a bank with no cues, or two cues
whose names hash alike (the hash folds case). `M0216` — `category` is not one of the game's categories.
`M0221` — `load_in` is empty or lists a session twice. With the game: `M0220` — a cue has the name of a
cue the game already routes (any installed language's banks included).

**When:** new sounds your Lua or effects play by cue name.

---

## replace_sound_bank

**Data, same-hash.** Replaces a bank the game ships, wholesale. The soundbank and sounddb are encoded
from the authored cues and shipped under the bank's own entry name, so the game's own load of that bank
reads them. **A cue of the game's bank that the replacement does not declare is gone.** Needs the game
install, which it reads to find which WADs carry the bank.

Where the tables go depends on what loads the bank (`src/sound.rs`):

- **A bank retail Lua loads** (a `vo_*` bank, or one of `ambience`, `amb_birds`, `collision_shared`,
  `destruction_shared`, `fol_shared`, `veh_shared`, `wpn_shared`, `building_destruct`, `veh_support`,
  `music`, `ui_hud`, `ui_shell`): the soundbank and sounddb ship to each level that carries the bank and
  loads it — `vz.wad`'s gameplay banks in the Shipment overlay, `shell.wad`'s front-end banks
  (`ui_shell`, `ui_hud`, `music`) in the shell patch. The waves ship in a wavebank of their own,
  `qm_<shipment>_<entry>`, which the mod loader of each session that loads the bank loads.
- **Any other bank** is loaded by the engine by its retail name (a `SoundEffect` component names it).
  All three tables ship under that name in one overlay block: the replacement soundbank and sounddb,
  and the game's wavebank with every retail wave at its own index and the new waves appended after them.
  No loader is involved.
- **A `vo_*` bank** is per language. `language` is required, the entry is `<bank>.<language>`, and the
  tables ship in that language's patch WAD (`data/<language>-patch.wad` at deploy).

Only one replacement of a bank can take effect: two Shipments replacing the same bank entry, or
replacing the same cue in it, conflict.

| field | required | meaning |
|---|---|---|
| `bank` | yes | The bank name as the game's Lua loads it (`ui_hud`, `vo_mattias`, `wpn_pistol`). |
| `language` | for `vo_*` banks | For a `vo_*` bank, the [Language](#language) whose copy is replaced. Must be absent for any other bank. |
| `category` | yes | As for `add_sound`: one of the game's category names. |
| `cues` | yes | The bank's cues, in bank order — at least one. Each is a [SoundCue](#soundcue); `name` is the cue name code plays. |

```yaml
- kind: replace_sound_bank
  bank: wpn_pistol
  category: weapon
  cues:
    - name: wpn_pistol_fire
      wave: src/sound/pistol_buzz.wav
      group_gain_db: 0
      cue_gain_db: -4
      pitch_semitones: 0
      positional: false
      min_distance: 10
      max_distance: 1000
      distance_exponent: 1
      doppler_scale: 1
      start_limit: 0
      sound_id: 0x8BF482DE
      priority: 0.96
      group_20: 1
      cue_16: 0
      clip_hash: 0x8BC8ABF3

- kind: replace_sound_bank
  bank: vo_mattias
  language: english
  category: vo
  cues:
    - name: my_mattias_line
      wave: src/audio/line.wav
      group_gain_db: -4.0
      cue_gain_db: -6.0
      pitch_semitones: 0.0
      positional: false
      min_distance: 10.0
      max_distance: 1000.0
      distance_exponent: 1.0
      doppler_scale: 1.0
      start_limit: 0
      sound_id: 0x0
      priority: 0.95
      group_20: 1.0
      cue_16: 0
      clip_hash: 0x0
```

**Lint:** `M0214`, `M0215`, `M0216` as for `add_sound`. `M0217` — `language` given for a bank that is
not `vo_*`, or missing for one that is. With the game: `M0218` — no game WAD carries the bank, or no
level that carries it loads it (`vz.wad` carries `ui_shell` but loads it only through front-end code
that the retail path from the main menu into the game skips).

**When:** replacing every sound of a bank — a weapon's whole sound set, a character's voice lines in one
language.

---

## replace_sound_cue

**Data, same-hash.** Replaces one cue of a bank the game ships, leaving the rest of the bank as the game
has it. The bank's soundbank is forked, a new single-wave group is appended, and the cue is rewritten to
play it. The cue keeps its index, so the bank's own sounddb still routes to it and is not shipped. Needs
the game install.

The bank is treated as for [replace_sound_bank](#replace_sound_bank): for a bank retail Lua loads, the
forked soundbank ships to each level that loads it and the wave goes in the Shipment's override
wavebank `qm_<shipment>_<entry>`; for an engine-loaded bank, the soundbank, the game's sounddb and the
game's wavebank with the new wave appended ship together under the retail name; a `vo_*` bank needs
`language`.

Replacements of **different** cues of one bank compose: `qm link` merges every installed Shipment's
`replace_sound_cue` on a bank into one soundbank for the set. Two Shipments replacing the **same** cue
conflict.

| field | required | meaning |
|---|---|---|
| `bank` | yes | The bank the cue is in, as the game's Lua loads it. |
| `language` | for `vo_*` banks | As for `replace_sound_bank`. |
| `category` | yes | The category of the new group: one of the game's category names. |
| `cue` | yes | One [SoundCue](#soundcue). Its `name` is the existing cue it replaces. |

```yaml
- kind: replace_sound_cue
  bank: ui_hud
  category: ui
  cue:
    name: ui_PDA_Open_01_st
    wave: src/sound/pda_triple_beep.wav
    group_gain_db: -4
    cue_gain_db: -6
    pitch_semitones: 0
    positional: false
    min_distance: 10
    max_distance: 1000
    distance_exponent: 1
    doppler_scale: 1
    start_limit: 0
    sound_id: 0x967E196A
    priority: 0.95
    group_20: 1
    cue_16: 0
    clip_hash: 0x967E196A
```

**Lint:** `M0214`, `M0215`, `M0216`, `M0217` as above. With the game: `M0218` — as for
`replace_sound_bank`, and also when the bank has no cue of that name (a cue the same Shipment's
`replace_sound_bank` declares for the bank counts as present).

**When:** changing one sound and keeping the rest of its bank — a menu click, one weapon's shot.

---

## Shared field types

### SoundCue

One cue of an authored bank: a PCM16 WAV played by one single-wave group through one single-track cue.
Every field is a field of that group or cue, named for what the engine does with it. **All fields are
required.** The offsets are where each value is written (`src/manifest.rs`; RE in
`docs/reverse_engineer/audio_code_map.md` §11 of the research repo).

| field | type | written to | meaning |
|---|---|---|---|
| `name` | string | — | The name `Sound.CueSound` is given; the cue guid is `pandemic_hash_m2(name)`. In `replace_sound_cue` / `replace_sound_bank`, the game cue it replaces. |
| `wave` | path | wavebank record | `src/`-relative WAV: uncompressed 16-bit PCM, mono or stereo, any rate above zero. |
| `group_gain_db` | float | group `+0x2C` | The sound instance's base volume in dB, stored as the linear gain `10^(dB/20)`. |
| `cue_gain_db` | float | cue `+0x08` | The cue's gain in dB (multiplied into the cue's volume each frame), stored as `10^(dB/20)`. |
| `pitch_semitones` | float | group `+0x30` | Base pitch, in semitones. |
| `positional` | bool | group `+0x14` | `true` plays from the emitter's own positioned source when it has one; `false` plays from the shared 2D source. |
| `min_distance` | float | group `+0x18` | Full volume up to this distance from the listener. |
| `max_distance` | float | group `+0x1C` | Silent from this distance. |
| `distance_exponent` | float | group `+0x24` | Exponent of the fall-off between the two distances. |
| `doppler_scale` | float | group `+0x28` | How much of the Doppler shift applies. |
| `start_limit` | u8 | cue `+0x06` | The cue starts only while fewer than this many instances of it are playing; `0` starts it every time. |
| `sound_id` | u32 | group `+0x00` | The sound id. Its one known reader refuses to start a group whose id is `0xEA1343AA`, `0xC05D8686` or `0xBB8AE67D` unless the game runs in English. In `vz.wad` it equals the guid of a cue that plays the group in 411 of 1,776 groups. |
| `priority` | float | group `+0x10` | Voice priority: with every voice busy, a new instance takes the voice of the lowest-priority wave only when its own priority is higher. |
| `group_20` | float | group `+0x20` | Carried as written; no engine reader is known. `1.0` in every retail group but one. |
| `cue_16` | u16 | single-track cue `+0x16` | Carried as written; no engine reader is known. `0` in most retail cues. |
| `clip_hash` | u32 | wave record `+0x00` | Carried as written; no engine reader is known. |

Every float must be finite (the build refuses `inf` / `nan`). Integer fields accept YAML hex
(`0x5F593520`). To match a retail cue, copy its values from the game's bank — the examples above
follow retail `ui_PDA_Open_01_st` (`ui_hud` cue 57 → group 70).

### LoadSession

A session is one level WAD's Lua VM, and so a place a mod loader loads a bank. `add_sound` lists the
sessions in `load_in`; for `replace_sound_bank` / `replace_sound_cue` the sessions follow from where the
game loads the bank.

| value | level | when the mod loader loads | when it unloads | where the bank's blocks ship |
|---|---|---|---|---|
| `gameplay` | `vz` | `wifpmcinterior._OnEnter` (entering the PMC HQ), through the `qm_modloader` trampoline; each bank once per session | after `MrxSoundBootstrap.ExitGame`, through a trampoline appended to `mrxsoundbootstrap` | the Shipment overlay |
| `front_end` | `shell` (main menu) | after `MrxSound.EnterShellState`, through `qm_shell_modloader` and a trampoline appended to `shell.wad`'s `mrxsound` | after `MrxSound.ExitShellState` | the shell patch, `<shipment>.shell-patch.wad`, merged into `data/shell-patch.wad` at deploy |

Building a Shipment whose sound loads in a session needs the game install and the decompiled Lua corpus
(`--corpus` / `--workshop-data`), because the loader trampolines are appended to the game's own scripts.
`MrxSoundBanks` reports no load failure, so the build checks that every bank a loader loads has its
wavebank in the blocks shipped for that level, and refuses otherwise.

### Language

The language of a `vo_*` bank's copy: `english`, `spanish`, `italian`, `french`, `german`, `japanese`,
`russian`. Retail Lua appends this token to every `vo_*` bank name before loading it, so the entry
replaced is `<bank>.<language>`, and the token is also the base name of that language's
`data/<language>.wad` and `data/<language>-patch.wad`.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm link`
- [mercs2_audio](mercs2_audio) — the bank encoder these kinds lower through
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
