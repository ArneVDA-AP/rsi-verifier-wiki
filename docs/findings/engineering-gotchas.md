---
title: "Engineering Gotchas"
tags: [windows, subprocess, harness, deliverable-hygiene, machine-safety, gotcha, finding]
---

# Engineering Gotchas

**Component:** [Reference Generator (zero-LLM twin)](../components/reference-generator.md) · [Experiment Harnesses](../components/experiment-harnesses.md) · [Mutation Engine](../components/mutation-engine.md) · [Core Types + Machine Safety](../components/core-types.md)
**Severity:** Gotcha (operational traps that cost real time and recur across versions)

A running log of the **operational** traps this project hit — not verifier results, but the
Windows/harness/path hazards that bit during builds and will bite again. Each is recorded
with the failure, the cause, and the fix so future-you doesn't re-pay the cost.

## 1. Windows subprocess decodes `claude -p` output as cp1252, not UTF-8

**What happened.** On Windows, `subprocess.Popen(..., text=True)` /
`subprocess.run(..., text=True)` decode the child's stdout/stderr with the **OS locale
codec (cp1252)**, not UTF-8. Any non-ASCII byte the model emits — em-dash, smart quote, any
UTF-8 multibyte — raises `UnicodeDecodeError: 'charmap' codec can't decode byte 0x..` and
crashes the reader. Hit 2026-06-20 in `verifier/generator.py` `_run_solver` (commit
c71d866): a streamed `claude -p` capture worked for an ASCII-only run (M0) then **crashed
mid-run** (M1) on byte `0x9d`.

**Why it's nasty.** It is **intermittent and Windows-only** — it passes on lucky ASCII
output and only dies later on real model text, so a long/expensive run can crash partway
through.

**Fix.** Always pass `encoding="utf-8", errors="replace"` to Popen/run when capturing a
subprocess that emits UTF-8 (especially `claude -p` or any LLM CLI). Do **not** rely on
`text=True` alone. `errors="replace"` is the belt-and-suspenders guard against a genuinely
malformed byte too. This is also MVP defect #2 in `runs/REPORT.md`.

## 2. `nohup <cmd> &` inside a background tool call breaks completion tracking

**What happened.** Wrapping a long-running command in `nohup <cmd> &` inside a
background-capable tool call **detaches the real process from the harness**. The `&` makes
the launcher shell return immediately, so the harness records the **launcher's** exit (an
instant "completed, exit 0") while the real process runs **detached and untracked** — no
completion notification ever fires. Hit 2026-06-20 launching the v3 Claim-1 run
(`python -u -m verifier.experiment_v3 --claim1 ... &` → "completed" in seconds; the real
~3-hour run kept going as a detached pid).

**Why it's nasty.** A detached, untracked run silently finishes *or stalls* with no event;
relying on a notification that never comes can hang the whole orchestration loop.

**Fix.** Two valid patterns: (a) run the **plain** long-running command under the
background-capable tool and let the harness manage + notify; (b) if you intentionally
detach with `nohup &`, you **must** monitor via its log file + periodic polling — the
harness will not signal completion or stalls. (This is also why the project polls in-flight
background tasks on a cadence rather than trusting completion events.)

## 3. Diagnostic writers must never target the committed deliverable paths

**What happened.** In `verifier/experiment.py`, the committed MVP deliverable is
`runs/results.json` (must begin with `"project": "RSI Verifier MVP"`) + `runs/REPORT.md`,
written legitimately by `emit_report()`. **The trap:** two different-looking module
constants — `_RUNS_DIR` (line 23) and `_M_RUNS_DIR` (line 193) — **both resolve to
`<root>/runs`.** So any diagnostic writer that drops a hardcoded `results.json` /
`REPORT.md` into `_RUNS_DIR` **silently overwrites the committed MVP report.**
`_emit_self_test_report()` did exactly this: `python -m verifier.experiment --self-test`
**destroyed the MVP report twice in one session** (recovered via
`git checkout -- runs/REPORT.md runs/results.json`).

