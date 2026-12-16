# Phase 16 — GTK2 rendering and native-widget integration (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `ff9046cba7` (Phases 5–15 present). Cache
organization (Phase 14) and dispatch (Phase 12) are referenced, not
re-decided; pixel comparison remains deferred to Phase 17.

## 1. Entry points and dispatch

All native rendering funnels through four virtuals on
`GtkSalGraphics` (`salnativewidgets-gtk.cxx`):

| Entry | Line | Role |
|---|---|---|
| `IsNativeControlSupported` | `:521` | Type/part matrix gate consulted by generic VCL before any paint |
| `drawNativeControl` | `:713` | Theme-change invalidation, clip-list build, optional offscreen pixmap, then if/else dispatch to 15 `NWPaint*` functions by (type, part) |
| `getNativeControlRegion` | `:926` | Geometry queries (size/indicator rects) |
| `drawNativeControlText` | `:902` | Returns `sal_False` unconditionally — text is always VCL-drawn (Phase 2.3: native text path disabled by design) |
| `hitTestNativeControl` | `:603` | Hit testing delegates via the same cache widgets/style properties |

Dispatch is a flat if/else chain on `(nType, nPart)` with no table —
adding a control means adding a branch *and* a supported-matrix row;
the two must stay in sync manually (see §5). Unmatched
(type, part) combinations fall through with `returnVal = sal_False`.

**Fallback contract:** when `IsNativeControlSupported` is false, or
`drawNativeControl` returns false (no drawable `:743`, pixmap
allocation failure `:761`, unmatched combination, degenerate rects),
generic VCL drawing paints the control. Offscreen-pixmap failures
are safe (nothing reached the window yet); direct-path paint
functions return false only from pre-paint guards (null pixmap,
degenerate rect) in every site inspected — no partial-paint-then-false
double-draw path was found.

## 2. Clip handling at the boundary

`drawNativeControl` builds the clip list once: from
`m_aClipRegion` rectangles (or the control rect when null), or the
single control rect for offscreen pixmap mode (pixmap is 2px larger
all round for theme overpaint, `:746-761`). Every `NWPaint*` then
loops the clip list issuing `gtk_paint_*` per rectangle with
explicit `GdkRectangle` clips. Painting order is therefore:
VCL clip region → rectangle list → theme paint calls; no GTK-side
clip state is ever installed on cache widgets.

## 3. State selection

Two independent channels, both fed from VCL `ControlState`:

1. **GtkStateType/shadow** via `NWConvertVCLStateToGTKState`
   (`:3699`): disabled → `INSENSITIVE`; enabled+pressed →
   `ACTIVE`/`SHADOW_IN`; enabled+rollover → `PRELIGHT`;
   enabled otherwise → `NORMAL`. Passed explicitly to every
   `gtk_paint_*` call.
2. **Widget flags** via `NWSetWidgetState` (Phase 5: snapshot restore
   + `HAS_FOCUS`/`HAS_DEFAULT`/`SENSITIVE` bits, then
   `gtk_widget_set_state`), which several painters consult through
   the widget style/state (e.g. button relief/default handling at
   `:1168`).

Per-control overrides on top of the generic mapping are localized and
commented: radio/check shadow from checked state (`SHADOW_IN` /
`ETCHED_IN` for inconsistent), scrollbar trough/button state
selection, tab selected/hovered variants. Focus/default are *only*
the flag channel — there is no GtkStateType for them, which is why
the flag manipulation of Phase 5 is load-bearing for rendering, not
cosmetic.

## 4. Geometry and theme metrics

`getNativeControlRegion` and paint-time layout derive metrics from:

- `gtk_widget_size_request()` on cache widgets (menubar `:999`,
  edit-box entry `:1051`) — size requests run on realized but
  unmapped widgets; GTK2 computes requisitions without mapping.
- Style properties via `gtk_widget_style_get`: `indicator_size`
  (radio/check, `:1017/:1034`, with a `+2*indicator_spacing`
  overpaint allowance), `focus-line-width` (button `:1120`),
  `has-forward-stepper` (scrollbar `:623`), `button_relief`
  (toolbar ensure, Phase 14).
