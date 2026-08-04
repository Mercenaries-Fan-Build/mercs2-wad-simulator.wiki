# mercs2_bridge

A rate-limited, timeout-bounded TCP client for the running game's Lua REPL — plus the matching server half that lets our reimpl answer the identical protocol.

**Kind:** library. **Maturity:** mature — a small, complete implementation with a real client, a real server, and a full round-trip test suite; consumed in production by the Workshop and Modkit. **Dependencies:** none. It is `std`-only on purpose (see [Key concepts](#key-concepts--gotchas)).

## What it is / why it exists

Wally's `lua-bridge` ASI (`loganw234/Merc2-Mods-Exp/mods/lua-bridge-DEV`, built on with permission) hosts a Lua REPL *inside* the running Mercenaries 2 process, listening on loopback **`127.0.0.1:27050`**. The ASI auto-detects the transport on that one port: a raw request/response TCP protocol, or a full WebSocket for browser clients.

`mercs2_bridge` speaks the **raw-TCP** side, because that is the clean request→response transport and a native tool can open a socket directly. The WebSocket exists for browsers; there is nothing for a native tool to bridge to it.

Two things make this worth a dedicated crate rather than an inline `TcpStream`:

- **The wire protocol** is trivial but exact, and the framing marker can split across TCP reads.
- **The discipline** — the retail game is a 15-year-old, frame-sensitive process. The ASI's own measurements are `Tcp.Send ≈ 15 ms`, `Loader.Printf ≈ 5 ms`. A bridge hammered per-frame degrades the very game it is inspecting. That discipline (rate-limit, poll-not-block, bounded timeouts, off the critical path) is a property of *this crate*, enforced so callers cannot forget it.

## Where it fits

Section: **Engine — core & hosts**.

- **Depends on:** nothing (std only).
- **Depended on by:** [mercs2_workshop](mercs2_workshop) and Modkit, which drive the live game from a worker thread; and [mercs2_game](mercs2_game), the reimpl engine, which uses the `Server` half so the Workshop console can point at either host.
- **Talks to:** Wally's external `lua-bridge` ASI (not a crate in this workspace) over loopback TCP.

The `Ess` live-test workflow and other "does it actually run in the game" checks flow through this transport.

## The wire protocol

Confirmed from the ASI's `lua_bridge_DEV.c`:

```text
  client → <lua chunk> <<<RUN>>>     request: a chunk, terminated by the RUN marker
  (chunk queues to the next engine frame and runs on the main thread)
  client ← <result> <<<END>>>        response: the result, terminated by the END marker
```

The default endpoint is exported as `mercs2_bridge::DEFAULT_ADDR` (`"127.0.0.1:27050"`).

## Usage

### Client — `Bridge`

One `Bridge` is one TCP connection. Hold it on a worker thread and feed it chunks; dropping it closes the socket. It is deliberately **not** `Clone`/`Sync` — a REPL is a serialized conversation and sharing one socket would interleave requests.

```rust
use mercs2_bridge::{Bridge, BridgeError};

// Sane defaults: 60 ms minimum between sends (comfortably above the ASI's
// ~15 ms Tcp.Send floor) and a 5 s answer deadline.
let mut game = Bridge::connect_default()?;

let out = game.eval("return 1 + 1")?;      // blocks until the game answers
println!("{out}");                          // "2"  (END marker already stripped)

match game.eval("SomethingSlow()") {
    Ok(result)               => { /* … */ }
    Err(BridgeError::Timeout) => { /* still loading or hung — chunk may yet run */ }
    Err(e)                    => return Err(e.into()),
}
```

Constructors:

- `Bridge::connect_default()` — default loopback port, default timing.
- `Bridge::connect_at(addr)` — a non-standard host/port, default timing.
- `Bridge::connect(addr, min_interval, timeout)` — full control. Uses a bounded **3 s connect timeout** so a wrong address or firewall fails fast rather than stalling the caller.

`eval(&mut self, chunk: &str) -> Result<String, BridgeError>` runs one chunk and returns its printed result. It waits out any remaining rate-limit interval since the last send *before* transmitting, so a caller physically cannot flood the game.

`BridgeError` variants: `Connect(io)` (game not running / ASI not loaded), `Io(io)`, `Timeout` (no answer within the deadline — **not fatal**, the chunk may still have run), `Closed` (ASI hung up). Their `Display` strings are user-facing and already explain the likely cause.

### Server — `Server`

The counterpart to `Bridge`, and the shared transport that lets [mercs2_game](mercs2_game) impersonate the ASI. It speaks the identical `<<<RUN>>>` / `<<<END>>>` framing, so a `Bridge` client cannot tell a `Server`-backed host from the real ASI.

```rust
use mercs2_bridge::Server;

let server = Server::bind_default()?;        // 127.0.0.1:27050; fails if the retail ASI holds it
server.serve(|chunk| {
    // Transport only — what the chunk MEANS is the host's business.
    // The reimpl queues it to the next engine frame and evaluates it on the
    // Lua VM's own (non-Send) thread, exactly as the ASI does.
    run_on_engine_frame(chunk)               // returns the framed-back result body
})?;
```

- `Server::bind_default()` / `Server::bind(addr)` — bind the port. Pass `127.0.0.1:0` for an ephemeral port and read it back with `local_addr()` (this is how the tests avoid colliding with a real game).
- `serve<F: FnMut(&str) -> String>(&self, handler)` — blocking; run it on a thread. Each `<<<RUN>>>`-framed request is handed to `handler` and its return is framed with `<<<END>>>`. One connection is serviced fully (all its sequential requests) before the next is accepted — matching the ASI's single-client REPL model. A read error or EOF ends that connection and moves on; only a fatal accept error returns.

## Key concepts / gotchas

- **Blocking client, worker thread.** `eval` blocks until the game answers or times out. Never call it on a UI/frame loop — it is shaped like the Workshop's other background loaders and belongs on a worker thread.
- **`Timeout` is not failure.** A frozen loading screen looks exactly like a timeout. The chunk may still execute on the game's next frame; the caller can retry or reconnect. Do not treat `Timeout` as "the command was rejected".
- **The rate limit is load-bearing, not cosmetic.** The default 60 ms `min_interval` sits above the ASI's ~15 ms `Tcp.Send` cost. Lowering it toward zero (as the tests do) is fine for a mock, but against the retail game it will degrade the frame rate you are trying to measure.
- **The `<<<END>>>` / `<<<RUN>>>` marker can split across reads.** The reader searches the *accumulated* buffer, not each individual read, so a terminator arriving as `…<<<EN` then `D>>>` is still found. This is exercised directly by a unit test; any reimplementation must do the same.
- **Encoding.** The game's results are CP1252, but a console only displays them, so responses are decoded lossily as UTF-8 (`from_utf8_lossy`). Do not rely on byte-exact round-tripping of high-range bytes.
- **Nagle is off** (`set_nodelay`). A REPL turn is one small request then a wait; batching would only add latency.
- **Port contention.** `Server::bind_default()` fails if the retail ASI already holds `27050`. That is the intended signal that a real game is live — bind an ephemeral port for tests.
- **`std`-only by design.** The transport is a loopback socket; a networking crate would add weight for nothing and would not carry the perf discipline that is the whole point of the crate.

## See also

- [mercs2_workshop](mercs2_workshop) — primary consumer; drives the live game from a background loader.
- [mercs2_game](mercs2_game) — the reimpl engine that answers this protocol via `Server`.
- [mercs2_script](mercs2_script) / [mercs2_luac](mercs2_luac) — the Lua the chunks are written in and the bytecode they compile to.
- [mercs2_core](mercs2_core), [mercs2_engine](mercs2_engine) — the rest of the engine core & hosts.
- [Architecture](Architecture) — how the live bridge sits relative to the offline tools.
