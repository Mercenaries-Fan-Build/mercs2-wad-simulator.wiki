# Code and runtime kinds

The kinds that place files in the game folder rather than in a WAD: an `.asi` plugin, the companion
files plugins and Lua frameworks read, and a runtime DLL that plugins import by name. None of them
takes a path. The directory is fixed by the kind or picked by name from a closed set, and the
filename comes from the source file, so `Mercenaries2.exe` and `data\vz.wad` are unreachable by
construction rather than by a rule that could be suppressed. None reads the game stack, so `qm lint`
checks all three in template CI; `qm build` still opens a game stack. For the full list of kinds see [Contribution-Kinds](Contribution-Kinds); for
where contributions sit in a manifest see [Shipment-Authoring](Shipment-Authoring).

Each placed file is a claim on its path relative to the game folder, compared lowercased (Windows
file names are case-insensitive). Two Shipments placing one path are a hard conflict: the
filesystem has no load order, and the loser's file is silently someone else's. Every placement is
recorded with its sha256 in the build's placement record, which is what lets a deploy step undo it.
The digest proves the bytes are unmodified, not that they are safe — a plugin or runtime DLL is
unrestricted native code in the game process.

Every placed filename is a single filename: not empty, not `.` or `..`, and free of `/`, `\` and
`:` — a deploy tool joins it onto a game-folder directory on Windows, where any of those would
leave the game folder. A plugin or companion file is also never `pmc_bb.asi` (the loader skips its
own name) and never a `.wad`, `.exe` or `.dll`; a DLL ships only through
[add_runtime_dll](#add_runtime_dll), under its own rules.

---

## native_hook

**Code.** A prebuilt ASI plugin placed in `scripts/` under the game folder, one of the four roots
`pmc_bb.dll` globs for `*.asi` (the game folder, `scripts\`, `plugins\`, `update\`). The author never
names the directory: there is no `dest` field.

`qm build` reads the plugin and refuses it unless it is an `.asi` (the loader globs nothing else),
passes the shared filename rules, and is an i386 PE DLL — `Mercenaries2.exe` is a 32-bit process,
and `LoadLibrary` will not load a foreign architecture or an executable image. `qm preflight` /
`qm link` report the same name and PE problems in the load plan (M0162, M0178). The hooked
addresses you declare in `touches` are claims: two plugins hooking one address are a hard conflict,
because ASI discovery is filesystem order and no load order resolves it.

| field | required | meaning |
|---|---|---|
| `target` | yes | `retail` or `reimpl`. Only `retail` lowers: an `.asi` is loaded by `pmc_bb.dll` into the retail exe. |
| `plugin` | no | `src/`-relative `.asi`. |
| `symbol` | no | A hooked symbol, recorded as a claim. `qm build` refuses a hook that names a symbol and ships no `plugin`: the Quartermaster compiles no native code. |
| `touches` | no | The declared blast radius: the addresses (`0xHHHHHHHH`) or symbols the plugin hooks. Default empty. |
| `signature_guard` | no | A map from a `touches` address (`0xHHHHHHHH`) to the prologue bytes the plugin expects there, as space-separated hex pairs (`"55 8B EC"`). It records the load-time check a plugin makes before patching — verify the bytes, and leave the exe untouched on a mismatch. It does not change what is built. Default empty. |

```yaml
- kind: native_hook
  target: retail
  plugin: src/my_hook.asi
  touches: ["0x00824270"]
  signature_guard:
    "0x00824270": "55 8B EC"
