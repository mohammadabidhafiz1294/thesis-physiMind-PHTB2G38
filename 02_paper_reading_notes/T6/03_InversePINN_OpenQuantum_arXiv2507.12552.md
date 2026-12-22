# Reading Note T6-03 — Inverse PINNs for Detecting Noise in Open Quantum Systems (de Lima et al., 2025)

## Bibliographic Record

- **Title:** Inverse Physics-informed neural networks procedure for detecting noise in open quantum systems
- **Authors:** Gubio G. de Lima, Iann Cunha, Leonardo Kleber Castelano
- **Identifier:** arXiv:2507.12552v1 (16 Jul 2025)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper extends an inverse physics-informed neural network framework (PINNverse) to open quantum systems governed by Lindblad master equations, extracting physical parameters (including noise/crosstalk parameters) from trajectory data. It reports that PINNverse is a scalable and noise-resilient framework for quantum system identification, with potential applications in quantum control and error mitigation. `[Inferred]` The task is inverse parameter identification, not a forward physicality-preserving surrogate or calibrated predictive reliability study; it does not address long-time physicality drift or uncertainty intervals.

## Method

- `[Explicit]` Inverse PINN embedding the Lindblad/Heisenberg dynamics; learns parameters from data at selected collocation points.
- `[Explicit]` Applied to detecting crosstalk/unwanted interaction parameters in qubit systems.
- `[Explicit]` Uses physics residual as the training constraint, reducing labeled-data requirements.

## Results and Evidence Assessment

- `[Explicit]` Reports accurate reconstruction of Hamiltonian/noise parameters under the tested settings and noise-resilient system identification.
- `[Inferred]` Focus is parameter estimation accuracy, not forward surrogate physicality, calibration, or reliability under parameter shift.
- `[Inferred]` No calibrated uncertainty or CPTP guarantee for a learned propagator is reported.

## Limitations and Gaps Relevant to T6

1. **Inverse problem, not forward surrogate.** `[Inferred]` No long-time density-matrix rollout or physicality drift analysis.
2. **No calibrated UQ.** `[Inferred]` No coverage/interval metrics.
3. **Fixed small systems.** `[Inferred]` Qubit-scale demonstrations; no systematic parameter-shift generalization study.
4. **Physicality constraints not the contribution.** `[Inferred]` Residual enforces dynamics softly; CPTP structure not guaranteed.

## T6 Relevance and Actionable Takeaways

- `[Recommendation]` Cite as an adjacent inverse-PINN use of Lindblad dynamics; not a direct T6 competitor for physicality-preserving forward surrogates.
- `[Recommendation]` If T6 includes parameter-shift/identification claims, compare against PINNverse-style inverse baselines.

## Access Notes

- Full text retrieved from arXiv HTML (`2507.12552v1`); abstract, method, and results examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
