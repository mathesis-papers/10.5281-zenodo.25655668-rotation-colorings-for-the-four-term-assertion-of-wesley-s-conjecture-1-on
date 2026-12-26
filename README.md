# Rotation colorings for the four-term assertion of Wesley's Conjecture 1 on Fibonacci gaps, extending Host, Kra and Maass with Zhuravleva's estimate

**Authors:** Haobo Ma, Wenlin Zhang

Wesley's Conjecture 1 (2025, §4.3, p. 16) asserts in part that n(AP_F,4;2) = ∞. This already follows from Zhuravleva's estimate (2011, Theorem 2) and the semicircle construction of Host, Kra and Maass (2014, Lemma 7.4). Extending that construction, we show that a rotation coded by two complementary half-open intervals avoids monochromatic four-term arithmetic progressions with positive Fibonacci difference exactly when its angle is ±β modulo one, where β = (5−√5)/10, and the longer interval has length at most 3(1−3β). This holds for each initial phase. For the first M ≥ 12 positive Fibonacci terms, we give the exact range of angles that work for every phase by extending Zhuravleva's separation analysis down to 1/6.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25655669](https://doi.org/10.5281/zenodo.25655669)
- Concept DOI: [https://doi.org/10.5281/zenodo.25655668](https://doi.org/10.5281/zenodo.25655668)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [wesley-2025-four-term-fibonacci-gap](https://mathesis-omega-research.apps.chrono-ai.fun/papers/wesley-2025-four-term-fibonacci-gap?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Rotation colorings for the four-term assertion of Wesley's Conjecture 1 on Fibonacci gaps, extending Host, Kra and Maass with Zhuravleva's estimate. Mathesis, version 1. https://doi.org/10.5281/zenodo.25655669

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1dfcacd008602c26040f1c4eea932550c5b7fc3e/D5/S3/Arith/Additive/WesleyFibonacciFourTermAvoidance.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1dfcacd008602c26040f1c4eea932550c5b7fc3e/D5/S3/Arith/Additive/WesleyFibonacciFourTermAvoidance.lean) | No public receipt |
| Proposition (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/1dfcacd008602c26040f1c4eea932550c5b7fc3e/D5/S3/Arith/Additive/WesleyFibonacciFourTermAvoidance.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
