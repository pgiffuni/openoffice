# Phase 7 — GTK/GDK ownership and lifetime audit (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `d745aeeffa` (Phase 6 commit present in history;
working tree clean except pre-existing untracked
`audit/ms-odrawxml-d5.7/`). Threading (Strategy B) untouched.
Ownership contracts verified against GTK 2.24 sources/headers
(`gtk-2-24` branch `gtk/gtkwidget.c`, `gdk/gdk.h`, installed
2.24.33 headers) where noted.

Classes used below: **Owned** (code holds a reference it must release),
**Container-owned** (parent/container controls lifetime),
**Borrowed** (no reference taken; validity tied to owner's lifetime),
**Value/resource handle** (explicit destroy/unref operation),
**Unclear** (source + GTK2 contracts insufficient).

## 1. Windows and widget-associated objects

| Object | Creation | Classification | Release/destroy | Evidence |
|---|---|---|---|---|
| Normal top-level `m_pWindow` | `gtk_widget_new(GTK_TYPE_WINDOW, ...)` (`gtkframe.cxx:810`) | Owned (floating ref adopted by frame; sunk on show) | `gtk_widget_destroy` in dtor (`:458`) and `createNewWindow` teardown (`:2467`), pointer nulled after (`:2469`) | Single destroy path per lifetime; re-creation after teardown via `createNewWindow` |
| Popup/float `m_pWindow` | `gtk_window_new(GTK_WINDOW_POPUP)` (`:945`) | Owned (floating) | same destroy sites | 〃 |
| Embedded plug `m_pWindow` | `gtk_plug_new(aWindow)` (`:937`), `bWindowIsGtkPlug` | Owned widget; the XID window itself belongs to the container application | `gtk_widget_destroy` destroys the plug widget only (`:458`) | Correct: plug destroy does not destroy the foreign shell window |
| Child frame window | `gtk_event_box_new()` (`:800`) | Owned (floating) | same destroy sites | 〃 |
| `m_pFixedContainer` | `g_object_new(ooo_fixed_get_type())` added into `m_pWindow` in `InitCommon` (`gtkframe.cxx:591-592`) | Container-owned (child of `m_pWindow`) | destroyed **explicitly first** (`:454`, `:2465`), then parent — child destroy unparents safely, no double destroy | Order is child→parent in both teardown sites |
| `GdkWindow*` from `gtk_widget_get_window()` / `->window` (`:700`, `:3287`, `getGdkWindow()`) | borrowed from widget | **Borrowed** — owned by the widget while realized | none (never unref'd) | Consumers are frame-scoped (display registration, graphics drawable); frame dtor detaches graphics (`SetDrawable(None)`, `:419-426`) and deregisters windows before widget destruction |
| Foreign parent/top-level `GdkWindow` | `gdk_window_foreign_new_for_display()` (`:932`, `:956`) — returns a new reference | **Owned reference** | `g_object_unref` in dtor (`:461-463`) and teardown (`:2478-2484`, nulled after) | Balanced; events mask set on owned ref only |
| `m_pIMContext` | `gtk_im_multicontext_new()` (`gtkframe.cxx:3376`) | Owned | `g_object_unref` in IMHandler dtor (`:3407`); temporary `g_object_ref/unref` around `filter_keypress` calls (`:3524-3533`, `:3562-3564`) to survive context destruction during synchronous IM signals | Both patterns verified at sites |
| Session proxy | `g_dbus_proxy_new_sync` (`:2024`, `:2077` region) | Owned | `g_object_unref` after use | Balanced at both sites |
| Icon list | locally built `GList` of `bitmapToPixbuf()` results (`gtkframe.cxx:1213-1217`) | Owned pixbufs (+1 each from `bitmapToPixbuf`) | `gtk_window_set_icon_list` (window takes its own references), then `g_list_foreach(..., g_object_unref)` + `g_list_free` (`:1219-1220`) | Correct create/set/release pairing |
| `GtkSalObject::m_pSocket` | `gtk_socket_new()` (gtkobject) | Owned (floating); XID plug foreign window is borrowed | `gtk_widget_destroy` in dtor (`gtkobject.cxx:93`); `signalDestroy` nulls the pointer (`:203`, Phase-2 audit) so dtor after external destroy is safe | Single destroy path guarded by the nulling handler |
| Cache-window hierarchy, menu, tooltip | see Phase 6 report §2 | Container-owned / adopted floating | `deInitNWF` cascade + explicit disjunct destroys | Phase 6 §2 verified; not repeated here |

## 2. GDK drawables, pixmaps, GCs, regions, cursors

| Object | Creation | Classification | Release | Evidence |
|---|---|---|---|---|
| Frame `GdkDrawable` (`GtkSalGraphics::m_hDrawable`, inherited X11SalGraphics) | borrowed from frame `GdkWindow`/pixmap | **Borrowed** from frame window | detached (`SetDrawable(None)`) in frame dtor before widget destroy (`gtkframe.cxx:419-426`) | Phase 4 retained-graphics semantics preserved |
| Background pixmap `m_hBackgroundPixmap` | X11 `XCreatePixmap` (frame code) | Value/resource handle | `XSetWindowBackgroundPixmap(None)` + `XFreePixmap` in dtor (`:443-449`) | Paired |
| Clip `GdkRegion` | `gdk_region_new()` (frame) | Owned | `gdk_region_destroy` in dtor (`:440`) and teardown | Paired |
| Native-paint pixmaps | `gdk_pixmap_new` (`salnativewidgets-gtk.cxx:2320`, `:3637`) | Owned (+1) | `g_object_unref` (`:886`, `:1691-2012` sites, `:3643`) | Temporary pixmaps released at all exit paths inspected; error-path unref at `:3643` before early return |
| Paint GC `pPixmapGC` | `gdk_gc_new(pPixmap)` (`:3638`) | Owned | `g_object_unref` (`:3645`, `:3659`) | Paired on both paths |
| Pixmap cache entries | `NWPixmapCacheData::SetPixmap` refs on store (`:290-298`) | Owned (+1 stored ref) | `SetPixmap(NULL)` unrefs previous; element dtor calls `SetPixmap(NULL)` (`:250-251`) so `delete[] pData` releases all | No leak on cache destruction or `SetSize` replacement (`:266` `delete[]` runs element dtors) |
| Cursors (`m_aCursors[]`, gtkdata) | `gdk_cursor_new_for_display` / `new_from_pixmap` (`gtkdata.cxx:339-479`) | Owned, cached per cursor type | `gdk_cursor_unref` for all slots in dtor (`:85`) | Check `getCursor` return: borrowed from cache (no extra ref taken by callers — verified pattern: callers pass to `gdk_window_set_cursor` which refs internally) |

## 3. Styles, fonts, Pango

- `GtkStyle*` from `widget->style`/`GTK_WIDGET_STYLE` and
  `pStyle->font_desc`: **Borrowed** — owned by the widget/RC style
  system; never unref'd in the backend (correct). `font_desc` fields
  are borrowed `PangoFontDescription` sub-objects; only getters are
  called (`salnativewidgets-gtk.cxx:3435-3439`). No
  `pango_layout_new`/`pango_font_description_new` ownership sites
  exist in the GTK backend (text layout is generic VCL/X11 code).
- `gtk_widget_ensure_style()` calls (cache widgets, paint paths)
  return borrowed styles; no release required.

## 4. Clipboard and drag-and-drop

- No `gtk_clipboard_*`, `gdk_selection_*`, `gtk_drag_*`, or
  `gdk_drag_*` call sites exist in `main/vcl/unx/gtk/**`
  (`git grep` empty). Clipboard/DnD in this backend operate on the
  frame `GdkWindow` via the generic X11 selection machinery
  (`X11SalDisplay` watches): selection-owner windows are the frame
  windows above (borrowed, §1), and no GDK selection/clipboard
  objects are created or leaked by GTK-backend code.
- External Xdnd arrival goes through the frame window's GDK event
  filter (`filterGdkEvent`, borrowed event structs) — no retained
  references. Runtime Xdnd remains untested (Phase 6 gap), but no
  ownership defect is visible statically.

## 5. Displays, screens, ATK

- `GdkDisplay`/`GdkScreen` pointers (`gdk_display_get_default()`,
  `gdk_display_get_screen(...)`): **Borrowed singletons** — correctly
  never unref'd anywhere in the backend.
- ATK layer (`main/vcl/unx/gtk/a11y/*`): wrapper objects are
  ref-counted by design with paired sites — factory refs the
  accessible on registration (`atkfactory.cxx:138`), listener holds
  `mpWrapper` ref from ctor to dtor (`atklistener.cxx:49-89`),
  relation/set temporaries unref'd at each site (`atkwrapper.cxx:499-503`,
  `atkutil.cxx:472`), parent ref taken during removal notification
  (`atkwrapper.cxx:419`, released by the listener machinery).
  Classification: **Owned/borrowed per site as noted; INVESTIGATE**
  for runtime balance (paired by inspection; ATK runtime remains
  untested — no AT-SPI bus in the test environment, Phase 6 gap).
  No ownership defect is demonstrated statically in the ATK layer;
  a refcount leak here would require runtime instrumentation
  (e.g. `G_SLICE=always-malloc` + ATK tree walks under a test AT-SPI
  client) to confirm or refute.

## 6. Findings

**SAFE (correct, intentionally retained):**

- Frame window lifecycle: every creation form (event box, generic
  `GTK_TYPE_WINDOW`, popup, plug) is destroyed exactly once through
  the two teardown sites, with the fixed container destroyed before
  its parent and foreign-window references unref'd after
  deregistration (`gtkframe.cxx:446-463`, `:2465-2484`).
- Borrowed `GdkWindow`/drawable/style/font pointers are never
  unref'd and never outlive their owners: graphics are detached
  (`SetDrawable(None)`) before widget destruction; deregistration
  precedes destruction in both teardown paths.
- Temporary owned objects (pixmaps, GCs, regions, cursors, IM
  context temporaries, session proxies, icon pixbufs) are
  released on all inspected exit paths, including error returns
  (`salnativewidgets-gtk.cxx:3643-3659`).
- Pixmap caches release stored pixmap references on replacement,
  resize, and destruction via element dtors (`:250-251`, `:266`,
  `:290-298`).
- Cache-widget ownership (Phase 6): container-owned, cascade-destroyed,
  no double destroy, no retained extra references.

**INVESTIGATE (no demonstrated defect):**

- ATK refcount balance (above): paired by inspection at every site
  checked; runtime confirmation needs an AT-SPI client environment.
- Frame recreation (`createNewWindow`, `:2465-2490`) destroys and
  recreates the widget hierarchy while the `GtkSalFrame` object
  persists: any external borrowed `GdkWindow` from the old hierarchy
  would dangle, but all internal consumers re-obtain it via
  `getGdkWindow()` after recreation and the frame deregisters the
  old XWindow first. No stale-borrower path was found; listed here
  because it is the one place widget identity changes under a
  persistent owner.

**CHANGE CANDIDATE:** none. No concrete lifetime defect (leak,
double-release, use-after-free, or dangling cache entry) was
demonstrated in the GTK2 backend. The ownership model is consistent:
the backend owns exactly what it creates (windows, pixmaps, GCs,
regions, cursors, foreign-window refs, IM context, proxies) and
borrows everything else (display/screen singletons, widget-owned
`GdkWindow`s and styles, event structs).

## 7. Runtime validation plan (for a later phase; none performed here)

This audit ran no rebuilt tree (Phase 6 build was lost to environment
resets; previous runtime traces remain in
`../gtk-threading/runtime-coverage.md`). If ownership-related changes
are ever proposed, validate with:

1. `G_DEBUG=fatal-criticals` + `G_SLICE=always-malloc` startup →
   document open → menu/dialog/picker cycles → shutdown, watching
   for criticals (double-unref, use-after-free in GTK).
2. Repeated frame recreation (open/close documents, float/popups)
   checking for leaked `GdkWindow`/pixmap counts via
   `gdk_window_get_debug_info` equivalents or process RSS stability.
3. ATK: AT-SPI2 bus (e.g. `at-spi2-registryd` under Xvfb) driving
   tree walks + focus notifications; monitor wrapper refcounts.
4. External Xdnd drop from a second X client (e.g. `xdnd` test
   source) asserting no stale frame-window references.
5. Valgrind (slow, optional) on a short startup/picker/cancel/exit
   script for invalid reads/writes around teardown.

These are recommendations only; no code is changed on their basis in
this phase.
...[truncated 1353 chars]