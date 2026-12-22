# T5 Research Brief — Uncertainty-Calibrated Reliability of Physics-Informed Eigenstate Tracking

- **Document type:** Research idea brief (T5 pilot; literature-grounded proposal, not an experimental report)
- **Date:** 2026-12-22
- **Novelty status:** Qualified and provisional. The literature search supports only the statement that **no directly overlapping study was found in the searched sources**; it does not prove novelty. See `T5_NOVELTY_OVERLAP_AUDIT.md`.
- **Evidence convention:** Claims about published work use author-year citations; design choices marked **Proposal** are recommendations to be validated, not results. Reading notes use the labels `[Explicit]`, `[Inferred]`, and `[Recommendation]`; summaries here preserve that distinction.

---

## 1. Working Title

**Uncertainty-Calibrated Reliability Assessment of Physics-Informed Eigenstate Tracking under Sparse Parameter Sampling and Potential Perturbations.**

---

## 2. Research Domain

Computational quantum physics and scientific machine learning, at the intersection of:

- numerical solution of the one-dimensional time-independent Schrödinger equation (1D TISE);
- physics-informed neural networks (PINNs) for eigenvalue problems and parametric eigenfunction/eigenvalue surfaces;
- variational and Rayleigh–Ritz neural eigensolvers;
- predictive uncertainty quantification (UQ) and calibration under distribution shift.

The target problem is a low-dimensional, synthetic, equation-governed quantum system. The contribution being scoped is a **reliability and calibration protocol**, not a new high-accuracy deterministic eigensolver.

---

## 3. The Problem

Deterministic numerical eigensolvers (finite difference, spectral, Numerov, shooting) are mature for 1D Schrödinger problems. Neural eigensolvers are scientifically interesting because they can represent a **family** of Hamiltonians with one differentiable model. Existing work has already shown:

- parametric PINNs can learn eigenvalue and eigenfunction surfaces over a physical coordinate such as internuclear distance, including automatic differentiation of energy surfaces (Mattheakis et al., 2022);
- energy-embedded PINNs can compute ground and excited states of fixed 1D potentials to high accuracy (Wu et al., 2025);
- Rayleigh–Ritz PINNs can track ordered states, degenerate subspaces, symmetry-split branches, and avoided crossings across a geometric deformation path, with multi-seed success statistics (Vitoria et al., 2026);
- PINNs and physics-informed quantum neural networks can benchmark low-lying eigenvalues of standard 1D potentials against classical solvers (Mahmood et al., 2026a);
- a quarkonium-potential calibration study uses the language of "physics-informed calibration" but calibrates **potential-model parameters and a global theory uncertainty**, not the predictive uncertainty of a neural eigenstate tracker (Mahmood et al., 2026b).

The unresolved practical reliability question is narrower and different: **when a single parameter-conditioned neural model is trained with physics loss at only a handful of parameter values, are its uncertainty statements about held-out energies and eigenstates trustworthy, and do they remain informative when the test Hamiltonian is perturbed outside the training family?** Existing deterministic error tables and multi-seed success counts do not answer this. Mattheakis et al. (2022) explicitly note that their predicted energy can fall below a reference while the Rayleigh expectation does not; Vitoria et al. (2026) characterize seed-to-seed optimization variability but report no calibrated predictive uncertainty; Wu et al. (2025) solve fixed potentials without tracking or UQ; and Mahmood et al. (2026b) do not calibrate neural prediction intervals.

The problem is therefore not "can a PINN solve a 1D Schrödinger equation?" but "can we measure whether its uncertainty is reliable under sparse sampling and Hamiltonian shift?"

---

## 4. Research Question and Hypothesis

### 4.1 Research questions

- **RQ1 (in-distribution calibration under sparse sampling):** When a parameter-conditioned PINN ensemble is trained on sparse grids of a Hamiltonian parameter \(\lambda\), are its ensemble-based uncertainty intervals for low-lying eigenvalues and eigenstate identity calibrated at held-out \(\lambda\) values within the training range?
- **RQ2 (shift robustness):** How do point accuracy and uncertainty calibration change under \(\lambda\)-extrapolation and under controlled potential perturbations \(\delta W(x)\), and does the uncertainty score predict tracking failures?
- **RQ3 (post-hoc calibration):** Can simple post-hoc calibration fitted on disjoint calibration \(\lambda\) values (variance scaling and split conformal prediction) improve in-distribution calibration, and under what conditions does that improvement fail under perturbation shift?

### 4.2 Hypotheses (falsifiable; proposed, not results)

- **H1 (accuracy):** In-distribution energy error and eigenfunction infidelity increase as the number of training \(\lambda\) values decreases and are largest near the near-degeneracy at \(\lambda=0\).
- **H2 (raw calibration):** Raw ensemble intervals from physics-only training are miscalibrated in at least one sparse regime (for example, nominal 90% intervals have empirical coverage below 0.80, i.e. overconfident), even when pointwise errors are modest.
- **H3 (shift degradation):** Potential perturbations at fixed \(\delta\) degrade both accuracy and calibration; in particular, intervals calibrated on clean interpolation \(\lambda\) values under-cover on perturbed potentials. This is a hypothesis, not an assumed monotonicity.
- **H4 (failure signal):** Uncertainty spread is positively associated with absolute energy error and can rank binary failures better than chance (exploratory threshold AUROC \(\ge 0.7\)), but it is not expected to be a perfect detector; physics-based diagnostics (residual, ensemble nodal disagreement, pairwise state overlap) may add complementary signal.
- **H5 (post-hoc calibration):** Variance scaling and conformal calibration reduce in-distribution calibration error relative to raw ensemble intervals when fitted only on disjoint calibration \(\lambda\) values; any coverage guarantee is not assumed to transfer to perturbed potentials because exchangeability is violated.

