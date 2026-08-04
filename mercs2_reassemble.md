# mercs2_reassemble

Reassemble the decompiled Mercenaries 2 engine out of the 27k-function Ghidra corpus by joining every attribution source in the repo onto the master function list, then flag the unmapped residue for manual review.

**Kind:** binary (`mercs2_reassemble`, single `src/main.rs`). **Maturity:** mature — a complete, working corpus join with a full report suite (module `.c` files, MANIFEST, COVERAGE, REVIEW_QUEUE, CLASSIFICATION, UTILITY_REPORT); no stubs or `todo!()`. **Key deps:** `clap` (CLI), `serde_json` (code-map / binding-map parsing), `walkdir` (corpus scrape). Notably it uses **no regex** — address scanning is hand-rolled.

## What it is / why it exists

The reverse-engineering knowledge about the retail PC executable is scattered: a flat Ghidra decomp export, RTTI and FID exports from Ghidra scripts, hand-written subsystem code maps (some JSON, some prose Markdown), load-path annotations, a Lua binding dump, and passing mentions across `docs/` and `mods/`. Each of those knows something about *some* functions. None of them, alone, tells you "which subsystem is this address, and how sure are we?"

`mercs2_reassemble` is the join that answers that. It parses the flat export `output/_ghidra/all_functions_decomp.txt` into a master function list keyed by virtual address, merges every other source onto that key, reduces each address to a single **primary attribution** with a confidence tier, and regroups the decompiled C into one module file per subsystem. Whatever is left unattributed is then classified *probabilistically* — kept strictly apart from evidence — and everything still dark is ranked into a manual-review queue.

Nothing here reimplements game code. It is purely a join and a classifier over the repo's RE corpus; the oracles are the Ghidra decompilation and the code maps that humans and the Ghidra scripts already produced.

The join key is the VA normalised to `0x{:08x}`, so `FUN_00478120`, `0x478120` and `0x00478120` all collapse to one identity. Each address ends with a tier:

| Tier | Meaning |
|------|---------|
| **T1** | identified — assigned to a subsystem, emitted into a module |
| **T2** | referenced only — mentioned somewhere in the corpus but never attributed |
| **T3** | unmapped — nothing known |

## Where it fits

Part of **Diagnostics & Analysis**, alongside [loadprobe](loadprobe), [mercs2_probe](mercs2_probe), and [anim_patch](anim_patch). Where those inspect the *running* game or a live load, `mercs2_reassemble` is a static, offline analysis of the whole executable's function corpus.

It is standalone in the Cargo sense — it depends on no other workspace crate, only on files on disk:

- **Inputs it reads** (all optional but the master list; a missing one is logged and skipped):
  - `output/_ghidra/all_functions_decomp.txt` — the master list (mandatory).
  - `output/_ghidra/func_class_map.csv` (from `ExportFuncClass.java`) — Ghidra RTTI class → subsystem.
  - `output/_ghidra/fid_matches.csv` (from `FidApplyExport.java`) — FID byte-signature library matches.
  - `docs/data/*code_map*.json` / `*function_map*.json` — structured subsystem code maps.
  - `docs/reverse_engineer/*_code_map.md` / `*_class_map.md` / `*_function_map.md` — prose code maps.
  - `scripts/mercs2_annotations.json` — the load-path annotation map (`asset_load`).
  - `mods/lua_trace_asi/reference/binding_map.json` — `luaL_Reg` cfunc names for the scripting host.
  - the rest of `docs/` + `mods/` + any `--extra-refs` dirs — a T2 "merely referenced" scrape.
- **Nothing depends on it** at build time. Its consumers are humans and tools reading the generated `MANIFEST.csv` / `MANIFEST.json` and the report Markdown — the subsystem map it produces backs the engine-subsystem crates documented under [Architecture](Architecture) (e.g. [mercs2_physics](mercs2_physics), [mercs2_anim](mercs2_anim), [mercs2_audio](mercs2_audio), the scripting host in [mercs2_script](mercs2_script)).

The subsystem names are the ones the code maps already use. `canon_system` only folds synonym spellings onto one module (`vehicle`→`vehicles`, `pimp`→`pimp_job_system`, `fx`→`particle_fx`, `spawner`/`death`/`population_update`→`population_spawner`, …); the raw system string is preserved in the manifest.

## Usage

Run from anywhere inside the repo — the repo root auto-detects by walking up for `output/_ghidra/all_functions_decomp.txt`:

```
cargo run -p mercs2_reassemble
```

With explicit paths, and scraping an extra directory (e.g. the `.claude` memory dir) for T2 references:

```
cargo run -p mercs2_reassemble -- \
  --repo-root C:/Users/Shadow/Desktop/notes-on-the-released-game \
  --out C:/Users/Shadow/Desktop/notes-on-the-released-game/output/engine_reassembled \
  --extra-refs C:/Users/Shadow/.claude/projects/.../memory
```

CLI flags (all optional):

