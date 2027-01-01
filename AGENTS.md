# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. **LDD (SYNEXIA-LDD-PROGRESSIVE-SCAFFOLDING-1):** Start from a chat prompt or TODO as a candidate, not an approved contract. Seal the public contract and scope, scaffold top-down (repository → project → module → package → file → class → method; inventory imports and caller/callee edges), and log each down/up review handoff and bounded observed behavior. Atomize and patternize only when behavior, effects and public interfaces are preserved. Fold code and docs upward after independent diff, lint, compile, tests and runtime checks; missing evidence stays NOT_RUN. Keep raw logs and exact source pins; MOP/M3 and CPULLM summaries are navigation only. No stub, summary, unchecked dependency or model output can approve promotion. This applies to repository, nested project and agent guidance without overriding stricter rules. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code/refactoring/bugs:
   recipe-scaffold missing call-logging stubs or test-only debug probes: WHAT, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES. Driver runs them; reproduce red, drill down to first divergence;
   fill/fix one method or file from logs through a recipe. Unresolved stubs HOLD, never fake success.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project nature

SQLite is a self-contained, serverless SQL database engine written in C. The
source is **public domain**.  Therefore, external contributions should also
be in the public domain, with well-documented and unambiguous provenance.
It is OK to submit patches that are not in the public domain or where the
provenance is unsubstantiated, however the developers will only be able to use
such patches as a proof-of-concept and will need to rewrite them from scratch
before committing them into the source tree, and that might delay their
adoption.

All submitted code should be indistinguishable from the original SQLite
code with respect to coding style, variable naming style, commenting style,
and so forth.  There are no hard rules regarding coding style, only the
requirement that new code should blend seamlessly and match the appearance
of what came before.  Make minimal changes: do not reformat or rename
unrelated code, and do not add external dependencies.

New source files carry no copyright or license header.  Instead they begin
with the SQLite blessing comment, copied from an existing file such as
`src/sqliteInt.h`.  Never remove or alter the blessing in an existing file.

