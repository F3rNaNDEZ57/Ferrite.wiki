> **Mirrored from the project's planning vault.** (`vault/progress-log.md`) These are working notes kept alongside the code, so they read as notes: they record what was decided and why, including the mistakes. Edits belong in the vault — a change made here is overwritten on the next mirror.

# Ferrite — Progress Log

Single-page status snapshot: what's built, what's verified, what's open,
and how to pick up where this left off. [[v0.1-scope]] is *what* v1 is;
[[v0.1-plan]] is *how/when* and the decisions log; this note is *where things
actually stand right now*.

## Status — 2026-09-04

**Seven releases shipped, all CI-green and click-verified live. The working
tree is clean and nothing is half-finished.**

| Version | What it was |
| --- | --- |
| [`v1.1.2`](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.1.2) | Lua that injects code is no longer offered as runnable |
| [`v1.1.1`](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.1.1) | A table's own auto-run `<LuaScript>` is shown |
| [`v1.1.0`](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.1.0) | Data-only Lua cheat-table scripts run, sandboxed |
| [`v1.0.0`](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.0.0) | The interface rebuilt from a Claude Design specification |
| [`v0.3.0`](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v0.3.0) | `Pointer` and `Array of byte` `.CT` import, `<ShowAsHex>` |
| [`v0.2.0`](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v0.2.0) | Strings, multi-level pointer chains, script-text display |
| [`v0.1.0`](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v0.1.0) | The core loop: attach → scan → filter → edit/freeze → save/load |

Each release has its own section further down this file, in order. Read the
one you need rather than the whole thing.

## Start here — next session

**Nothing is queued, and nothing is half-done.** Pick one of the following.
Each needs a *planning pass first* — this project's workflow is plan →
stress-test → code, and none of these has a plan.

1. **`<UserdefinedSymbols>` support.** *The cheapest real win, and newly
   evidenced.* Testing real Grounded tables (see "v1.1.2" below) found that
   **91 of one table's 94 value entries** are addressed by a user-defined
   symbol like `uworld` rather than by address or `module.exe+offset`. So
   they don't import at all. Reading `<UserdefinedSymbols>` would resolve
   the static cases with none of the injection machinery v2.0 would need.
   Probably does more for everyday use than anything else on this list.
2. **Unknown-initial-value scan.** The biggest *capability* gap versus
   Cheat Engine — everything shipped so far requires already knowing the
   value you are looking for. Needs a genuine storage-architecture decision
   (on-disk / mmap / capped-in-RAM snapshot of potentially GB-scale
   memory), so the plan starts there rather than with code.
3. **32-bit target support.** Wide blast radius across pointer-width
   assumptions in shipped, tested code, for less user-visible gain.
4. **[[v2.0-scope]] — Auto Assembler execution.** Scoped, deliberately not
   planned, and needs a *product* decision before an engineering one: it
   would retire the "never injects or executes code in the target" promise
   every release so far has stated. Now evidenced as what most real tables
   need — see its "How common this shape actually is" section.
5. **Clarify "AOB scan as a search."** Carried since v1's stretch list;
   its intent was never pinned down.

### Two things outstanding, neither blocking

- **v1.1.0's security review was self-conducted.** The advisor tool was
  unavailable on every attempt across the session. The release notes state
  this plainly. If a second reading ever happens, that is the release to
  point it at — the sandbox in `ferrite-core/src/lua.rs` and its
  `REMOVED_GLOBALS` list are the surface to review.
- **The advisor pass never ran on [[v1.1-plan]]** for the same reason. The
  plan says so rather than implying it is pending.

## Repo

`C:\Projects\Ferrite\code` — a Cargo workspace, its own git repo, pushed to
`https://github.com/F3rNaNDEZ57/Ferrite` (`main` branch). CI (GitHub
Actions, `windows-latest`) runs fmt-check, clippy (`-D warnings`), build,
and test on every push, and is green as of the last commit below.

Standing workflow for every commit: `cargo fmt --all` →
`cargo clippy --workspace --all-targets -- -D warnings` →
`cargo build --workspace` → `cargo test --workspace` → push →
`gh run watch <id> --exit-status`. Commits are small and atomic; all
authored solely as `F3rNaNDEZ57`, no Claude/session attribution.

Workspace members:
- `ferrite-core` — GUI-free lib: process attach, memory scanning, freeze,
  module/pointer resolution, cheat-table persistence.
- `ferrite-gui` — `eframe`/`egui` desktop app, consumes `ferrite-core`.
- `ferrite-victim` — test-only helper binary (`publish = false`), fixed
  known values at logged addresses (`HP`, `SCORE`, and — since M3 slice 1 —
  `PTR`, a real in-process pointer to `HP` for the pointer-resolution
  integration test), used by `ferrite-core`'s integration tests. Not shipped.

## M0 — Foundation ✅

- `ferrite-core::process` — `list_processes()` via `sysinfo`.
- `ferrite-core::session` — `ProcessSession`: `attach`/`pid`/`read_bytes`/
  `write_bytes`, RAII `Drop` closes the handle. Access mask:
  `PROCESS_VM_READ | PROCESS_VM_WRITE | PROCESS_VM_OPERATION |
  PROCESS_QUERY_INFORMATION` (the `VM_OPERATION` requirement for
  `WriteProcessMemory` was found during this milestone, not obvious
  up front).
- `ferrite-core::regions` — `writable_regions()` via `VirtualQueryEx`,
  filters `MEM_COMMIT` + writable, masks `PAGE_GUARD`/`PAGE_NOACCESS`.
- `ferrite-gui` — process picker (attach/detach), elevation error surfaced
  as readable text, not a raw OS code.
- `ferrite-victim` — the test helper binary itself.

## M1 — Scan engine ✅

- `ferrite-core::scan_value` — `ScanValue` (i8–i64, f32/f64), `ScanFilter`
  (Changed/Unchanged/Increased/Decreased), `passes_filter` (bitwise, no
  epsilon — a real tiny change must still show as Changed),
  `bytes_match_exact` (floats compared rounded to N decimals; non-finite
  values never pass any filter).
- `ferrite-core::scan` — `first_scan_exact`, `scan_region_exact` (chunked
  with overlap = `value_size - 1` so a value straddling a chunk boundary
  is never missed — mutation-tested), `next_scan` (re-reads each match,
  updates its stored value on every survivor so a second `Changed` scan
  compares against the *new* value, not the stale original — also
  mutation-tested).
- `ferrite-core::aob` — byte-pattern (AOB) scanning as its own code path,
  not a `ScanValue` variant: substring search, no alignment requirement,
  `AobFilter` is Changed/Unchanged only (no inc/dec — meaningless for a
  byte pattern). `parse_hex_pattern`/`format_pattern` for the hex-string
  input. This was flagged mid-milestone as originally missing from the
  first "M1 done" pass, then built out to close the gap — see
  [[v0.1-plan]]'s deviations section.
