# Phase 9 — GTK version compatibility and deprecated API audit (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `163bbe381a` (Phase 8 implementation commits
present). Compatibility baseline under audit: **`gtk+-2.0 >= 2.4`**
(configure-enforced). Since-version evidence from upstream
`gtk-2-24` sources (`gtk/gtkwidget.c`, `gdk/gdkscreen.c`,
`gdk/x11/gdkdrawable-x11.c`, `gdk/x11/gdkwindow-x11.c` doc blocks)
and installed 2.24.33 headers.

## 1. Declared requirements (build system)

| Requirement | Source | Enforcement |
|---|---|---|
| `gtk+-2.0 >= 2.4` | `main/configure.ac:6743` `PKG_CHECK_MODULES(GTK, gtk+-2.0 >= 2.4 ...)` | Hard error if missing (`--disable-gtk` escape) |
| `gdk-pixbuf-xlib-2.0 >= 2.2` | same line | Hard error |
| `gthread-2.0` | `configure.ac:6745` | Hard error |
| `gtk+-2.0 >= 2.10` (systray only) | `configure.ac:6748` probe `GTK_2_10` → `ENABLE_SYSTRAY_GTK` | Optional feature gate; systray component only built when met |
| `dbus-glib-1 >= 0.70` | `configure.ac:6758` | Only with `--enable-dbus` |
| `cairo >= 1.0.2` | `configure.ac:6847` | Only for system-cairo feature; backend itself calls no cairo functions (font-options pointer pass-through only, `salnativewidgets-gtk.cxx:3569-3576`) |
| fpicker recheck | `main/fpicker/Module_fpicker.mk:35,41` `pkg-config --exists 'gtk+-2.0 >= 2.4.0'` | Build-time error if the configure-time check was bypassed; consistent duplicate |

Header/library consistency: all GTK compile/link flags flow from the
single `PKG_CHECK_MODULES(GTK, ...)` probe (`GTK_CFLAGS`/`GTK_LIBS`)
into `Library_vclplug_gtk.mk`; there is no second, divergent detection
path for the VCL plugin. The fpicker recheck is redundant but
consistent.

## 2. Conditional compilation in the backend

- **`GTK_CHECK_VERSION` compile-time guards: none.** Zero occurrences
  in `main/vcl/unx/gtk/**`, `main/vcl/inc/unx/gtk/**`, or the GNOME
  fpcker. Version adaptation is done exclusively with runtime checks:
  - `gtk_check_version(2, 2, 0)` at instance creation
    (`gtkinst.cxx:176`) — below the configure minimum, hence always
    true on supported builds; historical residue, harmless.
  - `gtk_check_version(2, 14, 0)` before connecting
    `monitors-changed` (`gtkdata.cxx:703`) — correctly avoids an
    assertion on pre-2.14 runtimes; the signal itself is the versioned
    feature.
  - `gtk_check_version(2, 10, 0)` before reading link colors
    (`salnativewidgets-gtk.cxx:3360`, "link colors came in with 2.10").
- Build-config gating: systray component inclusion via
  `ENABLE_SYSTRAY_GTK` (configure probe above); no `ENABLE_GTK` /
  `HAVE_GTK_*` conditional code in backend sources (the plugin is
  either built whole or not at all).
- `OSL_DEBUG_LEVEL` debug-print blocks are orthogonal to GTK version.

## 3. Post-2.4 APIs used without guards (compile-time baseline gaps)

These compile and run correctly on GTK 2.24 (the only version
exercised in this environment) but would **fail to compile against
true GTK 2.4–2.17 headers**. They are pre-existing in-tree usages,
inventoried here for the first time; none was introduced by
Phases 5–8 (Phase 8's `gdk_x11_drawable_get_xid` is 2.4-available,
verified in `GTK_2_4_0` sources).

| API | Since | Unguarded uses |
|---|---|---|
| `gtk_widget_set_can_focus()` | 2.18 | `salnativewidgets-gtk.cxx:3952`, `:3957` (toolbar cache buttons) |
| `gtk_widget_set_can_default()` | 2.18 | `:3953`, `:3958` |
| `gdk_screen_get_font_options()` | 2.10 | `:3572` (style-settings font options) |
| `gtk_widget_get_window()` | 2.14 | `gtkobject.cxx:57`, `:100`, `:129` (socket window access) |

