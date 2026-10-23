# mercs2_bridge

A rate-limited, timeout-bounded TCP client for the running game's Lua REPL — plus the matching server half that lets the reimpl answer the identical protocol, and `mercs2_repl`, a headless command-line client.

**Kind:** library + binary (`mercs2_repl`). **Dependencies:** none. It is `std`-only on purpose (see [Key concepts](#key-concepts--gotchas)).

## What it is / why it exists

Wally's `lua-bridge` ASI (`loganw234/Merc2-Mods-Exp/mods/lua-bridge-DEV`, built on with permission) hosts a Lua REPL *inside* the running Mercenaries 2 process, listening on loopback **`127.0.0.1:27050`**. The ASI auto-detects the transport on that one port: a raw request/response TCP protocol, or a full WebSocket for browser clients.

`mercs2_bridge` speaks the **raw-TCP** side, because that is the clean request→response transport and a native tool can open a socket directly. The WebSocket exists for browsers; there is nothing for a native tool to bridge to it.

Two things make this worth a dedicated crate rather than an inline `TcpStream`:

- **The wire protocol** is a small line protocol, and its framing can split across TCP reads.
- **The discipline** — the retail game is a 15-year-old, frame-sensitive process. The ASI's own measurements are `Tcp.Send ≈ 15 ms`, `Loader.Printf ≈ 5 ms`. A bridge hammered per-frame degrades the very game it is inspecting. That discipline (rate-limit, bounded timeouts, off the critical path) is a property of *this crate*, enforced so callers cannot forget it.

## Where it fits

Section: **Engine — core & hosts**.

- **Depends on:** nothing (std only).
- **Depended on by:** [mercs2_workshop](mercs2_workshop) and [mercs2_probe](mercs2_probe) (clients), and [mercs2_game](mercs2_game), which uses the `Server` half (its `bridge_host` module) so the same console can drive either host. The crate's own description also names Modkit as a consumer.
- **Talks to:** Wally's external `lua-bridge` ASI (not a crate in this workspace) over loopback TCP.

The `Ess` live-test workflow and other "does it actually run in the game" checks flow through this transport.

## The wire protocol

```text
  client → <line>\n ... <<<RUN>>>\n      request: the lines before the RUN line form the chunk
  client ← [queued]\n                     the chunk is queued to the next engine frame
  client ← <result>\n<<<END>>>\n          it ran on the main thread; this is its result
```

Lines end at `\n`; one trailing `\r` is stripped; each marker must be a whole line (the marker text inside a line is ordinary text). A rejected request (an oversized chunk or line) is answered `<message>\n<<<END>>>\n` with no `[queued]` line.

The crate exports the pieces as constants: `DEFAULT_ADDR` (`"127.0.0.1:27050"`), `RUN` (`<<<RUN>>>`), `END` (`<<<END>>>`) and `QUEUED` (`[queued]`).

## Usage

### Client — `Bridge`

One `Bridge` is one TCP connection. Hold it on a worker thread and feed it chunks; dropping it closes the socket. It is deliberately **not** `Clone`/`Sync` — a REPL is a serialized conversation and sharing one socket would interleave requests.

```rust
use mercs2_bridge::{Bridge, BridgeError};

// Defaults: 60 ms minimum between sends (above the ASI's ~15 ms Tcp.Send floor)
// and a 5 s answer deadline.
let mut game = Bridge::connect_default()?;

let out = game.eval("return 1 + 1")?;      // blocks until the game answers
println!("{out}");                          // the result, without the [queued] ack or the END line

match game.eval("SomethingSlow()") {
    Ok(result)                => { /* … */ }
    Err(BridgeError::Timeout) => { /* still loading or hung — chunk may yet run */ }
    Err(e)                    => return Err(e.into()),
}
```

Constructors:

- `Bridge::connect_default()` — default loopback port, default timing.
- `Bridge::connect_at(addr)` — a non-standard host/port, default timing.
- `Bridge::connect(addr, min_interval, timeout)` — full control. Uses a bounded **3 s connect timeout** per resolved address so a wrong address or firewall fails fast rather than stalling the caller.

`eval(&mut self, chunk: &str) -> Result<String, BridgeError>` frames the chunk (its text, a newline if it lacks a trailing one, then the `<<<RUN>>>` line), sends it, and reads to the `<<<END>>>` line, returning the result with the `[queued]` line and the newline before END removed. It waits out any remaining rate-limit interval since the last send *before* transmitting, so a caller cannot flood the game.

`reachable(addr, timeout) -> bool` opens a socket and closes it without sending — a host acts only on a `<<<RUN>>>` request, so nothing runs. Cheap enough to poll every few seconds from a worker thread.

`BridgeError` variants: `Connect(io)` (game not running / ASI not loaded), `Io(io)`, `Timeout` (no answer within the deadline — **not fatal**, the chunk may still have run), `Closed` (the host hung up), `BadChunk(why)` (the chunk is empty, or one of its lines is the `<<<RUN>>>` marker — refused before anything is sent). Their `Display` strings are user-facing and explain the likely cause.

### Server — `Server`

The counterpart to `Bridge`, and the shared transport that lets [mercs2_game](mercs2_game) answer the ASI's protocol. A `Bridge` client cannot tell a `Server`-backed host from the real ASI.

```rust
use mercs2_bridge::Server;

let server = Server::bind_default()?;        // 127.0.0.1:27050; fails if the retail ASI holds it
server.serve(|chunk| {
    // Transport only — what the chunk MEANS is the host's business.
    run_on_engine_frame(chunk)               // returns the result body
})?;
```

- `Server::bind_default()` / `Server::bind(addr)` — bind the port. Pass `127.0.0.1:0` for an ephemeral port and read it back with `local_addr()` (this is how the tests avoid colliding with a real game).
- `serve<F: FnMut(&str) -> String>(&self, handler)` — blocking; run it on a thread. For each `<<<RUN>>>` line with a non-empty chunk before it, the server writes the `[queued]` line, calls `handler`, and writes its return (with a trailing newline added if missing) followed by the `<<<END>>>` line. One connection is serviced fully (all its sequential requests) before the next is accepted — matching the ASI's single-client REPL model. A read error or EOF ends that connection and moves on; only a fatal accept error returns.

### The `mercs2_repl` binary

A headless, scriptable client: the same invocation drives the retail game (through the ASI) and the reimpl (through `mercs2_game`'s bridge host), so one Lua chunk can be run against both and the answers compared.

```text
mercs2_repl --code 'return 1+1'                      # eval against the default port (27050)
echo 'return Ess.VERSION' | mercs2_repl              # chunk from stdin
mercs2_repl --addr 127.0.0.1:27060 --code '...'      # a non-default endpoint
mercs2_repl --probe                                  # exit 0 if a bridge is listening, 1 if not
mercs2_repl --ab 'return Player.GetCash()' \
            --retail 127.0.0.1:27050 --reimpl 127.0.0.1:27060   # run on both, print MATCH / MISMATCH
```

`--retail` defaults to `127.0.0.1:27050` and `--reimpl` to `127.0.0.1:27060`. Exit code is `0` on success (or `--probe` up / `--ab` match) and `1` on an error, a down bridge, an empty chunk, or a mismatch.

## Key concepts / gotchas

- **Blocking client, worker thread.** `eval` blocks until the game answers or times out. Never call it on a UI/frame loop.
- **`Timeout` is not failure.** A frozen loading screen looks exactly like a timeout. The chunk may still execute on the game's next frame; the caller can retry or reconnect. Do not treat `Timeout` as "the command was rejected".
- **The rate limit is load-bearing, not cosmetic.** The default 60 ms `min_interval` sits above the ASI's ~15 ms `Tcp.Send` cost. Lowering it toward zero is fine for a mock, but against the retail game it will degrade the frame rate you are trying to measure.
- **Framing can split across reads.** The client parses the *accumulated* buffer for a whole `<<<END>>>` line, so a terminator arriving as `…<<<EN` then `D>>>\n` is still found, and an END line without its newline is not yet complete. A line that merely contains `<<<END>>>` is part of the result. Unit tests cover each case; bytes read past one response are kept for the next.
- **Encoding.** The game's results are CP1252, but a console only displays them, so responses are decoded lossily as UTF-8 (`from_utf8_lossy`). Do not rely on byte-exact round-tripping of high-range bytes.
- **Nagle is off** (`set_nodelay`). A REPL turn is one small request then a wait; batching would only add latency.
- **Port contention.** `Server::bind_default()` fails if the retail ASI already holds `27050`. That is the signal that a real game is live — bind an ephemeral port for tests. `mercs2_game`'s bridge host then runs without a console attach rather than failing to boot.
- **`std`-only by design.** The transport is a loopback socket; a networking crate would add weight for nothing and would not carry the perf discipline that is the whole point of the crate.

## See also

- [mercs2_workshop](mercs2_workshop) — drives the live game from a background loader.
- [mercs2_game](mercs2_game) — the reimpl engine that answers this protocol via `Server`.
- [mercs2_destruction](mercs2_destruction) — its `live` module generates Lua to send over this transport.
- [mercs2_script](mercs2_script) / [mercs2_luac](mercs2_luac) — the Lua the chunks are written in and the bytecode they compile to.
- [Architecture](Architecture) — how the live bridge sits relative to the offline tools.
