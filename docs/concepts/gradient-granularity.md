---
title: "Counterexample Gradient Granularity"
tags: [gradient, gradient-granularity, counterexample, refinement-loop, concept]
---

# Counterexample Gradient Granularity

**The *resolution* of the failure signal handed back to the refiner.** When a candidate
fails, the verifier can return feedback at two granularities **from the same oracle, with
the source held fixed**:

- **coarse** — a suite-level summary: `input=None`, `property_broken="oracle:suite"`,
  effectively "N/M tests failed."
- **minimal** — a concrete, Hypothesis-**shrunk** failing **input** plus its
  expected/actual diagnosis: "on `<this input>` you returned X, reference returns Y."

The bet (spec line 43: "the counterexample is the gradient") is that a *minimal localized
input* is a usable descent direction, whereas a coarse summary is not.

## How it applies here

This axis is the second conjunct of the [depth-vs-breadth conditional](depth-vs-breadth-conditional.md):
depth pays off only when the falsifier returns a *localized* gradient. The v2 build made
granularity a **dial** — but the dial lives on the **CEGIS loop**, not the falsifier. The
v2 build contract (§3, `docs/superpowers/specs/2026-06-20-v2-build-contract.md`) specified a
`falsify(…, gradient_mode=…)` parameter; the implementation diverged, and per the wiki
authority rule the code wins. The actual `falsify()` (`verifier/falsify.py` line 64) takes a
boolean `localize_oracle_fail`, **not** a `gradient_mode`; the coarse/minimal distinction is
made by `verify_refine` in `verifier/cegis.py`.

`verify_refine(generate, refine, …, gradient_mode=None)` (`verifier/cegis.py` line 119):

- **Both A/B arms localize.** `localize = gradient_mode is not None` (line 143), and every
  round calls `falsify(…, localize_oracle_fail=localize)` (line 164). On oracle-fail that
  fires the differential rung (`properties.find_counterexample`, which Hypothesis-shrinks)
  to obtain a concrete minimal failing input — for the coarse arm too. The MVP (no A/B,
  `gradient_mode=None`) does **not** localize, so it stays at the suite-level CE.
- **The coarse arm is coarsened *after the fact*.** When `gradient_mode == "coarse"`,
  `verify_refine` replaces the concrete CE with `_coarsen_ce(ce)` *before* handing it to
  `refine()` (lines 215–217) — it strips the input back to a suite-level summary. The
  minimal arm passes the shrunk CE through unchanged. So the difference is **what `refine()`
  sees**, produced by post-hoc coarsening, **not** by the coarse arm skipping the
  differential rung.

The decisive isolation (v2 build contract §9.5): **both arms run the identical differential
search** (identical verifier compute); they differ *only* in what is handed to `refine()`
— ARM-coarse gets the post-coarsened suite summary, ARM-minimal gets the shrunk input. That
removes the compute asymmetry and isolates input-localization from diagnosis-richness. Both
arms start from a deep-copied identical candidate (paired same-start, `initial_cand_src`),
bank the same full CEs, and share the budget M.

The theory backing the bet is from oracle-guided synthesis (Jha 2010): a **distinguishing
input guarantees ≥1 candidate eliminated**, while an arbitrary/suite-level signal
guarantees nothing — which is why coarse feedback can leave refinement undirected or
regressing.

!!! note "Granularity caveat (in the deliverable)"
    The "minimal" CE is a *minimal divergence* between candidate and reference, **not
    provably the same defect** the oracle flagged (v2 contract §9.6). The A/B still cleanly
    measures concrete-input vs suite-level feedback, which is the intended novelty.

## What the runs showed

The instrument is **valid** — the arms demonstrably diverged (2/4 trials in v2). On final
quality, minimal beat coarse (v2: 0.80 vs 0.62; weak, N=4). But this is a **proxy**: in
both v2 and v3 *convergence was degenerate* (nothing fully converged within M), so the
literal "does finer granularity converge in fewer iterations?" question stayed open — see
[Granularity → Convergence Efficiency (Open)](granularity-convergence-efficiency-open.md).

!!! note "Low-N caveat"
    First-measurement results (v2 N=4, v3 N=12), one task (mini_sql), one model
    (Haiku-4.5). Directional only.

## Where it appears in the stack

- [CEGIS Loop](../components/cegis-loop.md) — `verify_refine` owns the `gradient_mode` dial: it sets `localize_oracle_fail` on `falsify` and applies the coarse/minimal distinction itself via `_coarsen_ce` (cegis.py lines 143, 164, 215). This is where the `run_v2_gradient_ab` paired probe runs.
- [Falsifier (multi-rung)](../components/falsifier.md) — exposes `localize_oracle_fail` (a boolean), which fires the differential rung on any failing candidate; it does **not** see `gradient_mode`.
- [Property / Differential Checks](../components/property-differential.md) — `find_counterexample` does the shrinking that produces the minimal input.
- [Re-architect the Input-Level Rung (v2)](../decisions/rearchitect-falsify-input-rung.md) — the decision to fire the differential rung on *any* failing candidate.

## Key distinctions

- **Granularity ≠ feedback *source*.** Prior art varies the *source* (self vs external) or
  *spatial* granularity (which line/function). This axis varies **signal resolution within
  one execution oracle, source held fixed** — that is the project's specific, literature-open
  wedge ([granularity → convergence efficiency](granularity-convergence-efficiency-open.md)).
- **Granularity ≠ depth.** Depth is *whether* you iterate; granularity is *what* the
  iteration is fed. Coarse-gradient depth can still lose to breadth — that is exactly the
  conditional bet.

## Sources

- `docs/superpowers/specs/2026-06-20-v2-build-contract.md` §3, §9.5, §9.6 (the *specified*
  `gradient_mode` dial and the clean-isolation contract — §3 placed it on `falsify`; the code
  diverged).
- `verifier/cegis.py` (`verify_refine`, lines 143/164/215 — where the dial is actually
  implemented and `_coarsen_ce` is applied), `verifier/falsify.py` (line 64 — the
  `localize_oracle_fail` boolean it really exposes), and `verifier/experiment_v2.py`
  (`run_v2_gradient_ab` passes `gradient_mode` to `verify_refine`, not `falsify`).
- `docs/superpowers/research/2026-06-20-findings-interpretation.md` (Jha 2010
  distinguishing-input result; the GAP framing).
