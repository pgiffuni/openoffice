# Phase 17 — consolidated acceptance test plan (plan only, not yet run)

Status: **plan only.** No tests were executed for this document; no
production code changed by it. Execution follows on a stable build
tree (see §2) and results are to be recorded per §7.

## 1. Baseline under test

- Code: `gtk2` HEAD at execution time (record exact hash). Production
  rendering/input items run on this tree. Threading items (T-series)
  run on the instrumented variant (same base + KDE6 GCC15 ports + sot
  fix + `SAL_DEBUG_GTK_THREADS` hook-depth diagnostic, picker-b-test
  lineage) because production `gtk2` no longer carries diagnostics.
- Effective baseline: GTK+ 2.24.33, GLib 2.88, GDK X11 backend,
  configure `gtk+-2.0 >= 2.4` retained (Phase 9 disposition).

## 2. Build configuration (recorded, from prior validated builds)

```
configure: prior known-good flags minus --enable-kde6, plus
  --disable-pam (dev package absent in test env; unused by GTK plug),
  JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64, CC/CXX=gcc/g++
  (system libxml2 for external raptor: SYSTEM_LIBXML=YES in env file)
bootstrap; env patches: ENABLE_UNIT_TESTS=NO,
  TARFILE_LOCATION=<main-tree>/ext_sources, ext_libraries Module stub
patched EPM built separately (BUILD_EPM=YES in main/epm), EPM env set
build: cd main/instsetoo_native && build.pl --all -P8  (resume on
  parallel-race aborts; never kill jobs mid-build)
package: same invocation reaches instsetoo_native EPM packaging;
  extract debs to /tmp/kilo/aoo-inst<N>; chmod -x program/javaldx
  (launcher javaldx probe hangs in this environment)
```

Known environment traps (all previously hit, all avoidable):
`/tmp` may be wiped between sessions — keep build trees under the
workspace if persistence matters; disk-full during deb extraction
silently truncates files — free ≥2G before extracting and verify
`soffice.bin` md5 against solver; `build.pl` must be run from
`main/instsetoo_native` (or module dirs), never bare `dmake`.

## 3. Fixtures

- **Document:** minimal `hello.odt` (zip with mimetype/content.xml/
  manifest, text "Hello picker trace") — generation recipe in
  `../gtk-threading/runtime-coverage.md` history; regenerate per run.
- **Profile:** fresh per test group; first launch shows Start Center
  (close it, relaunch — second launch opens the document directly).
  Delete `.~lock.*` in the doc dir between crashed runs; answer the
  recovery prompt "Yes" (cancel recovery) via Return on its window.
- **X11 helpers** (recreate as needed; behavior spec from prior runs):
  - `sendkey`: find window by title substring or `0x` id; focus;
    `__clickat__ x y` (window-relative), `__drag__`, `__resize__`,
    `__close__` (WM_DELETE), `__seq__` (sequential keys, optional
    `0x` focus target), chords (press-all/release-reverse).
  - `grabwin`: dump window image to PGM for OCR/pixel diff.
  - OCR: tesseract (extracted debs + eng data) with 3× upscale.
- **Known-good coordinates** (Writer window client area): menubar
  File center ≈ (25,12), Edit ≈ (52,12); toolbar New button ≈ (45,42)
  — confusing the two was the main automation failure mode. File
  popup is 212×562-ish at (14,56) rel. Writer; verify by OCR before
  clicking items; pixel-highlight verification (dark band mean) for
  keyboard navigation.
- **Macro picker fixture** (threading items): profile
  `user/basic/Standard/` with `scriptlb.xml`/`dialoglb.xml`
  (2001/library ns) **and** `script.xlb`/`dialog.xlb` (2000/library
  ns, same content) plus `Module1.xba` (2000/script ns) containing a
  synchronous `GtkFilePicker.execute()` sub — namespace/index details
  are load-bearing (Phase 16 session findings).

## 4. Test matrix — rendering (R)

| ID | Procedure | Expected |
|---|---|---|
| R1 style-accessor pixel diff (Phase 8) | Build parent-of-`ce0983fc53` and HEAD; screenshot identical dialog/menu/toolbar scenes under both; pixel-diff regions | Zero or explainable-only diffs; any diff = FAIL-regression candidate for `ce0983fc53` |
| R2 cold vs warm cache | First paint of each control type vs second paint (same session) | Identical output; no first-use artifacts |
| R3 theme switch | Restart with different `gtk-theme-name` (gtkrc) and mid-session rc change if possible; repaint all controls | Correct new-theme rendering; no stale pixmaps (bThemeChanged broadcast) |
| R4 resize | Drag-resize window through tab/menu/toolbar paints | No stale/clipped artifacts |
| R5 animated theme | If a Murrine/Clearlooks-class GTK2 theme is installed: button/check/radio enabled+disabled renders | No intermediate-state artifacts (i59666 class) |
| R6 offscreen path | `SAL_GTK_USE_PIXMAPPAINT=1` full paint matrix vs direct | Identical output |

