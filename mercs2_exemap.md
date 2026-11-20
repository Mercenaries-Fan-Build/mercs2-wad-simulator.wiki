# mercs2_exemap

The cross-build, cross-platform map of the Mercenaries 2 executables: the catalogue of every known `Mercenaries2.exe` build by sha256, the code layouts they fall into, the console images rebuilt from their original containers, the per-image tables recovered from their bytes (vtables, Lua registrations, imports, function starts), the function match graph between images, and the Lua corpus catalogue.

**Kind:** library + binary (`exemap`). **Depends on:** [securom_unwrap](securom_unwrap) (PE parsing; the retail tests also run its unwrap to reproduce the builds whose recipe names it), [mercs2_formats](mercs2_formats) (`luachunk`, the WAD readers, the PS3 `pkg`/`self`/`edat` readers), `iced-x86`, `aes`, `sha2` / `md-5` / `sha1`, `zip`, `clap`, `serde` / `serde_json`.

## Scope

The shipped PC exe is the specification and oracle of the reimplementation, and the game shipped as several PC builds and several console executables. This crate answers, from bytes alone, *which* build a file is, whether its code is the code the Ghidra decomp's addresses describe, and how a function in one image corresponds to a function in another. Every table it reads is compiled in from `data/*.tsv`; every console image it catalogues is rebuilt from its original file with every sha256 checked on the way, and every Lua corpus WAD is either rebuilt the same way or checked in the install it is found in.

It reads and writes files only; it never runs an executable.

## Data tables (`data/`)

| table | holds |
|---|---|
| `builds.tsv` | every known PC build (and process-image dump) by sha256, md5 and size: PE timestamp, layout, code version, and the recipe that produces it from another build |
| `layouts.tsv` | the three code layouts — `U` (v1.0 code, reference `v10-cracked-pmcbb`), `E` (v1.1, `v11-patched-securom`), `D` (demo, `demo-official-securom`) — with each reference's section table |
| `overlays.tsv` | every byte range by which a build differs from its layout reference, with its kind, run count, differing-byte count and sha256 |
| `aliases.tsv` | other names for a build, each with the reason it is not canonical |
| `images.tsv` | the images the function map spans on every platform: Ghidra language, load base, sha256; a PC row names its build, a console row its derivation chain (`xdvdfs:`, `xex:retail`/`xex:devkit`, `ghidra-pe`, `pkg:`, `unself:app`/`unself:npdrm`); `code_image` names an image whose code this one shares |
| `corpora.tsv` / `wads.tsv` | the Lua corpus by product, platform and build; each WAD by sha256 with the chain that rebuilds it or the install it is found in |
| `anchors.tsv` | hand-verified function pairs between two images, added as `anchor` evidence to the matcher |
| `lua_callers.tsv` | per image, the functions through which its code calls a Lua script function by name, and where each call passes the name and the module hash |
| `lua_readers.tsv` | per image, the functions a Lua binding reads an argument with: which argument holds the stack position, how many positions it reads, what it takes |
| `xbox_exports.tsv` | Xenia's export tables: the Xbox 360 system library exports by library and ordinal |
| `ps3_fnid_names.tsv` / `ps3_fixed_nids.tsv` | candidate PS3 PRX function names, each re-hashed to its FNID on load / module-level NIDs that are not a hash (from RPCS3) |

No field of any table is empty: a column with no value holds `-`, and an empty field is an error naming the table, line and column.

## Commands

```
cargo run -p mercs2_exemap --bin exemap -- <command> ...
```

Exit status: 0 on success; 1 on an unknown build, an unexpected difference, or an input the command cannot handle; 2 when a file cannot be read or written (or an embedded table is invalid).

**Build identity**

| command | what it does |
|---|---|
| `identify <exe>` | the canonical build id, found by sha256 (md5 and size must agree with the row) |
| `check <exe> --reference <layout-reference-exe>` | build id, layout, and every overlay separating it from the layout reference; any difference no overlay row accounts for is an error |

**Console intake**

| command | what it does |
|---|---|
| `xex <xex> --key retail\|devkit --out <pe>` | recovers the PE image from an Xbox 360 XEX2 (session key, AES-CBC basefile, basic or LZX compression) |
| `ghidra-pe <pe> --out <pe>` | rewrites an Xbox 360 PE's section headers to its RVA layout |
| `starts <image> --out <list>` | function starts from Xbox 360 `.pdata` or PS3 `.opd`, one hex VA per line |
| `derive <image_id> --from <container> --out <image>` | rebuilds an `images.tsv` console image from its original container, checking every sha256 |
| `imports <image_id> --from <container> --exports <dir>` | writes `<dir>/<image_id>.imports.tsv`: the XEX import records (Xbox 360) or the PRX function imports (PS3), each named; an unnamed import is an error |

