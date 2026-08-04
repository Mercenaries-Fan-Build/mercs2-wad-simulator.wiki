# mercs2_audio

The Mercenaries 2 audio stack, reimplemented headlessly: device backend, software mixer, dual-deck music state machine, bank loader, voice-over arbitration and 3D positional audio.

Library crate (no binaries). Unusually **mature** for an engine-systems crate — ~3,700 LOC of real bodies, verified end-to-end against retail WAD data — not a scaffold. Its one open edge is the Lua binding seam, which is another crate's edit.

## Scope

`mercs2_audio` owns everything between a script-level `Sound.CueSound(...)` and int16 PCM leaving the process. It reimplements the two cooperating layers of the retail stack — **Pal** (Pandemic Audio Library, the low-level engine) and **Pangea** (`Pg*`, the high-level message bus, sound DB, music machine, banks) — as the real bodies behind the `Sound` (88 cfuncs) and `VO` (11 cfuncs) Lua namespaces.

Concretely it owns: `sounddb` cue-catalog parsing (cue GUID → `(wavebank hash, wave index)`), `wavebank` decode to resident PCM (PCM16 + IMA-ADPCM), a software voice pool with priority-steal, an int32-accumulator software mixer with per-voice resampling, 3D listener/attenuation/pan/Doppler, per-category volume/pitch fades plus a ref-counted master duck, a dual-deck crossfading music FSM, the 65-slot bank load state machine, and priority-arbitrated VO.

The retail backend is DirectSound8 + EAX2–5 with a software mixer thread on a 45 ms cadence. The PC build has **no hardware voice pool** (the Xbox `PalSoundXenonVoiceManager` family has no PC counterpart), so voice contention is pure software priority-steal — which is exactly what this crate models.

## Current state

Implemented and real across all modules; the whole crate renders **headless** (no audio device required), and `render(frames)` pulls interleaved int16 PCM directly.

- `sounddb` (~306 LOC) — parse/serialize, `find_cue` (direct-index below `0x401`, hashed GUID at/above), `find_cue_by_name`. On-disk layout **calibrated against shipped WAD blocks**: 28-byte header + 12-byte `{guid, bank_hash, wave_index}` entries. (The earlier 16-byte guess read 0 cues.)
- `wave` (~481 LOC) — `wavebank` record parser + PCM16/IMA-ADPCM decoders → `DecodedClip`/`Wavebank`. 36-byte clip record calibrated against `vz.wad` (1174/1174 clips) and `English.wad` (1071/1071).
- `voice` (~375 LOC) — `VoicePool`: acquire, priority-steal, the 16-state `InstanceState` FSM.
- `mixer` (~348 LOC) — int32 accumulate → saturate int16; `SampleSource`, `PcmSource` (with per-voice resampling from clip rate to mixer rate), `ToneSource`.
- `music` (~258 LOC), `categories` (~224 LOC), `backend` (~214 LOC), `banks` (~180 LOC), `spatial` (~172 LOC), `vo` (~143 LOC), `components` (~65 LOC), and `engine` (~584 LOC, the `AudioEngine` facade).

No `todo!()`/`unimplemented!()` in the hot path. The 9 retail `return 0` stubs (`SetSourceEnterMusic`, `AddFadeCategory`, …) stay as faithful no-ops. Parity gaps deliberately deferred (all tagged `[faithful-blocker: no]` in `DEFERRED.md`): EAX 2–5 reverb has no portable analog (`Sound.SetReverb*` is stored, not rendered); `.pws` stream voices record intent only; per-region music machines (one `MusicStateMachine` = one region); and surround channel-gain matrices (pan law is stereo).

End-to-end verification lives in `mercs2_probe/tests/audio_wad_probe.rs` (an `#[ignore]`d probe run: `cargo test -p mercs2_probe --test audio_wad_probe -- --ignored`): 226/853 resident cues in `vz.wad` decode to PCM with RMS > 0. In-crate tests cover the full cue → audible PCM path, voice steal, the crossfade, and distance attenuation.

## Seams

