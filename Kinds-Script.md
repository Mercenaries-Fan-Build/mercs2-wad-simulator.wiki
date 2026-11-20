# Script kinds

The three kinds that change the game's Lua: append to a shipped script, mint a module, or replace a
shipped script's bytecode outright. None of them ships a finished scripts block of its own making: each
is a declared change that the Quartermaster's linker applies to the game's scripts blocks, once for a
Shipment's own build and again across the whole installed set by `qm link`, so script mods compose
instead of the last-mounted overlay erasing the others. Every kind is listed in
[Contribution-Kinds](Contribution-Kinds); where contributions sit in a manifest is
[Shipment-Authoring](Shipment-Authoring).

**What linking needs.** `qm build` links Lua whenever a Shipment carries any of these kinds (or
anything else that touches a script) and then requires two inputs, refusing the build without
either:

- the retail game stack, because the target scripts live in `vz.wad`'s `scripts_vz` block
  (`blocks\VZ\scripts_vz_P000_Q3.block`, the content scripts) and its `resident` block
  (`blocks\VZ\resident_P000_Q3.block`, the always-loaded framework modules);
- the decompiled Lua corpus — `--corpus <dir>`, or `--workshop-data <dir>` (env
  `MERCS2_WORKSHOP_DATA`), whose `lua/` subtree is the corpus. An append is compiled together with
  the base source of the script it extends, and the base source is read from here (subfolders `vz`,
  `resident`, `shell`, in that order).

Lua is compiled with the game's own Lua 5.1 compiler ([mercs2_luac](mercs2_luac)) under the bare
script name as chunk name (no `@`, no `.lua`), the way retail's chunks are named. The overlay carries
the whole scripts block a change lands in, not just the changed script; the build log says how many
script assets that is.

**qm's hooks.** Every deploy link also splices Quartermaster's own Lua onto the end of retail scripts,
mods or no mods: a hook dispatcher reached through `_G._QM`, the loaders' entry points, and one piece of
code per hook of the catalogue `crates/mercs2_quartermaster/data/hooks.tsv` (`src/loader.rs`,
`src/link.rs` `splice_tail`). That code compiles on its own and runs at the end of the host's chunk; the
host is not recompiled from the corpus. A host must define each function a hook wraps and must not
`return` from its top level, and the link fails naming the hook and the script when either does not
hold. A handler or library that fails stops the game with a message naming its Shipment.

## Import checks

Once a link has minted everything, every piece of Shipment Lua — `patch_lua`
appends, `add_script` modules, `replace_lua` sources and novel shop modules — goes through the import
checks of `src/imports.rs`, read from the compiled chunks' DEPS (one entry per `import` / `inherit` call
with a literal name, nested functions included):

- `M0209` — a DEPS entry names a module no script of the link's blocks carries. An error at `qm link`;
  in a standalone `qm build` an error when the name is one of the Shipment's own `add_script` modules,
  otherwise a warning, since another Shipment of the set may provide it (`src/build.rs`
  `solo_import_findings`).
- `M0313` — an `add_script` with no `load:` that nothing that runs reaches (no DEPS edge and no literal
  by-name route such as `sModuleName = "x"`, `dynamic_import("x", …)` or
  `Sys.RequiredAsset("x", "script", …)` from a retail script, a library, qm's loader or a module reached
  that way). An error at `qm link`, a warning in a standalone build.
- `M0314` — an error when an import the link adds makes Shipment code read a module, at its script's
  top level, whose body has not run when that script's body runs (in `qm link` and in a standalone
  build); a warning when the link changes the order the engine loads retail's scripts in.

---

## patch_lua

**Script, additive.** Appends Lua source to the end of a script the game ships.

The target is looked up by name in `scripts_vz` first, then `resident`, by a type-aware lookup (the
resident block mixes ~240 Lua chunks with thousands of other assets). The linker reads the target's
decompiled base source, appends the file, compiles the result once and splices the bytecode back into
the block it came from. The build refuses a target that is in neither block, and a target the corpus
has no decompiled source for, since there is nothing to append to. A target that is a custom level's own
script keeps its bytecode: the appends compile on their own and run at the end of its chunk
(`src/link.rs` `link_appends`).

