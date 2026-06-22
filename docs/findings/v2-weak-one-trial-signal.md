---
title: "v2 Signal Weak / One-Trial-Deep"
tags: [v2, gradient-granularity, weak-signal, mini-sql, paired-test, ambiguous-trial, finding]
---

# v2 Signal Weak / One-Trial-Deep

**Component:** [Falsifier (multi-rung)](../components/falsifier.md) · [CEGIS Loop](../components/cegis-loop.md) · [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md)
**Severity:** Result

The v2 granularity A/B returned a **weak, directional positive** — refining against a concrete
minimal failing input beat refining against a coarse suite-level summary on final quality
(0.80 vs 0.62, Δ **+0.18**). But the advantage is **carried by a single trial**, one of the
four trials actually favored *coarse*, and the dominant trial is mechanistically **ambiguous**.
This is a signal worth powering up, not a result to cite.

## What happened (the numbers)

mini_sql, M=4, N=4 (`runs/v2/results.json`, `runs/v2/REPORT.md`). Per-trial final
edge-pass-rate (init → coarse / minimal):

| trial | init edge | coarse | minimal | who wins |
|---|---|---|---|---|
| 1 | 0.733 | 1.00 | 1.00 | tie (both fully recover) |
| 2 | 0.333 | 0.60 | 0.60 | tie |
| 3 | 0.667 | 0.867 | 0.80 | **coarse** (slightly) |
| 4 | 0.000 | 0.00 | 0.80 | **minimal** (large) |

Aggregate: coarse 0.6167, minimal 0.8000, Δ **+0.1833**
(`edge_delta_minimal_minus_coarse: 0.1833`). So **2/4 trials tied, 1/4 favored coarse, and the
entire aggregate advantage comes from trial 4** alone (init 0.0 → coarse 0.0, minimal 0.80).

## Root cause — why the signal is thin

1. **One-trial-deep.** Strip trial 4 and the arms are a wash (two ties, one slight coarse win).
   The headline Δ is not a stable effect across trials; it is one trial's split scaled up by a
   small N.
2. **Trial 4 is mechanistically ambiguous.** `init_edge: 0.0` means the initial candidate
   **did not even import**. On a non-importing candidate, the change-b localizer returns the
   **import sentinel**, so **both arms get the same suite-level signal in round 1**. Trial 4's
   divergence could therefore be the gradient effect (concrete > suite once the code imports)
   **or** plain refine-LLM stochasticity acting on a shared round-1 signal — and the run **did
   not persist per-round history**, so the two cannot be told apart.
3. **Candidate quality is noisy.** One generated candidate shipped `print("DEBUG…")`
   statements — cosmetic (scoring is return-value-based, so not a confound), but a marker of
   generation variance that adds noise around any small effect.

The honest summary stands in `results.json`: *"minimal > coarse on FINAL EDGE-PASS-RATE proxy
(delta +0.18); WEAK — N=4, advantage carried by 1/4 trials."*

## Resolution / workaround

The v2 deliverable is the **valid instrument**, not the effect size. Both arms run the
*identical* localizing falsify (equal verifier compute), bank the *same* counterexamples, and
start from a *deep-copied identical* candidate (paired same-start) — they differ **only** in
whether `refine` sees the concrete input or the suite summary. The arms demonstrably diverged
(2/4), so `gradient_mode` is real, not a no-op.

The v3 go/no-go (`runs/v2/REPORT.md`) is therefore **GO — conditional**, and it powers the
probe up: N ≥ 12, raise M or use τ-convergence, **persist per-round histories** (resolves the
trial-4 ambiguity), and report a **paired statistic** rather than a mean of means. That run is
[v3 Claim-1 Null](v3-claim1-null.md).

## Lessons

- **A mean can be one outlier wearing a suit.** Always read the per-trial table: here the +0.18
  is a single trial, with another trial pointing the other way.
- **Persist per-round history when the mechanism is the question.** Without it, trial 4 cannot
  be attributed to the gradient vs LLM noise — a logging gap turned the best evidence into an
  ambiguous one.
- **A valid instrument + a thin signal = power it up, do not publish.** v2 correctly refused to
  claim the open question resolved on N=4.

!!! note "Low-N caveat"
    First-measurement, low-N result: v2 N=4 trials, one task (mini_sql), one model (Haiku-4.5),
    effect carried by a single trial. Directional, not robust.

## Related

- [Concept: Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Concept: Granularity → Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md) · [Concept: Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md) · [Concept: CEGIS](../concepts/cegis.md)
- [Component: Falsifier (multi-rung)](../components/falsifier.md) · [Component: CEGIS Loop](../components/cegis-loop.md) · [Component: Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md) · [Component: Property / Differential Checks](../components/property-differential.md)
- [Finding: v2 Convergence Degenerate (0/0)](v2-convergence-degenerate.md) — the companion caveat: the literal efficiency question stayed unmeasured.
- [Finding: v3 Claim-1 (Depth>Breadth) Null](v3-claim1-null.md) — the powered-up re-run.
- [Decision: Re-architect the Input-Level Rung (v2)](../decisions/rearchitect-falsify-input-rung.md) · [Decision: mini_sql Escalation](../decisions/mini-sql-escalation.md)
