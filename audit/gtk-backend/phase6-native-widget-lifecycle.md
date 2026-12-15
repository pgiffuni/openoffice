# Phase 6 — native-widget initialization and lifecycle audit (audit only)

Status: **audit only; no production code changed by this report.**
Baseline: `gtk2` @ `bb285997ab` (trunk `c85d6dd53d` + Phases 1–5 audit
commits). Threading (Strategy B) untouched. All references are to
`main/vcl/unx/gtk/gdi/salnativewidgets-gtk.cxx` unless noted.

## 1. Lifecycle overview

```
create_SalInstance (gtkinst.cxx:208)
  -> GtkData::initNWF() (:392)                      [once per process]
       maNWFData flags; gWidgetData sized by screen count;
       per-screen NWPixmapCacheList created;
       KDE env only: NWEnsureGTKButton(0) early
first native paint/geometry per control type
  -> NWEnsureGTK<Widget>(nScreen)  (null-checked, once per screen+type)
       gtk_*_new()  ->  NWAddWidgetToCacheWindow()
           lazy gCacheWindow (TOPLEVEL) + gDumbContainer (GtkFixed),
           both realized, never shown
           gtk_container_add(widget)        [floating ref sunk]
           NWInitWidget(): realize -> ensure_style -> flag snapshot
steady state: paint paths reuse widgets via NWSetWidgetState + gtk_paint_*
shutdown: X11SalInstance::~X11SalInstance (salinst.cxx:135)
  -> GtkData::deInitNWF() (:446)
       destroy cache window (whole hierarchy), menu, tooltip popup;
       delete pixmap caches; clear flag map + widget vector
  -> delete SalData
```

`initNWF()` is called exactly once, from `create_SalInstance`
(`gtkinst.cxx:208`), and `deInitNWF()` exactly once, from
`X11SalInstance::~X11SalInstance` (`salinst.cxx:135`), before
`delete pSalData`. The application architecture therefore guarantees a
single init→use→teardown cycle per process; guarantees relying on this
are documented as such below rather than hardened defensively.

## 2. Ownership / reference counting

GTK2 contract applied: `gtk_*_new()` returns a floating reference
(refcount 1, floating); `gtk_container_add()` sinks it (the container
owns the widget); `gtk_widget_destroy()` on a container destroys the
whole hierarchy and drops all child references.

| Object | Creator | Owner after creation | Explicit ref held by cache? | Released by | Destroyed via |
|---|---|---|---|---|---|
| `gCacheWindow` (per screen) | `gtk_window_new(TOPLEVEL)` in `NWAddWidgetToCacheWindow` (`:3767`) | cache struct pointer (floating ref adopted by convention) | No | `deInitNWF` | `gtk_widget_destroy` (`:455`) |
| `gDumbContainer` (`GtkFixed`) | `gtk_fixed_new()` (`:3774`), added to cache window | cache window | No | with window | cascade |
| Cache widgets (button/radio/check/scrollbars/edit/spin/combo/notebook/option-menu/scrolled/toolbar(+2 buttons)/handlebox/menubar/progress/treeview/scales/arrow-dropdown) | `gtk_*_new()` in `NWEnsure*`, then `NWAddWidgetToCacheWindow` | `gDumbContainer` (floating sunk on add) | No (`g_object_ref` occurs only for pixmap cache objects, `:295`) | with cache window | cascade from `:455` |
| `gArrowWidget` | `gtk_arrow_new()`, added to `gDropdownWidget` (`:3844`) | dropdown toggle button | No | with dropdown | cascade |
| Combo `entry` child | internal to `gComboWidget` | combo box | No | with combo | cascade |
| `gMenuWidget` + 4 menu items | `gtk_menu_new()` + items appended (`:3989-4000`) | menu shell owns items; cache pointer owns menu's floating ref | No | `deInitNWF` | `gtk_widget_destroy` (`:457`) — disjunct hierarchy, not in cache window |
| `gMenubarWidget` + item | `gtk_menu_bar_new()` via `NWAddWidgetToCacheWindow` (`:3973`) | dumb container | No | with cache window | cascade |
| `gTooltipPopup` | `gtk_window_new(POPUP)`, realized, named `gtk-tooltips` (`:4013`) | cache struct pointer (floating ref adopted) | No | `deInitNWF` | `gtk_widget_destroy` (`:459`) — disjunct top-level |
| Pixmap caches (`gNWPixmapCacheList`, tab items/pages) | `new` in `initNWF` (`:417`) / lazily (`:2252`) | `gWidgetData` slot | C++ ownership | `deInitNWF` | `delete` (`:460-465`), pixmaps `g_object_unref`'d in their dtors |

Verified properties:

- **No double destroy:** the three `gtk_widget_destroy` calls in
  `deInitNWF` target disjoint hierarchies (cache window incl.
  menubar/dropdown/arrow subtree; detached menu; detached tooltip
  popup). Menu items are destroyed only via their menu; the arrow
  only via its dropdown. The code comment at `:452` states exactly
  this invariant and the creation sites confirm it.