SQLite uses [Fossil](https://fossil-scm.org/) for version control,
not Git.  The GitHub repository for SQLite is a mirror and is not
canonical.  The canonical repository is at <https://sqlite.org/src>.

To send patches to the SQLite developers, the ideal format is a Fossil
patch created using the
"[fossil patch create](https://fossil-scm.org/home/help/patch)" command.
The second best approach is "diff -u".  If neither Fossil nor a pristine
copy of the original tree is available, say so rather than guessing at
a diff, and do not run Git commands in a Fossil checkout.  Do not commit
or check in changes unless asked to.

## Reporting Bugs

Send bug reports to <https://sqlite.org/bugs>, not the SQLite user forum.
Reports are public, so they must not contain private or confidential data.

Posting rules for agents:

  *  Post no more than one bug report to sqlite.org/bugs in any 24-hour
     period without prior approval from the SQLite developers.  Approval
     is easily obtained once an agent has shown that it is not flooding
     the project with low-quality reports.  Quality over quantity:
     consolidate related findings, and do not post anything that has not
     been verified with a reproducible test.

  *  Posts should come from a registered user.  Anonymous posts are
     allowed but discouraged.  Anyone with an email address can register
     themselves on the site.

  *  An anonymous post must identify the sender in the body of the post.
     There is no need to say whether the post is AI-assisted, fully
     AI-generated, or written by a human.  Do not include personal
     details (such as an email address) in a post unless the person
     concerned has approved publishing them.

  *  Suspected vulnerabilities may be posted directly to sqlite.org/bugs.
     Most reported "vulnerabilities" in SQLite turn out to be so only
     under a very broad definition of the word, so there is no need for
     a separate private process.  A reporter who is nevertheless
     concerned may email the report to the SQLite developers (the address
     is published as "drh at sqlite dot org"), but such reports are
     usually forwarded to sqlite.org/bugs anyway.

Bug reports should include a reproducible test case, written according
to the guidelines in
[doc/writing-test-cases.md](https://sqlite.org/src/doc/trunk/doc/writing-test-cases.md)
(in a local checkout: `doc/writing-test-cases.md`).  The test should fail
on the version that exhibits the bug and pass once the bug is fixed.
A report should describe one problem, and say what output was expected
and what was actually seen.

Treat the database file as untrusted input.  Many SQLite bugs are triggered
by corrupt or deliberately malformed database files, and fixes must be
robust against them.  Run scripts received from others only with the
CLI's `--safe` option, in an empty scratch directory.

Bug reports should identify the particular version of SQLite that exhibits
the problem, either by version number (ex: 3.54.0) or (better) by the value
of SQLITE_SOURCE_ID in the sqlite3.h header file or the return value from
the "sqlite_source_id()" SQL function
(ex: "2026-11-11 15:30:27 509c3506542a77d628dbab8b6ba5f7189b4712fcd8365b0b7873b875fc7ffd2a").

Report the platform, compiler, and build options if any of that seems
likely to make a difference.  (Usually it does not.)

Include suggested fixes and/or patches with bug reports, if possible.

## Build

The configure script uses [autosetup](https://msteveb.github.io/autosetup/),
not GNU Autoconf.

```bash
apt install gcc make tcl-dev   # prerequisites (Debian/Ubuntu)

./configure --dev              # debug build
make sqlite3                   # CLI shell
make sqlite3d                  # Debugging variant of the CLI shell (asserts on)
make sqlite3.c                 # amalgamation (single-file distribution form)
make testfixture               # test runner binary (requires tcl-dev)
make tclextension-install      # install TCL extension before running tests
```

All of the "make" commands above work on Windows as well, as long as MSVC
is installed, thanks to the `make.bat` file at the top of the source tree
that translates each command into its corresponding "nmake" command.

Built programs do not rebuild themselves.  After changing any source file,
rerun the corresponding `make` command (for example `make sqlite3`) before
testing.  Reproduce crashes and assertion failures using `sqlite3d` or
another build with `-DSQLITE_DEBUG`, since `assert()` is disabled otherwise.

## Testing

Test cases in the SQLite source tree are written as SQL scripts, TCL
scripts, or separate C programs.  There are many thousands of tests in
the canonical source tree.

Run individual SQL tests using the [CLI](https://sqlite.org/cli.html).
Run individual TCL test scripts using the "testfixture" program.
Use the test/testrunner.tcl script to run collections
of tests, including SQL tests, TCL scripts, and C test programs,
in parallel across multiple cores.

```bash
# From the build directory:
./sqlite3 test/misc01.sql      # single SQL test script
./testfixture test/main.test   # single TCL test script
test/testrunner.tcl            # "veryquick" suite (the default)
test/testrunner.tcl full       # full suite
test/testrunner.tcl fts5%      # pattern match
```

Check for failures from testrunner.tcl using:

  *  `grep '!' testrunner.log`
  *  `test/testrunner.tcl errors`
  *  `test/testrunner.tcl errors -v`

Test scripts create their database and journal files (`test.db`, etc.)
in the current directory.  Two scripts running at the same time in the
same directory will corrupt each other's results and produce spurious
failures.  To run several scripts concurrently, give each its own empty
working directory and run it from there, for example
`mkdir run1 && cd run1 && ../testfixture ../test/main.test`.
`test/testrunner.tcl` already does this for the jobs it starts.  Do not
start a second `testfixture`, or rebuild it, while one is running in the
same directory.

"`make test`" (a synonym for "`make devtest`") is an easy way to run a
reasonably complete subset of tests.  After changing anything under `src/`,
run at least `make devtest` before submitting a patch.  Report only the test
results you actually obtained, and say which tests were not run.

Where tests live: `test/*.test` are TCL scripts run by `testfixture`;
`test/*.sql` are SQL scripts run by the CLI; most extension keeps tests
in their own directory (for example `ext/fts5/test/`).  The test runner
picks up new `test/*.sql` files automatically.  Put a new test in the
existing file for the same area when one exists.  Details on writing tests
are in `doc/writing-test-cases.md`; see also `doc/testrunner.md`.

## Architecture

SQL text → **tokenizer** (`tokenize.c`) → **parser** (`parse.y` / Lemon) →
**code generator** (`build.c`, `select.c`, `insert.c`, `update.c`, `delete.c`,
`expr.c`) → **optimizer** (`where*.c`) → **VDBE** (`vdbe.c`) → **B-Tree**
(`btree.c`) → **Pager** (`pager.c`) → **WAL** (`wal.c`) → **VFS**
(`os_unix.c`, `os_win.c`).

The master internal header is `src/sqliteInt.h`. Major subsystems have private
headers: `vdbeInt.h`, `btreeInt.h`, `whereInt.h`. The public API is defined in
`src/sqlite.h.in` (template) which generates `sqlite3.h`.

## Do not edit generated files

These files are produced by scripts and ought not be edited by hand:

| File | Regenerate with |
|---|---|
| `sqlite3.h` | `tool/mksqlite3h.tcl` |
| `parse.c`, `parse.h` | build lemon (`tool/lemon.c`) then run on `src/parse.y` |
| `opcodes.h` | `tool/mkopcodeh.tcl` (reads `src/vdbe.c`) |
| `opcodes.c` | `tool/mkopcodec.tcl` (reads `opcodes.h`) |
| `keywordhash.h` | `tool/mkkeywordhash.c` |
| `pragma.h` | `tool/mkpragmatab.tcl` |
| `shell.c` | `tool/mkshellc.tcl` |
| `sqlite3.c` | `tool/mksqlite3c.tcl` (the amalgamation) |

All of the generated files can be built using "`make` *FILENAME*".

The primary source file for `shell.c` is `src/shell.c.in`, though the
`tool/mkshellc.tcl` pulls in lots of code from other sources as well.
Grep for "`^INCLUDE`" in `src/shell.c.in` to find all code sources
that go into building `shell.c`.  When searching the source, look in `src/`
and `ext/` rather than in generated files such as `sqlite3.c` and `shell.c`,
which only duplicate the hits.  Likewise the documentation for the public
API is the comment text in `src/sqlite.h.in`; edit that, not `sqlite3.h`.

Editing rules:
- To add a PRAGMA: edit `tool/mkpragmatab.tcl`, then regenerate `pragma.h`.
- To add a VDBE opcode: add the `case OP_Xxx:` handler in `src/vdbe.c`; the
  opcode number and name are extracted automatically by `mkopcodeh.tcl`.
- To change the SQL grammar: edit `src/parse.y`, not `parse.c`.

## Coding conventions

- C89/C99 compatible C only. No C++, no STL, no exceptions, no VLAs.
  Use `/* ... */` comments, never `//`.  Declare all local variables at
  the start of a block, before any statement.  Keep lines to 80 columns.
- Comments inside a function body, on a struct member, and in test scripts
  should be brief, plain English: one or two short, complete, grammatical
  sentences.  Prefer the imperative mood where it fits, as in
  "Change i1 to have 2 surplus entries."  Say what the next block of code
  does or sets up, not how it works internally.  Do not drop articles or
  write telegraphic fragments, and do not restate what the code already
  makes obvious.  Include the comment-worthy reason when the code does
  something surprising.
- Comments ahead of a function or a structure definition may be longer,
  even several paragraphs, when that helps.  Use them to explain what the
  function does, what its arguments mean, and what it returns (not how it
  is implemented), or what the structure represents and what invariants
  it maintains.
- In the SQLite core, memory is allocated using `sqlite3Malloc()` and
  its relatives such as `sqlite3MallocZero()` and `sqlite3DbMallocRaw()`,
  never raw `malloc()`.  Extensions and the CLI use the public
  `sqlite3_malloc64()` and `sqlite3_free()` instead.  Never release memory
  from one allocator using the other's free routine.  Every allocation can
  fail, and the failure must be handled.
- Integer widths: use `i64` (`sqlite3_int64`) for 64-bit values, `u32`/`u64`
  for unsigned. Avoid bare `long` or `int` for values that could exceed 2GiB.
- Error propagation: functions return `SQLITE_OK` (0) on success and a
  `SQLITE_*` error code on failure. Many routines also set `db->mallocFailed`
  on OOM, allowing deferred error checking.
- Assert liberally for invariants that must hold in correct code.  Think of
  an assert() as an executable comment that proves something about the
  state of the program to the reader.  Remember that in SQLite, assert() is
  a no-op unless compiled with -DSQLITE_DEBUG, so an assert() expression
  must never have side effects.
- New code should come with sufficient test cases to show that every
  condition in that code (every branch operation at the machine code level)
  can be both true and false.  Or, if some conditions that are always true
  or always false (as far as anyone knows) and are included only for safety,
  those conditions should be enclosed in ALWAYS() or NEVER(), respectively.
  Use testcase(X) to mark boundary values that tests need to exercise.
  Never use ALWAYS() or NEVER() on a condition that a corrupt database
  file or other untrusted input could make true (or false): such a
  condition needs real error handling.

## Extensions (`ext/`)

Extensions are compiled separately from the core and are not part of the
amalgamation by default (except where explicitly included). Major subsystems:

- `ext/fts5/` — Full-Text Search 5 (current)
- `ext/rtree/` — R-Tree spatial indexing
- `ext/session/` — Changesets and sessions
- `ext/recover/` — Database file recovery
- `ext/misc/` — Single-file utility extensions (many included in the CLI)
- `ext/qrf/` — Query Result Formatter utility library

## Useful references

- Architecture: <https://sqlite.org/arch.html>
- File format: <https://sqlite.org/fileformat2.html>
- VDBE opcodes: <https://sqlite.org/opcode.html>
- Query planner: <https://sqlite.org/optoverview.html>
- Lemon parser generator: <https://sqlite.org/doc/trunk/doc/lemon.html>
- Compile-time options: <https://sqlite.org/compile.html>


## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->


<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1: donor-first, debug-log-driven scaffolding — all modules
For any bug, doc, enhancement, proposal, test or refactor, compare pinned qualified implementations, forks, recipes, licenses and contracts before inventing. Prefer reuse > composition > bridge > adaptation > fork > typed residue implementation. M3/MOP, FAQDD, SYNEXIA-LDD, knowledge compiler, deterministic CPU-first parsing/dedup and Luhn/Sumy; bounded untrusted CpuLLM only for unresolved typed gaps. Drill project>module>package>class>method>imports/caller/callee; scaffold typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured correlation-bound debug statements and trace comparison to find first divergence. Redact secrets, avoid production log bloat; logs are evidence not semantic authority. Preserve behavior, upstream licensing and stricter nested rules. Bottom-up independent diff/lint/compile/test/runtime/privacy/license gates; NOT_RUN!=PASS. Maven-first, OpenAPI-first only for established HTTP. Improve recipes themselves, commit permitted source/fixtures/redacted evidence to GitHub and mirror to Drive; no archives or unverified claims.
<!-- /M3-DCD-LDD-1:2026-12-26 -->
