# T8 Research Brief — Reliability Assessment of Sparse Dynamical System Discovery under Irregular Sampling and Correlated Measurement Noise

- **Document type:** Research idea brief (post-T5 topic audit; literature-grounded proposal, not an experimental report)
- **Date:** 2026-12-23
- **Novelty status:** Qualified and provisional ("not found in the examined sources"); see `00_project_management/T8_NOVELTY_OVERLAP_AUDIT.md`.
- **Evidence labels:** `Explicit`, `Inferred`, `Recommendation`.

## 1. Working Title

**Reliability Assessment of Sparse Dynamical System Discovery under Irregular Sampling and Correlated Measurement Noise.**

## 2. Research Domain

Computational science, applied mathematics and scientific machine learning: sparse identification of nonlinear dynamics (SINDy), numerical differentiation, weak-form SINDy, sparse regression, uncertainty quantification, calibration, and model-selection reliability.

## 3. Problem Statement

`[Explicit]` SINDy recovers governing equations as a sparse linear combination of library terms from trajectory data. Its reliability depends on derivative estimation, sparse regression, thresholding/model selection, and noise structure. `[Explicit]` PSI-SINDy shows that correlated noise causes its post-selection coefficient intervals to undercover (81.86% vs 95% with supplied scale, lower with estimated scale), and Conformal SINDy notes exchangeability is violated for dependent time series. `[Explicit]` Weak SINDy theory is for white noise; E-SINDy/Conformal SINDy do not systematically evaluate irregular sampling. `[Inferred]` The unresolved practical question is whether reliability statements remain calibrated when measurement noise is temporally correlated and observations are irregularly spaced, and how support recovery, coefficient uncertainty, and forecast uncertainty degrade differently.

## 4. Research Question

- **RQ1 (support reliability):** How do exact support recovery, false-discovery rate, and model-selection stability degrade with correlated noise and irregular sampling?
- **RQ2 (coefficient/forecast calibration):** Do ensemble, conformal, and post-selection intervals retain nominal coverage under correlated noise and irregular sampling, and does dependence-aware resampling/weighting restore calibration?
- **RQ3 (failure detection):** Can uncertainty/diagnostic scores predict support or forecast failures better than chance?

## 5. Hypothesis

- **H1:** Correlated noise causes stronger undercoverage and support instability than i.i.d. noise at equal marginal variance.
- **H2:** Irregular sampling interacts with derivative/weak-form estimation and worsens support recovery more for strong-form differentiation than weak-form methods.
- **H3:** Dependence-aware resampling (block bootstrap/weighted conformal) improves calibration relative to row bootstrap, but not necessarily to nominal levels under strong dependence.
- **H4:** Coefficient recovery and trajectory prediction accuracy are distinct and can rank methods differently.

## 6. One-Sentence Research Task

Build a small-ODE synthetic benchmark varying noise correlation and sampling irregularity, then evaluate support recovery, coefficient/forecast interval calibration, and failure detection for SINDy variants and dependence-aware uncertainty procedures against known equations.

## 7. Existing Approaches

`[Explicit]` SINDy (sparse regression), E-SINDy (bagging ensemble, inclusion probabilities), Conformal SINDy (conformal prediction for forecasts/model selection/coefficients), PSI-SINDy (post-selection inference), Weak SINDy (integral weak form), Multi-Fidelity SINDy (heteroscedastic weighting), mesh-free SINDy (neural AD for arbitrary sensor placement), Bayesian SINDy variants, differentiation-method uncertainty studies.

## 8. Closest Competing Papers

1. **PSI-SINDy** (Islam et al., 2026, arXiv:2610.11486v1): post-selection tests/CIs; correlated-noise undercoverage reported; dependent noise listed open.
2. **Conformal SINDy** (Fasel, 2025, arXiv:2507.11739v1): conformal forecast/model-selection/coefficient intervals; exchangeability caveat.
3. **E-SINDy** (Fasel et al., 2021, arXiv:2111.10992v1): bagging ensemble UQ baseline.
4. **Weak SINDy** (Messenger & Bortz, 2020, arXiv:2005.04339v3): weak-form white-noise robustness.

## 9. Evidence-Supported Research Gap

`[Inferred]` Joint calibration and failure-detection analysis of SINDy reliability under **temporally correlated measurement noise and irregular sampling** across support recovery, coefficient intervals, and forecast intervals, comparing dependence-aware uncertainty procedures with existing baselines. Not found in the examined sources.

## 10. Proposed Contribution

`[Recommendation]` A diagnostic/calibration benchmark for small ODE systems: controlled correlated-noise and irregular-sampling generators, a metric suite separating support recovery, coefficient inference, and forecast accuracy/calibration, and an evaluation of dependence-aware resampling/weighting variants (block bootstrap, weighted conformal, weak-form weighting) against PSI-SINDy/Conformal SINDy/E-SINDy/Weak SINDy baselines.

## 11. Mathematical Formulation

Data: `x(t_i) = x_true(t_i) + ε_i`, with `ε_i` zero-mean Gaussian with marginal variance `σ²` and temporal covariance `Cov(ε_i, ε_j) = σ² ρ^{|i-j|}` (AR(1)-like) or block-correlated; sampling times `t_i` irregular (jittered/uniform-with-gaps). SINDy: `ẋ ≈ Θ(x) Ξ`, sparse `Ξ`; support `S = supp(Ξ)`. Evaluate coverage `P(ξ_j ∈ CI_j)`, Type I error, power, support F1, coefficient error, trajectory error, interval width, ECE-like calibration. Correlated noise generator should preserve marginal variance while varying `ρ`.

