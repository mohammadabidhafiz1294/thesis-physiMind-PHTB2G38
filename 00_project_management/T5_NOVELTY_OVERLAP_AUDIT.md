# T5 Novelty and Overlap Audit

- **Topic:** T5 — Uncertainty-Calibrated Reliability Assessment of Physics-Informed Eigenstate Tracking under Sparse Parameter Sampling and Potential Perturbations
- **Audit date:** 2026-12-22
- **Scope:** Local T5 PDFs (4), selected external papers read in full (3), and 11 adjacent papers screened by abstract/metadata. Bounded literature check, not a systematic review.
- **Status of conclusion:** **Qualified / provisional.** No directly overlapping study was found in the searched sources. This is evidence of absence **in the searched pool only**, not proof that no such work exists.

---

## 1. Bottom Line

| Question | Finding |
|---|---|
| Does prior work already learn **parametric eigenfunctions/eigenvalues with PINNs**? | **Yes.** Mattheakis et al. (2022) for H₂⁺ over internuclear distance; Vitoria et al. (2026) track eigenspaces along geometric deformation paths. T5 cannot claim this capability as new. |
| Does prior work already study **neural eigenstate tracking through degeneracy/avoided crossing**? | **Yes.** Vitoria et al. (2026) is the closest: projection, subspace Ritz, symmetry sectors, carrier-assisted tracking, and modal-overlap diagnostics, with 20/50-seed stability. |
| Does prior work already compute **multi-state 1D PINN eigenvalues accurately**? | **Yes.** Wu et al. (2025), Mahmood et al. (2026a), and earlier PINN spectrum work. T5 should not compete on deterministic accuracy. |
| Does prior work combine **parametric PINN eigenstate tracking + calibrated neural predictive uncertainty + sparse parameter sampling + potential perturbations**? | **No directly overlapping study found in the searched pool.** Vitoria et al. have tracking and multi-seed statistics but no calibrated predictive UQ, no sparse-λ sample-budget study, and no perturbation-shift calibration analysis. Wu et al. and Mattheakis et al. are deterministic. Mahmood et al. (2026b) calibrate potential-model parameters, not neural prediction intervals. |
| Is the calibration language already used for Schrödinger problems? | **Yes, in a different sense.** Mahmood et al. (2026b) call their method “physics-informed calibration”: they fit quarkonium potential parameters and a global theory uncertainty \(\sigma_{\rm th}\) using \(\chi^2/\mathrm{dof}=1\) and leave-one-out cross-validation. T5 must distinguish this from statistical calibration of predictive distributions. |
| Is T5’s contribution ready to be called “novel” without qualification? | **No.** The defensible statement is: “In the sources searched, we found no study that evaluates calibrated predictive uncertainty for parametric PINN eigenstate tracking under sparse λ sampling and potential perturbations.” |

**Recommendation:** **Proceed (conditional)** with T5 as a **reliability/calibration protocol and empirical benchmark**, not as a claim of a new PINN architecture or of being first to track eigenstates. Keep the novelty claim under review and re-run a targeted search before implementation. If a direct overlap appears, **reframe** toward a distinct diagnostic question or **pause**.

---

## 2. Comparison Matrix

Legend: **Yes** = explicitly reported; **Partial** = related but not the same thing; **No / NR** = not reported in accessible source; **Proposed** = T5 design, not yet done.

