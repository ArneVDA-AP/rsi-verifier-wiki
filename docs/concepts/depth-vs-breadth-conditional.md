---
title: "Depth vs Breadth (Conditional Bet)"
tags: [depth-vs-breadth, residual-headroom, gradient, refinement-loop, concept]
---

# Depth vs Breadth (Conditional Bet)

**The project's central wager — re-scoped.** The spec's flat claim is "the quality lever
is verifier **depth**, not breadth or model choice" (`uploads/rsi-verifier-final-spec.md`
line 133). The MVP runs forced a sharper, *conditional* form:

> **Depth > breadth IFF residual headroom remains AND the falsifier returns a localized
> (input-level) gradient.**

*Depth* = iterating one candidate through [CEGIS](cegis.md), refining it against concrete
counterexamples. *Breadth* = sampling K independent candidates once and keeping the best
(best-of-K). The two are compared at **equal budget** (M refine-rounds vs K samples).

## How it applies here

The re-scope is not a hedge — it is what the spec *already latently conditions on*. Spec
line 43 says "the counterexample is the gradient … makes depth pay off over breadth";
i.e. depth only pays when there is a usable gradient to descend. Two conjuncts must both
hold for depth to win:

1. **Residual headroom** — the task must not be saturated. If best-of-K already hits the
   `1.0` ceiling, refinement has nothing left to fix and the two arms tie. This is the
   [residual-headroom condition](gradient-granularity.md); it is *why* the project chases
   a documented [headroom benchmark](../decisions/adopt-documented-benchmark.md).
2. **A localized gradient** — the falsifier must hand `refine()` a concrete failing
   **input**, not a coarse "N/26 failed" summary. Granularity is its own axis — see
   [Counterexample Gradient Granularity](gradient-granularity.md).

The MVP tested the bet **outside its validity region**: `csvnorm` was near-ceiling
(best-of-K ≈ 0.99) *and* the rung-1 gradient was coarse, so **both** conjuncts failed at
once. The gate-#3 "depth ≤ breadth" FAIL therefore neither confirmed nor refuted the bet
— see [MVP Depth Tested Outside Validity](../findings/mvp-depth-outside-validity.md). The
near-ceiling itself is most likely a [weak-oracle artifact](../findings/mvp-claim2-static-rung.md):
on EvalPlus, edge-augmentation drops pass@k by 19–29 pts even for GPT-4
(`runs/REPORT.md` line 31).

## What the powered-up runs found

The literature does not hand this back as a known law. A 2026-06-20 deep-research pass
(`docs/superpowers/research/2026-06-20-findings-interpretation.md`) confirmed the
depth/breadth *axis* is real (Snell 2024 sequential-revision vs parallel-search; Brown
2024 breadth scales log-linearly *iff a verifier exists*) but **refuted** the tidy
"easy-tasks-favor-breadth crossover" as a named result. So the MVP outcome is a
*low-residual-headroom near-ceiling instance*, not a textbook law.

The decisive A/B ran twice:

- **v2** (`runs/v2/REPORT.md`, N=4, mini_sql): minimal > coarse on final-quality proxy
  (0.80 vs 0.62), but weak, carried by 1/4 trials, and *convergence was degenerate (0/0)*.
  See [v2 Convergence Degenerate](../findings/v2-convergence-degenerate.md).
- **v3** (`runs/v3/REPORT.md`, N=12, mini_sql): **VERDICT = NULL.** Mean Δ +0.067,
  Wilcoxon p=0.16, bootstrap CI [−0.006, +0.139]; depth wins 6/12 but **4 best-of-K
  ceiling-ties at 1.0 dilute it**, and breadth won 2 trials at *non-ceiling* scores. So
  "depth wins wherever headroom exists" **overstates it** — depth is a directional
  *tendency*, not a clean conditional. See [v3 Claim-1 Null](../findings/v3-claim1-null.md).

The v3 null *confirms* the residual-headroom conjunct in the negative: depth shows
nothing where best-of-K saturates. The unresolved question is whether, on a genuine
[headroom task](../decisions/adopt-documented-benchmark.md), depth wins cleanly — which is
why [v4 pivots to active search](../decisions/pivot-to-active-search-v4.md) on EvalPlus.

!!! note "Low-N caveat"
    These are first-measurement, low-N results (MVP N=5, v2 N=4, v3 N=12), 1–2 tasks,
    one model (Haiku-4.5). **Directional, not robust.** The literal iteration-count
    question is still open after v3 (convergence never fully fired).

## Where it appears in the stack

- [CEGIS](cegis.md) — depth *is* running the CEGIS loop; breadth skips it.
- [Counterexample Gradient Granularity](gradient-granularity.md) — the second conjunct.
- [Granularity → Convergence Efficiency (Open)](granularity-convergence-efficiency-open.md) — the iteration-count question depth/breadth leaves open.
- [Passive vs Active Search](passive-vs-active-search.md) — why even in-headroom depth stayed flat (the verifier was passive).
- [CEGIS Loop](../components/cegis-loop.md) — `verify_refine` (with `initial_cand_src` for the paired same-start) is the engine the `run_m1_claim1` / `run_v2_gradient_ab` harnesses wrap to run the paired A/B.

## Key distinctions

- **Depth vs breadth is *not* "iterate vs sample more."** It is a *paired, equal-budget*
  comparison — the only difference is whether the budget is spent refining one candidate
  (depth) or sampling many (breadth).
- **The bet is conditional, not flat.** A future session must not re-assert the spec's
  flat "depth beats breadth" as settled — the validity region (headroom + localized
  gradient) is load-bearing.

## Sources

- `uploads/rsi-verifier-final-spec.md` lines 43, 133 (the gradient-as-lever framing).
- `docs/superpowers/research/2026-06-20-findings-interpretation.md` (axis real, crossover
  refuted; re-scope to the conditional form).
- Memory: `verifier-findings-premise-sharpened.md` (the sharpened premise + v2/v3 verdicts).
- `runs/v2/REPORT.md`, `runs/v3/REPORT.md` (the A/B results).
