# T5 Post-Pilot Validation

- **Validation date:** 2026-12-23
- **Scope:** Phase 1 of the post-T5 execution. Validates the existing T5 brief, seven reading notes, learning roadmap, and novelty audit without modifying any original T5 file.
- **Method:** manual cross-check of the T5 brief against the seven reading notes and the two Phase 0 audits; arXiv MCP metadata re-check of the six arXiv identifiers; a reproducible finite-difference check of the proposed double-well Hamiltonian using Python/NumPy/SciPy; no model training, no dataset generation, no file outside `research_workspace/`.
- **Evidence labels:** `Explicit`, `Inferred`, `Recommendation` as defined in `POST_T5_EVIDENCE_AUDIT.md`.
- **Original T5 files:** preserved unchanged. Corrections and qualifications are recorded here only.

## 1. Decision

**Decision: PROCEED AFTER REVISION.**

`[Recommendation]` The T5 direction is scientifically defensible and low-compute, and its novelty claim is already appropriately qualified. Two bounded revisions are required before implementation:

1. Replace the unqualified phrase "near-degenerate tunneling doublet" with the measured statement: at `λ = 0` the two lowest states form a **small-gap tunneling doublet** with `E₁ − E₀ = 0.0686` (dimensionless units), about 35× smaller than the next gap `E₂ − E₁ = 2.404`, but **not** an exact degeneracy.
2. Revise gate **G1**: the proposed `N = 1200` reference grid does not meet the stated median relative energy threshold (`1.5 × 10⁻⁵` vs required `< 1 × 10⁻⁵`) over a dense `λ` grid. Use `N = 2400` as the reference grid (its `N = 2400` vs `N = 4800` difference is `3.8 × 10⁻⁶` median, `7.2 × 10⁻⁶` max) or revise the gate explicitly.

`[Recommendation]` Optional robustness addition (not a blocker): report a basis-invariant two-state subspace overlap (principal angles or projector overlap) alongside single-state infidelity near `λ = 0`, because the doublet gap is small enough that small state errors can mix the two doublet components even though the gap is well above the reference discretization error.

### Minimum defensible T5 contribution

`[Recommendation]` A **reliability and calibration protocol** for a single parameter-conditioned, physics-only PINN ensemble that tracks the two lowest eigenstates of a 1D tilted double well under sparse `λ` sampling and held-out potential perturbations: leak-free train/calibration/test/OOD splits, finite-difference reference certificate, calibration metrics (coverage, ECE, NLL, interval score), and failure-detection analysis. The contribution is not a new deterministic eigensolver, not the PINN loss, and not deep ensembles.

### Evidence that could invalidate T5

- A directly overlapping study found in the milestone literature refresh (gate G0).
- Failure of the revised reference-convergence gate (G1) or inability to train a sane baseline (G2).
- Uniformly good calibration with no meaningful failure signal in any regime (G3/G4 fail) — would force reframing as a negative/null benchmark or pausing.
- Ensembles that cannot be trained within free/local compute (G5).

## 2. Verification Checklist (12 Required Items)

