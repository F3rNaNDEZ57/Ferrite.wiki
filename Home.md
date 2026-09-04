# Ferrite

An open-source, Rust-native memory scanner for Windows — a clean-room
reimplementation of the Cheat Engine idea. Attach to a running process,
scan its memory for a value, narrow the results by rescanning as that value
changes, then edit or freeze what you found and save it as a reusable
table.

It reads and writes process **data**. It never injects or executes code
**in the target process**, never touches the network, and collects
nothing.

**Current release: [v1.1.2](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.1.2)**
· [Download](https://github.com/F3rNaNDEZ57/Ferrite/releases/latest)
· [Changelog](https://github.com/F3rNaNDEZ57/Ferrite/blob/main/CHANGELOG.md)

## What this wiki is

The project's planning vault, mirrored. It isn't polished documentation —
it's the working record: what each release scoped, what was decided and
why, what was verified and how, and the things that turned out to be wrong.
If you want to know *why* Ferrite does something a particular way, the
answer is usually here rather than in a code comment.

For how to build and run it, see the
[README](https://github.com/F3rNaNDEZ57/Ferrite#readme).

## Releases

| Version | What it was | Notes |
| --- | --- | --- |
| [v1.1.2](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.1.2) | Lua that injects code is no longer offered as runnable — most real tables' cheats turn out to be injection whichever language they are written in | [[progress-log]] |
| [v1.1.1](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.1.1) | A table's own `<LuaScript>`, which Cheat Engine runs on open, is shown rather than ignored | [[progress-log]] |
| [v1.1.0](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.1.0) | Data-only Lua cheat-table scripts run, in a sandboxed interpreter | [[v1.1-scope]] · [[v1.1-plan]] |
| [v1.0.0](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v1.0.0) | The interface rebuilt: three docked regions, a virtualised results table, fixed-width aligned hex, and the `.CT` import report as a split view for reading a downloaded table's script before trusting it | [[v1.0-notes]] |
| [v0.3.0](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v0.3.0) | `Pointer` and `Array of byte` `.CT` entries, `<ShowAsHex>`, case-insensitive type names | [[v0.3-notes]] |
| [v0.2.0](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v0.2.0) | String value types, multi-level pointer chains, script-text display for entries Ferrite can't run | [[v0.2-scope]] · [[v0.2-plan]] |
| [v0.1.0](https://github.com/F3rNaNDEZ57/Ferrite/releases/tag/v0.1.0) | The core loop: attach → scan → filter → edit/freeze → save/load, plus `.CT` import | [[v0.1-scope]] · [[v0.1-plan]] |

## Planned

| Version | What it would be | Notes |
| --- | --- | --- |
| `v2.0.0` | Auto Assembler execution — assembling, allocation in the target, code injection | [[v2.0-scope]] |

These two are often asked for as one thing — "run the Lua cheats" — and
they are not. A `{$LUA}` script runs **in Ferrite's own process** and acts
on the target through ordinary reads and writes, which is what Ferrite
already does. An Auto Assembler script allocates memory **inside the
target**, writes machine code there, and patches the target's execution to
run it.

So v1.1.0 keeps the promise that Ferrite never injects or executes code in
the target; v2.0.0 would retire it, which is why it is a major version and
a decision rather than a schedule. Most god-mode cheats in downloaded
tables are the second kind — [[v1.1-scope]] says so up front rather than
letting you discover it.

## How these notes are named

A release planned in advance has a **`-scope`** and a **`-plan`** note; a
release taken without a planning pass has a single **`-notes`** note
written afterwards. The difference is real rather than cosmetic — v0.3.0
was a contained follow-on whose blocker had already been cleared, and
v1.0.0 was built from a design specification produced outside the vault.

> **Careful with "v1".** [[v0.1-scope]] and [[v0.1-plan]] say "v1"
> throughout, meaning the project's original first-release milestone —
> which shipped as `v0.1.0`. They are **not** about `v1.0.0`, which came
> much later and is [[v1.0-notes]].

## Start here

| If you want to… | Read |
| --- | --- |
| See what's built, verified, and open | [[progress-log]] |
| Understand what Ferrite is and isn't | [[v0.1-scope]] |
| Understand how it was built, and the decisions log | [[v0.1-plan]] |
| Read the Cheat Engine format findings | [[v0.2-plan]] · [[v0.3-notes]] |
| See how the current interface was designed and verified | [[v1.0-notes]] |
| Know whether Ferrite will run a table's Lua scripts | [[v1.1-scope]] |
| Understand what running Auto Assembler cheats would cost | [[v2.0-scope]] |

## Two things worth knowing

**On Cheat Engine compatibility.** Ferrite imports real `.CT` files, and
every detail of that format documented here was read out of Cheat Engine's
own source (`MemoryRecordUnit.pas`, `CEFuncProc.pas`) rather than inferred.
That's deliberate: the ones that matter — `<Length>` counting *characters*
rather than bytes, an absent `<ZeroTerminate>` defaulting to *true*,
pointer offsets being stored in document order but walked last-to-first —
all fail **silently** if guessed wrong, producing a plausible-looking wrong
answer instead of an error. See [[v0.2-plan]] and [[v0.3-notes]].

**On scripts.** A `.CT` file can carry Auto Assembler or Lua scripts. As of
v1.0.0 Ferrite runs none of them: the import report shows you a skipped
entry's script *text*, in full, so you can read what it would have done and
decide for yourself.

That caution is not squeamishness. Downloaded cheat tables with embedded
scripts are a documented malware vector, and the one real sample inspected
while planning v0.2.0 turned out to be ad injection rather than a cheat.
[[v1.1-scope]] proposes running the *data-only* kind, and the reason that
is defensible is worth reading before assuming it's a reversal: the
guarantee is that the functions which could inject code **do not exist in
the interpreter**, rather than that Ferrite inspected the script and judged
it safe.

## Not planned

Auto Assembler execution is **scoped but not agreed** — see [[v2.0-scope]]
for what it would take and the decision it demands. The debugger, kernel
drivers and structure dissect remain out of scope entirely. Everything else
still open is listed at the top of [[progress-log]].