Controls per test: push button (default/focused/pressed/disabled),
check (on/off/indeterminate × states), radio (checked/unchecked ×
states), combo (closed button + popup), spinbuttons, scrollbar
parts, tab items/pages, listbox button/option/scrolled areas,
toolbar buttons/toggles/grip, menubar items, popup menu items +
check/radiomarks, tooltip, progress bar, slider, tree expander.

## 5. Test matrix — resources, input, lifecycle, threading, regression

| ID | Procedure | Expected |
|---|---|---|
| RES1 bg-pixmap stability (Phase 13) | Frame with background bitmap; 10× fullscreen toggle + screen migration (xrandr if available) + reparent; count X pixmaps before/after (`xdpyinfo` resource stats or RSS) | Count stable (±0); background still rendered after return |
| IN1 keyboard/modifiers | Type text; Ctrl+C/V/X/A; Alt+F menu; Alt-alone opens first menu; Shift+Tab traversal | Correct edits/shortcuts; Alt-alone behavior per Phase 15 |
| IN2 IME | If an IM (fcitx/ibus) is available: compose, commit, cancel preedit, focus out/in mid-composition | No lost/duplicated text; preedit restarts cleanly |
| IN3 focus loss mid-modifier | Hold Ctrl (XTest), click other window, release, click back, type | No stuck modifier state in document |
| IN4 drag & pointer grab | In-doc text drag; popup open then outside click dismissal; drag after popup | Popup closes on outside click; drag works after (i30306 ungrab intact) |
| WIN1 float lifecycle (Phase 11) | Shown float through fullscreen/screen/reparent/destroy-while-open; multiple floats simultaneously | `m_nFloats` returns to baseline each time; focus events resume when last float closes, stay suppressed while another remains |
| WIN2 frame recreation | Document open → screen change/fullscreen → continue editing | No lost content/focus; graphics rebind (no blank/stale rewrites) |
| T1 picker sync execute (threading) | Macro `GtkFilePicker.execute()` on instrumented build; cancel via Escape | `ThreadsLeave` at depth ≥2 observed, drained to 0, restored on re-enter, 0 anomalies |
| T2 threading stress | Menu cycles, dialog open/cancel, clipboard round-trips, resize — instrumented build | Balanced pairs, empty stack at exit, no foreign-owner violations (pre-acquire snapshots excluded) |
| REG1 generic fallback | Disable native widgets (registry `Office.Common/Style/NativeWidget=false` or unsupported control) and paint | Generic VCL rendering correct |
| REG2 offscreen failure | Force pixmap failure path (`SAL_GTK_USE_PIXMAPPAINT=1` under memory pressure is unreliable — instead verify code-path by inspection + R6; classify ENV if not forceable) | Fallback to generic/direct without double-draw artifacts |

## 6. Classification rules

- **PASS:** expected result observed with recorded evidence.
- **FAIL (regression):** reproducible wrong behavior on the final
  HEAD that is absent on the pre-change build (bisect by commit for
  `ce0983fc53`/`6429049341`/`fd89cba4d9`/`1cc88ae5f4`).
- **ENV:** environment limitation (no AT-SPI bus, no external Xdnd
  source, no animated theme, single-screen WSLg) — recorded, not a
  failure.
- **INCONCLUSIVE:** automation could not drive the path reliably
  (record attempts; do not guess a pass).

No speculative fixes during execution: failures are recorded and
classified; fixes are separate commits after review.

## 7. Recording template (per test)

```
ID:        R1
Build:     <hash> / instrumented variant hash, configure summary
Env:       GTK 2.24.33, WSLg X11 :0, theme <name>, profile <fresh|warm>
Steps:     <exact actions incl. helper coords/keys>
Evidence:  <trace stats (events, anomalies, max depth), pixel diff metric, window list>
Result:    PASS / FAIL / ENV / INCONCLUSIVE + classification rationale
```

## 8. Execution order

1. Rebuild final HEAD (production) + instrumented variant (§2);
   record hashes in results.
2. WIN/IN smoke (app opens, doc loads, typing) — gates everything.
3. R1 pixel diff (needs both builds) → R2–R6.
4. RES1, T1–T2 (instrumented), REG1–REG2.
5. IN1–IN4 as environment permits (IME most likely ENV).
6. Consolidated acceptance report appended to
   `CONSOLIDATION-REPORT.md` §4 items.
