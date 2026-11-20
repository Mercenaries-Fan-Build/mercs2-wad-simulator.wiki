# UI and Movies

The kinds that ship Scaleform GFx movies: `add_movie` puts a movie in the WAD as an asset, and
`add_ui` puts it there **and** generates the Lua that shows it. The game's runtime is Scaleform GFx
2.0.48 (ActionScript 2 / AVM1), and the engine loads a movie onto a `FlashWidget` by name. For the full
list of kinds see [Contribution-Kinds](Contribution-Kinds); for where contributions sit in a manifest
see [Shipment-Authoring](Shipment-Authoring).

Both kinds take a `name` that mints an asset — `pandemic_hash_m2(name)` — rather than referencing an
existing one. Their `movie` path is checked by M0110 (missing), M0111 (absolute or escaping) and M0112
(outside `src/`, a warning).

---

## add_movie

**Data, additive.** A Scaleform GFx movie added as a `cfx_pack` asset (ASET type 23), so Lua can point
`SetSwfFile` at it. The build parses the file to check it is a movie — a `.gfx` beginning with `GFX` or
`CFX` (or the SWF spellings `FWS` / `CWS`) — and then copies it **verbatim**: retail ships 61 compressed
`CFX` movies and 3 uncompressed `GFX`, so neither is converted to the other. The block carries one
primary `cfx_pack` row and ships at `blocks\VZ\mod_<hash>.block`; the build log lists the
movie's version, stage size and tag census.

The block goes where the front end or gameplay can load it, from the WAD retail ships the movie in
(qm's `data/retail_movies.tsv`):

| retail ships `name` in | the block goes to |
|---|---|
| `shell.wad` (`SHELL`, `LTI_precache`) | `shell-patch.wad`, which the front end mounts |
| `vz.wad` (`pause_menu`, `MINIMAP`, `*_briefing`) | the overlay, which gameplay mounts |
| both (`loadingscreen`, `GFxFontLib`) | both |
| neither (a new movie) | the overlay |
| only `Loading.wad` (`loadingscreen_standalone`, `fonts_*`) | refused: qm writes no patch for it |

The shell patch carries `shell.wad`'s `CSUM` row, so building a `shell.wad` movie needs the game.
When the installed set has an [add_level](Kinds-World#add_level), `qm link` ships its own edit of
`SHELL` and refuses an `add_movie` or `add_ui` of `SHELL`.

A movie is self-contained — no donor, no target dimensions — so the lowering reads nothing from the
game; `qm build` still needs a game stack to run.

Nothing displays a movie until Lua binds it to a `FlashWidget`. Naming it after a movie the game ships
(`topbar`, `pause_menu`, `minimap`) replaces that movie: same name, same hash, and every Lua site that
already loads it serves yours. A name the game does not ship needs Lua that shows it — your own
[patch_lua](Kinds-Script#patch_lua), or [add_ui](#add_ui), which generates it. Two Shipments adding a
movie of the same name conflict: the chunk registry keeps the first, and the second would silently be
absent.

| field | required | meaning |
|---|---|---|
| `name` | yes | Asset identity → `pandemic_hash_m2(name)`; what Lua passes to `SetSwfFile` / `GetShellGfxFilename`. A name, not a filename: retail's are bare, with no extension and no path. |
| `movie` | yes | `src/`-relative `.gfx`, copied verbatim. |

```yaml
- kind: add_movie
  name: my_hud_widgets
  movie: src/ui/widgets.gfx
```

**Lint:** `M0190` — the movie carries `DoABC` tags (ActionScript 3). GFx 2.0.48 has no `DoABC` loader,
so the movie would load and render with none of its script running, and nothing logged. With the game:
`M0192` (warning) — no shipped movie has this name, so nothing in the game references it; use the
shipped name to replace a movie, or `add_ui` to show one under a name of your own.

**When:** replacing a shipped UI movie, or adding a movie you will wire up yourself.

---

## add_ui

**Data (movie) + Script (the Lua that shows it), additive.** One contribution for a whole custom
on-screen element. The Data half is exactly `add_movie`'s — same encoder, same primary `cfx_pack`
row — so an `add_ui` and a hand-written `add_movie` plus Lua ship byte-identical movie data. The Script
half is generated.

The show is a registration in `qm_modloader`, a script Quartermaster mints into the block that carries
`wifpmcinterior` and owns. qm's world entry hook (`world.scripts_loaded`, spliced onto the level's master
script) loads `qm_modloader` as a library, and its body subscribes each registration to qm's
`world.begin` hook, when player-visible gameplay first starts in a world (`src/link.rs`
`qm_modloader_source`, `qm_modloader_library`). Each registration runs once per Lua VM (`_QM.ran`,
keyed by the Shipment and the movie) and creates the widget with the sequence retail's `mrxgui.lua`
uses for `loadingscreen_standalone`:

```lua
local w = MrxGuiBase.FlashWidget:new()
w:SetSwfFile("<name>")
w:Play()
w:SetVisible(true)
QM.ui["<name>"] = w
```

`QM` is `_G._QM`, so the widget handle is in `_QM.ui[<name>]` for your own Lua to move, hide or drive.
Each registration is subscribed under its Shipment's name, and a registration that fails stops the game
with a message naming that Shipment — qm's error policy (`src/loader.rs`); nothing is swallowed.
`qm link` bakes every installed Shipment's registrations into the one `qm_modloader`, in load order and
then by movie name, so UI Shipments compose and the game's own scripts carry only qm's hooks.
`add_ui` shares that loader with [activate_layer](Kinds-World#activate_layer), novel-behaviour shop
items and gameplay sound banks.

Because the Script half is linked into `vz.wad`'s scripts, building an `add_ui` needs the game install
and the decompiled Lua corpus (`--corpus` / `--workshop-data`).

| field | required | meaning |
|---|---|---|
| `name` | yes | The movie asset name: minted as a `cfx_pack` and passed to `SetSwfFile`. |
| `movie` | yes | `src/`-relative `.gfx`, copied verbatim, exactly as for `add_movie`. |

```yaml
- kind: add_ui
  name: my_hud_overlay
  movie: src/ui/overlay.gfx
```

**Lint:** `M0190` as for `add_movie`. `M0192` does not apply: the generated Lua references the movie.
Two Shipments using one `name` conflict as for `add_movie`.

**When:** a custom on-screen element where you want the movie asset and its display wiring in one
step. Where the widget sits and when it hides are yours to tune from Lua through `_QM.ui`.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm link`
- [Kinds-Script](Kinds-Script) — `patch_lua` and the other Lua kinds
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
