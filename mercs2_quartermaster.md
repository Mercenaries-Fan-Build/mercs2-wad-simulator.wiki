# mercs2_quartermaster

The **Shipment** format for Mercenaries 2 mods, plus the linter and builder that read it — and the `qm` CLI that runs them.

*Library **and** binary (`qm`), and mature: the full read → lint → lower pipeline is implemented and lowers every contribution kind end-to-end against retail WADs (with one honest exception, below). Key dependencies: [mercs2_formats](mercs2_formats) (WAD/ASET/codec layer), [mercs2_luac](mercs2_luac) (the single Lua 5.1 compiler the script linker uses), [wad_simulator](wad_simulator) (the texture-size predicate M0003), `clap`, and `serde` + `serde_norway`/`serde_json`/`toml` for the one-model-three-formats read path.*

## What it is / why it exists

A *Shipment* is a mod package: a `manifest.yaml` (or `.json`/`.toml`) describing what it contributes, a `src/` directory holding the files, and nothing else. The *Quartermaster* is what turns one into an overlay WAD the game will load. **Neither the [Workshop](mercs2_workshop) nor the Modkit owns the format — this crate does, and both are clients.**

The reason a linter sits in front of the builder is the defining fact about this engine:

> Mercenaries 2 does not report asset errors. It hangs on a loading screen.

A texture whose declared page count is one short of what it inflates to overruns the engine heap. An ASET row naming a LOD block that is not in the WAD makes the streamer size a buffer from a garbage index and request something on the order of 549 GB. Neither produces a message, a log line, or a crash dump — just a frozen screen and a modder with nothing to go on.

Every lint rule is one of those traps, reversed out of the engine and given a stable `Mxxxx` code, a one-line title, and a link to where the trap is written up. **That rule set is the real product; the builder is what makes it enforceable.** Rules that are known but not yet implemented stay *registered* and are printed by `qm rules` under their own heading — a linter that silently omits its most dangerous checks reads as a clean bill of health, which is worse than no linter.

## Where it fits

This is the authoring hub of the [wad_simulator](wad_simulator) toolset — the crate a mod author interacts with directly, whether through `qm` or through a GUI that drives it.

- **Depends on** [mercs2_formats](mercs2_formats) for every WAD/ASET/codec operation, [mercs2_luac](mercs2_luac) to compile the merged `scripts_vz`/`resident` Lua block, and [wad_simulator](wad_simulator) for the retail-verified texture-size predicate behind M0003. It takes the Lua corpus and the game stack as **paths**, never as crate dependencies, to stay headless.
- **Is depended on by** [mercs2_workshop](mercs2_workshop) (the GUI publishes through this format) and the Modkit. Because `mercs2_script` now runs `mercs2_luac`'s VM — one Lua in the workspace — the Workshop can link this crate directly, which was previously a hard prohibition (two vendored Luas exporting the same C symbols was a runtime `SIGSEGV`, not a link error).

For the format itself see [Shipment-Authoring](Shipment-Authoring) and [Contribution-Kinds](Contribution-Kinds); for the deploy story see [Quartermaster-Workflow](Quartermaster-Workflow).

## Usage — the `qm` CLI

Prebuilt `qm` binaries are attached to each release, so nothing here needs a Rust toolchain; the Modkit manages the local copy.

```
qm lint  [DIR] [--with-game] [--game DIR] [--names FILE]   check a Shipment — no game install needed
qm build [DIR] --out DIR --game DIR                        lower it into an overlay WAD
qm link  DIR... --out DIR --game DIR                       link several installed Shipments' Lua into one WAD
qm extract-states TARGET  --game DIR                        dump a destructible's state machine to edit
qm extract-world  LAYER   --game DIR                        dump a placement layer's entities to edit
qm rules                                                    what is checked, what is not, and where each is documented
```

Lint every push in CI (hermetic — no game, no network):

```sh
qm lint ./my-shipment
```

Build against your local install, letting host discovery find the game and the workspace name table:

```sh
qm build ./my-shipment --out ./my-shipment/build --game "C:/GOG Games/The Saboteur"
```

Script-touching Shipments need the decompiled Lua corpus. Point at it directly, or at the reference bundle whose `lua/` subtree is the corpus (as `mercs2_workshop --pack-data` ships it):

```sh
qm build ./my-shipment --corpus ./corpus/lua
# or
MERCS2_WORKSHOP_DATA=./reference-bundle qm build ./my-shipment
```

At deploy, link the **whole installed set** so two script-touching Shipments coexist instead of annihilating each other (see *Composition* below):

```sh
qm link ./mods/* --out ./link --corpus ./corpus/lua
```

### Exit codes — gate on the code, never on a printed count

```
0  clean (warnings may have been printed)
1  findings at Error or above, including every HANG-class rule
2  the command could not run at all (no manifest, no game stack, bad usage)
```

