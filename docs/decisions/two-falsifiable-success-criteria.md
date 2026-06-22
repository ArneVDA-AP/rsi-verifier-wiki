---
title: "Two Falsifiable Success Criteria"
tags: [success-criteria, depth-vs-breadth, mutation-testing, edge-rate, decision]
---

# Two Falsifiable Success Criteria

**Status:** Fixed
**Date/version:** Spec §7 (final build spec); the pre-registered bar for the first
build (csvnorm) and every iteration after.

## Context

The project commits up front to **falsifiable** success — two specific claims,
measured in the project's own harness, each of which can come back *false* and be
reported as a real result (`uploads/rsi-verifier-final-spec.md` §7). This is the
honesty spine of the whole effort: the criteria are pre-registered, so a null is a
finding rather than an embarrassment.

The two claims map onto the two things the design asserts: that the verifier is the
*quality lever* (depth beats breadth), and that the verifier *strengthens itself*
(RSI is real, grounded in execution).

## Options

| Option | Description | Why kept / rejected |
|---|---|---|
| **Two pre-registered falsifiable claims** (chosen) | (1) depth > breadth on `edge_rate` at equal budget; (2) self-improved check set's mutation score > static suite's | Each is measurable, each can fail informatively; both isolate a single design assertion. |
| Vague "the verifier helps" target | qualitative improvement | **Rejected.** Not falsifiable; can be spun either way and never killed. |
| Quality-only target (claim 1 alone) | depth beats breadth | **Rejected as incomplete.** Confirms the lever but not that RSI added discriminative power — claim 2 is what tests self-improvement. |

## Decision

Success is **two falsifiable claims**, measured in the project's own harness:

1. **Depth beats breadth.** Verify-refine *with counterexample accumulation* beats
   single-shot generate-then-select on csvnorm `edge_rate`, **at equal token budget**.
   This confirms the verifier — not panel breadth or model choice — is the quality
   lever. (See [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md).)

2. **RSI is real.** The **mutation score** of the self-improved check set
   (oracle + accumulated counterexamples + properties) exceeds the mutation score of
   the **static frozen suite alone**. This confirms the verifier actually strengthened
   itself, grounded in execution. (See [Mutation Score as Fitness](../concepts/mutation-score-fitness.md).)

The spec is explicit about what a failure *means*, which is the point of
pre-registering:

- If **(1) fails at equal budget**, that is a real result about the base model's
  refinement competence.
- If **(2) fails**, the RSI mechanism isn't adding discriminative power and the loop
  reduces to a static oracle — also worth knowing.

## Consequences

- These two criteria are the through-line of every experiment harness built on the
  [CEGIS loop](../components/cegis-loop.md) (`experiment.py` / `experiment_v2.py` /
  `experiment_v3.py` for csvnorm; `experiment_v4.py` for the active-search arms). Claim
  1 is the depth-vs-breadth A/B; claim 2 is the mutation-score-rises-over-time check.
- **Both came back null/negative in the runs to date** — reported plainly as the
  hallmark of the pre-registration, not spun:
    - Claim 1 (depth > breadth): [v3 Claim-1 Null](../findings/v3-claim1-null.md);
      the MVP/v2 precursors were [degenerate](../findings/v2-convergence-degenerate.md)
      and [tested outside validity](../findings/mvp-depth-outside-validity.md).
    - Claim 2 (RSI real): [MVP M2 trajectory flat](../findings/mvp-m2-flat-saturation.md)
      and [v3 Claim-2 flat/negative](../findings/v3-claim2-flat-null.md).
- The nulls did not end the project; they sharpened it. The diagnosed
  [root cause — the verifier was passive](../findings/v3-root-cause-passive.md) — is
  what motivated the [v4 pivot to active search](pivot-to-active-search-v4.md). The
  criteria stay; v4 re-runs them against an *active* verifier.

!!! warning "v4 continuation — result pending"
    The criteria themselves are **Fixed** (pre-registered, spec §7). The v4 re-run
    against an *active* verifier is **adopted but not yet proven** — the only v4 result
    so far is a smoke A/B (N=2, [directed-vs-passive null](../findings/v4-ab-smoke-null.md)).
    Read the v4 continuation as in-flight, not as a committed verdict on the criteria.
- `edge_rate` as the claim-1 metric ties this decision to the csvnorm oracle; later
  task ladders re-express the same two claims on their own metrics.

!!! note "Low-N caveat"
    All results bearing on these criteria are first-measurement and low-N (MVP N=5,
    v2 N=4, v3 N=12, v4 smoke N=2), on 1–2 tasks and one model (Haiku-4.5) —
    **directional, not robust.** The criteria themselves are the durable artifact;
    the numbers are early.

## Sources

- `uploads/rsi-verifier-final-spec.md` §7 (first build + falsifiable success
  criterion), §2 (the counterexample is the gradient), §6 (mutation score as the
  fitness metric).

## Related

- Concept: [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
- Concept: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)
- Concept: [Counterexample Accumulation](../concepts/counterexample-accumulation.md)
- Decision: [v3: Prove the Claims](v3-prove-the-claims.md)
- Decision: [v4: Pivot to Active Search](pivot-to-active-search-v4.md)
- Finding: [v3 Claim-1 (Depth>Breadth) Null](../findings/v3-claim1-null.md)
- Finding: [v3 Claim-2 (RSI Real) Flat/Negative](../findings/v3-claim2-flat-null.md)
- Component: [CEGIS Loop (verify_refine)](../components/cegis-loop.md)
