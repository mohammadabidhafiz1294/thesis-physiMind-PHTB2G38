# Reading Note T3-05 — Generalized Hamiltonian Dynamics from Noisy Trajectory Data (McLennan et al., 2025)

## Bibliographic Record

- **Title:** Learning Generalized Hamiltonian Dynamics with Stability from Noisy Trajectory Data
- **Authors:** Luke McLennan, Yi Wang, Ryan Farell, Minh Nguyen, Chandrajit Bajaj
- **Identifier:** arXiv:2509.07280v1 (8 Sep 2025)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper introduces a framework for learning conservative, dissipative, and port-Hamiltonian dynamics from noisy trajectory data, using Hamiltonian manifold/symplectic structure and stability/conservation constraints as soft regularizers, combined with sparse symplectic random-Fourier-feature Gaussian-process learning and predictive numerical estimation of the Hamiltonian. It treats noisy observations as stochastic processes and reports improved stability/uncertainty relative to Euclidean sparse variational regression. `[Inferred]` This is a direct T3 competitor on probabilistic Hamiltonian learning from noisy data; it assumes full-state trajectories and does not address partial observation, correlated observation noise, or failure-detection calibration.

## Method

- `[Explicit]` Decouples energy-conservation terms and uses symplectic structure; stability/conservation constraints as hyperparameter-balanced losses.
- `[Explicit]` Sparse symplectic random Fourier Gaussian processes for probabilistic learning from noisy data.
- `[Explicit]` Evaluated on conservative, dissipative, and port-Hamiltonian systems; hyperparameter balancing optimized.

## Results and Evidence Assessment

- `[Explicit]` Reports robust/generalizable learning and calibrated trajectories via Gaussian processes; stability constraints help.
- `[Inferred]` Uncertainty is GP predictive uncertainty; calibration under partial observation/correlated noise not systematically evaluated.
- `[Inferred]` Scaling to high-dimensional real-world systems remains future work (explicit).

## Limitations and Gaps Relevant to T3

1. **Full-state trajectory assumption.** `[Inferred]` No latent-state encoder for partial observation.
2. **Correlated observation noise not central.** `[Inferred]` Noise treated as stochastic process but dependence/irregular sampling not the focus.
3. **Failure detection absent.** `[Inferred]`

## T3 Relevance and Actionable Takeaways

- `[Explicit]` Probabilistic Hamiltonian learning from noisy data already exists; T3 must not claim that as novel.
- `[Recommendation]` Use as a GP-based baseline for noisy full-state Hamiltonian learning; differentiate T3 by partial observation and calibrated failure detection.
- `[Recommendation]` Compare GP uncertainty with neural ensemble/Bayesian-last-layer uncertainty under dependence.

## Access Notes

- Full text retrieved from arXiv HTML (`2509.07280v1`); abstract, introduction, method, results, and conclusion examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
