# Phase 14 — native-widget cache organization (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `bb285997ab` (Phases 5–13 present). Builds on
Phase 6 (lifecycle) and Phase 7 (ownership); conclusions there are
referenced, not re-decided. Threading untouched.

## 1. `gWidgetData` organization

`std::vector<NWFWidgetData> gWidgetData` (`salnativewidgets-gtk.cxx:149`),
one struct per X screen, sized once in `initNWF` from
`GetScreenCount()` (`:415`). Each struct holds ~30 widget pointers
(cache window, container, per-control widgets, menu/tooltip) plus
three pixmap-cache pointers. Widgets are never shared across screens;
screen index comes from the owning graphics object
(`GtkSalGraphics::m_nScreen`, set at `Init` from the frame's screen),
so cache lookup is `gWidgetData[m_nScreen]` throughout — unchecked
against vector size (Phase 6 screen-growth item, carried: unreachable
under the Xinerama screen model, no reproducer).

Ownership per screen: the cache window hierarchy owns all container
widgets (cascade-destroyed in `deInitNWF`); menu and tooltip popup
are separate hierarchies (Phase 6 §2). No per-widget teardown exists
or is needed during the cache lifetime.

## 2. `NWEnsure*` creation routines — duplication assessment

18 ensure functions (`:3785-4053`). Two families:

**Simple pattern** (null-check → create → `NWAddWidgetToCacheWindow`):
Button, Check, EditBox, Notebook, OptionMenu, ProgressBar, TreeView,
Scrollbars (×2 slots), Slider (×2 slots) — 10 slots. SpinButton and
Combo follow the pattern with pre-steps (adjustment creation +
`gtk_editable_set_editable(false)` before add; combo additionally
realizes its entry/button children after add, `:3906-3916`).

**Special cases** (not reducible to the simple pattern):
Radio (group pair creation), Arrow (child of dropdown toggle,
manual realize + `set_rc_style`, no `NWInitWidget`), Menu (5 widgets,
manual `NWInitWidget` per item, detached from cache container),
Menubar (append + `show` + manual item init), Tooltip (no container
add; realize+ensure only), Toolbar (3 widgets + relief style probe
+ `set_can_focus/default` calls), ScrolledWindow (adjustment pair).

A generic `NWEnsureWidget(slot, createFn, screen)` helper could
absorb the simple family (~30 lines saved). Assessment: **not
recommended.** The remaining savings are small, the special cases
stay bespoke either way, and the helper would hide each widget's
creation call (the `gtk_*_new` site) behind a function pointer,
hurting grep-ability in a file whose main maintenance operations are
per-widget paint fixes. Duplication here is documentation-shaped,
not defect-shaped. **INVESTIGATE→KEEP** (recorded so the idea is not
relitigated without new evidence).

## 3. Initialization and default-state snapshots

Single funnel: `NWAddWidgetToCacheWindow` → `NWInitWidget`
(realize → ensure_style → flag snapshot into
`gWidgetDefaultFlags`). Exceptions, all deliberate and verified in
Phase 6 §6: arrow widget (manual realize, no snapshot — benign,
`SET_FLAGS(0)` no-op), combo entry child (GTK-internal, no snapshot),
menu items (individual `NWInitWidget`, snapshot taken), tooltip
popup (no snapshot; `NWSetWidgetState` never called on it).
Adjustment objects for spin/scrolled windows are floating refs sunk
by their setters (`gtk_spin_button_new`/`gtk_scrolled_window_new`
reference them) — no leak, no explicit unref needed.

## 4. Pixmap caches

Two tab caches per screen, lazily created in `NWPaintGTKTabItem`
(`:2252-2253`), registered in the per-screen `NWPixmapCacheList` by
their ctor, sized 20 (items) / 1 (pages) on first use (`:2257-2260`).

- **Lookup key:** control type + state (with `CTRL_CACHING_ALLOWED`
  masked) + pixmap **size only** (position-independent — correct for
  tab shapes, which are position-invariant renders).
- **Eviction:** blind round-robin ring (`m_idx = (m_idx+1) % m_size`
  in `Fill`) — no recency tracking. With size 20 for tab items this
  is adequate for tab strips; size 1 for pages is effectively
  last-render-only. No defect demonstrated; changing eviction would
  be speculative tuning.
- **Invalidation:** theme change sets `bThemeChanged`
  (`gtkframe.cxx:3301`); the next `drawNativeControl` on any screen
  clears **all** screens' caches via the list broadcast
  (`:726-732`) and clears the flag. Widget styles themselves are
  refreshed by GTK's own style propagation to realized widgets plus
  ad-hoc `gtk_widget_ensure_style()` at 6 sites (toolbar button
  sizing `:3246`, toolbar relief probe `:3946`, tooltip `:4020`,
  `NWInitWidget :3754`, frame window on style-set `:3301`, toolbar
  paint `:2550`). Flag snapshots are not refreshed on theme change —
  benign: the snapshot captures sensitivity/focus/default bits,
  which theme changes do not alter.

## 5. Teardown symmetry

`deInitNWF` (Phase 6 §5) destroys hierarchies top-down and deletes
pixmap caches (which deregister themselves from the per-screen list
in their dtors before the list itself is deleted). Creation order
(window→container→widgets, list→caches) is the exact reverse at
teardown. No asymmetry found: every lazy creation site has its
release in `deInitNWF` or in the owning widget's destruction cascade.

## 6. Findings

**SAFE (retain):**
- Per-screen isolation with single-sourced creation through
  `NWAddWidgetToCacheWindow`/`NWInitWidget` for all container widgets.
- Idempotent lazy creation (null-checked slots; repeated paints and
  geometry queries reuse without duplication or refcount drift).
- Pixmap-cache ownership (store-ref, element-dtor release, theme
  broadcast invalidation) — Phase 7 verified.
- Screen index sourcing from the graphics object's frame screen.

**INVESTIGATE (documented, no defect):**
- Screen-count growth bound (carried from Phase 6 §4).
- Theme-change completeness: no global style re-ensure pass; relies
  on GTK propagation + ad-hoc ensure sites (§4). Runtime-unverified
  on this build.
- Partial-init poisoning style of `NWEnsure*` (pointer stored before
  add completes) — conventional GTK2, fatal-class failures only
  (Phase 6 §5).

**CHANGE CANDIDATE:** none. The generic `NWEnsure` helper (§2) was
assessed and rejected on readability grounds; pixmap-cache eviction
(round-robin) and size-1 page cache are adequate as-is. No
restructuring is justified by the evidence.

## 7. Runtime validation plan (deferred)

On a rebuilt tree: paint every control type × states (enabled,
disabled, focused, default, pressed, selected, insensitive) twice
(cache cold/warm), switch theme mid-session and repaint, resize tabs
(cache key size behavior), two-screen run if available, shutdown
with populated caches. Assert visual stability across the theme
switch and no GTK criticals (`G_DEBUG=fatal-criticals`). This joins
the final Phase 17 acceptance matrix; the outstanding
`gtk_widget_get_style()` pixel comparison (Phase 8) rides along.
