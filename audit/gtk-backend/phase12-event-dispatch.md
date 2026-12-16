# Phase 12 — event dispatch and callback organization (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `bb285997ab` (Phase 11 complete). Threading
(Strategy B) and Phase 5 grab dispositions preserved.

## 1. Registration inventory

All registrations live in four places; there is no central registry.

| Site | Registrations | Connected object lifetime |
|---|---|---|
| `GtkSalFrame::InitCommon` (`gtkframe.cxx:547-565`) | 19 signals on `m_pWindow` (style-set, button×2, expose, focus×2, map/unmap, configure, motion, key×2, delete, window-state, scroll, enter/leave, visibility, destroy), all with `this` as data | Widget-owned: GTK auto-disconnects on widget destroy |
| `IMHandler` ctor (`gtkframe.cxx:3389-3400`) | 6 signals on `m_pIMContext` (commit, preedit_changed, retrieve/delete_surrounding, preedit_start/end) | Context owned by IMHandler; connections die with it |
| `GtkSalObject` (`gtkobject.cxx:68-72`) | 5 signals on `m_pSocket` | Widget-owned |
| `GtkXLib::Init` (`gtkdata.cxx:682,693,702,704`) | `gdk_window_add_filter(NULL, call_filterGdkEvent, display)` + keymap `keys_changed` + per-screen `size-changed`/`monitors-changed` (2.14-gated) | Display/process lifetime; intentionally never disconnected |
| `atkwindow.cxx:220-232` | `g_signal_connect_after` focus-out/map/unmap on accessibles' widgets | Widget-owned |
| `atkcomponent.cxx:334` | closure-by-id registrar for external ATK clients | Explicitly disconnected in `remove_focus_handler` (`:353`) |
| GSource funcs | `timeoutFn`/`userEventFn`/`sal_source_*` (§3) | Self-managing (below) |

No `g_signal_disconnect` call sites exist in the backend outside the
ATK registrar removal — correct, because every other connection's
emitter lifetime is ≤ the handler owner's lifetime (widget-owned
signals die with the widget; display signals die with the process).

## 2. XEvent dispatch flow (the one genuinely split path)

```
X server event
  -> GDK filter: call_filterGdkEvent -> GtkSalDisplay::filterGdkEvent
       1. SalInstance::CallEventCallback(pEvent)          [PRE-GRAB]
            -> DisplayConnectionDispatch::dispatchEvent    (external
               font-manager display-connection consumer,
               salinst.hxx:147-149; may return true = REMOVE)
       2. GTK_YIELD_GRAB()
       3. XSETTINGS PropertyNotify -> SendInternalEvent(SETTINGSCHANGED)
       4. findFrameByXWindow -> GtkSalFrame::dispatchXEvent
            (PropertyNotify / ConfigureNotify / XEmbed ClientMessage only)
       5. X11SalObject::Dispatch(pEvent)
       -> GDK_FILTER_REMOVE only if 1 or 4 consumed it, else CONTINUE
            (GTK widget signal dispatch: signalButton/Key/Expose/...)
```

Organization notes:

- Step 1 deliberately precedes the grab: the external consumer
  receives *every* raw XEvent (including ones GTK frames never see)
  and may veto via `GDK_FILTER_REMOVE`. In hooked mode the GDK lock
  hook already holds the SolarMutex here; in unhooked mode this
  segment runs at depth 0 (Phase 2 finding, unchanged). Reordering
  step 1 under the grab would change external-consumer semantics —
  **keep ordering, documented**.
- Step 4's subset (property/configure/XEmbed-focus) is the only
  event class the filter itself dispatches to frames; everything
  else falls through to widget signals (button/key/expose/focus/…)
  whose handlers then run under the hook/grab. No event is dispatched
  twice to VCL: consumed-in-filter events are removed, the rest
  reach exactly one widget handler.
- `GtkSalDisplay::Dispatch(XEvent*)` (`gtkdata.cxx:301`) has no
  caller on the GTK path (legacy generic `SalDisplay::Yield`
  interface); it dispatchXEvents without a grab. Dead-but-harmless;
  removing it is an interface decision outside this phase.

