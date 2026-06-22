# Verifier Wiki — Proposed Ingest Plan (for sign-off)

> **Status: AWAITING SIGN-OFF.** No wiki page is written until the plan is confirmed (this is the
> ingest workflow's "output the planned page list and wait" gate). Built by a 6-reader →
> synthesize → completeness-critic workflow over the full repo corpus; all source paths verified
> present on disk. Layer 1 only (synthesized MkDocs wiki), English-only, full-repo sources.

---

## 1. Source corpus (the `raw/` manifest)

| Group | Source | Contributes |
|---|---|---|
| **Spec (authority)** | `uploads/rsi-verifier-final-spec.md` | CEGIS loop, independence ladder, RSI-on-verifier, scope boundary, two falsifiable success claims, mechanisms 1–4. |
| **Spec (authority)** | `uploads/NOTE-autoverify-grounded-oracle.md` | Oracle grounding-strength classification; auto-verify as tier-1 grounded execution. |
| **Spec (intent, stale)** | `CLAUDE.md` (root) | Scope/intent. ⚠️ "no application code exists yet" line is **stale** (code exists). |
| **Code (ground truth)** | `verifier/*.py` (22 modules) + `verifier/tasks/*.py` + `verifier/tests/` | The actual engine, four task adapters, 28-file offline suite. |
| **Code (scaffold)** | `task/**` (PROBLEM.md, acceptance/, references, evalplus/, fixtures/) | Frozen-oracle acceptance scaffold, freeze harnesses, benchmark materialization. |
| **Design (intent)** | `docs/superpowers/specs/*.md` (5), `plans/*.md` (6) | MVP/v2/v3/v4 design + build-contracts + TDD plans. Intent, superseded by what shipped. |
| **Research (intent/evidence)** | `docs/superpowers/research/` (4 md + 2 json) | benchmark-replacement, findings-interpretation, v2-design, bird-readiness, evalplus-headroom. |
| **Empirical (ground truth)** | `runs/REPORT.md`, `runs/results*.json`, `runs/v2|v3|v4/**`, `runs/frozen.json` | MVP/v2/v3/v4 measured results, frozen-oracle sha, git sha, survivor diagnostic, calibration. |
| **Memory (ground truth, dated)** | `~/.claude/projects/…/memory/` (index + 12 topic files) | Durable rationale, decisions, gotchas. Index = current-state; topic files = point-in-time. |
| **Research (standalone)** | `research/quantum-verifier-vs-binary.md` | Quantum-vs-binary verdict + classical graded/abstain recommendation. |

**Authority order (governs every conflict):**
1. **Ground truth** = authoritative spec (`uploads/`) **+ verified results** (`runs/`) **+ git/memory index** for current state. When intent and reality disagree, **code + a green run win**.
2. **Intent, superseded by reality** = `docs/superpowers/` plans/specs + dated memory topic files. They explain *why*; they don't establish current state. The root `CLAUDE.md` "no code yet" line is explicitly stale.
3. Cite **source files, not memory line numbers**, for load-bearing claims (re-checked at ingest).

**Referenced-but-absent (no page invented):** `MVP-SPEC.md`, the `orch-eval` harness, `verifier-component-spec.md` — appear only as "referenced, external, superseded" in the changelog.

---

## 2. Controlled tag vocabulary

~65 domain tags (deduplicated, lowercase-hyphenated; near-duplicates merged), e.g.:
`rsi-verifier` · `cegis` · `execution-grounding` · `counterexample-accumulation` · `falsifier` ·
`independence-ladder` · `frozen-oracle` · `mutation-testing` · `equivalent-mutant` ·
`property-based-testing` · `differential-testing` · `coverage-directed-search` ·
`passive-vs-active-verifier` · `line-coverage` · `anti-gaming` · `depth-vs-breadth` ·
`gradient-granularity` · `convergence-efficiency` · `best-of-k` · `weak-oracle` ·
`headroom-calibration` · `train-exam-split` · `pre-registered-verdict` · `wilcoxon` ·
`bootstrap-ci` · `honesty-guards` · `machine-safety` · `task-spec` · `csvnorm` · `mini-sql` ·
`mini-sql-py` · `evalplus` · `bird-sql` · `bigcodebench` · `haiku-4-5` · `claude-p` · `llm-judge` ·
`different-machine-leverage` · `rsi-soundness` · `metamorphic-testing` · `smt` · `fuzzing` ·
`conformal-prediction` · `quantum-verifier` · `watchdog-verifier` · `self-regulated-learning` ·
`formally-checkable-domains` · `trusted-reference-validation` · `gate-0-survivor-killability` …

**Structural tags** (exactly one per page): `architecture` · `component` · `concept` · `decision` · `finding`.

---

## 3. Planned pages

Counts reflect the critic-adjusted set (see §3f for what changed). **Full-fidelity total ≈ 78;
Lean target ≈ 60** (see §5 Q1 — the main lever).

### 3a. Components (17)
`cegis-loop` · `falsifier` · `counterexample-accumulator` · `mutation-engine` (+ equivalent-mutant filter) · `active-discovery-search` (`discover()`) · `line-coverage-tracer` · `oracle-harness` · `property-differential` · `anti-gaming-coverage` · `reference-generator` · `mutation-fitness-checksets` (`m2_check`) · `exam-partition` · `task-spec-contract` · `core-types` · `calibrate-v4` · `tasks-and-benchmarks` (csvnorm→mini_sql→mini_sql_py→evalplus) · **`experiment-harnesses`** (MVP/v2/v3/v4 runners + `stats.py`) *(NEW, split from architecture per critic)*.

### 3b. Concepts (19)
`cegis` (project-framed only) · `rsi-on-the-verifier` · `execution-grounding` · `different-machine-leverage` · `formally-checkable-scope-boundary` · `independence-ladder` · `frozen-oracle-anchor` · `counterexample-accumulation` · `mutation-score-fitness` · `equivalent-mutant-problem` · `coverage-anti-gaming` · `depth-vs-breadth-conditional` · `gradient-granularity` · `granularity-convergence-efficiency-open` (Jha-Seshia) · `passive-vs-active-search` (canonical spine page) · `rsi-soundness-non-vanishing-grounding` · **`trusted-reference-validation`** *(NEW per critic — unifies manifest-gate + poison-label findings)* · `verdict-binary-vs-graded` *(merged the two quantum-report concepts)* · `watchdog-terminal-verifier-vision`.

### 3c. Decisions (22, each with Status)
Fixed/posture: `scope-formally-checkable-only` · `compose-mature-primitives` · `two-falsifiable-success-criteria` · `rsi-driven-by-coverage` · **`verifier-never-calls-llm`** *(NEW invariant per critic)* · `defer-formal-specmining-llmjudge`.
Implemented: `clean-room-rebuild-staged` (MVP @ec40bfb) · `csvnorm-first-target` · `custom-ast-mutation-engine` · `taskspec-parameterization-v2` · `rearchitect-falsify-input-rung` · **`falsify-rung-order`** *(NEW — why rung 5 before 3)* · `mini-sql-escalation` · `mini-sql-py-reenable-mutation` · `evalplus-over-bird` · `v4-two-part-calibration-gate`.
Superseded/in-flight: `v3-prove-the-claims` (Superseded→v4) · `pivot-to-active-search-v4` (Adopted, result pending) · `adopt-documented-benchmark` (EvalPlus saturated→escalate) · `watchdog-layer-deferred` (v5+) · `refuted-v4-angles` (Rejected) · `quantum-keep-binary-add-graded` (Decided).

### 3d. Findings (17)
Per-run storyline (MVP→v4): `mvp-m2-flat-saturation` · `mvp-claim2-static-rung` · `mvp-coarse-gradient-rung1` · `mvp-depth-outside-validity` · `mvp-bugs-found-by-running` · `hollow-offline-prototype` · `v2-convergence-degenerate` · `v2-weak-one-trial-signal` · `v3-claim1-null` · `v3-claim2-flat-null` · `v3-survivor-diagnostic` · `v3-root-cause-passive` · `v3-verdicts-hold-adversarial` · `evalplus-mbpp-saturated` · `v4-ab-smoke-null` · `bird-gold-sql-noise` · `engineering-gotchas` (one page, sub-section per gotcha: sys.path `types.py` shadow, `scoped_tempdir`, coverage-on-reference, Windows utf-8, deliverable-path hygiene, mutation-index identity, Wilcoxon n<10, atol-overfire, nohup-harness gotcha, iso8601 poison labels, …).

### 3e. Overview + index (2)
`architecture.md` (the CEGIS data-flow `verify_refine → falsify[rungs 1/3/4/5] → accumulator → refine`, independence ladder, `mutation_score` fitness loop, all via `TaskSpec`; **mermaid** diagram; `verifier/tests/` documented here as a section) · `index.md` (tag index + page directory + MVP→v2→v3→v4 storyline + ingest changelog).

### 3f. Critic adjustments applied
**Adds:** `experiment-harnesses` component; `trusted-reference-validation` concept; `verifier-never-calls-llm` + `falsify-rung-order` decisions; `verifier/tests/` + held-out-half design get homes (architecture / tasks page). **Merges:** `atomic-verdict-binary` + `graded-abstain-verdict` → `verdict-binary-vs-graded`; dropped standalone `research-while-building-srl` (→ index preamble); `passive-vs-active-search` marked canonical (decision + finding back-link to it); `stats.py` → experiment-harnesses, `_tmpscope.py` → honesty-guards section.

---

## 4. Proposed scaffold

```
wiki/
├── mkdocs.yml                     # MkDocs Material, English-only (search + tags), mermaid, admonitions — NO i18n
├── CLAUDE.md                      # wiki maintainer contract (ported from the security-project template,
│                                  #   English-only; verslag-authority → "verified-results + git + memory authority")
└── docs/
    ├── index.md                   ├── architecture.md         (mermaid)
    ├── components/ (17)           ├── concepts/ (19)
    ├── decisions/ (22)            ├── findings/ (17)
    └── tags.md
```

`mkdocs.yml`: Material theme (light/dark toggle), `search` + `tags` plugins (no i18n/static-i18n),
markdown extensions `admonition`, `pymdownx.details`, `pymdownx.superfences` (mermaid custom fence),
`toc: permalink`, `attr_list`, `tables`. Build locally with `mkdocs build`; **no deploy without explicit OK** (system hard rule).

---

## 5. Open questions (need your call)

1. **Page-count / granularity lever** — full fidelity ≈78 vs lean ≈60 (fold per-run findings into version-storyline pages + granular v4 decisions into parents). *Main decision.*
2. **Stale root `CLAUDE.md`** — fix the one stale line, document-in-wiki-only, or leave it.
3. **v4 is genuinely in-flight** — every v4 decision/finding page carries an "adopted, result pending / smoke only" badge so the wiki never overclaims v4 as proven. *(Applied by default.)*
4. **Low-N caveat** — MVP N=5, v2 N=4, v3 N=12, v4 smoke N=2, one model (Haiku-4.5): a standing "directional, not robust" admonition on every Findings page. *(Applied by default.)*
