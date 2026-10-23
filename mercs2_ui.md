# mercs2_ui

The owned GUI/HUD state model for the Mercenaries 2 reimplementation — the retained-mode widget tree behind the game's `Hud.*` Lua surface, and the world-space marker set behind `Gui._Marker*`.

**Kind:** library

## Scope

This crate is the owned GUI *state* the HUD scripts drive. Retail runs the HUD as a Scaleform GFx overlay, and its `Hud.*` cfuncs are a retained-mode widget API: script code mints a node, sets its location/colour/visibility/anchoring/viewport, parents it into a tree, and mutates per-kind data. `mercs2_ui` is the handle registry of those nodes with the full property set the Lua reads back, so `Set*` → `Get*` round-trips — a HUD script that hides a widget hides it.

Two owned models, both with **no rendering**:

- **`WidgetTree`** — the retained-mode widget scene graph behind `Hud.*`.
- **`MarkerSet`** — world-space HUD markers (blip / tripwire / disc / 3D / objective) behind `Gui._Marker*`.

Drawing the tree is a separate render pass that consumes this state; `WidgetTree::draw_order` yields the back-to-front handle list it walks.

Owned Lua namespaces: `Hud`, `Pda`, `Gui`, `Marker`, `_GuiInternal`. Code maps: `docs/reverse_engineer/hud_widget_code_map.md` (primary), `scaleform_gfx_class_map.md`, `input_code_map.md`.

## Surface

- **`WidgetTree`** (`widget.rs`): mint (`create`), `delete`, `get`/`get_mut`, parenting (`add_child`/`remove_child`/`remove_all_children`/`children`), z-order (`push_to_front`/`push_to_back`/`draw_order`). Seven `WidgetKind`s (Container/Image/Text/Sprite/Movie/Flash/Minimap), each with a typed per-kind payload (`ImageData`/`TextData`/`SpriteData`/`MovieData`/`FlashData`/`MinimapData`).
  - **Animation queue** (`interpolate` + `tick_animations` + `take_anim_completions`, state in `WidgetAnim`): the `_GuiInternal.InterpolateWidget` tween that `MrxGuiBase` chains its whole GUI off. Values blend linearly and snap exactly to the target on completion. Completions are **queued, not invoked** — the script layer drains them, so the callback that starts the next animation fires on the following tick instead of recursing into a binding. Zero-duration animations complete on the next tick for the same reason.
  - **Movie end-callbacks** (`set_movie_end_callback` + `tick_movies` + `take_movie_end_fires`): a headless completion model. The crate has no Bink decoder, so a playing movie completes on the tick after it starts (its frame counter still advances) rather than leaving `STATE_WAITFORGAME` waiting on a callback that never fires. Callbacks are held as opaque `u32` ids minted by `mint_callback`.
  - **Deterministic dispatch.** Widgets are stored in a `BTreeMap` keyed by handle, so the movie and animation ticks queue callbacks in creation order on every run.
- **`MarkerSet`** (`marker.rs`): `add`/`remove`/`get`/`get_mut`, setters for location, colour, scale, follow-GUID and pulse, and the `_MarkerSetBlipLimit` cap (`blip_limit`, 0 = unlimited).

```rust
use mercs2_ui::{MarkerKind, MarkerSet, WidgetKind, WidgetTree};

let mut hud = WidgetTree::new();
let root = hud.create(WidgetKind::Container);
let label = hud.create(WidgetKind::Text);
hud.add_child(root, label);

let w = hud.get_mut(label).unwrap();
w.location = [64.0, 32.0, 256.0, 48.0]; // a rect, [x1, y1, x2, y2]
w.text.as_mut().unwrap().text = "OBJECTIVE".into();

hud.push_to_front(label);
for handle in hud.draw_order() { let _node = hud.get(handle).unwrap(); }

let mut markers = MarkerSet::new();
let objective = markers.add(MarkerKind::Objective);
markers.set_location(objective, [10.0, 0.0, 20.0]);
markers.set_follow(objective, 0x1000); // 0 = stay pinned to `location`
```

## Seams

- Depends only on [mercs2_core](mercs2_core) and [mercs2_formats](mercs2_formats). No `mlua` dependency — Lua callbacks cross the boundary as opaque `u32` ids the binding layer keys real functions on.
- [mercs2_script](mercs2_script) binds the `Hud.*` and `Gui._Marker*` Lua surfaces onto `WidgetTree` / `MarkerSet` through the `EngineHost::hud` / `hud_ref` / `markers` / `markers_ref` seam. Hosts that return `None` from that seam (smoke/test hosts) make the `Hud.*` mutators no-ops.
- [mercs2_engine](mercs2_engine) owns the instances and re-exports the crate as `mercs2_engine::widgets`.

## Notes / gotchas

- **Widget colour is in the caller's domain, not normalized.** `Widget::color` defaults to `[255.0, 255.0, 255.0, 255.0]` — the game passes D3DCOLOR-style `0..255` components. Do not assume `0.0..=1.0`. (`Marker::color`, by contrast, defaults to `[1.0; 4]`.)
- **`Widget::location` is a rect `[x1, y1, x2, y2]`, not a point.** The game's `Widget:GetLocation()` destructures four coordinates back; returning fewer makes callers compute on a nil. `corrected_location` (the safe-area rect) has the same layout.
- **`COLOR_UNCHANGED` (`-4096.0`) holds a colour channel**, and a `None` rect coordinate holds that coordinate. `-4096` is the sentinel `MrxGuiBase` passes for every channel an animation does not mean to touch; treating it as a target would fade every widget to −4096.
- **Handles are stable, unique and non-zero**, from a monotonic counter, never recycled — a stale handle reads back as `None` rather than aliasing a new node. Callback ids are likewise never reused.
- **Deleting a widget orphans its children rather than deleting them** — `delete()` detaches the node from its parent and clears each child's `parent` link, leaving the children live.
- **`add_child` moves the child** out of any previous parent; self-parenting and unknown handles are ignored.
- **`push_to_back` restamps to `min_z - 1`**, so z drifts negative over repeated calls. Only relative order is meaningful; do not persist z as an identifier.

## See also

- [mercs2_script](mercs2_script) — binds the `Hud.*` / `Gui._Marker*` Lua surface onto these types
- [mercs2_engine](mercs2_engine) — owns the instances; re-exports as `mercs2_engine::widgets`
- [mercs2_core](mercs2_core) — shared primitives this crate depends on
- [mercs2_player](mercs2_player), [mercs2_faction](mercs2_faction) — sibling engine systems
- [Architecture](Architecture)
