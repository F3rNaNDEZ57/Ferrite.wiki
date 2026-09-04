> _Mirrored from the project's planning vault_ (`vault/v1-plan.md`). These are working notes kept alongside the code, so they read as notes: they record what was decided and why, including the mistakes. Edits belong in the vault — a change made here is overwritten on the next mirror._

# Ferrite — v1 Plan

[[v1-scope]] answers *what* v1 is. This doc answers *in what order*, and
*what's decided vs. still open*. It's the output of stress-testing the scope
doc — most items below exist because something in the original scope was a
one-line bullet hiding a real design decision.

## Implementation deviations from this plan

- **`MemoryBackend` trait: deferred, not built in the M0 process-enumeration
  commit.** The architecture sketch in [[v1-scope]] names it, but v1 has
  exactly one platform (Windows-only, decided) and one implementation — a
  trait written against a single concrete case is a guess about where the
  seams go. Building `ProcessSession` concretely first and extracting the
  trait later (if/when a second backend is actually being added, post-v1) is
  mechanical; a speculative trait now is a guess we'd have to live with.
  `sysinfo`-backed process enumeration ships as a free function
  (`ferrite_core::list_processes`) with no trait involved.
- **`ProcessSession` needed `Sync`, not just `Send`.** This doc's
  concurrency model section only called for `unsafe impl Send` (framed as
  "move the session to the freeze thread"). What M2 actually needed was
  *sharing* one session between the GUI thread and the freeze thread via
  `Arc<ProcessSession>` — and `Arc<T>: Send` requires `T: Send + Sync`, not
  just `Send`. Both impls rest on the same Win32 guarantee (ReadProcessMemory/
  WriteProcessMemory are safe to call concurrently on one handle from any
  thread), so this is the same reasoning, just completed.
- **Process-exit detection uses `GetExitCodeProcess`, not
  `WaitForSingleObject`.** The obvious API for "has this handle's process
  exited" is `WaitForSingleObject` with a 0ms timeout, but it requires the
  handle to have been opened with `SYNCHRONIZE` access — which
  `ProcessSession::attach`'s access mask (see [[v1-scope]]) doesn't request.
  It doesn't error, either — it just always reports "not signaled",
  silently. Caught by the dedicated integration test (killed the victim
  mid-test, `target_exited()` never went true within a 3s timeout) rather
  than by inspection. `GetExitCodeProcess` needs only
  `PROCESS_QUERY_INFORMATION`, already held.

## Concurrency model

This needs to be named once, in `ferrite-core`, or it gets invented three
different ways across M1–M3.

- **`ProcessSession` (built in M0) is not `Send` today** — it wraps a raw
  `windows::Win32::Foundation::HANDLE`, which doesn't implement `Send` on its
  own, so the struct doesn't either yet. This is fine for M0 (single-threaded
  attach/read/write) but the freeze thread in M2 needs the session shared
  across threads. The Win32 handle itself is safe to use concurrently from
  multiple threads (`ReadProcessMemory`/`WriteProcessMemory` support this per
  Win32 docs — see below), so `unsafe impl Send for ProcessSession {}` will
  be sound; add it in the M2 freeze commit, not before, so the unsafe impl
  lands next to the code that actually needs and exercises it.
- **M1's scan (first scan and next scan) runs synchronously on the GUI
  thread, not a worker thread.** A threaded scan would need `ProcessSession:
  Send`, pulled forward from M2 for no M1 requirement — the cost is a
  visibly frozen window during a scan, acceptable for a pre-alpha app. The
  worker-thread version is M2/post-v1 work, once `Send` exists for the
  freeze thread anyway.
- `ferrite-core` owns exactly one active **process session** at a time
  (attach/detach is a session lifecycle, not a per-call handle). The session
  wraps the `HANDLE` and exposes read/write/scan methods.
- **Freeze** is a background thread owned by the session: a list of
  `(address, type, value)` entries it rewrites on a fixed interval. The GUI
  mutates the freeze list through a shared, locked structure (`Mutex` or a
  channel to the freeze thread) — it does not write memory directly for
  frozen entries.
