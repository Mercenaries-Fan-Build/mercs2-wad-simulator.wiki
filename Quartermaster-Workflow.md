# Quartermaster Workflow

`qm` is the Quartermaster CLI — it reads a Shipment (a `manifest.*` plus `src/`) and either checks
it or turns it into an overlay WAD. This page is the workflow: the four subcommands, the exit-code
contract, and how a deploy composes several Shipments without them clobbering each other. For the
format itself see [Shipment-Authoring](Shipment-Authoring) and
[Contribution-Kinds](Contribution-Kinds); for the crate internals see
[mercs2_quartermaster](mercs2_quartermaster).

Prebuilt `qm` binaries are attached to each release, so none of this needs a Rust toolchain. Modkit
manages the local copy.

## The subcommands

```
qm lint  [DIR]                     check a Shipment — no game install needed
qm build [DIR] --out DIR           lower it into an overlay WAD
qm link  DIR... --out DIR          link several installed Shipments' Lua into one WAD
qm rules                           what is checked, what is not, and where each is documented
```

Plus two extractors that produce editable baselines for the kinds that need one:
`qm extract-states <target>` (for [edit_state_machine](Contribution-Kinds#edit_state_machine)) and
`qm extract-world <layer>` (for [edit_world](Contribution-Kinds#edit_world)).

### `qm lint`

Checks a Shipment. **Hermetic** — manifest text plus the `src/` directory, no game install, no
network. That property is the whole point: a public CI runner, which will never have the retail
WADs, can gate every push.

```bash
qm lint                 # lints the current directory
qm lint path/to/mod
```

The rules are numbered (`Mxxxx`), each carrying a one-line title and a link to where the trap is
documented — because Mercenaries 2 reports no asset errors, it just hangs on a loading screen, and
every rule is one of those silent traps reversed out of the engine. Run `qm rules` to see the whole
set.

If a name table is available, `qm lint` also runs M0130 (offer the name behind a bare hash). If it
can't find one it *says so* rather than quietly running a rule short — a linter that silently omits
a check reads as a clean bill of health, which is worse than no linter. Pass `--names <file>` to
point at one, or `--with-game [--game DIR]` to additionally run the rules that need the retail WADs.

### `qm build`

Lints as a gate, lowers each contribution, assembles one overlay WAD, then **re-reads the bytes it
just wrote and lints those too** before the file reaches disk.

```bash
qm build --out build/
qm build path/to/mod --game "C:/GOG Games/Mercenaries 2" --out build/
```

Needs the retail WADs (discovered from the host, or `--game DIR`). Script-touching contributions
additionally need the decompiled Lua corpus — pass `--corpus DIR`, or `--workshop-data DIR` /
`$MERCS2_WORKSHOP_DATA` pointing at a reference bundle whose `lua/` subtree is the corpus (as
[mercs2_workshop](mercs2_workshop) `--pack-data` ships it). There is **no silent fallback** to a
build-machine path: a corpus is either named explicitly or found in a named bundle, and anything
else fails loudly — the old "guess the author's checkout" fallback worked in dev and left every
released `qm` unable to link.

The output is one overlay WAD, `build/<name>.wad`, that mounts on top of the retail stack and leaves
every shipped file untouched. Code-layer kinds also emit files for the game folder, each recorded
with its sha256 so the drop is reversible.

Almost every kind lowers end-to-end. The exception is
[edit_state_machine](Contribution-Kinds#edit_state_machine), which returns `Unsupported` **with the
reason** — a dropped contribution would produce a WAD that looks fine and does nothing, so it
refuses loudly instead.

### `qm link`

```bash
qm link mod-a/ mod-b/ mod-c/ --out link-build/ --corpus DIR
```

Composes the installed set's declared script mutations into **one WAD mounted last**. This is the
step `qm build` deliberately does *not* do. Lua scripts load from a *block*, not per-hash, so
editing one script means re-emitting every script in that block — and two script-touching Shipments
that each shipped their own copy of that block would silently annihilate each other, because the WAD
stack is last-mounted-wins. So each Shipment's `qm build` overlay is valid only *standalone*;
reconciling them is `qm link`'s job.

What it does across the whole set:

- Computes a **deterministic load order** — an alphabetical base (so saved costume positions stay
  stable across reinstalls, since `_tOutfits` persists a *position* not a name) that `load.after` /
  `load.before` constrain. A cyclic constraint is a named error, not a silent pick. The order is
  reported, not just used.
- Merges each Shipment's declared appends onto the base script, compiles once, and re-emits only the
  touched blocks — carrying an ASET row for **every** entry copied from the base WAD (an asset in a
  block with no row is a silent hang).
- Reports **cross-Shipment conflicts** — two Shipments claiming a target no load order resolves. The
  merged WAD still emits (it just doesn't carry what one Shipment intended); the conflicts are
  surfaced and make the exit code non-zero so CI notices.

An install where no Shipment touches a script needs no link WAD, and none is emitted — a file deploy
would otherwise have to reason about for nothing.

### `qm rules`

Prints every rule in four groups: hermetic (run by `qm lint`), needs-the-WADs (run by
`qm lint --with-game` and always during `qm build`), artifact checks (run against the WAD the
builder emits, before it hits disk), and — deliberately — **known-but-not-yet-checked**, which can
still hang the game. Listing the last group is a design choice: a linter that hides its most
dangerous gaps reads as a clean bill of health.

## The exit-code contract

Every subcommand gates on the **exit code, never on a printed count** — a caller that discards
stdout must still be unable to ship a broken Shipment.

```
0  clean (warnings may have been printed)
1  findings at Error or above — including every HANG-class rule
2  the command could not run at all (no manifest, no game stack, bad usage)
```

`1` and `2` are distinct on purpose. CI needs to tell "this Shipment is wrong" from "this runner has
no game install"; collapsed into one nonzero code, a misconfigured runner would read as a failing
mod. So `qm lint` in template CI (no WADs) exits `0` or `1` on the Shipment's merits, while a
missing game stack during `qm build` is a clean `2`. Findings print worst-first to stderr, keeping
`qm build` stdout pipeable.

## The three stages

The checks split by what they need, so the hermetic set can run where the WADs never will:

| stage | inputs | where it runs |
|---|---|---|
| `lint` | manifest text + `src/` | anywhere, including CI |
| game checks | + the retail WADs | the author's machine, and every `qm build` |
| artifact checks | + the WAD just assembled | after lowering, before the write |

The artifact stage is the only one that can catch a defect the *lowering* introduced rather than one
the author wrote — and it runs *before* the file is written, so a WAD that would hang the game never
reaches disk where its mere presence would read as success. Both structural bugs this toolchain has
ever shipped were invisible in the manifest and plain in the emitted bytes.

## The deploy story

Authoring is `qm lint` (in CI) and `qm build` (on your machine). **Deploy is where `qm link`
earns its place**, and it is run by Modkit / [mercs2_smuggler](mercs2_smuggler), not by hand.

When two script-touching Shipments are both installed, the deploy step:

1. runs **`qm build` per Shipment** — lowering each one's Data and its standalone script overlay, and
2. runs **`qm link` across the whole installed set** — so the two Shipments' Lua *reconciles* instead
   of one clobbering the other,

collapsing the result into a single link WAD mounted last (`zz-quartermaster-link.wad`, the name chosen so it sorts and reads as last). That last-mounted WAD
wins outright and gets the same self-check as any other output. This is the mechanism that lets two
mods that each patch `wifpmcinterior` — two custom outfits, say — both take effect from one install,
where naive last-mounted-wins would have silently dropped one entirely.

## See also

- [Shipment-Authoring](Shipment-Authoring) — building a Shipment from zero
- [Contribution-Kinds](Contribution-Kinds) — every kind the builder lowers
- [mercs2_quartermaster](mercs2_quartermaster) — the linter and builder in depth
- [mercs2_smuggler](mercs2_smuggler) — the deploy tool that drives `qm build` + `qm link`
- [wad_simulator](wad_simulator) · [wad_builder](wad_builder) — the WAD-level tooling underneath
- [Getting-Started](Getting-Started) · [Home](Home)
