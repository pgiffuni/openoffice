# Phase 5 — `NWSetWidgetState` SENSITIVE-bit investigation

Status: **investigation only; recommendation: keep direct flag
manipulation.** No production code changed by this document.
Companion: `phase5-widget-state-inventory.md` §A2.

## 1. Callers (23 sites, all in `salnativewidgets-gtk.cxx`)

All calls pass cache widgets obtained from the `NWEnsure*` helpers
(per-screen `gWidgetData[]`), plus two locals that alias cache widgets:

| Paint function | Widget(s) |
|---|---|
| `NWPaintGTKButton` (`:1138`) | `gBtnWidget` |
| `NWPaintGTKRadio` (`:1288-1289`) | `gRadioWidget`, `gRadioWidgetSibling` |
| `NWPaintGTKCheck` (`:1347`) | `gCheckWidget` |
| `NWPaintGTKScrollbar` (`:1594-1595`) | `scrollbarWidget` (= horiz/vert cache scrollbar), `gBtnWidget` |
| `NWPaintOneEditBox` (`:1902`, `:1905`) | `gBtnWidget`; local `widget` (spin/scrolled/combo-entry/edit-box cache widget selected by part) |
| `NWPaintGTKSpinBox` (`:1989`), `NWPaintOneSpinButton` (`:2080`) | `gSpinButtonWidget` |
| `NWPaintGTKComboBox` (`:2131-2133`) | `gBtnWidget`, `gComboWidget`, `gArrowWidget` |
| `NWPaintGTKTabItem` (`:2330`) | `gNotebookWidget` |
| `NWPaintGTKListBox` (`:2419-2421`) | `gBtnWidget`, `gOptionMenuWidget`, `gScrolledWindowWidget` |
| `NWPaintGTKToolbar` (`:2501`, `:2511`, `:2549`) | `gToolbarWidget`, `gHandleBoxWidget`, `pButtonWidget` (toolbar button cache widget) |
| `NWPaintGTKMenubar` (`:2657`) | `gMenubarWidget` |
| `NWPaintGTKPopupMenu` (`:2731`, `:2787`) | `gMenuWidget`, local `pWidget` |

Every caller is a paint/geometry path (`drawNativeControl` /
`getNativeControlRegion` helpers). None shows or interacts with the
widget itself; state is set purely so the following `gtk_paint_*` /
`gtk_widget_ensure_style` calls render with the requested
enabled/focused/default appearance.

## 2. Cache-widget lifecycle at state-change time

- Creation: `gtk_*_new()` in `NWEnsure*`, then
  `NWAddWidgetToCacheWindow()` → `gtk_container_add` into
  `gDumbContainer` (a `GtkFixed` inside `gCacheWindow`, a
  `GTK_WINDOW_TOPLEVEL`) → `NWInitWidget()`: `gtk_widget_realize()` +
  `gtk_widget_ensure_style()` + flag snapshot (§A2 of the inventory).
- The cache window and container are **realized but never shown**
  (no `gtk_widget_show*` on `gCacheWindow` anywhere in the file).
  Cache widgets are therefore **realized but never mapped**, have no
  exposure events, and are never drawn by GTK itself.
- **No signal handlers are connected to any cache widget**
  (`g_signal_connect` does not occur in
  `salnativewidgets-gtk.cxx` at all).
- Parent chain sensitivity is always TRUE (nothing ever sensitizes
  the cache window/container insensitive).

## 3. `gtk_widget_set_sensitive()` vs raw flag (upstream GTK 2.24)

Semantics from `gtk/gtkwidget.c` `gtk_widget_set_sensitive()`:

1. Early return if the own SENSITIVE flag already has the requested
   value.
2. Sets/clears the `GTK_SENSITIVE` flag bit — identical final bit to
   the raw `GTK_WIDGET_SET_FLAGS/UNSET_FLAGS` in `NWSetWidgetState`
   (snapshot default is sensitive=TRUE; the bit then follows
   `nState & CTRL_STATE_ENABLED` exactly).
3. `gtk_widget_propagate_state()` over children with
   `state_restoration=TRUE`, starting from `saved_state` (enable) or
   current state (disable), gated by parent sensitivity (always TRUE
   here per §2).
4. `gtk_widget_queue_draw()` only if `gtk_widget_is_drawable()`
   (realized **and mapped**) — never true for cache widgets (§2).
5. `g_object_notify(w, "sensitive")` — zero handlers (§2).

Immediately after the flag manipulation, both flows call
`gtk_widget_set_state(widget, nGtkState)`, which re-propagates the
final paint state to children. Final flag word, final widget state,
and final child states are therefore identical; the only differences
are intermediate (child restating in step 3, notify emission), both
unobservable on unmapped, handler-less cache widgets whose rendering
is done by explicit `gtk_paint_*(style, stateType, ...)` calls that
do not consult the widget's sensitivity flag.

Parent inheritance (item 5 of the task): `set_sensitive` computes
`parent_sensitive` from the parent chain for child propagation, but
always sets the widget's *own* bit as requested. With the cache
parent chain permanently sensitive, the inherited contribution never
differs from the raw-flag flow.

## 4. Pixel verification status

Static equivalence argument above covers final flags/state and paint
inputs. A runtime pixel comparison (enabled/disabled button, check,
radio, combo, slider, tab, spinbutton renders under both forms) was
**not performed**: the runnable test tree was lost to environment
resets before this investigation, and rebuilding it solely to confirm
a no-benefit change is not justified. Procedure if ever revisited:
paint each control enabled+disabled+focused+default via
`drawNativeControl` into pixmaps under both forms and diff.

## 5. Recommendation

**Keep direct flag manipulation in `NWSetWidgetState`.**

- Benefit of converting one bit is nil: the snapshot/restore mechanism
  must remain for `GTK_HAS_FOCUS`/`GTK_HAS_DEFAULT` (no GTK2 setters),
  so the function keeps its flag-word structure regardless.
- Equivalence rests on cache-widget specifics (unmapped, handler-less,
  always-sensitive parents, state overridden immediately after by
  `gtk_widget_set_state`). Phase 6 lifecycle work could invalidate
  those preconditions silently if the setter were adopted.
- The raw form makes the paint-only contract explicit: *these widgets
  are never shown; only their flag word is used as paint parameters.*

Phase 5 therefore closes as **documentation-only**: the existing code
is the safest GTK2-compatible implementation for every inventoried
site. No production commit for Phase 5. Proceed to Phase 6 when
scheduled.
