---
title: "v5 No-Timeout Limit on Open-Ended D"
tags: [v5, csvnorm, timeout, machine-safety, limitation, finding]
---

# v5 No-Timeout Limit on Open-Ended D

**Component:** [Calibrated Verdict](../components/calibrated-verdict.md) · [Experiment Harnesses](../components/experiment-harnesses.md)
**Severity:** Limitation (resolved in v6)

!!! success "Resolved in v6"
    The v5 no-timeout limitation is **fixed** in v6 (`build/v6`, commit `0bef8e4`). The
    differential now runs through `_phi_stream_timeout` — a killable worker subprocess; a
    per-input timeout counts as a violation ("timeout = violation"), so a looping mutant
    no longer hangs the harness. The three engineering fixes that made this work (READY
    handshake, single tempfile harvest, cached `_collect_pool`) are documented in the
    kill-on-timeout entry in
    [Engineering Gotchas](engineering-gotchas.md). The csvnorm open-ended-`D` witness
    run completed in v6; results are in
    [v6 csvnorm Witness — Brier on Open-Ended D](v6-csvnorm-witness-brier.md).

!!! warning "A hang, surfaced and documented — not papered over (historical v5 account below)"
    The open-ended-`D` run did not complete: a pathological mutant infinite-loops the in-process
    differential, and there is no per-call timeout. Caught by a stall watchdog and killed; the
    fix is a v6 hardening.

## What happened

The open-ended-`D` run (csvnorm) is where Statistical Model Checking is *genuinely necessary*: the input space is effectively infinite, so exact `theta*` is impossible (only a large i.i.d. estimate), and AUC is **not** ceilinged the way the finite EvalPlus pool is — making it the clean witness for the [smoothness-rise question left NULL on EvalPlus](v5-calibrated-verdict-breaks-wall.md).

It did **not** complete. A pathological csvnorm mutant infinite-loops the **in-process** differential `phi(x)`, and the v5 harness has **no per-call timeout**. The run was detected as stalled (no temp-dir/file progress for >180 s; the process had been alive ~9 minutes), killed, and its run-scoped temp dir swept.

## Root cause

The differential evaluates candidate code **in-process** for speed. That is safe for the bounded, finite, non-looping EvalPlus pool, but unsafe for open-ended `D` with loop-prone mutants: an untrusted candidate can loop or hang, and an in-process call has no kill-switch. This is the same class of issue as the [machine-safety gotchas](engineering-gotchas.md) (temp-dir leaks) — untrusted execution needs hard bounds.

## Resolution / workaround

**v6 hardening:** route the differential through a **timeout-bounded subprocess** — the harness already has this pattern in `accumulator._run_one` and the oracle's 120 s subprocess — counting a timeout as a violation (a candidate that hangs disagrees with a reference that returns). Until then, the open-ended-`D` witness is deferred and v5's budget-response evidence rests on the Brier curve and the hardest EvalPlus task (Mbpp/771).

## Lessons

- **Untrusted-candidate execution needs a kill-switch.** In-process execution is a speed optimization valid only for bounded, non-looping inputs; an execution-grounded verifier facing arbitrary candidates must sandbox with a timeout.
- **Document a hang as a finding.** Instrumenting the stall (no-progress watchdog) named the cause precisely instead of leaving a mysterious failed run.
- **A finite pool can hide a limitation.** EvalPlus never exercised this because its inputs are bounded; only open-ended `D` exposed it — a reason the open-ended witness matters.

## Related

- Components: [Calibrated Verdict](../components/calibrated-verdict.md) · [Experiment Harnesses](../components/experiment-harnesses.md) · [Oracle Harness](../components/oracle-harness.md)
- Concepts: [Execution Grounding](../concepts/execution-grounding.md) · [Formally-Checkable Scope Boundary](../concepts/formally-checkable-scope-boundary.md)
- Findings: [v5 Calibrated Verdict Breaks the Flat-Aggregate Wall](v5-calibrated-verdict-breaks-wall.md) · [Engineering Gotchas](engineering-gotchas.md)
- Decisions: [v5: Calibrated Non-Binary Verdict (SMC)](../decisions/v5-calibrated-verdict.md)

## Sources

- `runs/v5/REPORT.md` §5 — the open-ended-`D` attempt and the no-timeout limitation.
