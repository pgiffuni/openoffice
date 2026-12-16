# Phase 15 — event dispatch and input handling (audit only)

Status: **audit only; no production code changed.**
Baseline: `gtk2` @ `ff9046cba7` (Phases 5–14 present). Dispatch
organization from Phase 12 is referenced, not re-decided; Strategy B
threading is untouched. XEvent entry path (GDK filter →
`CallEventCallback` → grabbed subset → widget signals) is documented
in Phase 12 §2 and not repeated here beyond input-relevant ordering.

## 1. Keyboard translation and modifier state

`signalKey` (`gtkframe.cxx:3122`) runs the IM pre-filter first
(§2), then `GTK_YIELD_GRAB()`, then:

- **Modifier-only keys** (Shift/Ctrl/Alt/Meta/Super L/R): tracked in
  `m_nKeyModifiers` (extended mask) with a manual fixup for the
  press/release asymmetry of the modifier mask in GDK events
  (Ctrl press lacks ControlMask, release carries it — comment at
  `:3173`); `SALEVENT_KEYMODCHANGE` is emitted with deferred
  mod-on-release semantics (`mnModKeyCode` held back while
  `m_bSendModChangeOnRelease`, emitted on release).
- **Alt-alone → `KEY_MENU` emulation:** a lone Alt press+release
  (no other modifiers except MOD3) synthesizes `KEY_MENU`
  input+up events (`:3204-3225`), gated by `m_bSingleAltPress` and
  `DeletionListener` checks after each callback.
