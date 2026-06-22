---
title: "Frozen-Oracle Anchor"
tags: [frozen-oracle-anchor, oracle, calibration, spec-as-ceiling, concept]
---

# Frozen-Oracle Anchor

The **frozen-oracle anchor** is the human-authored acceptance suite, hashed and made
immovable *before* any candidate is generated. It is rung 1 of the
[independence ladder](independence-ladder.md) and the one check in the whole system that
is **calibration-free**: it is ground truth, immune to model bias, and never edited once
frozen. Everything else in the verifier is trusted only insofar as it agrees with this
anchor.

## How it applies here

A self-improving verifier has a structural danger the spec calls **spec-as-ceiling**: you
verify against the *accumulated* spec, never true intent, so a wrong property yields a
"confidently-wrong verifier" (`uploads/rsi-verifier-final-spec.md` §5). The mitigation is
to pin one immovable reference that all mined, generated, or accumulated checks are
subordinate to. That reference is the frozen oracle.

The freeze is mechanical, not a promise. `task/acceptance/freeze_acceptance.py` is run
**once**, after the suite is authored and before any implementation work, and it:

- computes a **SHA-256** of `test_acceptance.py` and `conftest.py`;
- counts the tests, split into `happy` and `edge` markers;
- writes `runs/frozen.json` with `{frozen: true, acceptance_test_sha256, files, test_count,
  happy, edge, frozen_at, validation, note}`.

The recorded `validation` field is the freeze's own acceptance criterion: a fresh
reference built *blind to the tests* passes 100%, and a deliberately broken reference
(BOM-strip neutered) fails at least one edge test. That two-sided check is what licenses
freezing the suite as "the immovable rung-1 anchor." The `note` field states the rule
plainly: **read-only after freeze — objections to a test go in `REPORT.md`, never edits
to the suite.**

## Why "frozen," specifically

Freezing buys two things the verifier needs:

1. **A non-vanishing grounding.** Self-improvement is only sound while the verifier keeps
   a grounding it cannot rewrite to suit itself. The frozen suite is exactly that
   un-gameable anchor — see
   [RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md).
2. **Tamper-evidence.** The SHA-256 in `runs/frozen.json` means any later edit to the
   suite is detectable, so the anchor cannot silently drift toward whatever the generator
   happens to produce.

In the falsifier, the anchor is consulted first: `verifier/falsify.py` runs the oracle
(rung 1) before anything else and short-circuits to `FALSIFIED` the moment the candidate
fails the frozen suite or cannot be scored by it.

## Key distinctions

- **Anchor ≠ ceiling on quality.** The oracle is the *floor of correctness* (must-pass),
  not a cap on how good a candidate can get. The verifier's strength is measured
  separately by [mutation score](mutation-score-fitness.md), not by the oracle pass-rate.
- **Anchor ≠ the only rung.** A candidate that passes the frozen suite is *not* declared
  correct — it is merely "not yet falsified at rung 1," and the falsifier proceeds to the
  accumulator and property rungs. The oracle is necessary, not sufficient.
- **Calibration is one-directional.** Every lower/generated rung is calibrated *against*
  the oracle (track precision/recall vs the frozen suite, spec §6). The oracle is never
  calibrated against anything — that is what "ground truth" means here.

## Where it appears in the stack

- [Oracle Harness (frozen suite)](../components/oracle-harness.md) — the runner.
- [Falsifier (multi-rung)](../components/falsifier.md) — consults the anchor first.
- [csvnorm as First Target](../decisions/csvnorm-first-target.md) — the first frozen suite.
- [Clean-Room Staged Rebuild (M0-M2)](../decisions/clean-room-rebuild-staged.md) — freeze
  happens in the staged build, blind to candidates.

## Related concepts

- [Independence Ladder](independence-ladder.md)
- [RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md)
- [Execution Grounding](execution-grounding.md)
- [Trusted-Reference Validation](trusted-reference-validation.md)
- [Counterexample Accumulation](counterexample-accumulation.md)

## Sources

- `uploads/rsi-verifier-final-spec.md` §4 (rung 1 anchor), §5 (spec-as-ceiling mitigation),
  §6 (oracle is calibration-free; lower rungs calibrated against it).
- `task/acceptance/freeze_acceptance.py` (SHA-256 freeze, happy/edge counts, `runs/frozen.json`,
  the read-only-after-freeze rule and two-sided validation).
