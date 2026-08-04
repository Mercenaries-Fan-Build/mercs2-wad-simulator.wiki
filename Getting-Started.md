# Getting Started

Your first fifteen minutes as a Mercenaries 2 mod author: get the tool, clone a
working example, check it, build it, and find the file it produces. No engine
internals, no reverse engineering — just the path from nothing to a loadable
overlay WAD.

If you want the format itself in depth, read [Shipment-Authoring](Shipment-Authoring)
next; for every kind of contribution you can make, [Contribution-Kinds](Contribution-Kinds);
for the CLI and how a multi-mod deploy composes, [Quartermaster-Workflow](Quartermaster-Workflow).

## What you are building

A **Shipment**: a mod package that is exactly two things — one `manifest.yaml`
(or `.json`/`.toml`) describing what it contributes, and a `src/` directory
holding the files it references. The tool that turns a Shipment into something the
game loads is the **Quartermaster**, `qm`.

The output is a single overlay WAD that mounts *on top of* the retail stack.
`data\vz.wad` and every other shipped file stays **byte-for-byte untouched** —
uninstalling is deleting the overlay. There is no base WAD to back up because
none is ever modified.

## 1. Get `qm`

Prebuilt `qm` binaries are attached to every release, so you do **not** need a
Rust toolchain to author mods. Grab `qm` (or `qm.exe`) from the latest release
and put it on your `PATH`. If you use the Modkit GUI, it manages its own local
copy of `qm` for you and you can skip this step.

Only if you want to build from source:

```bash
cargo build --release -p mercs2_quartermaster   # produces target/release/qm
```

Confirm it runs and see the full rule set — every check it enforces, and the
dangerous ones it does not yet:

```bash
qm rules
```

## 2. Clone the template

Do not hand-build the directory. The template ships a runnable `manifest.yaml`
with an example of every contribution kind, the `src/` layout, and a CI workflow
that runs `qm lint` on every push:

```bash
git clone https://github.com/Mercenaries-Fan-Build/mercs2-shipment-template my-mod
cd my-mod
```

The CI matters more than it looks. `qm lint` is **hermetic** — it needs only the
manifest text and `src/`, no game install and no network — which is exactly why a
public runner that will never have the retail WADs can still gate every push.

## 3. Lint it — no game install needed

```bash
qm lint
```

This is the check CI runs. The rules are numbered (`Mxxxx`), each with a one-line
title and a link to where the underlying engine trap is documented, because — to
say it once more — the engine reports no asset errors, it just hangs. A clean
lint is your first signal you have not walked into one of those traps.

Watch the **exit code**, never a printed count:

```
0  clean (warnings may still have printed)
1  findings at Error or above — including every hang-class rule
2  the command could not run at all (no manifest, bad usage)
```

## 4. Build the overlay

Building needs the retail WADs. `qm` discovers your install, or you point at it:

```bash
qm build --out build/
# or be explicit about the install:
qm build --out build/ --game "C:/GOG Games/The Saboteur"
```

If your mod touches Lua scripts, the builder also needs the decompiled Lua
corpus. Point at it directly with `--corpus DIR`, or at a reference bundle whose
`lua/` subtree is the corpus via `--workshop-data DIR` (or the
`MERCS2_WORKSHOP_DATA` environment variable). There is **no silent fallback** to
a build-machine path — a corpus is either named or the build fails loudly.

`qm build` lints first as a **gate** (a finding at Error or above stops the
build), lowers each contribution, assembles the WAD, and then re-reads the bytes
it just wrote and lints *those* too — catching defects the lowering itself might
introduce — all before the file reaches disk.

## 5. Where the output goes

```
build/<name>.wad
```

`<name>` is your Shipment's `shipment.name` slug. That one file is the whole mod:
mount it on top of the retail stack and it takes effect, leaving everything else
pristine. Code-layer kinds (an `.asi` and its companion files) also emit files
for the game folder, each recorded with its sha256 so the drop is reversible.

## One thing `qm build` deliberately does not finish: scripts

A single `qm build` produces an overlay that is valid **standalone**. But Lua is
special: scripts load from a *block*, not per file, so two script-touching mods
that each ship their own copy of that block would silently annihilate each other
(the WAD stack is last-mounted-wins). Reconciling all installed script-touching
mods into one WAD is a separate step, `qm link`, run at deploy time by the Modkit
/ [mercs2_smuggler](mercs2_smuggler) — not by you during authoring. The full
story is in [Quartermaster-Workflow](Quartermaster-Workflow#the-deploy-story).

## Next steps

- [Shipment-Authoring](Shipment-Authoring) — the manifest, field by field, and
  the `src/` rules the loader enforces
- [Contribution-Kinds](Contribution-Kinds) — every kind, with an example each
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm` in full, the exit-code
  contract, and how deploys compose several mods
- [mercs2_quartermaster](mercs2_quartermaster) — the crate behind `qm`
- [mercs2_workshop](mercs2_workshop) — the GUI that authors and builds Shipments
  for you
