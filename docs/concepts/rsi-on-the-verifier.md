---
title: "RSI on the Verifier"
tags: [rsi, self-improvement, grounding, mutation-score, concept]
---

# RSI on the Verifier

**The recursive self-improvement in this project lives on the *verifier*, not the
generator.** The verifier permanently strengthens itself — banking counterexamples,
growing its check set, measuring its own discriminative power — while the generator is
just the LLM it drives. This is the project's central architectural choice, and the
reason it can claim "self-improving" without a meta-model
(`uploads/rsi-verifier-final-spec.md` §0, §3).

## Why the verifier and not the generator

Generator-RSI is capped by **circularity**: a model cannot reliably verify its own
improvement, so a generator improving against its own judgment can drift confidently
wrong. A verifier *grounded in execution* can measure its own improvement against
reality, because **a counterexample is objectively real** — it either makes the
candidate fail or it does not. The verifier is "the one component whose self-improvement
is honestly groundable **without a meta-model**" (spec §3).

This sits on the strongest tier of [Execution Grounding](execution-grounding.md) and is
why the verifier must be a [Different Machine](different-machine-leverage.md) from the
generator.

## The mechanisms (grounded → speculative)

The spec orders four RSI mechanisms by how honestly grounded each is (§3); the build
drives RSI primarily by 1–3 and treats 4 as subordinate:

| # | Mechanism | What it does | Grounding |
|---|---|---|---|
| 1 | [Counterexample accumulation](counterexample-accumulation.md) (= CEGIS core) | every failing input becomes a permanent check; the verifier strengthens monotonically | execution — honest |
| 2 | [Coverage-guided adversarial search](passive-vs-active-search.md) | self-directs toward unexplored behavior; coverage is its own fitness | execution — honest |
| 3 | [Mutation testing as fitness](mutation-score-fitness.md) | the verifier measures its *own* power (do my checks kill injected bugs?) and adds checks that kill survivors | execution — honest |
| 4 | Specification mining (Daikon-style) | infers invariants from traces, proposes them as properties | **speculative** — can mine spurious invariants; gated against the oracle, [deferred](../decisions/defer-formal-specmining-llmjudge.md) |

## RSI soundness — why this loop does not collapse

Self-improvement loops are known to **collapse** (reward-hack) when the fraction of
external grounding vanishes (α→0). They are kept sound by retaining a *non-vanishing*
real-signal fraction — "accumulate, don't replace"; even a small fixed ground-truth
fraction stops the collapse. **This project's execution oracle plus permanently-banked
counterexamples *is* that non-vanishing grounding**, so the design sits on the sound
side *by construction* (memory: `verifier-rsi-soundness-and-open-questions.md`). This is
the [RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md)
concept and is anchored by the [Frozen-Oracle Anchor](frozen-oracle-anchor.md).

!!! note "Strong forms refuted — do not overclaim"
    The adversarial research explicitly **refuted** the stronger versions of the
    soundness story (each lost its skeptical vote): the "iff" convergence condition,
    "only an execution oracle escapes both failure modes", "a weak verifier alone
    suffices", and "the generation-verification gap scales log-linearly with FLOPs". The
    sound claim is the *hedged* one above — a non-vanishing grounding is *sufficient* to
    avoid collapse — not the maximal one.

## How RSI is measured

RSI is "working" iff the verifier's **mutation score rises over time**: the fraction of
injected bugs the current check set kills must exceed what the static frozen suite alone
kills (spec §6, §7 claim 2). See [Mutation Score as Fitness](mutation-score-fitness.md)
and the [Mutation-Fitness Check-Sets](../components/mutation-fitness-checksets.md)
component (`verifier/m2_check.py`).

## The honest record so far

RSI being *sound by construction* does **not** mean it has been *demonstrated*. Across
builds the self-improvement signal has been flat or null:

- The MVP held-out mutation trajectory was **flat** — a textbook no-new-information
  saturation in 2–3 rounds (Song, "Mind the Gap") —
  [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md).
- v3 Claim-2 ("RSI is real") came back **flat/negative**, and the post-mortem found the
  root cause: the verifier was **passive** (it replayed banked CEs but never actively
  searched for new ones), so no new information was being injected —
  [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md),
  [v3 Root Cause: Passive](../findings/v3-root-cause-passive.md).
- That diagnosis is what motivates v4's pivot to
  [active search](passive-vs-active-search.md) — adopted, result still pending.

## The open novelty surface

Two questions about verifier-RSI are genuinely open (memory:
`verifier-rsi-soundness-and-open-questions.md`):

- **(A)** Does counterexample *granularity* change convergence *efficiency* (iteration
  count), distinct from final quality? Jha-Seshia leave the iteration-count comparison
  explicitly open — [granularity → convergence efficiency](granularity-convergence-efficiency-open.md).
- **(B)** Does a *separate execution verifier* retain exploitable headroom as the
  generator scales? Prior work (Song) measures only LLM *self*-verification; the
  different-machine transfer is unmeasured.

## Where it appears in the stack

- [RSI Driven by Coverage (Mechanisms 1-3)](../decisions/rsi-driven-by-coverage.md) — the decision to drive RSI by grounded mechanisms only.
- [Mutation-Fitness Check-Sets](../components/mutation-fitness-checksets.md) · [Mutation Engine](../components/mutation-engine.md) — how mutation score is computed.
- [Counterexample Accumulator](../components/counterexample-accumulator.md) — mechanism 1.
- [Active Discovery Search](../components/active-discovery-search.md) — the v4 attempt at mechanism 2.

## Key distinctions

- **RSI on the verifier vs RSI on the generator.** Only the verifier's self-improvement
  is groundable without a meta-model; generator self-improvement is circular.
- **Sound vs demonstrated.** The loop is sound by construction (non-vanishing grounding)
  yet the RSI *gain* has not been measured as positive — these are different claims.

## Sources

- `uploads/rsi-verifier-final-spec.md` §0, §3, §6, §7.
- Memory: `verifier-rsi-soundness-and-open-questions.md` (107-agent adversarially-verified research, 2026-06-20).
