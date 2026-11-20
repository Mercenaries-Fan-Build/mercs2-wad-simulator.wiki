# Shipment Authoring

A **Shipment** is a mod package for Mercenaries 2: a `manifest.yaml` describing what it contributes,
a `src/` directory holding the files it references, and nothing else. The *Quartermaster*
([mercs2_quartermaster](mercs2_quartermaster)) turns one into an overlay WAD the game will load —
leaving `data\vz.wad` and every other retail file **byte-for-byte untouched**.

That property is the whole design. A Shipment never edits a shipped file. Its output is an overlay WAD
mounted *on top of* the retail stack, plus — for the Code layer and a few Data kinds — files a deploy
step places, each recorded with its sha256 in `placement.json` so the drop is reversible. Uninstall is
"remove what the record says was placed".

This page takes you from an empty directory to a built, linted overlay. For every kind see
[Contribution-Kinds](Contribution-Kinds); for the CLI and the deploy story see
[Quartermaster-Workflow](Quartermaster-Workflow). If you are entirely new, start at
[Getting-Started](Getting-Started).

## Start from the template

Don't hand-build the directory. Clone the template repo — it ships a working `manifest.yaml`, the
`src/` layout, and a CI workflow that runs `qm lint` on every push:

```
github.com/Mercenaries-Fan-Build/mercs2-shipment-template
```

`qm lint` is **hermetic** — manifest text plus `src/`, no game install, no network — which is why a
public runner that will never have the retail WADs can still gate every push.

## The two things that make a Shipment

```
my-mod/
  manifest.yaml        # exactly one manifest.* — see below
  src/                 # every file a contribution references lives here
    obama.glb
    obama_diffuse.png
  _build/              # qm build's default output directory (gitignore it)
```

Two rules the loader enforces before anything else, both loud by design because a silent mis-parse
is the failure mode the format most wants to avoid:

- **Exactly one `manifest.*`.** `manifest.yaml`, `.yml`, `.json` and `.toml` are all accepted — one
  serde model reads all four identically — but *two* of them in one root is an error, never a quiet
  pick. An author editing `manifest.yaml` while the tool reads `manifest.json` is a mod where nothing
  they do has any effect.
- **Every source path stays under `src/` and inside the Shipment.** A missing file is M0110. A path
  that leaves the Shipment root — absolute, climbing out with `..`, or pointing outward through a
  symlink — is M0111. A file that exists but sits outside `src/` is M0112.

## The manifest, top to bottom

Every level of the manifest rejects a field it does not know, so a typo is a parse error naming the
field rather than a setting that silently does nothing.

```yaml
format: 2                         # the one manifest format

shipment:
  name: obama-outfit              # slug: ^[a-z0-9]+(-[a-z0-9]+)*$, <= 64 chars
  title: "Obama Outfit"           # optional, human-facing
  version: 1.0.0                  # semver, MAJOR.MINOR.PATCH
  authors: ["you"]                # optional
  description: "A custom skin for Chris."   # optional
  target: retail                  # retail | reimpl
  quartermaster: ">=7.0.0"        # optional: the qm versions that can build this (a semver range)
  license: MIT                    # optional
  homepage: https://example.org   # optional
  tags: [wardrobe]                # optional

supersedes:                       # optional: legacy files this Shipment replaces
  - { dest: on_load, file: 1_ObamaSkin.lua }

load:                             # optional — omit the whole block if empty
  requires:                       # hard dependencies; also the only ordering source
    - m2-sdk                                   # a Shipment, any version
    - { shipment: lua-bridge, version: "^1.0.0" }   # a Shipment within a semver range
    - { capability: shader-registry }          # any Shipment that provides the token
  conflicts:                      # Shipments this one cannot be installed beside
    - old-obama-skin                           # by name
    - { shipment: other-skin, version: "<2" }  # by name within a range
  provides: [obama-skin]          # capability tokens this Shipment provides

contributions:                    # the ordered list of what this Shipment does
  - kind: add_outfit
    name: obama
    slug: Obama
    display: "Obama"
    wearer: chris
    model: src/obama.glb
    retarget:
      from: mixamo
    textures:
      diffuse: src/obama_diffuse.png
```

### `format`

`2` is the only manifest format. Any other value — older (including `1`) or newer — is refused with
"refusing to guess. Write `format: 2`." A field this build does not understand would be a field it
silently drops.

### `shipment`

Metadata. `name` is the field to get right: it is the name other Shipments reference in `load`, **and**
it becomes the output filename `_build/<name>.wad`. It must be a slug (lowercase letters, digits,
single hyphens, no leading or trailing hyphen) of at most 64 characters, and it must not be a
**reserved name** — `pmc_bb`, `cruise`, `dxwrapper` or `binkw32`, compared case-insensitively (M0211),
because those are DLLs no Shipment may ship.

Every rule in this section (M0211, M0172, M0173, the slug, `format`, an unknown field, a removed
kind) is **manifest validation**: a manifest that fails it makes `qm lint` exit `2` with the reason
and no finding code, while `qm manifest-info` prints the code.

