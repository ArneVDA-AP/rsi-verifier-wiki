---
title: "JEPA / World-Model: Framing Kept, Net Parked"
tags: [v5, v6, jepa, world-model, possibility, decision]
---

# JEPA / World-Model: Framing Kept, Net Parked

!!! note "Explored adversarially, then decided"
    The JEPA/world-model direction was taken seriously (a 51-agent adversarial exploration
    workflow, even absent prior proof) and resolved precisely: keep the *framing*, park the
    *learned net*. v5 already instantiates the framing — see
    [Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md).

**Status:** Decided
**Date/version:** 2026-06-23 — world-model exploration workflow (51 agents, 5 angles, adversarial)

## Context

A standing conviction worth testing: the JEPA / world-model **"grounding in reality — is this *possible* / how possible / is it *impossible*"** framing fits a verifier, and the field is just opening up, so it is worth exploring even where no prior work proves the thesis. A dedicated multi-agent workflow explored it across five angles (modal epistemics, world-model-for-bugs, the v5 connection, v6 architectures, the field frontier) and adversarially stress-tested every design (refute-by-default, ≥2/3 skeptics to survive).

## Options

| Option | Role of the learned model | Verdict |
|---|---|---|
| JEPA / learned-energy as the **verdict arbiter** | Replaces/augments the oracle's verdict | **Rejected** — energy is latent prediction error, not correctness; a learned verdict sits below the execution ceiling (passes plausible-but-wrong code), gets gamed once it is the optimization target, and shares the generator's blind spots. Every learned code verifier in the literature only *amortizes* an execution oracle. |
| Learned net as a **search director** | Predicts where counterexamples hide | **Rejected on evidence** — dominated by the exact, free [coverage-directed `discover()`](../components/active-discovery-search.md) already in the tree; the most relevant benchmark (Nicolae, Eisele & Zeller, *"Revisiting Neural Program Smoothing for Fuzzing,"* FSE 2023) found learned input-prioritization usually *loses* to plain coverage feedback; the ~81-counterexample bank is far too small to train one; and v4's "counterexamples are mutant-specific" finding refutes the cross-mutant transfer it would need. |
| Keep the **framing**, realize it with grounded SMC (chosen) | None — execution is the arbiter | **Adopted** — v5's calibrated verdict already *is* the graded-possibility verdict, computed from execution. |

## Decision

Keep JEPA as the **framing** (graded possibility — "how possible is it correct"), **never** as the arbiter or the search director. Deepen the grounded v5 verdict instead. A learned signal is admissible only as a heuristic/abstention/ranking aid, behind a fair head-to-head A/B vs `discover()`, with execution always the arbiter ([The Verifier Never Calls an LLM](verifier-never-calls-llm.md)).

## Consequences

v6 = **deepen v5, no new ML, execution as arbiter** — three cheap, falsifiable steps:

- **(A) Possibility/necessity pair** — add `clopper_pearson_lower` → `N(correct) = 1 - cp_upper`, `Pi(correct) = 1 - cp_lower`; a severity-ranking aid for already-failing (`k>0`) candidates only (it is identically 0 at `k=0`, so it adds nothing where discrimination is most needed).
- **(B) First-class ABSTAIN** — promote the SPRT continue-at-budget state to an explicit "cannot determine" verdict that routes to budget-adapt or the v4 ESCALATE path.
- **(C) Cross-mutant counterexample-replay** — replay banked counterexamples (by historical kill-frequency) before fresh draws in `discover()`; gated behind an A/B, since mutant-specificity predicts modest value.

First experiment: the un-ceilinged **csvnorm smoothness witness** (after the [timeout-subprocess fix](../findings/v5-no-timeout-open-ended-d.md)) + a counterexample-replay A/B.

!!! warning "The deepest open question v6 does NOT resolve"
    There is still **no worst-case necessity certificate** — correct for *all* inputs, including out-of-`D`/adversarial — without formal methods (SMT/Lean). Every v5/v6 verdict is a statement about `D`; the modal "IMPOSSIBLE" arm of the north-star is an under-`D` possibility envelope, not a proof. This is the genuine frontier beyond v6.

## Sources

- `docs/superpowers/research/2026-06-23-world-model-verifier-exploration.md` — the full synthesis + the killed-ideas ledger (12/15 designs survived; the learned-net family killed).
- `runs/v5/REPORT.md` §6 — the possibility-grounding north-star and v6 direction.

## Related

- Decisions: [v5: Calibrated Non-Binary Verdict (SMC)](v5-calibrated-verdict.md) · [v6 — Deepen the Calibrated Verdict](v6-deepen-calibrated-verdict.md) · [Refuted v4 Angles](refuted-v4-angles.md) · [Quantum: Keep Binary, Add Graded](quantum-keep-binary-add-graded.md) · [The Verifier Never Calls an LLM](verifier-never-calls-llm.md) · [Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md)
- Concepts: [Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md) · [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md) · [Watchdog / Terminal Verifier Vision](../concepts/watchdog-terminal-verifier-vision.md)
- Findings: [v5 Calibrated Verdict Breaks the Flat-Aggregate Wall](../findings/v5-calibrated-verdict-breaks-wall.md)
