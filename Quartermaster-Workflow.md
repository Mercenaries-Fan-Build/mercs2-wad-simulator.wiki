# Quartermaster Workflow

`qm` is the Quartermaster CLI. It reads a Shipment (a `manifest.*` plus `src/`) and checks it, builds
it into an overlay WAD, or — across a whole installed set — plans and links it. This page is the
workflow: the subcommands, the exit-code contract, and how a deploy composes several Shipments without
them clobbering each other. For the format see [Shipment-Authoring](Shipment-Authoring) and
[Contribution-Kinds](Contribution-Kinds); for the crate see [mercs2_quartermaster](mercs2_quartermaster).

Prebuilt `qm` binaries are attached to each release, so none of this needs a Rust toolchain. Modkit
manages its own copy.

## The subcommands

```
authoring
  qm lint [DIR]                   check a Shipment — no game install needed
  qm build [DIR]                  lower it into an overlay WAD (default out: DIR/_build)
  qm rules                        what is checked, what is not, and where each is documented
  qm kinds [--json]               every contribution kind this qm reads

deploy (the whole installed set)
  qm preflight DIR... --out DIR   requirements, versions, conflicts, superseded files, load order
  qm link DIR... --out DIR        one link WAD for the set, mounted last

baselines for the kinds that edit something the game ships
  qm extract-states TARGET        a destructible's state machine, for edit_state_machine
  qm extract-world LAYER          a placement layer's entities, for edit_world
  qm extract-tiny MODEL --out DIR a TINY stand-in, as an add_tiny_geometry contribution + .glb

small tools for scripts and CI
  qm compile-lua FILE...          compile Lua with the game's compiler and check the LuaQ header
  qm check-range --report FILE -- RANGE...   check semver ranges with the manifest's grammar
  qm manifest-info FILE           print a manifest's name and version as JSON
```

`--game` names `vz.wad`, the install root, or its `data` folder, the same way for every subcommand;
without it the host's install is discovered.

### `qm lint`

Checks a Shipment. **Hermetic** — manifest text plus the Shipment directory, no game install, no
network — so a public CI runner can gate every push.

```bash
qm lint                         # the current directory
qm lint path/to/mod --report lint-report.json
qm lint path/to/mod --with-game --game "C:/Games/Mercenaries 2"
```

The rules are numbered (`Mxxxx`), each with a one-line title and a link to where the trap is
documented — Mercenaries 2 reports no asset errors, it just hangs, and every rule is one of those
silent traps. Run `qm rules` to see them all.

- **M0130** (a bare hash where a name is known) needs a name table. `qm` looks for one next to the
  executable, then under the working directory; `--names FILE` names one. When none is found it
  *says so* rather than quietly running a rule short.
- **`--with-game`** also runs the rules that need the retail WADs (the same ones `qm build` always
  runs), including the effect, sprite and shader game checks. A Shipment with a shader kind also needs
  `--original-data DIR`, the directory holding the game's original `shader3.bin` / `shader3Low.bin`.
- **`--report FILE`** also writes the findings as `lint-report.json`
  (`{format, producer: "lint", quartermaster, ok, manifest, findings}`). Any older file there is
  removed first, and when lint cannot run (exit 2) no report is written.

### `qm build`

Lints as a gate, lowers each contribution, assembles the outputs, then **checks the bytes it assembled
against the artifact rules** before they reach disk.

```bash
qm build                                        # needs a discoverable install
qm build path/to/mod --game "C:/Games/Mercenaries 2" --out build/
qm build path/to/mod --corpus ./corpus/lua      # a Shipment that touches a script
qm build path/to/mod --original-data ./original # a Shipment with a shader kind
```

`qm build` always opens the game stack (`vz.wad`, plus the language WADs a sound override or an
`add_language` reads). Script-touching contributions also need the decompiled Lua corpus: `--corpus
DIR`, or `--workshop-data DIR` / `$MERCS2_WORKSHOP_DATA` naming a reference bundle whose `lua/`
subtree is the corpus (as [mercs2_workshop](mercs2_workshop) `--pack-data` ships it). There is **no
silent fallback** to a build-machine path; a corpus path that was named and is unusable is an error at
once.

