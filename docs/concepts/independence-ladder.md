---
title: "Independence Ladder"
tags: [independence-ladder, falsifier, rung-order, cegis, concept]
---

# Independence Ladder

The **independence ladder** is the ordered set of checking mechanisms the falsifier
draws on, ranked by how *independent* each is from the LLM generator. The whole bet of
this project — a verifier that is a *different machine* from the generator — is expressed
here: the higher the rung, the less it shares the generator's bias, and the more its
verdict is grounded in execution rather than opinion.

## How it applies here

The spec (`uploads/rsi-verifier-final-spec.md` §4) defines five rungs, "the verifier
uses the highest rung available for the task":

1. **Ground-truth oracle** — the frozen acceptance suite. Maximum independence, immune
   to model bias. The **anchor** (see [Frozen-Oracle Anchor](frozen-oracle-anchor.md)).
2. **Formal / symbolic** — types, contracts, SMT, symbolic execution. Gives
   *completeness* where the domain allows. (Deferred — see
   [Defer SMT / Spec-Mining / LLM-Judge](../decisions/defer-formal-specmining-llmjudge.md).)
3. **Property / metamorphic** — invariants and relations checked against a trusted
   reference, without enumerating cases (see
   [Property / Differential Checks](../components/property-differential.md)).
4. **Adversarial search** — fuzzing, coverage-guided, concolic; actively hunts
   counterexamples (the v4 [active-discovery](../components/active-discovery-search.md)
   work lives here).
5. **Meta layer** — mutation testing measures verifier *strength*; the
   **accumulator** banks discovered counterexamples permanently.

Each rung is a distinct degree of independence from the generator: rung 1 was authored
blind to any candidate; rung 3 trusts only a zero-LLM reference; rung 4 trusts only the
machine that runs the code. None of them asks the generator to grade itself — that is the
[different-machine leverage](different-machine-leverage.md) the ladder operationalizes.

## How the rungs are actually wired

The implemented falsifier (`verifier/falsify.py`) does **not** walk the ladder in the
numeric 1→5 order printed in the spec. It runs the rungs in the order **1 → 5 → 3**, and
stops at the first counterexample:

- **Rung 1 (oracle):** `_oracle.score` / `_oracle.passes`. If the candidate fails the
  frozen suite at all (or cannot even be scored), it returns a `FALSIFIED` result
  immediately — the cheapest, most authoritative signal first.
- **Rung 5 (accumulator replay):** `_accumulator.replay` re-runs every banked
  counterexample. A candidate that re-fails a previously banked input is falsified before
  any new search runs.
- **Rung 3 (property differential):** `_properties.find_counterexample` runs the
  Hypothesis differential against the trusted reference to hunt a *new* counterexample.

This deliberate reordering (1-5-3) is its own design record — see
[Falsifier Rung Order (1-5-3)](../decisions/falsify-rung-order.md). Rung 2 (formal) and
the standalone rung 4 (general adversarial search) are not in the default
`falsify()` path; the v4 active-discovery search is a separate entry point.

## Key distinctions

- **"Highest available," not "all."** The falsifier short-circuits at the first rung that
  produces a counterexample; it is a falsifier, not a grader, so one counterexample is
  enough. The numeric rank is about *independence*, not the execution order.
- **The ladder is not a confidence score.** A pass at rung 3 does not mean "more correct"
  than a pass at rung 1; it means "not falsified by a less-independent check, given the
  more-independent ones already passed." Only the oracle (rung 1) is calibration-free
  ground truth; every lower rung is trusted only insofar as it agrees with the oracle on
  held-out cases (spec §6).
- **`rung_used` is reported.** Every `FalsificationResult` carries the integer rung that
  produced the verdict (`RUNG_ORACLE=1`, `RUNG_PROPERTY=3`, `RUNG_ACCUMULATOR=5`,
  `RUNG_NONE` on survival), so downstream refinement and findings can attribute a failure
  to a specific degree of independence.

## Where it appears in the stack

- [Falsifier (multi-rung)](../components/falsifier.md) — implements the ladder.
- [Counterexample Accumulator](../components/counterexample-accumulator.md) — rung 5.
- [Property / Differential Checks](../components/property-differential.md) — rung 3.
- [Oracle Harness (frozen suite)](../components/oracle-harness.md) — rung 1.
- [Active Discovery Search](../components/active-discovery-search.md) — the v4 rung-4 work.

## Related concepts

- [Different-Machine Leverage](different-machine-leverage.md)
- [Frozen-Oracle Anchor](frozen-oracle-anchor.md)
- [Execution Grounding](execution-grounding.md)
- [Trusted-Reference Validation](trusted-reference-validation.md)
- [CEGIS](cegis.md)

## Sources

- `uploads/rsi-verifier-final-spec.md` §4 (architecture, the five-rung ladder), §6
  (calibration: only rung 1 is ground truth).
- `verifier/falsify.py` (implemented rung order 1→5→3, `rung_used` reporting,
  short-circuit on first counterexample).
