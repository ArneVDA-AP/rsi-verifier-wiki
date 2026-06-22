---
title: "v3 Root Cause: The Verifier Is Passive"
tags: [v3, root-cause, passive-accumulation, active-search, rsi, finding]
---

# v3 Root Cause: The Verifier Is Passive

**Component:** [Counterexample Accumulator](../components/counterexample-accumulator.md) · [Active Discovery Search](../components/active-discovery-search.md)
**Severity:** Insight (the single diagnosis that unifies both v3 negatives and sets the v4 direction)

!!! note "Low-N caveat"
    This root cause is inferred from **two v3 negatives on one task (mini_sql), one model
    (Haiku-4.5)** — Claim-1 (N=12) and Claim-2 (5 cycles, 100 mutants). It is a
    well-supported *diagnosis*, but it rests on **directional, not robust** measurements.

## What happened

Both of v3's pre-registered falsifiable claims came back negative on mini_sql:

- [**Claim-1 (depth > breadth) = NULL**](v3-claim1-null.md) — mean Δ +0.067, CI
  [−0.006, +0.139], p = 0.160.
- [**Claim-2 (RSI real) = NEGATIVE/flat**](v3-claim2-flat-null.md) — mutation score stuck
  at 0.81 across all 5 cycles; banked CEs added 0 marginal kills.

Rather than treat these as two separate dead ends, the v3 post-mortem found a **single
shared cause** behind both (`runs/v3/REPORT.md`):

> **The verifier is passive** — it banks the counterexamples that *fall out of* generator
> failures rather than *actively hunting* the hard region.

## Root cause

Trace each negative back to passivity:

- **Depth wins only where passive CEs happen to localize the residual error.** When the
  candidate's remaining mistakes coincide with the CEs the generator coughed up, depth
  recovers (the +0.27 wins, trials 10–11). When they don't — or when best-of-K already
  saturates — depth has nothing to bite on, so Claim-1 averages to non-significance.
- **RSI stays flat because the passive CEs don't target the survivors.** The
  [Gate-0 diagnostic](v3-survivor-diagnostic.md) showed 8 of 19 survivors are *coverable*
  (a directed input kills them) yet passive accumulation never aimed at them; the other 11
  are equivalent and unkillable by anything. So the accumulated check-set adds 0 kills.

The classic CEGIS formulation assumes the verifier **actively discovers** corner cases.
The MVP–v3 builds in practice only **replayed banked CEs** — passive. That gap is the root
cause ([Passive vs Active Search](../concepts/passive-vs-active-search.md),
[CEGIS](../concepts/cegis.md)).

## Resolution / workaround

Both negatives point at the **same fix**: *make the verifier actively search the
uncovered/hard region.* This is the v4 mandate:

1. **PRIMARY — active mutation-directed counterexample search.** Generalize
   `verifier/search.py:discover()` to bias input search toward each surviving mutant's
   source site; measure held-out mutation-score lift, **directed vs passive**. The 8
   coverable survivors prove there is a real target.
2. **Equivalent-mutant filtering** — clean the denominator (true score 0.91, not 0.81).
3. **Adopt a documented headroom benchmark** — mini_sql offers only ~8 coverable targets;
   EvalPlus / BIRD give more survivors and real headroom
   ([Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md),
   [EvalPlus over BIRD](../decisions/evalplus-over-bird.md)).

!!! warning "Adopted — result pending"
    "Active search fixes the passive verifier" is the **v4 hypothesis**, not a result. The
    decisive directed-vs-passive A/B is so far a [smoke run, NULL](v4-ab-smoke-null.md).
    Flat/negative remains a possible outcome.

## Lessons

- **A negative that names its own remedy is the productive kind.** v3 built a validated
  instrument, returned honest verdicts, *and* localized the cause to one fixable property
  (passivity) — which is what makes the v4 go/no-go a **GO (conditional, redirected)**,
  not a stop.
- **One root cause beats two excuses.** Resisting the urge to explain Claim-1 and Claim-2
  separately surfaced the deeper structural fact (the verifier never hunts) that a
  per-claim post-mortem would have missed.
- The cause is *architectural*, not a tuning knob — it is corrected by adding a new
  mechanism (active discovery), not by nudging constants.

## Related

- [Passive vs Active Search](../concepts/passive-vs-active-search.md) — the distinction this finding named as the root cause.
- [CEGIS](../concepts/cegis.md) — classic CEGIS assumes active discovery; MVP–v3 did not.
- [RSI on the Verifier](../concepts/rsi-on-the-verifier.md) — the self-improvement this passivity stalls.
- [v3 Claim-1 (Depth>Breadth) Null](v3-claim1-null.md) · [v3 Claim-2 (RSI Real) Flat/Negative](v3-claim2-flat-null.md) — the two negatives this unifies.
- [v3 Gate-0 Survivor Diagnostic](v3-survivor-diagnostic.md) — the evidence (8 coverable, 11 equivalent).
- [v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md) · [Refuted v4 Angles](../decisions/refuted-v4-angles.md) — the redirect this sets up (and the angles vetting refuted).
- [Active Discovery Search](../components/active-discovery-search.md) — the v4 implementation of the fix.

## Sources

- `runs/v3/REPORT.md` — the "Root cause (unifying both negatives)" section: *the verifier is passive.*