`1` and `2` are distinct **on purpose**. CI must tell "this Shipment is wrong" from "this runner has no game install"; collapsed into one nonzero code, a misconfigured runner reads as a failing mod. A caller that discards stdout must still be unable to ship a broken Shipment — so the build is gated on the exit code.

### Using it as a library

The public API mirrors the pipeline. The read path leads on an internally-tagged `Contribution` enum so the same document deserializes identically from YAML, JSON, and TOML:

```rust
use mercs2_quartermaster::{open_shipment, lint, build, GameStack};

let shipment = open_shipment("./my-shipment")?;               // discover + parse + validate
let findings = lint::lint(&shipment.manifest, Some(&shipment.root), None);
if lint::blocks_build(&findings) {
    // Hang/Error present — do not build
}
let mut stack = GameStack::open(&[game_dir])?;                // the WAD stack, path-in
let report = build::build(&shipment, Some(&mut stack), None, out, corpus)?;
```

Other entry points worth knowing: `mercs2_quartermaster::from_str(text, Format)` for a raw parse+validate, `contribution_yaml(&c)` to render a single recipe as the exact block a manifest would embed (this is the Workshop's "show me what this does"), and the `blast` module (`claims`, `conflicts`, `unsatisfied_reads`) for the claim/read-set computation the conflict system runs.

## Contribution kinds, in brief

One ordered, internally-tagged list; cross-kind apply order within a Shipment is preserved. Each is classified into a **layer** — Data, Script, Code, Runtime — because that decides how it composes:

| kind | layer | note |
|---|---|---|
| `add_outfit` | Data + Script | Two coins in one: **with** a `model` file it injects a novel mesh onto a donor rig and adds the `_tOutfits` row; **without**, it just re-skins a model the game already ships. |
| `add_model` | Data | New-hash mesh injected into a chosen donor draw group. |
| `add_texture` | Data | Standalone named texture (distinct from `replace_texture`, which is same-hash overwrite). |
| `add_sound` | Data | Opaque `soundbank`/`sounddb`/`wavebank` copied **verbatim** — nothing here encodes audio. |
| `add_movie` | Data | A Scaleform GFx movie added as `cfx_pack`. The **only** Data kind that needs no game stack. |
| `add_ui` | Data + Script | `add_movie` + the generated Lua that binds the movie to a `FlashWidget`. |
| `replace_texture` | Data | Same-hash, last-mounted-wins. Non-destructive to the base WAD. |
| `patch_lua` | Script | A *declared mutation*, reconciled at `qm link`, not a finished block. |
| `edit_state_machine` | Data | Returns `Unsupported` **with a reason** — see Status. |
| `edit_world` | Data | Move/rotate/re-model entities in a placement layer in place. |
| `activate_layer` | Script | Turn a hidden `vz_state` overlay on permanently via `MrxLayerManager`. |
| `edit_stringdb` | Data | Same-hash edit of a shipped string table (arbitrary-length edits supported). |
| `native_hook` | Code | Places one `.asi`; chooses its own directory. |
| `place_file` | Code | Places the companions an `.asi` reads (`.ini`, framework `.lua`) into a **named** destination, never a path. |
| `raw` | any | The open lower bound: opaque payload + a declared blast radius. |

## Key concepts / gotchas

**A name is preferred; a bare hash is legal.** Anywhere an existing asset is referenced, `0xHHHHHHHH` resolves to that hash and anything else is hashed as a name — every such site routes through `asset_hash`. Hashing the *string* `"0x56130E64"` yields `0xC6B71C1F`, so a builder that parsed a hash while the conflict system re-hashed it would claim one asset and write another. The linter offers the name when it can reverse one (M0130), because a hash is one-way and a manifest full of them cannot be reviewed — but that is a suggestion, not a gate.

**Three stages, because they need different inputs.** `lint` is hermetic (manifest + `src/`, runs anywhere including CI); `game_checks` also needs the retail WADs (the author's machine); `artifact_checks` runs against the WAD *just assembled*, before it is written to disk. That last stage is the only one that can catch a defect the **lowering** introduced rather than one the author wrote — and it runs before the write, so a WAD that would hang the game never reaches disk where its presence would read as success.

**Composition: two mods shipping the same block silently annihilate each other**, and the engine's arbitration rules disagree with one another:

- the WAD stack is **last-mounted-wins**
- the runtime chunk registry is **first-writer-wins**
- string databases are **last-registered-wins**, with a cap of eight
- ASI plugins arbitrate not at all

So a Shipment declares its blast radius — a write-set *and* a read-set — and the Quartermaster resolves conflicts before anything is built. The default is **fail-closed**: a contribution whose effect cannot be reasoned about is treated as exclusive rather than assumed safe.

**Lua is the case that forced the design.** Scripts load from a *block*, not per-hash, so editing one script means re-emitting every script in that block — and two script-touching Shipments cannot both win as standalone overlays. `qm link` composes the installed set's declared source-appends onto the base script, compiles once, and emits a single WAD mounted last. `patch_lua` reaches **two** blocks: `scripts_vz` (114 content scripts) and `resident` (~240 always-loaded framework modules). The resident block is **mixed** — those ~240 Lua chunks sit among ~7,000 entries of other types — so the lookup is **type-aware** (a 32-bit name-hash collision would otherwise splice compiled Lua into a texture), and the republished block carries an ASET row for **every** entry, copied from the base WAD (an asset in a block with no row naming it is the M0004 hang, and `type_id` selects the loader, so the row must come from the WAD — the workspace type-hash table is wrong for 12 of 36 ids).

**Paths are never discovered by this crate.** The WAD stack arrives as an argument; resolution is the host's job (a Settings page, `qm --game`, or nothing in CI). Notably, the name table and Lua corpus are looked up next to the *executable* and the working directory — **never** `CARGO_MANIFEST_DIR`, which bakes the build machine's path into the released binary. That class of "worked on one dev machine" bug shipped here before; a released `qm` with a `CARGO_MANIFEST_DIR` corpus guess resolved to the author's checkout and left every other install unable to link.

**`place_file` and `native_hook` cannot name a path into the game.** `native_hook` has no destination field at all; `place_file`'s `dest` is a closed set of names (`game_root`, `scripts`, `plugins`, `update`, `on_boot`, `on_load`, `on_key`). So `Mercenaries2.exe` and `data/vz.wad` are unreachable *by construction* — `..`, `/etc/passwd`, `C:\Windows`, `\\host\share` and symlinks don't get rejected, they don't **parse**. The filename comes from the source file, with `.wad`/`.exe`/`.dll` and the loader's reserved name refused outright. (The three `scripts/On*` rungs rest on weaker evidence and are recorded as weaker.)

**The `jen`/`jennifer` wardrobe split.** The tool prefers and shows `jen`, but the runtime `_tOutfits` table is keyed `jennifer`. Every site that turns a `wearer` into a table key must route through `wearer_table_key`, or an outfit silently appends to a table the game never reads (the M0140 failure).

**Dense foreign-rig characters need `single_group`.** A draw group caps at ~48 distinct bones / 8 palette ranges. A dense import (donor-transfer resampling the retail rig can pull in 50+ bones) is otherwise forced onto the multi-group balanced split, which a foreign-rig character has been observed to render unstably (culls/teleports on camera rotation). `single_group` takes the proven single-host path at the cost of per-material textures and donor-resampled limb polish.

## Status

Mature. The full pipeline — manifest model, cross-format read path, lint/game/artifact rule stages, blast-radius conflict computation, and the build path with its Lua linker — is implemented and covered by tests (conformance, composition, link, lint, discovery, doc-links, CLI).

Every contribution kind lowers end-to-end against retail WADs **except `edit_state_machine`**, which returns `Unsupported` *with the reason* rather than being quietly skipped — a dropped contribution produces a WAD that looks fine and does nothing. (`raw` and `native_hook` used to share that sentence; both lower now.) `add_movie`, `add_ui`, `place_file`, and `native_hook` need no game stack, so they lower in template CI.

Known-but-unimplemented lint rules (the non-resident-costume wedge, the non-square `page_count` livelock) are registered in `PENDING` and printed by `qm rules`, so the gap is visible instead of being mistaken for a clean bill of health. `target: both` parses but is rejected by name in v1 (split-vs-shared semantics are deferred until a reimpl consumer is real).

**Seams against other crates:** the game stack and Lua corpus cross the boundary as paths, not dependencies; codec work lives in [mercs2_formats](mercs2_formats); the Lua compiler is [mercs2_luac](mercs2_luac); the texture-size predicate is [wad_simulator](wad_simulator). The [Workshop](mercs2_workshop) and Modkit are clients above this crate, never owners of the format.

## See also

- [Shipment-Authoring](Shipment-Authoring) — the manifest format and `src/` layout
- [Contribution-Kinds](Contribution-Kinds) — every kind in full
- [Quartermaster-Workflow](Quartermaster-Workflow) — build, link, and deploy end to end
- [wad_simulator](wad_simulator) · [wad_builder](wad_builder) — the WAD assembly layer beneath the builder
- [mercs2_formats](mercs2_formats) · [mercs2_luac](mercs2_luac) — the format and Lua-compiler dependencies
- [mercs2_workshop](mercs2_workshop) — the GUI client that publishes through this format
- [mercs2_smuggler](mercs2_smuggler) · [densify](densify) · [mercs2_poc](mercs2_poc) — sibling author-facing tools
- [Getting-Started](Getting-Started) · [Contribution-Kinds](Contribution-Kinds)
