# T1 Research Brief — Spatially Varying Reliability and Identifiability of Sparse-Electrode EIT under Model Mismatch

- **Document type:** Research idea brief (post-T5 topic audit; literature-grounded proposal, not an experimental report)
- **Date:** 2026-12-23
- **Novelty status:** Qualified and provisional ("not found in the examined sources"); see `00_project_management/T1_NOVELTY_OVERLAP_AUDIT.md`.
- **Evidence labels:** `Explicit`, `Inferred`, `Recommendation`.

## 1. Working Title

**Spatially Varying Reliability and Identifiability of Sparse-Electrode Electrical Impedance Tomography under Contact-Impedance and Electrode-Position Mismatch.**

## 2. Research Domain

Inverse problems and medical/industrial imaging: electrical impedance tomography (EIT), complete electrode model (CEM), Bayesian inversion, physics-informed neural networks, model-mismatch sensitivity, identifiability and uncertainty calibration.

## 3. Problem Statement

`[Explicit]` EIT reconstructs internal conductivity from boundary current/voltage measurements. The complete electrode model accounts for electrode geometry and contact impedance and is the most realistic measurement model (Dardé & Staboulis, 2013). `[Explicit]` Small errors in boundary shape or contact impedance can produce large reconstruction artifacts (Agnelli et al., 2021). `[Explicit]` Bayesian posterior UQ with CEM and parametric CEM already exists (Bazahica et al., 2025), and physics-informed/neural EIT reconstruction exists (Yang et al., 2026; Smyl et al., 2025). `[Inferred]` The unresolved practical question is how sparse electrode arrays interact with contact-impedance and electrode-position mismatch to produce spatially varying identifiability and miscalibrated uncertainty, and whether Bayesian vs neural reconstructions fail in the same regions.

## 4. Research Question

- **RQ1 (identifiability):** How does electrode sparsity change spatially resolved sensitivity/identifiability, and which regions become unreliable?
- **RQ2 (mismatch):** How do contact-impedance error and electrode-position error bias reconstruction and uncertainty, separately and jointly?
- **RQ3 (method comparison):** Do Bayesian posterior intervals and physics-informed neural reconstruction uncertainty remain calibrated under mismatch, and do their failure regions coincide?
- **RQ4 (diagnostics):** Can forward-model/observable diagnostics (e.g. residual structure, posterior contraction, sensitivity/uncertainty scores) flag unreliable regions or reconstructions?

## 5. Hypothesis

- **H1:** Reducing electrode count creates spatially non-uniform identifiability loss concentrated away from electrodes/interior.
- **H2:** Contact-impedance mismatch biases boundary-adjacent conductivity more than electrode-position mismatch, or vice versa; their joint effect is not additive.
- **H3:** Bayesian posterior intervals undercover in poorly identifiable regions when the forward model is misspecified; neural reconstructions can have low average error but spatially structured failures.
- **H4:** Uncertainty/sensitivity diagnostics predict reconstruction failure better than chance and complement average-error metrics.

## 6. One-Sentence Research Task

Build a small 2D synthetic EIT benchmark varying electrode count and contact/position mismatch, then measure spatially resolved identifiability, reconstruction error, interval calibration, and failure-detection diagnostics for Bayesian and physics-informed neural reconstructions against CEM ground truth.

## 7. Existing Approaches

`[Explicit]` CEM and contact-impedance analysis (Dardé & Staboulis, 2013); simultaneous deterministic reconstruction of conductivity, boundary shape, and contact impedances (Agnelli et al., 2021); QMC posterior UQ with CEM/parametric CEM (Bazahica et al., 2025); hierarchical Bayesian EIT with contact impedance on KTC23 (Pragliola et al., 2024); physics-embedded CNN+PINN dual learning (Yang et al., 2026); PINN EIT (Smyl et al., 2025); optimal experimental design for lung EIT (Arsene, 2026); sparse-electrode tactile EIT (Dong et al., 2024).

## 8. Closest Competing Papers

1. **Bazahica, Kaarnioja & Roininen (2025), *Inverse Problems* 41(6), 65002** — Bayesian QMC UQ with CEM and parametric CEM.
2. **Yang et al. (2026), *Neural Networks* 197, 108464** — physics-embedded dual-learning CNN+PINN EIT.
3. **Agnelli et al. (2021), arXiv:2104.02043** — simultaneous conductivity/contact-impedance/boundary-shape reconstruction.
4. **Pragliola et al. (2024), arXiv:2405.03343** — hierarchical Bayesian EIT with contact impedance, KTC23.
5. **Smyl et al. (2025), *Neural Networks* 188, 107410** — PINN EIT (metadata/abstract only).

