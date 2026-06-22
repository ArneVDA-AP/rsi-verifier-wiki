---
title: "Binary vs Graded Verdict"
tags: [verdict, graded-confidence, abstention, conformal, mutation-score, quantum, concept]
---

# Binary vs Graded Verdict

**One line:** The verifier's *atomic* verdict — "does this candidate pass the frozen oracle on input x?" — is an irreducibly binary, classical, decidable fact and must stay binary; but the *aggregate* verdict — "no counterexample exists across a huge/infinite input space" — is genuinely non-binary and is best expressed as a **classical** graded/abstaining confidence, not a quantum one.

## Why this concept exists in this stack

The project's core leverage is being a [Different Machine](different-machine-leverage.md) that returns a *hard, reproducible fact* rather than an LLM-judge's soft opinion. That raises a natural question: should the verdict be richer than pass/fail — graded, probabilistic, or even "quantum"? A dedicated research pass (`research/quantum-verifier-vs-binary.md`, a 3-phase fan-out: 5 angles → adversarial refutation of every load-bearing claim → synthesis) answered it precisely. This page records the project-specific takeaways; the page is *not* a quantum-computing primer.

## How it applies here

The research separates **two independent axes** that the question conflates: *binary-vs-graded* (the verdict's shape) and *classical-vs-quantum* (the machine). Resolving them for this verifier:

### 1. The atomic verdict is binary — and should stay that way
"Does candidate `c` pass the frozen oracle on input `x`?" is a *decidable classical Boolean*. No physical theory can make a determinate, computed predicate "graded" — quantum superposition lives in an algorithm's amplitudes, not in the truth value of the predicate it evaluates. So the rung-by-rung verdicts of the [Falsifier](../components/falsifier.md) and the accept/reject of the [CEGIS Loop](../components/cegis-loop.md) are correctly binary. "Make the core verdict quantum" is a category error.

### 2. Quantum adds nothing usable here
The research's bottom line ("non-binary" does NOT require "quantum"; the two are independent):

- A graded **confidence number** in [0,1] is *always* "just thresholding a probability" — true classically *and* quantumly (Born rule / fidelity reduce to thresholding). Quantum adds nothing to its existence.
- The one genuinely non-binary *verdict structure* physics supplies is **Unambiguous State Discrimination** (a 3-outcome POVM: definitely-A / definitely-B / inconclusive, never erring when conclusive) — but it requires *quantum states to discriminate*, which a bit-level software verifier does not have.
- Quantum's only mechanism that could touch this project is **Grover search** for counterexamples (~√N vs Θ(N)). The research refutes it as applicable: it's quadratic (not exponential), impractical on foreseeable fault-tolerant hardware, and — decisively — Grover assumes an *unstructured* black box, while this project's Hypothesis / coverage-directed / (deferred) SMT machinery *exploits* exactly the structure Grover throws away. See [Active Discovery Search](../components/active-discovery-search.md) and [Passive vs Active Search](passive-vs-active-search.md).

### 3. The genuinely useful non-binary verdict is classical
The verifier can never exhaustively check an infinite input space, so "I searched and found nothing" deserves a *calibrated* expression — and that is a classical calibration/abstention problem, not a quantum one. The research names three classical mechanisms that fit this stack directly:

- **Conformal-style finite-sample coverage** — turns "found no counterexample" into "probably correct, at confidence c," distribution-free under exchangeability (caveat: the guarantee is *marginal*, not per-input conditional).
- **[Mutation Score as Fitness](mutation-score-fitness.md)** — already the project's classical adequacy/confidence proxy for check-set strength. The graded signal the project most wants is essentially *richer mutation-score-style confidence*.
- **Abstention (Chow / selective prediction)** — an explicit "inconclusive — keep searching" outcome with rigorous risk control, the direct classical analogue of USD's inconclusive verdict.

### Concrete recommendation recorded by the research
1. Keep the atomic verdict binary. 2. Do **not** invest in quantum search. 3. *Do* build a graded "no-counterexample-found at confidence c" verdict + an explicit abstain/keep-searching outcome — **classically** (conformal coverage + mutation-score confidence). The payoff for RSI: a smooth quantitative improvement target instead of a flat 0/1 — which speaks directly to the project's flat-trajectory findings.

!!! note "Confidence level — forward-looking, not settled"
    This is the research's **recommendation**, not a built or measured project capability — no graded verdict exists in the code today. The two hard claims (binary atomic verdict; Grover refuted) are high-confidence; the *synthesis/framing* parts — that classical conformal + mutation-score confidence is the right path — the research itself rates only **medium confidence** (its §6), and it flags that conformal coverage gives a **marginal, not per-input conditional** guarantee. Treat item 3 as a vetted direction to build, not a closed conclusion.

## Where it appears in the stack

- The binary atomic verdict is what every rung of the [Falsifier](../components/falsifier.md) emits and what the [Counterexample Accumulator](../components/counterexample-accumulator.md) banks.
- The graded-confidence direction connects to [Mutation Score as Fitness](mutation-score-fitness.md) and the [Coverage Anti-Gaming](coverage-anti-gaming.md) signal — both already-classical confidence proxies the project measures.
- It bears on the flat-RSI findings ([MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md), [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md)): a 0/1 fitness gives the self-improvement loop nothing to climb, which a graded verdict would soften.

## Key distinctions

- **Binary atomic ≠ binary aggregate.** Per-input verdict: irreducibly binary. Whole-space "no bug exists" verdict: genuinely graded. Conflating these is the trap; keep the first hard and make the second confidence-bearing.
- **Graded ≠ quantum.** Gradedness is a decades-old *classical* capability (BPP/conformal/Chow/abstention). Quantum is neither necessary nor (for a bit-level verifier) sufficient to add it.
- **vs. LLM-judge:** see [Defer SMT / Spec-Mining / LLM-Judge](../decisions/defer-formal-specmining-llmjudge.md) and [The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md) — a graded verdict here is a *calibrated classical* score over execution outcomes, emphatically not a soft LLM opinion.

## Sources

- `research/quantum-verifier-vs-binary.md` — 3-phase research report (46 agents, 44 claims, 1 refuted, several hedged; refuted/uncertain claims kept visible in its §6). Dated 2026-06-21.

## Related

- Concepts: [Different-Machine Leverage](different-machine-leverage.md) · [Execution Grounding](execution-grounding.md) · [Mutation Score as Fitness](mutation-score-fitness.md) · [Coverage Anti-Gaming](coverage-anti-gaming.md) · [Passive vs Active Search](passive-vs-active-search.md) · [RSI on the Verifier](rsi-on-the-verifier.md)
- Decisions: [Quantum: Keep Binary, Add Graded](../decisions/quantum-keep-binary-add-graded.md) · [Defer SMT / Spec-Mining / LLM-Judge](../decisions/defer-formal-specmining-llmjudge.md) · [Invariant: The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md) · [Refuted v4 Angles](../decisions/refuted-v4-angles.md)
- Components: [Falsifier (multi-rung)](../components/falsifier.md) · [CEGIS Loop](../components/cegis-loop.md) · [Active Discovery Search](../components/active-discovery-search.md)
- Findings: [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md) · [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md)