- **Consumes** [mercs2_core](mercs2_core) (`glam::Vec3` for positions/listeners, `Time`) and [mercs2_formats](mercs2_formats) (`hash::pandemic_hash_m2` to hash cue/state names to GUIDs).
- **Exposes** `AudioEngine` — the facade the `Sound.*`/`VO.*` bindings drive. Public surface re-exported at the crate root: `AudioEngine`, `MixerConfig`/`Mixer`/`PcmSource`, `SoundDb`/`CueEntry`, `Listener`/`ListenerSet`, `MusicStateMachine`, `VoManager`/`VoPriority`, `VoicePool`, `Wavebank`/`DecodedClip`, plus ECS `AudioListener`/`SoundEmitter` components.
- **Per-frame contract:** `tick(dt)` advances the FSMs/fades; `render(frames)` mixes PCM (headless); `pump(dt)` feeds the device at wall-clock rate (a no-op when headless, capped at 250 ms catch-up). `attach_output_device()` returns `false` and stays on `NullSink` when no device exists — never a hard failure.
- **Binding-wiring seam (open, not a gap):** the `Sound`/`VO` Lua tables in [mercs2_script](mercs2_script) still return `Installed::none()`. Wiring them — adding `AudioEngine` to the `EngineHost` and forwarding each cfunc — is the [mercs2_engine](mercs2_engine) owner's edit (see the "Binding-wiring seam" docs in `engine.rs`). Every engine body those bindings need already exists in this crate.

## Gotchas

- **`device` is on by default** and the engine/game never opt out — no audio behaviour is gated behind a build flag. It is optional only at *link* time: `cpal` pulls `alsa-sys`, which needs an i386 multiarch sysroot to cross-compile, so the headless WAD CLIs (`vo_extract`/`cue_probe`/`wavebank_layout_probe` in [wad_simulator](wad_simulator)) build with `default-features = false` and use only the decode side (`sounddb`, `wave`).
- **`CpalSink` is a faithful substitute, not a reimplementation.** The mixer reproduces the exe's *software* mix exactly; cpal only stands in for the DirectSound secondary buffer the finished int16 frames stream into.
- **`AudioSink` is not `Send`.** The exe runs audio on one thread and `cpal::Stream` is `!Send` everywhere; drive the engine from one thread to match.
- **A cue whose wave is not resident still allocates a (silent) voice** — faithful to the exe allocating a voice before its wave streams in.
- The format byte's `0x02` is a sample **width**, not an IMA codec id — embedded clips are PCM16.

## Usage

```rust
use mercs2_audio::{AudioEngine, Listener, MixerConfig, SoundDb};
use mercs2_core::glam::Vec3;

let mut eng = AudioEngine::new(MixerConfig { sample_rate: 44100, channels: 2 });
eng.attach_output_device(); // false + stays headless if no device
eng.set_listener(0, Listener { active: true, ..Listener::default() });

eng.set_sounddb(SoundDb::parse(&sounddb_body).expect("sounddb"));
let _audible = eng.load_wavebank(&wavebank_body);

if let Some(voice) = eng.cue_sound_by_name("sfx_explosion", Some(Vec3::new(3.0, 0.0, 0.0)), None) {
    eng.stop_sound(voice);
}

eng.tick(dt);              // advance FSMs/fades
eng.pump(dt);              // feed the device at wall-clock rate (no-op headless)
let pcm: Vec<i16> = eng.render(2048); // or render explicitly
```

## See also

- [mercs2_core](mercs2_core), [mercs2_engine](mercs2_engine), [mercs2_game](mercs2_game), [mercs2_script](mercs2_script) — hosts and consumers
- [mercs2_formats](mercs2_formats) — the Pandemic hash used to resolve cue/state names
- [wad_simulator](wad_simulator) — the headless decode-side CLIs (`vo_extract`, `cue_probe`, `wavebank_layout_probe`)
- Sibling systems: [mercs2_anim](mercs2_anim), [mercs2_physics](mercs2_physics), [mercs2_ui](mercs2_ui), [mercs2_vehicle](mercs2_vehicle)
- [Architecture](Architecture)