| # | Check | Verdict | Evidence and notes |
|---|---|---|---|
| 1 | Seven cited papers correctly identified | **Pass** | arXiv MCP `get_abstract` re-checked titles/authors/dates for 2211.04607, 1711.10561, 1612.01474, 2505.24194, 2609.22189, 2612.16017; Vitoria et al. (2026) title/DOI verified from the local 21-page publisher PDF. Minor metadata notes: Mahmood et al. (2026b) arXiv author strings contain OCR-like suffixes ("Mahmooda", "Mahmoudc") — the reading note's corrected names match the PDF byline; Wu et al. published title capitalisation differs from arXiv v1, already recorded. |
| 2 | Important equations and claims match the original papers | **Pass with stated limitation** | Reading notes record Eq. (1)–(3) of Mattheakis et al., Eqs. (7), (11)–(21), (34)–(37) of Vitoria et al., Eqs. (4)/(6) of Raissi et al., Eq. (1) and ensemble variance formulas of Lakshminarayanan et al., Eqs. (1)–(26) of Wu et al., Eqs. (1)–(9)/(15)/(22) of Mahmood et al. (2026a), and Eqs. (1), (5), (6), (9), (10) of Mahmood et al. (2026b) against extracted PDF text. No page-image re-check was performed in this validation; equations were checked in extracted text, so subscripts/signs may still need PDF-page verification before quotation. This limitation is already recorded in the T5 notes and `POST_T5_EVIDENCE_AUDIT.md`. |
| 3 | Numerical values extracted from tables are correct | **Pass for T5 design; caveat retained** | T5 design decisions do not depend on table numbers. The only table-dependent notes are Mahmood et al. (2026a) Tables I–III, whose unresolved table-note caveats are already flagged; those numbers are not used in the T5 brief's design or thresholds. Mahmood et al. (2026b) values are used only qualitatively (seed failure counts), not as thresholds. |
| 4 | Closest competing papers represented fairly | **Pass** | Vitoria et al. is credited with degeneracy/subspace/symmetry/avoided-crossing tracking and 20/50-seed stability; Wu et al. with strong deterministic multi-state 1D accuracy; Mattheakis et al. with parametric eigen-surfaces and the non-variational energy-head observation. The notes record their limitations (no calibrated UQ, no sparse-`λ` amortised tracking, no perturbation-shift study) consistently with the source texts. |
| 5 | Novelty statement appropriately qualified | **Pass** | The brief states only "no directly overlapping study was found in the searched sources"; it explicitly disclaims proof of novelty, records 11 adjacent abstract-only candidates, and lists the closest calibration-adjacent work (Mahmood et al., 2026b) with the different uncertainty object. Gate G0 requires a refresh at milestone. |
| 6 | Proposed double-well potential demonstrates required spectral behaviour | **Pass with revision** | Numerical check (Section 3): double well confirmed; lowest two states are a tunneling doublet with minimum gap `E₁ − E₀ = 0.0686` at `λ = 0`; gap grows to `1.76` at `λ = ±1`; next gap `E₂ − E₁ = 2.404` at `λ = 0`. The required "demanding region near `λ = 0`" exists in the sense of a small gap, but "near-degenerate" must be quantified as above. |
| 7 | Exact degeneracy, near-degeneracy, and avoided crossings distinguished | **Needs revision** | The T5 brief uses "near-degenerate" without definition and does not explicitly separate (a) exact degeneracy (zero gap, subspace required), (b) small-gap tunneling doublet (nonzero gap, single-state identity well defined), and (c) avoided crossing (gap minimum with branch-character exchange). Numerical check: at `λ = 0` the gap is nonzero (`0.0686`), so no exact degeneracy; the two lowest levels are a parity doublet whose gap is minimal at `λ = 0` and increases monotonically with `|λ|`; there is no level crossing. Recommended wording: "small-gap tunneling doublet at `λ = 0`, gap `≈ 0.0686`, no exact degeneracy." |
| 8 | Eigenfunction phase ambiguity handled | **Pass** | Brief §6.3 fixes a sign convention only for storage/plotting and states all metrics are phase-invariant; §11 uses infidelity `1 − |⟨ψ|ψ_ref⟩|²` and absolute overlap, both phase-invariant. The numerical check confirms a sign flip between grids gives infidelity `< 5 × 10⁻¹⁰`. |
| 9 | Eigenfunction overlap and subspace comparison used appropriately | **Pass with optional addition** | Single-state infidelity, ensemble pairwise overlap, and orthogonality penalty are appropriate because the two lowest states are non-degenerate (`gap 0.0686`). A two-state subspace overlap (principal angles / projector overlap) is not specified; recommended as a secondary diagnostic near `λ = 0` because of the small gap. No inappropriate use of a single-state overlap for an exactly degenerate subspace was found (T5 has no exact degeneracy). |
| 10 | Ensemble disagreement distinguished from actual prediction error | **Pass** | Brief §4.2 H4 and §11 treat ensemble spread as an uncertainty score, evaluate calibration separately from failure detection, require Spearman/AUROC against actual error, and state that spread is not a Bayesian posterior and may understate error (correlated members). `M = 1` has no spread. |
| 11 | Uncertainty calibration metrics match the regression task | **Pass** | Coverage at nominal 50/90/95%, ECE, Gaussian NLL, interval width, and interval score are standard scalar-regression calibration metrics (Lakshminarayanan et al., 2017 and subsequent literature). Function-space uncertainty (eigenstate) is explicitly exploratory, not given a calibration guarantee. Minor recommendation: pre-register the ECE binning scheme and the denominator floor `ε_E = 10⁻³` is already specified. |
| 12 | Numerical discretization error separated from model uncertainty | **Pass with revision to G1** | Brief §6.3/E1 specifies a convergence certificate and §13.1 states the risk; thresholds are `e_E > 1%` while reference error is `~10⁻⁵`, so failure classification is not contaminated. However, the proposed `N = 1200` vs `2400` check gives median relative energy difference `1.5 × 10⁻⁵` (dense `λ` grid) and `2.19 × 10⁻⁵` (six states at `λ = 0`), exceeding the stated `< 1 × 10⁻⁵` median criterion; max is `2.87 × 10⁻⁵` (passes `< 1 × 10⁻⁴`); eigenvector infidelity difference `~4 × 10⁻¹⁰` (passes `< 1 × 10⁻⁶`). Use `N = 2400` reference (`N = 2400` vs `4800`: median `3.8 × 10⁻⁶`, max `7.2 × 10⁻⁶`) or revise G1. |

