# Phase 13 — frame/window lifecycle and recreation audit (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `e61400f40a` (Phase 12 complete; Phase 11
`m_nFloats` fix `fd89cba4d9` in tree). Threading untouched.

## 1. Construction paths

Two constructors (`gtkframe.cxx:385`, `:400`) initialize members by
assignment (no init list), register with the display, then delegate:

- `Init(SalFrame* pParent, sal_uLong nStyle)` — normal frames:
  creates the window hierarchy via `createNewWindow` logic +
  `InitCommon()` (`:546`): 19 signal connections, member defaults
  (incl. `m_hBackgroundPixmap = None`, `:576`),
  `gtk_widget_set_app_paintable`/double-buffered/redraw-off,
  event mask, fixed container creation+add+show, IMHandler creation
  (`new IMHandler(this)`, `:2334`).
- `Init(SystemParentData*)` (`:929`): embedded frames — foreign
  parent/top-level wrapping (`gdk_window_foreign_new_for_display`),
  `GtkPlug` when XEmbed supported else a popup window reparented
  into the foreign parent (`XReparentWindow`, `:969`), then
  `InitCommon()`.

Partial initialization: `Show()` null-guards `m_pWindow`;
the destructor null-guards every resource (graphics slots, region,
background pixmap, IM handler, widgets, foreign refs). GTK2 widget
creation failure is fatal-class (critical + abort), so there is no
recoverable partial-construction state to handle beyond those guards.

## 2. `createNewWindow()` — the recreation path

Callers: `SetScreenNumber` (`:1832`), `ShowFullScreen` Xinerama
branch (`:1863`, `:1900`), child recursion inside `createNewWindow`
itself (`:2519`), and reparenting (`:2528`).

Sequence (`:2410-2535`):

1. `bWasVisible = GTK_WIDGET_MAPPED(m_pWindow)` (unchecked deref —
   callers guarantee a constructed frame); `Show(sal_False)` if
   visible (balances `m_nFloats` via Phase 11 fix).
2. Target screen resolution (clamp + root-window parent detection).
3. **Teardown:** graphics `SetDrawable(None)` all slots (objects
   retained), IMHandler delete+null, region destroy, window
   deregistration (own + foreign IDs), `decFloatGrabCount()`,
   fixed-container + window destroy, pointer/ID nulling,
   foreign-ref unref+null.
4. **Reinit:** `Init(parent)` or `Init(SystemParentData)` →
   `InitCommon()` (signals reconnected on the new widget, fixed
   container recreated; IMHandler is recreated lazily by
   `SetInputContext`, `:2334`).
5. **Rebind:** every retained graphics slot
   `SetDrawable(getXWindow())` + `SetWindow(m_pWindow)`;
   title restored; `Show(sal_True)` iff `bWasVisible`.
6. Children recreated recursively (list copied+cleared first);
   `// FIXME: SalObjects` — system-child objects are not recreated
   (pre-existing known gap, unchanged).

`ShowFullScreen` recreates only for Xinerama multi-screen fullscreen
entry; otherwise it toggles `gtk_window_fullscreen/unfullscreen`
in place (`:1897-1908`). `SetScreenNumber`/`moveToScreen` recreate
on actual screen change and rebind graphics (`:1795-1798`).

## 3. Destructor vs recreation teardown — duplication analysis

| Step | `~GtkSalFrame` (`:415-463`) | `createNewWindow` teardown (`:2446-2484`) |
|---|---|---|
| Graphics detach | `SetDrawable(None)` + `bInUse=false` all slots | `SetDrawable(None)` all slots (`bInUse` kept) |
| Parent child-list unlink | yes (`m_pParent->m_aChildren.remove`) | no (children recreated recursively instead) |
| Display deregistration | own + foreign IDs, then `deregisterFrame` | own + foreign IDs (frame stays registered) |
| Region | `gdk_region_destroy` | identical |
| Background pixmap | `XSetWindowBackgroundPixmap(None)` + `XFreePixmap` | **missing — see §4** |
| IMHandler | delete (no null — object dying) | delete + null (recreated in InitCommon) |
| Float count | `decFloatGrabCount()` (Phase 11 fix) | `decFloatGrabCount()` (Phase 11 fix; no-op after the entry `Show(sal_False)`) |
| Widgets | fixed destroy, then window destroy | identical |
| Foreign refs | unref (no null — dying) | unref + null |
| Aftermath | object dies | system-data cleared, reinit, graphics rebind, title restore, re-Show, children recreated |