**Why it's nasty.** The clobber is **silent** — same filenames, no error — and the
self-test format `{"ok": true, "checks": [...]}` looks plausible, so the loss can go
unnoticed until a diff or commit.

**Fix.** Route **all** non-deliverable output (self-test, diagnostics, scratch snapshots)
to distinct `_`-prefixed paths under `runs/` (e.g. `runs/_self_test_report.{json,md}`),
which are gitignored. Never let a diagnostic path equal a tracked deliverable path. Fixed
@0104d73: `_emit_self_test_report()` now writes `runs/_self_test_report.{json,md}`; verify
after any change by running `--self-test`, then confirming `runs/results.json` still starts
with `"project": "RSI Verifier MVP"` and `git status` on both deliverables is clean.

## 4. Bugs found only by *running* — not by unit tests

Four MVP defects were surfaced purely by running the loop end-to-end; none was caught by
the (green) unit suite (`runs/REPORT.md`). They are catalogued in full on
[Four MVP Bugs Found Only by Running](mvp-bugs-found-by-running.md); the throughline:
**execution-grounded verification finds defects static tests miss** — the same thesis the
verifier embodies, turned on its own harness. (cegis best-vs-last `3f1d3b7`; generator
cp1252 decode `c71d866` = gotcha #1 above; mutation seed-rotation `f04db52`; oracle timeout
`6f9e3c4`.)

## 5. mini_sql ORDER BY canonicalization is order-sensitive (v4 fix)

Surfaced by the [v3 adversarial re-check](v3-verdicts-hold-adversarial.md):
`mini_sql._canonical()` compares `ORDER BY` results **order-sensitively**, so tied sort
keys can yield a *spurious* counterexample. Not the dominant v3 signal (per-round pass-rate
gains confirm the CEs hit real bugs), but **v4 should add a stable secondary sort
(`repr(row)`) within ORDER BY tiers.** Related cosmetic artifact: `results_claim2.json`'s
`new_ces` field reports pre-dedup *attempts*, not unique additions — score unaffected, but
the field understates accumulation saturation.

## 6. Mutant materialization outside `scoped_tempdir` leaks `%TEMP%` dirs (read-only files defeat `ignore_errors`)

**What happened.** `materialize_mutant()` (`verifier/mutation.py`) creates each mutant
under `tempfile.mkdtemp(prefix="mutant_")` with **no `dir=`**, so without a scoped
tempdir the dir lands directly in the process default temp (`%TEMP%`). The MVP
self-test's mutation check `_c10` (`mutation:oracle_plus_properties_kills` in
`verifier/experiment.py`) materialized 15 mutants with only a per-iteration
`shutil.rmtree(..., ignore_errors=True)` for cleanup — so every
`python -m verifier.experiment --self-test` run **leaked exactly 15 `mutant_*` dirs**
into `%TEMP%`. The self-test was the **last unscoped mutation path**: the v3/v4/v5
runners already wrapped their mutation work in `scoped_tempdir`
(`runs/v{3,4,5}/_tmp`), but `_c10` predated the discipline.

**Why it's nasty.** It is **silent and Windows-amplified.** Mutant source files are
copied **read-only**, so `shutil.rmtree(dir, ignore_errors=True)` fails with
`WinError 5` (access denied) and — because `ignore_errors=True` swallows the error —
leaves the dir behind with **no trace in the output**. The self-test still reports a
clean `[verdict] PASS 10/10`, so the leak only surfaces as a slowly filling `%TEMP%`
nobody is watching. A per-iteration `ignore_errors` cleanup *looks* like cleanup but
is a no-op on exactly the files it must remove. Same class of leak that the
`_tmpscope.py` docstring records at **893 `%TEMP%` dirs** in one session.