- **No retained widget references:** beyond the initial floating
  reference (sunk by container add, or adopted by the cache pointer
  for the two top-level windows), the cache holds no `g_object_ref`.
  `g_object_ref/unref` in this file applies only to `GdkPixmap` cache
  objects (`:290-295`, `:886`, `:1691-3645` paint temporaries).
- **No widget outlives its parent in reachable cache state:**
  `gWidgetData` entries are cleared (`vector::clear()`) immediately
  after destruction in the same `deInitNWF` call, on the shutting-down
  main thread; no paint path can run concurrently (SolarMutex
  lifecycle: `deInitNWF` runs from the SalInstance destructor before
  the yield mutex is deleted, `salinst.cxx:135-145`).

## 3. Initialization ordering

`NWInitWidget` (`:3751`): `gtk_widget_realize()` →
`gtk_widget_ensure_style()` → flag snapshot. `NWAddWidgetToCacheWindow`
(`:3760`): lazy cache window + container creation (both realized),
`gtk_container_add()`, then `NWInitWidget()`.

- Realize-before-ensure-style is the safe GTK2 order (style attaches
  to the realized widget; ensuring style on an unrealized widget is
  immediately redone at realization). Snapshot last captures the
  post-style default flag word that `NWSetWidgetState` restores.
- Container-add before realize is required for the widget to inherit
  the container's realization; current order satisfies it.
- Exceptions to the uniform pattern (see §5): `gArrowWidget` is
  realized manually without `NWInitWidget` (no snapshot);
  `gTooltipPopup` is realized + style-ensured without snapshot;
  menu items get `NWInitWidget` individually although owned by the
  menu. None of these is reordered here — no demonstrated ordering
  defect exists for any widget type.

## 4. Global cache bookkeeping

- `gWidgetData` (`std::vector<NWFWidgetData>`, `:149`): sized once in
  `initNWF` from `GetScreenCount()` (`:415`); entries value-initialized
  to NULL. `NWEnsure*` fills slots lazily, null-checked, so repeated
  calls never duplicate widgets or references. Per-screen vectors mean
  screens never share widget state.
- `gWidgetDefaultFlags` (`unordered_map<sal_IntPtr, guint>`, `:148`,
  pointer-sized keys — the Phase 2 fix): written only by
  `NWInitWidget` (`:3757`), read only by `NWSetWidgetState` via
  `operator[]` (`:3734`), cleared only in `deInitNWF` (`:467`).
  Entries are never removed individually because widgets are never
  individually destroyed during the cache lifetime (§2) — keys cannot
  dangle or be reused by a different widget while the cache lives.
- Pixmap caches: per-screen list created in `initNWF`; tab caches
  created lazily at first tab paint (`:2252`); all deleted and nulled
  in `deInitNWF`.
- Screen-count growth after `initNWF` is not handled (vector sized
  once; `m_nScreen` indexes unchecked). Under the Xinerama model used
  here the X screen count does not grow after display connection
  (monitor hotplug changes monitors, not screens), so this is a
  documented theoretical bound, not a demonstrated defect.
  **INVESTIGATE (low priority, no reproducer).**

## 5. Partial initialization and teardown

- `NWEnsure*` stores the new widget pointer **before**
  `NWAddWidgetToCacheWindow` completes. If creation/realization failed
  (NULL widget, allocation failure), the slot would hold NULL or a
  partially initialized widget and every later use would skip retry
  (null check sees non-NULL) or dereference partial state. In GTK2
  practice `gtk_*_new` failure is fatal-class (OOM/type errors abort
  via criticals) and no recovery path exists anywhere in the backend;
  this matches the surrounding GTK2 programming model. **SAFE by
  convention; no speculative recovery added.**
- `initNWF` called twice without `deInitNWF` would assign a fresh
  `gWidgetData` vector, leaking the previous cache-window hierarchy
  (destructors of the struct are trivial; no widget destroy). The
  application lifecycle (§1) makes this unreachable. **INVESTIGATE
  (documented guarantee, no guard added).**
- `deInitNWF` is idempotent: after the first call the vector/map are
  empty and a second call is a no-op. Re-init after deInit is
  structurally supported (fresh vector, NULL slots) but never
  exercised by the application lifecycle.
- Teardown order is correct: children die with parents via cascade;
  disjunct hierarchies destroyed explicitly; C++ pixmap caches deleted
  after widgets; maps/vector cleared last. No signal handlers exist
  on cache widgets (§6), so no callback can fire into freed widgets
  during teardown.

## 6. Phase 5 invariant verification

