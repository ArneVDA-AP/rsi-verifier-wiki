---
title: "Clean-Room Staged Rebuild (M0-M2)"
tags: [mvp, milestones, reference-architecture, hollow-prototype, decision]
---

# Clean-Room Staged Rebuild (M0-M2)

**Status:** Implemented (MVP)
**Date/version:** MVP design 2026-06-19 (`docs/superpowers/specs/2026-06-19-rsi-verifier-mvp-design.md`).

## Context

A complete, spec-faithful verifier (types, properties, accumulator, coverage,
mutation, falsify, cegis, generator, experiment) **already existed** in the sibling
project `Multi_agent/verifier/`. But its only run was an **offline self-test**
that "passed" both spec claims *hollowly*: `refine()` was a stub that copied the
known-correct reference (no real model reasoned about a counterexample), and the
accumulator was **empty** in that run. So the premise — that a real model is lifted
by the loop, and that the verifier recursively self-strengthens — had **never
actually been proven** (see [The Hollow Offline Prototype](../findings/hollow-offline-prototype.md)).

The MVP had to close that gap with a real model in the loop and a genuine
recursive trajectory. Two questions had to be settled before any build: *where*
to build, and *in what order*.

## Options

| Question | Option | Why kept / rejected |
|---|---|---|
| Build location | **Reuse / port** `Multi_agent/verifier/` | Rejected — its green self-test is deceptive; porting risks importing the same hollow assumptions and Cate/pi runtime glue. |
| Build location | **Clean-room rebuild** here (chosen) | A dedicated Claude-Code-native home; the sibling code is a *reference architecture to learn from*, every module authored fresh. |
| Sequencing | One big-bang build of all three claims | Rejected — expensive, and a failure anywhere is hard to localize. |
| Sequencing | **Staged M0 → M1 → M2, cheapest-first, each a gate** (chosen) | Each milestone is one falsifiable claim; the cheapest (a handful of Haiku calls) runs first, so wiring breaks surface before the expensive trajectory. |

## Decision

**Clean-room rebuild** in `Verifier_pre_research`, following the *reference
architecture* proven in `Multi_agent/verifier/` but authoring every module fresh.
The three spec claims map to three milestones, built cheapest-first, each a gate:

- **M0 — Proof-of-life** (a handful of Haiku calls): one real Haiku candidate →
  `falsify` → feed the counterexample back via `refine` → re-verify. Gate: a real
  falsify→refine→re-verify transition closes on csvnorm; the
  [coverage gate](../components/anti-gaming-coverage.md) rejects degenerate empties. Proves the
  wiring and the counterexample-as-gradient mechanism work with a *live* model.
- **M1 — Real single cycle** (both claims, for real): Claim 1 (depth beats
  breadth) as a paired A/B of best-of-K vs `verify_refine` at equal budget; Claim 2
  (RSI real) as a single before/after mutation-score snapshot with the accumulator
  **populated from M1's real loop** — the non-empty accumulator the old run never had.
- **M2 — Recursive trajectory** (the actual "self-improves recursively"): a
  [train/exam mutant partition](../components/exam-partition.md) fixed *before* any
  accumulation, then a sequence of cycles where
  [coverage-directed search](../components/active-discovery-search.md) banks
  counterexamples and the held-out mutation score is re-measured each cycle.

The accumulation source in M2 is deliberately **coverage/structure-driven**
(generator-independent), not the generator's own failures — see
[RSI Driven by Coverage](rsi-driven-by-coverage.md) — precisely because the spec
warns that driving RSI only by one generator's failures overfits the verifier to
that generator.

## Consequences

- The reference architecture is reproduced module-for-module: `types`, `oracle`,
  `properties`, `accumulator`, `coverage`, `mutation`, `search`, `exam`, `m2_check`,
  `falsify`, `cegis`, `generator`, `experiment` — each a fresh authoring. This is the
  skeleton every later version (v2 [TaskSpec](taskspec-parameterization-v2.md),
  v3, v4) extends.
- A live `claude -p --model claude-haiku-4-5` generator is a hard precondition for
  M0+; without auth those milestones are blocked.
- The staging gave the project its honest result structure: each milestone is a
  pre-registered falsifiable gate, so a flat or negative outcome is a *finding*, not
  a failure. M2 came out **flat** — the no-new-info saturation in
  [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md).
- The Cate/pi runtime assumptions of the sibling project were explicitly *not*
  carried over (this workspace is Claude-Code-native).

## Sources

- `docs/superpowers/specs/2026-06-19-rsi-verifier-mvp-design.md` (§1.1 honest
  provenance, §2 decisions table, §4 the three milestones).
- `C:/Users/Admin/.claude/projects/.../memory/verifier-rsi-project.md` (the
  cross-repo hollow-prototype caveat; clean-room rebuild decision).

## Related

- Finding: [The Hollow Offline Prototype](../findings/hollow-offline-prototype.md)
- Finding: [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md)
- Decision: [csvnorm as First Target](csvnorm-first-target.md)
- Decision: [RSI Driven by Coverage (Mechanisms 1-3)](rsi-driven-by-coverage.md)
- Decision: [Compose Mature Primitives](compose-mature-primitives.md)
- Component: [Experiment Harnesses (MVP–v4)](../components/experiment-harnesses.md)
- Component: [Train/Exam Mutant Partition](../components/exam-partition.md)
- Concept: [RSI on the Verifier](../concepts/rsi-on-the-verifier.md)