Classification: **INVESTIGATE (baseline honesty).** Either guard these
sites (`#if GTK_CHECK_VERSION(...)` fallbacks: skip the call / use
`->window` field) or raise the configure minimum with a recorded
decision. This audit recommends neither silently: the practical
support floor today is far above 2.4, but the configure declaration
currently overpromises. Listed as a Phase 9 finding; resolving it is
a separate, explicitly-scoped change (likely a minimum-version bump
decision, not per-site guards).

Note the asymmetry this creates with Phase 5: the retained
`GTK_WIDGET_REALIZED/MAPPED` macros (accessors need 2.20) and
`->window` field reads (accessor needs 2.14) are *more* 2.4-compatible
than neighbouring unguarded accessor calls — further reason the
Phase 5 "keep" dispositions were correct at the declared baseline.

## 4. Deprecated-in-GTK3 APIs that remain valid GTK2 (keep)

All of the following are current, supported idioms throughout GTK
2.x and deprecated only in GTK3+; retaining them is correct GTK2
practice, not legacy debt:

- `gdk_pixmap_new` / `gdk_gc_new` (pixmap/GC creation; cairo surfaces
  are the GTK3 replacement, out of scope).
- `gtk_widget_set_rc_style`, `gtk_widget_ensure_style`,
  `gtk_widget_get_style` (all ancient; the last has no Since
  annotation, i.e. pre-2.4).
- `GtkStyle` public fields (`fg/bg/base/text/light/dark/mid`,
  `xthickness/ythickness`, `font_desc`) — the GTK2 painting API
  (Phase 8 §B).
- `GtkCombo` (deprecated since 2.4 itself, present through all 2.x;
  no field getters — Phase 8 §D).
- `gdk_window_foreign_new_for_display` (`Since: 2.2`, deprecated in
  2.24 only in favour of the X11-specific variant; valid throughout).
- `gtk_dialog_run` modal loop pattern (picker; GTK2-native).
- Flag macros `GTK_WIDGET_FLAGS/SET_FLAGS/UNSET_FLAGS`,
  `GTK_WIDGET_REALIZED/MAPPED`, `GTK_WIDGET_STYLE` — the supported
  GTK2 access forms at the 2.4 baseline (Phase 5).

No API deprecated *within* the 2.x series in a way that breaks
2.24 behaviour was found in use; no GTK3-only API (e.g.
`gtk_widget_get_window` is 2.14 GTK2, `gdk_x11_*` are GTK2 X11
specifics, `GtkStyleContext`, `GdkRGBA`, `gtk_application`) occurs
anywhere in the backend.

## 5. Findings

**SAFE (retain):** configure-level detection is single-sourced and
consistent (one `PKG_CHECK_MODULES` for the plugin, fpicker recheck
equivalent); runtime version gates used where signals/properties are
versioned (2.10 link colors, 2.14 monitors-changed); all
GTK3-deprecated idioms in use are valid throughout GTK 2.x; no
accidental GTK3 dependencies.

**INVESTIGATE:** the four unguarded post-2.4 APIs in §3
(`set_can_focus`/`set_can_default` 2.18, `gdk_screen_get_font_options`
2.10, `gtk_widget_get_window` 2.14). The declared 2.4 minimum is
currently not compile-true. Resolution is a policy decision (guard
sites vs raise minimum), explicitly out of scope for this audit;
recorded here so the gap is visible before anyone relies on 2.4.

**CHANGE CANDIDATE:** none in this phase. (The §3 items become
candidates only under a decided minimum-version policy.)

## 6. Runtime validation

None performed in this phase (audit only; no build was produced for
it, and previous runtime evidence remains in
`../gtk-threading/runtime-coverage.md`). If the §3 baseline gap is
ever resolved by raising the minimum, re-run the configure probe on
the new floor and the Phase 6/8 runtime spot checks (frame creation,
native paint, picker) on that version.

## Disposition (closed 2026-12-16)

The four unguarded post-2.4 API groups in §3 are **accepted** without
fallback work. Policy going forward:

- Effective supported baseline is **GTK+ 2.24.33** (the version the
  backend is built and runtime-validated against); GTK3/GTK4 remain
  out of scope.
- The configure check retains `gtk+-2.0 >= 2.4` for now; the gap
  between the declared configure minimum and the effective baseline
  is intentional and recorded here rather than inferred.
- Post-2.4 APIs available in 2.24.33 are acceptable without
  compatibility fallbacks; GTK2-deprecated-but-current APIs are
  retained as the appropriate GTK2 interfaces.
- Compatibility guards are preserved only where they serve a real
  runtime requirement (the 2.10/2.14 `gtk_check_version` gates).

Phase 9 closed documentation-only. No retrofit of GTK 2.4
compatibility is to be undertaken.