- **Live refresh** (the results table polling current values) reads memory
  directly from the GUI-driven poll loop, independent of the freeze thread.
  Both freeze-writes and refresh-reads hit the same `HANDLE`; `ReadProcessMemory`
  / `WriteProcessMemory` are safe to call concurrently from multiple threads on
  the same handle, so no extra locking is needed around the handle itself —
  only around the freeze *list* (which both the GUI and freeze thread touch).
- **Process exit while frozen**: `WriteProcessMemory` starts failing
  (`ERROR_INVALID_HANDLE` / access errors). The freeze thread must detect this,
  stop itself, and surface a visible "target process exited" state to the GUI
  — not fail silently in a background thread nobody's watching.

## Value-type × next-scan filter matrix

Decided in [[v1-scope]], restated here as the concrete matrix to implement:

| Type | exact | changed/unchanged | inc/dec |
|---|---|---|---|
| i8/i16/i32/i64 | yes | yes | yes |
| f32/f64 | yes (epsilon) | yes (epsilon) | yes |
| byte array (AOB) | yes | yes | no |

Float epsilon policy: open — either a fixed epsilon or CE-style "round to N
decimal places" before compare. Decide during M1 implementation, not before;
it doesn't block starting the scan engine.

## `.CT` schema — verified (2026-08-30), not guessed

The pre-implementation check below was actually done: the user supplied one
real `.CT` file first (turned out to be a single Lua Auto Assembler Script
entry — confirms the outer document shape but nothing about address/value
entries), then two representative real tables were pulled from GitHub
(`GTA5.CT`, `Terraria.CT`), and — for the two things samples alone can't
settle — Cheat Engine's own source was read directly
(`cheat-engine/cheat-engine` on GitHub: `MemoryRecordUnit.pas`,
`CEFuncProc.pas`).

- **Address forms actually seen**: `"module.exe"+HEX` (quoted) and
  `module.exe+HEX` (unquoted) both occur in real tables; bare absolute hex
  addresses occur too, but only ever as `<UserdefinedSymbols>` values
  (session-specific artifacts, e.g. Lua-script-injected addresses) — never
  as portable entry content. Symbol-name and bracket-dereference forms
  (`players`, `[players]`, `[Namespace::Symbol+HEX]`) also occur, referencing
  `<UserdefinedSymbols>` and/or a general recursive expression parser in CE —
  out of scope for v1's importer (real scope creep beyond module-base
  resolution), goes in the unsupported-entries report.
- **`<Offset>` values are hex strings with no `0x` prefix** (confirmed via a
  real `BD0` offset — not valid decimal).
- **Pointer-chain algorithm**, read directly from
  `TMemoryRecord.GetRealAddress`: offsets are walked
  `for i := offsetCount-1 downto 0` — for N offsets, dereference-then-add
  runs N times, from the *last* offset in the list to the *first*; the
  address after the final (`i=0`) iteration is the answer, no trailing
  dereference. N=0: `final = base`, no dereference. **N=1 (v1's
  single-level pointer, now implemented in `ferrite-core::pointer` and
  `table::resolve_address`): `final = *(base) + offset[0]`** — exactly one
  dereference then one add. Extending to N≥2 later (post-v1) is now a known,
  scoped addition, not a fresh unknown, if `.CT` import needs it.
- **`VariableType` authoritative string table** (from
  `VariableTypeToString`/`StringToVariableType` in `CEFuncProc.pas`): `All`,
  `Binary`, `Array of byte`, `Byte`, `2 Bytes`, `4 Bytes`, `8 Bytes`,
  `Float`, `Double`, `String`, `Unicode String`, `Pointer`,
  `Auto Assembler Script`, `Custom`, `Grouped`. Byte-size-named, not
  signed/unsigned-named — sign is a separate `<ShowAsSigned>` flag. CE's own
  `StringToVariableType` silently falls back to `vtByte` for anything
  unrecognized — **the importer will not replicate that**; unrecognized is
  reported, never guessed.
- **`<ShowAsSigned>`, when absent, falls back to a global CE app preference**
  (`formSettings.cbShowAsSigned.checked`), not stored in the file at all —
  genuinely ambiguous by CE's own design. Moot for Ferrite: `ScanValue` has
  no unsigned variants, so import always uses the signed type of matching
  byte width; raw bytes are identical either way, only display of very large
  values could differ.
- **`CheatEntry` nests recursively** (a `<CheatEntries>` child + a
  `GroupHeader` marker = a folder/category). Flatten for v1's importer;
  prepend the group path to the entry's description rather than discarding
  it.

