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
  qm lint [SHIPMENT]                check a Shipment — no game install needed
  qm build [SHIPMENT]               lower it into an overlay WAD (default out: SHIPMENT/_build)
  qm rules                          what is checked, what is not, and where each is documented
  qm kinds [--json]                 the contribution kinds this qm lists

deploy (the whole installed set)
  qm preflight SHIPMENTS... --out DIR   requirements, versions, conflicts, superseded files, load order
  qm link SHIPMENTS... --out DIR        one link WAD for the set, mounted last

baselines for the kinds that edit something the game ships
  qm extract-states TARGET          a destructible's state machine, for edit_state_machine
  qm extract-world LAYER            a placement layer's entities, for edit_world
  qm extract-tiny MODEL --out DIR   a TINY stand-in, as an add_tiny_geometry contribution + .glb

small tools for scripts and CI
  qm compile-lua FILES...           compile Lua with the game's compiler and check the LuaQ header
  qm check-range --report FILE -- RANGES...   check semver ranges with the manifest's grammar
  qm manifest-info MANIFEST         print a manifest's name and version as JSON
```

`SHIPMENT` defaults to `.`. `--game` names `vz.wad`, the install root, or its `data` folder, the same
way for every subcommand; without it the host's install is discovered. `qm --version` prints the
running version.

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

- **M0130** (a bare hash where a name is known) needs a name table. Without `--names FILE`, `qm`
  looks for `crates/mercs2_workshop/data/production_names.json` walking up from the executable, then
  from the working directory. When none is found it *says so* rather than quietly running a rule
  short.
- **`--with-game`** also runs the rules that need the retail WADs (the same ones `qm build` always
  runs), including the effect, sprite, placement and shader game checks. A Shipment with a shader kind
  also needs `--original-data DIR`, the directory holding the game's original `shader3.bin` /
  `shader3Low.bin`.
- **`--report FILE`** also writes the findings as `lint-report.json`
  (`{format, producer: "lint", quartermaster, ok, manifest, findings}`, `format` 1). Any older file
  there is removed first, and when lint cannot run (exit 2) no report is written.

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

The self-check reads the assembled WAD back and runs the artifact rules on it, and refuses a WAD whose
CSUM meta is below any block's entry count (the engine would never install that block). A block the
build re-emits from the game ships with the blocks its rows name as LOD rungs, so those assets keep
their finer tiers.

The output directory (default `<shipment>/_build`) holds the overlay `<name>.wad` with its `.sha256`,
any patch WADs, Code-layer files at the relative paths they take in the game folder, `build.log`, and
`placement.json` — every output with its sha256 and destination. A Shipment that declares
`supersedes` is refused while a superseded file is still in the game folder. The full list of
outputs is in [Shipment-Authoring](Shipment-Authoring#what-lands-in-_build).

The link's import checks (M0209, M0313, M0314) run in a standalone build too, against the Shipment
alone. An M0209 or M0313 another Shipment of the set may answer is a warning in the build log. The
build fails on an M0314 top-level use of a module whose body has not run yet, and on an M0209 naming
one of the Shipment's own `add_script` modules (minted only in the other session). The M0314 reorder
is a warning everywhere.

### `qm preflight`

Checks a set of Shipments before anything is linked, and writes `<out>/load-plan.json`. Every plan
reads the blocks the link will re-emit from the game's WADs, so `qm preflight` needs `--game` or a
discoverable install; a `supersedes` entry is probed in the same game folder.

```bash
qm preflight mods/ess mods/lua-bridge mods/my-mod --out plan/ --game "C:/Games/Mercenaries 2"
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

`load-plan.json` (format 3) carries `ok`, the load `order`, the `items`, the ordering `edges`, every
`requirements` row and `capabilities` row, `conflicts`, `supersedes`, `link_block_paths`,
`link_file_paths` (the shader stores, when any Shipment has a shader kind), `libraries`, and the
`findings`. Its types are `mercs2_formats::load_plan`; a reader refuses a plan of another `format`
(`LoadPlan::check`).