- `ferrite-gui` — scan panel (type dropdown incl. AOB, value/pattern
  input, First Scan / New Scan), results table, next-scan filter dropdown
  (contents change for AOB vs. numeric results). Results are
  `enum Results { Numeric(Vec<ScanMatch>), Aob(Vec<AobMatch>) }`, never
  two parallel optional lists — switching the type dropdown mid-session
  clears stale results rather than risk a mismatched filter.

## M2 — Editing ✅

- **Live-refresh** (`ferrite-gui`): results table rows re-read from the
  target process on a 100ms throttle. This was in scope since M1 (per
  `v0.1-scope.md`'s "Results" section) but wasn't built until M2 — caught
  and corrected up front this time rather than at the milestone's end.
- **Write**: a "New value" box + "Set Value" button writes to every
  selected (checkbox) row's address.
- **Freeze**: `ferrite-core::freeze` — `FreezeHandle::freeze`/`unfreeze`
  mutate a shared, mutex-guarded address→bytes map; a background thread
  rewrites every entry on a fixed interval (default 50ms), outside the
  lock. Required `ProcessSession: Send + Sync` (the plan originally said
  only `Send` — sharing one session across two threads via
  `Arc<ProcessSession>` needs both; both rest on the same Win32 guarantee
  that `ReadProcessMemory`/`WriteProcessMemory` are safe to call
  concurrently on one handle).
- **Process-exit detection**: `ProcessSession::has_exited` via
  `GetExitCodeProcess`. A first attempt using `WaitForSingleObject`
  silently never fired — this session's handle is opened without
  `SYNCHRONIZE`, which `WaitForSingleObject` needs and fails on without
  an error, just always reporting "not signaled". Caught by the dedicated
  integration test, not by inspection. `GetExitCodeProcess` only needs
  `PROCESS_QUERY_INFORMATION`, already held.
  - Two rounds of fixes after the initial "M2 done" pass, both caught in
    review rather than shipped silently:
    1. **Set Value on a frozen row** wrote memory but left the freeze
       thread's pinned target unchanged, so the freeze thread silently
       reverted the edit within one tick. Fixed: Set Value now re-freezes
       at the new bytes if the address is currently frozen.
    2. **Exit detection scope gap**: it originally only fired via the
       freeze thread, so an attach with nothing frozen (no scan yet, or a
       scan with nothing checked) never noticed the target dying —
       live-refresh just silently stopped updating. Fixed: `has_exited`
       was made `pub` and `refresh_live_values` now checks it on its own
       100ms throttle too, independent of freeze state.
- `ferrite-gui` — selection checkbox + Frozen checkbox per results row,
  "target process exited" banner that survives the resulting auto-detach.

## M3 slice 1 — Our own JSON persistence ✅

Schema-independent groundwork plus the JSON half of persistence; `.CT`
import is a separate, not-yet-started slice (see below). Full design
rationale and the `.CT`-schema research that unblocked this is in
[[v0.1-plan]].

- `ferrite-core::modules` — `list_modules`/`module_base` via
  `EnumProcessModulesEx` + `GetModuleFileNameExW` (`Win32_System_ProcessStatus`,
  new `windows` feature). No access-mask change needed — the existing
  `PROCESS_QUERY_INFORMATION | PROCESS_VM_READ` already covers it.
- `ferrite-core::pointer` — `resolve_pointer`: single dereference-then-add,
  matching the verified single-hop case of Cheat Engine's own multi-level
  algorithm (see [[v0.1-plan]]).
- `ferrite-core::table` — `AddressExpr` (`Absolute` | `ModuleRelative`),
  `EntryValue` (`Scalar(ScanValue)` | `Bytes`), `CheatEntry`,
  `resolve_address`, `parse_address_expr` (shared with the future `.CT`
  importer), `save_table`/`load_table` (pretty JSON via new `serde`/
  `serde_json` dependencies on `ferrite-core`).
- `ferrite-gui` — saved-list panel (description editable inline, live
  address/value, Frozen checkbox reusing `FreezeHandle` and syncing
  `CheatEntry::frozen` so it round-trips through save/load), "Add to saved
  list" per results-table row, manual add-address form (module-relative or
  absolute, optional single-level pointer offset), Save/Load via a plain
  path text field (no native file dialog for v1 — decided, see [[v0.1-plan]]).
- **Decisions made explicit, not silently assumed** (see [[v0.1-plan]] for
  the reasoning): frozen entries pin to the *saved* value on load, not
  whatever's currently in memory; loading while detached or attached to the
  wrong process never drops entries — each shows its own status
  (`NotAttached`/`ModuleNotFound`/`Unreadable`/resolved); promoting a scan
  result always saves `Absolute` (matches Cheat Engine's own behavior, not
  auto-converted to module-relative).