This unblocks the `.CT` importer's design. See [[progress-log]] for what's
actually been built so far (module/pointer resolution, the `CheatEntry`
model, JSON save/load, the saved-list GUI) — the importer itself (the
`quick-xml` parser, group-flattening, the visible unsupported-entries
report) is still not built.

## Testing

- **M0 must produce a small "victim" helper binary** (a separate tiny Rust
  bin with a few known values at known/logged addresses) — this is what
  `ferrite-core`'s scan/read/write tests run against. It's a deliverable of
  M0, not an afterthought during M1.
- Elevation: reading/writing most real processes requires the tool to run
  elevated (or hold `SeDebugPrivilege`). M0 should surface "attach failed —
  try running as administrator" as a real, tested error path, not an
  afterthought discovered during manual testing.

## Milestones (revised)

The original M1/M2 split ("first scan" vs. "next-scan filters") was two
milestones for one engine with different predicates. Revised so each
milestone ends at a demoable slice:

- **M0 — Foundation** ✅ done
  Workspace skeleton (`ferrite-core`, `ferrite-gui`), process enumeration +
  attach/detach with elevation error handling, the victim test binary.
- **M1 — Scan engine** ✅ done
  Exact-value first scan *and* next-scan filters (changed/unchanged/inc/dec)
  are done and verified against a real process (`ferrite-victim`, and by
  hand through the actual running GUI) for i8–i64/f32/f64.

  AOB (byte-array) scanning shipped as its own module (`ferrite-core::aob`),
  not a `ScanValue` variant, per the original plan: `first_scan_aob` /
  `scan_region_aob` / `next_scan_aob` do a substring search over memory with
  no alignment requirement (unlike the numeric path), `AobFilter` is
  Changed/Unchanged only (no inc/dec — meaningless for a byte pattern), and
  results are a separate `AobMatch { address, bytes }` type. GUI results
  became `enum Results { Numeric(Vec<ScanMatch>), Aob(Vec<AobMatch>) }`
  rather than two parallel optional lists, so a scan's results are always
  unambiguously one kind — switching the type dropdown mid-session clears
  stale results rather than letting a numeric filter apply to byte-pattern
  matches.

  **Verification gap:** the AOB engine is unit-tested (hex parsing,
  substring search) and integration-tested against a real separate process
  (full-process scan, Changed/Unchanged tracking a live write, and a
  mutation-tested chunk-overlap check — temporarily zeroed the overlap,
  confirmed the dedicated test caught it, restored the fix). The GUI wiring
  compiles clean and passes clippy but was **not** click-verified live: an
  automated SendInput-based click-through attempt (the same technique that
  verified the numeric scan panel earlier in M1) reached the window and
  updated hover/focus state but never fired the underlying button action —
  confirmed via a temporary debug print in `attach()` that never fired.
  Likely an environment-level input-injection limitation (UIPI or a
  winit/eframe message-loop timing quirk), not a code defect, but it means
  the AOB dropdown/hex-input/results-table path hasn't been eyeballed
  running, unlike every other M0/M1 GUI change. Worth a real by-hand check
  before relying on it, and worth revisiting the automation technique if
  another GUI milestone (M2 — editing) needs the same kind of verification.
