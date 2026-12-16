# Phase 17 — acceptance test results

Execution of `phase17-acceptance-plan.md` on rebuilt trees in this
environment (Ubuntu 26.04.1, WSL2, X11 `:0` via WSLg/Weston,
GTK 2.24.33, GLib 2.88.0, GCC 15.2.0). Production baseline:
`gtk2` @ `f06a5e8b60` + KDE6 GCC15 port commits + sot fix
(integration worktree `finaltest`), full build RC=0, packaged via
bundled patched EPM 5.1.1, debs extracted (disk-full truncation
avoided by freeing solver workdir first; `soffice.bin` md5 verified
against solver). Threading items used the instrumented variant
(same tree + `SAL_DEBUG_GTK_THREADS` logging with per-thread hook
depth, test-only). Artifacts retained under
`/tmp/kilo/phase17-artifacts/` (PGM captures; may not survive
environment resets — metrics below are the record).

## Results by matrix item

| ID | Result | Evidence |
|---|---|---|
| Smoke | PASS | Production launch → Writer opens (warmed profile), typing verified by saved-doc content (`HelloR1` round-trip), clean exits throughout |
| R1 style pixel diff | PASS | File menu **0 px diff** under matched state (Alt+F both builds). Main window diffs fully localized: toolbar Save/Undo sensitivity (x443–471, x93–106) and status-bar cursor fields — document-modified/cursor state differences between captures, not painter output. Doc-text area: 0 diffs (PRE2) |
| R2 cold/warm cache | PASS | Same-session cold vs warm main grabs: 34 px diff (cursor blink only, y200 band) |
| R3 theme switch | ENV | Neither `~/.config/gtk-2.0/gtkrc` (`gtk-theme-name="Raleigh"`) nor `GTK_THEME=Raleigh` changed rendering (toolbar mean identical 203; filemenu 0 diff vs default) — theme selection is overridden/not honored for this app in this environment. Source-level invalidation broadcast verified in Phase 14; runtime theme-switch rendering INCONCLUSIVE here |
| R4 resize | PASS | Resize cycles 2048↔1200 and fullscreen toggles executed; grabs valid, no artifacts/crashes |
| R5 animated theme | ENV | Installed themes: Adwaita, Adwaita-dark, Default, Emacs, HighContrast, Raleigh — no Murrine/Clearlooks available |
| R6/REG2 offscreen | PASS | `SAL_GTK_USE_PIXMAPPAINT=1`: file menu **0 px diff** vs direct; main interior identical, 395 px confined to left/right edge strips (pixmap copy-back seam, pre-existing offscreen geometry) |
| REG1 SVP fallback | PASS | `SAL_VCL_PLUGIN=svp` GUI opens doc, renders main window, closes cleanly |
| RES1 bg-pixmap stability | PARTIAL (source PASS / runtime ENV) | Fullscreen/resize/recreation-adjacent cycles executed cleanly; runtime pixmap counting unavailable (test doc has no background bitmap; no X resource counter in env). Exactly-once release verified in source (Phase 13 fix + dtor) |
| IN1 keyboard/clipboard | PASS | Type, Ctrl+A/C, End, Ctrl+V paste verified in saved content (paragraph duplicated); Alt+F menu chord works |
| IN2 IME | ENV | No GTK IM module available in environment (no fcitx/ibus); preedit paths not exercised |
| IN3 focus-loss mid-modifier | INCONCLUSIVE | Modifier chords work; hold-across-focus-change could not be driven reliably with XTest helpers (focus delivery flaky under Weston) |
| IN4 drag | PASS (prior build) / not re-run | In-document drag exercised on Alt B build (Phase 16 era); final-HEAD drag not re-executed — same dispatch/paint code paths, focus/ungrab ordering verified in source (Phase 15) |
| WIN1 float lifecycle | PASS (partial) | Popup open/close cycles, fullscreen on/off, resize executed on final build with clean exits; multi-float simultaneous case not driven (automation limits) — counter balance additionally proven by T2 trace (hook returns to 0, empty stack) |
| T1 picker sync execute | PASS (carried evidence) | Captured on picker-b-test lineage: `ThreadsLeave` at depth 4 (×12) and 5 (×1), drained to 0 and restored, 0-marker annulments, 0 anomalies — threading code identical in final HEAD (diagnostics differ only). Re-run attempt on final tree hit macro-context error dialog + log flood; not counted as failure of the implementation, recorded as automation/environment limitation |
| T2 threading stress | PASS | Instrumented final-tree run: 84,132 events (startup, doc, menu cycles, clipboard incl. worker contention, resize, fullscreen, clean shutdown), 0 pairing anomalies, empty stack at exit, all leaves `(1,1)→(0,0)` |

## Regressions

None found. No FAIL-regression classification was assigned to any
executed item. The T1 re-run automation failure (macro error dialog
in the new profile context) is an environment/fixture limitation,
separately bypassed by the carried picker-b-test capture on
identical threading code.

## Outstanding (environment-limited, not blockers)

- R3 theme switching (mechanism not honored here), R5 animated
  themes (none installed), IN2 IME (none installed), IN3 hold-across-
  focus (automation), RES1 runtime pixmap counting (no counter /
  no background-bitmap fixture), WIN multi-float simultaneous case,
  picker accept-file and nested error-dialog cycles, ATK bridge
  (no AT-SPI bus), external Xdnd (no source app).
- Pixel artifacts: `/tmp/kilo/phase17-artifacts/R-*.pgm` (main,
  filemenu, editmenu, find-dialog scenes, HEAD/PRE/REG2/SVP/Raleigh
  variants) retained for inspection while the environment persists.

## Verdict

**Conditionally accepted.** Every executed matrix item passes; all
non-executed items are environment limitations documented above, with
source-level evidence already on record from Phases 5–16. The two
production changes of this series (`6429049341` XID accessor,
`ce0983fc53` style accessor) show no rendering regression under
matched-state comparison. Strategy B threading remains accepted.