## 3. Numerical Verification of the Double-Well Claim

`[Explicit]` (reproducible numerical check performed in this validation, not an experimental implementation)

**Hamiltonian and method.** Dimensionless units `ℏ = m = 1`; `H = −½ d²/dx² + V₀(x; λ)` on `x ∈ [−6, 6]`, Dirichlet boundaries; `V₀(x; λ) = 4[(x/1.5)² − 1]² + λ x/1.5`. Standard three-point central difference with `N` interior grid points; symmetric tridiagonal matrix diagonalised with `scipy.linalg.eigh_tridiagonal`; lowest six eigenvalues. `N = 600, 1200, 2400, 4800`.

**Eigenvalues at `λ = 0`:**

| `N` | `E₀` | `E₁` | `E₂` | `E₁ − E₀` | `E₂ − E₁` |
|---|---|---|---|---|---|
| 600 | 1.7182009832 | 1.7868188354 | 4.1906460695 | 0.0686178522 | 2.4038272341 |
| 1200 | 1.7183030819 | 1.7869273549 | 4.1908660588 | 0.0686242730 | 2.4039387039 |
| 2400 | 1.7183286534 | 1.7869545345 | 4.1909211535 | 0.0686258811 | 2.4039666190 |

- `E₁ − E₀ = 0.06863` at `N = 2400`; `E₂ − E₁ = 2.40397`; the doublet gap is `~35×` smaller than the next gap.
- The gap is `~1.7%` of the barrier height `A = 4` and `~3.8%` of `E₁`; it is a well-defined tunneling doublet but **not numerically near-zero** at the `10⁻⁵` reference-error scale.
- Nodal counts on the `N = 1200` grid are `0, 1, 2, 3, 4, 5` for the lowest six states, confirming ordered state identity.
- At `λ = 0` both lowest states are parity eigenstates (symmetric/antisymmetric overlap `≈ 1.000000` with their mirror image), consistent with a symmetric double well.

**Gap versus `λ` (`N = 1200`):**

| `λ` | `E₀` | `E₁` | `E₁ − E₀` | `E₂ − E₁` |
|---|---|---|---|---|
| −1.00 | 0.841840 | 2.605336 | 1.763496 | 1.3003 |
| −0.80 | 1.027425 | 2.441390 | 1.413965 | 1.5564 |
| −0.50 | 1.302202 | 2.189061 | 0.886859 | 1.9208 |
| −0.20 | 1.571224 | 1.931791 | 0.360567 | 2.2455 |
| −0.10 | 1.657416 | 1.847261 | 0.189846 | 2.3402 |
| −0.05 | 1.696549 | 1.808543 | 0.111994 | 2.3815 |
| 0.00 | 1.718303 | 1.786927 | 0.068624 | 2.4039 |
| +0.10 | 1.657416 | 1.847261 | 0.189846 | 2.3402 |
| +0.20 | 1.571224 | 1.931791 | 0.360567 | 2.2455 |
| +0.50 | 1.302202 | 2.189061 | 0.886859 | 1.9208 |
| +1.00 | 0.841840 | 2.605336 | 1.763496 | 1.3003 |

- `E(λ) = E(−λ)` as expected from the parity map `x → −x`.
- The gap has a single minimum at `λ = 0` and no zero; there is no exact degeneracy and no level crossing in `[−1, 1]`. This is a symmetry-protected avoided crossing / tunneling doublet, not an exact degeneracy.
- `d²E₀/dλ²` at `λ = 0` is `≈ −22.88` (finite-difference estimate, `h = 10⁻³`), showing a sharp curvature at the doublet.

