# Phase 10 — GDK drawable and graphics API audit (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `163bbe381a` (Phases 5–9 disposition commits
present). Threading (Strategy B) and Phase 4 graphics-lifecycle
semantics are preserved and not re-decided here. GTK2 baseline per
Phase 9 disposition: effective target GTK+ 2.24.33, configure minimum
retained at `gtk+-2.0 >= 2.4`.

## 1. Drawable and window access inventory

The GTK backend performs **no raster painting through GDK**
(`gdk_draw_*`: 0 call sites). All raster output is generic X11
(`X11SalGraphics`, Xlib drawables) plus theme painting
(`gtk_paint_*`, §3). GDK is used for window management and theme
pixmaps only:

| API family | Sites | Form |
|---|---|---|
| `gdk_window_foreign_new_for_display` + `gdk_window_set_events` | `gtkframe.cxx:932-933, 956-957` | Owned refs (Phase 7) |
| `gdk_window_focus`, `gdk_window_set_cursor`, `gdk_window_get_pointer`, `gdk_window_get_frame_extents`, `gdk_window_shape_combine_region` | `gtkframe.cxx:2137, 2168, 2264, 2535, 2562, 2859, 3076`; `gtkobject.cxx:100,129` | Current GTK2 window APIs; no deprecated scalar variants (`gdk_window_move/resize` are macros in 2.x) |
| `gdk_drawable_get_screen/depth/colormap`, `gdk_screen_get_number` | `gtkdata.cxx:236,331`; `salnativewidgets-gtk.cxx:3654-3655, 3686-3687` | Current getters; `GdkScreen` API is 2.2-era |
| `GDK_WINDOW_XWINDOW/XID`, `GDK_DRAWABLE_XID` macros | 0 remaining | Converted in Phase 8 step 1 (`6429049341`) |
| `gtk_widget_get_window()` | `gtkobject.cxx:57,100,129` | Since 2.14 — accepted under the 2.24.33 effective baseline (Phase 9) |
| `->window` field reads | `gtkframe.cxx:700, 3287` | Kept per Phase 5/9 (2.14 accessor vs 2.4 configure floor; accepted-baseline note in Phase 9 doc) |

No direct `GdkDrawable`/`GdkWindow` struct-field access exists
(opaque types in GTK2); the only struct-field window reads are the
two `->window` sites above.

## 2. Graphics object lifecycle

`GtkSalGraphics : public X11SalGraphics` (`gtkgdi.hxx:34`), implemented
in `salnativewidgets-gtk.cxx` + generic X11 graphics.

- **Acquisition:** `GtkSalFrame::getGraphics()` (`gtkframe.cxx:1029-1042`)
  checks out the per-screen slot: sets `bInUse`, lazily constructs
  `GtkSalGraphics(m_pWindow)` + `Init(this, getXWindow(), m_nScreen)`,
  or **rebinds a retained instance** via `SetWindow(m_pWindow)` +
  `SetDrawable(getXWindow(), m_nScreen)`. Retained-but-idle graphics
  (`pGraphics != NULL && !bInUse`) are valid and reused — the Phase 4
  rule, preserved.
- **Release:** `releaseGraphics()` (`:1054-1056`) only clears
  `bInUse`; the object and its drawable binding persist for reuse.
- **Frame destruction:** dtor detaches every slot first —
  `SetDrawable(None, m_nScreen)` + `bInUse=false` for all screens
  (`:417-422`) — before window deregistration/destruction. No
  graphics object retains a drawable from a dying frame (Phase 7
  invariant).
- **Frame recreation** (`createNewWindow` teardown `:2446-2490`):
  old XWindow deregistered, hierarchy destroyed, graphics slots
  retained; new XWindow then rebinds every retained slot via
  `SetDrawable(getXWindow(), m_nScreen)` (`:1795-1798` in the
  screen-update path). Same retained-rebind pattern as Phase 4.
- **Screen change:** `moveToScreen` (called from `SetScreenNumber`)
  rebinds all graphics slots to the (new) X window (`:1795-1798`);
  `updateScreenNumber()` follows. Display-level size/monitor signals
  (`gtkdata.cxx:174-184`, no-grab handlers noted in Phase 2) update
  `SalDisplay` screen geometry and post `DISPLAYCHANGED`; hooked-mode
  `ThreadsEnter` coverage makes those callbacks safe (Phase 2/6).

`GtkSalGraphics::~GtkSalGraphics()` (`:53`) only nulls `m_pWindow`;
pixmap/GC resources are owned by the generic X11 base and by the
per-call temporaries in §3, released there.

## 3. Offscreen pixmap painting (the only GDK drawable creation)

Two creation sites, both owned-reference pixmaps released by callers:

