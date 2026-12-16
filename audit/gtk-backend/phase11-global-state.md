# Phase 11 — global state and initialization ownership (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `bb285997ab` (Phases 5–10 present). Threading,
lifecycle (Phase 6), ownership (Phase 7) conclusions preserved.

## 1. Initialization entry and ordering

`create_SalInstance` (`gtkinst.cxx:164-208`) owns process-wide startup:

1. `XInitThreads()` unless `SAL_NO_XINITTHREADS` (function-local
   `static const char*` env cache, `:168` — set once, main thread).
2. `gtk_check_version(2, 2, 0)` gate (`:176`; below the configure
   minimum, always true on supported builds — Phase 9).
3. `g_thread_init(NULL)` if threads unsupported (`:188`).
4. `hookLocks(pModule)` → hooked mutex choice (`:191`).
5. `gdk_threads_init()` (`:196`), `GtkInstance` + `GtkData` creation,
   `pSalData->initNWF()` (`:208`) — sizes `gWidgetData` and creates
   pixmap-cache lists (Phase 6 §1).

`GtkSalDisplay` is created inside `GtkData` init and holds its own
instance state (cursor cache `m_aCursors`, screen list) — no
display-level globals. The process-global `SalData*` pointer
(`GetSalData()/SetSalData()`) is set at instance creation and cleared
in `~X11SalInstance` (`salinst.cxx:135-145`, Phase 6).

## 2. Global state inventory

| State | Declaration | Init owner/value | Mutated by | Lifetime/reset |
|---|---|---|---|---|
| `gWidgetData` (per-screen cache structs) | `salnativewidgets-gtk.cxx:149` | `initNWF` sizes vector (`:415`) | `NWEnsure*` fill slots lazily | Cleared in `deInitNWF` (`:468`) |
| `gWidgetDefaultFlags` | `:148` | empty; filled by `NWInitWidget` snapshots | `NWInitWidget`, `NWSetWidgetState` (insert-on-read) | Cleared in `deInitNWF` (`:467`) |
| `GtkSalGraphics::bThemeChanged` | `:47` init `sal_True` | static init | Set `sal_True` in `signalStyleSet` (`gtkframe.cxx:3301`, no-grab path); cleared after first paint handling (`salnativewidgets-gtk.cxx:726-732`) | Process-lifetime flag; initial true is intentional (first paint captures theme) |
| `bNeedPixmapPaint` / `bGlobalNeedPixmapPaint` | `:48-49` init false | `initNWF` KDE/env branches (`:429`, `:434`) | set-once at init in practice | Process lifetime |
| `bToolbarGripWorkaround`, `bNeedButtonStyleAsEditBackgroundWorkaround` | `:50-51` init false | style probes in `NWGet*` style init (`:3600-3618` set both ways) | theme/style probing only | Process lifetime |
| `GtkSalFrame::m_nFloats` | `gtkframe.cxx:72` init 0 | static init | `Show` ++ (`:1413`), hide path −− (`:1427`) | **Process lifetime; no reset — see §4** |
| `sal_source_watch_funcs` (GSource table) | `gtkdata.cxx:945` | static initializer | read-only after init (copied by `g_source_new`) | Process lifetime |
| ATK `GType` lazies (`static GType type = 0`) | `atkfactory.cxx:61,160`, `atkaction.cxx:49`, `atkimage.cxx:41`, `atktable.cxx:58`, `atkhypertext.cxx:168`, `atkutil.cxx:760`, `atkwindow.cxx:277`, `atkwrapper.cxx:668`, `gtkframe.cxx:496` (ooo_fixed) | first call | GLib type registration pattern | Process lifetime; first-call contexts are main-thread (widget creation / ATK queries) |
| ATK role-map `initialized` | `atkwrapper.cxx:287` | first role-map build | once | Process lifetime |
| Frame fn-pointer caches (`setAcceptFn`, `bGet*Fn`) | `gtkframe.cxx:680-685` | lazy dlsym on first use | once | Process lifetime; first uses are in Show paths (main thread) |
| `initClientId` `bOnce` | `gtkframe.cxx:1323` | first `Show` | once | Process lifetime |
| `SalData*` singleton | `salinst.cxx` (`GetSalData`) | `create_SalInstance` | cleared in `~X11SalInstance` | One SalInstance per process by architecture |