Alternative outcomes are informative: if raw ensemble intervals are already calibrated in all regimes, H2 is rejected; if uncertainty cannot detect failures, that negative result matters for reliability claims.

---

## 5. Task in One Line

Train a physics-only parametric PINN ensemble for the two lowest eigenstates of a 1D double-well Schrödinger Hamiltonian on sparse \(\lambda\) grids, then evaluate its energy/eigenstate accuracy, uncertainty calibration, and failure-detection ability on held-out \(\lambda\) values and perturbed potentials against finite-difference references.

---

## 6. Data

**Proposal.** No dataset has been generated during this pilot; all values below are design specifications to be frozen after reference validation.

### 6.1 Hamiltonian family

Use dimensionless units \(\hbar=m=1\) and the 1D TISE

\[
\hat H(\lambda)\psi_n(x;\lambda)=E_n(\lambda)\psi_n(x;\lambda),\qquad
\hat H(\lambda)=-\frac{1}{2}\frac{d^2}{dx^2}+V_0(x;\lambda),
\]

on \(x\in[-L,L]\) with \(L=6\) and Dirichlet boundary conditions \(\psi(\pm L)=0\). The training-family potential is the tilted double well

\[
V_0(x;\lambda)=A\left[\left(\frac{x}{a}\right)^2-1\right]^2+\lambda\frac{x}{a},
\qquad A=4,\quad a=1.5,\quad \lambda\in[-1,1].
\]

At \(\lambda=0\) the potential is symmetric with two wells; the lowest two states form a small-gap tunneling doublet (\(E_1-E_0\approx0.0686\) at \(\lambda=0\), a nonzero gap and not an exact degeneracy; the next gap is \(E_2-E_1\approx2.404\)). Changing \(\lambda\) tilts the wells, producing branch-character changes and a demanding region near \(\lambda=0\). Use states \(n=0,1\) only; higher states are outside scope.

### 6.2 Perturbation families (test only)

Test Hamiltonians are \(H_{\rm test}=H(\lambda)+\delta W(x)\) with perturbations not seen in training:

- **P1 — central Gaussian bump:** \(W(x)=\exp[-x^2/(2s^2)]\), \(s=0.5\), \(\delta\in\{0.05,0.10,0.20\}\).
- **P2 — off-centre Gaussian bump:** \(W(x)=\exp[-(x-x_0)^2/(2s^2)]\), \(x_0=0.8\), \(s=0.5\), \(\delta\in\{0.05,0.10,0.20\}\).
- **P3 — low-frequency even modulation (exploratory):** \(W(x)=\cos(\pi x/L)\), \(\delta\in\{0.05,0.10,0.20\}\).

Amplitudes are provisional and must be checked so that perturbations are non-negligible but not so large that the problem leaves the double-well regime. The perturbation is a **Hamiltonian distribution shift**, not observation noise.

### 6.3 Reference solver and conventions

- Discretize \([-L,L]\) with \(N=2400\) interior grid points (uniform spacing \(\Delta x=12/(N+1)\approx0.005\)); assemble the symmetric tridiagonal matrix for \(-\tfrac12 d^2/dx^2+V\) with the standard three-point central difference; diagonalize with `scipy.linalg.eigh` (or a checked sparse equivalent) and sort eigenvalues.
- Check reference convergence at \(N\in\{600,1200,2400,4800\}\) on a dense \(\lambda\) grid and at representative perturbations; compare both eigenvalues and eigenvectors (infidelity, not sign-sensitive norm).
- Normalize every reference eigenfunction by the composite trapezoid rule: \(\int_{-L}^{L}|\psi|^2dx=1\).
- **Phase convention:** real eigenfunctions; fix the sign so that the first nonzero interior grid value (nearest \(-L\)) is positive. All evaluation metrics use phase-invariant quantities, so this convention is for storage/plotting only.
- Reference energy is the eigenvalue from the converged grid; state identity is the ordered eigenvalue index with nodal count \(n\) confirmed on the grid.

### 6.4 Splits

- **Training \(\lambda\) (physics loss only):** nested grids within \([-0.8,0.8]\):
  - \(N_{\rm train}=5\): \(\{-0.8,-0.4,0,0.4,0.8\}\);
  - \(N_{\rm train}=9\): spacing \(0.2\) from \(-0.8\) to \(0.8\);
  - \(N_{\rm train}=17\): spacing \(0.1\) from \(-0.8\) to \(0.8\).
