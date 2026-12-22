# Reading Note T3-01 — ASRNNs for Sparse and Noisy Hamiltonian Data (Thapar & Gupta, 2026)

## Bibliographic Record

- **Title:** Machine Learning Hamiltonian Dynamical Systems with Sparse and Noisy Data
- **Authors:** Vedanta Thapar, Abhinav Gupta
- **Identifier:** arXiv:2604.17470v1 (19 Apr 2026)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper addresses learning Hamiltonian dynamics from sparse, noisy, irregularly sampled trajectories and introduces Adaptable Symplectic Recurrent Neural Networks (ASRNNs), a parameter-cognizant structure-preserving model combining Hamiltonian learning with symplectic recurrent integration. It reports that ASRNNs can predict long-term dynamics when each training trajectory has only two irregularly spaced time points, possibly corrupted by correlated noise, and that symbolic regression can recover equations/Hamiltonian structure. `[Inferred]` This is the closest T3 competitor on sparse/noisy/irregular Hamiltonian learning; it focuses on deterministic parameter-conditioned dynamics and symbolic recovery, not calibrated predictive uncertainty under partial observation.

## Method

- `[Explicit]` Parameter-cognizant Hamiltonian learning plus symplectic recurrent integration; avoids time-derivative estimation.
- `[Explicit]` Designed for separable Hamiltonian systems; symbolic regression used to recover equations of motion/Hamiltonian structure.
- `[Explicit]` Evaluated on parametrized systems with sparse, irregular, noisy trajectories (including correlated noise) and parameter generalization.

## Results and Evidence Assessment

- `[Explicit]` Accurate long-term prediction with as few as two irregularly spaced time points per training trajectory, possibly with correlated noise.
- `[Explicit]` Recovers interpretable Hamiltonian/equation structure in the tested systems.
- `[Inferred]` Reliability is assessed through prediction and symbolic-recovery accuracy, not calibrated intervals, coverage, or failure detection.
- `[Inferred]` Partial observability (completely unobserved state components) is not the main setting; full state is presumably observed where available.

## Limitations and Gaps Relevant to T3

1. **No calibrated uncertainty.** `[Inferred]` No posterior/predictive intervals or coverage metrics.
2. **Full-state trajectory focus.** `[Inferred]` Does not target completely latent state variables or partial observation.
3. **Separable Hamiltonian scope.** `[Explicit]` Method targets separable systems; non-separable/general Hamiltonians are left to future work.
4. **Noisy observations treated, but noise-model robustness is not the core contribution.** `[Inferred]`

## T3 Relevance and Actionable Takeaways

- `[Explicit]` ASRNN is a direct baseline for sparse/irregular/noisy Hamiltonian learning; T3 must not claim novelty for handling sparse or correlated-noise Hamiltonian data.
- `[Recommendation]` Use ASRNN as a strong baseline and differentiate T3 via partial observation + calibrated uncertainty/failure detection.
- `[Recommendation]` Test whether ASRNN's accuracy advantage survives when only partial state components are observed.

## Access Notes

- Full text retrieved from arXiv HTML (`2604.17470v1`); abstract, introduction, method, experiments, and conclusion examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
