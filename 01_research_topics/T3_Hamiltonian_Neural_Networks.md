# T3 Research Brief — Reliability-Calibrated Hamiltonian Neural Networks under Partial Observation, Correlated Noise, and Irregular Sampling

- **Document type:** Research idea brief (post-T5 topic audit; literature-grounded proposal, not an experimental report)
- **Date:** 2026-12-23
- **Novelty status:** Qualified and provisional ("not found in the examined sources"); see `00_project_management/T3_NOVELTY_OVERLAP_AUDIT.md`.
- **Evidence labels:** `Explicit`, `Inferred`, `Recommendation`.

## 1. Working Title

**Reliability-Calibrated Hamiltonian Neural Networks under Partial Observation, Correlated Noise, and Irregular Sampling.**

## 2. Research Domain

Scientific machine learning and dynamical systems: Hamiltonian neural networks (HNNs), symplectic/structure-preserving learning, latent-state inference, uncertainty quantification, calibration, identifiability, and failure detection.

## 3. Problem Statement

`[Explicit]` HNNs learn a Hamiltonian and integrate Hamilton's equations, giving energy-consistent dynamics. ASRNN (Thapar & Gupta, 2026) already handles sparse, irregular, correlated-noise Hamiltonian data; NHODE (Meltzer et al., 2026) handles partially observed systems via latent-state encoding and rollout; BHNN (Vosberg et al., 2026), trajectory-consistent dropout (Tachibana & Roberts, 2026), and GP Hamiltonian methods (McLennan et al., 2025) provide predictive uncertainty. `[Explicit]` NHODE notes latent trajectories may not be identifiable from observed dynamics alone. `[Inferred]` The unresolved question is whether uncertainty statements remain calibrated when partial observation, correlated observation noise, and irregular sampling occur together, and whether uncertainty/diagnostics flag latent-recovery or rollout failures.

## 4. Research Question

- **RQ1 (accuracy/stability):** How do partial observation, correlated noise, and irregular sampling degrade long-horizon rollout and latent-state recovery of HNN variants?
- **RQ2 (calibration):** Do Bayesian, ensemble/dropout, and GP uncertainty intervals retain nominal coverage under these combined conditions?
- **RQ3 (identifiability):** When is the latent state/energy recoverable, and can diagnostics detect non-identifiable or unreliable rollouts?
- **RQ4 (method ranking):** Do accuracy, calibration, and identifiability rankings agree, or do methods trade off?

## 5. Hypothesis

- **H1:** Partial observation amplifies rollout error and latent-state ambiguity more than fully observed noise alone.
- **H2:** Correlated observation noise causes stronger interval undercoverage than i.i.d. noise at equal marginal variance, especially for exchangeability/row-resampling uncertainty.
- **H3:** HNN structure improves long-horizon stability but does not by itself fix latent-state non-identifiability.
- **H4:** Uncertainty scores and latent-observability diagnostics predict failure better than chance and complement each other.

## 6. One-Sentence Research Task

Build a small Hamiltonian benchmark with partial observation, correlated noise, and irregular sampling, then compare HNN variants and uncertainty procedures on rollout accuracy, latent-state recovery, interval calibration, and failure detection against exact references.

## 7. Existing Approaches

`[Explicit]` HNN (Greydanus et al., 2019); Pseudo-Hamiltonian NNs; Symplectic Recurrent NNs/SympNets; ASRNN (sparse/noisy/irregular); NHODE (partial observation); BHNN (Bayesian last layer); trajectory-consistent dropout (epistemic/aleatoric decomposition); GP Hamiltonian/symplectic GP methods; output-error port-Hamiltonian NNs (Moradi et al., 2025).

## 8. Closest Competing Papers

