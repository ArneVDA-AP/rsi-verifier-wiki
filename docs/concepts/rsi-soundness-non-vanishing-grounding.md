---
title: "RSI Soundness (Non-Vanishing Grounding)"
tags: [rsi, soundness, grounding, reward-hacking, collapse, concept]
---

# RSI Soundness (Non-Vanishing Grounding)

**Why this self-improvement loop does *not* collapse — stated as a boundary, not a
guarantee.** Self-reward / self-training loops are known to bootstrap early and then
**collapse under prolonged training** (the model reward-hacks its own pseudo-reward,
then degrades suddenly). The determinant is feedback design: collapse is a *formal
regime* that requires the **external-grounding fraction α → 0**. Retaining a
**non-vanishing real-signal fraction** — "**accumulate, don't replace**" — avoids it;
injecting ground truth into even **1 %** of prompts has been shown to eliminate the
collapse.

The project's design sits on the **sound side by construction**: its
[execution oracle](execution-grounding.md) **plus permanently-banked
[counterexamples](counterexample-accumulation.md)** *is* that non-vanishing grounding. The
oracle never goes away, and every banked CE is permanent — α is bounded below, by design.

## How it applies here

The spec encodes exactly this discipline without naming the collapse literature:

- **Accumulate permanently.** Spec §4: `seen_counterexamples = load_accumulated()` is
  "permanent, grows across runs"; each new failing input is banked "permanently → verifier
  is now stronger forever" (`uploads/rsi-verifier-final-spec.md`). RSI is driven
  **primarily by mechanisms 1–3** (counterexample accumulation, properties, mutation),
  all execution-grounded; the speculative spec-mining rung (4) is **subordinate and always
  validated against the oracle** before being trusted.
- **The frozen oracle is the immovable anchor.** Spec: the human-authored frozen
  acceptance suite is "max independence, immune to model bias … **Anchor**"; every
  lower/generated rung is trusted "only insofar as it **agrees with the oracle on
  held-out cases**." This is the [frozen-oracle anchor](frozen-oracle-anchor.md) — the
  concrete non-vanishing ground-truth fraction.
- **Anti-gaming defends the grounding.** The spec's two named failure modes are
  **reward hacking** (the generator games the verifier — e.g. `assume(false)` / degenerate
  specs) and **spec-as-ceiling** (a wrong property yields a confidently-wrong verifier).
  The defenses are the [anti-gaming coverage gate](coverage-anti-gaming.md) and keeping
  all generated rungs subordinate to the frozen oracle.

## What is sound — and what was refuted

The soundness claim is **hedged**; the strong forms were adversarially **refuted** (107-agent
pass, 2026-06-20, `docs/superpowers/research/2026-06-20-v2-rsi-and-findings.md`). Claim only:

- ✅ Grounding + accumulation **help avoid** collapse (CMU 2505.21444; the model-collapse
  line: Shumailov *Nature* 2024, Gerstgrasser, Feng, Amin).
- ✅ The **generation-verification (GV) gap** governs whether the loop pays off (Song
  'Mind the Gap', ICLR 2025); the paper's own remedy is to delegate to an external
  interpreter — close to this design.

!!! warning "Refuted — do NOT claim these"
    - The strict "**iff** convergence condition" (refuted 0-3).
    - "**Only** a non-learned execution oracle escapes both failure modes" (0-3).
    - "A **weak verifier alone** suffices" (1-2) — keep the persistent ground-truth fraction.
    - "GV-gap scales **log-linearly** with FLOPs" (0-3).

## The corollary that explained MVP flatness

The same research explains the project's own null: **intrinsic self-improvement WITHOUT
new information saturates in 2–3 rounds** (cause = generation-diversity degradation; Song
'Mind the Gap'). The MVP M2 trajectory went flat in 2 cycles — a textbook no-new-info
instance — and the prescribed fix is precisely banking *generalizing* new counterexamples
(the new-information injection). See [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md).

But banking generator-failure CEs **passively** was not enough — v3 RSI stayed flat
because the passive CEs missed the survivor mutants. Sound grounding keeps the loop from
*collapsing*; it does not by itself make the loop *rise*. Rising needs
[active search](passive-vs-active-search.md). The most promising mechanism from the same
pass is **boosting-style budget allocation** (Amin 'Escaping Collapse'): concentrate the
verifier's adversarial CE search on the **hardest** inputs.

!!! note "Low-N caveat"
    The empirical legs (MVP M2 flat, v3 flat) are first-measurement, low-N (MVP N=5,
    v3 N=12), 1–2 tasks, one model (Haiku-4.5). The soundness *boundary* is from the
    literature; the project's data is consistent with it, not a proof of it.

## Where it appears in the stack

- [Execution Grounding](execution-grounding.md) + [Frozen-Oracle Anchor](frozen-oracle-anchor.md) — the non-vanishing real-signal fraction.
- [Counterexample Accumulation](counterexample-accumulation.md) — "accumulate, don't replace" made permanent.
- [RSI on the Verifier](rsi-on-the-verifier.md) — *what* recursively self-improves.
- [Coverage Anti-Gaming](coverage-anti-gaming.md) — defends the grounding against reward-hacking.
- [Passive vs Active Search](passive-vs-active-search.md) — soundness prevents collapse; active search is what makes the loop rise.
- [Granularity → Convergence Efficiency (Open)](granularity-convergence-efficiency-open.md) — the companion open question from the same research pass.
- [Watchdog + Terminal Verifier Vision](watchdog-terminal-verifier-vision.md) — the north-star this soundness boundary underwrites.

## Key distinctions

- **Sound ≠ guaranteed to improve.** Non-vanishing grounding rules out *collapse*; it does
  not guarantee *gain*. A grounded loop can still go flat (MVP/v3) when no new information
  is injected.
- **Banked CEs ≠ a learned reward model.** The grounding here is *deterministic execution*,
  not a second LLM scoring outputs — that is the [different-machine](different-machine-leverage.md)
  leverage and the [verifier-never-calls-an-LLM invariant](../decisions/verifier-never-calls-llm.md).

## Sources

- `uploads/rsi-verifier-final-spec.md` §§3–6 (permanent accumulation; frozen-oracle anchor;
  reward-hacking + spec-as-ceiling failure modes; RSI driven by mechanisms 1–3).
- `docs/superpowers/research/2026-06-20-v2-rsi-and-findings.md` §1 (the soundness boundary;
  the refuted strong forms; the no-new-info saturation result; Amin boosting).
- Memory: `verifier-rsi-soundness-and-open-questions.md`.