1. `NWGetPixmapFromScreen()` (definition `:3631`; callers at
   `:759`, `:1582`, `:1971`, `:2894`): `gdk_pixmap_new(drawable, w, h, -1)` +
   `gdk_gc_new()`, screen background copied in via generic
   `CopyScreenArea`, GC unref'd immediately, pixmap ownership
   transferred to caller (unref after `NWRenderPixmapToScreen` at
   every site — Phase 7 verified pairing).
2. `NWRenderPixmapToScreen()` (definition `:3670`): creates pixmap+GC copy-back
   path with `gdk_x11_gc_get_xgc` clip GC; both unref'd on all paths
   (`:3643-3659`, including the error return).

Tab-item/tab-page paints additionally create a scratch pixmap
via `gdk_pixmap_new(NULL, w, h, visualDepth)` (`:2320`) filled with
`gtk_paint_flat_box` before the cached render — same owned-temporary
pattern. Selection between direct-to-window and offscreen painting is the
`bNeedPixmapPaint` flag: set for the KDE3 theme-engine clip bug
(`initNWF`, `:429`) or `SAL_GTK_USE_PIXMAPPAINT`
(`:434`), off by default. Pixmap-cached paints (tab items/pages)
store an owned reference via `NWPixmapCacheData::SetPixmap`
(ref on store, unref on replace/destroy — Phase 7 §2) and hand out
borrowed pointers on cache hits (no ref taken by the hit path;
rendering does not unref borrowed pixmaps).

`gdk_pixmap_new`/`gdk_gc_new` are deprecated only in GTK3 (cairo
surfaces); in GTK2 they are the current pixmap/GC creation APIs.
**Keep** (Phase 9 disposition).

## 4. Clipping and invalidation

- `GtkSalGraphics::setClipRegion` (`:481-486`) stores a VCL `Region`
  copy in `m_aClipRegion` and delegates the X11 clip to the generic
  base; `ResetClipRegion` clears both.
- `drawNativeControl` derives the paint clip list from
  `m_aClipRegion` (or the control rect when null, `:736-769`) and
  passes per-rectangle `GdkRectangle` clips to every `gtk_paint_*`
  call — clipping is rectangle-list based, never GDK-region based in
  the GTK paint paths. No `gdk_region_*` graphics clipping sites
  exist besides frame shape/decoration regions (`m_pRegion`,
  `gdk_region_destroy` in dtor — Phase 7).
- Invalidation is VCL-driven (`CallCallback(SALEVENT_PAINT)` from
  expose/timeout paths); `gtk_widget_queue_draw` does not occur in
  the backend (0 sites), so no GTK-side redraw scheduling interacts
  with either.

## 5. Findings

**SAFE (retain):**
- X11-first raster model with GDK confined to window management and
  theme pixmaps; no `gdk_draw_*` usage to modernize.
- Retained-graphics rebinding on frame recreation and screen change
  (all slots, before any paint reuse); detach-before-destroy in the
  frame destructor.
- Pixmap/GC temporaries paired on success and error paths; pixmap
  cache references released by element dtors.
- Clip handling is single-sourced through `m_aClipRegion` →
  clip-list rectangles; no divergent GDK clip state.

**INVESTIGATE (no demonstrated defect):**
- Screen-count growth after `initNWF` (Phase 6 §4, carried over):
  `gWidgetData` and frame graphics slot arrays are sized once;
  unreachable under the Xinerama screen model.
- Theme-change style/flag staleness for retained graphics (Phase 6
  §5): styles re-ensured ad hoc in paint paths; no stale-drawable
  path found, but not runtime-verified on this build.
- `NWGetPixmapFromScreen` depth `-1` (default depth) vs explicit
  visual depth at the tab-pixmap site (`:2320` uses display visual
  depth): both internally consistent per site; no mismatch found.

**CHANGE CANDIDATE:** none. No deprecated drawable/window API is in
use that has a GTK2 successor; the remaining `gdk_pixmap_new`/
`gdk_gc_new`/`->window` forms are the Phase 5/8/9-documented keeps.

## 6. Runtime validation plan (later phase; none performed here)

On a rebuilt tree: first paint of every native control (button,
check, radio, combo, scrollbar, tab, listbox, toolbar, menubar,
popup menu, slider, treeview, progress) in enabled/disabled/
focused/pressed/selected states, direct vs pixmap (`SAL_GTK_USE_PIXMAPPAINT=1`)
paths; monitor/screen change (RandR resize) with repaint check;
frame recreation (open/close documents, float↔dock) checking
retained-graphics rebinding; shutdown with populated pixmap caches.
Enable `G_DEBUG=fatal-criticals` for the run.