## 9. Evidence-Supported Research Gap

`[Inferred]` Joint spatially resolved calibration/identifiability analysis of sparse-electrode EIT under contact-impedance and electrode-position mismatch, comparing Bayesian and physics-informed neural reconstruction failure modes. Not found in the examined sources.

## 10. Proposed Contribution

`[Recommendation]` A controlled 2D synthetic CEM benchmark with: (i) electrode-count and mismatch sweeps; (ii) spatially resolved identifiability/sensitivity maps; (iii) calibration metrics (coverage, interval width, posterior contraction) and reconstruction error separated by region; (iv) mismatch-sensitivity and failure-detection diagnostics; (v) comparison of Bayesian (CEM-based) and physics-informed neural baselines.

## 11. Mathematical Formulation

CEM forward model on domain `Ω` with electrodes `e_l`: `∇·(σ∇u)=0` in `Ω`; `u + z_l σ ∂_n u = U_l` on electrode `e_l`; `∫_{e_l} σ ∂_n u ds = I_l`; `σ ∂_n u = 0` elsewhere; conservation `Σ I_l = 0`, gauge for `U`. Measurements `V = F(σ, z, positions) + ε`. Mismatch: reconstructed model uses `ẑ = z(1+δ_z)` or perturbed electrode positions; sparse arrays use `L < L_full` electrodes. Evaluate spatially resolved error and calibration: for each pixel/region `r`, coverage `P(σ_r ∈ CI_r)`, error, posterior variance/contraction, sensitivity `||∂V/∂σ_r||`, and failure AUROC. State explicitly that CEM is the measurement model and boundary-shape mismatch is either controlled or excluded.

## 12. Dataset/Benchmark Availability

`[Recommendation]` Self-generated 2D circular-domain phantoms with known conductivity inclusions (e.g. circular/elliptical targets) and CEM synthetic measurements; optionally the public Kuopio Tomography Challenge 2023 dataset if access/licensing is verified. No paid data required.

## 13. Ground-Truth Strategy

`[Explicit]` Known synthetic conductivity fields and CEM-generated voltages with controlled noise and mismatch; mesh-refinement check for forward solver; analytic/sanity checks (homogeneous tank, small contrast); report forward-model convergence before inverse experiments.

## 14. Baseline Methods

`[Recommendation]` Linearized/difference EIT with CEM; regularized Gauss–Newton/TV; hierarchical Bayesian/MAP with contact-impedance prior (Pragliola-style); QMC/posterior sampling for small cases (Bazahica-style); physics-informed neural reconstruction (Yang/Smyl-style) or a lightweight PINN baseline; simultaneous reconstruction (Agnelli-style) where applicable.

## 15. Evaluation Metrics

`[Explicit]` Reconstruction error (relative L2, per-region RMSE), inclusion contrast/shape metrics, spatially resolved coverage of posterior intervals, interval width, posterior contraction, calibration error, mismatch bias, failure AUROC/AUPRC, runtime. Keep reconstruction accuracy and uncertainty calibration separate.

## 16. Experimental Design

`[Recommendation]` Factorial sweep: electrode count (e.g. 16/8/4) × mismatch type (none, contact-impedance scale, electrode-position jitter, joint) × mismatch magnitude × noise level × method; multiple random seeds/phantoms; report all trials and per-region summaries; pre-register primary metrics (regional error, coverage, failure AUROC).

## 17. Computational Requirements

`[Recommendation]` Small 2D meshes (~hundreds–few thousand nodes), CPU-only Python (NumPy/SciPy/sparse FEM); Bayesian sampling/QMC for small cases; lightweight neural baseline; expected minutes-to-hours on a laptop. No GPU or paid compute required.

## 18. 12–16-Week Feasibility

`[Recommendation]` Moderate: weeks 1–3 CEM forward solver and mesh/reference checks; 4–5 phantoms/mismatch generators; 6–8 Bayesian/regularized baselines; 9–10 neural baseline; 11–12 calibration/regional analysis; 13–16 writing. Forward-solver implementation and Bayesian sampling cost are the main timeline risks.

## 19. Risks and Limitations