| Work | Parametric Hamiltonian input | Eigenstate tracking / multi-state | Sparse parameter sampling | Neural predictive UQ | Calibration metrics | Potential perturbation shift | Multi-seed reliability |
|---|---|---|---|---|---|---|---|
| Mattheakis et al. (2022) | Yes (R for H₂⁺) | One state (ground); parametric surface | No (continuous R samples, no sample-budget study) | No | No | No | No / NR (single deterministic run) |
| Vitoria et al. (2026) | Partial (geometry path; per-point solves; amortization not reported) | Yes (ordered states, subspaces, avoided crossings, defect) | No | No | No | Partial (controlled mixing potential and single defect; not a perturbation family) | Yes (20/50 seeds; success rates and errors) |
| Wu et al. (2025) | No (fixed potentials) | Yes (ground + 4 excited states) | No | No | No | No | No / NR |
| Mahmood et al. (2026a) | No (fixed potentials) | Yes (n=1..4 / n=0..3) | No | No | No | No | No / NR |
| Mahmood et al. (2026b) | No (fixed calibrated potential; 9 mass inputs for fit) | Yes (1S, 2S, 1P benchmark) | No | Partial: global potential-fit theory uncertainty \(\sigma_{\rm th}\), not NN predictive uncertainty | Partial: \(\chi^2/\mathrm{dof}\), LOO predictivity for potential fit | Partial: model A–D comparison, not controlled perturbation shift | Yes, but only 5 seeds per state/flavor; authors state it cannot rank close methods |
| Raissi et al. (2017) | No (forward PDE solution) | No (nonlinear Schrödinger evolution, not eigenproblem) | No | No (explicitly identified as open) | No | No | No / NR |
| Lakshminarayanan et al. (2017) | Not applicable (supervised regression/classification) | Not applicable | Not applicable | Yes (deep ensembles, NLL, variance) | Yes (NLL/Brier/calibration; regression and classification) | Yes (OOD uncertainty tests in supervised tasks) | Yes (folds/ensemble members) |
| **T5 (proposed)** | **Proposed:** single `(x, λ, n)` PINN ensemble | **Proposed:** n=0,1 across λ, branch diagnostics | **Proposed:** \(N_{\rm train}\in\{5,9,17\}\); held-out λ | **Proposed:** ensemble spread + variance scaling/conformal | **Proposed:** coverage, ECE, NLL, interval score, failure AUROC/AURC | **Proposed:** P1/P2/P3 Gaussian/Fourier perturbations, δ sweep; λ extrapolation | **Proposed:** 10 seeds, M∈{1,3,5,10} |

---

## 3. Closest-Paper Overlap Analysis

### 3.1 Vitoria et al. (2026) — highest overlap on eigenstate tracking

- **What overlaps:** neural eigenspace tracking across a parameter path; explicit splitting of degeneracy; avoided-crossing branch exchange; diagnostics (subspace weight, principal angles, neighbor overlap); multi-seed success statistics; hard Dirichlet ansatz and Rayleigh–Ritz.
- **What does not overlap:** the paper reports no predictive distribution, no calibration, no coverage/ECE/NLL, no sparse training-grid learning curve, and no held-out perturbation family. Its seed statistics measure optimization robustness, not calibrated uncertainty. It is not established from the paper that one trained model is amortized across η; the safe reading is per-geometry optimization along a path.
- **Risk:** a reviewer could see T5 as “Vitoria plus ensembles.” That would be a fair criticism if T5 were framed as a tracking method.
- **Mitigation:** cite Vitoria et al. as the closest tracking baseline; adopt their diagnostics as evaluation tools/features; make the contribution the **calibration and shift-reliability protocol**, including negative results if ensemble uncertainty fails. Do not claim novelty for projection, subspace Ritz, symmetry conditioning, or overlap diagnostics.

### 3.2 Wu et al. (2025) — strongest deterministic 1D excited-state PINN

- **What overlaps:** 1D TISE, ground + excited states, fidelity metric, energy errors across several potentials, PINN loss engineering.
- **What does not overlap:** fixed potentials, deterministic single-run results, no parameter-conditioned sweep, no sparse parameter sampling, no uncertainty/calibration, no perturbation tests.
- **Risk:** low-to-moderate; a superficial reader may view T5 as another 1D PINN eigen-solver.
- **Mitigation:** clearly state T5 does not aim to beat Wu et al. on accuracy; use it to motivate the shift from “can we solve?” to “when can we trust/calibrate?” Do not import energy embedding into the simplest baseline, to avoid confounds.

### 3.3 Mattheakis et al. (2022) — closest parametric PINN ancestor

