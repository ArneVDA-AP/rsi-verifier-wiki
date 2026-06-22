---
title: "v3 Verdicts Hold Under Adversarial Re-Check"
tags: [v3, adversarial-verification, reproducibility, instrument-validity, finding]
---

# v3 Verdicts Hold Under Adversarial Re-Check

**Component:** [Experiment Harnesses](../components/experiment-harnesses.md) · [CEGIS Loop (verify_refine)](../components/cegis-loop.md)
**Severity:** Insight (the negatives survive an independent attempt to refute them — they are real, not harness artifacts)

!!! note "Low-N caveat"
    The re-check confirms the **v3 measurements** (Claim-1 N=12; Claim-2 5 cycles, 100
    mutants; one task mini_sql, one model Haiku-4.5). It validates that the numbers are
    *real and correctly computed* — it does **not** raise N. The verdicts remain
    **directional, not robust.**

## What happened

Per the project's adversarial-verification discipline (independent agents *try to refute*
each load-bearing claim, default to "false" when uncertain), an independent self-verifying
workflow stress-tested all three v3 verdicts against the **actual code + data** and
**reproduced the load-bearing facts directly** (`runs/v3/REPORT.md`):

- **[Claim-1 NULL]** Wilcoxon **W = 7.5 / p = 0.160** and the bootstrap CI
  **[−0.006, +0.139]** reproduced **byte-exact**.
- **[Claim-2 flat]** the accumulated check-set genuinely **replays the banked CEs against
  the Python reference** — so the flat mutation score is **real, not a wiring bug**; the
  check-set is doing the work it claims.
- **[Gate-0]** the survivor set used by the diagnostic **matches the Claim-2 baseline** —
  the 19 survivors are the same population in both analyses.

**All three verdicts hold. No verdict-changing confound was found.**

## Root cause

The verdicts hold because the **instrument is sound**:

- the mini_sql evaluator is validated **100% vs sqlite over 60,051 cases** (frozen
  manifest), so the oracle is trustworthy;
- the statistics are paired (Wilcoxon signed-rank + bootstrap), appropriate for N=12
  paired trials;
- mutation runs are bounded with a run-scoped temp dir.

The negatives are therefore about the **hypotheses on this task**, not about harness bugs.

## Resolution / workaround — reporting-accuracy fixes it surfaced

The re-check did not flip any verdict, but it surfaced three **reporting / latent** issues,
all incorporated:

1. **Claim-1 framing corrected (over-claim).** *"Depth wins wherever headroom exists"* was
   an over-claim — it's a **directional tendency** (breadth won 2 of the 8 non-tied trials,
   at non-ceiling scores). Downgraded in [v3 Claim-1 Null](v3-claim1-null.md).
2. **Latent harness weakness (v4 fix).** `mini_sql._canonical()` compares `ORDER BY`
   results **order-sensitively**, so tied sort keys can yield a *spurious* counterexample.
   Not the dominant signal here (per-round pass-rate gains confirm the CEs hit real bugs),
   but v4 should add a stable secondary sort (`repr(row)`) within ORDER BY tiers
   ([engineering gotchas](engineering-gotchas.md)).
3. **Cosmetic artifact bug.** `results_claim2.json`'s `new_ces` field reports pre-dedup
   *attempts* (4/cycle), not unique additions (0 in cycles 3–4). The score uses the 8
   unique CEs and is unaffected; the field merely understates accumulation saturation.

## Lessons

- **Adversarial re-check is how a negative earns trust.** Because an independent pass tried
  to break the verdicts and reproduced the load-bearing numbers instead, the v3 negatives
  can be reported as *findings* rather than *suspected bugs*. This is the project's hallmark.
- **Reproducing the mechanism matters more than reproducing the number.** Confirming the
  check-set *actually replays CEs against the reference* is what rules out the most
  dangerous confound (a flat score caused by silently broken wiring).
- A re-check that finds *only* reporting/latent issues — and flips no verdict — is the
  healthy outcome: it hardens the claim and feeds a concrete fix list to the next version.

## Related

- [v3 Claim-1 (Depth>Breadth) Null](v3-claim1-null.md) — the framing this re-check corrected.
- [v3 Claim-2 (RSI Real) Flat/Negative](v3-claim2-flat-null.md) — confirmed real (CEs genuinely replay).
- [v3 Gate-0 Survivor Diagnostic](v3-survivor-diagnostic.md) — survivor set matches the Claim-2 baseline.
- [v3 Root Cause: The Verifier Is Passive](v3-root-cause-passive.md) — the unifying diagnosis the re-check leaves standing.
- [Engineering Gotchas](engineering-gotchas.md) — the ORDER-BY canonicalization weakness and the `new_ces` artifact.
- [v3: Prove the Claims](../decisions/v3-prove-the-claims.md) — the pre-registration the re-check audits against.
- [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Independence Ladder](../concepts/independence-ladder.md) — why the instrument is trustworthy.

## Sources

- `runs/v3/REPORT.md` — the "Verification (adversarial re-check) — verdicts HOLD" section and its three reporting-accuracy fixes.
