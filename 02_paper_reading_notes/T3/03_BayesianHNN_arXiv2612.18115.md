# Reading Note T3-03 — Bayesian Hamiltonian Neural Networks (Vosberg et al., 2026)

## Bibliographic Record

- **Title:** Bayesian Hamiltonian Neural Networks for Scalable Probabilistic Dynamics Learning
- **Authors:** Matthis R. Vosberg, Niklas Wahlström, Thomas B. Schön, Matthias A. Müller, Thomas Seel, Jan-Hendrik Ewering (author list from arXiv record; final author count checked from metadata)
- **Identifier:** arXiv:2612.18115v1 (11 Dec 2026)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper notes that port-Hamiltonian neural networks learn energy-consistent dynamics but provide no predictive-uncertainty measure, while energy-constrained Gaussian-process models give closed-form uncertainty but scale cubically and are restricted to sparse data. It proposes Bayesian Hamiltonian Neural Networks (BHNN), approximating the Hamiltonian with a neural Bayesian last layer to obtain closed-form uncertainty quantification of dynamics while remaining scalable. `[Inferred]` This is a direct T3 competitor on probabilistic Hamiltonian dynamics; it targets energy-consistent/port-Hamiltonian dynamics with Bayesian last-layer uncertainty, not partially observed state learning with calibrated rollout/failure diagnostics.

## Method

- `[Explicit]` Hamiltonian/energy function approximated by a neural network with a Bayesian last layer (variational Bayesian last layer).
- `[Explicit]` Closed-form predictive uncertainty for dynamics; trained in phases (deterministic port-Hamiltonian neural network then Bayesian last layer).
- `[Explicit]` Compared conceptually and empirically with energy-constrained GP models; emphasizes scalability beyond sparse datasets.

## Results and Evidence Assessment

- `[Explicit]` Provides probabilistic, energy-consistent dynamics models with closed-form uncertainty and better scalability than GP counterparts.
- `[Inferred]` Evaluation emphasizes predictive uncertainty/energy consistency; partial observability, correlated observation noise, irregular sampling, and calibration/failure detection are not the central focus.
- `[Inferred]` Bayesian last-layer uncertainty may understate model-form/epistemic uncertainty from the Hamiltonian network body.

## Limitations and Gaps Relevant to T3

1. **Not a partial-observation method.** `[Inferred]` Assumes access to full state/derivative information in the standard formulation.
2. **Last-layer Bayesian approximation.** `[Inferred]` Uncertainty is conditional on the learned representation; calibration under shift/dependence not the focus.
3. **No failure-detection/identifiability analysis.** `[Inferred]`

## T3 Relevance and Actionable Takeaways

- `[Explicit]` BHNN is a strong probabilistic baseline; T3 must not claim novelty for Bayesian uncertainty in Hamiltonian neural networks.
- `[Recommendation]` Use BHNN as a UQ baseline and compare against partial-observation-aware uncertainty and dependence-robust calibration.
- `[Recommendation]` Test whether BHNN's uncertainty remains calibrated under partial observation and correlated noise.

## Access Notes

- Full text retrieved from arXiv HTML (`2612.18115v1`); abstract, introduction, method, and conclusion/discussion examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