- **`link_block_paths`** — every block `qm link` re-emits, in order: the `vz.wad` scripts blocks, the
  `shell.wad` scripts block (`blocks\Shell\resident_P000_Q3.block`), the blocks those carry as LOD
  rungs, each merged string table's block, each merged sound bank's block, then the effects block
  when any Shipment has an `add_fx` or a `replace_fx`. A deploy step drops the per-Shipment copies of
  exactly these.
- **`libraries`** — every script module the link adds, one row per module and session:
  `module`, `item` (the Shipment's request id; `null` for qm's own `qm_modloader` and
  `qm_shell_modloader`), `session` (`gameplay` or `front_end`), `when` (the hook qm's loader loads it
  at; `null` for a module only an `import` loads) and `settles` (whether the session's settle hook
  checks it is ready). `qm preflight`, which links nothing, and a plan that refuses the link write
  `libraries: null`.

The plan's findings:

| code | finding | from |
|---|---|---|
| M0162 | a placed file's name is one no Shipment may write into the game folder | preflight, link |
| M0174 | the requirements form a cycle, so no load order exists | preflight, link |
| M0178 | a plugin or runtime DLL is not a loadable i386 PE DLL | preflight, link |
| M0203 | two items carry one Shipment name | preflight, link |
| M0204 | a requirement has no provider, or the provider is outside the range | preflight, link |
| M0206 | a declared `load.conflicts` entry is installed | preflight, link |
| M0207 | two Shipments claim one target in a class that cannot be shared; in `qm link`, also two `replace_fx` that resolve to one effect | preflight, link |
| M0208 | a superseded legacy file is still in the game folder | preflight, link |
| M0210 | the running `qm` is outside a Shipment's `shipment.quartermaster` range | preflight, link |
| M0263 | an outfit is offered in a level that is neither `vz` nor added by a Shipment of the set | preflight, link |
| M0264 | an outfit sets a chatter set and no Shipment of the set declares `Human.SetChatterSet` in a `native_hook`'s `touches` | preflight, link |
| M0209 | a dependency in Shipment Lua's compiled DEPS that nothing in the link's blocks provides | link |
| M0313 | an `add_script` with no `load:` that nothing that runs reaches | link |
| M0314 | an error when Shipment code reads, at its top level, a module whose body has not run yet; a warning when the link changes the order retail scripts load in | link |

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
`qm preflight` does (through the same function); **a plan that is not ok links nothing**, is written
to `<out>/load-plan.json`, and exits 1. A corpus is always required — linking is the script step.

What it merges, in the plan's load order:

- **Scripts.** For every script any Shipment touches, the base source from the corpus followed by
  every Shipment's appends, each prefixed with a `-- [Quartermaster] appended by Shipment: <name>`
  comment, compiled once and spliced into its block (`scripts_vz` or the `resident` block). A
  `replace_lua` swaps a script's bytecode; an `add_script` mints a module with its own ASET row. The
  republished block carries an ASET row for every entry it holds, copied from the base WAD, and ships
  with the blocks its rows name as LOD rungs.
- **qm's hooks.** Every link, mods or no mods, splices qm's own Lua onto the end of retail scripts'
  bytecode: the `_G._QM` dispatcher, the loaders' entry points, and one piece of code per hook of the
  catalogue (`crates/mercs2_quartermaster/data/hooks.tsv`) in the session it fires in. Each hook
  prints `[qm] hook <id>: enter` when it fires. A host must define each function a hook wraps and must
  not `return` from its top level; the link checks both against the bytecode and fails naming the
  hook and the script.