`version` must parse as a semver version. `quartermaster`, when present, is a semver range the
running `qm` must satisfy: a range that does not parse is M0172, and a `qm` outside it is M0210 in the
load plan.

`target` is `retail` (the shipped game) or `reimpl` (the fan-build engine). `both` parses only so it
can be rejected by name: "target: both is reserved and rejected in v1 … Use `retail` or `reimpl`."

### `supersedes`

A top-level list of legacy files this Shipment replaces — typically a mod's old loose-file install.
`dest` is one of the [place_file](Kinds-Code-and-Runtime#place_file) destination names (`game_root`,
`scripts`, `plugins`, `update`, `on_boot`, `on_load`, `on_key`) and `file` a single filename. While any
of them is still in the game folder (matched case-insensitively), `qm build` refuses and
`qm preflight` / `qm link` report **M0208**. qm never deletes the file. The check runs against the
game folder `--game` names (or the discovered install), the parent of the `data` directory holding
`vz.wad`.

### `load`

Composition metadata, all optional. Cross-Shipment references the Quartermaster can *compute* from
the contributions (the read-set) are inferred; `load` carries only what it cannot infer.

**`requires`** — hard dependencies. Three forms:

| form | satisfied by |
|---|---|
| `name` | the Shipment called `name`, any version |
| `{ shipment: name, version: "<range>" }` | that Shipment, at a version inside the range |
| `{ capability: token }` | any Shipment in the set that `provides` the token |

`qm preflight` and `qm link` check the whole installed set: a requirement with no provider, or a
provider outside the range, is **M0204**; two Shipments with one name are **M0203**. A requirement
also orders the load — a Shipment loads after the Shipments it requires — and a cycle is **M0174**.
A Shipment naming itself in `requires` or `conflicts` is **M0173**.

Ranges are semver ranges in Cargo's grammar; one that does not parse is **M0172**. Mind the caret on
a `0.x` version: `^0.6` means `>=0.6.0, <0.7.0`. Write `">=0.6, <1"` for "any 0.x from 0.6".
`qm check-range --report FILE -- RANGE...` checks ranges with exactly the parser the manifest uses.

`{ name, version }` is not a requirement form; validation names the replacement, `{ shipment: <name>,
version: <range> }`. There is no URL or digest form: a plugin you depend on is required as the
Shipment that ships it, never fetched or vendored.

**`conflicts`** — Shipments this one refuses to sit beside, by name or by `{ shipment, version }`. An
installed match is **M0206**.

**`provides`** — capability tokens, free-form strings (conventionally lowercase-kebab). Several
Shipments may provide one token, and a consumer requiring it is satisfied by any of them. The one
token the Quartermaster itself checks for is `shader-registry`: a Shipment with an
[add_shader](Kinds-Shaders-and-FX#add_shader) must require it (**M0231**), and the m2-sdk Shipment
([mercs2_mod_runtime](mercs2_mod_runtime)) provides it.

There is no `after` / `before`: the load order comes from `requires`, with the installer's request
order breaking ties.

### `contributions`

One ordered, internally-tagged list — every entry has a `kind` tag, and cross-kind apply order within
a Shipment is preserved. The kinds span the Data, Script and Code layers plus `raw`; each is indexed,
by layer and by goal, on [Contribution-Kinds](Contribution-Kinds). `qm kinds` prints the installed
`qm`'s `Contribution::ALL_KINDS`. A manifest naming a removed kind (`add_ai_squad_template`,
`add_schema`) fails to parse with the reason it was removed.

### Referencing existing assets: names beat hashes, but a hash is legal

Anywhere a contribution points at an asset the game already ships, you may write either a **name**
(`al_veh_boat_destroyer`, hashed for you) or a bare **`0xHHHHHHHH`** hash. Both are legal — the base
game itself ships hashes, so requiring names would forbid referring to assets the name table does not
cover. The linter *prefers* names (M0130 offers the name back when it can reverse one, in
`replace_texture.target`, `edit_state_machine.target`, a `donor`, `raw.touches`, and the bank, cue,
wavebank and line of a sound override), because a hash
is one-way and a manifest full of them cannot be reviewed — but that is a suggestion, not a gate.

Quote a hash in YAML: unquoted, `0x6F84F6A3` is read as an integer and the manifest fails with
`invalid type: integer …, expected a string`. And note that hashing the *string* `"0x56130E64"`
yields a different hash than the value `0x56130E64`; the format resolves `0x…` as *the hash*
everywhere, and anything else as *hash this name for me*.

## Zero to a built WAD

From inside the Shipment directory:

```bash
# 1. Check it — no game install needed. This is what CI runs.
qm lint

# 2. See what is checked, what is known-but-unchecked, and where each trap is documented.
qm rules

# 3. Build the overlay. Needs the retail WADs; discovers the install, or pass --game.
qm build --corpus path/to/corpus/lua      # --corpus only when the Shipment touches a script
```