| Flag | Meaning |
|------|---------|
| `--repo-root <dir>` | repo root; default auto-detect by walking up for the master export |
| `--out <dir>` | output dir; default `<repo>/output/engine_reassembled` |
| `--extra-refs <dir>` | extra directory to scrape for T2 references; **repeatable** |

Progress (per-source hit counts, inference counts, and the final tier1/tier2/tier3 headline) goes to stderr.

### Outputs

Default `output/engine_reassembled/`:

- `<subsystem>.c` — one regrouped decompiled-C module per subsystem, functions sorted by address, each with a header carrying system / tier / confidence / source / role / evidence.
- `_unclassified/seg_XXXX.c` — the T2+T3 residue, sharded by the top 16 bits of the address; this is the manual-review surface.
- `inferred/<subsystem>.c` — the probabilistic assignments, **never** mixed into the evidence modules; each function's header records the inference method and its basis.
- `MANIFEST.csv` / `MANIFEST.json` — addr → {name, recovered_name, system, raw_system, tier, confidence, size, callers, caller_span, in_image, n_sources, source}.
- `REVIEW_QUEUE.md` / `.csv` — the un-attributed functions ranked by `size × (1 + callers)`.
- `COVERAGE.md` — the T1/T2/T3 headline + per-subsystem function and code-byte counts.
- `CLASSIFICATION.md` / `.csv` — the evidence / signal / inferred / artifact / unclassified split, plus a corroboration table (does the independent body signal agree with the assigned label?).
- `UTILITY_REPORT.md` — how much of the residue is shared library code, plus the un-named `FUN_` helpers whose callers span ≥3 distinct gameplay subsystems.

## Key concepts / gotchas

- **The output directory is deleted and recreated on every run** (`remove_dir_all` then `create_dir_all`). Never keep hand-edits in `output/engine_reassembled/`.
- **The master export is mandatory.** Without `output/_ghidra/all_functions_decomp.txt`, repo-root auto-detection panics: `could not locate repo root — pass --repo-root`.
- **Evidence vs. inference is a hard wall.** Tier-1 attributions come from a source that actually names or maps the function (code maps, annotations, RTTI class, FID byte-signature, recovered symbol, decisive in-body token). Everything in `inferred/` is *probability* — address-locality and call-graph majority — and is emitted to a separate tree so it can never masquerade as verified. The `CLASSIFICATION.csv` `method` column (`locality-strong` / `locality-weak` / `callgraph` / `securom-region`) and `corrob` column (`corroborated` / `conflict`) are how you filter it; **conflicts are the first thing to review** — the independent signal may be the truth.
- **A recovered symbol name is identity, not a guess.** A function literally named `strlen` *is* the CRT; `hkpWorld…` *is* Havok physics. These land as T1 evidence in the `crt`, `cpp_runtime`, `havok`, `scaleform_gfx` buckets.
- **Body-signal labels are binary-derived but heuristic.** In-body string-labels / imports / class-refs vote for a subsystem; a decisive vote (top ≥3 hits and ≥2× the runner-up) is promoted to a T1/med attribution, but it is filed under its own `signal` status in `CLASSIFICATION.md`, *not* as verified evidence (it conflicts with hand evidence a meaningful fraction of the time). One `FESL` reference alone ⇒ `networking`.
- **The header caller list is capped and is not trusted for propagation.** The master export caps `callers=[…]` at 12, so call-graph inference does **not** use it — callee edges are re-derived by scanning `FUN_` tokens in the decompiled bodies, and callers are the inverse of that.
- **Bare `0x…` tokens fabricate nothing.** A bare hex token is only accepted as a function when it is 6–8 hex digits *and* present in the master set. This is what stops `DAT_`/global/hash addresses in the prose docs from inventing functions. `FUN_`-prefixed tokens are always taken as functions.
- **Ghidra bad-disassembly artifacts are excluded, never inferred.** A body containing `halt_baddata` or `Bad instruction` is data-as-code, not a real function; it gets an `artifact` status and no subsystem.
- **The SecuROM region gets an honest label, not a subsystem.** Functions at/above `0x01000000` with no other signal are labelled `securom_drm` (the DRM/VM/crypto layer of the unpacked image) rather than being guessed into a gameplay subsystem. See [Xbox-to-PC-Porting](Xbox-to-PC-Porting) and [securom_unwrap](securom_unwrap) for how that region arises.
- **Off-image addresses still appear.** Attributed addresses not in the static image (SecuROM/`.securom` thunk targets etc.) are emitted to the manifest with `in_image=0` and counted in `COVERAGE.md`.

## See also

- [loadprobe](loadprobe) — classify how far a live world-load got from `pmc_blackbox.log`.
- [mercs2_probe](mercs2_probe) — runtime/asset probing companion in the same section.
- [anim_patch](anim_patch) — targeted diagnostic patching.
- [securom_unwrap](securom_unwrap) — recovering the unpacked image whose upper region this tool labels `securom_drm`.
- [Architecture](Architecture) — the engine-subsystem crates whose boundaries this reassembly maps.
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — context on the retail PC executable and its DRM.