- A real bug caught by its own unit test before it shipped:
  `parse_address_expr("+1000")` was silently accepted as absolute hex
  `0x1000` (Rust's `from_str_radix` tolerates a leading `+`) instead of
  being rejected as "missing a module name before '+'" — fixed before this
  ever reached the GUI.

**Verification**: integration-tested against a real, separate process
(`ferrite-victim`, extended with a real `PTR` static) — module resolution,
pointer resolution, and `CheatEntry` address resolution (including a
`ModuleNotFound` case) all pass against a live process, not just unit
tests. Then click-verified live end-to-end via the UIA recipe below: attach
→ scan for `100` → promote the match to the saved list → check its Frozen
box (verified via an independent `ReadProcessMemory`/`WriteProcessMemory`
round-trip outside Ferrite entirely: wrote `5` directly to the address,
confirmed it stayed `100`) → save to a JSON file (inspected — clean,
human-readable, matches the designed schema) → Detach (confirmed the freeze
thread actually stopped: wrote `42` directly, it stuck) → Load the file
while detached (replaces the in-memory saved list, each entry starts
`NotAttached`) → re-attach → **the loaded entry auto-resolved and
auto-re-froze to its saved value (`100`) with no manual checkbox
interaction**, overriding the `42` that was sitting there — confirmed
again via an independent memory read. This is the first slice of GUI work
that was actually click-verified in the same session it was built, using
the `accesskit`/UIA path below rather than shipped un-clicked.

One real UI bug this verification caught: two different `egui::ScrollArea`s
(results table, saved list) both used a default (unnamed) ID, which only
collides when both are visible on screen at once — egui surfaced this as a
visible red "ID clash" overlay, not a crash. Fixed with explicit
`.id_salt(...)` on each.

## Testing posture

`ferrite-core` has real coverage: unit tests for pure functions
(`scan_value`, `aob`'s hex parsing/substring search), and integration
tests against a real separate process (`ferrite-victim`) for scanning,
freezing, and exit detection. Three separate pieces of logic were
**mutation-tested** — the fix was temporarily broken, the dedicated test
was confirmed to catch it, then the fix was restored:
1. Chunk-boundary overlap in the numeric scanner.
2. `next_scan` value-staleness (a second `Changed` scan must compare
   against the updated value).
3. AOB's chunk-boundary overlap (same idea as #1, different code path).
4. `has_exited`'s `GetExitCodeProcess` logic.

## Known open item: GUI click-through can't be automated here

Every GUI-visible change in M1/M2 (AOB dropdown, hex input, selection/
frozen checkboxes, Set Value, exited banner) compiles clean and passes
clippy but was **not** verified by actually clicking it. Attempted twice
(M1's AOB slice, M2's editing slice) via `SendInput`-based automation
(the technique that *did* work for M0's process picker and M1's numeric
scan panel, verified with screenshots via `PrintWindow`). Diagnosis:
synthetic clicks reach the window and update hover/focus state, but never
fire the underlying button action — confirmed with a temporary debug
`eprintln!` in `attach()` that never printed, even for a definitely-normal
unprotected target process. Likely UIPI or a winit/eframe message-loop
timing quirk, not a code defect.

The user explicitly chose to skip re-chasing this and commit anyway (twice
now), given the underlying logic is independently tested at the
`ferrite-core` level and the GUI wiring is kept deliberately thin on top
of it. Automation scripts from the failed attempts live in the session
scratchpad, not the repo — nothing to clean up there, they're throwaway.

**`PostMessage`/`SendMessage` also tried and also ruled out (2026-08-30).**
egui/eframe on Windows has no per-widget child HWNDs — winit owns exactly
one top-level HWND for the whole window, so there's no separate "widget
HWND" to target; every message goes to that one window. Tested against a
real running build (debug eprintln temporarily restored in `attach()` as
the fire/no-fire signal, same as the original SendInput attempt):
- `PostMessageW(WM_MOUSEMOVE)` → `PostMessageW(WM_LBUTTONDOWN)` →
  `PostMessageW(WM_LBUTTONUP)` at a clearly-targeted, currently-visible
  "Attach" button (confirmed via `PrintWindow` screenshot immediately
  before) → no debug line, no UI change.
- Same sequence via synchronous `SendMessageW` instead of `PostMessageW` →
  same null result.
- Same sequence with `SetForegroundWindow` called first (ruling out
  unfocused-window rejection) → same null result.
- One earlier click attempt (before the target coordinates were confirmed
  against a fresh screenshot) caused the process-list `ScrollArea` to jump
  to its bottom — so *some* pointer input does reach and affect egui
  (hover/scroll-adjacent state), it's specifically the button-click
  commit that never registers, matching the original SendInput finding's
  shape exactly.
- `PrintWindow`-based screenshotting itself works fine and was used
  throughout to confirm click targets and before/after state — the gap is
  entirely in click delivery, not rendering capture.

Conclusion: this isn't a `SendInput`/UIPI-specific limitation as originally
guessed — it reproduces via direct window-message injection too.

**Solved (2026-08-30): `accesskit` + Windows UI Automation.** Enabled
`eframe`'s `accesskit` feature (`ferrite-gui/Cargo.toml` — was
`["glow", "default_fonts"]`, now adds `"accesskit"`; pulls in
`accesskit`/`accesskit_windows`/`accesskit_winit` via `egui-winit`).
`cargo fmt --check`, `clippy -D warnings`, `build`, and `test` all stay
clean with it on. This gives egui a real accessibility tree, drivable via
.NET's `UIAutomationClient`/`UIAutomationTypes` from PowerShell
(`AutomationElement.FindFirst`/`FindAll`, `InvokePattern`, `TogglePattern`,
`ValuePattern`) — no source instrumentation needed beyond the feature flag
itself (the debug `eprintln!` used to confirm this was temporary, restored
then reverted, not kept).

Verified end-to-end against a real build, real `ferrite-victim`, real
`ferrite-gui`, in that order:
1. **Buttons fire correctly via UIA's `InvokePattern`** — targeting a
   specific row's "Attach" button (matched by walking accesskit's flat
   child list: PID text → name text → Attach button per row, since button
   `Name` alone is "Attach" for every row) produced a real attach:
   "attached to ferrite-victim.exe (pid N)" banner, scan panel appeared.