## 3. GLib source callbacks

| Source | Creation | Callback contract | Teardown |
|---|---|---|---|
| Timer (`timeoutFn`, `:717`) | `g_timeout_source_new` + attach in `StartTimer` (`:750-757`), LOW priority, can-recurse | Explicit `acquire()`/`release()` pair (Yield released the mutex); auto-restart via `StartTimer` re-arms before `Timeout()` runs | Callback unrefs its own source and returns `FALSE`; `StartTimer` destroys any pending source before creating a new one — no double-unref (pointer nulled, `:722-735`) |
| User events (`userEventFn`, `:782`) | `g_idle_source_new` on demand in `PostUserEvent` (`:817-822`), HIGH priority, can-recurse, coalesced (one pending source) | `acquire()` + EventGuard for queue-length check; guard released before `DispatchInternalEvent()` (which re-acquires internally); returns `FALSE` when queue empty (source self-destroys + unref), `TRUE` to stay armed | Self-destroying; `Wakeup()` via `g_main_context_wakeup` |
| FD watches (`sal_source_*`, `:898-952`) | `g_source_new(sal_source_watch_funcs)` + attach per watch (`:965-978`) | `prepare`/`check` run **without** any lock (poll-state only today); `dispatch` acquires explicitly (`:931`) | `finalize` empty; watch storage owned by generic `SalWatch` list, removed via `RemoveWatch` |

## 4. Organization findings

**SAFE (retain):**
- Single registration block per owner (`InitCommon`, IMHandler ctor,
  GtkSalObject ctor, `GtkXLib::Init`); all connections made before
  the widget is shown/mapped, so no event can be missed between
  creation and connection.
- Widget-owned signal lifetime eliminates disconnect bookkeeping;
  display-lifetime connections match `GtkSalDisplay` lifetime.
- Source self-management (timeout restart, idle coalescing/self-destroy,
  watch finalize) is internally consistent; no leaked or double-freed
  `GSource`s found statically.
- Split dispatch (filter subset vs widget signals) is disjoint by
  event type — no double handling.

**INVESTIGATE (documented, no defect demonstrated):**
- Pre-grab external dispatch (§2 step 1) at depth 0 in unhooked mode.
  Hooked mode (the only mode on GTK 2.24) is covered by
  `ThreadsEnter`. Changing the ordering risks the external consumer's
  contract; retain.
- `sal_source_prepare` invokes caller `pending` callbacks at depth 0
  even in hooked mode (GLib prepare phase is outside GDK lock
  dispatch). Today's pending callbacks only report poll readiness;
  any future watch whose `pending` touches VCL state would need a
  guard. Flagged for Phase 13 watch registration review.
- No-grab frame handlers (`signalStyleSet/State/Visibility/Destroy`,
  IM surrounding-text) rely on the hook invisibly at their
  registration sites (Phase 2/5). Organization hazard only: a reader
  cannot tell from `InitCommon` which handlers self-grab.

**CHANGE CANDIDATE (documentation-in-code only, later commit):**
grouping comments in `InitCommon` separating self-grabbing handlers
from hook-only handlers, and a rationale comment at the
`filterGdkEvent` pre-grab call. Zero behavior risk; improves the
next reader's ability to audit lock coverage. No other reorganization
is warranted: registration is already single-site per owner, and
splitting `InitCommon` or the dispatch chain would be churn without
a defect to fix.

## 5. Runtime validation plan (deferred)

Event-heavy sequences on a rebuilt tree with the threading trace
enabled: typing (incl. IME preedit/commit if an IM is available),
pointer drags, clipboard round-trips, timer-driven paints, and
watch-driven clipboard ownership changes — asserting balanced
`HookedAcq/Rel` + `ThreadsEnter/Leave` pairs and no depth anomalies,
as in `../gtk-threading/runtime-coverage.md`. No runtime validation
was performed in this audit phase.
