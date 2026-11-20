# mercs2_quartermaster

The **Shipment** format for Mercenaries 2 mods, plus the linter, builder and linker that read it — and
the `qm` CLI that runs them.

**Kind:** library + binary (`qm`) · version 7.2.0

Key dependencies: [mercs2_formats](mercs2_formats) (WAD/ASET/codec layer, and the `load_plan` types the
load plan is written in), [mercs2_luac](mercs2_luac) (the Lua 5.1 compiler the script linker uses),
[wad_simulator](wad_simulator) (the texture-size predicate behind M0003), [mercs2_audio](mercs2_audio)
(bank encoding, decode/encode side only — no device output), [dlc_port](dlc_port) (the
`fetch_package` conversion), `ureq` and `url` (its download), `clap`, `semver`, `sha2`, `png`, and
`serde` with `serde_norway` / `serde_json` / `toml` for the one-model-three-formats read path.

## What it is / why it exists

A *Shipment* is a mod package: a `manifest.yaml` (or `.yml` / `.json` / `.toml`) describing what it
contributes, a `src/` directory holding the files, and nothing else. The *Quartermaster* is what turns
one into an overlay WAD the game will load, and what reconciles a whole installed set of them.
**Neither the [Workshop](mercs2_workshop) nor the Modkit owns the format — this crate does, and both
are clients.**

The reason a linter sits in front of the builder is the defining fact about this engine:

> Mercenaries 2 does not report asset errors. It hangs on a loading screen.

A texture whose declared page count is one short of what it inflates to overruns the engine heap. An
ASET row naming a LOD block that is not in the WAD makes the streamer size a buffer from a garbage
index and request something on the order of 549 GB. Neither produces a message, a log line, or a
crash dump — just a frozen screen and a modder with nothing to go on.

Every lint rule is one of those traps, given a stable `Mxxxx` code, a one-line title, and a link to
where the trap is written up. Rules that are known but not checked stay *registered* and are printed
by `qm rules` under their own heading — a linter that silently omits its most dangerous checks reads
as a clean bill of health, which is worse than no linter.

## Where it fits

The authoring hub of the [wad_simulator](wad_simulator) toolset — the crate a mod author interacts
with, through `qm` or through a GUI that drives it.

- **Depends on** [mercs2_formats](mercs2_formats) for every WAD/ASET/codec operation and for the
  `load-plan.json` types (`mercs2_formats::load_plan`, so a program that reads a plan parses the one
  definition `qm` writes), [mercs2_luac](mercs2_luac) to compile linked Lua,
  [wad_simulator](wad_simulator) for M0003's predicate, and [mercs2_audio](mercs2_audio) to encode and
  fork sound banks. It takes the game stack and the decompiled Lua corpus as **paths**, never as crate
  dependencies, to stay headless.
- **Is depended on by** [mercs2_workshop](mercs2_workshop), whose Quartermaster dock is its UI front
  end; by [mercs2_probe](mercs2_probe), whose `qm_cycle_gate` links a live gate's Lua with qm's own
  link and WAD writer and whose `template_form` prints templates as qm's template form; and by
  [mercs2_engine](mercs2_engine) as a dev-dependency only (`tests/one_lua.rs` links it beside the
  script host to prove the two Lua consumers coexist). Modkit drives `qm` through the
  `load-request.json` / `load-plan.json` contract.
- Native mods share the [mercs2_mod_runtime](mercs2_mod_runtime) (`m2-sdk.dll`), which a Shipment
  depends on through `load.requires`.

For the format see [Shipment-Authoring](Shipment-Authoring) and
[Contribution-Kinds](Contribution-Kinds); for the CLI and deploy see
[Quartermaster-Workflow](Quartermaster-Workflow).

## Usage — the `qm` CLI

