# Shipment Authoring

A **Shipment** is a mod package for Mercenaries 2: a `manifest.yaml` describing what it
contributes, a `src/` directory holding the files it references, and nothing else. The
*Quartermaster* ([mercs2_quartermaster](mercs2_quartermaster)) is what turns one into an overlay
WAD the game will load — leaving `data\vz.wad` and every other retail file **byte-for-byte
untouched**.

That "leaving the base game pristine" property is the whole design. A Shipment never edits a
shipped file. Its output is one WAD mounted *on top of* the retail stack, plus — for the Code layer
— a handful of files dropped in the game folder, each recorded with its digest so the drop is
reversible. Uninstall is "delete the overlay". There is no base WAD to restore because none was
touched.

This page takes you from an empty directory to a built, linted overlay. For the exhaustive
per-kind reference see [Contribution-Kinds](Contribution-Kinds); for the CLI and the deploy story
see [Quartermaster-Workflow](Quartermaster-Workflow). If you are entirely new, start at
[Getting-Started](Getting-Started).

## Start from the template

Don't hand-build the directory. Clone the template repo — it ships a working `manifest.yaml`, the
`src/` layout, and a CI workflow that runs `qm lint` on every push:

```
github.com/Mercenaries-Fan-Build/mercs2-shipment-template
```