- **What overlaps:** parametric eigenfunction/eigenvalue surface for a continuous physical parameter; energy head; automatic differentiation; variational warning (energy head can fall below reference while \(\langle\hat H\rangle\) does not).
- **What does not overlap:** one molecule, one state, no multi-seed/UQ, no sparse-R budget study, no robustness/perturbation evaluation, strong problem-specific LCAO/symmetry prior.
- **Risk:** low-to-moderate on “parametric PINN eigen-surfaces”; framework is narrow.
- **Mitigation:** use as conceptual ancestor and as motivation for the energy-head vs Rayleigh-quotient comparison; define a generic double-well baseline without LCAO embedding.

### 3.4 Mahmood et al. (2026b) — calibration-language overlap only

- **What overlaps:** the word “calibration”; a radial Schrödinger problem; a matched classical PINN vs four-qubit PIQNN benchmark; seeds (5 per state/flavor); reported 2/5 charmonium 2S PINN failures with displaced-node local minima.
- **What does not overlap:** the calibrated object is the **potential-model parameter set and global theory error** \(\sigma_{\rm th}\), inferred from nine experimental masses with \(\chi^2_{\min}/\mathrm{dof}=1\), Hellmann–Feynman gradients, Jacobian covariance, and LOO predictivity. It is not a per-prediction neural uncertainty, not ensemble spread, not coverage/ECE/NLL of neural energy predictions. The neural benchmark solves a fixed calibrated Hamiltonian; there is no sparse-λ amortized tracking and no controlled perturbation family.
- **Risk:** **terminology collision** is the main risk: a reader may think “calibration for PINN Schrödinger problems is already done.”
- **Mitigation:** in T5 and any manuscript, define calibration operationally (nominal coverage vs empirical coverage; ECE; NLL; proper scoring) and explicitly contrast with Mahmood et al.’s fit-based theory uncertainty. Also note their 5-seed limitation as evidence for T5’s motivation, not as a competing calibration protocol.

### 3.5 Mahmood et al. (2026a) — adjacent accuracy benchmark

- **What overlaps:** PINN/PIQNN eigenvalue computation for 1D potentials; composite loss with residual, normalization, boundary, orthogonality; comparison to Numerov, finite difference, shooting.
- **What does not overlap:** no parametric sweep, no sparse sampling, no UQ/calibration, no perturbations; code/data only on request; no seeds reported. It is an adjacent benchmark, not a direct threat.
- **Caveat:** table/note inconsistencies found in extracted text mean its exact numbers should not be used without checking the PDF.

### 3.6 Broad candidate pool (abstract-only)

Eleven adjacent candidates were screened at abstract/metadata level (list in `MASTER_BIBLIOGRAPHY.md`). None of their abstracts claim the full T5 combination, but several are partial-overlap risks that need full reading if T5 advances:

- **Probabilistic PINN inverse solvers** (Spyrou et al., 2026; Panahi et al., 2024; Raj et al., 2025) cover UQ methodology for PDE parameters or outputs, not calibrated eigenstate tracking; likely methods to cite in related work.
- **Seed-robust PINN bound states** (Tshipi & Cornell, 2026) touches reproducibility/seed issues in a Woods-Saxon bound-state PINN, but no parametric sparse tracking/calibration in the abstract.
- **Matrix-free/parametric eigen-solvers** (Brevi et al., 2024 tutorial; Rowan et al., 2025 Rayleigh-quotient neural eigenproblems; Fernandez Bonder & Salort, 2025 elliptic eigenvalue PINNs; Mian, 2025 periodic Floquet-Bloch PINN thesis) overlap on deterministic eigenproblem methodology.
- **Eigenvector continuation** (Agrawal et al., 2025) is a related parameter-dependent subspace method, outside PINN-UQ.
- **Physics-informed parametric families/bound states** (Liu et al., 2026 boson stars; Solinas et al., 2025 non-Hermitian systems) overlap on parametric physics-informed neural solution families, not on T5’s calibration question.

**Access limitation:** these are abstract-only; any claim that they do *not* contain T5 must be revisited by full-text reading before final contribution claims.

---

## 4. What Is and Is Not a Defensible Novelty Claim

### Not defensible as novel