Prebuilt `qm` binaries are attached to each release, so nothing here needs a Rust toolchain; Modkit
manages its own copy. From source: `cargo build --release -p mercs2_quartermaster --bin qm` (the
crate's only binary is `qm`).

```
qm lint [SHIPMENT] [--with-game] [--game DIR] [--names FILE] [--report FILE] [--original-data DIR]
qm check-range --report FILE [RANGES]...
qm manifest-info MANIFEST
qm compile-lua FILES... [--chunk-name NAME] [--out-dir DIR]
qm build [SHIPMENT] [--game DIR] [--out DIR] [--corpus DIR] [--workshop-data DIR]
         [--names FILE] [--original-data DIR]
qm preflight [SHIPMENTS]... [--request FILE] --out DIR [--game PATH]
qm link [SHIPMENTS]... [--request FILE] --out DIR [--game PATH] [--corpus DIR]
        [--workshop-data DIR] [--original-data DIR]
qm extract-states TARGET [--game DIR] [--names FILE]
qm extract-world LAYER [--game DIR] [--names FILE]
qm extract-tiny MODEL --out DIR [--game DIR] [--names FILE]
qm rules
qm kinds [--json]
```

`SHIPMENT` defaults to `.`. `preflight` and `link` take either Shipment directories or `--request`,
never both. Put `check-range`'s ranges after `--` so none is read as an option.

| subcommand | what it does | needs the game |
|---|---|---|
| `lint` | Check a Shipment. Hermetic; `--with-game` also runs the rules that need the retail WADs. `--report` writes the findings as `lint-report.json`. | no (`--with-game`: yes) |
| `check-range` | Check semver ranges with the grammar qm applies to manifest ranges (M0172); writes `range-report.json`. | no |
| `manifest-info` | Print `{"name":…,"version":…}` for one manifest file, after parsing and validating it. | no |
| `compile-lua` | Compile `.lua` files with the game's Lua compiler under a bare chunk name and check each chunk's LuaQ header; prints `ok <file> <bytes> <sha256>`. | no |
| `build` | Lint as a gate, lower every contribution, assemble the overlay WAD, self-check it, write it. Output defaults to `<shipment>/_build`. | yes |
| `preflight` | Check a set of Shipments — requirements, versions, conflicts, superseded files, load order — and write `load-plan.json`. Links nothing. | yes |
| `link` | Compute the set's load plan, then link the set's scripts, qm's hooks and loaders, string tables, sound banks, effects, templates, sprites and level patches into one WAD mounted last. | yes |
| `extract-states` | Dump a destructible's state machine as an editable `states:` file. | yes |
| `extract-world` | Dump a placement layer's entities as an editable `edit_world` file. | yes |
| `extract-tiny` | Take a TINY stand-in apart into an `add_tiny_geometry` contribution and its `.glb`. | yes |
| `rules` | Every rule: hermetic, game-gated, artifact checks, and known-but-unchecked. | no |
| `kinds` | The contribution kinds in `Contribution::ALL_KINDS`, one per line; `--json` prints `{"format":2,"kinds":[...]}`. | no |

`--game` takes `vz.wad`, the install root, or its `data` folder; without it the host's install is
discovered. The game folder is the parent of the `data` directory holding `vz.wad`, and a `vz.wad`
outside a directory named `data` is refused. Script-touching builds and every link need the
decompiled Lua corpus: `--corpus DIR`, or `--workshop-data DIR` / `$MERCS2_WORKSHOP_DATA` naming a
reference bundle whose `lua/` subtree is the corpus. There is no fallback to a build-machine path. The
shader kinds read the original `shader3.bin` / `shader3Low.bin` only from `--original-data DIR`,
which is required when a Shipment has one.

```sh
qm lint ./my-shipment                                      # CI: no game, no network
qm build ./my-shipment --game "C:/Games/Mercenaries 2" --corpus ./corpus/lua
qm link ./mods/* --out ./link --corpus ./corpus/lua        # the whole installed set
```

### Exit codes — gate on the code, never on a printed count

```
0  clean (warnings may have been printed)
1  findings at Error or above, including every HANG-class rule
2  the command could not run at all (no manifest, a manifest that fails to parse or validate,
   no game stack, bad usage)
```

`1` and `2` are distinct on purpose: CI must tell "this Shipment is wrong" from "this runner has no
game install". Manifest validation (format, slug, reserved name M0211, ranges M0172, self-reference
M0173, unknown fields, removed kinds) is an exit-`2` condition of `qm lint`, not a finding. `build`
exits `1` for a lint block, an artifact self-check failure, or a superseded file still present; `link`
exits `1` when the load plan is not ok (and links nothing) or the artifact check fails. `manifest-info`,
the extractors, `rules` and `kinds` never exit `1`. Findings print worst-first to stderr, keeping stdout
pipeable. The full per-command contract is in
[Quartermaster-Workflow](Quartermaster-Workflow#the-exit-code-contract).

### Using it as a library

The public API mirrors the pipeline:

```rust
use mercs2_quartermaster::{blocks_build, build, lint, open_shipment, GameStack};

let shipment = open_shipment(Path::new("./my-shipment"))?;   // discover + parse + validate
let findings = lint(&shipment.manifest, Some(&shipment.root), None);
if blocks_build(&findings) {
    // Error or Hang present — do not build
}
let mut stack = GameStack::open(&[vz_wad])?;                 // the WAD stack, path-in
let report = build(&shipment, Some(&mut stack), None, None, Some(corpus), None)?;
```

`build(shipment, game, names, out_dir, corpus_root, original_data)` returns
`Err(BuildError::Blocked(..))` rather than a report when the linter blocks — the gate is the return
type. Other entry points:

- `from_str(text, Format)` — parse and validate manifest text; a removed kind is
  `ReadError::RemovedKind` naming the reason.
- `to_yaml(&manifest)` and `contribution_yaml(&c)` — YAML is the one format the Quartermaster writes;
  `contribution_yaml` renders one contribution as the block a manifest would embed.
- `lint::game_checks`, `lint::fx_game_checks`, `lint::placement_game_checks`,
  `lint::shader_game_checks`, `lint::artifact_checks` — the game-gated and artifact stages.
- `build::verify_emitted(&wad, &keys)` — the artifact self-check every written WAD passes: the
  CSUM meta check, `artifact_checks` and the shader-key checks, run on the bytes read back.
- `build::link_installed(&[PlanInput], &mut GameStack, corpus, out_dir, original_data)` — the
  cross-Shipment link behind `qm link`.
- `compat::plan(&[PlanInput], Producer, game_root: &Path)` — the load plan behind `qm preflight`. The
  game root is required: the plan reads the link's blocks from its WADs.
- `claims`, `conflicts`, `self_conflicts`, `unsatisfied_reads`, `merge_class` — the blast-radius
  computation the conflict system runs.
- `Contribution::ALL_KINDS` / `Contribution::REMOVED_KINDS`, `FORMAT_VERSION` (2),
  `DENY_LISTED_DLL_STEMS`.

## Modules

| module | what it holds |
|---|---|
| `manifest` | The manifest model — `Manifest`, `Shipment`, `Load`, `Requirement`, `Contribution` and every kind's types, `LibraryLoad` (`add_script`'s `load:`), `Wearer` — and `validate`. One serde model reads YAML, JSON and TOML. |
| `discover` | Finding a Shipment on disk: exactly one `manifest.*`, and every source path under the root (lexically, then by canonicalisation to catch outward symlinks). |
| `lint` | The numbered rules: `RULES` (hermetic), `GAME_RULES`, `ARTIFACT_RULES`, `PENDING`, and the stages that run them. |
| `blast` | Blast radius: each contribution's claims with an access (read / write) and a merge class, and cross-Shipment conflicts. Unrecognised targets are `Exclusive`. |
| `compat` | Compatibility across a set: requirements, versions, capabilities, declared and claimed conflicts, superseded files, outfit levels and chatter (M0263, M0264), and the load order. |
| `plan` | `load-request.json` in, `load-plan.json` out — the machine-readable contract with Modkit — plus `lint-report.json` and `range-report.json`. The plan's types are re-exported from `mercs2_formats::load_plan`. |
| `build` | Lint gate → lower → assemble → self-check → write, the `placement.json` record, and `link_installed`. |
| `link` | The Lua linker: appends concatenated in load order and compiled once, `add_script` / `replace_lua`, and the generated `qm_modloader` / `qm_shell_modloader`. |
| `hooks` | The lifecycle-hook catalogue, `data/hooks.tsv`: splice, wrap, event and state hooks on retail Lua, each row citing the retail source it rests on. |
| `loader` | The Lua qm splices onto each hook host: the `_G._QM` dispatcher, the error policy, the `dynamic_import` library loader, and one wrapper per wrapped function. |
| `imports` | The link's import checks over the compiled DEPS: M0209 (a dependency nothing provides), M0313 (an `add_script` nothing that runs reaches), M0314 (the engine's load order), and M0315's `pcall(import(...))` scan. |
| `outfits` | The wardrobe lists and character map the link generates per level per hero, read from the shipped `wifpmcinterior` and `mrxplayer` bytecode; the chatter sets of `data/chatter_sets.tsv`. |
| `level` | `add_level` and `level_asset`: a level compiled into `data/<name>-patch.wad` above a deploy-time copy of `vz.wad`, and `level: vz` rows compiled into the overlay. |
| `shell_extras` | qm's edit of the front end's `SHELL` movie (`data/shell_extras.tsv`), applied to the player's own `SHELL` from `shell.wad` so Extras ▸ Downloadable Content lists the installed levels and starts the one chosen; the movie read must be retail's and the movie written the reviewed result, each by sha256. |
| `package` | `fetch_package`: the download into qm's cache, its size and sha256 check, the conversion against the player's `vz.wad`, and the staging copy whose `from:` rows are rewritten into the converted rows. |
| `game` | The game stack — the retail WADs a build reads, opened from paths it is given — including a re-emitted block's LOD-rung closure. |
| `names` | Reverse hash → name, for M0130 and the extractors. |
| `pe` | The PE header check for `native_hook` plugins and `add_runtime_dll` DLLs (i386, DLL). |
| `language` | What `add_language` forks besides the string table: fonts, atlases, voice-over tables. |
| `sound` | `add_sound`, `load_sound`, `replace_sound_bank`, `replace_sound_cue`, `replace_sound_wave` lowered to the bank tables the engine loads. |
| `shader` | `replace_shader` / `add_shader`: shader families, store edits, registration checks and the `<shipment>.shaders.h` header. |
| `shader_import` | `add_model`'s shader import: the vertex and pixel shaders a host group and its materials name. |
| `effect` | The effect author form: a particle effect declared node by node, lowered to and expressed from the effect container. |
| `template` | The template author form: a world template declared field by field, checked against the `worldentity` schemas. |
| `fx` | The `replace_fx` edits form, target resolution, and the effects / templates / sprites merge `qm build` and `qm link` share. |
| `sprite` | `add_fx_sprite`: sprites drawn into the free square of the `vfx` atlas, and their `fxdict` records. |
| `states` | The `states:` schema for `edit_state_machine` — extract, then edit. |
| `world` | The `edit_world` schema — a layer's entities as editable YAML — and the `add_placement` / `add_layer` entity file. |
| `tiny` | `add_tiny_geometry`: the TINY stand-in, its slot plan, and `extract-tiny`'s decomposition. |

