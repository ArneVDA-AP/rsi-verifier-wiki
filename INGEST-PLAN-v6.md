# INGEST-PLAN — v6 milestone (RSI-Verifier research-wiki, extend pass)

**Profile:** research-wiki (existing shape). **Code-graph grounding:** OFF (small clean codebase; P1/P2 measured NO-GO at this scale).
**Mode:** delta/extend — 3 new pages + 4 edits + index ingest-log. Not a from-scratch build.
**Authorization:** user pre-approved this work under autonomous operation; proceeding without a blocking sign-off pause. **No `gh-deploy`** (human's call) — build to `--strict` green, then stop.

## Source manifest (authority-tiered)
- **Tier 1 (ground truth):** `verifier/confidence.py`, `verifier/verdict.py`, `verifier/search.py`; the v6 test files; `runs/v6/results_csvnorm.json`, `runs/v6/results_evalplus.json`, `runs/v6/ce_replay_ab.json`; git log `master..build/v6` (commits e195504, 0bef8e4, b7097f8, 470b7ea); the (in-progress) §8 verification from A1/A2.
- **Tier 1 (measured-results prose):** `runs/v6/REPORT.md` §3–§6 (numbers traced to the JSON above).
- **Tier 2 (intent):** `docs/superpowers/plans/2026-06-23-rsi-verifier-v6-deepen-calibrated-verdict.md`.

## Routing decisions (per research-wiki flowchart)
- 3 engineering lessons of the timeout differential (READY handshake / parent-harvests-once / `_collect_pool` cache) = recurring operational traps → **one numbered entry in `findings/engineering-gotchas.md`**, NOT a page.
- csvnorm witness + CE-replay = empirical results tied to the v6 milestone → **new finding pages**.
- "deepen v5 (Π/N + ABSTAIN + CE-replay), not a JEPA-net; v7 GO" = significant choice w/ status → **new decision page** (links the existing `jepa-world-model-parked` rather than duplicating the no-net rationale).
- possibility/necessity + ABSTAIN mechanism = behavior of an existing subsystem → **edit `components/calibrated-verdict.md`** + **update `concepts/verdict-binary-vs-graded.md`** (abstention was "open", now implemented). No new thin concept page.

## NEW pages (3)
| Slug | Bucket | One-line | Tags (structural + topic, all existing) |
|---|---|---|---|
| `findings/v6-csvnorm-witness-brier` | finding | csvnorm open-ended-D witness now *runnable* (timeout fix, 1067 s no hang); AUC `INCONCLUSIVE_BY_CONSTRUCTION` on a bimodal mutant population (n_in_window=7<10); **Brier falls 35× (0.1914→0.0055)** = the real budget-response witness; informativeness pre-gate. | finding, csvnorm, calibrated-verdict, calibration, smc, timeout, subprocess, v6, result |
| `findings/v6-ce-replay-null` | finding | cross-mutant CE-replay A/B = **NULL** (mean fresh-eval delta 0.000 all 5 seeds, Wilcoxon p=1.0, 0 replay-only hits); confirms v4 mutant-specificity; mechanism correct (dedicated test), no transfer at this scale. | finding, counterexample, active-search, ab-test, null-result, v6, v4 |
| `decisions/v6-deepen-calibrated-verdict` | decision | Status: Implemented (v6). Deepen v5 — possibility/necessity pair + first-class ABSTAIN + kill-on-timeout differential + CE-replay — **not** a learned/JEPA net; v7 = GO generator-in-the-loop. | decision, calibrated-verdict, possibility, abstention, timeout, jepa, v6, v5 |

## EDIT existing (4)
| File | Edit |
|---|---|
| `components/calibrated-verdict.md` | Add kill-on-timeout differential (`_phi_stream_timeout`, timeout=violation), possibility/necessity fields (`necessity=1−cp_upper`, `possibility=1−cp_lower`, `residual_width`), first-class `label∈{correct,buggy,abstain}`. Bump **Status → "Shipped (v5); deepened (v6)"**. Add Related → the 2 new findings + v6 decision. |
| `concepts/verdict-binary-vs-graded.md` | abstention/conformal was noted "open" → now **implemented** (first-class ABSTAIN); add the possibility/necessity dual envelope. Link v6 decision. |
| `findings/v5-no-timeout-open-ended-d.md` | Mark the v5 limitation **RESOLVED in v6** (`!!!` note + link to `v6-csvnorm-witness-brier` and the new gotchas entry). Keep the historical v5 account. |
| `findings/engineering-gotchas.md` | Append `## N.` entry: kill-on-timeout subprocess differential — the 3 measured fixes (READY handshake separates startup from per-input timeout; parent harvests inputs once→tempfile; cache `_collect_pool`, 13 s@1024/111 s@8192). Cite commit 0bef8e4 + the numbers. Collection-page entry → no nav/catalog edit. |

## INTEGRATOR (me, after authoring + fact-check)
`mkdocs.yml` nav (+3 pages) · `index.md` ingest-log line + 3 catalog rows · inbound reciprocal links into existing pages not otherwise edited (`active-discovery-search`, `jepa-world-model-parked`, `v5-calibrated-verdict`, `calibrated-confidence-verdict`) · `mkdocs build --strict` gate.

## Gates
adversarial fact-check vs source (Sonnet, fresh) → `mkdocs build --strict` green (I re-run) → propagation → re-build. Page count 84 → **87**.