## 3. Ownership/ordering assessment

- **Single-init guarantee:** `create_SalInstance` runs once per
  process; `initNWF` sizing assignment (`gWidgetData = vector(...)`,
  `:415`) would leak a prior hierarchy if ever re-run without
  `deInitNWF`, but no caller does this (documented guarantee, no
  guard added — Phase 6 already recorded the equivalent for widgets).
- **Lazy statics** (GType registrations, fn-pointer caches, `bOnce`)
  are all first-touched on the main/dispatch thread during widget
  creation or Show paths, where the SolarMutex is held (hooked mode)
  or the GDK lock is held (unhooked). No concurrent-first-use race is
  reachable in the current architecture; converting them to
  `std::call_once`/magic statics would be speculative hardening
  outside GTK2-era patterns. **SAFE as-is.**
- **`bThemeChanged` write without grab** (`gtkframe.cxx:3301`):
  read/clear happens in paint paths on the dispatch thread
  (`salnativewidgets-gtk.cxx:726-732`); writer is the same dispatch
  thread in `signalStyleSet`. Single-threaded dispatch makes the
  unsynchronized bool benign in practice (same reasoning as Phase 5).
  **SAFE by architecture; documented, no change.**
- **`bNeedPixmapPaint` two-level flag** (per-instance static +
  global): set only during `initNWF` (KDE3 engine probe + env), read
  in paint paths. Effectively immutable after init. **SAFE.**

## 4. Finding: `m_nFloats` balance (CHANGE CANDIDATE)

`GtkSalFrame::m_nFloats` (process-global float-grab nesting count)
is incremented in `Show(true)` for float-grab windows
(`gtkframe.cxx:1413`) and decremented in the hide branch
(`:1427`), but:

1. `Show(true)` has **no already-visible guard** — a redundant
   `Show(true)` on an already-shown float frame increments again.
2. `~GtkSalFrame` **never decrements** — destroying a frame while it
   is shown as a float-grab leaks +1 for the process lifetime.
   Downstream gates read the stale counter: focus-callback
   suppression (`:2925`), close-other-popups logic (`:2726`, `:2735`),
   `ToTop` branch (`:2174`).

VCL's own Show/Hide call discipline (visibility transitions only, hide
before destroy in normal popup flows) makes both failure modes
avoidable today, which is why no runtime failure is reported. The
counter's correctness nevertheless depends entirely on caller
discipline rather than the counter itself.

**Implemented** as `fd89cba4d9`: per-frame `m_bFloatGrabCounted`
flag (initialized false in both constructors), transition-only
increment in `Show(true)`, centralized `decFloatGrabCount()` used by
`Show(false)`, the destructor, and `createNewWindow` teardown.
Well-formed Show/Hide sequences are unchanged (VCL's
`Window::Show` visibility guard already prevents redundant calls
through the public API; the holes were reachable via direct
`SalFrame::Show` redundancy and the internal recreation path).
Syntax-checked clean; runtime validation (repeated float show/hide,
destroy-while-popup-open, focus behavior) deferred to the final
acceptance pass.

## 5. Findings summary

**SAFE:** single-sourced initialization order in
`create_SalInstance`; per-screen widget/pixmap caches with
clear-on-deInit; cursor cache instance-owned in the display; lazy
GType/fn-pointer statics confined to main-thread first use; pixmap-paint
flags set-once at init; `SalData` singleton set/cleared symmetrically.

**INVESTIGATE:** double-`initNWF` leak (unreachable by architecture);
`bThemeChanged` unsynchronized write (benign under single-threaded
dispatch, documented); theme-change flag snapshot staleness carried
from Phase 6.

**CHANGE CANDIDATE (implemented `fd89cba4d9`):** `m_nFloats` transition balancing (§4). Everything else is retained as-is.

## 6. Runtime validation plan (deferred to implementation phase)

For the §4 candidate when implemented: repeated float window
show/hide (menus, popups, tool windows), redundant Show calls via
macro/API, destroy-while-popup-open (close document with menu open),
and focus behavior after each — asserting no stuck focus suppression
(`m_nFloats` returns to 0). Full build + GUI run required; no runtime
validation was performed in this audit phase.