- Learning parametric eigenfunctions/eigenvalues with a PINN (Mattheakis et al., 2022; Vitoria et al., 2026 to the extent geometry parametrizes the domain).
- Tracking degenerate subspaces or avoided crossings with projection/subspace Ritz/symmetry sectors/modal-overlap diagnostics (Vitoria et al., 2026).
- Computing 1D ground/excited states with PINNs or PIQNNs (Wu et al., 2025; Mahmood et al., 2026a).
- Deep ensembles, Gaussian NLL, proper scoring rules, variance scaling as generic tools (Lakshminarayanan et al., 2017).
- “Physics-informed calibration” as a phrase without qualification (Mahmood et al., 2026b).
- PINN residual loss and automatic differentiation (Raissi et al., 2017).

### Defensible, but explicitly qualified

> “In the literature searched through 2026-12-22, we found no study that empirically evaluates whether ensemble-based predictive uncertainty for a parameter-conditioned PINN eigenstate tracker is calibrated under sparse λ sampling and potential perturbations, or whether that uncertainty predicts tracking failures.”

This is a **combination-and-evaluation gap**, not a new mathematical object. The contribution can be:

1. a **leakage-free synthetic protocol** separating physics-only training, post-hoc calibration, in-distribution test, and perturbation/OOD test;
2. **empirical calibration and failure-detection results** across sparse sampling budgets, ensemble sizes, and perturbation families;
3. a **diagnostic comparison** of energy-head vs Rayleigh-quotient readouts and physics diagnostics vs ensemble spread;
4. an honest **negative or mixed result** if ensemble uncertainty is not calibratable under shift.

### What would upgrade or weaken the claim

- **Weaker:** any direct paper doing parametric PINN eigensolver UQ with calibration and shift; any paper calibrating neural eigenvalue predictions across parameter sweeps; any paper combining sparse-λ training with perturbation reliability metrics.
- **Stronger (modestly):** full-text screening of the abstract-only probabilistic/parametric candidates; a documented null in multiple search sources; demonstration that the calibration protocol exposes a failure mode that deterministic tracking diagnostics miss.

---

## 5. Residual Risks

1. **Terminology confusion:** “calibration” in physics often means fitting model parameters, as in Mahmood et al. (2026b). T5 documents must consistently say “predictive uncertainty calibration” and define metrics.
2. **Reviewer perception of incremental combination:** ensembling PINNs and computing coverage is not conceptually exotic. The novelty must therefore rest on the specific reliability findings and protocol, not on the mere combination of components.
3. **Abstract-only blind spots:** 11 candidates were not read in full; one could contain a direct overlap. Full-text checks of the most relevant probabilistic/parametric papers should precede implementation.
4. **Preprint volatility:** 2026 preprints (Mahmood et al., 2026a,b; Liu et al., 2026; Spyrou et al., 2026) may change or be superseded; refresh at milestones.
5. **Baseline dominance risk:** strong variational/hard-constrained models might achieve uniformly low errors with no failures to calibrate, reducing the empirical signal (handled by Go/No-Go gate G3).
6. **Idealized benchmark:** 1D synthetic results may not imply reliability on real quantum systems; claims must stay conditional.

---

## 6. Decision

**Recommendation: PROCEED (conditional), with a protocol-first and modest framing.**

Conditions:

- Before implementation, refresh the search and full-text read the abstract-only candidates most likely to overlap (especially probabilistic PINN solvers and parametric eigen-solvers).
- Do not claim “first,” “novel architecture,” or “solved calibrated UQ for PINN eigenstates.” Use “we evaluate,” “we test whether,” and “no directly overlapping study was found in the searched sources.”
- Treat Vitoria et al. (2026) as the tracking baseline, Wu et al. (2025) as the accuracy benchmark context, Mattheakis et al. (2022) as the parametric ancestor, and Mahmood et al. (2026b) as the calibration-language contrast.
- Run the Go/No-Go gates in the T5 brief. If the sparse/perturbation regimes show no meaningful failures or calibration signal, **reframe** as a negative-result reliability benchmark or **pause** rather than forcing a positive UQ story.

**Pause triggers:** direct overlap found in full text; reference accuracy gate fails after reasonable grid refinement; parameter-conditioned PINN ensemble cannot be trained reliably within the free-compute budget; novelty framing remains indistinguishable from Vitoria et al. (2026) even after sharpening the calibration protocol.
