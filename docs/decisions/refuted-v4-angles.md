---
title: "Refuted v4 Angles"
tags: [v4, adversarial-vetting, novelty, refuted, decision]
---

# Refuted v4 Angles

**Status:** Rejected
**Date/version:** v4 angle-vetting · 2026-06-20

## Context

Before committing v4's direction, a **self-verifying angle-vetting workflow** researched
five orthogonal directions, then adversarially tried to *refute* each one's novelty claim,
and synthesized the survivor (`~/.claude/.../memory/v4-direction-active-cegis.md`). This is
the operating-doctrine playbook working as intended: let adversarial verification **kill**
plausible-but-not-novel-enough angles rather than committing to the first appealing one.

The vetting did exactly that — and notably **overturned the prior favorite.**

## Options

The five angles, and what the adversarial vetting concluded:

| Angle | Verdict | Why refuted / demoted |
|---|---|---|
| Separate-execution-verifier **gap-vs-generator-scale** (the *prior favorite*) | **Refuted** (`novel_after_vetting=false`) | The intersection is crowded: **Mind-the-Gap** (the explicit null), **Aletheia**, **Scaling-Agentic-Verifier**, **CoVerRL**, **Weaver** collectively occupy it. |
| **SQL-equivalence-proving** (Cosette / HoTTSQL) | Demoted | Crowded / low marginal novelty for this project's framing. |
| **Lean / math pivot** | Demoted | Crowded; low marginal novelty for the project's separate-execution-verifier framing. |
| Cross-generator **counterexample transfer** | Kept as **runner-up** | Tests a different spec claim (the CE bank is a reusable asset); de-risk cheaply with the offline twin as "generator B." |
| **Active counterexample search** | **Chosen** | Vetted-novel, maximally thesis-relevant, cheapest-to-falsify — see [v4: Pivot to Active Search](pivot-to-active-search-v4.md). |

## Decision

**Do NOT pursue gap-vs-scale, SQL-equivalence-proving, or the Lean/math pivot in v4** —
all three were refuted or demoted by adversarial vetting as crowded or low-marginal-novelty.
The overturning of the prior favorite (gap-vs-scale) is the headline: it had been the
leading candidate, and the vetting killed it on evidence rather than letting it ride. The
direction that survived is **active counterexample search**, with cross-generator CE
transfer held as the runner-up.

This refutation is **revisitable, not permanent**: the v4 design notes that the refuted
angles could be reconsidered *if* v4's active-search result motivates it (e.g. the Lean
pivot if the function-synthesis domain proves a dead end).

## Consequences

- v4's build effort concentrated on the one vetted-novel angle (active search) instead of
  being diluted across five — the keystone-and-parallelize discipline applied to *research
  angles*, not just code.
- Roughly the kind of attrition the doctrine expects: of five orthogonal angles, three were
  killed/demoted, one became runner-up, one survived as the build direction.
- The refuted angles are kept **visible** here for transparency (the doctrine's "keep
  refuted claims visible") so a future iteration does not silently re-propose gap-vs-scale
  without re-checking the crowding evidence.

## Sources

- `~/.claude/.../memory/v4-direction-active-cegis.md` — the angle-vetting workflow, the
  overturned favorite, and the refuted/demoted list. (The note also names a session-scratch
  report path `tasks/wux6nkd1n.output`, which no longer exists in the repo; the memory note
  preserves the load-bearing content.)
- `docs/superpowers/specs/2026-06-21-v4-active-cegis-design.md` — "What this is NOT" (the
  refuted angles, revisitable only if active-search motivates it).

## Related

- Decision: [v4: Pivot to Active Search](pivot-to-active-search-v4.md) · [Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md) · [Quantum: Keep Binary, Add Graded](quantum-keep-binary-add-graded.md)
- Concept: [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md)
- Finding: [v3 Root Cause: Passive](../findings/v3-root-cause-passive.md)