- **M2 — Editing** ✅ done
  Live-refreshing results table (re-read displayed rows on a throttled
  timer — `v1-scope.md`'s "Results" section already called for this, but it
  wasn't built in M1 and the M2 description here didn't originally mention
  it either; corrected up front this time instead of at the end, unlike the
  AOB gap in M1). Write a value to selected results (a "Set Value" box
  writing to every checked address). Freeze/unfreeze via a background
  thread per the concurrency model above (`ferrite-core::freeze`,
  `FreezeHandle`), including process-exit detection — see the
  "Implementation deviations" section above for the `Send`+`Sync` and
  `GetExitCodeProcess` corrections that came out of actually building it.

  **Verification:** the freeze engine is integration-tested against a real
  process — a frozen address is rewritten against an external write while
  an unfrozen address is left alone, unfreezing actually stops the
  rewrites, and process-exit detection is both real-process-tested (killed
  the victim mid-test, polled with a timeout) and mutation-tested (forced
  `has_exited()` to always return `false`, confirmed the dedicated test
  caught it). The GUI wiring (selection/frozen checkboxes, Set Value,
  exited-banner) compiles clean and passes clippy but was **not**
  click-verified live — same SendInput/UIPI-style limitation as M1's AOB
  GUI slice (see above). Kept deliberately thin on top of the tested core
  functions for exactly this reason.

  **Fixed post-merge (advisor review):** Set Value on a frozen address
  wrote memory but left the freeze thread's pinned target unchanged — the
  freeze thread silently reverted the write on its next tick (≤50ms
  later), with no error shown. Set Value now also re-freezes at the new
  bytes when the address is currently frozen.

  **Fixed post-merge (scope gap closed):** exit detection originally only
  fired while at least one address was frozen (`target_exited` was set
  only inside the freeze thread's loop, which does nothing with an empty
  freeze list) — an attach with an active scan but nothing frozen, where
  the target then died, went quiet: live-refresh reads started failing,
  rows froze at their last values, no banner. `ProcessSession::has_exited`
  was made `pub` (was `pub(crate)`, freeze-internal) and
  `refresh_live_values` now calls it on its existing 100ms throttle,
  before touching any row — so it fires even with no scan yet, not only
  when a tick's row-reads fail. `check_target_exited` (the freeze-specific
  path) is kept alongside it rather than removed: the freeze thread's own
  detection stops it writing to a dead process immediately, on its own
  tick, rather than waiting up to 100ms for the GUI to notice.
- **M3 — Persistence** ✅ done (2026-08-30)
  Slice 1: module resolution (`ferrite-core::modules`), single-level
  pointer resolution (`ferrite-core::pointer`), the
  `CheatEntry`/`AddressExpr`/`EntryValue` model and JSON save/load
  (`ferrite-core::table`), and the saved-list GUI (promote from a scan
  result, manual add-address form, Frozen checkbox, Save/Load). Slice 2:
  `.CT` import (`ferrite-core::ct_import`, `quick-xml`-based) and its
  visible unsupported-entries report, wired into the same GUI panel. See
  [[progress-log]] for full verification detail on both slices. GUI polish
  pass (the last item in `v1-scope.md`'s M3 description) still pending —
  that's what's left before v1 is feature-complete.
- **M4 (stretch, post-v1)**
  AOB scan as a *search* (not just a compare — scanning for a byte pattern
  across memory), multi-level pointer chains, unknown-initial-value scan
  (needs the snapshot-storage design below), string types, 32-bit target
  support.

## Deferred-but-decided: unknown-initial-value scan

Not building this in v1. Restated because it's the one item that could
invalidate the M1 architecture if reintroduced carelessly later: an
unknown-initial-value scan requires snapshotting every readable byte of the
target's committed memory (potentially GB-scale) so a later "changed/
unchanged" filter has something to diff against. Cheat Engine backs this with
on-disk scan files. When this is picked up post-v1, it needs its own storage
design (on-disk, memory-mapped, or capped in-RAM) — it is not a small addition
to the M1 scan engine, it's a second scan mode with a different data path.

## Decisions log

| Item | Status | Decision |
|---|---|---|
| License | Decided | MIT OR Apache-2.0 dual-license, set at the initial commit (`code/Cargo.toml`'s `workspace.package.license`, `LICENSE-MIT`/`LICENSE-APACHE`) — this entry was stale, the decision was already live in the repo |
| Platform | Decided | Windows-only, 64-bit targets only, for v1 |
| Code repo folder name | Decided | `code/`, sibling to `vault/` under `Ferrite/` |
| Unknown-initial-value scan | Decided | Deferred to post-v1 (v1.1+); needs its own snapshot-storage design |
| String value types | Decided | Deferred to post-v1; not in the v1 filter matrix |
| Float comparison | Open | Epsilon vs. round-to-N-decimals; decide during M1, doesn't block starting it |
| `.CT` schema | Decided | Verified against real files + Cheat Engine's own source (2026-08-30) — see the "`.CT` schema — verified" section above |
| Freeze concurrency model | Decided | Single session owns the handle; freeze list is the only thing needing a lock; see above |
| Victim test binary | Decided | Required deliverable of M0 |
| Elevation handling | Decided | Required, tested error path in M0 |