The output directory (default `<shipment>/_build`) holds the overlay `<name>.wad` with its `.sha256`,
any patch WADs, Code-layer files at the relative paths they take in the game folder, `build.log`, and
`placement.json` — every output with its sha256 and destination. A Shipment that declares
`supersedes` is refused while a superseded file is still in the game folder. The full list of
outputs is in [Shipment-Authoring](Shipment-Authoring#what-lands-in-_build).

### `qm preflight`

Checks a set of Shipments before anything is built, and writes `<out>/load-plan.json`. It opens no
WAD; it needs the game folder only when a Shipment declares `supersedes`.

```bash
qm preflight mods/ess mods/lua-bridge mods/my-mod --out plan/
qm preflight --request load-request.json --out plan/
```

The set comes from either positional directories (each gets the id `arg:<n>`, counting from 1) or a
`load-request.json`, never both:

```json
{
  "format": 1,
  "items": [
    { "id": "shipment:ess", "path": "shipments/ess-0.7.0" },
    { "id": "shipment:lua-bridge", "path": "shipments/lua-bridge" }
  ]
}
```

Ids are opaque to `qm`: 1–256 bytes, no control characters, no `/` or `\`, unique. A relative `path`
resolves against the request file's directory. The plan refers to items by id only — no path appears
in it — and every key is always present (`null` when it does not apply).

`load-plan.json` (format 2) carries `ok`, the load `order`, the `items`, the ordering `edges`, every
`requirements` row and `capabilities` row, `conflicts`, `supersedes`, `link_block_paths` (every block
`qm link` will re-emit), `link_file_paths` (the shader stores, when any Shipment has a shader kind), and
the `findings`:

| code | finding |
|---|---|
| M0162 | a placed file's name is one no Shipment may write into the game folder |
| M0174 | the requirements form a cycle, so no load order exists |
| M0178 | a plugin or runtime DLL is not a loadable i386 PE DLL |
| M0203 | two items carry one Shipment name |
| M0204 | a requirement has no provider, or the provider is outside the range |
| M0206 | a declared `load.conflicts` entry is installed |
| M0207 | two Shipments claim one target in a class that cannot be shared |
| M0208 | a superseded legacy file is still in the game folder |
| M0210 | the running `qm` is outside a Shipment's `shipment.quartermaster` range |

**The load order** is a topological sort over `requires` (and capability) edges: a Shipment always
loads after the Shipments it requires, and whenever several are ready the one earliest in the request
goes first. The request order is the tie-break, so the installer's list decides everything the
requirements leave open; `held_back_by` on an item names the edge that delayed it.

### `qm link`

```bash
qm link mods/a mods/b mods/c --out link/ --corpus ./corpus/lua
qm link --request load-request.json --out link/ --corpus ./corpus/lua
```

Composes the installed set into **one WAD mounted last**. It computes the same load plan
`qm preflight` does (through the same function) and writes it to `<out>/load-plan.json` first; **a
plan that is not ok links nothing** and exits 1. A corpus is always required — linking is the script
step.

What it merges, in the plan's load order:

- **Scripts.** For every script any Shipment touches, the base source from the corpus followed by
  every Shipment's appends, each prefixed with a `-- [Quartermaster] appended by Shipment: <name>`
  comment, compiled once and spliced into its block (`scripts_vz` or the `resident` block). A
  `replace_lua` swaps a script's bytecode; an `add_script` mints a new module with its own ASET row.
  The republished block carries an ASET row for every entry it holds, copied from the base WAD. A
  literal `import("x")` that nothing in the set or the game provides is warning **M0209**; dynamic
  imports are not checked.
- **The mod loader.** `add_ui`, `activate_layer`, novel-behaviour `add_shop_item`, and the sound
  banks loaded in gameplay are baked into one Quartermaster-owned script, `qm_modloader`, reached by
  a one-line trampoline appended to `wifpmcinterior`. The trampoline wraps `_OnEnter` (the
  PMC-interior entry): it calls retail's `_OnEnter`, imports `qm_modloader`, loads its sound banks,
  and runs the other registrations once, each under `pcall`. A second trampoline on
  `mrxsoundbootstrap`'s `ExitGame` unloads the banks. The front end gets its own
  `qm_shell_modloader` in `shell.wad`, reached from `mrxsound`'s `EnterShellState` /
  `ExitShellState`. Nothing in the game's scripts grows with mod count — new mods only enlarge the
  loader.
- **The wardrobe count.** Appended outfits are reachable only if `GetAvailableCostumes()` grows with
  them, so whenever `wifpmcinterior` is linked, one derived `GetAvailableCostumes` that counts the
  final `_tOutfits` lists is appended once, after every Shipment's appends.
- **String tables.** Every `edit_stringdb` / `add_stringdb_keys` / `replace_stringdb_text` on one
  table, from every Shipment, applied to one link-owned table: key writes by key hash, text
  replacements against the table as merged so far, the later write winning.
- **Sound banks** a `replace_sound_cue` targets, one merged bank per carrier.
- **Effects, templates and sprites** into one effects block and one resident block (the
  `worldentity`, the `fxdict` and the `vfx` atlas). Two `replace_fx` that resolve to one effect —
  by name or through a template — refuse the link as M0207.
- **Shader stores**: every Shipment's shader edits applied to the originals from `--original-data`.

Outputs in `--out`:

| file | what it is |
|---|---|
| `zz-quartermaster-link.wad` | the link overlay, mounted after every Shipment overlay |
| `zz-quartermaster-link.shell-patch.wad` | the front end's merged banks and its `qm_shell_modloader` |
| `language_patch/<language>.wad` | merged `vo_*` banks for a language |
| `data/shader3.bin`, `data/shader3Low.bin` | the set's shader stores |
| `load-plan.json` | the plan the link followed |
| `placement.json` | every output, its sha256 and destination |

The link WAD gets the same artifact self-check as any build output. A set where no Shipment touches a
script, a string table, a sound bank, an effect, a sprite or the `vfx` atlas needs no link WAD, and
none is emitted; `placement.json` is still written, with whatever the link did place.

### The extractors

`edit_state_machine`, `edit_world` and `add_tiny_geometry` edit things the game already ships, and
hand-writing their files would be punishing, so `qm` dumps a baseline to start from:

```bash
qm extract-states al_veh_boat_destroyer > src/destroyer.states.yaml
qm extract-world vz_state_pmccon004 > src/pmccon004.edits.yaml
qm extract-tiny <layer>_tinygeometry_tgr<row>_tgc<col>_0x<key> --out .
```

`extract-states` and `extract-world` print to stdout, naming hashes where `--names` (or the found
name table) can reverse them. `extract-tiny` writes `<out>/src/<model>.glb` and prints the
`add_tiny_geometry` contribution that rebuilds it.

### `qm rules` and `qm kinds`

`qm rules` prints every rule in four groups: hermetic (run by `qm lint`), needs-the-WADs (run by
`qm lint --with-game` and always during `qm build`), artifact checks (run against the WAD the builder
assembles, before it is written), and the **known-but-unchecked** rules — traps that can still hang the
game and that no stage checks. Listing the last group is a design choice: a linter that hides its most dangerous gaps reads as a
clean bill of health.

`qm kinds` prints every contribution kind this `qm` reads, one per line; `--json` prints
`{"format":2,"kinds":[...]}`. A client that offers kinds reads this instead of keeping a copy.

### `qm compile-lua`, `qm check-range`, `qm manifest-info`

- `qm compile-lua FILE... [--chunk-name NAME] [--out-dir DIR]` compiles each file with the game's Lua
  compiler under a bare chunk name (the file stem, or `--chunk-name` with exactly one file) and prints
  `ok <file> <bytes> <sha256>`. With `--out-dir` each chunk is written to `<dir>/<chunk>.luac`, read
  back, and its LuaQ header checked. A chunk name that starts with `@` or `=`, ends in `.lua`, or
  carries a path separator is refused — retail chunk names are the bare script name.
- `qm check-range --report FILE -- RANGE...` parses each range with the same semver grammar as
  manifest ranges and writes `range-report.json`, one M0172 finding per bad range. Put the ranges
  after `--` so none is read as an option.
- `qm manifest-info FILE` parses and validates one manifest file and prints exactly one
  line of compact JSON, `{"name":"<shipment.name>","version":"<shipment.version>"}` — what a release pipeline checks a
  tag against.

## The exit-code contract

Every subcommand gates on the **exit code, never on a printed count** — a caller that discards stdout
must still be unable to ship a broken Shipment.

```
0  clean (warnings may have been printed)
1  findings at Error or above — including every HANG-class rule
2  the command could not run at all (no manifest, no game stack, bad usage)
```

`1` and `2` are distinct on purpose. CI needs to tell "this Shipment is wrong" from "this runner has
no game install"; collapsed into one nonzero code, a misconfigured runner would read as a failing mod.
So `qm lint` in template CI (no WADs) exits `0` or `1` on the Shipment's contributions, while a
manifest that fails to parse or validate is `2` (the template's own `format: 1` manifest is one), and
a missing game stack during `qm build` is `2`.

| subcommand | 0 | 1 | 2 |
|---|---|---|---|
| `lint` | no finding at Error or above | a blocking finding | no manifest; a manifest that does not parse or fails validation (format, slug, reserved name, version or range, self-reference, unknown field, removed kind); an unusable game stack (`--with-game`); report not writable |
| `build` | built | lint blocked, an artifact check failed, or a superseded file is present | anything else that stopped the build |
| `preflight` | the plan is ok | the plan has error findings (it is still written) | nothing could be checked; no plan is written |
| `link` | linked, or nothing to link | the plan is not ok (nothing linked), or an artifact check failed | anything else that stopped the link |
| `compile-lua` | every file compiled and verified | a syntax error, or a name that is not a bare chunk name | a file missing / unreadable / not UTF-8, `--chunk-name` with several files, an unwritable output, a header mismatch |
| `check-range` | every range parses | at least one does not | no ranges, or the report could not be written |
| `manifest-info` | stdout is the JSON object | — | unreadable, not a manifest extension, does not parse, fails validation |
| `extract-*` | dumped | — | no game stack, or the target is not there |
| `rules`, `kinds` | always | — | — |

Findings print worst-first to stderr, keeping stdout pipeable. Every run that writes a report or plan
removes the old one first, so a failed run never leaves a stale file that reads as this run's.

## The three stages

The checks split by what they need, so the hermetic set can run where the WADs never will:

| stage | inputs | where it runs |
|---|---|---|
| `lint` | manifest text + `src/` | anywhere, including CI |
| game checks | + the retail WADs | `qm lint --with-game`, and every `qm build` |
| artifact checks | + the WAD just assembled | after lowering, before the write |

The artifact stage is the only one that can catch a defect the *lowering* introduced rather than one
the author wrote — and it runs before the file is written, so a WAD that would hang the game never
reaches disk where its mere presence would read as success.

## The deploy story

Authoring is `qm lint` (in CI) and `qm build` (on your machine), which gives each Shipment its own
overlay, patch WADs and Code-layer files, recorded in its `placement.json`. **Deploy is where
`qm preflight` and `qm link` earn their place**: the deploy tool (Modkit) runs them against the
installed set through the `load-request.json` / `load-plan.json` contract —

1. **`qm preflight`** over the set, which reports every finding at once: a requirement missing, a
   version out of range, a conflict declared or claimed, a superseded file present;
2. **`qm link`** across the set, which plans again, refuses a plan that is not ok, and writes one link
   WAD mounted last, plus its patch WADs and shader stores.

The plan's `link_block_paths` names every block the link re-emits, so the deploy step drops each
Shipment's own copy of exactly those blocks and keeps the link's. Because the link WAD is built from
every Shipment's mutations together it is a superset of each, and mounted last it wins outright. This
is what lets two mods that each patch `wifpmcinterior` — two custom outfits, say — both take effect
from one install, where last-mounted-wins alone would silently drop one.

## See also

- [Shipment-Authoring](Shipment-Authoring) — building a Shipment from zero
- [Contribution-Kinds](Contribution-Kinds) — every kind the builder lowers
- [mercs2_quartermaster](mercs2_quartermaster) — the linter, builder and linker in depth
- [mercs2_mod_runtime](mercs2_mod_runtime) — `m2-sdk.dll`, which native-code Shipments require
- [wad_simulator](wad_simulator) · [wad_builder](wad_builder) — the WAD-level tooling underneath
- [Getting-Started](Getting-Started) · [Home](Home)
