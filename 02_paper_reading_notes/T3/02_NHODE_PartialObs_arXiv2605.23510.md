# Reading Note T3-02 — Neural Hamiltonian ODEs for Partially Observed Systems (Meltzer et al., 2026)

## Bibliographic Record

- **Title:** Learning partially observed systems with neural Hamiltonian ordinary differential equations
- **Authors:** Sunniva Meltzer, Sølve Eidnes, Alexander Johannes Stasik
- **Identifier:** arXiv:2605.23510v1 (22 May 2026)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper presents neural Hamiltonian ordinary differential equations (NHODE), combining Hamiltonian neural networks with neural ODEs to learn partially observed Hamiltonian systems where some state variables are completely unobserved. A separate encoder infers the hidden initial state from the first `K` observed time steps, and rollout training evaluates the loss only on observed components while evolving the full latent state. The paper reports that increasing embedded physical structure improves accuracy and long-horizon stability, whereas purely data-driven baselines become unstable in challenging regimes, and notes latent identifiability as a key challenge. `[Inferred]` This is the closest T3 competitor on partial observation; it does not provide calibrated uncertainty, failure detection, or a systematic noise/dependence robustness study.

## Method

- `[Explicit]` HNN Hamiltonian parameterization + neural ODE rollout for the full state; encoder infers hidden initial state from initial observed steps.
- `[Explicit]` Loss computed only on observed components; physical structure variants add potential/relative structure.
- `[Explicit]` Compared against purely data-driven baselines and ablated physical-structure variants.

## Results and Evidence Assessment

- `[Explicit]` More embedded physical structure improves accuracy and long-horizon stability; data-driven baselines can become unstable.
- `[Explicit]` Captures both observed and latent dynamics in tested examples.
- `[Explicit]` Latent trajectories may not be identifiable from observed dynamics alone; stronger physical priors are expected to help.
- `[Inferred]` No uncertainty intervals, calibration metrics, or failure-detection analysis.

## Limitations and Gaps Relevant to T3

1. **Latent non-identifiability acknowledged.** `[Explicit]` Hidden-state recovery may be non-unique from observations alone.
2. **No calibrated uncertainty.** `[Inferred]` Point predictions and stability metrics only.
3. **Limited noise/dependence evaluation.** `[Inferred]` Partial observation is the focus; correlated noise and irregular sampling are not systematically swept.
4. **Small set of systems.** `[Inferred]`

## T3 Relevance and Actionable Takeaways

- `[Explicit]` NHODE already addresses partially observed Hamiltonian learning; T3 cannot claim that as novel.
- `[Recommendation]` Use NHODE as the direct baseline and add calibrated uncertainty, identifiability diagnostics, and noise/dependence stress tests.
- `[Recommendation]` T3 should explicitly report when latent-state recovery is non-identifiable rather than only prediction error.

## Access Notes

- Full text retrieved from arXiv HTML (`2605.23510v1`); abstract, introduction, method, results, and limitations examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