- **Calibration \(\lambda\):** \(\{-0.75,-0.65,\ldots,0.65,0.75\}\) (16 points, offset from all training grids); used only for post-hoc calibration and model selection, never for training loss.
- **In-distribution test \(\lambda\):** dense grid spacing \(0.01\) on \([-0.8,0.8]\), excluding all training and calibration values; used only for final evaluation.
- **Out-of-distribution (OOD) extrapolation test:** \(\lambda\in[-1.0,-0.9]\cup[0.9,1.0]\) at spacing \(0.01\), never used in training or calibration.
- **Perturbation test:** base \(\lambda\) grid of 32 values with spacing \(0.05\) offset from both the training and calibration grids, \(\{-0.775,-0.725,\ldots,0.775\}\), crossed with P1/P2 and \(\delta\in\{0.05,0.10,0.20\}\), plus exploratory P3 if compute allows.

No reference eigenfunction or eigenvalue enters the training loss. Calibration and test labels are generated from the same reference solver but kept strictly separate from training and from each other; any hyperparameter or threshold chosen for calibration is evaluated on the test set only once.

### 6.5 Data volume

Each grid point stores two eigenvalues and two normalized eigenfunctions on the reference \(x\)-grid, together with \(\lambda\), perturbation type, and \(\delta\). The full dataset is small (on the order of hundreds to a few thousand 1D arrays) and can be regenerated deterministically from a configuration file and fixed RNG seed.

---

## 7. Data Access and Origin

- **Origin:** completely self-generated synthetic numerical data. No experimental, clinical, personal, or externally licensed data are used.
- **Generation:** a local Python script using NumPy and SciPy (`scipy.linalg.eigh`) will generate all references once the design is approved. No script or dataset was produced during the T5 pilot.
- **Access:** the generator script, frozen configuration, convergence certificate, reference arrays, and split indices are intended for public release with the code; no access restriction or credential is required. Until release, the data exist only as a reproducible procedure.
- **Third-party terms:** NumPy and SciPy are open-source dependencies; arXiv full texts consulted during the pilot are cited with arXiv/DOI links. Publisher PDFs are not redistributed.
- **Privacy/ethics:** no human-subjects or personal data; synthetic benchmark only; no dual-use concern identified.

---

## 8. Closest Three Papers