`qm build` runs the linter as a **gate** first — a finding at Error or above stops the build, and the
gate is the process exit code, never a printed count, so a script that discards stdout still cannot
ship a broken Shipment. It then lowers each contribution, assembles the overlay, and **re-reads the
bytes it assembled and checks them again** (the artifact rules) before the file reaches disk. That last
stage is the only one that can catch a defect the *lowering* introduced rather than one you wrote.

Why the belt and braces? Mercenaries 2 does not report asset errors. It hangs on a loading screen. A
texture one page short of what it inflates to overruns the engine heap; an ASET row naming a LOD block
that is not in the WAD makes the streamer request something on the order of 549 GB — no message, no
log line, no crash dump. See [mercs2_quartermaster](mercs2_quartermaster) for the full rationale.

### What lands in `_build/`

| file | when |
|---|---|
| `<name>.wad` and `<name>.wad.sha256` | the overlay, when any contribution lowers to WAD content |
| `<name>.shell-patch.wad` | blocks for the front end (`shell.wad`), e.g. a front-end sound loader |
| `language_patch/<language>.wad` | blocks for a language's patch WAD, e.g. a `vo_*` bank override |
| `data/<name>.wad` | the base WAD an [add_language](Kinds-Strings-and-Language#add_language) adds |
| `data/<name>-patch.wad` | an `add_level` level, compiled from its `level_asset` rows; it mounts above `data/<name>.wad`, a copy of `vz.wad` the deploy step makes |
| `scripts/…`, `plugins/…`, … | Code-layer files, at the same relative path they take in the game folder |
| `DLC/<name>/Data/Audios/<file>` | an `add_level` level's streams, in the level's own folder |
| `data/shader3.bin`, `data/shader3Low.bin` | the shader stores with this Shipment's edits, from `--original-data` |
| `<name>.shaders.h` | the registration tables an [add_shader](Kinds-Shaders-and-FX#add_shader) Shipment's ASI hands `m2-sdk.dll` |
| `placement.json` | always: every output, its size and sha256, and where a deploy step puts it |
| `build.log` | always: what the build did |

`placement.json` (format 2) gives each output a `destination.kind`: `overlay`, `game_folder`,
`data_wad`, `language_patch`, `shell_patch`, `level_patch`, `stream_copy` or `data_file`. It is
written even when nothing was produced (`"placements": []`), so "produced nothing" is distinguishable
from "never ran". The destination kinds and what a deploy step does with each are tabled in
`docs/modding/manifest_format.md` (parent repo), §`placement.json`.

## What `qm build` leaves to `qm link`

A single `qm build` produces outputs that are valid **standalone**. Several things in the game load
from one shared block or table, so each Shipment's build carries a whole copy of it — and installed
together, the last mounted copy would silently drop the others' changes:

- **Scripts.** Scripts load from a *block*, not per hash. A script-touching contribution (`patch_lua`,
  `add_script`, `replace_lua`, `add_outfit`, `add_ui`, `activate_layer`, `add_shop_item`, and the
  sound kinds' loaders) is lowered as a declared mutation, and the build links only this Shipment's
  mutations into its copy of the block.
- **The wardrobe.** `add_outfit` appends no row: the link generates each hero's wardrobe list and the
  player script's character map from every installed outfit, in load order.
- **String tables** edited by `edit_stringdb`, `add_stringdb_keys`, `replace_stringdb_text`.
- **Sound banks** a `replace_sound_cue` targets or a `replace_sound_wave` reaches.
- **Effects, templates and sprites** — the effects block, the `worldentity`, the `fxdict` and the
  `vfx` atlas.
- **Shader stores**.
- **Level patches** — an `add_level` level's `data/<name>-patch.wad`, which the link rebuilds with the
  set's scripts linked in.

Reconciling those across *all installed Shipments* is `qm link`, run at deploy over the whole set: it
computes the load plan, refuses the set if the plan is not ok, splices qm's lifecycle hooks onto the
game's scripts with the loader that loads each `add_script` library at the hook its `load:` names,
runs the import checks, and writes one link
WAD mounted last (`zz-quartermaster-link.wad`) whose blocks supersede the per-Shipment copies. You
author against `qm lint` and `qm build`; the deploy step (Modkit) runs `qm preflight` and `qm link`.
See [Quartermaster-Workflow](Quartermaster-Workflow#the-deploy-story).

## Where a Shipment goes to be built for real

The Workshop ([mercs2_workshop](mercs2_workshop)) is a GUI over this format — its Quartermaster dock
authors manifests and builds through this crate. The simulator ([wad_simulator](wad_simulator)) and
builder ([wad_builder](wad_builder)) are the WAD-level tools underneath. The format itself is owned by
[mercs2_quartermaster](mercs2_quartermaster): neither the Workshop nor Modkit owns it, and both are
clients.

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer and by goal
- [Quartermaster-Workflow](Quartermaster-Workflow) — the `qm` CLI, exit codes, and deploy
- [mercs2_quartermaster](mercs2_quartermaster) — the crate: the linter, the builder, the format
- [mercs2_mod_runtime](mercs2_mod_runtime) — `m2-sdk.dll`, the runtime a native-code Shipment requires
- [Getting-Started](Getting-Started) · [Home](Home)
