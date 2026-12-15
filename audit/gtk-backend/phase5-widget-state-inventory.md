# Phase 5 — widget-state API cleanup: inventory (audit only)

Status: **audit only; no code changes in this commit.** Baseline:
`gtk2` @ `c85d6dd53d` (= trunk tip at audit time; Phases 1–4 and the
threading Strategy B already upstream). Threading code is out of scope
and must not be modified by Phase 5 work.

Compatibility baseline: AOO requires `gtk+-2.0 >= 2.4`
(`main/configure`: `PKG_CHECK_MODULES(GTK, gtk+-2.0 >= 2.4 ...)`).
Any replacement API newer than 2.4 therefore needs a
`#if GTK_CHECK_VERSION(...)` guard or must keep the existing
macro/field form. "Since" versions below were verified against the
upstream `gtk-2-24` branch `gtk/gtkwidget.c` doc blocks (definition-site
comments) and the installed 2.24.33 headers.

## Method

Searched `main/vcl/unx/gtk/**` + `main/vcl/inc/unx/gtk/**` for:

- flag/state macros: `GTK_WIDGET_(FLAGS|SET_FLAGS|UNSET_FLAGS|STATE|IS_SENSITIVE|HAS_FOCUS|REALIZED|MAPPED|VISIBLE|CAN_FOCUS|HAS_DEFAULT|RECEIVES_DEFAULT|WINDOW_SET|CHILD_VISIBLE)`
- direct `GtkWidget` field access: `->(flags|state|window|parent|style|allocation|requisition|events|colormap|visual)` (excluding `CppFrame`/`SalFrame` members and GDK event structs)
- existing accessor uses (`gtk_widget_get_*`/`set_*`) as precedent

Result: Phases 1–4 already removed the great majority. **17 macro
sites** and **2 GtkWidget field sites** remain in Phase-5 scope, plus
the native-widget painting `->style` accesses that belong to
Phase 8/10 (listed for completeness, not Phase 5 implementation).

## A. Flag macros still in use

### A1. `gtkframe.cxx` — `GTK_WIDGET_REALIZED` / `GTK_WIDGET_MAPPED` reads (9)

| Site | Function | Access | GTK2 replacement | Since | Classification |
|---|---|---|---|---|---|
| `gtkframe.cxx:1004` | `GtkSalFrame::SetExtendedFrameStyle` | `GTK_WIDGET_REALIZED(m_pWindow)` | `gtk_widget_get_realized()` | 2.20 | Guarded replace or keep |
| `:1353` | `GtkSalFrame::Show` (workarea switch) | `GTK_WIDGET_MAPPED(m_pParent->m_pWindow)` | `gtk_widget_get_mapped()` | 2.20 | Guarded replace or keep |
| `:1513` | `GtkSalFrame::SetMaxClientSize` | `GTK_WIDGET_MAPPED` | 〃 | 2.20 | Guarded replace or keep |
| `:1526` | `GtkSalFrame::SetMinClientSize` | `GTK_WIDGET_MAPPED` | 〃 | 2.20 | Guarded replace or keep |
| `:1827` | `GtkSalFrame::SetScreenNumber` | `GTK_WIDGET_MAPPED` → `bVisible` | 〃 | 2.20 | Guarded replace or keep |
| `:1859`, `:1894` | `GtkSalFrame::ShowFullScreen` | `GTK_WIDGET_MAPPED` → `bVisible` | 〃 | 2.20 | Guarded replace or keep |
| `:2128` | `GtkSalFrame::ToTop` | `GTK_WIDGET_MAPPED` | 〃 | 2.20 | Guarded replace or keep |
| `:2412` | `GtkSalFrame::createNewWindow` | `GTK_WIDGET_MAPPED` → `bWasVisible` | 〃 | 2.20 | Guarded replace or keep |

Notes: pure reads, no side effects either way (`get_mapped` is
`flags & GTK_MAPPED` internally; `get_realized` likewise). At the
project minimum (2.4) the macros are the only form available, so a
replacement needs `#if GTK_CHECK_VERSION(2,20,0)` branches at 9 sites
for zero behavioral gain. **Recommendation: keep** (revisit only if
the minimum GTK version is ever raised in Phase 9). If touched at all,
do it as one guarded commit with a runtime smoke test of
Show/FullScreen/ToTop paths.

### A2. `salnativewidgets-gtk.cxx` — flag save/restore in `NWSetWidgetState` (8)

`NWInitWidget` (`:3757`) snapshots the full flag word after
realize+ensure_style into `gWidgetDefaultFlags[]`;
`NWSetWidgetState` (`:3728-3744`, ~30 callers in the paint paths)
resets to the snapshot, then sets `GTK_HAS_DEFAULT` /
`GTK_HAS_FOCUS` / `GTK_SENSITIVE` bits from `ControlState`, then calls
`gtk_widget_set_state()` (already an API call). Called from 23 paint
paths in the same file.