**Perturbation amplitudes (`λ = 0`, `N = 1200`):**

| Perturbation | `δ = 0.05` gap | `δ = 0.10` gap | `δ = 0.20` gap |
|---|---|---|---|
| P1 central Gaussian | 0.066894 | 0.065214 | 0.062000 |
| P2 off-centre Gaussian (`x₀ = 0.8`) | 0.072952 | 0.085571 | 0.124125 |
| P3 even modulation `cos(πx/L)` | 0.067801 | 0.066986 | 0.065381 |

`[Inferred]` At the proposed amplitudes the perturbed problems remain in the double-well regime with a nonzero doublet gap; P2 at `δ = 0.20` increases the gap to `0.124`, while P1 slightly reduces it. Energy shifts are non-negligible (`~10⁻²–10⁻¹`), consistent with the brief's requirement.

**Reference convergence:**

| Comparison | Median relative energy diff. | Max relative energy diff. | Infidelity diff. (states 0,1) |
|---|---|---|---|
| `N = 1200` vs `2400`, dense `λ ∈ [−0.8, 0.8]` (9 values, states 0,1) | `1.50 × 10⁻⁵` | `2.87 × 10⁻⁵` | `~4 × 10⁻¹⁰` |
| `N = 1200` vs `2400`, six states at `λ = 0` | `2.19 × 10⁻⁵` | `6.11 × 10⁻⁵` | `~4 × 10⁻¹⁰` |
| `N = 2400` vs `4800`, dense `λ` (9 values, states 0,1) | `3.76 × 10⁻⁶` | `7.17 × 10⁻⁶` | not computed |
| `N = 600` vs `1200`, six states at `λ = 0` | `8.75 × 10⁻⁵` | `2.44 × 10⁻⁴` | not computed |

`[Explicit]` The proposed G1 criterion (`N = 1200` vs `2400`: median `< 10⁻⁵`, max `< 10⁻⁴`, infidelity `< 10⁻⁶`) is **not fully met** at `N = 1200` (median fails; max and infidelity pass). `[Recommendation]` Use `N = 2400` as the reference grid and re-state G1 as `N = 2400` vs `4800` (median `< 10⁻⁵`, max `< 10⁻⁴`, infidelity `< 10⁻⁶`), which passes with margin.

## 4. Revisions to Carry into T5 Execution (Not Applied to Original Brief)

1. In §6.1/§4.2 H1, replace "near-degenerate tunneling doublet" with: "small-gap tunneling doublet (`E₁ − E₀ ≈ 0.0686` at `λ = 0`, about 35× smaller than `E₂ − E₁ ≈ 2.404`; no exact degeneracy)."
2. Add definitions of exact degeneracy, small-gap doublet, and avoided crossing; state that T5 contains the latter two (a symmetry-protected doublet with a gap minimum at `λ = 0`), not exact degeneracy.
3. Revise gate G1 to `N = 2400` reference vs `N = 4800` (or explicitly relax the median threshold if `N = 1200` is retained); the current `N = 1200` reference is not certified at the stated median criterion.
4. Pre-register ECE binning and keep the `ε_E = 10⁻³` denominator floor as written.
5. Add a two-state subspace-overlap diagnostic (principal angles or projector overlap) near `λ = 0` as a secondary robustness metric; keep single-state infidelity as primary.
6. Keep the existing novelty qualification and schedule the G0 literature refresh before implementation.

## 5. Evidence and Access Notes

- The seven T5 full-text papers were already read in the pilot; this validation re-checked metadata via arXiv MCP and re-read the reading notes and T5 brief. No new paper was retrieved in Phase 1.
- The numerical check is a reproducible finite-difference calculation on the proposed synthetic Hamiltonian; it is not a PINN experiment and does not create a dataset or code deliverable. Values reported above were computed in this session with NumPy/SciPy (`scipy.linalg.eigh_tridiagonal`); they should be reproduced by the Phase-2 reference script before being frozen.
- Access/evidence labels used: `[Explicit]` for computed or directly stated facts; `[Inferred]` for interpretation; `[Recommendation]` for design changes.
- Limitations: no page-image verification of figures/equations in the seven papers in this phase; the check covers the lowest six states and the specified `λ`/perturbation grid only; the `d²E₀/dλ²` value is a finite-difference estimate.