```

The address and bytes above show the shape; record the address your plugin patches and the bytes
your target `Mercenaries2.exe` has there.

**To depend on someone else's ASI, do not vendor it** — require the Shipment that ships it in
`load.requires`.

A `touches` entry may name a Lua binding the plugin registers. `qm link` and `qm preflight` read one:
an [add_outfit](Kinds-Models-and-Textures#add_outfit) with `chatter` applies it through
`Human.SetChatterSet`, which the PC executable does not register, so a set with such an outfit needs a
Shipment whose `native_hook` lists `Human.SetChatterSet`, spelled exactly, in `touches`, or it is
refused (`M0264`). A `touches` entry is an exclusive claim, so one Shipment of the set provides the
binding and the others require it in `load.requires`.

**Lint:** `M0160` — a `plugin` on a `reimpl` target. `M0161` — neither `plugin` nor `symbol`.
`M0199` — a guard names an address the hook does not `touch`, or its value is not hex byte pairs
(errors); once any address is guarded, a touched address left unguarded (warning); with
`--with-game`, guarded bytes that differ from `Mercenaries2.exe` at that address, or an address that
maps into no code of the exe (warnings).

**When:** shipping your own native code.

---

## place_file

**Code.** A companion file placed in the game folder beside the plugins that read it — the `.ini`
next to an `.asi`, a Lua framework's `.lua` files. `file` supplies both the bytes and the filename
(no rename on the way out); `dest` is a name out of a closed set, never a path. There is no
spelling of `dest:` that is a path, so `..`, `C:\Windows` and a symlink do not get rejected — they
do not parse.

An `.asi` is not placeable this way: it goes through [native_hook](#native_hook), which reads its
PE headers and records its hooks.

| field | required | meaning |
|---|---|---|
| `file` | yes | `src/`-relative source file. Its name is the placed name. |
| `dest` | yes | A [PlaceIn](#placein) name. |

### PlaceIn

| `dest` | directory under the game folder |
|---|---|
| `game_root` | the game folder itself, where `Mercenaries2.exe` lives |
| `scripts` | `scripts/` — where `native_hook` puts every `.asi` |
| `plugins` | `plugins/` |
| `update` | `update/` |
| `on_boot` | `scripts/OnBoot/` — the Lua bridge's boot-time script rung |
| `on_load` | `scripts/OnLoad/` — the Lua bridge's world-load script rung |
| `on_key` | `scripts/OnKey/` — the Lua bridge's key-binding script rung |

The same closed set names the directory of a manifest's `supersedes` entries.

```yaml
- kind: place_file
  file: src/my_hook.ini
  dest: scripts

- kind: place_file
  file: src/my_framework.lua
  dest: on_load
```

**Lint:** `M0162` — the filename is one no Shipment may write into the game folder (an `.asi`, a
`.wad` / `.exe` / `.dll`, `pmc_bb.asi`, or not a single filename); `qm build` refuses it too.
`M0163` (warning) — the file shares its stem with a plugin this Shipment ships but is not placed in
`scripts/`: such plugins look up their config beside their own module, so a companion anywhere else
is never opened.

**When:** shipping the non-plugin files a plugin or Lua framework reads.

---

## add_runtime_dll

**Code.** A runtime DLL placed in the game root, where the plugins that import it by name find it
(the directory of `Mercenaries2.exe` is the first place Windows searches). This is how the m2-sdk
runtime `m2-sdk.dll` ships — see [mercs2_mod_runtime](mercs2_mod_runtime).

Three rules keep it from being a way to overwrite the game's own DLLs or the loader, all compared
lowercased:

- the file name must be `<shipment.name>.dll`, so a runtime Shipment ships exactly one DLL, named
  after itself;
- its stem must not be on the deny list `DENY_LISTED_DLL_STEMS` — `pmc_bb` (the loader), `cruise`
  (its sidecar), `dxwrapper` and `binkw32` — which also makes those names reserved Shipment names
  (M0211);
- it must be a loadable i386 PE DLL.

There is no destination field and no rename: the destination is always the game root and the
placed name is the source file's name.

| field | required | meaning |
|---|---|---|
| `dll` | yes | `src/`-relative DLL, named `<shipment.name>.dll`. |

```yaml
# manifest of the Shipment named m2-sdk
- kind: add_runtime_dll
  dll: src/m2-sdk.dll
```

**Lint:** `M0162` — the name is not a single `.dll` filename, is deny-listed, or is not
`<shipment.name>.dll`. `M0178` — the bytes are not a loadable i386 PE DLL. A Shipment whose own
name is a deny-listed stem fails manifest validation (M0211): `qm lint` exits `2` without a finding
code, and `qm manifest-info` prints the code.

**When:** shipping a library that several plugins load. A Shipment that needs it requires its
Shipment (or a capability it `provides`) in `load.requires`.

---

## See also

- [mercs2_mod_runtime](mercs2_mod_runtime) — the m2-sdk runtime, shipped with `add_runtime_dll`
- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Shipment-Authoring](Shipment-Authoring) — `load.requires`, `provides`, `supersedes`
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm preflight`, `qm link`