Shared prefix (graphics detach, IM delete, region destroy,
deregistration, float balance, widget destroy, foreign unref) is
near-identical; divergent parts are lifetime-driven (nulling,
rebind, child recursion, deregisterFrame, parent unlink, background
pixmap). A shared helper would need a recreate/destroy mode flag and
careful ordering (background-pixmap detach must precede window
destroy in both). **INVESTIGATE:** deduplication is feasible but not
defect-motivated; do not centralize without the §4 fix deciding
ownership of the background pixmap first.

## 4. Finding: background pixmap leaked on window recreation

`m_hBackgroundPixmap` lifecycle:

- Allocated in `SetBackgroundBitmap` (`:2680`, freed-first at
  `:2666-2672` on re-set), applied via
  `XSetWindowBackgroundPixmap` (also re-applied on style change,
  `:3306`).
- Freed in the destructor (`:444-449`: detach + `XFreePixmap`).
- **Not freed in `createNewWindow` teardown**, and `InitCommon`
  unconditionally resets the member to `None` (`:576`) during reinit.

Consequence: every recreation of a frame that has a background
bitmap (splash/intro-style frames, `SetBackgroundBitmap` users)
leaks one X pixmap (server-side resource) per recreation — screen
changes, fullscreen transitions, and reparenting all funnel through
`createNewWindow`. The visual background is lost with the old window
in any case (the pixmap was associated with the destroyed X window),
so freeing in teardown changes no rendering behavior.

**Implemented** as the following standalone commit: the teardown now
mirrors the destructor block (detach via
`XSetWindowBackgroundPixmap(display, getXWindow(), None)`,
`XFreePixmap`, member nulled immediately), inserted after the region
destroy and before deregistration/widget destruction. Exactly-once:
after recreation the destructor's guard skips the nulled member;
repeated recreations free each generation once. No rendering or
ordering changes (the pixmap's window association dies with the old
hierarchy either way).

## 5. Focus, visibility, and IM state across recreation

- Visibility: preserved explicitly (`bWasVisible` → re-`Show` at the
  end); hidden frames stay hidden (new widget starts unmapped and
  `InitCommon` does not show the top-level, only the fixed child).
- Focus: the old widget's focus state dies with it; VCL re-applies
  focus via its own frame-focus tracking on re-show
  (`m_bSetFocusOnMap` re-armed in `Show`). No GTK-side focus state is
  carried over in the backend — correct, since the X window itself
  is new.
- IM: IMHandler is deleted in teardown and recreated lazily by
  the next `SetInputContext` call (`:2334`); in-progress preedit
  state is lost (inherent to window recreation, same as a fresh frame).
  Parent IM reset on float-show (Phase 11 site) is unaffected.
- `m_nFloats`: balanced on all three paths now — `Show(false)`,
  destructor, and recreate teardown (Phase 11 fix); the entry
  `Show(sal_False)` in `createNewWindow` plus the teardown
  `decFloatGrabCount()` cannot double-decrement because the helper
  is flag-guarded.

## 6. Findings

**SAFE (retain):**
- Retained-graphics rebinding on recreation/screen change (all slots,
  `SetDrawable` + `SetWindow`), detach-before-destroy in both
  teardown paths.
- Child recreation recursion with list copy/clear (re-entrancy safe).
- Visibility/title restoration; IMHandler delete/recreate symmetry.
- `m_nFloats` balancing on every teardown path (Phase 11 fix).

**INVESTIGATE:**
- Teardown duplication between dtor and `createNewWindow` (§3):
  dedup feasible with a mode flag, but ordering divergences
  (deregisterFrame, parent unlink, nulling, rebind) make it a
  no-defect refactor — only worth doing bundled with the §4 fix or
  another lifecycle change already touching both sites.
- `// FIXME: SalObjects` at `:2534`: system-child objects are not
  recreated with the frame. Pre-existing, documented in-code; any
  fix needs a SalObject recreation design, out of scope here.
- Unchecked `GTK_WIDGET_MAPPED(m_pWindow)` at `createNewWindow`
  entry (`:2412`): safe by caller contract (constructed frames
  only), noted for completeness.

**CHANGE CANDIDATE:**
- §4 background-pixmap leak on recreation — implemented (see §4).

## 7. Runtime validation plan (deferred)

On a rebuilt tree: set a background bitmap frame (splash/intro or
macro-set), cycle screen/fullscreen/reparent recreations ×10,
assert pixmap count stability (e.g. `xdpyinfo` resource use or
XID enumeration), then the Phase 11 float-counter matrix (shown
float through fullscreen/screen/reparent/destroy paths, focus
resumption). Not performed in this audit phase (no runnable build).
