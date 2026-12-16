# Phase 8 — direct GTK structure access and deprecated idioms (audit only)

Status: **audit only; no production code changed by this report.**
Baseline: `gtk2` @ `bb285997ab` (Phase 5 audit + SENSITIVE
investigation present). Threading and Phase 5/6/7 conclusions are
preserved unchanged. Compatibility baseline remains
`gtk+-2.0 >= 2.4`; "Since" versions verified against upstream
`gtk-2-24` sources (`gtk/gtkwidget.c`, `gdk/x11/gdkdrawable-x11.c`)
and installed 2.24.33 headers.

## Method

Searched `main/vcl/unx/gtk/**` + `main/vcl/inc/unx/gtk/**` for:

- `GtkWidget` field access: `->(flags|state|window|parent|style|allocation|requisition|events|colormap|visual)`
- `GtkStyle` fields: `->style`, `style->(xthickness|ythickness|font_desc|fg|bg|base|text|light|dark|mid|bg_pixmap)`
- Deprecated-struct fields: `GTK_COMBO(...)->(entry|button)`,
  `GTK_TOGGLE_BUTTON(...)->active`, `GTK_RANGE(...)->adjustment`,
  `GTK_PROGRESS_BAR(...)->fraction`
- XID macros: `GDK_WINDOW_XWINDOW|XID`, `GDK_DRAWABLE_XID`,
  `GDK_PIXMAP_XID`
- GTK2-era idioms that are deprecated only in GTK3+:
  `gdk_pixmap_new`, `gdk_gc_new`, `gtk_widget_set_rc_style`,
  `gtk_widget_get_style`, `GTK_WIDGET_STYLE`

## A. `GtkWidget` fields

| Access | Sites | Replacement | Since | Classification |
|---|---|---|---|---|
| `->window` (`gtkframe.cxx:700`, `:3287`) | 2 | `gtk_widget_get_window()` | 2.14 | Keep (guarded replace possible; Phase 5 §B) |
| `->parent`, `->allocation`, `->requisition`, `->events`, `->colormap`, `->visual` | 0 | — | — | Nothing to do |
| `->style` (pointer reads for `gtk_paint_*`) | 63, all `salnativewidgets-gtk.cxx` | `gtk_widget_get_style()` | ancient (no Since annotation; already called at `:2327`, `:3302`, `:3322`, `:3387` in the same file) | **Safe replace candidate** (pure getter, identical pointer; batch separately with paint verification — see §F) |
| `->state`, `->flags` | 0 direct (flag access is via macros, §E) | — | — | Phase 5 disposition stands |

## B. `GtkStyle` fields (painting — do not touch without rendering evidence)

| Access | Sites | Replacement in GTK2 | Classification |
|---|---|---|---|
| `style->xthickness / ythickness` | 15 lines (`:1188-1191`, `:2034`, `:2086`, `:2205`, `:2220-2221`, `:3137`, `:3199`, `:3238-3244`) | **none** — published struct fields in GTK2; no accessors exist | **Keep** |
| `style->fg/bg/base/text/light/dark/mid[i]` (color reads `:3280-3286` debug print, `:3311`, `:3323-3333` color extraction) | ~10 | none (public GTK2 struct fields) | **Keep** |
| `style->font_desc` (borrowed reads `:3435-3439`, `:3494`) | 6 | none needed (borrowed field reads via Pango getters on the borrowed descriptor) | **Keep** |
| `style->bg_pixmap[i]` | 0 | — | Nothing to do |

`GtkStyle` in GTK2 is a publicly defined struct; its fields *are* the
API. GTK3's property/getter replacements are out of scope under the
GTK2 constraint.

## C. `GdkWindow` / drawable access

| Access | Sites | Replacement | Since | Classification |
|---|---|---|---|---|
| `GDK_WINDOW_XWINDOW` / `GDK_WINDOW_XID` macros | 12 (`gtkframe.cxx` 9, `salnativewidgets-gtk.cxx` 2, `gtkobject.cxx` 1) | `gdk_x11_drawable_get_xid()` — in 2.24 headers the macros themselves expand to this call (`gdk/gdkx.h:113-114`); function has no Since annotation (ancient X11 API) | ancient | **Safe replace candidate** (pure getter, identical XID; separate commit) |
| Direct `GdkDrawable`/`GdkWindow` struct fields | 0 (`GdkDrawable` is opaque in GTK2) | — | — | Nothing to do |
| `gdk_pixmap_new`, `gdk_gc_new` | 2 + 1 (`salnativewidgets-gtk.cxx:2320`, `:3637-3638`) | none needed in GTK2 (deprecated only in GTK3 in favour of cairo) | current for 2.x | **Keep** |

## D. Deprecated widget structs

