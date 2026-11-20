# Audio

The kinds that add, replace and load game sound: a bank encoded from WAV files, a whole shipped bank
replaced, one cue of a shipped bank replaced, one line of a shipped wavebank replaced wherever it plays,
and a load of sound the game or the Shipment already ships in a session that does not load it. The
bank-building kinds are authored as cues — a WAV plus the group and cue fields the engine reads — and
Quartermaster encodes the bank tables itself; no bank file is supplied. For the full list of kinds see
[Contribution-Kinds](Contribution-Kinds); for where contributions sit in a manifest see
[Shipment-Authoring](Shipment-Authoring).

A bank named `N` is three tables — soundbank (ASET type 21), sounddb (13) and wavebank (6) — each a
single-`data` UCFX container, all three entries of one block under `pandemic_hash_m2(N)`
(`src/sound.rs`). A cue plays only once its bank is loaded. Retail Lua loads some banks by name
(`MrxSoundBanks.LoadWaveBank` / `LoadSoundBank`); the engine loads every other bank itself, by its
retail name. Where a bank needs a Lua load, Quartermaster's mod loader of each session makes the calls
retail makes for its own banks, and the mirror calls unload it; see [Sessions](#loadsession). The
loaders are shared by every installed Shipment and rebuilt by `qm link`.

**Names and hashes.** `add_sound` mints its bank and cues, and a minted identity's hash is the hash of
its name, so a bank or cue there written as a bare `0xHHHHHHHH` is refused (M0215). The three override
kinds name a bank, cue, wavebank or line the game ships, so each takes a name or a bare hash, quoted in
YAML (`src/lint.rs` `sound_name_refusal`). A bank or wavebank written as a hash is its **entry's** hash:
for a `vo_*` one, the hash of `<bank>.<language>`. A cue or line written as a hash is its guid or clip
hash itself. When a name table is loaded, M0130 offers the name back for a hashed bank, wavebank, cue
or line (`src/names.rs`). `load_sound` loads by name, and refuses a hash (M0222).

Every `cues[].wave` / `cue.wave` / `wave` path is checked by M0110 (missing), M0111 (absolute or
escaping) and M0112 (outside `src/`, a warning).

---

## add_sound

**Data + Script, additive.** A bank of your own. Each authored cue becomes one wave, one single-wave
group and one single-track cue — the shape of retail `ui_PDA_Open_01_st` — and the three tables ship in
one block under `pandemic_hash_m2(bank)`. The block ships to the WAD of every session in `load_in`, and
that session's mod loader loads the bank's wavebank and then its soundbank. Code then plays a cue by
name (`Sound.CueSound`).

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

**When:** sounds your Lua or effects play by cue name.

---

## load_sound

**Script.** Has qm's loader load sound that the game or this Shipment already ships, in a session that
does not load it — a DLC level's voice banks in the main campaign, for example. It ships no table of its
own; it adds registrations to the loaders of the sessions in `in` (`src/sound.rs`
`sound_registrations`).

Each named soundbank and wavebank loads at the session's settle hook and unloads at its sound exit, as
an `add_sound` bank does. A `vo_` name is localized as retail localizes it, `<name>.<language>`
(`mrxsoundbanks.lua:80-87`), so it must exist for every language whose WAD is installed. A stream is
opened before any bank of the session loads and closed after they unload: from the folder its
`add_level` installs it to, by the path the DLC opens its own streams by, under the alias
`<stream>.pws` (`src/link.rs` `sound_subscriptions`).

| field | required | meaning |
|---|---|---|
| `soundbank` | one of the three | A soundbank, by the name `MrxSoundBanks` takes. |
| `wavebank` | one of the three | A wavebank, by name. |
| `stream` | one of the three | One of this Shipment's `add_level` streams, without `.pws` (for a `vo_` stream, without `.<language>.pws`). |
| `in` | yes | The sessions whose loader loads them: a list of [LoadSession](#loadsession), at least one, each at most once. |

```yaml
- kind: load_sound
  soundbank: vo_resident_DLCTest
  wavebank: vo_stream_DLCTest
  stream: vo_stream_DLCTest
  in: [gameplay]
```

**Lint:** `M0222` — it names no soundbank, wavebank or stream; a name is blank, has surrounding
whitespace or is a bare hash; `in` is empty or lists a session twice; or the stream is installed by no
`add_level` of the Shipment, or by more than one. With the game: `M0223` — a soundbank or wavebank that
neither the game, the language WADs beside `vz.wad` (for a `vo_` name), nor the Shipment's own
`level_asset` rows of `level: vz` hold.

**Composition:** it claims only the scripts of its sessions' loaders, so any number of `load_sound`
across a set compose (`src/blast.rs`).

**When:** a chatter set, a voice line or a level asset plays from a bank the session never loads on its
own.

---

## replace_sound_bank

**Data, same-hash.** Replaces a bank the game ships, wholesale. The soundbank and sounddb are encoded
from the authored cues and shipped under the bank's own entry name, so the game's own load of that bank
reads them. **A cue of the game's bank that the replacement does not declare is gone.** Needs the game
install, which it reads to find which WADs carry the bank.

Where the tables and the waves go depends on what loads the bank (`src/sound.rs` `bank_loader`):

- **A bank retail Lua loads** — a `vo_*` bank, or one of `ambience`, `amb_birds`, `collision_shared`,
  `destruction_shared`, `fol_shared`, `veh_shared`, `wpn_shared`, `building_destruct`, `veh_support`,
  `music`, `ui_hud` (gameplay) or `ui_shell`, `ui_hud`, `music` (front end): the soundbank and sounddb
  ship to each level that carries the bank and loads it — `vz.wad`'s gameplay banks in the Shipment
  overlay, `shell.wad`'s front-end banks in the shell patch. The waves ship in a wavebank of their own,
  `qm_<shipment>_<entry>`, which the mod loader of each session that loads the bank loads.
- **Any other bank** is loaded by the engine by its retail name (a `SoundEffect` component names it).
  All three tables ship under that name in one overlay block: the replacement soundbank and sounddb,
  and the game's wavebank with every retail wave at its own index and the replacement waves appended
  after them. No loader is involved, and no loader script is claimed.
- **A `vo_*` bank** is per language. `language` is required, the entry is `<bank>.<language>`, and the
  tables ship in that language's patch (`language_patch/<language>.wad`, merged into
  `data/<language>-patch.wad` at deploy).

Only one replacement of a bank can take effect: two Shipments replacing the same bank entry, or
replacing the same cue in it, conflict.

| field | required | meaning |
|---|---|---|
| `bank` | yes | The bank as the game's Lua loads it (`ui_hud`, `vo_mattias`, `wpn_pistol`), or a bare hash of its entry. |
| `language` | for `vo_*` banks | For a `vo_*` bank, the [Language](#language) whose copy is replaced. Must be absent for any other named bank. |
| `category` | yes | As for `add_sound`: one of the game's category names. |
| `cues` | yes | The bank's cues, in bank order — at least one. Each is a [SoundCue](#soundcue); `name` is the cue name code plays, or a bare hash of its guid. |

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

**Lint:** `M0214`, `M0216` as for `add_sound`. `M0215` — an empty or whitespace-padded bank or cue name,
no cues, or two cues of one guid. `M0217` — `language` given for a named bank that is not `vo_*`, or
missing for one that is. With the game: `M0218` — no game WAD carries the bank (a hashed bank is looked
up in the declared language's WAD, or in `vz.wad` and `shell.wad` without one), or no level that carries
it loads it (`vz.wad` carries `ui_shell` but loads it only through front-end code that the retail path
from the main menu into the game skips).

**When:** replacing every sound of a bank — a weapon's whole sound set, a character's voice lines in one
language.

---

## replace_sound_cue

**Data, same-hash.** Replaces one cue of a bank the game ships, leaving the rest of the bank as the game
has it. The bank's soundbank is forked, a single-wave group is appended, and the cue is rewritten to play
it. The cue keeps its index, so the bank's own sounddb still routes to it and is not shipped. Needs the
game install.

The bank is treated as for [replace_sound_bank](#replace_sound_bank): for a bank retail Lua loads, the
forked soundbank ships to each level that loads it and the wave goes in the Shipment's override
wavebank `qm_<shipment>_<entry>`; for an engine-loaded bank, the soundbank, the game's sounddb and the
game's wavebank with the wave appended ship together under the retail name; a `vo_*` bank needs
`language`. A cue that picks among several waves becomes a cue of one wave; to replace one take and keep
the others, use [replace_sound_wave](#replace_sound_wave).

Replacements of **different** cues of one bank compose: `qm link` merges every installed Shipment's
`replace_sound_cue` on a bank into one soundbank for the set. Two Shipments replacing the **same** cue
conflict.

| field | required | meaning |
|---|---|---|
| `bank` | yes | The bank the cue is in, as the game's Lua loads it, or a bare hash of its entry. |
| `language` | for `vo_*` banks | As for `replace_sound_bank`. |
| `category` | yes | The category of the appended group: one of the game's category names. |
| `cue` | yes | One [SoundCue](#soundcue). Its `name` is the existing cue it replaces, by name or bare hash. |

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

**Lint:** `M0214`, `M0215`, `M0216`, `M0217` as for `replace_sound_bank`. With the game: `M0218` — as for
`replace_sound_bank`, and also when the bank has no cue of that name (a cue the same Shipment's
`replace_sound_bank` declares for the bank counts as present).

**When:** changing one sound and keeping the rest of its bank — a menu click, one weapon's shot.

---

## replace_sound_wave

**Data, same-hash.** Replaces one line — one wave record of a wavebank the game ships — wherever it
plays. The build finds the wavebank's entry (`<wavebank>.<language>` for a `vo_*` one) in each WAD that
carries it, and the one record whose `+0x00` clip hash is `line`. In every soundbank of those WADs, each
group's reference to that record is pointed at the replacement wave, keeping its weight and every other
wave of the group, and every cue that reaches a moved reference gets its length recomputed. The forked
soundbanks ship as a `replace_sound_cue`'s do; the wave goes where an override's waves go (the override
wavebank `qm_<shipment>_<entry>` of a bank retail Lua loads, the bank's own wavebank for a bank the
engine loads), with the record's clip hash. Needs the game install.

The record itself cannot change in place: a wavebank streams or embeds by its own `+0x0A` kind, not per
record (`FUN_0082e8b0`), so the groups that play the line are pointed at the replacement wave rather
than the record being rewritten.

Replacements of different lines, and of cues, in one bank compose: `qm link` merges them into one
soundbank per bank. Two Shipments replacing the same line conflict (`src/blast.rs`, `Claim::SoundLine`).

| field | required | meaning |
|---|---|---|
| `wavebank` | yes | The wavebank as the groups name it (`vo_stream`), or a bare hash of its entry. |
| `language` | for `vo_*` wavebanks | For a localized wavebank, the [Language](#language) whose copy is replaced. Must be absent for any other named wavebank. |
| `line` | yes | The record's `+0x00` clip hash, as the name it is the hash of or a bare hash. The replacement record keeps it. |
| `wave` | yes | `src/`-relative WAV: uncompressed 16-bit PCM, mono or stereo, any rate above zero. |

```yaml
- kind: replace_sound_wave
  wavebank: vo_stream
  language: english
  line: "0x96FFDF9F"
  wave: src/sound/new_line.wav
```

**Lint:** `M0214` — the WAV is not uncompressed 16-bit mono or stereo PCM. `M0215` — an empty or
whitespace-padded wavebank or line. `M0217` — `language` given for a named wavebank that is not `vo_*`,
or missing for one that is. With the game: `M0218` — no game WAD carries the wavebank; no record, or
more than one, carries the line's clip hash; the carriers' copies place it differently; no group plays
it, so a replacement would change nothing; or a cue plays it through a group of another soundbank, whose
length its own bank's fork could not recompute (`src/sound.rs` `resolve_line`).

**When:** one voice-over take, or one wave shared by several cues, changed everywhere it plays, with the
cue's other variants left as they are.

---

## Shared field types

### SoundCue

One cue of an authored bank: a PCM16 WAV played by one single-wave group through one single-track cue.
Every field is a field of that group or cue, named for what the engine does with it. **All fields are
required.** The offsets are where each value is written (`src/manifest.rs`; RE in
`docs/reverse_engineer/audio_code_map.md` §11 of the research repo).

| field | type | written to | meaning |
|---|---|---|---|
| `name` | string | — | The name `Sound.CueSound` is given; the cue guid is `pandemic_hash_m2(name)`. In `replace_sound_cue` / `replace_sound_bank`, the game cue it replaces, by name or bare hash. |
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
| `priority` | float | group `+0x10` | Voice priority: with every voice busy, a starting instance takes the voice of the lowest-priority wave only when its own priority is higher. |
| `group_20` | float | group `+0x20` | Carried as written; no engine reader is known. `1.0` in every retail group but one. |
| `cue_16` | u16 | single-track cue `+0x16` | Carried as written; no engine reader is known. `0` in most retail cues. |
| `clip_hash` | u32 | wave record `+0x00` | Carried as written; no engine reader is known. |

Every float must be finite (the build refuses `inf` / `nan`). Integer fields accept YAML hex
(`0x5F593520`). To match a retail cue, copy its values from the game's bank — the examples above
follow retail `ui_PDA_Open_01_st` (`ui_hud` cue 57 → group 70).

### LoadSession

A session is one level WAD's Lua VM, and so a place a mod loader loads a bank. `add_sound` lists the
sessions in `load_in` and `load_sound` in `in`; for the override kinds the sessions follow from where the
game loads the bank. Each loader is a script Quartermaster mints, loaded as a library at its session's
entry hook; its body subscribes each bank to the session's load and unload hooks (`src/loader.rs`
`core_hooks`, `src/link.rs` `qm_modloader_source` / `qm_shell_modloader_source`).

| value | level | loader, and the hook that loads it | loads the banks at | unloads them at | where the bank's blocks ship |
|---|---|---|---|---|---|
| `gameplay` | `vz` | `qm_modloader`, at `world.scripts_loaded` | `world.begin` (player-visible gameplay first starts in a world) | `world.sound_exit`, after `MrxSoundBootstrap.ExitGame` | the Shipment overlay |
| `front_end` | `shell` (main menu) | `qm_shell_modloader`, at `shell.boot` | `shell.open`, after `MrxSound.EnterShellState` | `shell.sound_exit`, after `MrxSound.ExitShellState` | the shell patch, `<shipment>.shell-patch.wad`, merged into `data/shell-patch.wad` at deploy |

An `add_sound` bank loads its wavebank and then its soundbank; an override registers its override
wavebank only; a `load_sound` registers each soundbank, wavebank and stream it names, and its streams
open before every bank of the session and close after every bank unloads. `_QM.sounds` records a load,
so a second load hook in one session loads nothing again and the unload hook unloads only what was
loaded. The hooks are rows of the catalogue
`crates/mercs2_quartermaster/data/hooks.tsv`.

A bank loaded in gameplay is linked into `vz.wad`'s scripts, so building it needs the game install and
the decompiled Lua corpus (`--corpus` / `--workshop-data`). The front-end loader is linked into the
scripts block of the `shell.wad` beside `vz.wad`; a missing `shell.wad` is a build error.
`MrxSoundBanks` reports no load failure, so the build checks that every bank a loader loads has its
wavebank in the blocks shipped for that level, and refuses otherwise.

### Language

The language of a `vo_*` bank's or wavebank's copy: `english`, `spanish`, `italian`, `french`, `german`,
`japanese`, `russian`. Retail Lua appends this token to every `vo_*` bank name before loading it, so the
entry replaced is `<bank>.<language>`, and the token is also the base name of that language's
`data/<language>.wad` and `data/<language>-patch.wad`.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm link`
- [mercs2_audio](mercs2_audio) — the bank encoder these kinds lower through
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
