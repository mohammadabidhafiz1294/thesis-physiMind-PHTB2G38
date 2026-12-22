# Reading Note 01 — Mattheakis et al. (2022)

## Bibliographic Record

- **Title:** First principles physics-informed neural network for quantum wavefunctions and eigenvalue surfaces
- **Authors:** Marios Mattheakis, Gabriel R. Schleder, Daniel T. Larson, Efthimios Kaxiras
- **Identifier:** arXiv:2211.04607v3 [cs.LG] (20 Nov 2022); arXiv DOI: [10.48550/arXiv.2211.04607](https://doi.org/10.48550/arXiv.2211.04607)
- **Venue:** NeurIPS 2022 Workshop on Machine Learning and the Physical Sciences (workshop paper)
- **Length:** 6 pages
- **File read:** Local project PDF, `First principles physics-informed neural network for quantum wavefunctions and eigenvalue surfaces.pdf`
- **Access status:** **Full text retrieved and read**

## One-Paragraph Summary

`[Explicit]` The authors build a physics-informed neural network that learns the ground-state wavefunction and energy of the hydrogen molecular ion H₂⁺ as continuous, differentiable functions of the internuclear distance R. The network embeds an approximate LCAO wavefunction and inversion symmetry, adds a neural correction gated by a function of R, and predicts energy through a separate network that depends only on R. It is trained with a Schrödinger residual loss plus a cutoff boundary loss, then the energy network is fine-tuned. `[Explicit]` The paper reports one training run that took under five minutes on a Tesla V100 and shows that the learned E(R) follows the reference curve, can dip slightly below it, while the expectation value ⟨Ĥ⟩ stays above the reference; autograd derivatives of E(R) give forces without finite-difference error. `[Inferred]` This is the closest local ancestor of T5's parametric eigenstate-tracking idea, but it is deterministic, single-state, single-molecule, and contains no uncertainty calibration or sparse-parameter reliability analysis.

## Problem and Motivation

- `[Explicit]` Most PINN eigenvalue solvers learn a solution for one fixed Hamiltonian; the paper asks for parametric wavefunctions and eigenvalue surfaces over a continuous nuclear coordinate R.
- `[Explicit]` The Coulomb potential has singularities that produce wavefunction cusps; hard-wiring a physics-inspired LCAO form plus a neural correction is intended to capture those cusps while keeping the solution smooth and differentiable.
- `[Explicit]` A parametric energy surface E(R) allows forces dE/dR and vibrational properties to be obtained by automatic differentiation.

## Method

### Hamiltonian and target

- `[Explicit]` Atomic units are used. The electronic Hamiltonian for H₂⁺ with nuclei on the x-axis at ±R is written as
  \[
  \hat H=-\tfrac12\nabla^2-\frac{1}{|\mathbf r-\mathbf R_1|}-\frac{1}{|\mathbf r-\mathbf R_2|},
  \]
  and the network seeks the electronic ground-state ψ(r; R) and energy E(R). (Equation 1 in the paper; symbols reconstructed from the PDF text.)
- `[Explicit]` Total energy plotted in Fig. 3 adds the nuclear repulsion 1/(2R) to the electronic energy.

### Architecture

- `[Explicit]` Inputs are the electron coordinates r = (x, y, z) and the internuclear distance R.
- `[Explicit]` An **Atomic Unit** builds hydrogenic 1s-like features φ₁, φ₂ = exp(−|r − R_i|); the LCAO unit forms ψ_LCAO = φ₁ + φ₂ for the symmetric ground state.
- `[Explicit]` A **Basis Unit** is a fully connected network (2 hidden layers × 16 neurons, sigmoid activation) whose output N(r; R) is made inversion-symmetric by construction.
- `[Explicit]` A **Gate** f(R) (one hidden layer × 10 neurons) multiplies the Basis Unit correction: ψ(r; R) = ψ_LCAO(r; R) + f(R) ⊙ N(r; R). The gate is meant to learn where the LCAO correction matters, i.e. at small R.
- `[Explicit]` An **Energy Unit** (2 hidden layers × 32 neurons, sigmoid) takes only R as input and outputs E(R), so the predicted energy is independent of electron position.
- `[Explicit]` After initial training, the Basis Unit and gate are frozen and the Energy Unit is fine-tuned alone.

### Loss and optimization

- `[Explicit]` The loss is (Eq. 3)
  \[
  \mathcal L=\left\langle\left(\hat H\psi(\mathbf r_i;R_i)-E(R_i)\psi(\mathbf r_i;R_i)\right)^2\right\rangle_i
  +\left\langle\psi(\mathbf r_i;R_i)^2\right\rangle_{|\mathbf r_i|>r_{\rm cut}},
  \]
  i.e. a mean-squared Schrödinger residual plus a soft cutoff boundary penalty outside r_cut.
- `[Explicit]` Training uses 10⁶ points with r ∈ a Cartesian box around the molecule (the extracted text loses the minus signs on the box bounds), cutoff r_cut = 17.5, and R ∈ [0.2, 3].
- `[Explicit]` Points are resampled every epoch.
- `[Explicit]` Adam optimizer, learning rate 8 × 10⁻³, 5 × 10³ epochs, checkpoint at lowest loss; fine-tuning of the Energy Unit uses Adam with learning rate 10⁻⁴.
- `[Explicit]` Implementation is in PyTorch; code is linked at `https://github.com/mariosmat/PINN_for_quantum_wavefunction_surfaces`.
- `[Explicit]` Training took less than 5 minutes on an NVIDIA Tesla V100 (256 GB memory).

## Data and Evaluation

- **Data type:** `[Explicit]` Synthetic collocation points inside the computational box; no measured dataset is used.
- **Reference:** `[Explicit]` Reference H₂⁺ ground-state electronic energies come from a literature source cited as Ref. [5] in the paper.
- **Evaluation quantities:** `[Explicit]` E(R) from the Energy Unit, the expectation value ⟨Ĥ⟩ computed with the neural wavefunction, the LCAO baseline energy, reference energy, error from reference, gate f(R), and force dE/dR compared with finite differences. The paper states ⟨Ĥ⟩ was calculated with both the neural ψ and the LCAO ψ.
- **Uncertainty/repeats:** `[Explicit]` No uncertainty intervals, calibration analysis, or multi-seed statistics are reported. **Seeds and number of independent training runs:** Not reported in the accessible source.
- **Data/code availability:** `[Explicit]` Code URL is given. **A standalone dataset or exact reference-energy table:** Not reported in the accessible source.

## Results (as reported)

- `[Explicit]` Fig. 3 plots total energy vs R and error vs R. E(R) from the PINN is sometimes **below** the reference energy, which the authors note would violate the variational principle; ⟨Ĥ⟩ is never below the reference.
- `[Explicit]` The gate f(R) gives more weight to the Basis Unit at smaller R, consistent with LCAO becoming less accurate as the ions approach.
- `[Explicit]` The force from autograd dE/dR agrees qualitatively with finite-difference forces; the finite-difference estimate deviates where the force slope is large, which the authors attribute to accumulated numerical differentiation error.
- `[Explicit]` The authors claim accurate ground-state energies, wavefunctions, and forces with training in under five minutes.
- **Quantitative aggregate error table (e.g. MAE/RMSE over R):** Not reported in the accessible source.
- **Excited states, degeneracies, avoided crossings, or parameter perturbations:** Not reported in the accessible source.

## Evidence Assessment

- `[Explicit]` The method solves for one state (ground state, symmetric LCAO branch) of one molecule over one parameter R.
- `[Inferred]` Because the wavefunction is built from an analytic LCAO template and trained on a single deterministic loss, part of the reported accuracy is attributable to the embedded ansatz rather than to general-purpose learning; the paper does not ablate the LCAO embedding.
- `[Inferred]` The energy head E(R) and the wavefunction are only loosely coupled through the residual; the observation that E(R) can fall below the reference while ⟨Ĥ⟩ does not suggests E(R) is not guaranteed to be variational. This is directly relevant to T5's reliability question.
- `[Inferred]` The paper has no train/validation/test split over R in the machine-learning sense, no held-out robustness test beyond the plotted R range, and no reliability metric.

## Limitations and Gaps Relevant to T5

1. **No uncertainty quantification or calibration.** `[Explicit]` The paper reports no predictive distribution, ensemble, error bars, or calibration. This gap is stated by absence; the authors do not discuss UQ.
2. **Single state and single system.** `[Explicit]` Only the H₂⁺ ground state is studied; extension to the antisymmetric state is mentioned as straightforward but not demonstrated.
3. **No sparse-parameter sampling study.** `[Explicit]` R is sampled across [0.2, 3], but the number or placement of distinct R values used for training is not isolated as an experimental variable. **Number of distinct R values / R-grid ablations:** Not reported in the accessible source.
4. **No potential perturbations.** `[Explicit]` Model error is not injected or tested; only the bare Coulomb Hamiltonian is solved.
5. **Reliance on known structure.** `[Inferred]` The LCAO template and inversion-symmetric Basis Unit encode substantial problem-specific prior knowledge. Transfer to unknown potentials is not tested.
6. **Limited evaluation metrics.** `[Inferred]` Errors are displayed mainly as curves; no eigenfunction fidelity, nodal check, or worst-case error summary is reported.

## T5 Relevance and Actionable Takeaways

- `[Explicit]` This paper establishes that a PINN can represent a continuous eigenvalue/eigenfunction family as a function of a physical parameter, which is the core capability T5 wants to stress-test.
- `[Inferred]` It is a **closest conceptual ancestor** but not a direct competitor for T5's proposed contribution, because it has no uncertainty-calibrated reliability assessment, no sparse-parameter design, and no distribution shift.
- `[Recommendation]` In the T5 brief, cite Mattheakis et al. for the "parametric PINN eigenvalue surface" baseline and for the observation that an independently predicted E(R) can be non-variational; use that observation to justify comparing energy-head predictions against Rayleigh-quotient estimates and to include a variational diagnostic.
- `[Recommendation]` Do not claim novelty for "learning parametric eigenvalues/eigenfunctions with PINNs"; that is already demonstrated here. The potential T5 contribution must be the reliability/calibration protocol and its evaluation under sparse sampling and perturbations.
- `[Recommendation]` Use the paper's gate/LCAO idea only as background; T5's simplest baseline should avoid problem-specific templates so that reliability claims are not confounded by hand-built features.

## Key Equations Verified in the Extracted PDF Text

- Eq. (1): Coulomb Hamiltonian with kinetic term −½∇² and two Coulomb attractions. `[Explicit]`
- Eq. (2): ψ = ψ_LCAO + f(R) ⊙ N. `[Explicit]`
- Eq. (3): residual MSE plus cutoff boundary penalty. `[Explicit]`

## Questions Left Open

- How accurate is E(R) quantitatively across R ∈ [0.2, 3]? The figure suggests errors around the 10⁻²–10⁻¹ a.u. scale on the plotted axis, but no numeric summary is given.
- Would the method remain stable under a sparse R grid or under a changed potential (e.g. screened Coulomb)? Not tested.
- Does E(R) beat ⟨Ĥ⟩ or vice versa under held-out R values? Not reported; only plotted curves are shown.

## Access Notes

- Full text was read from the local PDF (6 pages). Equations and symbols were cross-checked against the extracted text; superscripts/minus signs can be lost by extraction, so any direct quotation of equations in a manuscript should be re-checked against the PDF page.
- No publisher paywall was involved for this local copy.