| Phase 5 assumption | Verified in current source |
|---|---|
| Cache widgets unmapped | **True.** Cache window/container realized but never shown; widgets never mapped (menubar widget is `gtk_widget_show()`n at `:3976` but its parent cache window is never shown, so it stays unmapped). |
| Parent chain sensitive | **True.** Nothing ever insensitizes the cache window/container. |
| No signal handlers | **True.** No `g_signal_connect` in the file. |
| State set for manual `gtk_paint_*` | **True.** All 23 `NWSetWidgetState` callers are paint/geometry paths (§1 inventory); paints use explicit `GtkStateType` + widget style. |
| Cache not repurposed interactively | **True.** No event handlers, no grab/focus calls on cache widgets; geometry queries (`gtk_widget_size_request` on menubar :999) are read-only. |

One related gap found: `gArrowWidget` and the combo `entry` child
never pass through `NWInitWidget`, so they have no
`gWidgetDefaultFlags` snapshot. `NWSetWidgetState` on them inserts a
0 entry via `operator[]`; `GTK_WIDGET_SET_FLAGS(w, 0)` is a no-op OR,
and only the three state bits are ever mutated there, so the missing
snapshot is benign today. **INVESTIGATE (consistency only; optional
future cleanup is to snapshot them in their ensure functions).**

## 7. Findings

**SAFE (correct, retain):**
- Disjoint-hierarchy teardown; no double-destroy; no retained extra
  references; cascade ownership consistent from creation to deInit.
  (`:446-468`, `:3760-3783`, `:3989-4023`)
- Single init/teardown per process by architecture
  (`gtkinst.cxx:208`, `salinst.cxx:135`); idempotent ensure functions;
  idempotent `deInitNWF`.
- Realize → ensure-style → snapshot ordering. (`:3751-3758`)
- Phase 5 invariants (unmapped, sensitive parents, no handlers,
  paint-only use) hold throughout the subsystem.

**INVESTIGATE (no demonstrated defect):**
- Missing flag snapshots for `gArrowWidget` and combo `entry`
  (benign per §6; consistency cleanup only).
- Screen-count growth after `initNWF` (theoretical OOB via
  `gWidgetData[m_nScreen]`; unreachable under Xinerama screen model).
- Theme-change path: flag snapshots predate theme changes; styles are
  re-ensured ad hoc in paint paths; pixmap caches are notified
  (`:729`). Benign by inspection, untested on this build.
- Partial-initialization poisoning style of `NWEnsure*` (pointer
  stored before add/init completes) — conventional GTK2, no recovery
  anywhere in the backend; document only.

**CHANGE CANDIDATE:** none. No concrete defect or worthwhile safety
improvement was found that meets the bar for a production change in
this phase. In particular, adding re-init guards, screen-growth
handling, or snapshot calls for arrow/entry would be speculative
hardening against unreachable states.

## 8. Suggested implementation commits

None. If a future phase touches this file for other reasons, the only
candidate worth bundling is the arrow/entry snapshot consistency item
above, as its own one-function change with paint verification.

## 9. Runtime validation plan (for a later implementation phase)

1. First paint of every control type (button, radio, check, scrollbar,
   edit, spin, combo, tab, listbox, toolbar, menubar, popup menu,
   tooltip, progress, treeview, slider) with enabled/disabled/
   focused/default states — exercised largely by the threading-phase
   traces; re-run on the Phase 6-affected build if any change is made.
2. Repeated painting reusing existing cache widgets (no duplicate
   creation): count `NWEnsure*` creations via trace or logging.
3. Shutdown with populated cache + restart (recovery dialog aside):
   clean exit, no GTK criticals (`G_DEBUG=fatal-criticals`).
4. Multiple screens where available (Xinerama 2-screen): per-screen
   widget creation and isolation.
5. Repeated application startup/exit cycles (5×) for leak accumulation
   (`G_SLICE=always-malloc` + valgrind optional, slow).
6. Reinitialization after teardown: **not supported by application
   lifecycle** — test only via a harness if ever needed; do not add
   production support speculatively.

Memory diagnostics worth enabling in any runtime pass:
`G_DEBUG=fatal-criticals` (refcount/assertion criticals),
`G_SLICE=always-malloc` (slice allocator debugging).

## 10. Source references for material findings

- Struct/globals: `salnativewidgets-gtk.cxx:66-149`
- `initNWF`: `:392-444` (screen sizing `:415`, early button `:423`)
- `deInitNWF`: `:446-468`; shutdown caller `salinst.cxx:135`
- `NWInitWidget`: `:3751-3758`; `NWAddWidgetToCacheWindow`: `:3760-3783`
- Ensure functions: `:3785-4053` (menu `:3986`, tooltip `:4010`,
  menubar `:3970`, toolbar `:3936`, arrow `:3837`, slider `:4042`)
- `NWSetWidgetState`: `:3728-3744`; flag map accesses `:3734`, `:3757`,
  clear `:467`
- Pixmap cache creation: `:417`, `:2252-2253`; deletion `:460-465`
