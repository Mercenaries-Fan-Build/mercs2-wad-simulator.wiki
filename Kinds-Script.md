# Script kinds

The three kinds that change the game's Lua: append to a shipped script, mint a new module, or
replace a shipped script's bytecode outright. None of them ships a finished scripts block of its own
making: each is a declared change that the Quartermaster's linker applies to the game's scripts
blocks, once for a Shipment's own build and again across the whole installed set by `qm link`, so
script mods compose instead of the last-mounted overlay erasing the others. Every kind is listed in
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

---

## patch_lua

**Script, additive.** Appends Lua source to the end of a script the game ships.

The target is looked up by name in `scripts_vz` first, then `resident`, by a type-aware lookup (the
resident block mixes ~240 Lua chunks with thousands of other assets). The linker reads the target's
decompiled base source, appends the file, compiles the result once and splices the bytecode back into
the block it came from. The build refuses a target that is in neither block, and a target the corpus
has no decompiled source for, since there is nothing to append to.

In `qm link`, every installed Shipment's appends to one target are concatenated after the base
source in the set's load order (a Shipment's own appends keep their manifest order), each preceded by
a `-- [Quartermaster] appended by Shipment: <name>` comment, and compiled once. Any number of
`patch_lua` on one script compose; a [replace_lua](#replace_lua) of the same script conflicts with
them, because an append to source that has been replaced has nothing to attach to.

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
`<Faction3><Con|Job><NN+>`. `M0209` (build log and `qm link` load plan, warning) — a literal
`import("x")` that no script in the linked blocks, no `add_script` in the set and no Quartermaster
module provides.

**When:** any gameplay-script change that can be expressed as code added after the original — new
functions, overriding a global function, extra table rows.

---

## add_script

**Script, additive.** Mints a whole new Lua module the game can `import` / `dynamic_import` by name.

The source is compiled under `name` as chunk name and added as a new script container, with its own
primary script ASET row (type id 35), to the scripts block that carries `wifpmcinterior`. The
container's `DEPS` list is derived from the compiled chunk: one entry per literal `import` /
`inherit`. Nothing is appended to any shipped script. The build refuses a `name` that already names a
container in that block ("use replace_lua to edit it").

`name` is the string the engine hashes to find the module, so it is a bare module name with no
extension and no path, as retail's are (`mrxtaskcontract`, `pmccon001`). In `qm link` the set's
`add_script` modules are minted in load order. Two Shipments minting the same `name` conflict: the
name is a key across the installed set.

| field | required | meaning |
|---|---|---|
| `name` | yes | Module name: what `import("<name>")`, `dynamic_import("<name>")` or a mission's `sModuleName` passes. |
| `source` | yes | `src/`-relative `.lua` file compiled as the module. |
| `exports` | no | Globals this module writes into `_G` on purpose — a library's public table, an engine callback it chains. Each is a bare Lua identifier (`Ess`, `OnStateChange`). Default: none. |

`exports` exists for M0302: a write to `_G.<name>` or `_G.<name>.<field>` is accepted
for a listed `<name>`. Any other write to `_G`, and every write to `_MODULES`, stays an error. An
entry that is not a Lua identifier (`_G.Ess`, `Ess.Util`) is itself an M0302 error.

```yaml
- kind: add_script
  name: qm_showcase
  source: src/lua/qm_showcase.lua

- kind: add_script
  name: ess
  source: src/lua/ess.lua
  exports: [Ess]
```

**Lint:** `M0300` — the module is named by a `sModuleName = "<name>"` in this Shipment's Lua (it
registers as a mission) but its source does not `inherit("MrxTask…")`. `M0301`, `M0302`, `M0303` as
for [patch_lua](#patch_lua), on this file. `M0209` as for patch_lua.

**When:** a new mission class, a helper library other scripts import, any Lua that should exist as
its own module rather than as an append to someone else's.

---

## replace_lua

**Script, same-hash.** Replaces the bytecode of a script the game ships with your own, keeping its
name and asset hash, so every `import(<target>)` returns your module.

The source is compiled under the target's name and swapped into whichever of `scripts_vz` /
`resident` carries the target; the corpus base source is not used. The build refuses a target in
neither block.

The claim is exclusive on the script: two `replace_lua` of one target in an installed set conflict,
and so does a `replace_lua` beside any [patch_lua](#patch_lua) of the same target. When the change
can be written as an append, `patch_lua` is the kind that composes.

| field | required | meaning |
|---|---|---|
| `target` | yes | The shipped script to replace, by bare name. |
| `source` | yes | `src/`-relative `.lua` file that becomes the script's new bytecode. |

```yaml
- kind: replace_lua
  target: mrxguihuddamageindicator
  source: src/lua/mrxguihuddamageindicator.lua
```

**Lint:** `M0301`, `M0302`, `M0303` as for [patch_lua](#patch_lua), on this file. `M0209` as for
patch_lua.

**When:** a full rewrite of a shipped script whose structure cannot be wrapped by an append.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by family
- [Kinds-World](Kinds-World#activate_layer) — `activate_layer`, which also lands in Lua through the Quartermaster's mod loader
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — building, `qm link`, and the exit-code contract
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
- [mercs2_luac](mercs2_luac) — the Lua 5.1 compiler the linker uses