The crate ships six data tables under `data/`: `hooks.tsv`, `chatter_sets.tsv`,
`shader_families.tsv`, `shader_import_rules.tsv`, `retail_movies.tsv` (the WADs retail ships each
movie in, which routes `add_movie`) and `shell_extras.tsv` (the `SHELL` edit).

## Contribution kinds

The kinds, their layers, and which page documents each are on
[Contribution-Kinds](Contribution-Kinds). `qm kinds` prints `Contribution::ALL_KINDS`.

## Key concepts / gotchas

**A name is preferred; a bare hash is legal.** Anywhere an existing asset is referenced,
`0xHHHHHHHH` resolves to that hash and anything else is hashed as a name — every such site routes
through `manifest::asset_hash`. Hashing the *string* `"0x56130E64"` yields `0xC6B71C1F`, so a builder
that parsed a hash while the conflict system re-hashed it would claim one asset and write another.

**Three stages, because they need different inputs.** `lint` is hermetic (manifest + `src/`, runs
anywhere including CI); the game checks also need the retail WADs; the artifact checks run against
the WAD *just assembled*, before it is written. That last stage is the only one that can catch a
defect the lowering introduced, and because it runs before the write, a WAD that would hang the game
never reaches disk. It also refuses a WAD whose CSUM meta (header `+0x2C`) is below any block's entry
count: the engine sizes its block-entry install ring from that value, and a block with more entries
than the ring holds is never installed.

