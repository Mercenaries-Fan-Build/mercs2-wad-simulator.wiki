# mercs2_profd

The profiler's capture service: it listens for the profiler ASI's requests and, for each session the game starts and stops, runs one `tracy-capture` against the game's Tracy client and writes `<session>.tracy` to the captures directory; a session's sample stream is written beside it as `<session>.samples`.

**Kind:** library + binary (`mercs2_profd`). **Depends on:** [mercs2_formats](mercs2_formats) (`profd`, the request/reply protocol shared with the ASI; `prof_samples`, the samples file format), `clap`, `libc`. Not published.

## Scope

The profiler ASI (the `shipments/mercs2-profiler` Shipment) runs inside the game and has a Tracy client; this service sits outside the game, owns the captures directory, and drives Tracy's own command-line capture tool. It records nothing itself and analyses nothing: [mercs2_probe](mercs2_probe)'s `prof-samples` reads the `.samples` files it writes.

## Protocol

One request line per TCP connection, one reply line back (`mercs2_formats::profd`):

| request | reply / effect |
|---|---|
| `START <session>` | `OK` once `tracy-capture` is connected to the game; the capture writes `<session>.tracy` |
| `SAMPLES <session>` | then the bytes of `<session>.samples` until the client shuts down its sending side; `OK` once the file is written and decodes as a whole samples file |
| `STOP` | ends the capture (SIGINT to `tracy-capture`, which saves) and replies with what was saved |
| `STATUS` | `recording <path>` or `idle` |

Every reply is `OK <message>` or `ERR <reason>`. Lines end in `\n` and are at most 1024 bytes. A session name is 1 to 96 characters of ASCII letters, digits, `.`, `_` and `-`, and may not start with `.` or `-` (`check_session`); `session_at` gives the `YYYYMMDD-HHMMSS` form of a local start time.

## Running it

```sh
MERCS2_CAPTURES_DIR=/path/to/captures docker compose -f tools/tracy/compose.yaml up --build
```

`tools/tracy/` (in the code repo) builds the image with `tracy-capture` and `tracy-csvexport` from a pinned Tracy tag and commit (the capture protocol must match the client's Tracy version exactly); the Dockerfile sets `PROFD_TRACY_CAPTURE` and `PROFD_CAPTURES=/captures`, and the compose file the listen address (`0.0.0.0:8099`), the game host (`host.docker.internal`) and the Tracy port (`8086`). Run outside Docker, every setting is a flag or its environment variable:

| flag | variable | meaning |
|---|---|---|
| `--listen` | `PROFD_LISTEN` | address it listens on |
| `--game-host` | `PROFD_GAME_HOST` | host the game's Tracy client is reached at |
| `--game-port` | `PROFD_GAME_PORT` | port of the game's Tracy client |
| `--captures` | `PROFD_CAPTURES` | directory the `.tracy` and `.samples` files are written to |
| `--tracy-capture` | `PROFD_TRACY_CAPTURE` | the `tracy-capture` executable |
| `--connect-timeout` | `PROFD_CONNECT_TIMEOUT` | seconds a `START` waits for the game (default 15) |
| `--save-timeout` | `PROFD_SAVE_TIMEOUT` | seconds a `STOP` waits for the save (default 120) |

All but the two timeouts are required. A captures directory or `tracy-capture` that does not exist, or a listen address that cannot be bound, exits 2.

## Modules

- **crate root** — `Supervisor<L: Launcher>`: the captures directory, the one running `Capture`, and the one open samples stream; `handle(&Request) -> Reply`, `begin_samples` / `end_samples`. `Launcher` and `Capture` are traits, so the session rules are tested with a fake launcher.
- **`tracy`** — `TracyLauncher`, the real launcher: one `tracy-capture -a <host> -p <port> -o <path>` process per capture, connected once it prints `Timer resolution:`; `TracyCapture::stop` sends SIGINT and waits for the save, reporting the `Frames:` line.
- **`main`** — the TCP listener; a `SAMPLES` stream is received on its own thread (60 s idle timeout), and a request line must arrive within 5 s.

## Traps

- **A session never overwrites a capture.** `START` refuses when `<session>.tracy` exists, and `SAMPLES` when `<session>.samples` exists.
- **One capture at a time.** A second `START` while one runs is an error.
- **`SAMPLES` belongs to the running capture and ends before `STOP`.** A stream for another session, a second open stream, or a `STOP` while the stream is open is an error.
- **A capture can end by itself** (the game disconnected); the next request reports it and clears it.
- **It shells out to `stdbuf -oL`** so `tracy-capture`'s C-stdio output arrives line by line through the pipe; the host needs `stdbuf` (coreutils). Output is split on `\r` as well as `\n`, because the progress line is rewritten in place.
- **The `SAMPLES` file is checked after it is written.** A stream that does not decode as a whole samples file is an `ERR`, and the partial file stays on disk.

## Seams

- **Consumes** the protocol and samples format of [mercs2_formats](mercs2_formats) (`profd`, `prof_samples`), shared with the profiler ASI.
- **Feeds** [mercs2_probe](mercs2_probe)'s `prof-samples`, which symbolises the `.samples` files through [mercs2_exemap](mercs2_exemap).

## See also

- [mercs2_probe](mercs2_probe) — `prof-samples` and `frame-capture` read profiler output.
- [mercs2_exemap](mercs2_exemap) — the build catalogue and Ghidra exports `prof-samples` names functions with.
- [mercs2_mod_runtime](mercs2_mod_runtime) — the in-game runtime mods share.