The CI matters more than it looks. `qm lint` is **hermetic** — manifest text plus `src/`, no game
install, no network — which is exactly why a public runner that will never have the retail WADs can
still gate every push. See [Quartermaster-Workflow](Quartermaster-Workflow#the-three-stages).

## The two files that make a Shipment

```
my-mod/
  manifest.yaml        # exactly one manifest.* — see below
  src/                 # every file a contribution references lives here
    obama.glb
    obama_diffuse.png
```

Two hermetic rules the loader enforces before anything else, both **loud by design** because a
silent mis-parse is the failure mode the format most wants to avoid:

- **Exactly one `manifest.*`.** `manifest.yaml`, `.yml`, `.json` and `.toml` are all accepted — one
  serde model reads all four identically — but *two* of them in one root is an error, never a quiet
  pick. An author editing `manifest.yaml` while the tool reads `manifest.json` is a mod where
  nothing they do has any effect.
- **Every source path stays under `src/` and inside the Shipment.** A path that is absolute
  (M0111), climbs out with `..`, or points outward through a symlink is refused. The Quartermaster
  copies these files; `../../secrets` must not be expressible. A file that exists but sits outside
  `src/` is reported separately (M0112) as a convention, not a safety breach.

## The manifest, top to bottom

```yaml
format: 1                         # schema version this manifest targets

shipment:
  name: obama-outfit              # slug: ^[a-z0-9]+(-[a-z0-9]+)*$, <=64 chars
  title: "Obama Outfit"           # optional, human-facing
  version: "1.0.0"
  authors: ["you"]
  description: "A custom skin for Chris."
  target: retail                  # retail | reimpl  (both is RESERVED, rejected)
  quartermaster: "0.4"            # optional: minimum qm that can build this
  license: MIT
  tags: [wardrobe]

load:                             # all optional — omit the whole block if empty
  after:  [some-other-mod]        # ordering hints, not hard deps
  before: []
  requires: []                    # hard deps: build FAILS if absent
  conflicts: []                   # names of Shipments this one refuses to coexist with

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

The schema version. A manifest declaring a version **newer** than the build understands is a loud
reject — the Quartermaster refuses to guess. An older version is accepted. Direction matters: the
gate is one-directional on purpose.

### `shipment`

Metadata. `name` is doing double duty and is the field to get right: it is the slug other Shipments
reference in `load`, **and** it becomes the output filename `build/<name>.wad`. So it is validated
as a strict slug (lowercase, digits, single hyphens, no leading/trailing hyphen) capped at 64
chars.

`target` is `retail` or `reimpl`. `both` parses — but only so the Quartermaster can reject it *by
name* with an explanation rather than a bare "unknown variant"; its split-vs-shared semantics are
undecided, so it is refused in v1.

### `load`

Composition metadata, all optional. `after`/`before` are ordering hints. `requires` are hard
dependencies — the build fails if one is absent — and can name either another Shipment or an
**external artifact pinned by sha256 digest** (so a Shipment can depend on a third-party `.asi`
published on a GitHub release without vendoring someone else's binary; the digest is what makes the
reference tamper-evident). `conflicts` names Shipments this one refuses to sit beside.

Note what you do **not** write here: cross-Shipment references that the Quartermaster can *compute*
from the contributions (the read-set) are inferred. `load` carries only what the tool cannot infer.

### `contributions`

One ordered, internally-tagged list — every entry has a `kind` tag, and cross-kind apply order
*within a Shipment* is preserved. This is the heart of the format and each kind is documented in
full in [Contribution-Kinds](Contribution-Kinds). The kinds span four layers:

| layer | kinds | what it touches |
|---|---|---|
| **Data** | `add_model`, `add_texture`, `add_sound`, `add_movie`, `replace_texture`, `edit_world`, `edit_stringdb`, `edit_state_machine` | WAD asset blocks |
| **Script** | `patch_lua`, `activate_layer` | Lua that loads from a block |
| **Data + Script** | `add_outfit`, `add_ui` | a composed pair |
| **Code** | `native_hook`, `place_file` | files in the game folder |
| **escape hatch** | `raw` | opaque bytes + a declared blast radius |

### Referencing existing assets: names beat hashes, but a hash is legal

Anywhere a contribution points at an asset the game already ships, you may write either a **name**
(`al_veh_boat_destroyer`, hashed for you) or a bare **`0xHHHHHHHH`** hash. Both are legal — the
base game itself ships hashes, so requiring names would forbid referring to assets the name table
does not cover. The linter *prefers* names (M0130 offers the name back when it can reverse one),
because a hash is one-way and a manifest full of them cannot be read or reviewed — but that is a
suggestion, not a gate.

One trap to respect: hashing the *string* `"0x56130E64"` yields a different hash than the value
`0x56130E64`. The format resolves this consistently everywhere, so you don't have to — just know
that `0x…` means *the hash*, and anything else means *hash this name for me*.

## Zero to a built WAD

From inside the Shipment directory:

```bash
# 1. Check it — no game install needed. This is what CI runs.
qm lint

# 2. See what is checked, what is known-but-unchecked, and where each trap is documented.
qm rules

# 3. Build the overlay. Needs the retail WADs; discovers the install, or pass --game.
qm build --out build/
```

`qm build` runs the linter as a **gate** first — a finding at Error or above stops the build, and
the gate is on the process exit code, never on a printed count, so a script that discards stdout
still cannot ship a broken Shipment. It then lowers each contribution, assembles one overlay WAD,
and — critically — **re-reads the bytes it just wrote and lints them again** before the file
reaches disk. That last stage is the only one that can catch a defect the *lowering* introduced
rather than one you wrote; both structural bugs this toolchain has ever shipped were invisible in
the manifest and plain in the emitted bytes.

Why the belt and braces? Mercenaries 2 does not report asset errors. It hangs on a loading screen.
A texture one page short of what it inflates to overruns the engine heap; an ASET row naming a LOD
block that is not in the WAD makes the streamer request something on the order of 549 GB — no
message, no log line, no crash dump. Every rule the linter enforces is one of those traps, reversed
out of the engine. See [mercs2_quartermaster](mercs2_quartermaster) for the full rationale.

## What `qm build` does *not* finish: scripts

A single `qm build` produces an overlay that is valid **standalone**. But Lua is special. Scripts
load from a *block*, not per-hash, so editing one script means re-emitting every script in that
block — and two script-touching Shipments each shipping their own copy of that block would silently
annihilate each other (the WAD stack is last-mounted-wins).

So a script-touching contribution (`patch_lua`, `add_outfit`, `add_ui`, `activate_layer`) is lowered
as a **declared mutation**, not a finished block. Reconciling those across *all installed
Shipments* into one WAD mounted last is a separate step — `qm link`, run at deploy time — described
in [Quartermaster-Workflow](Quartermaster-Workflow#the-deploy-story). You author against `qm lint`
and `qm build`; the deploy tool ([mercs2_smuggler](mercs2_smuggler) / Modkit) handles the link.

## Where a Shipment goes to be built for real

The Workshop ([mercs2_workshop](mercs2_workshop)) is the GUI over this format — it authors the
manifest, previews conforms, and shells out to the Quartermaster. The simulator
([wad_simulator](wad_simulator)) and builder ([wad_builder](wad_builder)) are the WAD-level tools
underneath. But the format itself is owned here, in [mercs2_quartermaster](mercs2_quartermaster):
neither the Workshop nor Modkit owns it, and both are clients.

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, its fields, an example, and when to use it
- [Quartermaster-Workflow](Quartermaster-Workflow) — the `qm` CLI, exit codes, and deploy
- [mercs2_quartermaster](mercs2_quartermaster) — the crate: the linter, the builder, the format
- [Getting-Started](Getting-Started) · [Home](Home)
