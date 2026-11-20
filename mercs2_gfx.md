# mercs2_gfx

The player for the game's Scaleform GFx 2.0.48 movies (Flash 8, ActionScript 2): it runs a movie's timeline, display list and scripts and hands back a flat draw list. It draws nothing itself.

**Kind:** library. **Dependencies:** [mercs2_formats](mercs2_formats) (`gfx_def` decodes the tag stream into a `MovieDef`; `gfx` reads the container) and `lyon_tessellation` (fills and strokes to triangles).

## Scope

A movie runs as a `stage::Movie` (the clip tree over a `MovieDef`) inside an `avm::Player` (the ActionScript VM and the object model). The host advances the player each frame, feeds it keys, pointer events and `Invoke` calls, and reads back `Movie::draw()` — draw items back to front, with mask begin/end markers — for a renderer to draw. The player owns no GPU state, no clock and no file I/O; the movie definition, font library and string table come from the host.

The design references are `docs/reverse_engineer/gfx_menu_replay_scoping.md` and `docs/reverse_engineer/scaleform_gfx_class_map.md`.

## Modules

| Module | Owns |
|---|---|
| `avm` | `Player`: the AVM1 interpreter over the opcode set the retail movies use (the set `GASActionBuffer::Execute`, `FUN_0076ab40`, reads for them), `Value` / `Obj`, the prototypes, intervals, and the host entry points: `advance(dt)` (milliseconds of movie time), `key_down` / `key_up`, `mouse_move` / `mouse_down` / `mouse_up` (button hit testing and `Mouse` listeners), `invoke(path, args)`, `available(path)` (`IsAvailable`), `get_variable` / `set_variable`. FSCommands collect in `fscommands`; a host handler set in `fscommand_hook` runs inside the `getURL` action that sends one and answers with movie functions to call. `traces` collects `trace` output and `missing` the methods scripts called that do not exist. |
| `builtins` | The ActionScript library the movies call (`MovieClip`, `TextField`, `Key`, `Stage`, `Mouse`, `Array`, `String`, `Date`, …), installed into every new `Player`. A listener registered twice is held once. |
| `stage` | `Movie`: the clip tree, each clip a timeline over a depth-sorted display list (`Clip`, `Child`, `Node`), frame labels, `goto`, `attach` / `remove` / `script_child`, masks and blend modes, and `draw()` → `Vec<Item>` (`Item::Draw`, `MaskBegin`, `MaskEnd`, `MaskPop`). `font_lib` is the language's font movie and `strings` the string table `[0x…]` keys read from. |
| `tess` | `tessellate(shape)` and `tessellate_morph(morph, ratio)` → `Part`s, each with a `Paint`: `Solid`, `Gradient` (256-stop ramp), `Bitmap` (by image id) or `Glyphs` (quads into a font atlas). |
| `text` | `FontLib` (a movie's font textures; `all_in` / `from_movie`), `layout` and `measure` of a text field, `plain_text` (HTML fields), and `translate`, which swaps each `[0x…]` string key through a lookup, a key holding another as its argument (`[0xA:[0xB]]`) and a string filling several `%s` arguments in turn. |

## Traps

- **An unknown opcode stops the script with an error.** The player never runs on with part of a movie's logic missing. Identifiers are case sensitive, as every shipped movie is SWF 8.
- **A call to a method the library lacks is recorded, not raised.** It lands in `Player::missing` as `<on>.<name>`, `function <name>` or `class <name>`; read that set to find what a movie needed. [mercs2_probe](mercs2_probe)'s `gfx-golden` reports it per movie.
- **Runaway scripts stop.** Each entry point gets an action budget of 20,000,000 and calls nest at most 256 deep; past either the call is an error.
- **Timeline depths are offset.** A timeline object's depth is the tag depth less `TIMELINE_DEPTH` (16384), so anything a script attaches at depth 0 and up sits above the timeline, as `getDepth` reports in Flash.
- **A backward `goto` replays frames.** It rebuilds what should be on stage up to the target and keeps an object still wanted at the same depth with the same character, so a clip's own state survives, as `GFxSprite`'s goto does.
- **A text field keeps the box a script gave it** (`_width`, `_height`, `autoSize`), in `Child::bounds`.

## Seams

- **Consumed by [mercs2_engine](mercs2_engine)** — re-exported as `mercs2_engine::gfx`. The engine's `flash` module runs one `Player` per Flash widget the scripts create and routes FSCommands to Lua callbacks; `gfx_pass` draws the draw lists (stencil masks, retail's blend-mode table at `0x00DFDBA8`); `shell` runs the front end on `shell.gfx`.
- **Consumed by [mercs2_probe](mercs2_probe)** through `mercs2_engine::gfx` — the `gfx-golden` and related `gfx-*` subcommands run and render the extracted movies.
- **Reads [mercs2_formats](mercs2_formats)** — `gfx_def::MovieDef` and its characters, matrices and colour transforms.

## See also

- [mercs2_engine](mercs2_engine) — the `flash`, `gfx_pass` and `shell` modules that host the player
- [mercs2_bink](mercs2_bink) — the Bink movies drawn beside the Flash ones on the front end
- [mercs2_ui](mercs2_ui) — the widget tree the Flash widgets live in
- [mercs2_formats](mercs2_formats) — the GFx container and tag decode
- [Kinds-UI-and-Movies](Kinds-UI-and-Movies) — movies as Shipment content
- [Architecture](Architecture)
