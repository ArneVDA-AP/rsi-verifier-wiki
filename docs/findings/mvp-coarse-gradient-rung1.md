---
title: "MVP Falsify Stalls at Coarse Rung-1"
tags: [falsify, rung-1, gradient, gradient-granularity, coarse-signal, m0, finding]
---

# MVP Falsify Stalls at Coarse Rung-1

**Component:** [Falsifier (multi-rung)](../components/falsifier.md)
**Severity:** Insight

The single most consequential MVP finding for the project's research thesis: when a candidate
fails the frozen oracle, the MVP `falsify` **stops at rung 1** and returns a coarse
"suite failed" summary — never a concrete failing input. The refiner is therefore handed a
gradient with **no descent direction**, and this is what stalled gate 2 (M0) and confounded
gate 3.

## What happened (the numbers)

In the M0 proof-of-life run, the loop was demonstrably **live** — a real counterexample drove
the candidate from **23/26 → 24/26** acceptance tests across two rounds (`runs/results.json`,
`gate2_m0`) — but it did not fully close, so M0 is a **FAIL (honest)**. Every falsification it
returned looked like this:

```
rung_used: 1
counterexample: { input: null, schema: null, on_error: null,
                  property_broken: "oracle:suite",
                  diagnosis: "Frozen acceptance suite failed: 23/26 passed
                              (pass_rate=0.885, edge_rate=0.929)..." }
```

`input: null`, `rung: 1`. The same pattern recurs across gate 3's verify-refine arm: in the
`arm_b_cegis_history` for trials 1–3, **every round is `rung_used: 1`** with `coverage: 0.0`
and an identical suite-level diagnosis — the refiner re-receives "23/26 passed" three rounds
in a row and gets nowhere. Only in trials 4 and 5 does a round ever reach `rung_used: 3` or
`5` (a concrete differential input), and those are the only trials where the gate held that
trial.

## Root cause

The MVP rung order ([1 → 5 → 3](../decisions/falsify-rung-order.md)) **gates the concrete
input-level rung behind passing the frozen suite**. If the oracle (rung 1) fails, `falsify`
returns immediately with the suite summary and **never runs the differential property rung**
(rung 3) that would Hypothesis-shrink a minimal failing input. So precisely when the candidate
is wrong — the moment a localized gradient would help most — the loop only ever sees
suite-level pass/fail.

The information-theoretic reason this matters (research, `docs/superpowers/research/
2026-06-20-findings-interpretation.md`, citing Jha 2010 oracle-guided synthesis): a
**distinguishing input guarantees ≥1 candidate eliminated**, whereas an arbitrary/suite-level
signal **guarantees nothing** — which explains undirected or even regressing refinement under
the coarse signal. This is the project's strongest result and a genuine literature **GAP**:
no prior work isolates *execution-grounded-but-coarse signal granularity* (suite-level
pass/fail vs minimal failing input) **within one oracle, source held fixed**.

## Resolution / workaround

This finding *is* the iteration-2 mandate. The research interpretation's first plan change:
**re-architect `falsify` so the input-level differential rung can fire on ANY candidate, not
only after the rung-1 oracle pass.** That became the v2 [Re-architect the Input-Level Rung
(v2)](../decisions/rearchitect-falsify-input-rung.md) decision and the `gradient_mode` dial
described under [Counterexample Gradient Granularity](../concepts/gradient-granularity.md).

The coarse-vs-minimal A/B that this finding motivated is an experimental probe of the
**convergence-efficiency** question that CEGIS theory (Jha-Seshia 2014) proves is *open* —
see [Granularity → Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md).

## Lessons

- **Coarse and localized are different gradients.** A suite-level "N/M failed" is not a usable
  descent direction; a shrunk failing input is. The MVP only iterated well in the two trials
  where it reached rung 3/5.
- **The rung that helps most is gated when it is needed most.** Stopping at rung 1 on
  oracle-fail starves the refiner of exactly the signal that drives convergence.
- **This conditioned the whole bet.** The MVP tested depth-vs-breadth with a coarse gradient,
  i.e. [outside its validity region](mvp-depth-outside-validity.md) — depth pays off *only*
  when the falsifier returns a localized gradient.

!!! note "Low-N caveat"
    First-measurement, low-N result: N=5 trials, one task (`csvnorm`), one model (Haiku-4.5).
    Directional, not robust.

## Related

- [Concept: Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Concept: Granularity → Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md) · [Concept: Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md) · [Concept: CEGIS](../concepts/cegis.md)
- [Component: Falsifier (multi-rung)](../components/falsifier.md) · [Component: Property / Differential Checks](../components/property-differential.md) · [Component: CEGIS Loop](../components/cegis-loop.md)
- [Decision: Falsifier Rung Order (1-5-3)](../decisions/falsify-rung-order.md) · [Decision: Re-architect the Input-Level Rung (v2)](../decisions/rearchitect-falsify-input-rung.md)
- [Finding: MVP Depth Tested Outside Validity](mvp-depth-outside-validity.md) — the second confounder that, together with this one, put the bet outside its validity region.