| Rank | Paper | Why it is closest | What it does not do (relevant to T5) |
|---|---|---|---|
| 1 | **Vitoria et al. (2026)**, *Learning quantum eigenspaces under geometric symmetry breaking with Rayleigh–Ritz physics-informed neural networks*, Phys. Scr. 101, 406001, DOI [10.1088/1402-4896/aeac8e](https://doi.org/10.1088/1402-4896/aeac8e) | Closest work on neural **eigenstate tracking** through degeneracy, symmetry breaking, and avoided crossings; uses projection, subspace Ritz, symmetry sectors, and modal-overlap diagnostics; reports 20- and 50-seed stability statistics. | No calibrated predictive uncertainty; no sparse-\(\lambda\) sample-budget study; no parameter-conditioned amortized model across the deformation path reported; perturbations are controlled deterministic potentials, not random shift families; idealized infinite wells. |
| 2 | **Wu et al. (2025)**, *Energy-embedded neural solvers for one-dimensional quantum systems*, Phys. Rev. A 112, 062611, DOI [10.1103/s3qz-xdgp](https://doi.org/10.1103/s3qz-xdgp); arXiv:2505.24194v1 | Strong recent deterministic 1D PINN eigensolver for ground and excited states across several potentials; uses energy embedding, domain decomposition, and fidelity/energy evaluation. | Fixed potentials and deterministic single-run errors; no parameter sweep, no sparse parameter tracking, no uncertainty/calibration, no perturbation-shift study; no public code/data link found in the read version. |
| 3 | **Mattheakis et al. (2022)**, *First principles physics-informed neural network for quantum wavefunctions and eigenvalue surfaces*, arXiv:2211.04607v3 | Closest **parametric** PINN eigen-surface ancestor: learns wavefunction and energy of H₂⁺ as continuous functions of internuclear distance \(R\), with an energy head and symmetry/LCAO structure. | Single state, single molecule, deterministic; no UQ or calibration; no sparse-\(R\) study; potential-specific LCAO prior; the energy head can fall below reference while the Rayleigh expectation does not — a reliability warning rather than a reliability method. |

### Why the next-closest works are not in the top three

- **Mahmood et al. (2026b)** (arXiv:2612.16017v1) is the closest **calibration-language** paper: it calibrates heavy-quarkonium potential parameters with \(\chi^2/\mathrm{dof}=1\) and leave-one-out cross-validation, reports seed success counts for a classical PINN vs a four-qubit PIQNN, and exposes seed-dependent 2S failures. However, its calibration target is a global theory uncertainty for potential parameters, not neural predictive uncertainty, and it does not perform parameter-conditioned sparse tracking or perturbation evaluation.
- **Mahmood et al. (2026a)** (arXiv:2609.22189v1) is an adjacent deterministic **PINN/PIQNN eigenvalue benchmark** on standard potentials; no parametric tracking, sparse sampling, perturbations, or calibration.
- **Raissi et al. (2017)** is the foundational PINN recipe and explicitly notes the UQ gap, but is not an eigen-tracking competitor.
- **Lakshminarayanan et al. (2017)** supplies the deep-ensemble uncertainty recipe, but is not a physics-informed or eigenvalue paper.

---

## 9. What Would We Do Differently?

Relative to each closest work, the proposed T5 study changes the question from deterministic accuracy or seed robustness to **calibrated predictive reliability under data and Hamiltonian shift**:

1. **Versus Vitoria et al. (2026):**
   - Use a **single parameter-conditioned network** \(\psi_\theta(x,\lambda,n)\) trained jointly on sparse \(\lambda\) values, so that interpolation/extrapolation in \(\lambda\) is itself tested, instead of solving each geometry separately.
   - Evaluate **uncertainty calibration** (coverage, ECE, NLL, interval score) of an ensemble, not only seed success rates.
   - Introduce **held-out perturbations** \(V_0+\delta W\) as a Hamiltonian shift and separate in-distribution from OOD reliability.
   - Adopt their hard boundary ansatz, explicit state separation/orthogonality, overlap diagnostics, and multi-seed reporting as design lessons, while adding failure-detection metrics and leakage-free calibration splits.

2. **Versus Wu et al. (2025):**
   - Do **not** import the energy-embedded recurrence or problem-specific ansatz into the simplest baseline; the goal is to measure reliability of a generic parametric PINN, not to win a deterministic accuracy competition.
   - Add held-out parameter interpolation/extrapolation, calibration, and perturbation tests; report per-seed failures and uncertainty, which are absent there.

3. **Versus Mattheakis et al. (2022):**
   - Remove the molecule-specific LCAO/inversion template so that reliability claims are not confounded by a strong hand-built prior; use a general double-well family with two states.
   - Compare an **energy head** against a **Rayleigh-quotient readout** explicitly, motivated by their observation that an unconstrained \(E(R)\) can undershoot reference values. This turns their anomaly into a diagnostic variable.
   - Add multi-seed ensembles and sparse-\(\lambda\) grids, which they do not study.

4. **Versus the calibration-adjacent quarkonium work (Mahmood et al., 2026b):**
   - Name the uncertainty object precisely: T5 calibrates **neural predictive uncertainty over eigenvalues/state identity**, not a global potential-fit uncertainty \(\sigma_{\rm th}\).
   - Use a synthetic setting where ground truth is exact up to controlled discretization error, allowing coverage and failure-detection metrics that are not available from nine experimental masses.
   - Use more than five seeds where feasible and report calibration curves, not only median errors and success counts.

5. **General design differences from all of them:**
   - Explicit **split hierarchy** (train / calibration / in-distribution test / OOD test) and a reference uncertainty budget.
   - Report **worst-case and tail** behavior, not only mean or median accuracy.
   - Treat negative calibration findings as reportable rather than forcing a positive UQ claim.

---

## 10. Simplest Baseline

**Proposal.** The simplest baseline is a deterministic parametric PINN ensemble trained with physics loss only. No implementation was performed in the pilot.

### 10.1 Model (B0: energy-head residual PINN)

- **Inputs:** normalized coordinate \(x/L\), parameter \(\lambda\), and state index \(n\in\{0,1\}\) (one-hot input or state embedding).
- **Hard Dirichlet ansatz:** \(\psi_\theta(x,\lambda,n)=B(x)\,u_\theta(x/L,\lambda,n)\), with \(B(x)=1-(x/L)^2\) so \(\psi_\theta(\pm L)=0\) exactly. The network \(u_\theta\) is a fully connected tanh MLP (proposed: 3 hidden layers × 64 units; fixed budget across all ensemble members).
- **Energy head:** \(E_\theta(\lambda,n)\) is a separate small MLP taking \((\lambda,n)\), analogous in spirit to Mattheakis et al.'s Energy Unit.
- **Rayleigh-quotient readout (pre-specified comparison B0-R):** \(E_R[\psi_\theta]=\langle\psi_\theta|\hat H|\psi_\theta\rangle/\langle\psi_\theta|\psi_\theta\rangle\), evaluated by quadrature on the collocation grid; this variant tests whether variational readout improves calibration and removes below-reference energy anomalies.

### 10.2 Physics-only loss

For each training \(\lambda_j\) and collocation grid \(\{x_i\}_{i=1}^{N_f}\) (proposed \(N_f=200\) uniform points per \(\lambda\) at each step), minimize

\[
\mathcal L =
\frac{1}{N_f N_{\rm train}}\sum_{j=1}^{N_{\rm train}}\sum_{n=0}^{1}\sum_{i=1}^{N_f}
\left|\hat H(\lambda_j)\psi_\theta(x_i,\lambda_j,n)-E_\theta(\lambda_j,n)\psi_\theta(x_i,\lambda_j,n)\right|^2
+\frac{\lambda_{\rm norm}}{N_{\rm train}}\sum_{j=1}^{N_{\rm train}}\sum_{n=0}^{1}\left(\int_{-L}^{L}|\psi_\theta(x,\lambda_j,n)|^2dx-1\right)^2
+\frac{\lambda_{\rm orth}}{N_{\rm train}}\sum_{j=1}^{N_{\rm train}}\left|\int_{-L}^{L}\psi_\theta(x,\lambda_j,0)\psi_\theta(x,\lambda_j,1)\,dx\right|^2.
\]

summed or averaged over training \(\lambda\) values as appropriate. No reference eigenvalues/eigenfunctions appear. Use \(\lambda_{\rm norm}=\lambda_{\rm orth}=10\) as a starting point (proposed; sensitivity is an ablation). Derivatives are computed by automatic differentiation.

### 10.3 Ensemble and calibration

- Train \(S=10\) independent members with different random initializations and identical optimization budgets (provided by a pre-declared seed list); no bagging, matching the deep-ensemble recipe.
- For ensemble size \(M\in\{1,3,5,10\}\), use the first \(M\) members; energy predictive distribution is summarized by sample mean \(\mu_*(\lambda,n)\) and sample variance (with \(M=1\) having no spread). The Gaussian mixture variance formula of Lakshminarayanan et al. reduces to this when members output point means; if a variance head is absent, use the unbiased across-member variance.
- **Post-hoc calibration on the disjoint calibration set:** (i) variance scaling \(\sigma_{\rm cal}=s\,\sigma_*\) with \(s>0\) chosen to minimize Gaussian NLL; (ii) split-conformal interval \([\mu_*-q,\mu_*+q]\) with \(q\) the \((1-\alpha)\) empirical quantile of calibration absolute residuals. These are labeled as supervised calibration steps, distinct from physics-only training. No calibration is fitted on test data or OOD data.

### 10.4 Optimization and controls

- Proposed optimizer: Adam with learning rate \(10^{-3}\), full-batch collocation, 10,000 epochs, followed by optional L-BFGS refinement (fixed across members); early-stopping/checkpointing rule fixed in advance.
- A **soft-boundary residual baseline** without the hard \(B(x)\) factor and an **independent-per-\(\lambda\)** fitting baseline are optional controls to isolate the effect of hard constraints and amortized tracking. They are not part of the simplest baseline.
- No NLL-trained variance head in B0; adding one using calibration labels is an optional ablation and must be reported as a different supervision regime.

---

## 11. Evaluation Metrics

All metrics are computed against the converged finite-difference reference (with the numerical error budget reported). Report median, interquartile range, worst-case over test points, and per-seed/per-\(M\) summaries. For reference value \(E^{\rm ref}\) and prediction \(E\), define relative energy error with a pre-registered denominator floor \(\epsilon_E=10^{-3}\):

\[
e_E=\frac{|E-E^{\rm ref}|}{\max(|E^{\rm ref}|,\epsilon_E)}.
\]

- **Energy accuracy:** \(e_E\) per state, per \(\lambda\), and worst-case over \(\lambda\); energy bias \(E-\langle\hat H\rangle\) and variational-violation rate \(\Pr(E_\theta < E^{\rm ref}-10^{-6})\) for the energy head.
- **Eigenstate accuracy and identity:** infidelity \(1-F\), \(F(\psi_\theta,\psi_{\rm ref})=|\langle\psi_\theta|\psi_{\rm ref}\rangle|^2\) after normalization; nodal-count error; wrong-state/branch rate; pairwise ensemble overlap and ensemble-mean infidelity.
- **Calibration of scalar energy uncertainty:** empirical coverage of central intervals at nominal 50%, 90%, and 95%; expected calibration error (ECE) over pre-registered confidence bins; Gaussian negative log-likelihood; mean interval width (sharpness); interval score combining width and coverage; reliability diagram. For state uncertainty, report the spread of per-member infidelity-to-reference and ensemble pairwise infidelity as exploratory function-space diagnostics.
- **Failure detection and selective prediction:** define binary failure by pre-registered thresholds (initial proposal: \(e_E>1\%\), or \(1-F>10^{-2}\), or wrong nodal count). Report AUROC/AUPRC of uncertainty scores and physics diagnostics (residual, nodal disagreement, ensemble overlap) for predicting failure; risk–coverage curves and AURC; Spearman correlation between uncertainty and absolute error. Calibration and failure detection are distinct and reported separately.
- **Shift and ablation summaries:** in-distribution vs \(\lambda\)-extrapolation vs perturbation type/amplitude; effect of \(N_{\rm train}\), ensemble size \(M\), calibration method, energy head vs Rayleigh readout, and sampling placement.

---

## 12. Expected Experiments and Ablations

| ID | Experiment | Question | Main comparison | Primary metrics |
|---|---|---|---|---|
| E1 | Reference convergence certificate | Is the synthetic ground truth accurate enough to score T5? | \(N=600,1200,2400,4800\); perturbations | max/median relative energy difference, infidelity difference |
| E2 | Dense vs sparse in-distribution training | How do accuracy and calibration degrade with fewer training \(\lambda\) values? | \(N_{\rm train}\in\{5,9,17\}\) | \(e_E\), infidelity, coverage, ECE, NLL, width |
| E3 | Ensemble size and seed variation | How much does uncertainty depend on \(M\)? | \(M\in\{1,3,5,10\}\), 10 seeds | coverage, calibration curves, failure AUROC, run-time |
| E4 | Raw vs post-hoc calibration | Do variance scaling and conformal calibration fix in-distribution calibration? | raw ensemble, variance scaling, split conformal | ECE, coverage at 50/90/95%, width, interval score |
| E5 | \(\lambda\)-extrapolation | Does reliability degrade outside the training range? | in-distribution vs OOD \([0.9,1.0]\) and \([-1.0,-0.9]\) | coverage gap, \(e_E\), failure rate, AUROC |
| E6 | Potential perturbations | Does Hamiltonian shift degrade accuracy and calibration, and does uncertainty warn? | clean vs P1/P2/P3 at \(\delta\in\{0.05,0.1,0.2\}\) | coverage, ECE, failure rate, correlation/AUROC |
| E7 | Energy head vs Rayleigh readout | Is the energy head non-variational and does that affect calibration? | B0 vs B0-R | below-reference rate, \(e_E\), coverage, width |
| E8 | Sampling placement and loss/ansatz sensitivity | Does gap-aware sampling or loss weighting change reliability? | uniform vs gap-aware \(N_{\rm train}=5\); hard vs soft boundary; \(\lambda_{\rm norm},\lambda_{\rm orth}\) sweep (small) | \(e_E\), infidelity, failure rate, calibration |

**Ablation discipline:** freeze one configuration per experiment; pre-register the primary metric and the hypothesized direction; report all seeds and all perturbation settings; do not tune thresholds on test results. The minimal publishable set is E1, E2, E4, E5, E6, and E7; E3 and E8 are secondary.

---

## 13. Risks and Go/No-Go Criteria

### 13.1 Risks and mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| Reference discretization error contaminates labels | Calibration metrics near \(10^{-3}\) could measure solver error, not PINN error | E1 convergence certificate; set test tolerances above reference error; use matched grid for training/evaluation diagnostics where appropriate |
| PINN optimization failures confound UQ | A member stuck in a local minimum inflates spread or bias | Fixed budgets, multi-seed reporting, checkpointing, train loss monitoring, pre-registered failure definitions; consider Rayleigh/Hard-constraint baseline if needed |
| Ensemble members are correlated | All share architecture/loss; spread may understate model uncertainty | Report across-architecture/loss ablations as secondary; do not claim Bayesian posterior; calibrate explicitly |
| Conformal guarantee invalid under shift | Exchangeability fails for perturbed potentials and extrapolation | Treat OOD coverage as empirical only; never claim finite-sample coverage guarantee on OOD |
| Idealized 1D double well limits external validity | Results may not transfer to realistic systems | State scope explicitly; no claims about quantum dots, nuclear, or quarkonium systems |
| Cost of ensembles and perturbations | 10 seeds × multiple settings can grow | 1D MLP baseline is small; cap ablation grid; estimate runtime before full run |
| Novelty drift / concurrent work | New PINN-UQ papers may appear | Refresh search at milestone; treat novelty as provisional; emphasize specific reliability protocol |
| Overclaiming calibration | Coverage is conditional and sample-size dependent | Report confidence intervals (bootstrap), per-regime coverage, and negative results |

### 13.2 Go/No-Go gates (proposed; not outcomes)

| Gate | Criterion | If failed |
|---|---|---|
| **G0 Literature** | No directly overlapping study found in refreshed search; the calibration distinction from Mahmood et al. (2026b) remains defensible | Reframe to a narrower gap or pause before implementation |
| **G1 Reference** | \(N=2400\) vs \(N=4800\) gives median relative energy difference \(<10^{-5}\) and maximum \(<10^{-4}\) on the dense test grid, with infidelity difference \(<10^{-6}\) | Increase grid/reference method; do not evaluate PINNs until passed |
| **G2 Baseline sanity** | At \(N_{\rm train}=17\), median \(e_E<1\%\) and median infidelity \(<10^{-2}\) over in-distribution test \(\lambda\), with nodal count correct in at least 90% of seed–\(\lambda\) pairs | Debug architecture/optimization; do not interpret UQ results |
| **G3 Reliability signal** | At least one sparse or perturbation regime has failure rate \(\ge10\%\) (using the pre-registered failure definition) or a \(\ge2\times\) median-error degradation relative to \(N_{\rm train}=17\) | If no failures and calibration is already good, reframe as a positive negative-result study or pause |
| **G4 Calibration finding** | At least one regime shows raw nominal-90% coverage deviating from 0.90 by \(>0.10\); post-hoc calibration reduces in-distribution ECE by at least 50% without pathological width increase; failure-detection AUROC is estimated with confidence intervals (target exploratory \(\ge0.7\)) | Report negative/mixed result honestly; reframe contribution as diagnostic benchmark rather than a successful calibration method |
| **G5 Feasibility** | Total seed × experiment budget runs within available free/local compute | Reduce M/ablations; do not add paid compute |

**Decision rule:** proceed to full T5 only if G0, G1, G2, and G5 pass and at least one of G3/G4 yields a defensible, reportable signal. Pause if G0 or G1 fails, or if ensembles cannot be trained reliably. Reframe if G2 passes but G3/G4 show uniformly good reliability with no meaningful failure signal: the contribution would then be a careful negative/null benchmark rather than an uncertainty-calibration method.

---

## 14. Research Roadmap

The full Bengali learning roadmap is in `03_learning_roadmaps/T5_LEARNING_ROADMAP.md` (sections A–I: foundations, numerics/data, PINNs, variational/tracking methods, sparse generalization, uncertainty/calibration, experimental design, self-assessment).

| Week | Work | Deliverable | Gate |
|---|---|---|---|
| 1 | Refresh literature (through 2026-12), finalize novelty memo, pre-register hypotheses/metrics/thresholds | Updated novelty audit; frozen protocol note | G0 |
| 2 | Implement reference FD solver, convergence study, split definitions, phase/normalization conventions | Reference arrays, convergence certificate, frozen config | G1 |
| 3 | Implement B0/B0-R deterministic baseline and train on dense-to-sparse grids; validate optimization | Code + in-distribution accuracy table | G2 |
| 4 | Train 10-member ensembles; compute raw in-distribution calibration metrics | Coverage/ECE/NLL/width/reliability diagrams | G3 (partial) |
| 5 | Add \(\lambda\)-extrapolation and perturbation families; evaluate shift degradation | In-distribution vs OOD reliability report | G3 |
| 6 | Fit variance scaling and split conformal on calibration \(\lambda\); compare on test | Raw vs calibrated comparison table | G4 |
| 7 | Run secondary ablations (M, placement, energy head vs Rayleigh, loss/ansatz sensitivity) | Ablation table; risk–coverage/AUROC analysis | G4 |
| 8 | Analysis, limitations, reproducibility package, final report | Code/config/data release plan + final T5 report | Final review |

**Learning sequence for the researcher:** Raissi et al. (2017) → Mattheakis et al. (2022) → Wu et al. (2025) → Vitoria et al. (2026) → Lakshminarayanan et al. (2017) → Mahmood et al. (2026a) → Mahmood et al. (2026b), with the Bengali roadmap used for worked formulas, misconceptions, exercises, and self-assessment.

---

## 15. References

Fully read in this pilot (alphabetical by author):

1. Lakshminarayanan, B., Pritzel, A., & Blundell, C. (2017). *Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles*. Advances in Neural Information Processing Systems 30 (NIPS 2017). arXiv:1612.01474v3. [https://arxiv.org/abs/1612.01474](https://arxiv.org/abs/1612.01474)
2. Mahmood, T., Arshad, W., Naseer, B., & Raya, A. (2026a). *Physics-Informed Classical and Quantum Neural Networks for One-Dimensional Schrödinger Eigenvalue Problems*. arXiv:2609.22189v1 [quant-ph]. [https://arxiv.org/abs/2609.22189](https://arxiv.org/abs/2609.22189)
3. Mahmood, T., Raya, A., Mahmoud, H. M. A., & Ahmad, A. (2026b). *Physics-informed calibration of the heavy-quarkonium potentials and a matched classical–quantum neural benchmark for the radial Schrödinger problem*. arXiv:2612.16017v1 [hep-ph]. [https://arxiv.org/abs/2612.16017](https://arxiv.org/abs/2612.16017)
4. Mattheakis, M., Schleder, G. R., Larson, D. T., & Kaxiras, E. (2022). *First principles physics-informed neural network for quantum wavefunctions and eigenvalue surfaces*. NeurIPS 2022 Workshop on Machine Learning and the Physical Sciences; arXiv:2211.04607v3. [https://arxiv.org/abs/2211.04607](https://arxiv.org/abs/2211.04607)
5. Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2017). *Physics Informed Deep Learning (Part I): Data-driven Solutions of Nonlinear Partial Differential Equations*. arXiv:1711.10561v1 [cs.AI]. [https://arxiv.org/abs/1711.10561](https://arxiv.org/abs/1711.10561)
6. Vitoria, L. d. S., Santos, M. d. A., Almeida, G. C. d. S. V. d., Vitoria, D. C. d. S. R., & Pirôpo, G. d. J. (2026). *Learning quantum eigenspaces under geometric symmetry breaking with Rayleigh–Ritz physics-informed neural networks*. Physica Scripta 101, 406001. DOI: [10.1088/1402-4896/aeac8e](https://doi.org/10.1088/1402-4896/aeac8e)
7. Wu, Y.-Q., Liu, X., Li, H., & Wang, F. (2025). *Energy-embedded neural solvers for one-dimensional quantum systems*. Physical Review A 112, 062611. DOI: [10.1103/s3qz-xdgp](https://doi.org/10.1103/s3qz-xdgp); arXiv:2505.24194v1. [https://arxiv.org/abs/2505.24194](https://arxiv.org/abs/2505.24194)

Abstract-only adjacent papers discovered in the T5 search (used only for landscape/novelty checks; not treated as full-text evidence):

8. Agrawal, A. A., Getelina, J. C., Francis, A., & Kemper, A. F. (2025). *Cheaper and more noise-resilient quantum state preparation using eigenvector continuation*. Phys. Rev. A 111, 032607. arXiv:2406.17037v3. [https://arxiv.org/abs/2406.17037](https://arxiv.org/abs/2406.17037)
9. Brevi, L., Mandarino, A., & Prati, E. (2024). *A Tutorial on the Use of Physics-Informed Neural Networks to Compute the Spectrum of Quantum Systems*. Technologies 12, 174. DOI: [10.3390/technologies12100174](https://doi.org/10.3390/technologies12100174); arXiv:2407.20669v2. [https://arxiv.org/abs/2407.20669](https://arxiv.org/abs/2407.20669)
10. Fernandez Bonder, J., & Salort, A. M. (2025, revised 2026). *A PINNs approach for the computation of eigenvalues in elliptic problems*. arXiv:2507.03126v4. [https://arxiv.org/abs/2507.03126](https://arxiv.org/abs/2507.03126)
11. Liu, A., Hao, C.-H., Wen, C., Wang, S.-J., & Wang, J. (2026). *Learning Boson Star Solution Families with Physics-Informed Neural Networks*. arXiv:2608.21845v1. [https://arxiv.org/abs/2608.21845](https://arxiv.org/abs/2608.21845)
12. Mian, H. (2025). *Physics-Informed Neural Solvers for Periodic Quantum Eigenproblems*. arXiv:2512.21349v1. [https://arxiv.org/abs/2512.21349](https://arxiv.org/abs/2512.21349)
13. Panahi, M., Porta, G. M., Riva, M., & Guadagnini, A. (2024). *Modelling parametric uncertainty in PDEs models via Physics-Informed Neural Networks*. Advances in Water Resources, 104870. DOI: [10.1016/j.advwatres.2024.104870](https://doi.org/10.1016/j.advwatres.2024.104870); arXiv:2408.04690v1. [https://arxiv.org/abs/2408.04690](https://arxiv.org/abs/2408.04690)
14. Raj, A., Gudumotou, C. E., Bun, S., Srinivasa, K., & Sarshar, A. (2025). *Deep Operator Networks for Bayesian Parameter Estimation in PDEs*. arXiv:2501.10684v2. [https://arxiv.org/abs/2501.10684](https://arxiv.org/abs/2501.10684)
15. Rowan, C., Evans, J., Maute, K., & Doostan, A. (2025). *Solving engineering eigenvalue problems with neural networks using the Rayleigh quotient*. arXiv:2506.04375v1. [https://arxiv.org/abs/2506.04375](https://arxiv.org/abs/2506.04375)
16. Solinas, M., Barton, B., Zhang, Y., Nys, J., & Carrasquilla, J. (2025). *Biorthogonal Neural Network Approach to Two-Dimensional Non-Hermitian Systems*. arXiv:2508.01072v1; DOI: [10.1103/3kk2-3fsj](https://doi.org/10.1103/3kk2-3fsj)
17. Spyrou, I., Tsepas, C., Prassa, V., & Rekatsinas, C. (2026). *Probabilistic Physics-Informed Neural Solvers for Woods-Saxon Parameter Identification: A Coupled Forward-Inverse Approach*. arXiv:2609.26169v1. [https://arxiv.org/abs/2609.26169](https://arxiv.org/abs/2609.26169)
18. Tshipi, J. T., & Cornell, A. S. (2026). *Seed-Robust PINN Determination of \(s\)-Wave Bound States and Jost-Function-Based Vertex Constants in \({}^{208}_{\Lambda}\)Pb*. arXiv:2606.05940v1. [https://arxiv.org/abs/2606.05940](https://arxiv.org/abs/2606.05940)

---

## 16. Source and Evidence Notes

- **Full-text papers read (7):** Mattheakis et al. (2022), Vitoria et al. (2026), Raissi et al. (2017, Part I), Lakshminarayanan et al. (2017), Wu et al. (2025, arXiv:2505.24194v1), Mahmood et al. (2026a, arXiv:2609.22189v1), and Mahmood et al. (2026b, arXiv:2612.16017v1). Reading notes are in `02_paper_reading_notes/T5/`.
- **Access statuses:** the seven papers above are **Full text retrieved and read**. The adjacent papers in references 8–18 are **Abstract only** (arXiv metadata and abstracts retrieved; full texts not read). No T5 source was classified overall as **Metadata only** or **Inaccessible**. Scope note on Wu et al. (2025): the publisher PDF was not accessed; the arXiv v1 full text was read and the published APS record (volume, article number, date, DOI) was verified separately from the open abstract/metadata page.
- **Search scope and limitations:** discovery was performed on 2026-12-22 via arXiv search (four T5 search groups), Semantic Scholar through Composio (metadata/citation support; batch requests hit HTTP 429 and were kept small/sequential), FreeLLMAPI `web_search` for official-page verification, and official arXiv/APS/DOI pages. No paid tool was used. The search is bounded and is not a systematic review; absence of a directly overlapping paper is not proof of novelty.
- **Version caveats:** Wu et al. (2025) was read as arXiv v1 (28 pages); the published PRA version may differ in wording. Mahmood et al. (2026a,b) are recent arXiv preprints (August/December 2026) without a verified journal DOI at reading time. Mattheakis et al. (2022) is a 6-page workshop paper. Vitoria et al. (2026) is the publisher-formatted Physica Scripta article.
- **Extraction caveats:** numeric values and equations were checked against extracted PDF text; layout extraction can garble subscripts, minus signs, and table notes. In Mahmood et al. (2026a), the table note explaining an anomalous PIQNN entry and a finite-well offset was not present in the accessible extracted text; treat those table numbers with caution. Any number reused in a manuscript must be re-checked against the original PDF page.
- **Proposed vs reported:** Section 6 (potential, grids, perturbations, splits), Section 10 (architecture, loss weights, optimizers), Section 12, and Section 13 thresholds are **Recommendations** to be frozen and validated, not results. No experimental implementation, dataset generation, or performance evaluation was performed in the pilot.
- **Reproducibility and honesty:** training is physics-only; calibration and test references are supervised evaluation/calibration resources and must remain separate. The contribution statement is deliberately modest until experiments support stronger claims.