- **The loaders.** `qm_modloader` (in `scripts_vz`) is loaded by qm's world entry at
  `world.scripts_loaded`; it carries `add_ui`, `activate_layer`, novel-behaviour `add_shop_item` and the
  gameplay sound banks, loading each bank at `world.begin` and unloading it at `world.sound_exit`.
  `qm_shell_modloader` (in `shell.wad`'s scripts block) is loaded at `shell.boot` and loads the front
  end's banks at `shell.open`, unloading them at `shell.sound_exit`; the front-end hooks are spliced
  onto `shellbootstrap` and `mrxsound`. An `add_script` with `load: { when, in }` is loaded by the
  loader at hook `when`, in each session of `in`, in load order. A hook handler or library that fails
  stops the game with `[qm] FATAL <owner> at <hook>: <error>`.
- **Outfits.** `add_outfit` appends nothing. The link reads each level's wardrobe (`wifpmcinterior`)
  and character map (`mrxplayer`) from the bytecode it is linking and generates, per hero, the retail
  rows in retail order followed by every installed outfit offered to that hero, in load order, with the
  character map to match. It refuses a `slug` equal to a retail outfit's `Name` for a hero it is
  offered to, the same `slug` twice from one Shipment for one hero, and a `patch_lua` that appends its
  own `_tOutfits` row while the set has outfits.
- **String tables.** Every `edit_stringdb` / `add_stringdb_keys` / `replace_stringdb_text` on one
  table, from every Shipment, applied to one link-owned table: key writes by key hash, text
  replacements against the table as merged so far, the later write winning.
- **Sound banks** a `replace_sound_cue` targets or a `replace_sound_wave` reaches, one merged bank per
  carrier.
- **Effects, templates and sprites** into one effects block and one resident block (the
  `worldentity`, the `fxdict` and the `vfx` atlas). Two `replace_fx` that resolve to one effect —
  by name or through a template — refuse the link as M0207.
- **Shader stores**: every Shipment's shader edits applied to the originals from `--original-data`.
- **Level patches.** For each level an `add_level` adds, the link reads `vz.wad`'s scripts blocks with
  the level's assets in place of their twins, links the set into those, splices qm's world entry onto
  the level's own master script, and writes the level's whole patch. Only the `add_shop_item` rows
  whose `levels` list the level go into it.
- **The Extras page.** When the set adds a level, the link applies qm's edit
  (`crates/mercs2_quartermaster/data/shell_extras.tsv`) to the `SHELL` movie read from `shell.wad`,
  checking the movie read and the movie written by sha256, and ships the result in the shell patch.
  `qm_shell_modloader` lists every installed level on Extras ▸ Downloadable Content and starts the one
  picked ([add_level](Kinds-World#add_level)).

Once everything is minted, the import checks run over the compiled DEPS of every piece of Shipment
Lua — in the front end against `shell.wad`'s scripts. M0209, M0313 and the M0314 error refuse the set
(the plan is written, `libraries: null`); the M0314 reorder is a warning in the plan.
`dynamic_import(<expression>)`, `import(<expression>)` and a concatenated name are not dependencies:
they resolve at runtime.

Outputs in `--out`:

| file | what it is |
|---|---|
| `zz-quartermaster-link.wad` | the link overlay, mounted after every Shipment overlay |
| `zz-quartermaster-link.shell-patch.wad` | the front end's scripts block with `qm_shell_modloader` and the front-end hooks, the front end's merged banks, and, when the set adds a level, qm's edited `SHELL` |
| `language_patch/<language>.wad` | merged `vo_*` banks for a language |
| `data/<level>-patch.wad` | a level's whole patch, for each level an `add_level` in the set adds |
| `data/shader3.bin`, `data/shader3Low.bin` | the set's shader stores |
| `load-plan.json` | the plan the link followed, with `libraries` filled |
| `scripts/load-plan.json` | the same plan, placed in the game folder (a `game_folder` placement) beside the Lua bridge, which reads it at startup |
| `placement.json` | every output, its sha256 and destination |

Because every link splices qm's hooks, every link writes `zz-quartermaster-link.wad` and
`zz-quartermaster-link.shell-patch.wad`. Each WAD gets the same artifact self-check as any build output.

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
`qm lint --with-game` and always during `qm build`; a rule a lowering reports, such as M0193, only
during `qm build`), artifact checks (run against the WAD the builder assembles, before it is written),
and the **known-but-unchecked** rules — traps that can still hang the game and that no stage checks.
Listing the last group is a design choice: a linter that hides its most dangerous gaps reads as a
clean bill of health. Of the plan's codes above, `qm rules` prints M0162 and M0178; the others
(M0174, M0203, M0204, M0206, M0207, M0208, M0209, M0210, M0263, M0264, M0313, M0314) are not in its
output.

`qm kinds` prints `Contribution::ALL_KINDS`, one per line; `--json` prints
`{"format":2,"kinds":[...]}`. A client that offers kinds reads this instead of keeping a copy.

### `qm compile-lua`, `qm check-range`, `qm manifest-info`

- `qm compile-lua FILES... [--chunk-name NAME] [--out-dir DIR]` compiles each file with the game's Lua
  compiler under a bare chunk name (the file stem, or `--chunk-name` with exactly one file) and prints
  `ok <file> <bytes> <sha256>`. With `--out-dir` each chunk is written to `<dir>/<chunk>.luac`, read
  back, and its LuaQ header checked. A chunk name that is not a bare chunk name is refused — retail
  chunk names are the bare script name.
- `qm check-range --report FILE -- RANGES...` parses each range with the same semver grammar as
  manifest ranges and writes `range-report.json`, one M0172 finding per bad range. Put the ranges
  after `--` so none is read as an option.
- `qm manifest-info MANIFEST` parses and validates one manifest file and prints exactly one line of
  compact JSON, `{"name":"<shipment.name>","version":"<shipment.version>"}` — what a release pipeline
  checks a tag against.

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
manifest that fails to parse or validate is `2`, and a missing game stack during `qm build`,
`qm preflight` or `qm link` is `2`.

| subcommand | 0 | 1 | 2 |
|---|---|---|---|
| `lint` | no finding at Error or above | a blocking finding | no manifest; a manifest that does not parse or fails validation (format, slug, reserved name, version or range, self-reference, unknown field, removed kind); an unusable game stack (`--with-game`); report not writable |
| `build` | built | lint blocked, an artifact check failed, or a superseded file is present | anything else that stopped the build |
| `preflight` | the plan is ok | the plan has error findings (it is still written) | nothing could be checked, including no game folder; no plan is written |
| `link` | linked | the plan is not ok (nothing linked, the plan written), or an artifact check failed | anything else that stopped the link |
| `compile-lua` | every file compiled and verified | a syntax error, or a name that is not a bare chunk name | a file missing / unreadable / not UTF-8, `--chunk-name` with several files, an unwritable output, a header mismatch |
| `check-range` | every range parses | at least one does not | no ranges, or the report could not be written |
| `manifest-info` | stdout is the JSON object | — | unreadable, not a manifest extension, does not parse, fails validation |
| `extract-*` | dumped | — | no game stack, or the target is not there |
| `rules`, `kinds` | always | — | — |

Findings print worst-first to stderr, keeping stdout pipeable. Every run that writes a report or plan
removes the old one first — for `preflight` and `link`, both `<out>/load-plan.json` and
`<out>/scripts/load-plan.json` — so a failed run never leaves a stale file that reads as this run's.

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
   version out of range, a conflict declared or claimed, a superseded file present, an outfit offered
   in a level the set does not have;
2. **`qm link`** across the set, which plans again, refuses a plan that is not ok, links, runs the
   import checks, and writes one link WAD mounted last, plus its patch WADs, level patches, shader
   stores and the game-folder copy of the plan.

The plan's `link_block_paths` names every block the link re-emits, so the deploy step drops each
Shipment's own copy of exactly those blocks and keeps the link's. Because the link WAD is built from
every Shipment's mutations together it is a superset of each, and mounted last it wins outright. This
is what lets two mods that each patch one script — or each add an outfit — both take effect from one
install, where last-mounted-wins alone would silently drop one.

## See also

- [Shipment-Authoring](Shipment-Authoring) — building a Shipment from zero
- [Contribution-Kinds](Contribution-Kinds) — every kind the builder lowers
- [mercs2_quartermaster](mercs2_quartermaster) — the linter, builder and linker in depth
- [mercs2_mod_runtime](mercs2_mod_runtime) — `m2-sdk.dll`, which native-code Shipments require
- [wad_simulator](wad_simulator) · [wad_builder](wad_builder) — the WAD-level tooling underneath
- [Getting-Started](Getting-Started) · [Home](Home)
- `docs/modding/manifest_format.md` (parent repo) — `add_script`, qm's hooks, composition and every rule