- **Ordinary keys** go to `doKeyCallback` (`:3254` → `:322`):
  `GetKeyCode(keyval)` range/special table first (`:104`, incl.
  Sun-keyboard and NumLock X11 quirks); on miss, fallback via
  `gdk_keymap_translate_keyboard_state` at group 0 (Ctrl/Alt
  shortcuts must not translate to layout chars, #i42122; unmapped
  independent-part keys, #i52338). Modifier bits OR'd from event
  state. Unhandled press retries once with `GetAlternateKeyCode`
  (#i46889), then `KEYUP` when `bSendRelease`. DeletionListener
  guards every post-callback touch.

Modifier state hygiene: `signalFocus` clears
`m_nKeyModifiers`/`m_bSingleAltPress` on focus loss (`:2906-2908`,
Phase 2), so a modifier pressed before focus loss cannot stick.

## 2. IMContext lifecycle, focus, and preedit

`IMHandler` (owned by the frame, created lazily by
`SetInputContext`, `gtkframe.cxx:2334`; deleted with the frame and
in recreation teardown):

- **Key pre-filter:** `handleKeyEvent` (`:3522`) records each press
  (10-deep ring) so matching releases can be swallowed for IMs that
  don't filter releases themselves; holds a `g_object_ref` on the
  context across `updateIMSpotLocation()` +
  `gtk_im_context_filter_keypress()` (`:3524-3533`, Phase 7) with
  DeletionListener checks; consumed presses return true and reset
  `m_bSingleAltPress` in the caller, never reaching `doKeyCallback`.
  This runs **before** `GTK_YIELD_GRAB()` in `signalKey` — the
  deliberate trade documented since Phase 2 (IM filtering must
  decide consumption before VCL key handling; hooked mode covers
  the pre-grab segment via `ThreadsEnter`).
- **Focus:** `focusChanged` (`:3497`) bracket-wraps
  `gtk_im_context_focus_in/out` in X error-level push/pop, restarts
  preedit via a posted internal event on focus-in (if an input
  context with attributes exists), and cancels that posted event on
  focus-out. Called from `signalFocus` and from `Show(false)`.
- **Signals:** commit/preedit_changed/retrieve_surrounding/
  delete_surrounding/preedit_start/preedit_end connected in the ctor
  (`:3389-3400`), all dying with the context. Commit/preedit paths
  grab (commit at `:3632`, preedit-end at `:3807`); preedit_changed
  mutates handler state pre-grab (`:3708-3787`, grab at `:3789`);
  retrieve/delete_surrounding have no grab and call UNO text APIs
  (`lcl_GetxText`, `deleteText`) — hook-covered today, the standing
  Phase 2 gap if hookless operation were ever required.
- **Preedit lifetime:** `m_bPreeditJustChanged` demultiplexes
  commit-vs-preedit-change double reporting; spot location updated
  on every key input (#i51353) and on commit/preedit paths.

## 3. Mouse buttons, wheel, and pointer state

- `signalButton` (`:2713`): buttons 1–3 mapped
  (LEFT/MIDDLE/RIGHT), others dropped (wheel arrives via
  scroll-event). Coordinates from `x_root - maGeometry` (root-based,
  immune to decoration offsets) with RTL mirroring.
  **Pre-grab segment:** popup-close detection (`m_nFloats > 0` +
  `gdk_display_get_window_at_pointer == NULL`) and
  `gdk_display_pointer_ungrab` (#i30306: must release the implicit
  grab or drag-and-drop cannot grab) run before the grab — deliberate
  ordering, hook-covered. Post-callback `EndPopupMode` is guarded by
  `DeletionListener` and the `SAL_FLOATWIN_NOAPPFOCUSCLOSE` env /
  popup-mode flag checks.
- `signalScroll` (grab at entry, `:2810`): scroll direction/delta
  mapped to `SALEVENT_WHEELMOUSE` (Phase 2 inventory).
- `signalMotion`/`signalCrossing`: grab after geometry snapshot
  (Phase 2 late-grab reads are plain field reads of
  `maGeometry`, no callbacks).
- Pointer grabs come in two mechanisms, kept separate by design:
  `GtkSalFrame::grabPointer` (GDK pointer grab for float windows,
  skipped when any GtkPlug frame exists in favor of the X11 grab
  path below it, `:2190`) and display-level `CaptureMouse`
  (`gtkdata.cxx:487`, VCL mouse capture). Float-grab accounting
  itself is Phase 11's `m_nFloats` (balanced there).

## 4. Focus ordering

`signalFocus` (grab at entry, `:2899`): suppresses
GETFOCUS/LOSEFOCUS callbacks entirely while `m_nFloats > 0`
(floats open) after clearing modifier/alt state and notifying the
IM handler + printer update. This is the exact gate the Phase 11
counter leak would have wedged; with the counter balanced it
re-enables as soon as the last counted float disappears. Focus
transitions themselves are VCL-driven (`askForXEmbedFocus` on plug
button press, `m_bSetFocusOnMap` on show) — the backend does not
synthesize focus events beyond forwarding GDK's.

## 5. Propagation summary

GDK filter (external consumer + grabbed subset, Phase 12 §2) →
widget signals (this phase) → `CallCallback(SALEVENT_*)` into VCL
winproc. Posted events (Select, settings, preedit restart) travel
the `userEventFn` idle source (Phase 12 §3). No path reorders or
duplicates: filter-consumed events are removed, grabbed handlers
return `sal_True` only when the event is consumed (key/IM) or
`sal_False` to let GTK default handling (expose/focus) proceed.

## 6. Findings

**SAFE (retain):**
- DeletionListener reentrancy guards are applied consistently after
  every `CallCallback` that can destroy the frame (key, button,
  IM filter, commit paths).
- Modifier tracking (deferred mod-on-release, mask fixups, focus-loss
  clearing) and Alt-alone `KEY_MENU` emulation are self-contained
  and state-consistent.
- IM ref-held filtering and focus bracket/error-level handling.
- Pre-grab segments are deliberate (IM consumption decision, drag
  ungrab) and hook-covered in the only supported mode.

**INVESTIGATE (documented, no defect demonstrated):**
- Hookless-mode gaps in pre-grab segments (`signalKey` IM filter,
  `signalButton` popup-close check, `signalConfigure` geometry) and
  no-grab IM surrounding-text handlers — all covered by the hook in
  practice (Phase 2). Relevant only if the unhooked fallback ever
  became a supported configuration.
- `sal_source_prepare` unlocked `pending` callbacks (Phase 12 §3):
  poll-only today.

**CHANGE CANDIDATE:** none. No input-handling reorganization is
justified: dispatch order, grab placement, IM filtering order, and
focus gating are established contracts with in-code rationale
(#i30306, #i42122, #i44068, #i46889, #i51353, #i99360). Reordering
any of them for tidiness would risk the exact regressions those
comments record.

## 7. Runtime validation plan (deferred)

Typing with/without IME preedit, Alt-menu navigation, clipboard
round-trips, drag-and-drop, wheel scrolling, focus loss mid-modifier,
popup open/close focus behavior — with the threading trace enabled,
asserting balanced pairs and no depth anomalies. Joins the Phase 17
acceptance matrix; not performed in this audit phase.
