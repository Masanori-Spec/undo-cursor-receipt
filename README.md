# UndoCursorReceipt

[配布ZIPをダウンロード](./UndoCursorReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility receipts for Java Swing UndoManager history: significant/insignificant grouping, cursor-direction choice, redo branch deletion, bounded retention, discard, and end/compound transition. Undoing a significant edit can also undo trailing insignificant edits. Redoing can restore only through the next significant edit and leave an insignificant tail. Reducing history limits or discarding history does not rollback the active application state. An edit applied by the application before a rejected history registration is still an applied edit.

Declare old and candidate operation sequences, fixed synthetic numeric-token fixture, and required observations. Find minimum permitted configuration/operation edits with actual UndoManager/AbstractUndoableEdit callbacks and independent past/future and active-token model. Export standalone exact replay. Useful for regression checks of local editor history policy, not for undoing real user work. Unlike DocumentAnchorReceipt (Position and line changes, undo excluded), this investigates history management itself. No actual document, filesystem undo, GUI, arbitrary callbacks, arbitrary commands, serialized edits, application data, multithreading, network or external side effects.

## Run

Python 3 standard library and trusted installed OpenJDK 21.0.13.1 source launcher (Linux / Python 3.12.16 tested, java.desktop headless). No external dependencies.

    python3 -B undo_cursor.py plan examples/01-redo-branch-dropped-by-new-edit.json --out receipt.json --export replay
    python3 -B undo_cursor.py check examples/01-redo-branch-dropped-by-new-edit.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir observation

Use new output paths. Exit 0 certified/verified, 3 HOLD, 2 invalid input/I/O. Export replay.py, UndoCursorProbe.java, recipe, trace, observations, .final and .evidence.json. .final is canonical ASCII JSON plus LF, not real editor history. Check recomputes full receipt.

## Concrete behavior

- Seed edits (delta,significant): (1,true),(2,false),(3,true),(4,false), total10. Undo reverses IDs3,2 in that order, value3. Add new significant delta2 => ID4, redo IDs3,2 die, history [0,1,4], active [0,1,4], value5. This repairs a mistaken redo instead of new edit in the main contract.
- Undo twice then redo twice: active IDs0,1,2, value6, ID3 (insignificant) remains undone. canUndo true, canRedo false, canUndoOrRedo false. undoOrRedo chooses redo because the cursor has a future entry; it does not fall back to undo and throws CannotRedoException here. Both per-edit status and manager ability differ.
- Limit2 at cursor after undo of IDs3,2 retains IDs1,2, calls die on IDs3 then0, keeps value3. Applied ID0 remains active but no longer undoable by the manager. With six significant seed entries and three undos, reducing to2 retains IDs2,3 and drops both sides (IDs5,4,1,0). Increasing a limit cannot restore dead edits. Limit0 accepts a new edit and immediately kills its history entry while its applied token/value remain.
- discardAllEdits() sends die to retained edits; it does not invoke undo. Actual application value and active IDs remain. The observed callback order for discard in this version is forward history; limit trim and redo-branch trim remove in reverse within the affected range.
- end() converts the current manager to compound mode after dropping future entries. Explicit undo reverses every retained edit (ignores significance grouping) and explicit redo replays all. canRedo after compound undo is true but undoOrRedo still selects undo in this pinned test and canUndoOrRedo false. An explicit end on an empty manager can admit an undo with zero callbacks. setLimit after end throws RuntimeException. 
- push applies the synthetic delta and token before addEdit; if addEdit after end returns false, this simulated application already made the edit. The manager did not secretly apply it. Evidence exposes rejected/applied tokens not managed by its history. A zero delta can still add an active ID; opposite deltas can net to zero without equivalent history.

## Contract version 1

1..8 steps, 1..4 fixtures with ASCII IDs, 1..60 views (at least one hard). Each step old and 1..5 distinct choices; index0 candidate. Fixture exactly base integer -10..10, limit integer -1..8 (-1 unbounded), seed 0..6 pairs [delta integer -4..4, significant boolean]. Synthetic edits ID increments from 0 per reset, maximum 14 edits in a sequence. The application maintains exact integer value and a set of applied IDs. Custom Delta extends AbstractUndoableEdit; it calls super.undo/redo/die, adjusts token application/value only on successful undo/redo, and records callbacks. It never merges/replaces another edit (default superclass addEdit/replaceEdit false). No CompoundEdit children except the actual UndoManager's own end mode.

Policy exactly op,a,b; push a delta -4..4, b=0 insignificant/1 significant, synthetic mutation occurs once then m.addEdit. limit a=-1..8 and b=0. noop/reset/undo/redo/auto/discard/end a=b=0. auto calls undoOrRedo. end calls actual UndoManager.end. discard calls discardAllEdits. reset creates a fresh manager and applies fixed seed (not undoing the previous scenario), initial seed callbacks omitted after setup. No arbitrary edit merging, subclass faults, failing child callbacks, arbitrary external state, serialized history, concurrency or real undo actions.

## Model and native observations

Actual manager subclass reads protected retained edits vector and next significant edit accessors while in progress; no reflection/private cursor access. Actual edit status/canUndo/canRedo and manager booleans queried. The production model tracks retained ID sequence + next-add index, edit membership and active token ledger. Independent oracle uses explicit past/future deques and active token set, recalculates value from applied deltas and for limit reduction enumerates every contiguous window of required length and chooses the one whose left-side occupancy is centered nearest ceil(limit/2), clipping at sequence edges. Production direct formula is start=clamp(cursor-ceil(limit/2),0,size-limit). This is the bounded pinned limit behavior; exact end/auto and trim callback order are measured, not universal UI assumptions. Undo seeks nearest significant past edit and pops back through it; redo seeks nearest significant future edit and reapplies through it. When history limit removes entries, callbacks die but do not change token state. End discards future, then compound explicit undo/redo operate on entire remaining list. No direct model access to native private state.

Raw:
- value, active_ids (creation order), edits list (id,delta,significant,applied,alive,accepted,actual edit can_undo/can_redo), history retained IDs, limit, in_progress, manager_significant, can_undo, can_redo, can_auto, next_undo/next_redo (next significant IDs while open, null when closed). Applied flag records the synthetic token effect, not AbstractUndoableEdit private field. "Accepted" is addEdit return value even if limit immediately evicts it. History ID order and per-edit callbacks are actual.
- result kind void, accepted boolean, or exception class; status/ready; events ordered [kind apply/undo/redo/die, id, value, active IDs]. "apply" event is harness mutation before manager.addEdit; undo/redo/die are actual edit override callbacks. Actual events include post-operation synthetic state. Expected exceptions CannotUndoException, CannotRedoException and closed setLimit RuntimeException are normalized by class.

Derived: history_applied/undone lists and counts (observable done retained entries, not reading internal cursor); dead_ids/dead_applied_ids/rejected_applied_ids/detached_applied_ids; retained_significant/insignificant IDs; undo_span/redo_span computed from retained edit state and next significant or compound mode (actual successful callback lists checked); redo_tail_without_significant/undo_prefix_without_significant; auto_route (open future => redo else undo; closed observed undo); applied_value_consistent, history_alive, applied_prefix. value_delta,active_changed,history_changed,new_ids (non-reset newly created IDs), undone_ids/redone_ids/died_ids/died_applied_ids, retained_after_error, branch_dropped_ids (prior undone retained IDs killed by push/end, excludes other drops), state_retained_after_trim for limit/discard/end (including rejected limit), event_count/types, size/output_hex canonical raw evidence, diagnostic/mismatch. Nonapplicable null/false. No memory leak, production safety, undo semantics of arbitrary real edit or performance guarantee.

Views exactly id/fixture/stage (0 initial)/metric(state/status or named metric)/target old/candidate hard exact or soft secondary. Minimize number of modified choices from candidate, then number of changed declared observations including soft, then choice-index lexicographic. Entire first feasible depth checked; cap up to 10,000. Unsupported runtime, unknown native/model mismatch, infeasible choices or incomplete proof -> HOLD, no replay export. Error states and detached application state can be preserved intentionally; select desired hard observations.

## Verify

    python3 -B tests/oracle.py
    for i in 0 1 2 3; do python3 -B tests/matrix.py --shard "$i" > "matrix-$i.json"; done
    python3 -B tests/matrix_merge.py .
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

67 synthetic examples, independent exhaustive choice oracle, all significance patterns through six seeds, limits/undo cursors, deterministic wide native comparisons, standalone replay, input rejection, cap/mismatch HOLD. See VALIDATION.md. MIT inherited notices retained; no JDK bundled.

Primary API references: [Java SE 21 UndoManager](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/undo/UndoManager.html), [UndoableEdit](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/undo/UndoableEdit.html), [AbstractUndoableEdit](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/undo/AbstractUndoableEdit.html), [CompoundEdit](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/undo/CompoundEdit.html). Basic significant-edit grouping, redo branch trim, bounded history and compound end are documented; exact centering, callback order and auto after compound undo measured.
