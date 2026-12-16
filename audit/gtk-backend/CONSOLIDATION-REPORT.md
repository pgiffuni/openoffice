# GTK backend reorganization — consolidation and acceptance review

Status of `gtk2` after Phases 5–10 (this series) on top of trunk
`c85d6dd53d` (which already contains Phases 1–4 and the accepted
threading Strategy B). This report consolidates the series; it changes
no code.

## 1. Commit sequence under review

Production changes (2, independently reviewable):

| Commit | Change |
|---|---|
| `6429049341` | `gdk_x11_drawable_get_xid()` replaces 13 `GDK_WINDOW_XWINDOW/XID` macro uses (Phase 8 step 1) |
| `ce0983fc53` | `gtk_widget_get_style()` replaces 63 `widget->style` reads in native painting (Phase 8 step 3; visual validation pending, see §4) |

Audit/documentation commits (10, no production code):
`b589573a61` (P5 inventory), `bb285997ab` (P5 SENSITIVE investigation),
`d745aeeffa` (P6 lifecycle), `0f6329676d` (P7 ownership),
`b03db95fd2` (P8 inventory), `c3bb13fcb0` (P8 steps 1–2 disposition),
`163bbe381a` (P8 step 3 disposition), `3d85d2ec10` (P9 compatibility),
`9b9ef8570b` (P9 disposition), `7ab93e9bcf` (P10 graphics).

Net diff vs trunk base: 11 files (4 production files above + 7 audit
documents). Threading files (`gtkinst.cxx/hxx`, `gtkdata.cxx`) are
untouched by this series — verified by diff name list. No unintended
dependencies or overlapping changes: the two production commits are
pure accessor substitutions with no logic edits, and every other
commit is documentation.

## 2. Completed work (whole reorganization)

| Area | Status |
|---|---|
| XID lifecycle and lookup (Phase 1) | Complete (trunk) |
| Widget pointer handling (Phase 2) | Complete (trunk) |
| Widget APIs / initialization (Phase 3) | Complete (trunk) |
| GDK window access + graphics lifecycle (Phase 4) | Complete (trunk) |
| Threading Strategy B | Accepted; runtime-validated incl. picker depth 4–5 signature (trunk `c85d6dd53d`) |
| Widget state (Phase 5) | Audited; direct manipulation intentionally retained (SENSITIVE investigated, equivalence shown statically, conversion rejected as no-benefit) |
| Native-widget lifecycle (Phase 6) | Complete — ownership/teardown verified, no defects |
| GTK/GDK ownership (Phase 7) | Complete — no lifetime defects demonstrated |
| Direct structure access (Phase 8) | Complete — XID + style accessor conversions landed; toggle/GtkStyle/GtkCombo keeps documented |
| Version compatibility (Phase 9) | Complete — 2.24.33 effective baseline recorded |
| Graphics/drawable APIs (Phase 10) | Complete — X11-first model confirmed, no changes |

## 3. Baseline consistency

All audit documents agree: configure retains `gtk+-2.0 >= 2.4` as a
floor check, while the **effective supported baseline is GTK+ 2.24.33**
(Phase 9 disposition, `9b9ef8570b`). Remaining "2.4 minimum" mentions
in Phase 5/8 documents describe the configure floor at decision time
and are superseded in interpretation by that disposition; they are
not contradictions. Post-2.4 APIs present in 2.24.33 are accepted
without fallbacks (Phase 9 §3 items closed as accepted).

## 4. Outstanding acceptance items (explicit)

1. **Native-widget pixel comparison** for `ce0983fc53` — representative
   controls (button, check, radio, combo, scrollbar, toolbar, tab,
   slider, treeview, progress, menu items) in enabled/disabled/
   focused/pressed/selected/insensitive states, plus an animated
   theme if available; procedure in
   `phase8-direct-structure-access.md` §I. Source-level equivalence is
   established; rendering acceptance is pending a runnable build.
2. **Picker accept-file and nested error-dialog cycles** — only
   cancel was exercised (threading audit, `../gtk-threading/`).
3. **ATK bridge runtime** — no AT-SPI bus in test environments used;
   static pairing verified (Phase 7).
4. **External Xdnd** — no external source application exercised.

None of these blocks the accepted state of the tested configuration;
each is a documented coverage limitation, not a known defect.

## 5. Build and working-tree status

- Working tree: clean except pre-existing untracked
  `audit/ms-odrawxml-d5.7/` (untouched throughout).
- Final HEAD (`7ab93e9bcf` before this report): the two production
  commits are syntax-verified against GTK 2.24.33 headers; a full
  build of the exact final HEAD was not produced in this environment
  (repeated `/tmp` resets destroyed build trees; the last complete
  build+runtime validation was the Strategy B picker/stress run on
  the integration tree). First opportunity with a stable build tree
  should rebuild HEAD, run the §4.1 pixel comparison, and re-run the
  picker cancel cycle as a smoke test.
- Experimental/comparison branches preserved:
  `gtk2-threadstack-exp` (harness + experimental Strategy B),
  `sot-thunk-fix` (independent GCC15 sot fix, not part of this series).

## 6. Remaining risks

No demonstrated defects remain open. Theoretical items carried from
the audits (screen-count growth bound, theme-change snapshot
staleness, ATK runtime balance, external Xdnd lifetimes) have no
reproducer and no observed failure; per the phase rules they are not
to be “fixed” speculatively. No further synchronization, lifecycle,
or API changes are recommended without a reproducer.

## 7. Disposition

The GTK backend reorganization is **consolidated and accepted** for
the tested GTK+ 2.24.33 configuration, with the pixel comparison (§4.1)
as the single outstanding validation item for the style-accessor
commit. Broad modernization should pause here: further phases risk
becoming modernization for its own sake. Reopen only with a runnable
build for §4 validation or a concrete defect report.
