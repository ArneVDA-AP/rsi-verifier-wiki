---
title: "Granularity to Convergence Efficiency (Open)"
tags: [gradient-granularity, open-question, convergence, novelty, concept]
---

# Granularity → Convergence Efficiency (Open)

**The project's clearest claim to genuine novelty — and it is still *open*.** The
question: does the [granularity](gradient-granularity.md) of the counterexample (a
minimal failing **input** vs a coarse "N/M failed" summary, *same oracle, source held
fixed*) change the **number of refinement iterations** needed to converge?

This is *not* the same as "does granularity change synthesis power." Jha–Seshia (2014,
SYNT) prove that counterexample **type** is load-bearing for **power** — minimal ==
arbitrary in power (Thm 6.1), history-bounded incomparable (Thm 6.2), positive-bounded
strictly stronger — but they leave **iteration-count efficiency EXPLICITLY OPEN** (their
§7, "Speed of convergence"). No post-2014 work closes it.

## How it applies here

The verifier's paired A/B harness is a ready testbed for exactly that open question:
two refinement chains from an identical start, equal budget, differing only in the CE
granularity fed to `refine()` — see
[Counterexample Gradient Granularity](gradient-granularity.md) and the
[CEGIS Loop](../components/cegis-loop.md) (`verify_refine` with `initial_cand_src` +
per-round `history`, which the `run_v2_gradient_ab` harness drives). A clean positive
(finer ⇒ fewer iterations) would be an empirical answer to a literature-open question.

The verified soundness research (107-agent pass, 2026-06-20,
`docs/superpowers/research/2026-06-20-v2-rsi-and-findings.md`) **independently confirmed
the wedge is open**: "Whether granularity changes the NUMBER of iterations to converge is
EXPLICITLY OPEN (Jha-Seshia §7) … No prior art de-risks it → genuine (if modest) novelty
headroom **and genuine risk**." It also flags the **convergence-not-guaranteed** caveat:
CEGIS converges on finite candidate spaces but may not on infinite ones, and the LLM
candidate space is effectively infinite — matching the project's observed budget
exhaustions.

This is one of two questions the project frames as its **novelty surface** (the other:
does a stronger *separate execution* verifier retain exploitable headroom as the generator
scales — the [different-machine](different-machine-leverage.md) transfer, unmeasured by
Mind-the-Gap which is self-verification only).

## Why it is still open after two runs

Both A/B runs measured **final quality at fixed budget**, *not* rounds-to-converge,
because convergence was **degenerate** — nothing fully converged within M:

- **v2** (`runs/v2/REPORT.md`): minimal > coarse on final edge-rate (0.80 vs 0.62) but
  *0/0 converged* → the iteration-count question untouched. See
  [v2 Convergence Degenerate](../findings/v2-convergence-degenerate.md).
- **v3** (`runs/v3/REPORT.md`): the powered-up run (N=12) still right-censored at M.

A **low-confidence** external datapoint complicates the naive hypothesis: a fine-grained
SQL-refinement study (≈arXiv 2601.06678, **not verified in-body** — WebFetch failed on the
PDF) reportedly found finer feedback took **more** iterations (3.1 vs 2.3) while reaching
**higher** final quality. If real, that *inverts* "finer = faster" and is consistent with
the project's own result (minimal won on quality, iteration-count unmeasured).

!!! warning "Verify before citing"
    arXiv 2601.06678 was **not verified in-body**. Do not let any page cite it as
    established. Its only role here is to motivate measuring final-quality and
    iteration-count **separately** — they may diverge.

The standing methodological consequence: frame the claim as **final-quality-at-fixed-budget**
and **iteration-count** as *two separate measurements*. The harness records both
(`edge_rate` + τ-convergence + per-round history); the iteration-count half awaits a task
where chains actually converge — i.e. a real [headroom benchmark](../decisions/adopt-documented-benchmark.md).

!!! note "Low-N caveat"
    The runs that probed this are low-N (v2 N=4, v3 N=12), one task, one model
    (Haiku-4.5). The *question* remains open; the runs do not settle it.

## Where it appears in the stack

- [Counterexample Gradient Granularity](gradient-granularity.md) — the axis being probed.
- [Depth vs Breadth (Conditional Bet)](depth-vs-breadth-conditional.md) — depth needs a localized gradient; this asks whether that gradient also buys *speed*.
- [RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md) — the companion soundness boundary from the same research pass.
- [Different-Machine Leverage](different-machine-leverage.md) — the second open novelty question.
- [CEGIS Loop](../components/cegis-loop.md) — `verify_refine`'s per-round `history` (status, rung, edge-rate) plus the τ-convergence check are the instrument that will (eventually) answer it; the `run_v2_gradient_ab` harness wraps it.

## Key distinctions

- **Power vs efficiency.** Jha–Seshia settled *power* (minimal == arbitrary). *Efficiency*
  (iteration count) is the open part — do not conflate them.
- **Quality vs iteration count.** The two may *diverge* (finer feedback could be slower yet
  better). Measure them separately; never report one as a proxy for the other without
  saying so.

## Sources

- `docs/superpowers/research/2026-06-20-v2-rsi-and-findings.md` §2 (Jha–Seshia §7 confirmed
  open; convergence-not-guaranteed on infinite spaces).
- Memory: `verifier-rsi-soundness-and-open-questions.md` (the wedge, the inverting
  low-confidence datapoint, the verify-before-cite note).
- `runs/v2/REPORT.md`, `runs/v3/REPORT.md` (why the iteration-count half is still unmeasured).
