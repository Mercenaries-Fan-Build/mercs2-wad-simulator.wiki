# mercs2_audio

The Mercenaries 2 audio stack, reimplemented: the sound-bank codecs and encoder, cue playback, voice pool, software mixer, 3D emitters, dual-deck music state machine, bank loader, voice-over arbitration, and the device backend.

**Kind:** library. **Dependencies:** [mercs2_core](mercs2_core) (`glam`, `Time`, and the game's random generator `random::Lcg`), [mercs2_formats](mercs2_formats) (`pandemic_hash_m2`), and `cpal` behind the default `device` feature.

## Scope

`mercs2_audio` owns everything between a script-level `Sound.CueSound(...)` and int16 PCM leaving the process, and the bank tables a mod ships sounds in. It reimplements the two cooperating layers of the retail stack — **Pal** (Pandemic Audio Library, the low-level engine) and **Pangea** (`Pg*`, the high-level message bus, sound DB, music machine, banks) — as the bodies behind the `Sound` (88 cfuncs) and `VO` (11 cfuncs) Lua namespaces.

The retail backend is DirectSound8 + EAX2–5 (`FUN_00831b10`) with a software mixer thread on a 45 ms cadence (`FUN_00831ee0` → `FUN_00836610` MixSources). The PC build has **no hardware voice pool**, so voice contention is pure software priority-steal (`FUN_00837830` / `FUN_00837c50`) — which is what this crate models. Everything runs **headless**; device output is a portable `cpal` substitute for the DirectSound secondary buffer.

Code map: `docs/reverse_engineer/audio_code_map.md` (+ `docs/data/audio_code_map.json`).

## The bank tables

A bank named `N` is three tables, each starting with the `u32` version `0x1D` then the bank hash `m2(N)`:

| Table | Type hash / ASET type | Module | What it holds |
|---|---|---|---|
| `wavebank` | `0xF753F6D0` / 6 | `wave` (`WavebankFile`, `Wavebank`, `DecodedClip`) | wave records (clip hash, channels, format, rate, frames) and their embedded PCM16 blobs, or a `.pws` stream reference |
| `soundbank` | `0x9F8BCA10` / 21 | `soundbank` (`Soundbank`), `multitrack` | sound groups (single-wave, 64 bytes; multi-wave, `0x68 + 12 × waves`) and cues (single-track, 24 bytes; multi-track: tracks of timed sounds plus automation) |
| `sounddb` | `0xE5273C14` / 13 | `sounddb` (`SoundDb`) | 28-byte header + 12-byte `{guid, soundbank hash, soundbank cue index}` entries sorted by guid (+ the global catalog's category tree and parameters) |

Retail ships the three as entries of **one block** under the bank's name hash, each wrapped as `mercs2_formats::ucfx::build_wrapped_block` wraps a payload. Each codec parses and serializes exactly; `tests/retail_banks.rs` re-encodes every audio table in `vz.wad` (95 wavebanks, 76 soundbanks, 77 sounddbs) byte-identically.

A cue resolves through the chain the engine follows: `sounddb` entry → that soundbank's cue → its one group (single-track) or, for every sound of every track, one of the sound's weighted groups (multi-track) → one of the group's weighted `{wavebank, wave index}` waves → the resident decoded clip. The sounddb's third field is the **soundbank cue index**, not a wave index; a wavebank record's data offset (`+0x20`) is relative to the **record's own start**.

## Usage

### Playing cues

```rust
use mercs2_audio::{AudioEngine, Listener, MixerConfig, SoundDb};
use mercs2_core::glam::Vec3;

let mut eng = AudioEngine::new(MixerConfig { sample_rate: 44100, channels: 2 });
eng.attach_output_device();                    // false, and stays headless (NullSink), with no device
eng.set_listener(0, Listener { active: true, ..Listener::default() });

// A bank's three bodies, pulled from the WAD. A body outside the measured layout is an error.
eng.set_sounddb(SoundDb::parse(&sounddb_body)?);
eng.load_soundbank(&soundbank_body)?;
let audible = eng.load_wavebank(&wavebank_body)?; // clips carrying samples

// Hashed to a guid and resolved sounddb → soundbank cue → group → wave.
let cue = eng.cue_sound_by_name("sfx_explosion", Some(Vec3::new(3.0, 0.0, 0.0)))?;

// Per frame: fire the cue's sounds and automation, advance the FSMs/fades, feed the device.
eng.tick(dt);
eng.pump(dt);                                  // no-op when headless
let pcm: Vec<i16> = eng.render(2048);          // or pull interleaved int16 frames explicitly

eng.stop_sound(cue);
```

| `AudioEngine` call | What it does |
|---|---|
| `set_sounddb`, `load_soundbank`, `load_wavebank` | Install the cue catalog; hold a soundbank / decoded wavebank resident. `SoundDb::merge` merges several catalogs (cues, categories, parameters). |
| `resolve_cue(&CueEntry)` → `ResolvedCue` | Follow a cue through every path it can play, or a `ResolveError` naming the hop that failed (soundbank or wavebank not resident, an index out of range, a guid mismatch, an empty choice, an unknown selection mode, a `.pws`-streamed wave). |
| `cue_sound(id, position)` / `cue_sound_by_name` / `cue_sound_with_params` / `cue_sound_with_source` | Start a cue; returns a `CueHandle`, or a `CueError` (`Unknown`, `Resolve`, `Automation`, `FilterScan`, `Child`, `Outranked`). |
| `cue_sound_on_object(object, position, id)` | `Sound.CueSound(emitter, cue)`: the cue plays through that object's emitter record (object 0 plays 2D). |
| `update_object_emitters(dt, &mut Lcg, position_of)` / `update_emitter` | Once a frame, before `tick`: move each object's emitter to its object (see Gotchas). |
| `cue_voices` / `cue_instances` / `cue_children` / `cue_is_playing`, `pause_sound`, `stop_sound`, `stop_and_flush_all_sounds` | Inspect and control a started cue. |
| `set_global_param(hash, value)` | The value a curve over a global parameter reads. |
| `set_rng_seed(u32)` | Reseed the engine's selection generator (`select::PalRng`) — how a host makes playback repeatable. |
| categories, master volume, music, banks, VO | `set_category_volume` / `_pitch`, `fade_category_down` / `_up`, `duck_master_volume` / `unduck_master_volume`; `add_music_state`, `add_music_transition`, `bind_music_cue`, `transition_music`; `load_sound_bank`, `load_wave_bank`, `load_bank_with_callback(name, BankKind, cb)`, `unload_bank`, `bank_is_loaded`; `vo_cue`, `vo_cancel`, `vo_set_cinematic_mode`, … |
| `tick(dt)`, `render(frames)`, `render_tick()`, `pump(dt)` | Advance playback and FSMs; mix; feed the device at wall-clock rate. |

### Encoding a bank — the `encode` module

`encode` builds a bank's three table bodies. It backs the Quartermaster sound kinds: `add_sound` uses `encode_bank`, `replace_sound_cue` uses `retarget_cue`, `replace_sound_wave` uses `retarget_wave` then `recompute_lengths`, and WAV input goes through `wav::read_pcm16_wav` — see [Kinds-Audio](Kinds-Audio) for authoring them in a Shipment.

```rust
use mercs2_audio::encode::{encode_bank, BankSpec, CueSpec, Pcm16, UI_PDA_OPEN_CUE, UI_PDA_OPEN_GROUP};
use mercs2_formats::hash::pandemic_hash_m2 as m2;

let bank = encode_bank(&BankSpec {
    name: "mod_ui_sounds".into(),                // for messages
    hash: m2("mod_ui_sounds"),                   // the bank hash every table carries; a new bank's is m2(name)
    cues: vec![CueSpec {
        name: "mod_click".into(),                // for messages
        guid: m2("mod_click"),                   // what Sound.CueSound(name) looks up; a new cue's is m2(name)
        category: "ui".into(),                   // must hash to one of RETAIL_CATEGORIES
        sound_id: m2("mod_click"),
        clip_hash: m2("mod_click"),
        pcm: Pcm16 { channels: 1, sample_rate: 44100, samples },
        group: UI_PDA_OPEN_GROUP,                // retail ui_PDA_Open_01_st's group values
        cue: UI_PDA_OPEN_CUE,
    }],
})?;
// bank.bank_hash, bank.wavebank, bank.soundbank, bank.sounddb
```

| Item | Purpose |
|---|---|
| `encode_bank(&BankSpec)` / `build_tables` | The simple path: cue `i` becomes wave `i`, single-wave group `i` and single-track cue `i`, plus a sounddb entry routing the cue's `guid` to it. Every table carries `BankSpec::hash`. |
| `encode_general(&TablesSpec)` / `build_general` | Waves (`WaveSpec`), groups (`GroupSpec`: `GroupHeadParams` + `GroupFormSpec::Single` or `::Multi` with `MultiGroupParams` and weighted waves) and cues (`CueDef`: `CueBodySpec::SingleTrack` or `::MultiTrack(MultiTrackCue)`) authored table by table. |
| `BankTables` / `EncodedBank` | The three tables as structures (`to_bytes()`), or as serialized bodies plus `bank_hash`. |
| `retarget_cue(&mut Soundbank, &CueSpec, wavebank, wave_index)` → `Retargeted` | Rewrite cue `spec.guid` of a parsed soundbank to play a new single-wave group appended after the bank's groups, whose wave lives at `wave_index` of the caller's `wavebank`. The cue keeps its guid and index, so the bank's own sounddb still routes to it; every other cue and group stays byte-identical. Returns the cue index, the new group index and the wave record to place. |
| `retarget_wave(&mut Soundbank, from, to)` | Point every reference of the bank's groups to wave `from` (`(wavebank, index)`) at `to`, keeping each reference's weight and every other wave of its group. Returns the indices of the groups it rewrote; every other byte stays as parsed. |
| `recompute_lengths(&mut Soundbank, groups, wave)` | Recompute the `+0x0C` length of every cue that reaches one of `groups`, finding wave records with `wave(wavebank, index)`. A cue that also reaches another soundbank's group is refused (`EncodeError::CrossBankCue`). Returns the indices of the cues it set. `cue_groups(&CueBody)` lists the `(soundbank, group)` pairs a cue can play. |
| `wave_record(what, clip_hash, &Pcm16)` | One embedded PCM16 wave record, checked as the encoder checks waves. |
| `GroupParams`, `CueParams`, `UI_PDA_OPEN_GROUP`, `UI_PDA_OPEN_CUE` | The group and cue fields a caller declares; the presets are group 70 / cue 57 of retail `ui_hud` (`ui_PDA_Open_01_st`), asserted against `vz.wad`. |
| `RETAIL_CATEGORIES` (19) / `RETAIL_CATEGORY_NAMES` (14) | The retail `Mercs2Globals` category tree verbatim, and the 14 categories whose names are known: `ambience`, `chatter`, `collision`, `explosion`, `foley`, `music`, `Non_Action_Hijack`, `non_ui`, `sfx`, `source`, `ui`, `vehicle`, `vo`, `weapon`. |

Fields whose meaning is not established are never filled in by the encoder: they are fields of `GroupParams` / `CueParams` (or the ids of `CueSpec`) the caller passes. Derived fields are computed as retail carries them — the sounddb sorted by guid, blobs 16-byte aligned, and each cue's `+0x0C` length by `duration::cue_length_s` (−1 when anything the cue plays loops, otherwise the latest end among its sounds and automation; `tests/retail_banks.rs` checks it bit for bit on 14,818 of the 14,834 cues in `vz.wad` and `English.wad`). Every multi-track entry must name a group of the same bank, since the length needs its waves.

`EncodeError` names what was refused: an empty name, no cues, no waves or groups, a duplicate guid, an unknown category, audio that is not 1 or 2 channels / not a whole number of frames / empty / rate 0, a wave, group or cue index out of range, an empty choice list, a selection mode other than 0–2, a count too large for its field, a serializer refusal, a length that cannot be computed, or a cue to remeasure that also plays another soundbank's group.

```rust
use mercs2_audio::encode::{retarget_cue, CueSpec};
use mercs2_audio::soundbank::Soundbank;
use mercs2_audio::wav::read_pcm16_wav;
use mercs2_audio::wave::WavebankFile;

let pcm = read_pcm16_wav(&std::fs::read("pda_open.wav")?)?;
let mut ui_hud = Soundbank::parse(&game_soundbank_body)?;
// guid: the cue to rewrite, as the game's bank carries it
let spec = CueSpec { name: "ui_PDA_Open_01_st".into(), guid: m2("ui_PDA_Open_01_st"), category: "ui".into(), sound_id, clip_hash, pcm, group, cue };
let mine = m2("my_waves");
let r = retarget_cue(&mut ui_hud, &spec, mine, 0)?;
let wavebank = WavebankFile { bank_hash: mine, stream_name: None, records: vec![r.record] }.to_bytes()?;
let soundbank = ui_hud.to_bytes()?;
```

`wav::read_pcm16_wav` accepts uncompressed 16-bit PCM, mono or stereo, at any rate above zero, and refuses everything else with a `WavError` naming the reason (not RIFF/WAVE, a RIFF size that does not match the file, a truncated chunk, a missing or duplicate `fmt `/`data` chunk, `data` before `fmt `, a format tag other than 1 — `WAVE_FORMAT_EXTENSIBLE` included — a width other than 16 bits, a channel count other than 1 or 2, rate 0, or a data chunk that is empty or ends inside a frame). `wav::write_pcm16_wav(&Pcm16)` writes the shape the reader reads — `RIFF`/`WAVE`, a 16-byte PCM `fmt ` chunk and one `data` chunk — and refuses samples whose data chunk does not fit a `u32`.

`route::route(&[SoundDb], &[Soundbank])` lists which cues can play which waves from the tables alone (no decoding), for tools.

## Modules

| Module | Owns |
|---|---|
| `sounddb` | The `0x1D`-tagged cue catalog: exact parse/serialize, `find_cue` (direct index below `0x401`, hashed guid at/above), `find_cue_by_name`, `merge`. |
| `soundbank` / `multitrack` | `Soundbank` (groups and cues, exact) and `MultiTrackCue` (tracks, timed sounds, weighted entries, automation). |
| `wave` | `WavebankFile` (exact parse/serialize) + PCM16 / IMA-ADPCM decoders → `DecodedClip` / `Wavebank`. |
| `encode` / `wav` / `route` / `duration` | The encoder, the WAV reader, table routing, and the cue length rule (above). |
| `select` | `PalRng` and `pick`: the engine's sequential / weighted / weighted-without-repeat selection and its generator. |
| `automation` | A track's or cue's automation evaluated as `FUN_0083b4a0` does: volume / pitch ramps, LFOs (8,192-entry sine table), parameter curves, output-channel multipliers (kind 4), child cues (kind 7), the kind-9 filter outputs. |
| `playback` | A started cue's per-frame state: instance start draws (base volume, pitch, start delay), track and cue composition, loops, sound firing. |
| `voice` | `VoicePool`: acquire, priority-steal, the 16-state `InstanceState` FSM (`FUN_00836c70`). |
| `mixer` | The per-source mix path (6-channel int32 scratch, the wave kernel's integer gains and 32.32 step, the wave's filter, commit, int16 saturation); `SampleSource`, `PcmSource`, `ToneSource`. |
| `filter` | `Biquad`: the kind-9 low-pass filter a wave carries (`FUN_0083f2d0`). |
| `spatial` | `Listener` / `ListenerSet` (max 4); speaker gains, distance volume, Doppler, start delay as the mix computes them. |
| `emitter` | `Holder` (position, velocity) and the per-frame emitter update (`FUN_006036C0`). |
| `categories` / `music` / `banks` / `vo` | Category fades + ref-counted master duck; `MusicStateMachine` (dual-deck crossfade, `FUN_0082d7a0`); `BankManager` (65-slot load state machine keyed by bank name and `BankKind`, so a bank's soundbank and wavebank load and complete apart; completion callbacks; `pending()` lists the requested or loading banks, by name and kind); `VoManager` + `VoPriority` (`Cinematic` > `Briefing` > `Contract` > `Bounties` > `Freeplay`). |
| `backend` | The `AudioSink` trait (`submit`, `clear`, `queued` — samples submitted and still unplayed, 0 for a sink that does not buffer), `NullSink` (headless) and `CpalSink` (feature `device`). |
| `components` | ECS `AudioListener`, `SoundEmitter`. |
| `engine` | `AudioEngine`, the facade the `Sound.*` / `VO.*` bindings drive. |

## Seams

- **Consumes** [mercs2_core](mercs2_core) (`glam::Vec3`, `Time`, `random::Lcg` — the emitter jitter draws from the game's global random state, `DAT_00DFCBAC`) and [mercs2_formats](mercs2_formats) (`hash::pandemic_hash_m2`).
- **Driven by** [mercs2_engine](mercs2_engine) (re-exported as `mercs2_engine::audio`): `GameScriptHost` owns one shared `AudioEngine` and implements the `Sound.*` / `VO.*` `EngineHost` methods against it — `Sound.CueSound` is `cue_sound_on_object`, returning 0 (Lua `nil`) for an unknown, unresolvable or outranked cue and panicking on an `Automation` / `FilterScan` / `Child` refusal. `GameScriptHost::update_sound_emitters` moves the emitters each fixed step; `asset::ResidentAudio::install` loads the resident banks.
- **Used by** [mercs2_quartermaster](mercs2_quartermaster) for the sound kinds ([Kinds-Audio](Kinds-Audio)), by [mercs2_workshop](mercs2_workshop) (WAV export through `wav::write_pcm16_wav`, preview playback paced by `AudioSink::queued`), and by [wad_simulator](wad_simulator)'s headless WAD CLIs (`cue_probe`, `vo_extract`, `wavebank_layout_probe`, …) with `default-features = false`.

## Features

| Feature | Default | Effect |
|---|---|---|
| `device` | on | Links `cpal` for `backend::CpalSink`. No audio behaviour is gated behind it; with it off, or with no device present, the mixer runs on `NullSink`. It exists so decode-side consumers avoid linking `alsa-sys`, which breaks the 32-bit cross build. |
| `retail` | off | Builds the game-gated tests `retail_banks` and `retail_fields`, which read the `vz.wad` named by the repo-root `.mercs2-local.toml` and fail when it is missing: `cargo test -p mercs2_audio --features retail --test retail_banks`. |

## Gotchas

- **The game must load soundbanks too.** The chain's first hop is the soundbank; a host that loads only wavebanks and sounddbs resolves nothing.
- **FindCue answers with the first loaded table.** The sounddb loader appends each table at the tail of the list FindCue walks from the head (`FUN_00835b80`, `FUN_00835a70`), so when two loaded tables route one guid, the one loaded first wins. A new cue under a name the game already routes never plays; changing a game cue means rewriting it in the game's own bank (`retarget_cue`).
- **`cue_sound` returns a `CueHandle`, not a voice.** The playback fires one voice per sound instance on `tick`; a cue's sounds fire on the next frame. A multi-track cue draws once at start and plays only if its `+0x18` probability is not below the draw, so a started cue can fire nothing.
- **Refused at start, never played partially.** A cue whose chain does not resolve, a curve whose parameter is unset or lies past its last point, a cue with more curves than events (the kind-9 filter scan would read past the event table), or a kind-7 child that is itself refused, is a `CueError`. `tests/retail_banks.rs` asserts that of the 1,198 per-bank cues in `vz.wad`, 1,012 resolve and play with every `vz.wad` bank resident (177 reach a `.pws`-streamed wave, 9 reach `English.wad` wavebanks), and 1,019 play with `English.wad`'s wavebanks resident too.
- **`stop_sound` releases, as the engine's cue stop (`FUN_00835720`) does:** the voices fade, tracks stop looping, nothing more fires, every track and the cue start their kind-7 child ("tail") cue. `stop_and_flush_all_sounds` drops every cue with no release.
- **Loops.** A track or cue with a non-zero loop count wraps from its loop end to its loop start (`0xFF` = for ever). A multi-wave group's `+0x2C` loop count plays its wave `1 + count` times (`0xFF` is 256 plays).
- **Positional or 2D is the group's call.** The sounddb record has no flags; an instance plays positionally when its group's `+0x14` is set and the cue was started at a position. An instance's final volume is clamped to `[0, 1]` before mixing.
- **Emitter sources mix against listener 0 only**, with five speaker gains, the group's distance volume (`+0x18` / `+0x1C` / `+0x24`) and a Doppler factor scaled by the group's `+0x28`.
- **Emitters move with their objects.** Each frame `update_object_emitters` drops each record's finished cues, moves its holder to the object's position plus a ±0.0002 jitter (four draws from the game's global random state), sets its velocity to the finite difference `(new − old) / dt` (the engine never reads a physics velocity), and frees a record with no cues left. An object that has vanished leaves its emitter in place; its for-ever-looping cues are stopped and its finite cues play to their end.
- **The output stream is six channels.** A two-channel device takes channels 0 and 1, a one-channel device channel 0; a 3–5 channel device is refused.
- **`pump()` is a no-op when headless** and caps a stall at 250 ms of catch-up; use `render(frames)` to pull PCM explicitly.
- **`CpalSink` is a faithful substitute, not a reimplementation**, and `AudioSink` is not `Send` (`cpal::Stream` is `!Send`): drive the engine from one thread. EAX 2–5 reverb has no portable analog — `Sound.SetReverb*` is accepted and stored, not rendered.
- **The random generator is the engine's** (`select::PalRng`, a `mercs2_core::random::Lcg`); retail seeds it at startup from `QueryPerformanceCounter`.
- **A streamed wavebank's `.pws` name field is 16 or 32 bytes.** The retail banks carry a 16-byte NUL-padded name at `+0x18` and their records at `+0x10` = 40; the DLC's longer names (`vo_stream_DLCTest.pws`) take 32 bytes and records at 56. `WavebankFile` sizes the field as the first multiple of 16 that holds the name and a NUL (`wave::stream_name_field`), and the parser refuses a records offset that does not match it; `to_bytes` refuses a name of `MAX_STREAM_NAME_FIELD` (32) bytes or more.
- **An IMA-ADPCM block decodes to 64 frames** (`wave::BLOCK_FRAMES`): the header sample and 63 nibbles. The block's 64th nibble is padding and is dropped.
- **Streamed `.pws` voices** (`OpenStreamFile` / `CloseStreamFile`) record intent only, and one `MusicStateMachine` models one region; the 9 retail `return 0` stubs (`SetSourceEnterMusic`, `AddFadeCategory`, …) are faithful no-ops.

## See also

- [Kinds-Audio](Kinds-Audio) — authoring `add_sound`, `replace_sound_cue` and `replace_sound_bank` in a Shipment
- [mercs2_engine](mercs2_engine) — `GameScriptHost` and the resident-bank loader that drive this crate
- [mercs2_quartermaster](mercs2_quartermaster) — lowers the sound kinds through `encode`
- [mercs2_core](mercs2_core), [mercs2_game](mercs2_game), [mercs2_script](mercs2_script) — hosts and consumers
- [mercs2_formats](mercs2_formats) — the Pandemic hash and the block wrapping the three tables ship in
- [wad_simulator](wad_simulator) — the headless decode-side CLIs
- [Architecture](Architecture)
