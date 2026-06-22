---
title: "v3: Prove the Claims"
tags: [v3, depth-vs-breadth, rsi, mini-sql, pre-registration, decision]
---

# v3: Prove the Claims

**Status:** Implemented (both claims returned negative/null — see Consequences)
**Date/version:** v3 · 2026-06-20 · branch `build/v3` · git `433da46`

## Context

The spec (`uploads/rsi-verifier-final-spec.md` §7) defines "a verification system that
does what we intend" as **two falsifiable claims**, and at the start of v3 *neither was
proven*:

1. **Depth beats breadth** — verify-refine *with counterexample accumulation* beats
   single-shot best-of-K generate-then-select, at **equal generator budget**, on edge-case
   pass-rate. (Proves the verifier is the quality lever.)
2. **RSI is real** — the self-improved check-set (frozen oracle + accumulated
   counterexamples + properties) achieves a **higher mutation score** than the frozen oracle
   alone, *and the score rises as counterexamples accumulate*. (Proves the verifier
   strengthened itself, execution-grounded.)

The MVP had tested #1 **outside its validity region** (csvnorm was near-ceiling, no
headroom) and #2 came out **flat** (no-new-info saturation). v2 built a valid granularity
instrument but got a weak, inconclusive signal and **deferred both claims**. The machine
was real and worked — what was missing was the *proof that it does its job*.

## Options

| Option | Approach | Why kept / rejected |
|---|---|---|
| **Prove/refute both claims on `mini_sql`, pre-registered & paired** (chosen) | Build a mutatable pure-Python SQL evaluator validated 100% vs sqlite, run paired N≥12 Claim-1 + a fixed-mutant Claim-2 trajectory | `mini_sql` was the one task with *measured* Haiku headroom (best-of-K edge ~0.73–0.81); SQL 3-valued logic is genuinely hard. Pre-registration makes a null/negative a *real, shippable finding*. |
| Keep iterating on csvnorm | reuse the MVP target | **Rejected** — csvnorm saturates best-of-K; the claims are untestable there (the MVP's own lesson). |
| Build the watchdog/continuous layer | jump to the north-star | **Rejected & deferred** — the watchdog layer rests on these two claims holding; proving them first is the honest foundation (see [Watchdog Layer Deferred to v5+](watchdog-layer-deferred.md)). |

## Decision

Make v3's goal **prove (or cleanly refute) the two spec claims in a valid region** —
the spec's literal "done." Concretely:

- Build a **mutatable pure-Python SQL evaluator** (`task/mini_sql_py_reference/`),
  cross-validated to match sqlite, used as the AST-mutation target —
  **sqlite3 stays the frozen oracle anchor (ground truth)**; fix the evaluator, never the
  oracle (see [mini_sql_py Re-enables Mutation](mini-sql-py-reenable-mutation.md)).
- **Pre-register the decision rules** for both claims before running: Claim 1 →
  `mean Δ>0 ∧ bootstrap-CI-lo>0 ∧ Wilcoxon p<0.05`; Claim 2 → `score_rsi > score_oracle`
  ∧ a non-decreasing trajectory. NULL / NEGATIVE / PLATEAU are valid, reportable outcomes.
- Score Claim 1 on **edge-rate-at-equal-budget** (K=M), a metric that is well-defined
  regardless of convergence — dodging v2's degenerate 0/0.
- Run it through the doctrine: subagent-driven build, per-task review, **re-run every gate
  personally** (csvnorm byte-identical regression after the mutation-engine refactor), and a
  final adversarial verdict re-check.

## Consequences

**Both claims came back negative/null** — a real, productive result
(`runs/v3/REPORT.md`, N=12 paired):

- **Claim 1 (depth>breadth): NULL.** mean Δ = +0.067, Wilcoxon p=0.160, bootstrap CI
  [−0.006, +0.139]. Depth is a *directional tendency*, not a clean conditional — best-of-K
  ceiling-ties (4/12) dilute the average. See [v3 Claim-1 Null](../findings/v3-claim1-null.md).
- **Claim 2 (RSI is real): NEGATIVE (flat).** Mutation score stuck at **0.81** across all
  5 cycles; the 20 banked CEs deduplicated to ~8 unique and added **zero** extra kills. See
  [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md).
- A **Gate-0 survivor diagnostic** explained *why*: of 19 survivors, **8 are coverable**
  (killable but missed by passive accumulation) and **11 are likely-equivalent** (a genuine
  ceiling; true score excluding them is 81/89 = 0.91). See
  [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md).
- **Root cause (unifying both):** the verifier is **passive** — it banks CEs that fall out
  of generation rather than hunting the hard region
  ([v3 Root Cause: Passive](../findings/v3-root-cause-passive.md)). This directly set the
  v4 direction ([v4: Pivot to Active Search](pivot-to-active-search-v4.md)).
- An independent adversarial re-check **reproduced the load-bearing facts** and confirmed
  all three verdicts hold ([v3 Verdicts Hold Under Adversarial Re-Check](../findings/v3-verdicts-hold-adversarial.md)).

The negatives are partly task-bound (mini_sql's ceiling + equivalent-mutant floor), which
fed the v4 decision to [adopt a documented headroom benchmark](adopt-documented-benchmark.md).

!!! note "Low-N caveat"
    v3 results are first measurements at **N=12 paired**, one task (mini_sql), one model
    (Haiku-4.5) — directional, not robust. Honest negatives, pre-registered and
    adversarially re-checked.

## Sources

- `docs/superpowers/specs/2026-06-20-v3-prove-the-claims-design.md` — the v3 design spec
  (two claims, metrics, pre-registered rules, sequence).
- `runs/v3/REPORT.md` — the verified results (NULL + flat-NEGATIVE verdicts, Gate-0, root
  cause, adversarial re-check).
- `uploads/rsi-verifier-final-spec.md` §7 — the two-claim definition of "done."

## Related

- Decision: [Two Falsifiable Success Criteria](two-falsifiable-success-criteria.md) · [mini_sql_py Re-enables Mutation](mini-sql-py-reenable-mutation.md) · [v4: Pivot to Active Search](pivot-to-active-search-v4.md) · [Adopt a Documented Benchmark](adopt-documented-benchmark.md)
- Concept: [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md) · [RSI on the Verifier](../concepts/rsi-on-the-verifier.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md)
- Component: [Experiment Harnesses (MVP–v4)](../components/experiment-harnesses.md) · [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md)
- Finding: [v3 Claim-1 Null](../findings/v3-claim1-null.md) · [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md) · [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md) · [v3 Root Cause: Passive](../findings/v3-root-cause-passive.md) · [v3 Verdicts Hold Under Adversarial Re-Check](../findings/v3-verdicts-hold-adversarial.md)
