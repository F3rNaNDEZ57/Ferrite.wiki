> _Mirrored from the project's planning vault_ (`vault/v1-scope.md`). These are working notes kept alongside the code, so they read as notes: they record what was decided and why, including the mistakes. Edits belong in the vault — a change made here is overwritten on the next mirror._

# Ferrite — v1 Scope

Ferrite is an open-source, Rust-native rebuild of the Cheat-Engine idea: attach to a
process, scan its memory for values, filter down, and edit/freeze what you find.

## Why this exists
cheatengine.org's official Windows installer wraps the real payload in a third-party
bundler signed under an unrelated corporate identity, and reproducibly crashes on
install. Rather than fight that, we're building a clean-room equivalent: memory-safe
by construction, auditable, and ours to maintain.

## Goal for v1
A working core loop, nothing more:

**attach → scan → filter (next scan) → edit / freeze → save & load a cheat table (ours, or an imported `.CT`)**

If v1 can do that reliably against a real running process, it's done.

## In scope

1. **Process attach**
   - Enumerate running processes (name, PID, icon optional)
   - Open a handle with `PROCESS_VM_READ | PROCESS_VM_WRITE | PROCESS_VM_OPERATION |
     PROCESS_QUERY_INFORMATION` (`PROCESS_VM_OPERATION` is required by
     `WriteProcessMemory` and was missing from an earlier version of this
     list — found during M0 implementation)

2. **Memory scanning**
   - Value types: i8/i16/i32/i64, f32/f64, byte array (AOB). Strings deferred to
     v1.1 — see [[v1-plan]] for why.
   - First scan: **exact value only.** "Unknown initial value" is deferred to
     v1.1 — it requires snapshotting all committed memory to disk, which is a
     storage-architecture decision, not a scan-mode toggle. See [[v1-plan]].
   - Next-scan filters, by type:
     - Integers/floats: exact value, changed / unchanged, increased / decreased
     - Floats additionally: compared with an epsilon (exact float equality is
       unreliable) — epsilon policy TBD in [[v1-plan]]
     - Byte arrays (AOB): exact match, changed / unchanged only (inc/dec is
       meaningless for a byte pattern)
   - Region filtering: writable + committed pages only, skip non-private/image
     regions the OS would refuse anyway (tune once perf is measured)

3. **Results**
   - Live-refreshing results table (address, current value, type)
   - Manual "add address" with type + optional single-level pointer offset

4. **Editing**
   - Write a new value to one or more selected results
   - Freeze/lock a value (background poll-and-rewrite)

5. **Persistence**
   - Save/load an address list as a "cheat table" — plain JSON, not a new binary
     format, so it's diffable and human-readable
   - **Import existing Cheat Engine `.CT` tables.** CE's `.CT` format is plain
     XML, not a proprietary binary — parse it directly (`quick-xml` or similar)
     and map the entries v1 can represent (description, address, value type,
     single-level pointer offset) into our own address list. Many real-world
     tables express addresses as `"module.exe"+offset` rather than an absolute
     address, so **resolving module base addresses is a v1 requirement of
     import, not an extra** — without it, import silently produces useless
     entries. Entries that lean on features we don't support (Lua
     auto-assembler scripts, structure dissect, multi-level pointer chains) are
     collected into a visible import report (not just a log line) so the user
     sees exactly what was skipped and why. Export back to `.CT` is not planned
     for v1 — our own JSON format stays canonical for saving. The exact `.CT`
     schema (field names, offset ordering) needs verifying against a real file
     before this is implemented — see [[v1-plan]].

6. **GUI**
   - `egui`/`eframe` desktop app: process picker, scan panel, results table,
     saved-list panel. No CLI-only mode for v1 — CE's whole value is the live GUI loop.

## Explicitly out of scope for v1
Disassembler / debugger view, code injection, Lua (or any) scripting engine,
kernel-driver / DBVM-style anti-anti-cheat, structure dissect, .NET/Java/Mono
inspectors, D3D overlay, speedhack (time-scaling). These are real CE features and
worth revisiting post-v1 — they're just each their own project.

## Architecture sketch

`Ferrite/` (this umbrella folder) hosts this vault and the code repo as
siblings — the code repo is not yet created; `code/` is the confirmed folder
name:

```
Ferrite/                 # umbrella folder — not itself a git repo
├── vault/                # this Obsidian vault (notes, this doc)
└── code/                 # Cargo workspace, not yet created — its own git repo
    ├── ferrite-core/     # no GUI deps — attach, scan, read/write, pointer resolution
    │   └── trait MemoryBackend   # Windows impl now; Linux /proc/pid/mem later
    └── ferrite-gui/      # egui/eframe binary, consumes ferrite-core
```

Keeping scanning/memory logic GUI-free means it's unit-testable against a small
helper "victim" process, and the backend trait leaves a door open for a Linux
port without a redesign.

## Key crates (tentative)
- `windows` (windows-rs) — process/memory Win32 calls
- `eframe` / `egui` — GUI
- `serde` + `serde_json` — our own cheat table format
- `quick-xml` — parsing imported Cheat Engine `.CT` tables
- `rayon` — parallelize the scan pass over memory regions
- `sysinfo` — process enumeration (or hand-roll via `CreateToolhelp32Snapshot`)

## Milestones
See [[v1-plan]] for the day-to-day build order, the concurrency
model, and the full decisions log. Summary:
- **M0** ✅ — workspace skeleton, process list, attach/detach, victim test binary
- **M1** ✅ — exact-value first scan + next-scan filters + results table for
  i8–i64/f32/f64, all verified against a real process. AOB (byte-array)
  scanning done too: substring search over memory (no alignment
  requirement), Changed/Unchanged next-scan, hex pattern input in the GUI.
  Engine verified against a real process incl. a mutation-tested
  chunk-overlap check; the GUI wiring itself compiles/lints clean but
  wasn't click-verified live — see [[v1-plan]] for why.
- **M2** ✅ — live-refreshing results table (throttled re-read, not built in
  M1 despite being in this doc's "Results" section — corrected up front this
  time, see [[v1-plan]]); write a value to selected results; freeze/unfreeze
  with process-exit detection. Engine (`ferrite-core::freeze`) verified
  against a real process incl. mutation-tested exit detection; GUI wiring
  compiles/lints clean but wasn't click-verified live, same gap as M1's AOB
  GUI slice — see [[v1-plan]].
- **M3** ✅ — save/load our own cheat table format + import existing `.CT`
  files, plus the GUI polish pass. All done and click-verified live — see
  [[progress-log]]. **v1 is feature-complete.**
- **M4** (stretch) — AOB scan, multi-level pointer chains, unknown-initial-value scan, strings

## Open decisions
See [[v1-plan]] for the full log. Headline item:
- **License**: Decided. CE itself is GPL-3; we're not derived from its code
  (clean-room), so MIT OR Apache-2.0 dual license was picked as the more
  adoption-friendly option — live since the initial commit
  (`code/Cargo.toml`, `LICENSE-MIT`/`LICENSE-APACHE`).
- **Platform for v1**: Windows-only, 64-bit targets only. Confirmed — that's
  where the actual demand is, where `windows-rs` is strongest, and 32-bit
  target support (`IsWow64Process`, pointer-width handling) is real extra work
  deferred to v1.1.
