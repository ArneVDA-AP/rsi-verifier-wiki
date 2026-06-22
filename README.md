# RSI Verifier Wiki

Documentation for the **RSI Verifier** — a standalone, execution-grounded, self-improving
verifier built on CEGIS (counterexample-guided inductive synthesis). It hunts for inputs where an
LLM-generated candidate is wrong, banks those counterexamples permanently, and drives refinement
until none are found; the recursive self-improvement lives on the *verifier*, not the generator.

**Live site:** https://arnevda-ap.github.io/rsi-verifier-wiki/

Covers the architecture, every component, the design decisions (MVP → v2 → v3 → v4), and the
empirical findings (including the pre-registered null results). Built with MkDocs Material; see
`CLAUDE.md` for the maintainer contract.

## Build locally

    pip install mkdocs-material
    mkdocs serve            # http://127.0.0.1:8000
    mkdocs build --strict