**Per-image tables**

| command | what it does |
|---|---|
| `rtti <image> --out <tsv>` | vtables recovered from the image's C++ type information (MSVC or Itanium), one row per slot |
| `luareg <image> --out <tsv>` | the Lua C-function registration tables (`luaL_Reg`) with their namespaces, one row per entry |

**Lua corpus**

| command | what it does |
|---|---|
| `corpus-derive <corpus_id> <wad> --from <container> --work <dir>` | rebuilds one `wads.tsv` WAD from its original container, checking every sha256 |
| `lua-scripts <wad> [--dump <dir>]` | every Lua script container of a WAD (PC, Xbox 360 or PS3): block, entry, name hash, each descriptor's tag and size |
| `lua-index <corpus_id> --wad <file>... --out <tsv>` | one row per Lua function of a corpus (every WAD of the corpus must be given): platform-neutral code and constants hashes, lines, `Namespace.Name` lookups |
| `lua-pair <a.tsv> <b.tsv> --out <tsv>` | pairs the functions of two `lua-index` exports by content |
| `lua-link <index.tsv> <image.luareg.tsv> --out <tsv>` | links each `Namespace.Name` lookup to the native function the image registers under that name (resolved, ambiguous, unregistered in a native namespace, or a Lua namespace) |

**Function match graph**

| command | what it does |
|---|---|
| `match <image_a> <image_b> --exports <dir> --evidence <list> --out <tsv> --conflicts <tsv>` | pairs the functions of two images from their exports (`<id>.rtti.tsv`, `<id>.luareg.tsv`, and `<id>.fnsig.json` from `FnMnemonicSig.java` for `bytes`/`string`/`callee`); evidence is a comma list of `vtable`, `lua`, `bytes`, `string`, `callee`. Every rule is a uniqueness or identity test, never a similarity score |
| `translate <image> <0xaddress> --to <image> --matches <dir>` | a function's counterpart along every path of the match graph; fails when the paths disagree or none answers |
| `coverage --matches <dir> --out <tsv> --contradictions <tsv>` | translates every function of every image to every other; fails on any contradiction |

**Search-corpus exports**

| command | what it does |
|---|---|
| `annotate <image_id> --functions <jsonl> --exports <dir> --matches <dir> --out <jsonl>` | one JSON line per function of the image's Ghidra functions export: every name it carries (Ghidra, rtti, luareg, import) with its source, and its agreed translation to every other image. Fails on a truncated functions file, one of another image or other bytes than `images.tsv`'s, and on any contradicted translation |
| `seeds <image_id> --functions <jsonl> --exports <dir> --out <starts> --names <tsv>` | every rtti or luareg target that is not a function of the Ghidra export, as a `CreateFunctions.java` start list plus a names TSV for review |

**Hash reverse map**

| command | what it does |
|---|---|
| `hash-sites <image_id> --functions <jsonl> --image <file> --names <json>... --out <jsonl>` | every 32-bit constant of the image's decompiled code with each site's role (`case`, `cmp`, `bound`, `assign`/`store`, `return`, `arg`, `other`), the hash tables of its data sections, and each function with a site; `--names` are rainbow-table JSON files, every name re-hashed on load |
| `hash-join <image_id>... --hashes <dir> --annotations <dir> --candidates <tsv> --cracks <tsv>` | joins several images' `hash-sites` outputs through their `annotate` outputs: consumer groups, hash candidates, and the names their code context proves |

**Engine ↔ Lua**

| command | what it does |
|---|---|
| `lua-calls --functions <dir> --image <image_id>=<file>... --out <tsv>` | every call each image's code makes to a Lua script function by name, with the module hash and name it passes, through the callers of `data/lua_callers.tsv`. PC sites are decoded from the bytes (the decomp drops the register arguments); PowerPC sites from the decomp text |
| `binding-args <image_id> --functions <jsonl> --luareg <tsv> --out <tsv>` | every argument each Lua binding reads: stack position, what it takes, and the reader, through the readers of `data/lua_readers.tsv` |

## Modules