**Composition: two mods shipping the same block silently annihilate each other**, and the engine's
arbitration rules disagree with one another:

- the WAD stack is **last-mounted-wins**
- the runtime chunk registry is **first-writer-wins**
- string databases are **last-registered-wins**, with a cap of eight
- ASI plugins arbitrate not at all

So every contribution declares a blast radius — a write-set *and* a read-set — and conflicts are
resolved before anything is built. The default is **fail-closed**: a target whose merge behaviour is
not known is `Exclusive`.

**What `qm link` merges.** Each Shipment's own build re-emits whole blocks, valid standalone; `qm
link` re-emits the set-wide version of each, in load order:

- **Scripts.** Scripts load from a *block*, not per hash. `qm link` composes every Shipment's
  declared appends onto the base script, compiles once, and splices it into its block. `patch_lua`
  reaches `scripts_vz` and the `resident` block. The resident block is mixed with entries of other
  types, so the lookup is type-aware, and the republished block carries an ASET row for **every**
  entry, copied from the base WAD (an asset with no row is the M0004 hang, and the row's `type_id`
  selects the loader).
- **qm's hooks and loaders.** Every link splices qm's hook dispatcher and the hooks of
  `data/hooks.tsv` onto retail scripts, mods or no mods, and loads `add_script` libraries at the hook
  their `load:` names. See [Quartermaster-Workflow](Quartermaster-Workflow#qm-link).
- **Outfits.** `add_outfit` appends nothing; the link generates each hero's wardrobe list and the
  player script's character map from the installed set.
- **String tables.** Every Shipment's `edit_stringdb` / `add_stringdb_keys` / `replace_stringdb_text`
  on one table merge into one link-owned table, the later write winning.
- **Sound banks** a `replace_sound_cue` targets or a `replace_sound_wave` reaches, per carrier
  (overlay, shell patch, language patch).
- **Effects, templates and sprites** — the one effects block, the `worldentity`, the `fxdict` and the
  `vfx` atlas.
- **Shader stores** — every Shipment's shader edits applied to the originals in load order.
- **Level patches** — each `add_level` level's `data/<level>-patch.wad`, linked against what the level
  runs.

The load plan's `link_block_paths` names every block the link re-emits, so a deploy step drops the
per-Shipment copies of exactly those.

**A re-emitted block keeps its LOD chains.** A row of a re-emitted base block can name other base
blocks as its `_P001`..`_P003` rungs (vz resident's PMC-courtyard textures name
`resident-pmcoutpost_fountain_P001`..`_P003`). `build::script_patch_blocks` ships those blocks with
it, each with its `source_block_index`, so the WAD writer re-points the rungs rather than sentinelling
them; a row naming a rung that is not carried, or re-emitted blocks from two different WADs of the
stack, refuse the build or the link. The plan's `link_block_paths` lists the carried rung blocks
(`build::linked_rung_paths`), read from the game's `vz.wad` and `shell.wad` — which is why every plan
needs the game folder.

**The load order comes from `requires`.** A Shipment loads after the Shipments it requires; the
request order (the installer's list) breaks every tie; a cycle is M0174 and leaves no order. The
same order decides append concatenation, which string write wins, `add_script` mint order, library
load order within a hook, the order of added outfits, and the `qm_modloader` bake.

**Paths are never discovered by the build.** The WAD stack arrives as an argument. `qm` looks up the
name table (`crates/mercs2_workshop/data/production_names.json`) walking up from the *executable* and
then from the working directory — never `CARGO_MANIFEST_DIR`, which bakes the build machine's path
into a released binary — and the Lua corpus only where `--corpus` / `--workshop-data` /
`$MERCS2_WORKSHOP_DATA` name it.

**The Code layer cannot name a path into the game.** `native_hook` has no destination field and
places its `.asi` in `scripts/`; `place_file`'s `dest` is a closed set of names (`game_root`,
`scripts`, `plugins`, `update`, `on_boot`, `on_load`, `on_key`); `add_runtime_dll` always places
`<shipment.name>.dll` in the game root. `..`, `C:\Windows` and a symlink are not rejected — they do
not parse. The filename comes from the source file; `.wad`, `.exe` and `.dll` (a `.dll` except
through `add_runtime_dll`) and the loader's own reserved name are refused. `pmc_bb`, `cruise`,
`dxwrapper` and `binkw32` are also reserved Shipment names (M0211).

**The `jen` / `jennifer` wardrobe split.** The tool prefers and shows `jen`, but the runtime
`_tOutfits` table is keyed `jennifer`. Every site that turns a `wearer` into a table key routes
through `manifest::wearer_table_key`; a wearer that is no hero is M0140.

**Dense foreign-rig characters need `single_group`.** A draw group caps at ~48 distinct bones / 8
palette ranges, so a dense import is otherwise forced onto the multi-group split, where a foreign-rig
character has been observed to render unstably. `single_group` keeps the whole mesh in one donor
group with its own retargeted weights, at the cost of per-material textures.

**`target: both` parses only to be refused by name.** `retail` and `reimpl` are the targets.

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer and by goal
- [Shipment-Authoring](Shipment-Authoring) — the manifest format and `src/` layout
- [Quartermaster-Workflow](Quartermaster-Workflow) — lint, build, preflight, link, deploy
- [mercs2_mod_runtime](mercs2_mod_runtime) — `m2-sdk.dll`, the runtime native mods share
- [mercs2_formats](mercs2_formats) · [mercs2_luac](mercs2_luac) · [mercs2_audio](mercs2_audio) — the format, Lua-compiler and audio dependencies
- [wad_simulator](wad_simulator) · [wad_builder](wad_builder) — the WAD-level tooling
- [mercs2_workshop](mercs2_workshop) — the GUI client that publishes through this format
- [mercs2_probe](mercs2_probe) — `qm_cycle_gate` and `template_form`, which link qm as a library
- [Getting-Started](Getting-Started)
- `docs/modding/manifest_format.md` (parent repo) — the manifest spec every rule links to