In `qm link`, every installed Shipment's appends to one target are concatenated after the base
source in the set's load order (a Shipment's own appends keep their manifest order), each preceded by
a `-- [Quartermaster] appended by Shipment: <name>` comment, and compiled once. Any number of
`patch_lua` on one script compose; a [replace_lua](#replace_lua) of the same script conflicts with
them, because an append to source that has been replaced has nothing to attach to. While the set has
outfits, `qm link` refuses an append that adds its own `_tOutfits` row: the wardrobe and the character
map are generated by the link ([add_outfit](Kinds-Models-and-Textures#add_outfit)).

| field | required | meaning |
|---|---|---|
| `target` | yes | The shipped script to append to, by bare name (`wifpmcinterior`, `mrxpmc`). |
| `append` | yes | `src/`-relative `.lua` file whose text is appended. |

```yaml
- kind: patch_lua
  target: mrxpmc
  append: src/lua/mrxpmc_append.lua
```

**Lint:** `M0301` — `Event.Create` / `Event.CreatePersistent` called directly inside a function that
has `self`, instead of through `self:_CreateEvent`. `M0302` — a write to `_G.<name>`,
`_MODULES.<name>` or `_MODULES[...]` anywhere in the file, nested in a function or not (comments and
string literals are skipped). `M0303` — a literal `WifMissionData.tMissionData` row key that is not
`<Faction3><Con|Job><NN+>`. `M0315` (warning) — an `import` inside `pcall` / `xpcall`: an import of a
module no loaded WAD holds crashes the game natively, so the `pcall` protects nothing. At link time:
`M0209`, `M0314` ([import checks](#import-checks)).

**When:** any gameplay-script change that can be expressed as code added after the original — extra
functions, overriding a global function, extra table rows.

---

## add_script

**Script, additive.** Mints a whole Lua module the game can `import` / `dynamic_import` by name.

The source is compiled under `name` as chunk name and added as a script container, with its own
primary script ASET row (type id 35). Nothing is appended to any shipped script. Where it is minted
follows `load:` (`src/link.rs` `mints_in`): with no `load:`, or with `gameplay` in `load.in`, into the
`vz.wad` scripts block that carries `wifpmcinterior`; with `front_end` in `load.in`, into the
`shell.wad` scripts block that carries `shellbootstrap`, shipped in the shell patch. The build refuses a
`name` that a script of any of the link's blocks already carries (`refuse_taken`).

`name` is the string the engine hashes to find the module, so it is a bare module name with no
extension and no path, as retail's are (`mrxtaskcontract`, `pmccon001`). In `qm link` the set's
`add_script` modules are minted in load order. Two Shipments minting the same `name` conflict: the
name is a key across the installed set.

**When the module runs.** `import("<name>")` only binds a module whose body has already run. A body
runs when an executed script lists the module in its DEPS, when a literal by-name route queues it, or
when something `dynamic_import`s it. A library that nothing in the game imports declares `load:`.

| field | required | meaning |
|---|---|---|
| `name` | yes | Module name: what `import("<name>")`, `dynamic_import("<name>")` or a mission's `sModuleName` passes. |
| `source` | yes | `src/`-relative `.lua` file compiled as the module. |
| `exports` | no | Globals this module writes into `_G` on purpose — a library's public table, an engine callback it chains. Each is a bare Lua identifier (`Ess`, `OnStateChange`). Default: none. |
| `load` | no | A library: `{ when: <hook id>, in: [<session>, …] }`. At hook `when`, in each session of `in` (`gameplay`, `front_end`), qm's loader `dynamic_import`s the module and records it ready when the engine hands back its env. Without it, the module runs only when something that runs reaches it. |

`exports` exists for M0302: a write to `_G.<name>` or `_G.<name>.<field>` is accepted for a listed
`<name>`. Any other write to `_G`, and every write to `_MODULES`, stays an error. An entry that is not a
Lua identifier (`_G.Ess`, `Ess.Util`) is itself an M0302 error.

`load.when` is a hook id of `crates/mercs2_quartermaster/data/hooks.tsv`. The loaders' entry hooks are
`world.scripts_loaded` (gameplay, when the level's master script's chunk runs) and `shell.boot` (front
end). A library requested at an entry hook must be ready when its session's settle hook fires
(`world.begin` in gameplay, `shell.open` in the front end), or that hook fails naming it; a library the
engine cannot load fails naming its Shipment and module (`src/loader.rs`). Libraries of one hook load in
the set's load order, so a library loads after the libraries of the Shipments its Shipment `requires`.

```yaml
- kind: add_script
  name: qm_showcase
  source: src/lua/qm_showcase.lua

- kind: add_script
  name: ess
  source: src/lua/ess.lua
  exports: [Ess]
  load: { when: world.scripts_loaded, in: [gameplay] }
```

**Lint:** `M0197` — the name is `qm_modloader`, `qm_shell_modloader` or a module this Shipment's novel
shop behaviour mints; with the game, a name a script row of the game's own WADs carries (`vz.wad`,
and `shell.wad`, `Loading.wad` and the language WADs beside it; never a `-patch.wad`). `M0312` — `load.when`
names no hook of the catalogue, `load.in` is empty or lists a session twice, or lists a session the hook
does not fire in. `M0300` — the module is named by a `sModuleName = "<name>"` in this Shipment's Lua
(it registers as a mission) but its source does not `inherit("MrxTask…")`. `M0301`, `M0302`, `M0303`,
`M0315` as for [patch_lua](#patch_lua), on this file. At link time: `M0209`, `M0313`, `M0314`
([import checks](#import-checks)).

**When:** a mission class, a helper library other scripts import, any Lua that should exist as its own
module rather than as an append to someone else's.

---

## replace_lua

**Script, same-hash.** Replaces the bytecode of a script the game ships with your own, keeping its
name and asset hash, so every `import(<target>)` returns your module.

The source is compiled under the target's name and swapped into whichever of `scripts_vz` /
`resident` carries the target; the corpus base source is not used. The build refuses a target in
neither block.

The claim is exclusive on the script: two `replace_lua` of one target in an installed set conflict,
and so does a `replace_lua` beside any [patch_lua](#patch_lua) of the same target (`src/blast.rs`).
When the change can be written as an append, `patch_lua` is the kind that composes.

| field | required | meaning |
|---|---|---|
| `target` | yes | The shipped script to replace, by bare name. |
| `source` | yes | `src/`-relative `.lua` file that becomes the script's bytecode. |

```yaml
- kind: replace_lua
  target: mrxguihuddamageindicator
  source: src/lua/mrxguihuddamageindicator.lua
```

**Lint:** `M0301`, `M0302`, `M0303`, `M0315` as for [patch_lua](#patch_lua), on this file. At link time:
`M0209`, `M0314` ([import checks](#import-checks)).

**When:** a full rewrite of a shipped script whose structure cannot be wrapped by an append.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by family
- [Kinds-World](Kinds-World#activate_layer) — `activate_layer`, which also lands in Lua through the Quartermaster's mod loader
- [Kinds-UI-and-Movies](Kinds-UI-and-Movies#add_ui) — `add_ui`, whose registration runs from `qm_modloader`
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — building, `qm link`, and the exit-code contract
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
- [mercs2_luac](mercs2_luac) — the Lua 5.1 compiler the linker uses