- `GtkStyle` fields directly: `xthickness/ythickness` arithmetic
  throughout (Phase 8 keep), `font_desc` Pango metrics for spin
  buttons (`:2031-2034`), color arrays for style-settings export.
- `NWGetStyleSettings` (`:3470+`): theme name, icon theme name
  (g_object_get on default settings), link colors (2.10 runtime
  gate, Phase 9), cairo font options pointer (pass-through only).

Theme change invalidation: `signalStyleSet` sets `bThemeChanged`;
the next `drawNativeControl` broadcast-clears all pixmap caches
(Phase 14 §4). Widget styles themselves update via GTK's own
propagation to realized cache widgets; the code additionally
re-ensures style at 6 sites (Phase 14 inventory). No manual
cache-widget recreation exists on theme change — by design, since
cache widgets are state-parameterized paint surfaces, not rendered
controls.

## 5. Path-specific notes

- **Combo:** paints via the deprecated `GtkCombo` cache widget's
  button/entry children (Phase 8 §D keep); entry set non-editable so
  no IM/timeout activity originates from the cache widget.
- **Spin:** non-editable edit part for the same reason; button size
  derived from font metrics rather than a size request.
- **Toolbar:** relief probed once from the toolbar widget style and
  applied to cached buttons; grip painting has the
  `bToolbarGripWorkaround` pixmap-path exclusion (`:752`).
- **Menu/menubar:** flat popup rendering (`mbFlatMenu`), check/radio
  marks via dedicated menu-item cache widgets; disabled-item early
  out in popup paint (`:2706` area, Phase 2.3).
- **Tabs:** the only pixmap-cached paints (items size-20 ring, pages
  size-1; Phase 14 §4); degenerate 1px/tab rects guarded (`:2305`).

## 6. Findings

**SAFE (retain):**
- Two-level fallback contract (`IsNativeControlSupported` gate +
  `sal_False` return) with no partial-output double-draw on inspected
  failure paths.
- Single clip-list construction per paint; explicit stateType per
  paint call; focus/default conveyed by flag channel as designed.
- Theme-change invalidation broadcast to all pixmap caches.
- Offscreen pixmap mode correctly bounded (alloc failure → generic
  fallback, nothing painted).

**INVESTIGATE (documented, no defect demonstrated):**
- Dispatch matrix duplication: `IsNativeControlSupported` rows and
  `drawNativeControl` branches are maintained in parallel by hand; a
  mismatch yields silent generic fallback (safe direction) rather
  than breakage. Any future control addition must update both.
- Theme-change completeness for widget *styles* (vs pixmap caches):
  relies on GTK propagation + 6 ad-hoc ensure sites; flag snapshots
  predate theme changes (benign per Phase 14 §4). Runtime-unverified
  on this build.
- Direct-path paint functions returning false after partial output:
  none found (all false returns are pre-paint guards), but the
  contract “false ⇒ generic redraw” makes any future mid-paint
  failure a double-draw risk to watch in review.

**CHANGE CANDIDATE:** none. No rendering inconsistency was
demonstrated statically; the boundary (VCL state → GTK state/flags →
explicit-state `gtk_paint_*` on cache widgets) is coherent and
documented at each step.

## 7. Runtime validation plan (Phase 17 matrix)

Per-control × state (enabled/disabled/focused/default/pressed/
selected/insensitive, checked/indeterminate for check/radio) paint
comparison cold vs warm cache; theme switch mid-session repaint;
resize during tab/menu paints; `SAL_GTK_USE_PIXMAPPAINT=1` vs direct
path comparison; animated theme (Murrine/Clearlooks) if available —
the i59666 lesson from Phase 8 step 2 applies to any future
state-touching change. Joins the Phase 17 acceptance pass; the
outstanding Phase 8 `gtk_widget_get_style()` pixel comparison rides
along (same paint matrix).
