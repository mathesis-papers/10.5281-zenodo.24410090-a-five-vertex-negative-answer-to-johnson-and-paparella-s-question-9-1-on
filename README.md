# A five-vertex negative answer to Johnson and Paparella's Question 9.1 on Hadamard-closed spectral polyhedra

**Authors:** Haobo Ma, Wenlin Zhang

Question 9.1 of Johnson and Paparella, Perron similarities and the nonnegative inverse eigenvalue problem, arXiv:2409.07682v4, Section 9, p. 27, has a negative answer for both polyhedral cones and polytopes. For every integer m >= 1 we construct a rational polygon with m+4 edges whose lift to x_0=1 and conical hull are closed under coordinatewise multiplication and contain the all-ones vector. Every vector in the polygonal lift is the spectrum, in a fixed coordinate order, of a symmetric stochastic matrix with a common eigenbasis. Neither set is the complete spectratope or spectracone of any complex 3-by-3 matrix: the diagonal entries and trace obstruct the required facets away from the identity. The five-vertex case already fails these constraints. Cartesian products give full-dimensional counterexamples in every coordinate size n >= 3. With boundary in the source's complex Euclidean space or its first-coordinate affine hyperplane, Conjecture 9.2 also fails: (1,0,...,0) is a boundary stochastic spectrum but is not radially extremal.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24410091](https://doi.org/10.5281/zenodo.24410091)
- Concept DOI: [https://doi.org/10.5281/zenodo.24410090](https://doi.org/10.5281/zenodo.24410090)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [jp2025-hadamard-closure](https://mathesis-omega-research.apps.chrono-ai.fun/papers/jp2025-hadamard-closure?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A five-vertex negative answer to Johnson and Paparella's Question 9.1 on Hadamard-closed spectral polyhedra. Mathesis, version 2. https://doi.org/10.5281/zenodo.24410091

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/e277c80d045570daf43bd03b4e313f7ce457b4e2/D5/S0/FiniteGeometry/Polytopes/JohnsonPaparellaHadamardPolyhedraRefutation.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/e277c80d045570daf43bd03b4e313f7ce457b4e2/D5/S0/FiniteGeometry/Polytopes/JohnsonPaparellaHadamardPolyhedraRefutation.lean) | No public receipt |
| Lemma (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/e277c80d045570daf43bd03b4e313f7ce457b4e2/D5/S0/FiniteGeometry/Polytopes/JohnsonPaparellaHadamardPolyhedraRefutation.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/e277c80d045570daf43bd03b4e313f7ce457b4e2/D5/S0/FiniteGeometry/Polytopes/JohnsonPaparellaHadamardPolyhedraRefutation.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/e277c80d045570daf43bd03b4e313f7ce457b4e2/D5/S0/FiniteGeometry/Polytopes/JohnsonPaparellaHadamardPolyhedraRefutation.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/e277c80d045570daf43bd03b4e313f7ce457b4e2/D5/S0/FiniteGeometry/Polytopes/JohnsonPaparellaHadamardPolyhedraRefutation.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