- **`catalogue`** / **`membership`** / **`image`** — the build tables parsed and cross-checked; the four-pass layout comparison (headers, reference sections, build-only extents, file slack) whose every run must fall inside exactly one overlay row; the mapped-image definition it compares.
- **`images`** / **`xdvdfs`** / **`iso9660`** / **`xbox`** / **`prx`** / **`starts`** / **`canonical`** — the image table and chain replay; Xbox disc, PS3 disc, XEX2 and PRX-stub readers; function starts; finding catalogued PC builds by sha256 in the canonical tree.
- **`rtti`** / **`dtor`** / **`luareg`** / **`mem`** — vtables from MSVC and Itanium type information (with the MSVC deleting-destructor slot recognised from its code); `luaL_Reg` tables and their registry namespaces, including PowerPC registries whose names are written from code.
- **`matcher`** / **`xmap`** / **`annotate`** — pairwise matching; translation over the match graph (agreed, contradicted, untranslated); per-function annotations.
- **`corpus`** / **`wadscripts`** / **`luaindex`** / **`luapair`** / **`lualink`** — the Lua corpus catalogue and its per-function index, pairing and native linking (`luachunk` is re-exported from [mercs2_formats](mercs2_formats)).
- **`hashsites`** / **`hashjoin`** / **`luacalls`** / **`bindingargs`** — the hash reverse map; by-name Lua calls; binding arguments.

## Traps

- **The tables are compiled in.** Editing a `data/*.tsv` changes nothing until the crate is rebuilt; `Catalogue::embedded` parses and cross-checks them, and an invalid table fails every command with exit 2.
- **A build is identified by sha256 alone**, never by file name. A known sha256 whose md5 or size disagrees with its row is an error: the row is wrong.
- **A build's code version is its row's `code_version`, not its name.** Every `U` build runs v1.0 code, the code the PC decomp's addresses describe; `E` builds run v1.1 code at other addresses — `v10-ea-signed` among them. `aliases.tsv` records names that say the wrong version.
- **A wrong XEX key is an error naming the key**; nothing is retried with the other key.
- **`imports` needs a chain with exactly one `xex:` or one `unself:` step.** Every PC image, and any image with both, is an error.
- **`lua-calls` needs every image of `lua_callers.tsv`**, each as `<image_id>=<file>` with its sha256 checked against `images.tsv`.
- **A hash match is not evidence of a name.** `hash-sites`' name pool holds ~7.3·10⁵ hashes, so of 10⁴ unrelated constants about two match by chance; `hash-join` proves names only from code context.
- **`annotate` refuses an image whose `code_image` names another image**; that code is annotated once, under the image it names.

## Seams

- **Consumes** Ghidra exports written by the parent repo's scripts: `scripts/ghidra_export_functions.sh` writes `output/_ghidra_exports/<image_id>.functions.jsonl` for the images of `data/images.tsv`, and `scripts/ghidra_scripts/FnMnemonicSig.java` writes the `<id>.fnsig.json` the matcher reads. `seeds` writes the start list `tools/ghidra_x360/CreateFunctions.java` takes.
- **Exposes to** [mercs2_probe](mercs2_probe) — the catalogue for the `dump-*` v1.0 build check, and the catalogue, images and Ghidra exports `prof-samples` symbolises with.
- **Exposes to** [mercs2_mod_runtime](mercs2_mod_runtime) — `luareg` names the engine bindings for the Lua debugger, and the catalogue labels the running build.
- **Feeds** [mercs2_workshop](mercs2_workshop) — `crates/mercs2_workshop/data/engine_lua_calls.tsv` (`lua-calls`), `binding_args.tsv` (`binding-args`) and `pc-v10.luareg.tsv` (`luareg`) are compiled into its `engine_calls` module.
- **Game-gated tests** (`retail` feature, `cargo xtask retail-test`) read the canonical tree and the console containers named by `.mercs2-local.toml` keys (`canonical_dir`, `x360_devkit_iso`, `x360_retail_xex`, `ps3_eboot_bin`, `ps3_update_pkgs`, the disc-dump keys); a missing key or path fails the test naming it.

## See also

- [mercs2_reassemble](mercs2_reassemble) — the subsystem join over the PC decomp.
- [mercs2_probe](mercs2_probe) · [mercs2_profd](mercs2_profd) — the capture and profiler tools that identify builds through this catalogue.
- [securom_unwrap](securom_unwrap) — the transform `builds.tsv` names as the recipe of the SecuROM-unwrapped and DRM-free builds; the retail test `securom_unwrap_recipes_reproduce_their_builds` replays it.
- `docs/reverse_engineer/pc_exe_build_fingerprints.md` · `docs/xbox360_ghidra_xenon.md` (parent repo).
