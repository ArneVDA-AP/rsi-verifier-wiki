---
title: "Quantum: Keep Binary, Add Graded"
tags: [quantum, graded-verdict, abstention, conformal, verdict, decision]
---

# Quantum: Keep Binary, Add Graded

**Status:** Rejected (quantum) / Adopted-direction (classical graded verdict)
**Date/version:** 2026-06-21 · research-driven (46-agent adversarially-verified workflow)

## Context

A natural question for a verifier project: should the verdict be **non-binary**, and does
that require going **quantum**? A 3-phase research workflow (5 parallel angles → 2-lens
adversarial refutation of every load-bearing claim → synthesis; 46 agents, 44 claims, 1
refuted) settled it (`research/quantum-verifier-vs-binary.md`).

The trap the research names explicitly: **"non-binary" and "quantum" are independent
axes** — conflating them is the error. A graded/probabilistic/abstaining verdict is a
decades-old *classical* capability (BPP/PCP soundness gaps, Chow's reject option /
selective prediction, conformal prediction). Quantum mechanics is **neither necessary nor
sufficient** to add gradedness to a bit-level software verifier.

## Options

| Option | What it would change | Why kept / rejected |
|---|---|---|
| **Keep the atomic verdict binary; add a graded verdict *classically*** (chosen) | leave "does candidate pass the oracle on input x?" as a hard bit; add a calibrated "no counterexample found at confidence c" + an explicit abstain/keep-searching outcome | The atomic CEGIS verdict is a *decidable classical Boolean* — irreducibly binary. The valuable non-binary upgrade is the **search-completeness** confidence, which is a classical calibration/abstention problem (conformal + mutation score). |
| Make the verifier "quantum" | reframe the whole machine | **Rejected as a category error.** A "quantum verifier" is a fixed complexity-theory object (QMA/QIP/MIP*/Mahadev) whose acceptance is probabilistic with a soundness gap but still emits **one bit** — not a fuzzy-verdict machine. No physics makes a determinate computed predicate graded. |
| Invest in quantum (Grover) counterexample search | swap classical search for √N quantum search | **Rejected as a dead-end lever.** Only √N (quadratic, not exponential), impractical on any foreseeable hardware (Babbush et al.: quadratic speedups won't beat classical on early fault-tolerant devices), and Grover is *blind to exactly the structure* (Hypothesis, coverage-directed, SMT/CEGIS) the project's search exploits. |

## Decision

**Keep the atomic verdict binary; do NOT invest in quantum; build the genuinely useful
non-binary verdict *classically*.** Specifically:

1. **Keep the atomic verdict binary** — "does the candidate pass the frozen oracle on input
   x?" is irreducibly a true/false fact (see [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md)).
2. **Do not invest in quantum search** — the √N Grover lever is real but quadratic,
   hardware-gated, and likely *beaten* by the project's existing structure-exploiting
   classical search (see [Active Discovery Search](../components/active-discovery-search.md)).
3. **Do add a graded/abstaining verdict — classically** — calibrated confidence that "no
   counterexample exists" over a huge/infinite input space, plus an explicit
   **abstain / keep-searching** outcome, built from **conformal coverage bounds** + the
   **mutation-score** signal the project already computes.

## Consequences

- The project's core stance is *vindicated*, not overturned: its leverage is being a
  **different machine** (execution, formal checks, structured adversarial search) returning
  a hard, reproducible fact — exactly what a binary verifier does well, and what Grover
  would *throw away*.
- The graded verdict gives the RSI self-improvement signal a **smooth quantitative target**
  instead of a flat 0/1 — directly relevant to the v3 M2-flat saturation problem
  ([v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md)) and composable with the
  active-search direction ([v4: Pivot to Active Search](pivot-to-active-search-v4.md)).
- The quantum USD/IDP POVM (yes/no/inconclusive, zero-error-when-conclusive) is the
  *quantum shape* of the desired abstain outcome — but there is no quantum state in a bit
  verifier to discriminate, so the project gets the shape classically.
- This sits alongside the project's other "defer the formal machinery" stance: graded
  verdicts are a classical calibration upgrade, not a reason to add a quantum (or SMT)
  layer prematurely.

## Sources

- `research/quantum-verifier-vs-binary.md` — the full report (independence of axes;
  quantum-verifier = complexity object; Grover dead-end; classical graded verdict as the
  real upgrade; refuted/uncertain claims kept visible in §6).
- `~/.claude/.../memory/quantum-verifier-question-resolved.md` — the distilled verdict and
  how-to-apply note.

## Related

- Concept: [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md) · [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md)
- Decision: [Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md) · [Refuted v4 Angles](refuted-v4-angles.md) · [v4: Pivot to Active Search](pivot-to-active-search-v4.md)
- Component: [Active Discovery Search (discover)](../components/active-discovery-search.md) · [Property / Differential Checks](../components/property-differential.md)
- Finding: [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md)