| Bit | Replacement | Since | Classification |
|---|---|---|---|
| `GTK_SENSITIVE` set/unset (`:3733`, `:3741`) | `gtk_widget_set_sensitive(w, bool)` | pre-2.4 (ancient; already used in-tree at `gtkframe.cxx:941`) | **Investigate** — see below |
| `GTK_HAS_FOCUS` (`:3732`, `:3739`) | none (`gtkwidget_set_can_focus` 2.18 sets the *can-focus* property, not the HAS_FOCUS state bit; there is no `set_has_focus` in GTK2) | — | **Keep** |
| `GTK_HAS_DEFAULT` (`:3731`, `:3737`) | none (`gtk_widget_set_can_default` 2.18 likewise sets a property, not the HAS_DEFAULT flag) | — | **Keep** |
| Full-word snapshot/restore (`:3734`, `:3757`) | none (`gtk_widget_get_state_mask` is GTK3) | — | **Keep** |

**Disposition (investigated, see `phase5-sensitive-investigation.md`): keep.**
Static equivalence holds (final flag/state identical; notify has no
handlers, queue-draw is skipped for unmapped cache widgets, child
restating is overridden by the immediately following
`gtk_widget_set_state`), but the conversion has no benefit while the
snapshot/restore of the remaining bits must stay, and pixel-level
verification was not performed. Direct flag manipulation retained.

`GTK_SENSITIVE` nuance: raw flag manipulation is silent;
`gtk_widget_set_sensitive()` additionally emits `notify::sensitive`,
queues redraws, and derives state from the parent chain. The cache
widgets are off-screen paint-only widgets whose parent is the cache
window, and `gtk_widget_set_state()` is called immediately after to
force the paint state, so the visible outcome should be identical —
but this must be verified paint-by-paint (button/check/radio/slider/
tab/combo paths) before adopting. Even then only the SENSITIVE bit
changes; the snapshot/restore of the remaining bits stays.

## B. Direct `GtkWidget` field accesses

| Site | Function | Field | Replacement | Since | Classification |
|---|---|---|---|---|---|
| `gtkframe.cxx:700` | (window creation helper) | `GTK_WIDGET(pWindow)->window` | `gtk_widget_get_window()` | 2.14 | Guarded replace or keep |
| `gtkframe.cxx:3287` | `GtkSalFrame::signalStyleSet` | `GTK_WIDGET(...)->window` | 〃 | 2.14 | Guarded replace or keep |

No direct `->parent`, `->allocation`, `->requisition`, `->events`,
`->colormap`, or `->visual` accesses exist in the backend (0 hits).
`->state` hits are GDK event struct fields (`GdkEventButton.state`
etc.), not widget state — not Phase 5.

The two `->window` reads are pure getters; guarded replacement is
mechanical but again needs a 2.14 fallback branch for the 2.4 minimum.
**Recommendation: keep**, or batch with A1 if a guarded-accessor pass
is ever wanted.

## C. Painting-time `->style` accesses (Phase 8/10 referral, not Phase 5)

`salnativewidgets-gtk.cxx` reads `widget->style` at ~63 sites to pass
to `gtk_paint_*` and reads `style->xthickness/ythickness` at 15 sites.

- `widget->style` pointer reads: `gtk_widget_get_style()` is ancient
  (present since GTK 2.0; no Since annotation) — mechanical, purely
  syntactic replacement is safe (pure getter). Belongs with Phase 8
  (direct structure access) / Phase 10 (graphics), not Phase 5's
  state cleanup; do not mix into a Phase 5 commit.
- `style->xthickness/ythickness`: `GtkStyle` fields with **no GTK2
  accessor** — must keep. (GTK3 later exposed them as properties;
  irrelevant under the GTK2 constraint.)

## D. Already-API precedent (no action)

`gtk_widget_set_sensitive/show/hide/grab_focus/realize/ensure_style/
set_state` and the `gtk_widget_get_*` accessors are already used in
`gtkframe.cxx`, `gtkobject.cxx`, `atkfactory.cxx` (~13 sites) from
Phases 1–4. Sensitivity/visibility/focus *operations* in frame code
are API-based; only the flag *reads* in A1 and the cache-widget flag
word in A2 remain macro-based.

## Recommended Phase 5 implementation scope

On this evidence the honest Phase 5 implementation is **small or
empty**:

1. **SENSITIVE bit in `NWSetWidgetState`** — the only candidate with a
   pre-2.4 replacement. Investigate first with paint-output checks
   (button/check/radio/slider/tab/combo enabled+disabled renders);
   adopt only if pixel-identical. One-file, one-function commit.
2. Everything else: **keep**, with reasons recorded above (no
   2.4-compatible accessor, or no equivalent at all). Revisit A1/B
   only as part of a Phase 9 decision to raise the minimum version
   with guards.

Any Phase 5 code commit must be separate from Phase 6/8/10 work
(native-widget lifecycle, `->style` painting access, graphics) and
must not touch threading (`gtkinst.cxx` hook/mutex code).

## Coverage gaps carried over

ATK bridge-thread widget access, external Xdnd, and picker
accept/error-dialog cycles remain untested (see
`gtk-threading/runtime-coverage.md`); Phase 5 paint-path verification
for A2 should reuse the trace-instrumented build if desired, but no
threading changes are within scope.
