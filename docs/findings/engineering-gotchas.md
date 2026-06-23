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

## Related

- [Four MVP Bugs Found Only by Running](mvp-bugs-found-by-running.md) — the full defect catalogue (gotcha #4).
- [v3 Verdicts Hold Under Adversarial Re-Check](v3-verdicts-hold-adversarial.md) — source of gotcha #5 (ORDER BY) and the `new_ces` artifact.
- [v3 Claim-2 (RSI Real) Flat/Negative](v3-claim2-flat-null.md) — where the `new_ces` cosmetic bug lives.
- [Reference Generator (zero-LLM twin)](../components/reference-generator.md) — the `claude -p` subprocess driver (gotcha #1).
- [Experiment Harnesses (MVP–v4)](../components/experiment-harnesses.md) — `experiment.py` and the deliverable-path constants (gotcha #3) and background-run launching (gotcha #2).
- [Execution Grounding](../concepts/execution-grounding.md) — the "run it to find the bug" thesis these gotchas illustrate.
- [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md) — `materialize_mutant()` → `tempfile.mkdtemp(prefix="mutant_")` (gotcha #6).
- [Core Types + Machine Safety](../components/core-types.md) — `scoped_tempdir` / `rmtree_robust`, the run-scoped tempdir discipline gotcha #6 enforces.

## Sources

- `C:/Users/Admin/.claude/projects/.../memory/windows-subprocess-utf8.md` — gotcha #1 (cp1252 decode, fix `encoding="utf-8", errors="replace"`).
- `C:/Users/Admin/.claude/projects/.../memory/harness-background-nohup-gotcha.md` — gotcha #2 (detached background tracking).
- `C:/Users/Admin/.claude/projects/.../memory/verifier-deliverable-path-hygiene.md` — gotcha #3 (`_RUNS_DIR` / `_M_RUNS_DIR` collision, fix @0104d73).
- `runs/REPORT.md` — gotcha #4 (the four defects found only by running) and gotcha #1's MVP commit (`c71d866`).
- `runs/v3/REPORT.md` — gotcha #5 (ORDER BY canonicalization weakness; `new_ces` artifact).
- `verifier/mutation.py` (`materialize_mutant`) + `verifier/_tmpscope.py` (`scoped_tempdir`, `rmtree_robust`, the 893-dir note) + `verifier/experiment.py` (`self_test()` `_c10`), fixed @`6a82a6e` (merged to `master` @`f2524c2`) — gotcha #6 (the `mutant_*` `%TEMP%` leak and its scoped-tempdir fix).
- `C:/Users/Admin/.claude/projects/.../memory/verifier-scoped-tempdir-machine-safety.md` — gotcha #6 (the machine-safety invariant: every mutant-materializing entrypoint runs under `scoped_tempdir`).