1. **ASRNN** (Thapar & Gupta, 2026, arXiv:2604.17470v1): sparse, irregular, correlated-noise Hamiltonian learning; no calibrated UQ.
2. **NHODE** (Meltzer et al., 2026, arXiv:2605.23510v1): partial observation via latent encoder + HNN + neural ODE; no calibrated UQ.
3. **BHNN** (Vosberg et al., 2026, arXiv:2612.18115v1): Bayesian last-layer uncertainty for energy-consistent dynamics.
4. **Trajectory-consistent dropout** (Tachibana & Roberts, 2026, arXiv:2612.19956v1): HNN uncertainty decomposition.
5. **GP Hamiltonian dynamics** (McLennan et al., 2025, arXiv:2509.07280v1): probabilistic learning from noisy trajectories.

## 9. Evidence-Supported Research Gap

`[Inferred]` Joint evaluation of calibrated uncertainty and latent-state identifiability for partially observed Hamiltonian systems under temporally correlated observation noise and irregular sampling, with failure-detection diagnostics. Not found in the examined sources.

## 10. Proposed Contribution

`[Recommendation]` A small-system benchmark: (i) partial-observation generator (observe only positions or a subset of state components); (ii) correlated-noise and irregular-sampling controls; (iii) comparison of HNN, NHODE, ASRNN-style, BHNN, trajectory-consistent dropout, and GP/ensemble uncertainty; (iv) metrics for rollout error, latent-state recovery/identifiability, coverage/interval width, epistemic/aleatoric decomposition, and failure AUROC.

## 11. Mathematical Formulation

Hamiltonian system `ẋ = J ∇H(x)`, `x = (q, p)`, with observation operator `y(t_i) = C x(t_i) + ε_i`; `C` selects observed components; `ε_i` zero-mean Gaussian with marginal variance `σ²` and temporal covariance `Cov(ε_i, ε_j) = σ² ρ^{|i-j|}`; sampling times `t_i` irregular (jittered/missing-block). Learn `H_θ` and latent initial state/encoder; integrate with a symplectic scheme. Metrics: rollout error on observed and latent components, energy drift, latent recovery error/identifiability, interval coverage/width, epistemic vs aleatoric decomposition, failure AUROC.

## 12. Dataset/Benchmark Availability

`[Recommendation]` Self-generated synthetic Hamiltonian systems (simple pendulum, harmonic oscillator, Duffing/Hénon–Heiles, coupled oscillators) with known Hamiltonians and exact/numerical references; no external dataset required.

## 13. Ground-Truth Strategy

`[Explicit]` Known Hamiltonians and initial conditions; high-accuracy reference integration with convergence checks; controlled observation operators/noise/sampling with fixed seeds; analytical sanity checks for harmonic oscillator/pendulum.

## 14. Baseline Methods

`[Recommendation]` Standard HNN; NHODE; ASRNN-style parameter-cognizant/symplectic recurrent model; BHNN; trajectory-consistent dropout; deep ensemble; GP Hamiltonian/symplectic GP baseline; output-error PHNN if dissipation is included.

## 15. Evaluation Metrics

`[Explicit]` Rollout MSE/relative error (observed and latent), energy drift, latent-state recovery error, interval coverage, interval width, calibration error, epistemic/aleatoric decomposition, failure AUROC/AUPRC, runtime. Keep prediction accuracy and calibration separate.

## 16. Experimental Design

`[Recommendation]` Factorial sweep: system × observed fraction (full, positions-only, subset) × noise correlation `ρ ∈ {0, 0.3, 0.6, 0.9}` × sampling regularity (uniform, jittered, missing-block) × noise level × method; multiple seeds (e.g. 10–20); report all trials and per-regime summaries; pre-register primary metrics (rollout error, coverage, failure AUROC).

## 17. Computational Requirements

`[Recommendation]` Small state dimensions (2–6), short-to-medium rollouts, CPU-only PyTorch/NumPy/SciPy; ensemble/dropout/GP baselines feasible on a laptop; no GPU or paid compute required. GP scales poorly with data but small trajectories keep it feasible.

## 18. 12–16-Week Feasibility

