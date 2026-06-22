---
title: "Counterexample Accumulation"
tags: [counterexample-accumulation, cegis, accumulator, rsi, concept]
---

# Counterexample Accumulation

**Counterexample accumulation** is the core of CEGIS and mechanism #1 of RSI on the
verifier: every input on which a candidate is caught being wrong becomes a **permanent
check**. The bank only grows, so the verifier strengthens *monotonically* — a failure
found once can never be silently re-passed. This is the one self-improvement mechanism the
spec rates as fully grounded ("execution — honest").

## How it applies here

The spec (`uploads/rsi-verifier-final-spec.md` §3) lists accumulation as rung 5 of the
[independence ladder](independence-ladder.md): the "*Accumulator:* counterexample database
(permanent banked failures)." In the CEGIS loop (spec §4), each round that finds a
counterexample calls `accumulate(f.counterexample)` — "bank it permanently → verifier is
now stronger forever" — and the next candidate is refined conditioned on that
counterexample plus its diagnosis.

The implementation is `verifier/accumulator.py`:

- **Store:** `runs/_accumulated/<store_key>.jsonl`, one JSON counterexample per line.
  `store_key` is the bank namespace (one bank per task / experiment arm).
- **`add(store_key, ce)` is append-only and deduplicated.** It returns `True` only when a
  genuinely new counterexample was written; an input already banked returns `False` with
  no write. The dedup key (`_identity`) is a stable SHA-256 of the counterexample's
  *serialized input* — task-agnostic, so the same input is banked once regardless of which
  task shape produced it. The docstring states the invariant directly: "Monotonic: only
  appends, never rewrites or removes."
- **`replay(...)` is rung 5 in the falsifier.** It re-runs every banked counterexample
  against the candidate and the trusted reference and returns the first one where the
  candidate **still disagrees** with the reference. This is what makes a banked failure a
  permanent check rather than a one-time observation.
- **`ce_holds(...)` / `_disagree(...)`** decide whether a counterexample is *still
  discriminating*: a counterexample "holds" iff the candidate's outcome differs from the
  reference's. Two candidates that both raise the same exception type, or both fail to
  import, are treated as agreement (no discriminating signal).

Because two same-named candidate packages cannot coexist in one interpreter, each
candidate/reference run executes in a **fresh subprocess** (`_run_one` → `_RUNNER`),
importing the candidate package from its source dir and calling the task's entry point.
The runner handles three input shapes — `csvnorm`, `evalplus` (factory-based, calls the
entry-point function directly with no importable task module), and a `generic` fallback.

## Key distinctions

- **Replay vs. fresh search.** Accumulation does *not* search for new failures — that is
  the property differential (rung 3) and active discovery (rung 4). Accumulation only
  *re-checks* the already-banked failures. Its leverage is permanence: a counterexample
  banked in run N is still enforced in run N+100.
- **Monotone strength, not monotone score.** Banking a counterexample can only *add*
  discriminating power; it never removes a check. The verifier's *measured* strength
  ([mutation score](mutation-score-fitness.md)) is supposed to rise as the bank grows —
  but the MVP found that held-out trajectory flat (see below), which is a result about
  this task, not a violation of the monotonicity.
- **Bank ≠ oracle.** The bank is subordinate to the
  [frozen-oracle anchor](frozen-oracle-anchor.md): the oracle (rung 1) is consulted before
  replay (rung 5), and banked counterexamples are reference-relative, not authored ground
  truth.

## Gotchas / findings

!!! note "Low-N caveat"
    The quantitative findings referenced below are first-measurement, low-N (MVP N=5,
    v2 N=4, v3 N=12, v4 smoke N=2), 1–2 tasks, one model (Haiku-4.5) — **directional,
    not robust.**

- The MVP held-out mutation trajectory was **flat** as counterexamples accumulated — the
  textbook "no-new-information" saturation signature for this task. See
  [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md).
- v2 convergence was **degenerate (0/0)** — the refine loop terminated before the
  accumulator could demonstrate iteration savings. See
  [v2 Convergence Degenerate (0/0)](../findings/v2-convergence-degenerate.md).
- The diagnosed root cause of the flat trajectory: passive accumulation alone does not
  surface *new* behavior, which motivated the v4 pivot to active search. See
  [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md).

## Where it appears in the stack

- [Counterexample Accumulator](../components/counterexample-accumulator.md) — the
  implementation.
- [Falsifier (multi-rung)](../components/falsifier.md) — calls `replay` as rung 5.
- [CEGIS Loop (verify_refine)](../components/cegis-loop.md) — banks each round's
  counterexample.

## Related concepts

- [CEGIS](cegis.md)
- [RSI on the Verifier](rsi-on-the-verifier.md)
- [Independence Ladder](independence-ladder.md)
- [Frozen-Oracle Anchor](frozen-oracle-anchor.md)
- [Passive vs Active Search](passive-vs-active-search.md)
- [RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md)

## Sources

- `uploads/rsi-verifier-final-spec.md` §3 (mechanism 1, "execution — honest"), §4 (rung 5;
  `accumulate(...)` in the CEGIS loop).
- `verifier/accumulator.py` (`add` append-only + dedup, `replay` rung-5 re-check,
  `ce_holds`/`_disagree` discrimination semantics, JSONL store, subprocess isolation,
  csvnorm/evalplus/generic input shapes).