| Access | Sites | Replacement | Classification |
|---|---|---|---|
| `GTK_COMBO(w)->entry` (`:1886`, `:3910`, `:3916`), `GTK_COMBO(w)->button` (`:2165-2166`, `:3915`) | 6 | **None for `GtkCombo`** (deprecated since 2.4; struct fields have no getters). Equivalent is migrating the cache widget to `GtkComboBox`, a widget-class change with different children/layout — not a mechanical accessor swap | **Keep**; migration decision belongs to a future graphics phase, not Phase 8 |
| `GTK_TOGGLE_BUTTON(w)->active = …` (`:1300-1301` radio, `:1348` check) | 3 writes, 0 reads in backend | `gtk_toggle_button_set_active()` (ancient) | **Safe replace candidate** — setter emits `toggled` (no handlers on cache widgets, Phase 5 §2), queues redraw only if drawable (cache widgets unmapped), and `NWSetWidgetState`'s following `gtk_widget_set_state()` re-imposes final state. Verify by paint comparison if adopted |

The combo cache widget is created with the deprecated
`gtk_combo_new()` (`:3906`); that choice, not the field accesses, is
the long-term issue, and it is out of scope here.

## E. Flag macros (Phase 5 disposition unchanged)

`GTK_WIDGET_REALIZED/MAPPED` reads (9, `gtkframe.cxx`) and the
`NWSetWidgetState` flag-word manipulation (`salnativewidgets-gtk.cxx`)
were inventoried and dispositioned in Phase 5: keep (accessors need
2.20; no setters exist for HAS_FOCUS/HAS_DEFAULT/full-word restore).
Not re-litigated here.

## F. Findings

**Safe replace candidates (later, separate commits, each with paint/runtime verification):**

1. `widget->style` → `gtk_widget_get_style(widget)` (63 sites, one
   file). Pure getter; already used in the same file. Largest batch —
   recommend its own commit + paint-output comparison.
2. `GTK_TOGGLE_BUTTON(w)->active =` → `gtk_toggle_button_set_active()`
   (3 sites). Semantics argument in §D; verify check/radio paints.
3. `GDK_WINDOW_XWINDOW/XID` → `gdk_x11_drawable_get_xid()` (12 sites).
   Pure getter; verify XID-dependent paths (frame registry, grab).

**Keep (no GTK2-compatible equivalent or intentional per Phase 5):**

- All `GtkStyle` field reads (thickness, colors, `font_desc`).
- `GtkCombo` `->entry/->button` access (no getter; migration is a
  widget-class change).
- Flag macros and `NWSetWidgetState` flag-word handling (Phase 5).
- `->window` reads (2.14 accessor vs 2.4 minimum).
- `gdk_pixmap_new`/`gdk_gc_new`/`gtk_widget_set_rc_style` — current
  GTK2 idioms, deprecated only in GTK3+.

**Investigate:** none beyond the candidates above. In particular no
direct `GdkDrawable`/`GdkWindow` struct-field access exists to
investigate (opaque in GTK2), and no `->allocation/requisition/parent`
accesses remain.

## G. Recommended implementation order if pursued

1. XID macros (smallest, pure getters) → smoke test frame registry/grab.
2. Toggle `->active` (3 sites) → paint comparison for radio/check.
3. `->style` reads (63 sites) → paint-output comparison per control.
Each as its own commit; none combined with threading or lifecycle
changes. This audit commit changes no production code.

## H. Implementation steps 1–2 disposition (2026-12-16)

Step 1 (XID macros) implemented as `6429049341`: 13 sites converted to
`gdk_x11_drawable_get_xid()`. Availability at the 2.4 minimum verified
in upstream `GTK_2_4_0` sources (`gdk/x11/gdkdrawable-x11.c`
`gdk_x11_drawable_get_xid` present since 2.4.0); no new includes
needed (`gdkx.h` already pulled in via `gtkdata.hxx`/`gtkframe.hxx`/
`gtkgdi.hxx` in all touched files). Syntax-checked clean.

Step 2 (toggle `->active` writes) **investigated and rejected**: the
radio paint code documents the direct assignment as deliberate
(`salnativewidgets-gtk.cxx:1293-1299`, issue #i59666 — the setter
produces intermediate animated-theme states). Independently,
`gtk_toggle_button_set_active()` would (a) overwrite the widget state
just set by `NWSetWidgetState` with ACTIVE/NORMAL, and (b) enforce
radio-group exclusivity, changing the sibling's final active flag
(direct assignment leaves sibling=TRUE when unchecked-by-design).
Final paint states would therefore diverge from the current code even
though `gtk_paint_*` receives an explicit state. The three direct
assignments are retained; no Step 2 commit.

## I. Step 3 implementation disposition (2026-12-16)

Step 3 implemented as `ce0983fc53` (standalone commit): all 63
`widget->style` reads in `salnativewidgets-gtk.cxx` replaced with
`gtk_widget_get_style(widget)`. Source-level equivalence: the accessor
returns the identical borrowed `widget->style` pointer; all receivers
are cache widgets alive until `deInitNWF`, fetched at each use, so no
lifetime or theme-replacement behavior changes; no `GtkStyle` fields,
painting order, geometry, or `GtkCombo` child accesses were touched.
Syntax-checked clean against GTK 2.24.33 headers.

**Rendering acceptance remains pending:** pixel comparison of
representative controls (button, check, radio, combo, scrollbar,
toolbar, tab, slider, treeview, progress, menu items) in enabled,
disabled, focused, pressed, selected, and insensitive states — plus
an animated theme (Murrine/Clearlooks) if available — has not been
performed (no runnable build in the audit environment). Any visual
difference found later is to be investigated separately, not fixed
inside the conversion commit.
