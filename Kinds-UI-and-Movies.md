# UI and Movies

The kinds that ship Scaleform GFx movies: `add_movie` puts a movie in the WAD as an asset, and
`add_ui` puts it there **and** generates the Lua that shows it. The game's runtime is Scaleform GFx
2.0.48 (ActionScript 2 / AVM1), and the engine loads a movie onto a `FlashWidget` by name. For the full
list of kinds see [Contribution-Kinds](Contribution-Kinds); for where contributions sit in a manifest
see [Shipment-Authoring](Shipment-Authoring).

Both kinds take a `name` that mints a new asset — `pandemic_hash_m2(name)` — rather than referencing an
existing one. Their `movie` path is checked by M0110 (missing), M0111 (absolute or escaping) and M0112
(outside `src/`, a warning).

---

## add_movie

**Data, additive.** A Scaleform GFx movie added as a `cfx_pack` asset (ASET type 23), so Lua can point
`SetSwfFile` at it. The build parses the file to check it is a movie — a `.gfx` beginning with `GFX` or
`CFX` (or the SWF spellings `FWS` / `CWS`) — and then copies it **verbatim**: retail ships 61 compressed
`CFX` movies and 3 uncompressed `GFX`, so neither is converted to the other. The block carries one
primary `cfx_pack` row and ships at `blocks\VZ\mod_<hash>.block` in the overlay; the build log lists the
movie's version, stage size and tag census.

A movie is self-contained — no donor, no target dimensions — so the lowering reads nothing from the
game; `qm build` still needs a game stack to run.

Nothing displays a movie until Lua binds it to a `FlashWidget`. Naming it after a movie the game ships
(`topbar`, `pause_menu`, `minimap`) replaces that movie: same name, same hash, and every Lua site that
already loads it serves yours. A new name needs Lua that shows it — your own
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
shipped name to replace a movie, or `add_ui` to show a new one.

**When:** replacing a shipped UI movie, or adding a movie you will wire up yourself.

---

## add_ui

**Data (movie) + Script (the Lua that shows it), additive.** One contribution for a whole custom
on-screen element. The Data half is exactly `add_movie`'s — same encoder, same primary `cfx_pack`
row — so an `add_ui` and a hand-written `add_movie` plus Lua ship byte-identical movie data. The Script
half is generated.

The show is registered in `qm_modloader`, a script Quartermaster mints and owns, and reached through one
trampoline appended to `wifpmcinterior` that wraps `_OnEnter` — the PMC HQ entry hook, which runs with
the GUI fully up. On entry the trampoline calls retail's `_OnEnter`, imports `qm_modloader` and runs its
registrations once (a `_ran` guard), each under `pcall`. For each `add_ui` the registration is the
sequence retail's `mrxgui.lua` uses for `loadingscreen_standalone`:

```lua
local w = FlashWidget:new(); w:SetSwfFile("<name>")
if w.Play then w:Play() end
if w.SetVisible then w:SetVisible(true) end
_QM.ui["<name>"] = w
```

The widget handle is left in `_QM.ui[<name>]` (`_QM` is published as `_G._QM`) for your own Lua to move,
hide or drive. `qm link` bakes every installed Shipment's registrations into the one `qm_modloader` — in
load order, then by movie name — and installs one trampoline whatever the number of mods, so
`wifpmcinterior` does not grow with mod count and UI Shipments compose. `add_ui` shares that loader with
[activate_layer](Kinds-World#activate_layer), novel-behaviour shop items and gameplay sound banks.

Because the Script half is linked onto the game's own `wifpmcinterior`, building an `add_ui` needs the
game install and the decompiled Lua corpus (`--corpus` / `--workshop-data`).

| field | required | meaning |
|---|---|---|
| `name` | yes | The movie asset name: minted as a `cfx_pack` and passed to `SetSwfFile`. |
| `movie` | yes | `src/`-relative `.gfx`, copied verbatim, exactly as for `add_movie`. |

```yaml
- kind: add_ui
  name: my_hud_overlay
  movie: src/ui/overlay.gfx
```

**Lint:** none of its own beyond the source-path checks; two Shipments using one `name` conflict as for
`add_movie`.

**When:** a custom on-screen element where you want the movie asset and its display wiring in one
step. Where the widget sits and when it hides are yours to tune from Lua through `_QM.ui`.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm link`
- [Kinds-Script](Kinds-Script) — `patch_lua` and the other Lua kinds
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
