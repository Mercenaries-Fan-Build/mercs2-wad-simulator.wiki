# mercs2-wad-simulator

A Rust workspace for Mercenaries 2 WAD analysis, asset extraction and Xbox-to-PC
porting, mod authoring through the **Quartermaster**, and a native 64-bit
reimplementation of the engine that runs the retail game's own data.

The defining fact this whole toolset is built around:

> Mercenaries 2 does not report asset errors. It hangs on a loading screen.

A texture one page short of what it inflates to overruns the engine heap. An ASET
row naming a LOD block that is not in the WAD makes the streamer size a buffer
from a garbage index and request something on the order of 549 GB. Neither
produces a message, a log line, or a crash dump — just a frozen screen. Every
tool here exists to catch one of those silent traps *before* the game does, and
to make the reasons visible.

There are two ways in. Pick the one that matches what you're here to do.

---

## For mod authors

You want to add an outfit, a model, a texture, a sound bank, a UI movie, a Lua
module, a placement layer, an animation, a shader, a particle effect, a string
fix, a shop item, or native code — without touching a single shipped file.
Start here:

- **[Getting-Started](Getting-Started)** — your first 15 minutes: get `qm`, clone
  the template, lint, build, and find the overlay WAD it produces.
- **[Shipment-Authoring](Shipment-Authoring)** — the mod package format: one
  `manifest.*` plus a `src/` directory, and the rules the loader enforces.
- **[Contribution-Kinds](Contribution-Kinds)** — the index of every kind a
  Shipment can declare, grouped by layer and by goal, each linked to its
  family page with fields and an example.
- **[Quartermaster-Workflow](Quartermaster-Workflow)** — the `qm` CLI, the
  exit-code contract, and how a deploy composes several mods without them
  silently clobbering each other.

The authoring hub is the Quartermaster ([mercs2_quartermaster](mercs2_quartermaster)) —
a linter and builder for **Shipments**. It *owns* the mod format; the
[Workshop GUI](mercs2_workshop) and the Modkit are both clients of it. Native
mods share one in-process runtime, [mercs2_mod_runtime](mercs2_mod_runtime)
(`m2-sdk.dll`). Around it
sit the WAD-level tools you rarely call by hand but that do the real work:
[wad_simulator](wad_simulator) (engine-accurate consumption checks),
[wad_builder](wad_builder) (self-verifying WAD assembly),
[mercs2_smuggler](mercs2_smuggler) (asset injection / deploy),
[densify](densify) (population-density authoring), and
[mercs2_poc](mercs2_poc) (the character-import path).

## Engine & developer reference

The workspace also contains a from-scratch reimplementation of the engine — a
Rust + wgpu library that opens the retail `vz.wad`, streams the open world, hosts
the game's own Lua, and ticks an ECS simulation. Two crates sit at the center:

- **[mercs2_core](mercs2_core)** — the simulation spine: the entity `World`, the
  fixed-timestep clock, the ordered schedule, and the shared component vocabulary.
- **[mercs2_engine](mercs2_engine)** — the asset-agnostic engine that assembles
  core into a running loop (streaming world, render graph, Lua host), which
  **[mercs2_game](mercs2_game)** boots in-process as the actual exe.

Lua runs on one VM shared across the whole workspace
([mercs2_luac](mercs2_luac) is the compiler/VM; [mercs2_script](mercs2_script) is
the host binding layer). The gameplay subsystems — AI, animation, audio, combat,
physics, vehicles, population, and the rest — are separate mechanism crates the
engine owns and re-exports. The front end plays the shipped Flash and Bink movies
through [mercs2_gfx](mercs2_gfx) and [mercs2_bink](mercs2_bink).

- **[Architecture](Architecture)** — the crate map, the dependency shape, and
  the seams between subsystems.

For getting under a running or crashed game there are the diagnostics:
[loadprobe](loadprobe) (how far a load got, from `pmc_blackbox.log`),
[mercs2_probe](mercs2_probe) (a headless investigation toolkit),
[mercs2_reassemble](mercs2_reassemble) (corpus join / decompilation reports),
[mercs2_exemap](mercs2_exemap) (the map of every analysed executable image and the
`exemap` CLI over it), [mercs2_autoplay](mercs2_autoplay) (the shipped Lua run
headless on the engine's script host, every call recorded), and
[mercs2_profd](mercs2_profd) (the profiler capture service).

## Formats & porting

Every crate above stands on **[mercs2_formats](mercs2_formats)** — the shared
WAD / FFCS / ASET / UCFX parsing library and the single place name hashing lives.
Alongside it are the codec crates ([mercs2_mesh](mercs2_mesh),
[mercs2_luac](mercs2_luac), [ucfx_byteswap](ucfx_byteswap)) and the pipeline that
lifts assets off the Xbox 360 disc onto the PC:

- **[Xbox-to-PC-Porting](Xbox-to-PC-Porting)** — the big-endian → little-endian
  problem and the tools that solve it ([ucfx_byteswap](ucfx_byteswap),
  [dlc_port](dlc_port), and [ps3_dlc_crypt](ps3_dlc_crypt) for PS3 packages),
  the content extractors ([havok_extract](havok_extract),
  [destruction_extract](destruction_extract)), and the executable normalizer
  ([securom_unwrap](securom_unwrap)).

---

*Use the sidebar for the full per-crate index, grouped by role, and for the
contribution-kind family pages. This page is a map, not the catalog.*