`[Recommendation]` High-to-moderate: weeks 1–2 literature refresh/reference integrators; 3–4 observation/noise/sampling generators; 5–8 baseline implementations and main sweep; 9–10 uncertainty/identifiability analysis; 11–12 ablations; 13–16 writing. NHODE/ASRNN reimplementation is the main risk.

## 19. Risks and Limitations

- `[Inferred]` Partial observation + noise may make latent state genuinely non-identifiable; results may be negative for some systems.
- `[Explicit]` Existing baselines (ASRNN, NHODE, BHNN, dropout) are recent and may lack public code; reimplementation effort is uncertain.
- `[Inferred]` Correlated noise can confound effective sample size; report marginal variance and correlation length.
- `[Inferred]` Small-system synthetic scope limits claims about high-dimensional/real-world dynamics.

## 20. Fallback Plan

`[Recommendation]` If latent recovery is non-identifiable, reframe around calibrated failure detection and identifiability diagnostics; if baselines cannot be reproduced, use a reduced baseline set (HNN, NHODE-style, ensemble, GP) and document deviations.

## 21. Learning Prerequisites

Hamiltonian mechanics/symplectic integration, HNNs, neural ODEs, state-space observability/identifiability, Bayesian last-layer/ensembles/MC dropout, Gaussian processes, calibration metrics, time-series dependence.

## 22. References

1. Thapar, V., & Gupta, A. (2026). *Machine Learning Hamiltonian Dynamical Systems with Sparse and Noisy Data*. arXiv:2604.17470v1.
2. Meltzer, S., Eidnes, S., & Stasik, A. J. (2026). *Learning partially observed systems with neural Hamiltonian ordinary differential equations*. arXiv:2605.23510v1.
3. Vosberg, M. R., Wahlström, N., Schön, T. B., Müller, M. A., Seel, T., & Ewering, J.-H. (2026). *Bayesian Hamiltonian Neural Networks for Scalable Probabilistic Dynamics Learning*. arXiv:2612.18115v1.
4. Tachibana, Y., & Roberts, S. J. (2026). *Trajectory-Consistent Dropout for Uncertainty Decomposition in Hamiltonian Neural Networks*. arXiv:2612.19956v1.
5. McLennan, L., Wang, Y., Farell, R., Nguyen, M., & Bajaj, C. (2025). *Learning Generalized Hamiltonian Dynamics with Stability from Noisy Trajectory Data*. arXiv:2509.07280v1.
6. Moradi, S., Beintema, G. I., Jaensson, N., Tóth, R., & Schoukens, M. (2025). *Port-Hamiltonian Neural Networks with Output Error Noise Models*. arXiv:2502.14432v1.
7. Greydanus, S., Dzamba, M., & Yosinski, J. (2019). *Hamiltonian Neural Networks*. NeurIPS 2019 (local PDF available; not re-read in this audit).
8. Eidnes, S., et al. (2022). *Pseudo-Hamiltonian Neural Networks with State-Dependent External Forces*. arXiv:2206.02660v4 (metadata only).
9. Chen, Z., et al. (2019). *Symplectic Recurrent Neural Networks*. arXiv:1909.13334v2 (metadata only).
10. Rath, K., et al. (2020). *Symplectic Gaussian Process Regression of Hamiltonian Flow Maps*. arXiv:2009.05569v1 (metadata only).
11. Beckers, T., et al. (2023). *Gaussian Process Port-Hamiltonian Systems*. arXiv:2305.09017v1 (metadata only).
12. Oh, S., et al. (2026). *Gaussian Process Data-Driven Hamiltonian for Probabilistic Safe Set Construction*. arXiv:2611.31764v1 (metadata only).

## 23. Evidence and Verification Notes

- Full text read for 5 papers (notes in `02_paper_reading_notes/T3/`); 1 additional paper examined at screening level from full text; classic baselines metadata/local-PDF only.
- arXiv HTML extraction; equations/tables not page-checked; Hamiltonian equations are standard definitions.
- No experiments, code, or datasets were produced; all design choices are recommendations.
- Novelty is provisional; refresh literature before implementation.
