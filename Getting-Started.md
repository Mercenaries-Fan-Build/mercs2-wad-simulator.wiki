# Getting Started

Your first fifteen minutes as a Mercenaries 2 mod author: get the tool, clone a
working example, check it, build it, and find the files it produces. No engine
internals, no reverse engineering — just the path from nothing to a loadable
overlay WAD.

If you want the format itself in depth, read [Shipment-Authoring](Shipment-Authoring)
next; for every kind of contribution you can make, [Contribution-Kinds](Contribution-Kinds);
for the CLI and how a multi-mod deploy composes, [Quartermaster-Workflow](Quartermaster-Workflow).

## What you are building

A **Shipment**: a mod package that is exactly two things — one `manifest.yaml`
(or `.yml` / `.json` / `.toml`) describing what it contributes, and a `src/`
directory holding the files it references. The tool that turns a Shipment into
something the game loads is the **Quartermaster**, `qm`.

The main output is a single overlay WAD that mounts *on top of* the retail stack.
`data\vz.wad` and every other shipped file stays **byte-for-byte untouched** —
uninstalling is deleting the overlay. There is no base WAD to back up because
none is ever modified.

## 1. Get `qm`

Prebuilt `qm` binaries are attached to every release of
[mercs2-wad-simulator](https://github.com/Mercenaries-Fan-Build/mercs2-wad-simulator/releases),
so you do **not** need a Rust toolchain to author mods. Take the asset for your
platform — `qm-windows-x86_64.exe`, `qm-windows-arm64.exe`, `qm-linux-x86_64`,
`qm-linux-arm64`, `qm-macos-arm64` or `qm-macos-x86_64` — rename it to `qm` (or
`qm.exe`) and put it on your `PATH`. `qm` is published for 64-bit hosts only. If you
use the Modkit GUI, it installs and updates its own copy of `qm` and you can skip
this step.

To build from source instead:

```bash
cargo build --release -p mercs2_quartermaster --bin qm   # produces target/release/qm
```

Confirm it runs, and list what it knows:

```bash
qm --version
qm kinds    # the contribution kinds this qm lists
qm rules    # every rule: what is checked, what is known-but-unchecked, and where each is documented
```

## 2. Clone the template

Do not hand-build the directory. The
[Shipment template](https://github.com/Mercenaries-Fan-Build/mercs2-shipment-template)
ships a root Shipment that replaces Mattias's skin texture and adds an outfit, an
`examples/` folder with a runnable Shipment per capability (including ones that
fail lint on purpose), and a GitHub Actions workflow that runs `qm lint` on every
push:

```bash
git clone https://github.com/Mercenaries-Fan-Build/mercs2-shipment-template my-mod
cd my-mod
```

The first line of a manifest that matters is `format:`. `qm` reads exactly one
manifest format, `2`, and refuses anything else with exit 2:

```
error: …: manifest declares format 1, but the only manifest format is 2 — refusing to guess. Write `format: 2`.
```

The template's `manifest.yaml` declares `format: 2`. Its lint workflow,
`.github/workflows/lint.yml`, pins the `qm` release it checks against in
`QM_VERSION` and verifies the downloaded `qm-linux-x86_64` against the sha256
GitHub records for that release asset; set `QM_VERSION` to the release you use.

The CI matters more than it looks. `qm lint` is **hermetic** — it needs only the
manifest text and the Shipment directory, no game install and no network — which
is exactly why a public runner that will never have the retail WADs can still gate
every push.

## 3. Lint it — no game install needed

```bash
qm lint            # the Shipment directory defaults to .
qm lint ./my-mod   # or name it
```

This is the check CI runs. The rules are numbered (`Mxxxx`), and each finding
carries a link to where the underlying engine trap is documented, because the
engine reports no asset errors — it hangs on a loading screen. A clean lint is your
first signal you have not walked into one of those traps.

Useful options: `--report FILE` also writes the findings as JSON;
`--with-game` (plus `--game DIR`) adds the rules that need the retail WADs.

Watch the **exit code**, never a printed count:

```
0  clean (warnings may still have printed)
1  findings at Error or above — including every hang-class rule
2  the command could not run at all (no manifest, no game stack, bad usage)
```

## 4. Build the overlay

Building needs the retail WADs. `qm` discovers your install, or you point at it
with `--game`, which takes `vz.wad`, the install root, or its `data` folder:

```bash
qm build
# or be explicit:
qm build . --out build --game "<your install folder>"
```

If your mod touches Lua scripts, the builder also needs the decompiled Lua
corpus. Point at it directly with `--corpus DIR`, or at a reference bundle whose
`lua/` subtree is the corpus via `--workshop-data DIR` (or the
`MERCS2_WORKSHOP_DATA` environment variable); the bundle is
`mercs2-workshop-data.zip` on the same release page. A corpus path that is given
but unusable stops the build with exit 2. Shader kinds (`add_shader`,
`replace_shader`) additionally need `--original-data DIR`, the folder holding the
game's original `shader3.bin` and `shader3Low.bin`.

`qm build` lints first as a **gate** (a finding at Error or above stops the
build with exit 1), lowers each contribution, assembles the WAD, and checks the
assembled bytes again before writing them — a WAD that would hang the game never
reaches the disk.

## 5. Where the output goes

The output directory is `--out`, or `<shipment>/_build` by default:

```
_build/<name>.wad          the overlay
_build/<name>.wad.sha256   its digest
_build/placement.json      what goes where, each file with its sha256
_build/build.log           the build's log
```

`<name>` is your Shipment's `shipment.name`. For most Shipments the overlay is the
whole mod: mount it on top of the retail stack and it takes effect, leaving
everything else pristine. Some kinds write more: code-layer kinds (`native_hook`,
`place_file`, `add_runtime_dll`) write their files into the output directory at the
same relative path they take in the game folder, `add_language` writes
`data/<language>.wad`, `add_level` writes `data/<level>-patch.wad` (mounted above a
copy of `vz.wad` the deploy step makes), and content aimed at `shell.wad` or a
language WAD goes into patch WADs (`<name>.shell-patch.wad`,
`language_patch/<language>.wad`) for the deploy step to merge. Every one of them is
recorded in `placement.json` with its sha256, which is what lets a deploy be undone.

## One thing `qm build` deliberately does not finish: the installed set

A single `qm build` produces an overlay that is valid **standalone**. But Lua is
special: scripts load from a *block*, not per file, so two script-touching mods
that each ship their own copy of that block would silently annihilate each other
(the WAD stack is last-mounted-wins). The same holds for string tables, sound
banks, effects and the wardrobe. Reconciling every installed Shipment into one
WAD, mounted last, is a separate step — `qm preflight` over the installed set,
then `qm link` — run by the deploy step that installs Shipments, not by you
during authoring. `qm link` is also where qm's lifecycle hooks are spliced onto
the game's scripts and where an `add_script` library's `load:` takes effect.
The full story is in [Quartermaster-Workflow](Quartermaster-Workflow#the-deploy-story).

## Next steps

- [Shipment-Authoring](Shipment-Authoring) — the manifest, field by field, and
  the `src/` rules the loader enforces
- [Contribution-Kinds](Contribution-Kinds) — every kind, grouped by layer and by
  goal, with a page per family
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm` in full, the exit-code
  contract, and how deploys compose several mods
- [mercs2_quartermaster](mercs2_quartermaster) — the crate behind `qm`
- [mercs2_workshop](mercs2_workshop) — the GUI that browses the game's assets and
  authors Shipments
