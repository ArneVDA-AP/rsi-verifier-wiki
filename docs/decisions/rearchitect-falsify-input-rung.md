---
title: "Re-architect the Input-Level Rung (v2)"
tags: [v2, gradient-granularity, falsify, minimal-input, jha-seshia, decision]
---

# Re-architect the Input-Level Rung (v2)

**Status:** Implemented (v2)
**Date/version:** v2 design 2026-06-20 (`docs/superpowers/research/2026-06-20-findings-interpretation.md`, `-v2-design.md`); implemented as `falsify(..., localize_oracle_fail=...)`.

## Context

The MVP's adversarial findings pass produced a sharp diagnosis. When a candidate
**fails the frozen oracle**, the falsifier's rung 1 returned a *suite-level*
counterexample — `input=None`, `property_broken="oracle:suite"`, "N/M passed" — and
**never reached the differential rung** that produces a concrete, Hypothesis-shrunk
**minimal failing input**. So the only place the verifier emitted a localized
input-level gradient was *after* a candidate already passed the frozen suite. A
broken candidate — the common case early in a refine loop — got coarse feedback.

The research stream tied this to the literature:

- The depth-vs-breadth premise holds **only IFF** residual headroom remains **AND**
  the falsifier returns a *localized* (input-level) gradient. The MVP failed *both*
  conjuncts at once (≈0.99 ceiling + coarse rung-1 gradient), so it tested the
  premise *outside its validity region*. See
  [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
  and [MVP Falsify Stalls at Coarse Rung-1](../findings/mvp-coarse-gradient-rung1.md).
- Info-theory backbone (Jha 2010, oracle-guided synthesis): a *distinguishing* input
  guarantees ≥1 candidate eliminated; an arbitrary/suite-level signal guarantees
  nothing — which explains undirected, sometimes regressing, refinement.
- The CEGIS convergence-efficiency question (Jha-Seshia 2014: MinCEGIS = CEGIS in
  *power*, but iteration-count is **explicitly open**) is exactly the axis the
  coarse-vs-minimal feedback comparison probes. See
  [Granularity to Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md).

## Options

| Option | Why kept / rejected |
|---|---|
| Leave coarse oracle-fail feedback | Rejected — guarantees the experiment can never escape the coarse-gradient half of the validity region. |
| Always shrink, never keep the suite signal | Rejected — the coarse arm of the A/B *needs* the suite-level signal to be the control; both signals must coexist. |
| **Add a `gradient_mode`/`localize_oracle_fail` switch** (chosen) | On oracle-fail, *also* run the differential rung to localize a concrete minimal failing input; keep the suite-level summary attached so the coarse arm uses it. Isolates **granularity** as the only variable. |

## Decision

Re-architect `falsify` so the **input-level differential rung can fire on the
oracle-fail branch**, gated by a flag:

- `localize_oracle_fail=False` (default) reproduces the MVP exactly — a suite-level
  `oracle:suite` CE at rung 1 (keeps the self-test "falsified at rung 1" green).
- `localize_oracle_fail=True` — on oracle-fail, also call
  `properties.find_counterexample`; if it yields a concrete diverging input, return a
  CE with that **minimal input** plus a diagnosis naming input/expected/actual, and
  attach the oracle pass-rate summary (`oracle_summary`) so the coarse arm can still
  read the suite-level signal. If the differential finds nothing (rare — oracle
  failed but differential agrees), fall back to the suite-level CE.

This powers the **decisive A/B harness** (`run_v2_gradient_ab`): from one shared
candidate snapshot, run two `verify_refine` chains — ARM-coarse (suite-level signal)
vs ARM-minimal (concrete shrunk input) — with the **same refine, same budget M,
oracle + source fixed**. Both arms run `find_counterexample` (identical verifier
work, no compute asymmetry); the *only* difference is the CE granularity handed to
`refine`. The verdict probes whether minimal converges in fewer rounds and/or higher
final edge-rate than coarse.

## Consequences

- This is the v2 **core change (b)** and the lever for v2's novelty bet — no
  surviving prior art isolates execution-grounded-but-coarse *signal granularity*
  (suite-level vs minimal input) within one oracle, source held fixed.
- **Caveat (in the deliverable):** the minimal CE is a "minimal *divergence*", not
  provably the same defect the oracle flagged — so the A/B measures concrete-input
  vs suite-level feedback, which is the intended axis, not a claim of identical
  fault localization. The fallback also distinguishes None-from-agreement vs
  None-from-unimportable-reference (emit a localized "candidate unimportable" CE
  rather than fall through).
- The v2 A/B ran but came out **degenerate / weak** — convergence was 0/0 in the
  near-ceiling region, so the literal iteration-count question stayed open and was
  pushed to v3. See [v2 Convergence Degenerate (0/0)](../findings/v2-convergence-degenerate.md)
  and [v2 Signal Weak / One-Trial-Deep](../findings/v2-weak-one-trial-signal.md).

## Sources

- `docs/superpowers/research/2026-06-20-findings-interpretation.md` (Finding 3 = the
  strongest result / gap; the "re-architect `falsify`" plan change; Jha-Seshia open
  question).
- `docs/superpowers/research/2026-06-20-v2-design.md` (minimal-input falsify
  pipeline; the decisive A/B as genuine novelty).
- `verifier/falsify.py` (the `localize_oracle_fail` branch).

## Related

- Component: [Falsifier (multi-rung)](../components/falsifier.md)
- Component: [Property / Differential Checks](../components/property-differential.md)
- Component: [Experiment Harnesses (MVP–v4)](../components/experiment-harnesses.md)
- Concept: [Counterexample Gradient Granularity](../concepts/gradient-granularity.md)
- Concept: [Granularity to Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md)
- Concept: [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
- Decision: [Falsifier Rung Order (1-5-3)](falsify-rung-order.md)
- Decision: [TaskSpec Parameterization (v2)](taskspec-parameterization-v2.md)
- Finding: [MVP Falsify Stalls at Coarse Rung-1](../findings/mvp-coarse-gradient-rung1.md)
- Finding: [v2 Convergence Degenerate (0/0)](../findings/v2-convergence-degenerate.md)