## 12. Dataset/Benchmark Availability

`[Recommendation]` Self-generated synthetic ODE data (Lorenz, Duffing, Van der Pol, Lotka–Volterra) with known equations; no external dataset needed. Existing open SINDy implementations (PySINDy) can be used if available; no data download required.

## 13. Ground-Truth Strategy

`[Explicit]` Known equations and coefficients; numerical reference trajectories with controlled solver tolerances; noise/sampling generators with fixed seeds. Report reference-integration convergence before experiments.

## 14. Baseline Methods

`[Recommendation]` Standard SINDy (finite-difference derivatives), Weak SINDy, E-SINDy (row bootstrap), Conformal SINDy, PSI-SINDy (if implementation available or reimplemented from paper), Multi-Fidelity weighting where applicable; differentiation methods (finite difference vs weak form).

## 15. Evaluation Metrics

`[Explicit]` Exact support recovery, false-discovery rate, false-negative rate, coefficient error, trajectory prediction error, model-selection stability, confidence-interval coverage, interval width, Type I error, statistical power, failure AUROC/AUPRC, risk–coverage. Keep coefficient recovery and trajectory prediction separate.

## 16. Experimental Design

`[Recommendation]` Factorial sweep: system × noise correlation `ρ ∈ {0, 0.3, 0.6, 0.9}` × sampling regularity (uniform, jittered, missing-block) × noise level `σ` × method; repeated independent trials (e.g. 20–50) with fixed seeds; report all trials and per-regime summaries; pre-register primary metrics (support F1, coverage, width).

## 17. Computational Requirements

`[Recommendation]` Small ODEs, libraries of ~10–20 terms, CPU-only; PySINDy/NumPy/SciPy; expected minutes-to-hours on a laptop. No GPU or paid compute required.

## 18. 12–16-Week Feasibility

`[Recommendation]` High: weeks 1–2 literature refresh/reference implementation; 3–4 data/noise generators; 5–8 baseline and main experiments; 9–10 dependence-aware variants; 11–12 analysis/ablations; 13–16 writing. Feasible within the timeline if scope stays on ODEs.

## 19. Risks and Limitations

- `[Inferred]` Results may show existing methods are already robust, yielding a negative/diagnostic result.
- `[Explicit]` PSI-SINDy may be hard to reimplement exactly; its implementation availability is unverified.
- `[Inferred]` Correlated-noise generators can confound noise level with effective sample size; must report marginal variance and correlation length.
- `[Inferred]` Synthetic ODE scope limits external validity.

## 20. Fallback Plan

`[Recommendation]` If dependence-aware methods do not improve calibration, reframe as a negative benchmark quantifying failure of exchangeability-based UQ; if a direct overlap is found, narrow to a specific regime (e.g. missing-block sampling) or pivot to another topic.

## 21. Learning Prerequisites

Sparse regression/Lasso/STLS, numerical differentiation, SINDy basics, bootstrap/conformal prediction, time-series dependence (autocorrelation, block bootstrap), basic hypothesis testing and calibration metrics.

## 22. References

1. Islam, A., Nishino, S., Shiraishi, T., & Takeuchi, I. (2026). *PSI-SINDy: Post-Selection Inference for Sparse Identification of Nonlinear Dynamics*. arXiv:2610.11486v1.
2. Fasel, U. (2025). *Sparse Identification of Nonlinear Dynamics with Conformal Prediction*. arXiv:2507.11739v1.
3. Fasel, U., Kutz, J. N., Brunton, B. W., & Brunton, S. L. (2021). *Ensemble-SINDy*. arXiv:2111.10992v1.
4. Messenger, D. A., & Bortz, D. M. (2020). *Weak SINDy: Galerkin-Based Data-Driven Model Selection*. arXiv:2005.04339v3.
5. Khilchuk, M., Markov, I., & Hvatov, A. (2025). *Differentiation methods as a systematic uncertainty source in equation discovery*. arXiv:2512.12666v1.
6. Zacchei, F., Larrañaga, A., Frangi, A., Manzoni, A., & Brunton, S. L. (2026). *Multi-Fidelity SINDy*. arXiv:2606.15690v1.
7. Gao, M. L., Kutz, J. N., & Font, B. (2025). *Mesh-free sparse identification of nonlinear dynamics*. arXiv:2505.16058v1.
8. Banna, F. A., et al. (2025). *Unrolled-SINDy*. arXiv:2510.18611v1 (abstract only).
9. Larrañaga, A., Fasel, U., & Brunton, S. L. (2026). *How Low Can You Go? Active Learning for Sparse Model Discovery*. arXiv:2606.12182v1 (abstract only).
10. Hirsh, S. M., Barajas-Solano, D. A., & Kutz, J. N. (2021). *Sparsifying Priors for Bayesian Uncertainty Quantification in Model Discovery*. arXiv:2107.02107v1 (metadata/abstract only).
11. Champneys, M. D., & Rogers, T. J. (2024). *BINDy*. arXiv:2408.08062v3 (metadata/abstract only).

## 23. Evidence and Verification Notes

- Full text read for 5 papers (notes in `02_paper_reading_notes/T8/`); 2 additional papers examined at screening level from full text; 4 abstract/metadata only.
- arXiv HTML text extraction used; equations/tables not page-checked.
- No experiments, code, or datasets were produced; all design choices are recommendations.
- Novelty is provisional; refresh literature before implementation.