- `[Inferred]` Implementing CEM correctly (electrode contacts, gauge, conservation) is error-prone; validate against analytical/homogeneous cases.
- `[Inferred]` Bayesian posterior sampling may be expensive even in 2D; use small meshes/low-dimensional parameterizations or QMC approximations.
- `[Explicit]` Bazahica et al. and Pragliola et al. already cover Bayesian UQ/contact impedance; novelty depends on the sparse-electrode spatial calibration framing.
- `[Inferred]` Neural baseline may be unstable or slow on CPU; keep it lightweight.
- `[Inferred]` Synthetic 2D scope limits clinical claims.

## 20. Fallback Plan

`[Recommendation]` If Bayesian sampling is infeasible, use Laplace/linearized posterior or ensemble/KTC23 MAP with bootstrap; if the neural baseline fails, narrow to Bayesian-vs-regularized comparison; if direct overlap appears, reframe as a mismatch-sensitivity diagnostic benchmark.

## 21. Learning Prerequisites

PDE-constrained inverse problems, finite-element method, CEM formulation, regularization/Tikhonov/TV, Bayesian inversion/MCMC or QMC, sensitivity/identifiability, basic neural networks/PINNs, calibration metrics.

## 22. References

1. Bazahica, L., Kaarnioja, V., & Roininen, L. (2025). *Uncertainty quantification for electrical impedance tomography using quasi-Monte Carlo methods*. Inverse Problems, 41(6), 65002. DOI: 10.1088/1361-6420/add6d0. arXiv:2411.11538v2.
2. Yang, X., Zhang, Y., Chen, H., Ma, G., & Wang, X. (2026). *A physics-embedded dual-learning imaging framework for electrical impedance tomography*. Neural Networks, 197, 108464. DOI: 10.1016/j.neunet.2025.108464. arXiv:2412.17827v2.
3. Agnelli, J. P., Kolehmainen, V., Lassas, M., & Ola, P. (2021). *Simultaneous reconstruction of conductivity, boundary shape and contact impedances in electrical impedance tomography*. arXiv:2104.02043v2.
4. Dardé, J., & Staboulis, S. (2013). *Electrode modelling: The effect of contact impedance*. arXiv:1312.4202v2.
5. Pragliola, M., Calvetti, D., Somersalo, E., et al. (2024). *An efficient hierarchical Bayesian method for the Kuopio tomography challenge 2023*. arXiv:2405.03343v1.
6. Smyl, D., Tallman, T. N., Homa, L., Flournoy, C., Hamilton, S. J., & Wertz, J. (2025). *Physics Informed Neural Networks for Electrical Impedance Tomography*. Neural Networks, 188, 107410. DOI: 10.1016/j.neunet.2025.107410 (metadata/abstract only).
7. Arsene, C. (2026). *Computational Comparison of Optimal Experimental Design Strategies for Two- and Three-Dimensional Lung Electrical Impedance Tomography*. arXiv:2611.38687v1 (metadata/abstract only).
8. Dong, H., Liu, R. B., et al. (2024). *Data-efficient Tactile Sensing with Electrical Impedance Tomography*. arXiv:2411.12658v2 (metadata/abstract only).
9. Zhu, K., & Liu, J. (2026). *Adaptive Nesterov Momentum Method for Electrical Impedance Tomography with the CEM*. arXiv:2608.25837v1 (metadata/abstract only).
10. Hajikarimian, Y., & Karimi, Z. (2026). *Simulation to Experiment Generalization in Reconstruction-Free Electrical Impedance Tomography*. arXiv:2612.02191v1 (metadata/abstract only).
11. Alghamdi, A. M. A., et al. (2023). *CUQIpy: II. Computational uncertainty quantification for PDE-based inverse problems*. arXiv:2305.16951v2 (metadata/abstract only).

## 23. Evidence and Verification Notes

- Full text read for 5 papers (notes in `02_paper_reading_notes/T1/`); 1 additional paper (Smyl et al.) verified at metadata/abstract level; remaining entries metadata/abstract only.
- arXiv HTML extraction; equations/tables not page-checked; CEM equations are standard definitions (Dardé & Staboulis, 2013).
- DOI metadata verified for Bazahica et al. (2025) and Yang et al. (2026); Smyl et al. (2025) DOI metadata verified via search.
- No experiments, code, or datasets were produced; all design choices are recommendations.
- Novelty is provisional; refresh literature before implementation.