2. **`ValuePattern.SetValue` on egui's `TextEdit` does *not* work** —
   invoking it returns success but the widget's text never actually
   changes (confirmed: "First Scan" with an unset field errored `'' isn't
   a valid i32`, meaning egui's `input_text` stayed empty). egui/egui-winit's
   accesskit integration exposes `Value` for reading but doesn't wire up
   the corresponding set-text action.
3. **Workaround that *does* work for text entry**: `AutomationElement.SetFocus()`
   (UIA) to focus the field, then real keystrokes via
   `System.Windows.Forms.SendKeys` — text lands correctly. So the earlier
   "clicks don't fire" finding is specifically about **mouse-button
   delivery**, not input injection in general; synthetic keyboard input
   was never actually tried before and works fine once the target field
   has focus.
4. **Checkboxes work via `TogglePattern`** — selected the result row's
   selection checkbox, this registered (`ui.checkbox(...).changed()`
   fired).
5. **Full M1+M2 loop verified live**: attach → type "100" (focus+SendKeys)
   → invoke "First Scan" → 2 real results incl. HP's known address
   `0x7ff6a8ea7000` → toggle its selection checkbox → type "999" into
   "New value" (focus+SendKeys) → invoke "Set Value" → GUI's own
   live-refreshed row updated to 999 **and**, independently, a standalone
   `ReadProcessMemory` call against the live victim process (no
   `ferrite-core` or GUI code involved) read the same address and got
   `999`, confirmed against a `100` baseline read before the click. This
   is the first real click-through verification any M1/M2 GUI change has
   had — previously only unit/integration tests at the `ferrite-core`
   level covered this.

Recipe for future GUI verification, once `accesskit` is enabled: enumerate
via `AutomationElement.RootElement.FindFirst(Children, ProcessIdProperty
== target pid)`, then `FindAll(Descendants, ...)` filtered by
`ControlTypeProperty` (`Button`, `Edit`, `CheckBox`, `ComboBox`, ...) or
`NameProperty`. Buttons/checkboxes: `InvokePattern`/`TogglePattern`
directly. Text fields: `SetFocus()` then `SendKeys`, not `ValuePattern`.
No pixel coordinates, no screen-space math, no DPI concerns — this is
strictly better than the `PostMessage`/coordinate-based approach for
anything with an accesskit node.

Whether to keep `accesskit` enabled permanently (small dependency/binary
size cost, but real accessibility support as a side benefit, not just a
test hook) is an open call — flagged for the user, not decided
unilaterally here.

## M3 slice 2 — `.CT` import ✅

- `ferrite-core::ct_import` — `import_ct_file`/`import_ct_xml` via
  `quick-xml`'s serde support, deserializing `<CheatTable>` →
  `<CheatEntries>` → `<CheatEntry>` (recursive — a group entry has its own
  nested `<CheatEntries>`; flattened for v1, with the group path prepended
  to each descendant's description, e.g. `"Addresses / xspeed pointer 1"`).
- Address parsing reuses `table::parse_address_expr` for the
  `"module.exe"+HEX` / `module.exe+HEX` / bare-hex forms. Addresses
  containing `[`/`]` (symbol or pointer-expression forms like `[players]`,
  `[Ns::Sym+HEX]`) are explicitly rejected *before* reaching
  `parse_address_expr` — otherwise a form like `[GTA5.exe+18]` would slip
  through as a mangled-but-technically-parseable module name (`"[GTA5.exe"`)
  that could never resolve, surfacing as a cryptic perpetual "module not
  found" instead of an honest report line. Caught during design, not left
  as a latent bug.
- `<Offsets>` with exactly one `<Offset>` maps to `pointer_offset`; zero
  maps to `None`; two or more is reported as an unsupported multi-level
  chain (the resolution algorithm for N≥2 is understood — see below — so
  this is a known future extension, not a research gap).
- `<VariableType>` mapped via the verified string table (see below):
  `Byte`/`2 Bytes`/`4 Bytes`/`8 Bytes`/`Float`/`Double` import as the
  matching `ScanValue`; `String`/`Unicode String` are deferred (v1.1);
  `Array of byte` and `Pointer` are **also held back even though their
  strings are confirmed** — their exact on-disk structure (does "Array of
  byte" carry a length field? what else might "Pointer" need?) was never
  seen in a real table, only named in Cheat Engine's source, so they're
  reported rather than guessed at. `Auto Assembler Script`/`Custom`/`Binary`
  are out of scope; anything unrecognized is reported with the literal
  string — never silently defaulted to `Byte` the way Cheat Engine's own
  parser does.
- **`<LastState Activated="1"/>` entries import with `frozen: false`
  regardless.** Both real sample tables checked always paired `Activated`
  with an empty `Value=""` — there's no real captured value to restore, so
  honoring `Activated` literally would freeze live game memory to a
  placeholder zero the instant the table resolves against an attached
  process. `ImportReport::was_active_in_source` surfaces this as an
  informational note instead ("N entries were active in the source table;
  freeze is off after import").
- Visible `ImportReport` (per `v0.1-scope.md`'s explicit requirement):
  imported entries, `skipped: Vec<SkippedEntry>` (description + reason),
  and the was-active note. `ferrite-gui` renders this below an "Import .CT"
  button next to Save/Load (same path field, reused).

**Fixtures are synthetic**, hand-written to the schema verified this
session — not copies of the real downloaded tables (`GTA5.CT`,
`Terraria.CT`) used for that research, which are third-party files of
unclear license and don't belong in a repo whose whole premise is avoiding
exactly that ambiguity (see `v0.1-scope.md`'s "Why this exists"). Two
fixtures in `ferrite-core/tests/fixtures/`: `lua_only.CT` (0 imported, 1
skipped) and `basic_table.CT` (exercises grouping, quoted/unquoted
module+offset, absolute address, single- and multi-level offsets, an
`Activated="1"` entry, a `String` type, a bracket address, and an
unrecognized type — 5 imported, 4 skipped, asserted exactly, not just
"it parsed").

**Verification**: unit-tested against both fixtures with exact-count and
exact-reason assertions (catches, e.g., a 3-offset chain silently
under-parsing to 1 — quick-xml's `Vec<String>` for repeated `<Offset>`
siblings was verified to capture all of them, not just the first). Then
click-verified live via the same UIA recipe as M3 slice 1: typed the
fixture path, clicked "Import .CT", and the real GUI's report matched the
unit test's counts and reasons exactly ("Imported 5 entries (4 skipped)",
each skip reason shown, the was-active note, all 5 entries appearing in the
saved list at `NotAttached`/value `0` since nothing was attached).

This closes out M3 per `v0.1-scope.md`.

## GUI polish pass ✅

The last item in `v0.1-scope.md`'s M3 line. New `ferrite-gui::theme`: a
single dark palette (graphite background, one accent blue, a softer red
for errors) forced on regardless of system theme preference (egui 0.36
supports per-theme styles; `ctx.set_theme(ThemePreference::Dark)` +
`ctx.set_style_of(Theme::Dark, ...)`, not the older single `set_style`).
Each top-level section is wrapped in a bordered card frame instead of a
bare separator line; the rarely-used manual add-address form moved into a
collapsed-by-default `CollapsingHeader`. Window now opens at 900×700 (was
unset, relying on eframe's own default). No logic changes — purely the
visual wrapper and a `Color32::RED` → theme error-color swap — verified by
the full test suite staying green and a live click-through (attach → scan
→ promote → freeze, checked against an independent memory read) working
identically to before under the new theme.

One real thing this pass caught: `GitNexus`'s `impact` analysis flagged
`FerriteApp::new` as CRITICAL risk with a long list of unrelated callers
(`first_scan_exact`, `import_leaf_entry`, etc.) — verified false: reading
the symbol's actual source confirmed it calls none of them. This is a
generic-method-name collision (`new` fuzzy-matching at 0.5 confidence
against unrelated call sites), not a real signal — worth knowing about
before trusting a CRITICAL label on a commonly-named symbol in this repo.
A specifically-named symbol (`show_results_table`) gave a clean, accurate
LOW-risk result in the same session.

v1 is feature-complete as of this pass.

## Post-v1 polish: process icons + native file dialogs ✅

Requested after v1 was declared complete; small enough to land straight to
`main`.

- `ferrite-core::icon` — `extract_icon_rgba(path)`: `SHGetFileInfoW` →
  `GetIconInfo` → `GetObjectW` (real width/height - icons aren't always
  16×16) → `GetDIBits` (32bpp, negative height for top-down rows) → BGRA→RGBA
  swap. Every GDI/icon handle explicitly freed (`DeleteObject` ×2,
  `DestroyIcon`, `ReleaseDC`) - this runs once per unique exe path, but
  handle leaks compound across a session. Pure Win32, no GUI dependency;
  `ferrite-gui` turns the raw RGBA into an `egui::TextureHandle`. Verified
  against a real binary (`notepad.exe`, always present on Windows), not
  just compiled.
- `ferrite_core::ProcessInfo` gained `exe: Option<PathBuf>` (`sysinfo`'s
  `Process::exe()` — was already available, just unused before).
- `ferrite-gui`: process-list rows show the real exe icon, lazily extracted
  and cached by path (`icon_cache: HashMap<PathBuf, Option<TextureHandle>>`)
  so repeat refreshes stay cheap and many processes sharing one exe (e.g.
  several `svchost.exe`) only pay the extraction cost once. No threading -
  a few hundred *unique* paths on first load is an acceptable one-time
  hitch for v1, not worth the complexity.
- Save/Load/Import `.CT` now open native file dialogs (`rfd`) instead of
  typing a path into a text field — each button picks its file and
  performs the action in one step. This was explicitly flagged as
  "one-line swap later if wanted" back in M3 slice 1; this was that later.

**Live-verified**: real, correctly-identified icons rendered for Chrome,
VS Code, NVIDIA Overlay, etc. in the actual running app (not a mockup) -
SYSTEM-owned/pseudo-processes (`[System Process]`, `Registry`, protected
`svchost.exe` instances) correctly show no icon rather than a broken
image, matching the designed fallback. Also produced a useful side
finding: `WM_MOUSEWHEEL` via `PostMessage` scrolls an egui `ScrollArea`
reliably, unlike `WM_LBUTTONDOWN`/`UP` for buttons (still doesn't fire) -
useful for future automation that needs to reach off-screen rows without
attaching UIA to a running session.

**CI caught a real local/CI toolchain drift**: `cargo clippy` passed
locally (rustc 1.96) but failed in CI (`rustup update stable` → 1.98,
which added `clippy::chunks_exact_to_as_chunks`). Fixed
(`chunks_exact_mut(4)` → `as_chunks_mut::<4>().0`) and updated the local
toolchain to match. Worth remembering: passing clippy locally doesn't
guarantee CI passes if the local toolchain has drifted behind CI's
always-latest-stable — re-run `rustup update stable` periodically, not
just when something breaks.

## App icon ✅

User supplied an F/crosshair mark generated by an image model, already
matching the GUI's own accent blue almost exactly - approved with "process
it however you like, you take the final decision." Processing (a
throwaway Rust tool in the session scratchpad, using the `image` crate -
not committed, not needed again): keyed the white canvas to transparency
with a smoothstep band (preserves the existing anti-aliased edge rather
than a jagged hard cutoff), cropped to content and padded to a square with
~6% margin (standard app-icon breathing room), generated the full size set
(16 through 512) plus a proper multi-res `.ico` (16/32/48/256).

**Judgment call made and disclosed, not silently shipped**: the source
art's crosshair has a thin ring and small tick marks that muddy into an
indistinct blob at 16-24px even after a mild unsharpen pass - confirmed by
rendering a nearest-neighbor-zoomed debug view of the actual 16px pixel
grid before deciding, not by assumption. The letter "F" itself stays
legible at every size. Decision: ship as-is - 32px and up (what Windows
11's taskbar/Alt-Tab/Explorer actually render most of the time) look
clean, and 16px is a legacy rendering mode. Noted here in case it's worth
a simplified small-size-specific variant later.

- `ferrite-gui/build.rs` (new) embeds `assets/ferrite.ico` into the
  compiled exe via `winresource`, so Explorer/taskbar/Alt-Tab show
  Ferrite's own icon independent of whether the app is running.
- `main.rs` sets the *running* window's icon via `egui::IconData`, loaded
  from `assets/icon_64.rgba` (pre-decoded raw RGBA, no header) via
  `include_bytes!` - avoids pulling the `image` crate into `ferrite-gui`
  as a runtime dependency just to decode a PNG at startup.
- `assets/ferrite_512.png` kept as a smaller reference/regeneration
  source (the original 1745px transparent master was ~3MB, unnecessary to
  commit).

## v0.1.0 released ✅

First tagged GitHub release
([`v0.1.0`](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v0.1.0)).
Two things caught before tagging, not after:
- **`README.md` was badly stale** — still said "Pre-alpha. Not yet
  functional... no scanning, attach, or GUI logic exists yet," unchanged
  since the very first commit, despite M0–M3 and the polish/icon passes
  all being done. Rewritten to match reality; would have actively
  misled anyone visiting the repo around a release.
- **The vault's own "License: Open" entries in `v0.1-plan.md`/`v0.1-scope.md`
  were also stale** — the license was actually decided at the initial
  commit (`MIT OR Apache-2.0`, `code/Cargo.toml` + both `LICENSE-*`
  files), just never reflected back into the planning docs. Fixed.

Release binary: `cargo build --release -p ferrite-gui`, smoke-tested
(launched, screenshotted, confirmed the embedded icon and a clean render)
before packaging — not just "it compiled." Zipped with the exe, README,
and both license files; no installer, nothing written outside the
extracted folder. Tagged `v0.1.0` on the commit CI had already gone green
on, not an arbitrary later state.

**Verified two independent ways**, not just "it compiled": extracted the
compiled exe's own embedded icon via `System.Drawing.Icon.ExtractAssociatedIcon`
and confirmed it's really Ferrite's mark (not a generic placeholder), and
screenshotted the running app's title bar showing the same icon in place
of egui's default.

## v0.2.0 ✅

### Victim extension ✅ (`e7173e6`)

`ferrite-victim` gained both fixtures the release needs, in one commit,
since neither scope item can be integration-tested without them:

- `PTR2` holds `PTR`'s own address → a genuine `PTR2 → PTR → HP` two-hop
  chain. Asserted as a real two-level chain by walking it one hop at a
  time with the existing single-level resolver, so the fixture is proven
  before `resolve_pointer_chain` is written against it.
- `STR_ASCII`/`STR_UNICODE`: the same ASCII-only text (`"FerriteVictim"`)
  encoded Latin-1 and UTF-16LE, NUL-padded to a fixed 32-byte buffer.
  Neither encoding is a substring of the other, so a scan for one never
  matches the other — confirmed live later.

**The non-obvious part**: both string buffers are arrays of `AtomicU8`
written at runtime, not immutable `static`s. `writable_regions` (what
every scan walks) only yields `PAGE_READWRITE`-family regions, so a
read-only static could sit somewhere a scan would never look — while
still reading back perfectly via `ReadProcessMemory`. A read-back test
would therefore have passed on a buffer no scan could ever find, so
there's a test asserting the containing region is writable instead.

### Scope item 1 — string value types ✅ (`b68c0b3`, `f2711ce`, `b23d807`, `ad141bb`)

- `ferrite-core::text` — `TextEncoding` (`Latin1`/`Utf16Le`),
  `encode_text`, `decode_text`. Latin-1 is a byte-value↔code-point
  mapping (not `from_utf8_lossy`, which would break the round trip at
  0xE9), and UTF-16 NUL truncation is unit-aligned (`"AB"` is
  `41 00 42 00`; a byte-wise search would truncate it to `"A"`). Both are
  unit-tested as the specific traps they are.
- `EntryValue::Text { bytes, encoding, zero_terminated }` — distinct from
  `Bytes` because a text row must display as decoded text and so has to
  carry its own encoding. `bytes.len()` *is* the fixed buffer width, which
  makes the existing refresh path (read `to_le_bytes().len()` bytes,
  reinterpret) re-read exactly the declared width with no change to it.
- `.CT` import — `String`/`Unicode String` entries now import instead of
  being skip-reported. Every default came from CE's own source; see
  [[v0.2-plan]]'s "Settled during implementation" subsection, in
  particular that `<Length>` counts *characters* and that an absent
  `<ZeroTerminate>` means **true**. `<CodePage>1</CodePage>`, a missing or
  zero `<Length>`, and an over-cap `<Length>` are skip-reported.
- `basic_table.CT` grew the three attribute combinations it was missing,
  in a **separate commit that still asserted them as skips** — proving the
  XML shape parses before the behavior change landed, and keeping the
  count diff readable.
- `ferrite-gui` — `String`/`Unicode String` scan types routed through the
  existing AOB engine (a string scan *is* a byte-pattern search). The
  `== Aob` comparisons the scan panel, results table, Set Value and
  manual-add form were all branching on became five small methods on
  `ValueTypeChoice`, so each surface asks the type what it is.

**Live click-verified** via the UIA recipe below, against a real
`ferrite-victim`: `String` scan → found `STR_ASCII` (exactly 1 result),
displayed as `"FerriteVictim"` under a `Text` column header → promoted to
the saved list, where it live-refreshes and decodes correctly (the
fixed-length re-read working end to end) → `Unicode String` scan → found
`STR_UNICODE`, exactly 1 result, and did *not* cross-match the Latin-1
buffer.

**Four additions to the UIA recipe**, all found the hard way this session:

- A `selectable_value` inside an egui `ComboBox` popup exposes
  **`TogglePattern`** — not `InvokePattern`, not `SelectionItemPattern`.
  Try all three rather than assuming every clickable node is invokable.
- The popup's item nodes can **linger in the tree after a selection**, so
  invoking the ComboBox again *closes* it rather than opening it. Look for
  the item first; only open the ComboBox if it isn't already reachable.
- A saved-list row's description is a `text_edit_singleline`, so its text
  is in **`ValuePattern`, not the node's `Name`** — a name-only search
  silently misses it. (Reading `Value` works even though *setting* it
  doesn't; that asymmetry is the same one noted above.)
- The native file dialog (`Import .CT…`) is a separate `#32770` top-level
  window in the same process. Its "File name:" edit is a real Win32 one,
  so **`ValuePattern.SetValue` does work there** (unlike on egui's), and
  the Open control is a *SplitButton* — confirm with `{ENTER}` on the
  focused filename field rather than hunting for a plain Button.

**And one scripting trap**: piping one of these driver scripts through
`Select-Object -First N` terminates the pipeline early, so the script's
own cleanup never runs and an orphaned `ferrite-gui.exe` keeps the release
binary locked (`cargo build` then fails with "Access is denied"). Use
`-Last`, or filter with `Where-Object`.

### Scope item 2 — multi-level pointer chains ✅ (`94202ee`)

`CheatEntry.pointer_offset: Option<usize>` → `pointer_offsets: Vec<usize>`.
Breaking and deliberately unmigrated (pre-1.0, no external users of the
JSON format).

**Two details decide whether a chain lands on the right address at all**,
and both were read out of `MemoryRecordUnit.pas` rather than assumed,
because getting either backwards resolves *without error* to a wrong
address — the same silent-failure class as `<Length>`:

- Offsets are stored in **document order**. CE's XML reader fills
  `fpointeroffsets[j]` walking `<Offset>` elements front to back, and its
  writer emits them back in that same index order. Neither end reverses,
  so the importer doesn't either — reversing on read as well would cancel
  out the walk direction.
- The walk runs **last to first** (`for i := offsetCount-1 downto 0`),
  dereferencing the running address and adding `offsets[i]` each time. The
  address after the index-0 iteration is the answer: exactly N
  dereferences for N offsets, no trailing one.

**The empty-offsets case is the hinge of the schema change**: `[]` must
mean "return base, read nothing", not one dereference of offset zero.
Every direct address in the saved list and every `.CT` entry without
`<Offsets>` flows through it. Asserted at both levels — against an
unreadable base in the unit test, and against the victim's `HP` (whose own
address holds `100`, so a stray dereference would land on `100` rather
than failing visibly).

`resolve_pointer` stays as a thin wrapper over `resolve_pointer_chain`, so
M3's single-hop integration test keeps working as the chain function's
base-case proof. The depth cap (16) is enforced where chains are
*accepted* — `.CT` import and the manual-add form — leaving resolution a
pure walk of whatever it's handed. `parse_pointer_offsets` lives in
`ferrite-core::table` next to `parse_address_expr`/`parse_hex_usize`
rather than in the GUI, so it's unit-tested in the same pattern as its
siblings.

**Live click-verified**: manual-add form with address `PTR2` and offsets
`0 0` → saved row resolved to `HP`'s address (not `PTR`'s, one hop short)
with a live value of `100` read through both hops.

### Scope item 3 — script text for skipped Lua/AA entries ✅ (`bd16a6c`)

`SkippedEntry` gained `script_text: Option<String>`, populated from
`<AssemblerScript>` for `Auto Assembler Script` entries only — the type
whose whole content *is* the script, so it's the one where showing the
text explains the skip rather than adding noise. The import report gives
those rows a collapsed "Show script" section with its own reminder that
Ferrite never runs them.

Display only, and deliberately so: the value is that a downloaded table's
script can be *read* before it's trusted, which is the decision an
embedded script actually asks a user to make.

**Live click-verified**: imported `lua_only.CT` through the real file
dialog → report listed the entry, offered "Show script" collapsed,
stayed collapsed by default, and expanded to the full raw script.

### Freeze on a string entry ✅ (`cb71aa5`)

The one `Text` behavior nothing else touched: the GUI click-through
covered display and live refresh, the unit tests covered encode/decode,
but neither exercised the freeze thread pinning a string. It matters
because a `Text` entry freezes on its *full declared buffer*, so an
external write of shorter text has to be undone across the whole width —
restoring only the written prefix would leave the tail of the old string
behind and still look like it worked. Covered now by writing `"Zap "`
over the victim's 32-byte buffer and asserting all 32 bytes come back.

That test is also the first time the **import-shaped** display path runs
against real memory (a declared-width, NUL-padded buffer decoded with
`zero_terminated` set). The live GUI verification only covered
scan-promoted strings, whose buffer is exactly the match length; the
`.CT` fixture's addresses are module-relative and unresolvable, so no
import test can reach live memory on its own.

### Released ✅ (`a2eecec`, tagged `v0.2.0`)

Same sequence `v0.1.0` went through, with the same pre-tag staleness
check: `README.md` still described the *previous* release — it called the
manual-add field "an optional single-level pointer offset", listed
multi-level chains and string types as unsupported/roadmap, and didn't
mention string scanning at all. Rewritten before tagging, and the roadmap
trimmed to what genuinely remains (keeping "AOB scan as a search"
described as unclear in intent rather than promoted to a promise it never
was, and stating Lua/AA execution as explicitly not planned).

Workspace version bumped to `0.2.0` (`Cargo.toml` + the three
`ferrite-*` entries in the tracked `Cargo.lock`). Tagged `a2eecec` — the
bump commit, *after* CI went green on it — not the last feature commit.

**Verified four independent ways before publishing**, not just "it
compiled":
1. The exe's own file metadata reports `0.2.0`, and its embedded icon
   extracts as a real 32×32 image (361 distinct colours, so not a generic
   placeholder).
2. The **shipped binary** was driven through UIA and confirmed to carry
   *this release's* features — the type dropdown really offers `String`
   and `Unicode String`, the manual-add field really reads "Pointer
   offsets (optional):". A render screenshot alone wouldn't prove that.
3. A clean screenshot of it attached to a real `ferrite-victim`, running
   a live `String` scan that found `STR_ASCII` and displayed
   `"FerriteVictim"` under a `Text` column.
4. The **published zip was extracted and the extracted copy launched** —
   not the build output — confirming it runs and writes nothing outside
   its own folder.

**The breaking change was checked empirically before being written into
the release notes**, rather than asserted from how serde ought to behave:
a v0.1.0-shaped table fails with `missing field `pointer_offsets``, i.e.
loudly, with a message naming the field. The notes lead with that and
give the two-line hand migration.

Zip layout matches v0.1.0's exactly (a top-level
`ferrite-v0.2.0-windows-x64/` folder holding the exe, both licenses, and
the README) — confirmed by downloading and listing the v0.1.0 asset
rather than assuming.
## v0.3.0 ✅ — `.CT` importer slice

Released 2026-09-04. A contained follow-on taken without a planning pass,
because its stated blocker had already been cleared: `Array of byte` and
`Pointer` had been skipped since v0.1.0 with reasons saying their structure
wasn't verified against a real table, and verifying v0.2.0's string details
meant reading the very parts of Cheat Engine's source that settle both.
Also added `<ShowAsHex>` and case-insensitive `<VariableType>` matching.

**Full record: [[v0.3-notes]].**

## v1.0.0 ✅ — the interface, rebuilt

Released 2026-09-04. Three docked regions replacing five stacked cards, a
virtualised results table, fixed-width aligned hex, reserved message slots,
a new palette and type scale, and the `.CT` import report as a split view
for reading a downloaded table's script before trusting it. Built from a
specification produced in Claude Design, itself commissioned with a brief
generated from the then-current UI.

**Full record: [[v1.0-notes]]** — including the egui 0.36 API findings and
the three changes the new UI forced on the accessibility-tree verification
recipe.

## v1.1.0 ✅ — data-only Lua scripts

Released 2026-09-04. The first release to reverse a standing exclusion:
four releases had said Ferrite never executes scripts. That still holds
for **Auto Assembler** scripts; the blanket wording was hiding a real
distinction. See [[v1.1-scope]] for the distinction and [[v1.1-plan]] for
the build, including the Cheat Engine details each step needed.

Built in the plan's four steps, each committed and CI-green on its own:
the classifier (`37d31c7`), the sandbox (`f2326ed`), the API surface
(`5cee0c4`), the GUI (`c5aac55`), plus hardening (`6df8d2d`) and the
release commits.

### The distinction that makes it defensible

A `{$LUA}` script runs **in Ferrite's own process** and acts on the target
through ordinary reads and writes — which is Ferrite's entire job. An Auto
Assembler script allocates memory **inside the target**, writes machine
code into it, and patches the target's execution. So the promise that
matters survived and only needed narrowing, from "never executes code" to
"never injects or executes code **in the target**". That narrowing was
applied to the README, the roadmap and the app's own rail footer, all of
which had said the looser thing.

**Stated up front in the release notes, not discovered later: most
god-mode cheats in downloaded tables are the Auto Assembler kind**, which
this release still cannot run.

### Findings, in the order they cost time

Six things were found by tests, probes or running the app — and none by
re-reading the code. Worth remembering as a ratio:

1. **`if syntaxcheck then return end` opens nearly every real CE script.**
   Treating any `return` as generative would have refused almost all of
   them. Distinguishing a *bare* return from a valued one is what makes a
   conservative source scan usable rather than useless — and it was not in
   the plan.
2. **Stripping string literals to whitespace made `return 'mov eax,1'`
   read as a bare return**, sorting a code generator as data-only. The
   exact misclassification the classifier exists to prevent, inside the
   classifier. Caught by a test.
3. **`dofile` and `loadfile` are *not* absent by construction.** They ship
   in Lua's base library, which `mlua` always loads, and `dofile` reads and
   executes a file from disk — a filesystem escape inside a sandbox
   advertised as data-only. The plan had claimed all the dangerous globals
   were simply never loaded. Four of them have to be *removed*.
4. **`print` formatted with Rust's `{:?}`**, so a script printing `3`
   showed `Integer(3)`.
5. **The instruction budget cannot see an allocation.**
   `string.rep('x', 400000000)` is *one* VM instruction — measured
   allocating **400 MB in 640 ms**. One line of a downloaded script was
   enough to exhaust the machine. Now bounded by a 64 MB Lua memory limit;
   the same line fails in 175 µs.
6. **The `print` buffer lives in Rust, outside Lua's accounting**, so the
   memory limit does not cover it either. Capped at 2000 lines, with the
   truncation reported — output that merely stops is indistinguishable from
   a script that stopped running.

### Decisions taken during the build

- **`[DISABLE]` runs on detach**, while there is still a process to run it
  against. Process *exit* is the opposite: the process is gone, nothing can
  be restored, so state is dropped instead.
- **A failed enable that had started is "partly applied"** — its own state,
  because on and off would both be claims Ferrite cannot support. This
  forced `LuaError` to split into `Syntax` (never compiled, target
  untouched) and `Runtime` (may have written some of what it intended).
- **Scripts toggle in the import report, not the saved list.** The plan
  said saved list; that was wrong, and the scope doc already said why —
  Ferrite's table format carries no executable content, so a script there
  would be silently dropped by Save.
- **Consent is per entry, per session, never persisted.** A table's
  contents can change between runs, and a remembered yes would then cover
  code nobody saw.

### Release

Tagged `0831364` after CI went green. Verified the usual four ways, plus a
fifth that matters for this release: **the shipped binary was driven
through the whole feature**, with HP read via `ReadProcessMemory` outside
Ferrite entirely — 100 at rest, 100 while consent was pending, 9999 once
the script ran, 100 after detach.

Lua's own MIT licence now ships in the zip beside the two font licences,
taken from `lua-5.4.8/lua.h` rather than the `lua-src` crate's own
`LICENSE`, which covers the crate wrapper rather than Lua.

## After v1.1.0 — `<LuaScript>` surfaced (`73cb74f`)

Found by importing a **real downloaded `.CT`** rather than a fixture, and
worth recording as a lesson about fixtures: every script test until this
point used tables written to exercise the classifier, and none of them had
a `<LuaScript>` element, because it belongs to no entry and nothing in the
importer had ever looked at one.

**Cheat Engine runs `<LuaScript>` automatically when a table is opened.**
No entry is enabled, nothing is clicked. So it is at once the most
security-relevant part of a downloaded table and the part a user is least
likely to know exists — and Ferrite was ignoring the element entirely,
which meant hiding it from the one screen built to show what a table would
do.

Now parsed onto `ImportReport::table_script` and surfaced in the report,
accented, above the entry list. **Still never run**, and deliberately not
offered as runnable even though it is data-only Lua: treating it as
something to opt into would misrepresent what the table was built to do,
which is to run it unasked.

### The sample

The file was the one this vault has referenced since v0.2.0 planning — the
"ad injection rather than a cheat" sample. Its shape is worth knowing:

- One entry, `"Enable +info"`, whose `{$LUA}` body calls `messageDialog`
  to advertise an "updated table", then `shellExecute` to open a URL.
- **The same payload again in `<LuaScript>`**, where Cheat Engine runs it
  with nobody's consent.

Ferrite classifies the entry as data-only Lua and shows it. Neither
`messageDialog` nor `shellExecute` exists in the interpreter, so running
it fails on a nil value rather than opening anything — checked directly,
not assumed. Note the ordering luck that would otherwise have hidden the
point: `messageDialog` is called first, so `shellExecute` is never reached
even in Cheat Engine's own execution order. `shellExecute` was probed on
its own to confirm it is unreachable in its own right.

This is a good illustration of why the safety model is "the functions do
not exist" rather than "we inspected the script": no inspection was
needed, and no judgement about this table's intent had to be made.

## v1.1.2 ✅ — real tables broke the classifier (`45641ee`, tagged `b370579`)

Released 2026-09-04.

Three real Grounded tables were downloaded from FearLess Revolution and
run through the importer, to answer a plain user question: *can I use this
with Ferrite?* The answer turned out to be no, and finding out why exposed
a genuine bug.

### The bug

The largest table's **24 cheats all classified as `DataOnlyLua`**, so
Ferrite would have offered an Enable button for every one — and every one
fails on its third line. **The promise was the bug; the failure was never
the problem.**

The shape the classifier missed is the shape most modern Cheat Engine
tables use. Every line is Lua, so a source scan sees no assembly at all:

```lua
addr   = AOBScanModuleUnique(process, "0F 57 C9 0F 2F C1 76 ??")
original = readBytes(addr, 6, true)
newmem = allocateMemory(100, addr)
local a, b = autoAssemble("jmp newmem\nnop", false)
```

It AOB-scans for a signature, allocates memory **inside the target**,
builds an assembly string and hands it to the assembler. That is code
injection written in Lua rather than in assembly — the [[v2.0-scope]]
capability, reached through a different door.

**The mental model was wrong, not just the code.** The whole of
[[v1.1-scope]] rests on "a Lua script acts through ordinary reads and
writes, an Auto Assembler script injects" — and the language a script is
written in says nothing about what it does. The *scope* claim survives,
because such a script genuinely cannot run here; what failed was the
classifier's assumption that Lua implies data-only.

Fixed with `ScriptKind::LuaNeedingInjection`, detected by looking for
*calls* to the functions that assemble, allocate in the target or inject —
not mentions, so a comment or string naming `autoAssemble` doesn't count.
It deliberately excludes the read/write/scan functions Ferrite provides:
`readBytes` beside `autoAssemble` is an injecting script, but `readBytes`
alone is still data-only, and that distinction is what keeps the feature
useful rather than vacuous.

### What the three tables actually contain

| Table | Cheats | Value entries | Verdict |
| --- | --- | --- | --- |
| `Grounded_ctl3d32_v14` (t30072), 226 KB | 24, all Lua-that-injects | 0 | none usable |
| t33979, 84 KB | 4 Auto Assembler, 2 generative, 1 data-only | 0 | effectively none |
| t38124, 11 KB | 2 Auto Assembler | 0 | none usable |

**Not one value entry imported from any of them**, and the reason is its
own finding: 91 of t33979's entries are addressed as `uworld` — a
**user-defined symbol** the table registers at runtime, usually from a
pointer scan. Ferrite resolves absolute addresses and `module.exe+offset`
and nothing else, so a table built on registered symbols has no
addressable entries at all here.

That is a bigger gap than the script question for everyday use, and it is
not scoped anywhere yet. A `<UserdefinedSymbols>` reader would fix the
static cases; the ones a script computes at runtime would not be fixable
without running the script.

### The lesson, again

`<LuaScript>` was missed for the same reason (see above): **fixtures test
the code you thought about; real files test the code you didn't.** Two
consecutive real-file findings, both in code that had passing tests. The
`scripts.CT` fixture now carries the injecting-Lua shape so this one
cannot return.

**And a third finding**, from verifying the release against the same
table: the script pane put its description on one line with Copy and
Wrap. Real descriptions run to sixty characters or more, so that either
pushed the buttons out of the pane or truncated the description to
`"M…"`. Every description in the fixture is short enough to fit, which is
why nothing had shown it. Fixed with its own line (`b370579`).

### Released

Tagged `b370579` after CI went green. Verified the usual ways plus the one
that matters here: **the shipped binary importing the real 226 KB Grounded
table** — 38 entries, 24 labelled "Lua, injects code", no Enable button
offered anywhere, and every script still readable in full.

### A note on this file and `grep`

`progress-log.md` contains a single NUL byte, from a note quoting the
literal `"Zap\0"` used in a freeze test. Harmless, but it makes `grep`
treat the file as binary and print "Binary file matches" instead of the
matching lines — which briefly looked like a failed edit when nothing had
failed. Worth knowing before chasing it again.

## Commit history (code repo, oldest → newest)

```
41f84ee Initial workspace: ferrite-core and ferrite-gui scaffolding
04159aa Add ferrite-victim: test-helper process for core's integration tests
715ed17 Add process enumeration (ferrite-core)
5317e6e Add ProcessSession attach/detach (ferrite-core)
ebfc6ad Add read_bytes/write_bytes + victim round-trip integration test
675f469 Add gated elevation test and process list in ferrite-gui
b71b790 Bump actions/checkout to v5 (v4 targets deprecated Node 20)
84eb690 Add writable memory region enumeration (ferrite-core)
b7f2d9f Add ScanValue and comparison predicates (ferrite-core)
266252d Add first-scan engine with chunk-overlap and result cap (ferrite-core)
846ea04 Add next_scan (ferrite-core) and record the sync-scan decision
c2848aa Add eframe window rendering the process list (ferrite-gui)
dec5754 Add scan panel and results table (ferrite-gui) - M1 complete
c71f5af Add AOB byte-pattern search engine (ferrite-core)
b8f4646 Add AOB integration tests against a real process
d01d9ee Wire AOB scanning into the scan panel (ferrite-gui)
c4a113c Live-refresh results table rows (ferrite-gui)
bae36cf Add freeze background thread (ferrite-core)
bd68076 Wire editing and freeze into the scan panel (ferrite-gui) - M2 complete
977e58d Fix Set Value silently reverting on a frozen address (ferrite-gui)
761e4fd Detect target process exit even when nothing is frozen (ferrite-gui)
26b7aed Enable eframe's accesskit feature (ferrite-gui)
9668212 Add module/pointer resolution and cheat-table persistence (ferrite-core)
3642d6c Add saved-list panel: promote/manual-add/save-load - M3 slice 1 complete
7a684f3 Add .CT import parser and unsupported-entries report (ferrite-core)
1c3d06e Wire .CT import into the saved-list panel (ferrite-gui) - M3 slice 2 complete
4cef610 GUI polish pass: dark theme, card layout, collapsed manual-add form
dfd8e46 Add icon extraction and process exe path (ferrite-core)
66461d2 Add process-list icons and native file dialogs (ferrite-gui)
65bd50c Fix clippy::chunks_exact_to_as_chunks (CI's newer toolchain caught it)
001e49b Add Ferrite's own app icon (exe resource + running window)
```
Tag `v0.1.0` points at `c7e7713` (the README fix, the last commit before
tagging — see the "v0.1.0 released" section above).

(Run `git log --oneline --reverse` in `code/` to confirm this is still
current — this list is a snapshot, not a live view.)
