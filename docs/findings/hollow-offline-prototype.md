---
title: "The Hollow Offline Prototype"
tags: [provenance, clean-room, offline-self-test, stub-refine, empty-accumulator, finding]
---

# The Hollow Offline Prototype

**Component:** [Reference Generator](../components/reference-generator.md) · [CEGIS Loop](../components/cegis-loop.md) · [Counterexample Accumulator](../components/counterexample-accumulator.md)
**Severity:** Insight

A complete, spec-faithful verifier **already existed** before this project started — in the
sibling repo `Multi_agent/verifier/` — and its only run reported **both falsifiable claims
"HOLD."** But it passed them **hollowly**. This finding records *why* that green run proved
nothing, because it is the entire reason this clean-room MVP exists.

## What happened

The sibling `Multi_agent/verifier/` has every module the spec calls for: `types`, `properties`,
`accumulator`, `coverage`, `mutation`, `falsify`, `cegis`, `generator`, `experiment`. Its sole
execution was an **offline self-test** (`mode: "self-test(offline)"`, "zero LLM cost"). Both
claims registered as holding — and both holds were artifacts of the test setup, not of a
working loop (`docs/superpowers/specs/2026-06-19-rsi-verifier-mvp-design.md` §1.1):

- **Claim 1 "converged" because `refine()` was a stub that copies the known-correct
  reference.** That is a perfect oracle-fix — a file-copy of the answer — **not a model
  reasoning about a counterexample**. *No real model was ever in the loop.* The CEGIS loop
  "closing" is trivially guaranteed when the refiner is handed the correct answer.
- **Claim 2 was a genuine single measurement** (oracle 0.638 → enriched 0.75) **but the
  accumulator was empty** in that run. So it proved *"adding a property rung helps once,"*
  **not** the accumulation mechanism — and it was a one-off before/after **snapshot**, never a
  *trajectory*.

So the premise — *a real model lifted by the loop; a verifier that recursively
self-strengthens* — was **not proven**. A deceptively-green prototype.

## Root cause

Two substitutions, each of which makes a claim pass without exercising what the claim is
*about*:

1. **Stub refiner = answer injection.** Replacing the LLM refiner with a copy of the trusted
   reference removes the only thing Claim 1 tests (does counterexample feedback drive a *real
   model* to improve?). The loop closes because the answer was handed in, not earned.
2. **Empty accumulator = no accumulation.** Claim 2 with an empty store can only measure the
   *static* property rung's one-shot lift — exactly the trap the MVP later names explicitly in
   [MVP 'Verifier > Oracle' is the Static Rung](mvp-claim2-static-rung.md). With nothing
   accumulated, the *recursive* claim is untouched.

## Resolution / workaround

The MVP is the deliberate close of this gap: a **real (Haiku) model in the loop** and a
**genuine recursive trajectory**. Two settled decisions follow directly:

- **Clean-room rebuild** in `Verifier_pre_research` — every module re-authored fresh;
  `Multi_agent/verifier/` is treated as a *reference to learn from, never as proof*. See
  [Clean-Room Staged Rebuild (M0-M2)](../decisions/clean-room-rebuild-staged.md).
- **Staged M0 → M1 → M2** so the live model (M0), both claims for real (M1), and the recursive
  trajectory (M2) are each a separate falsifiable gate — the hollow run conflated all three.

Tellingly, the MVP's own honest results echo the original hollowness from the *other* side:
gate 4 holds only via the [static property rung](mvp-claim2-static-rung.md) (the "+5" is not
accumulation), and gate 5's accumulation trajectory is [flat](mvp-m2-flat-saturation.md). The
hollow prototype warned exactly where the real signal would be thin.

## Lessons

- **A passing self-test can be theater.** "Both claims HOLD" meant nothing once you saw the
  refiner was a file-copy and the accumulator was empty. Always ask *what machine actually ran*.
- **Stub the scaffolding, never the thing under test.** A zero-cost offline twin is fine for
  *wiring* tests; substituting it for the *claim's subject* (the real model, the real store)
  invalidates the claim. The MVP keeps a [reference (zero-LLM) generator](../components/reference-generator.md)
  for wiring only, and runs real Haiku for every claim.
- **Snapshot ≠ trajectory.** One before/after measurement cannot prove a *recursive* property;
  RSI needs a curve across cycles.
- **This is a cross-repo fact the code cannot tell you.** That a *different* repo holds a
  deceptively-green prototype is exactly the kind of non-obvious caveat worth persisting to
  memory.

!!! note "The numbers here are the sibling repo's, not this project's"
    The only figures on this page (Claim 2: oracle 0.638 → enriched 0.75) are the **sibling
    `Multi_agent/verifier/` prototype's** own single offline self-test, quoted from
    `docs/superpowers/specs/2026-06-19-rsi-verifier-mvp-design.md` §1.1 precisely to show *why*
    that run was hollow — they are **not** a measurement produced by this project. The standing
    low-N caveat therefore applies doubly: it was one before/after snapshot (N=1), from a
    *different* repo, with a stub refiner and an empty accumulator. Directional only, and not
    even ours.

## Related

- [Concept: RSI on the Verifier](../concepts/rsi-on-the-verifier.md) · [Concept: Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Concept: Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Concept: Trusted-Reference Validation](../concepts/trusted-reference-validation.md)
- [Component: Reference Generator](../components/reference-generator.md) · [Component: CEGIS Loop](../components/cegis-loop.md) · [Component: Counterexample Accumulator](../components/counterexample-accumulator.md)
- [Decision: Clean-Room Staged Rebuild (M0-M2)](../decisions/clean-room-rebuild-staged.md) · [Decision: Two Falsifiable Success Criteria](../decisions/two-falsifiable-success-criteria.md)
- [Finding: MVP 'Verifier > Oracle' is the Static Rung](mvp-claim2-static-rung.md) · [Finding: MVP M2 Held-Out Trajectory Flat](mvp-m2-flat-saturation.md) — the MVP's own honest echoes of the hollow run's thin spots.