**Fix.** Wrap the whole mutation section in `scoped_tempdir(run_tmp)`
(`verifier/_tmpscope.py`), with `run_tmp` under `runs/` so it is sweepable: it
redirects `tempfile.tempdir` so every `mkdtemp` lands inside `run_tmp`, then sweeps
the dir on exit with `rmtree_robust`, which clears the read-only bit
(`os.chmod(..., S_IWRITE)`) and retries — the robust delete a plain
`ignore_errors=True` rmtree cannot do. `_c10` now runs inside
`with scoped_tempdir(os.path.join(_RUNS_DIR, "_tmp_self_test")):`; **scoring logic is
byte-identical** (pure re-indent + wrapper). Verified @`6a82a6e` (merged to `master`):
the `%TEMP%` `mutant_*` count is **unchanged across a self-test run** (`0 → 0`, was
`+15`), `[verdict] PASS 10/10` is preserved, and the scope dir is swept (no residue).
The general rule is already on [Core Types + Machine Safety](../components/core-types.md):
**any code that materializes mutants or snapshots CEGIS state runs under
`scoped_tempdir`** — `_c10` was the concrete violator, and the self-test is the repeat
offender for resource hygiene (cf. gotcha #3, deliverable paths).

## 7. Kill-on-timeout subprocess differential — three fixes found by measuring, not guessing

**What happened.** v6 (`build/v6`, commit `0bef8e4`) introduced `_phi_stream_timeout`
in `verifier/verdict.py` — a killable worker subprocess so that a per-input timeout counts
as a violation ("timeout = violation"), fixing the v5 open-ended-`D` hang
([v5 No-Timeout Limit on Open-Ended D](v5-no-timeout-open-ended-d.md)). Getting the
subprocess differential *correct* required three non-obvious fixes, each found by measuring
the broken behaviour rather than reasoning from first principles:

**Fix 1 — READY handshake separates worker startup from the per-input timeout.** Without
it, the worker's startup cost — importing the task module and harvesting the input pool
(≈13 s for csvnorm) — is charged against the *first input's* timeout, so the worker
immediately appears to hang and *every* input is marked a violation. A reference-vs-itself
smoke run produced `k=16` violations instead of `0`. The fix: the worker sends a `READY`
sentinel on stdout after import + harvest; the parent only starts the per-input clock once
it has received `READY`. Startup cost and per-input latency are now measured independently.

**Fix 2 — Parent harvests inputs once → a `mkstemp` tempfile; every worker reads it.**
The original design re-harvested the input pool inside each worker (initial + any respawn).
Re-harvesting on respawn breaks the equivalence guarantee: the respawn may draw a different
shuffle, so its inputs no longer match the in-process path. Fix: the parent calls
`_collect_pool` once, writes the result to a tempfile, and passes the path to every worker
via the command line. Every worker (initial or respawned) reads the same tempfile — inputs
are byte-identical to the in-process path and seed-stable across respawns. This is the
soundness invariant the subprocess mode rests on.

**Fix 3 — Cache `_collect_pool` in `verifier/search.py`.** The csvnorm Hypothesis pool
harvest is **≈13 s at `cap=1024`** and **≈111 s at `cap=8192`** *per call*. Without
caching, every call to the subprocess differential (initial spawn + every respawn) paid the
full harvest cost, making witness-scale runs intractable. The harvest is seed-independent
— only the downstream shuffle uses the seed — so caching the pre-shuffle pool and seeding
only the shuffle is behaviour-preserving. Validated by byte-comparing the caching vs
non-caching paths on a fixed seed.

**Load-bearing implementation details** (all required for correctness):

- Spawn the worker with `python -u` (unbuffered stdout) so the `READY` sentinel is flushed
  to the parent immediately rather than sitting in the 4 KB stdio buffer.
- Thread the **original** `task_id` across the subprocess boundary so the worker loads
  exactly the same `TaskSpec` the parent would use in-process.
- The respawn-cap fallback fills every still-unanswered index with `phi=1` (violation) so
  the stream is **always exactly length `n`** — the calibration arithmetic assumes a
  complete sample.
- Every worker subprocess is `kill()`-then-`wait()`-reaped on exit or timeout; no zombie
  workers are left behind.

**Why it's nasty.** The three bugs are *independent* and each surfaces only under a
specific condition (long startup, respawned worker, large `cap`), so they can lurk past a
quick smoke test. The reference-vs-itself check (`k=16` instead of `0`) is the key
diagnostic — any subprocess mode that does not satisfy `k≈0` on a correct reference is
broken.

**Fix summary.** All three are in `verifier/verdict.py:_phi_stream_timeout` and
`verifier/search.py:_collect_pool`, commit `0bef8e4`. The cached harvest is the performance
fix; the READY handshake and tempfile sharing are the soundness fixes.

## 8. Headroom probe with no per-task timeout hangs for hours; never gate a launch on a process-drain

**What happened.** `scripts/haiku_headroom_probe.py` (the Haiku best-of-K EvalPlus headroom probe)
had **no per-task wall-clock timeout**. On 2026-06-29 a single HumanEval+ task wedged a worker
indefinitely — a crashed-session probe hung **~11.5 h**, and a parallel `--workers 5` resume hung on
task 65/66 for **~3.5 h** (a normal best-of-8 is ~4 min). Nine orphaned `python` processes had to be
killed to recover; the final tally (0/65 in-band) was unaffected, but the downstream BigCodeBench
smoke — chained to launch *after* the probe drained — **never started**, because the chain waited on
an `until [ procs == 0 ]` loop that the hung workers kept from ever reaching zero.

**Why it's nasty.** Two compounding traps: (a) an unbounded per-task probe turns one pathological
generation (an infinite-loop candidate hitting an oracle with no timeout) into a multi-hour *silent*
hang; (b) gating a downstream background launch on an "all python drained" condition means orphans
or hangs block it **forever** — the dependent job looks "still waiting" when it will never run.

**Fix.** (1) Per-task wall-clock timeout that *kills* the wedged child — committed as `--task-timeout`
(default 600 s) on `haiku_headroom_probe.py` via a Windows-safe `ProcessPoolExecutor.future.result(timeout=)`
+ process termination (POSIX `signal.alarm` does not exist on Windows); a timed-out task is recorded as
an error and **not** written to disk, so a resumable re-run retries it (12 hermetic tests, commit
`40179bb`). (2) Never chain a launch on a process-drain loop — launch the downstream job **directly**
as a tracked background process and use a **capped** watcher (`until [ -f result ] || [ $i -ge N ]`) so
a stall surfaces a warning instead of waiting silently. (3) When background tasks "run a long time,"
first list `python.exe` with age + command line — age ≫ expected per-task time ⇒ wedged ⇒ kill by pid.
`scripts/evoeval_headroom_probe.py` applies the lesson: each candidate is scored in a timeout-bounded
**subprocess**, so a runaway generation cannot hang the host.

## Lessons

- **Windows + LLM-CLI subprocess = force UTF-8.** This single class of bug (encoding,
  detached background, locale) accounts for most of the lost time; treat them as a
  checklist before any new harness command.
- **Deliverable paths are sacred.** Any new diagnostic/snapshot writer gets a `_`-prefixed,
  gitignored path — assume two constants secretly resolve to the same directory until
  proven otherwise.
- **Run the real loop.** Every gotcha here (and the four MVP bugs) was invisible to a green
  unit suite and only appeared when the actual end-to-end run executed — which is the
  project's own build-and-verify doctrine applied to its tooling.
- **Mutant materialization is unsafe without a swept scope.** `scoped_tempdir` +
  `rmtree_robust` is the only cleanup that survives Windows read-only mutant files; a
  per-iteration `ignore_errors=True` rmtree is a silent no-op on them. Every
  mutation/CEGIS entrypoint gets the wrapper — and the check is mechanical: the
  `%TEMP%` `mutant_*` count must be unchanged before vs. after a run.
- **Subprocess differentials: measure before trusting, not after.** Three independent
  correctness bugs (startup-charged-as-timeout, respawn re-harvest, uncached pool) were
  each invisible to a quick local test and only named by running a reference-vs-itself
  check (`k=16` instead of `0`). For any new subprocess mode: run it against a known-correct
  reference first and verify `k≈0` before treating the mode as valid.

## Related

- [Four MVP Bugs Found Only by Running](mvp-bugs-found-by-running.md) — the full defect catalogue (gotcha #4).
- [v3 Verdicts Hold Under Adversarial Re-Check](v3-verdicts-hold-adversarial.md) — source of gotcha #5 (ORDER BY) and the `new_ces` artifact.
- [v3 Claim-2 (RSI Real) Flat/Negative](v3-claim2-flat-null.md) — where the `new_ces` cosmetic bug lives.
- [Reference Generator (zero-LLM twin)](../components/reference-generator.md) — the `claude -p` subprocess driver (gotcha #1).
- [Experiment Harnesses (MVP–v4)](../components/experiment-harnesses.md) — `experiment.py` and the deliverable-path constants (gotcha #3) and background-run launching (gotcha #2).
- [Execution Grounding](../concepts/execution-grounding.md) — the "run it to find the bug" thesis these gotchas illustrate.
- [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md) — `materialize_mutant()` → `tempfile.mkdtemp(prefix="mutant_")` (gotcha #6).
- [Core Types + Machine Safety](../components/core-types.md) — `scoped_tempdir` / `rmtree_robust`, the run-scoped tempdir discipline gotcha #6 enforces.
- [Calibrated Verdict](../components/calibrated-verdict.md) — `_phi_stream_timeout` + `_collect_pool`, the subprocess differential gotcha #7 concerns.
- [v5 No-Timeout Limit on Open-Ended D](v5-no-timeout-open-ended-d.md) — the v5 limitation that motivated gotcha #7.

## Sources

- `C:/Users/Admin/.claude/projects/.../memory/windows-subprocess-utf8.md` — gotcha #1 (cp1252 decode, fix `encoding="utf-8", errors="replace"`).
- `C:/Users/Admin/.claude/projects/.../memory/harness-background-nohup-gotcha.md` — gotcha #2 (detached background tracking).
- `C:/Users/Admin/.claude/projects/.../memory/verifier-deliverable-path-hygiene.md` — gotcha #3 (`_RUNS_DIR` / `_M_RUNS_DIR` collision, fix @0104d73).
- `runs/REPORT.md` — gotcha #4 (the four defects found only by running) and gotcha #1's MVP commit (`c71d866`).
- `runs/v3/REPORT.md` — gotcha #5 (ORDER BY canonicalization weakness; `new_ces` artifact).
- `verifier/mutation.py` (`materialize_mutant`) + `verifier/_tmpscope.py` (`scoped_tempdir`, `rmtree_robust`, the 893-dir note) + `verifier/experiment.py` (`self_test()` `_c10`), fixed @`6a82a6e` (merged to `master` @`f2524c2`) — gotcha #6 (the `mutant_*` `%TEMP%` leak and its scoped-tempdir fix).
- `C:/Users/Admin/.claude/projects/.../memory/verifier-scoped-tempdir-machine-safety.md` — gotcha #6 (the machine-safety invariant: every mutant-materializing entrypoint runs under `scoped_tempdir`).
- `verifier/verdict.py:_phi_stream_timeout` + `verifier/search.py:_collect_pool`, commit `0bef8e4` — gotcha #7 (kill-on-timeout subprocess differential: READY handshake, tempfile harvest, cached pool).
- `C:/Users/Admin/.claude/projects/.../memory/v6-timeout-executor-lessons.md` — gotcha #7 (the three measured fixes and the ≈13 s / ≈111 s harvest timings).
