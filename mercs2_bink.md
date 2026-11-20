# mercs2_bink

Bink 1 (`BIKi`) decoding for the game's shipped `Data\Movies\*.bik` files: the container, the video decoder, the DCT audio decoder, and the YUV → RGBA conversion the game's movie widgets use.

**Kind:** library. **Dependencies:** none. The decoders are written from the two specifications beside the crate, `crates/mercs2_bink/SPEC-video.md` and `crates/mercs2_bink/SPEC-audio.md`, which were read out of the game's own `binkw32.dll` and the movie bytes; ffmpeg was used only as a black box to check results.

## Scope

The crate decodes the one Bink variant the shipped movies use and refuses everything else with an error naming what it found. It owns no GPU state, no clock and no file I/O: a caller reads the file, hands the bytes to `Movie::parse`, and asks for frames in order.

## Modules

| Module | Owns |
|---|---|
| `container` | `Movie` — the borrowed file: `frame_count`, `width`, `height`, `fps` (numerator, denominator), `video_flags` (header word 36), `tracks`, and the frame index. `Movie::frame(i)` is frame `i`'s bytes; `Movie::split(i)` is one audio record per track (empty when the track has no audio that frame) and the video data after them. `AudioTrack` carries `max_buffer`, `flags` and `id`, with `rate()`, `channels()` and `is_dct()`. |
| `video` | `VideoDecoder` — `new(&Movie)`, then `decode(&Movie, index)` returning a `Frame`: 8-bit planes, `y` full size, `u` and `v` at half size each way, cropped to the visible area. |
| `audio` | `AudioDecoder` — `new(&AudioTrack)`, then `decode_record(record)` returning the record's 16-bit samples, channels interleaved. An empty record is no audio that frame. |
| `rgb` | `pixel(y, u, v)` and `to_rgba(&Frame)` — the MMX converter `BinkCopyToBuffer` gives a current CPU for surface type 5 (`A8R8G8B8`), each 2×2 block sharing its chroma sample. |

The crate root re-exports `AudioDecoder`, `AudioTrack`, `Movie`, `Frame` and `VideoDecoder`.

## Traps

- **Only `BIKi`.** `Movie::parse` rejects any other magic, a frame index shorter than the frame count or over 1,000,000 entries, and more than 0x100 audio tracks.
- **Frames decode in order from 0.** Inter frames read the previous one, so `decode` errors when the index is not the next one, or when it is handed a movie of a different size than the decoder was built for. To start over, build a new decoder (the engine's movie player re-parses and rebuilds to loop).
- **Alpha and grayscale movies are refused.** `VideoDecoder::new` errors on the alpha-plane (`0x100000`) and grayscale (`0x20000`) video flags; the specification reads those paths from code only.
- **A block left unwritten in a buffer no frame was decoded into is an error**, not zero-filled.
- **Audio is the DCT path, 16-bit only.** `AudioDecoder::new` errors on an RDFT or non-DCT track and on an 8-bit track. The transform size is 2048 samples at 44.1 kHz and above, 1024 at 22.05 kHz and above, 512 below.
- **`to_rgba` writes opaque alpha.** The game's surface has no alpha plane to copy. The conversion is the MMX fixed-point arithmetic, not an exact studio-to-full-range map: studio black `(16, 128, 128)` becomes `[0, 1, 0]`.
- **Build profile.** The workspace builds this crate at `opt-level = 3` in the dev profile, because every movie frame runs through it.

## Seams

- **Consumed by [mercs2_engine](mercs2_engine)** — a direct dependency, not re-exported. The engine's `movie` module plays one movie per movie widget the scripts start, using `Movie`, `VideoDecoder` and `rgb::to_rgba`; it does not use `AudioDecoder`, so movies in the engine play without sound.
- **Consumed by [mercs2_probe](mercs2_probe)** — the `bink-audio <movie.bik> <track index> <out.s16> [<other.s16>]`, `bink-video <movie.bik> <frames> <reference.yuv>` and `bink-frame <movie.bik> <frame> <out.png>` subcommands decode a track, compare the first frames against a yuv420p decode, and write one frame as the movie widget draws it.

## See also

- [mercs2_engine](mercs2_engine) — the `movie` / `movie_pass` modules that play and draw the decoded frames on the front end
- [mercs2_gfx](mercs2_gfx) — the Flash player the movies share the front end with
- [mercs2_probe](mercs2_probe) — the decode-and-compare subcommands
- [Kinds-UI-and-Movies](Kinds-UI-and-Movies) — movies as Shipment content
- [Architecture](Architecture)
