# Reading Note T8-04 — Weak SINDy (Messenger & Bortz, 2020)

## Bibliographic Record

- **Title:** Weak SINDy: Galerkin-Based Data-Driven Model Selection
- **Authors:** Daniel A. Messenger, David M. Bortz
- **Identifier:** arXiv:2005.04339v3 (9 May 2020)
- **Venue status:** arXiv preprint (no journal reference verified in this session)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` Weak SINDy (WSINDy) replaces pointwise derivative approximations with a weak/integral formulation: the dynamics are tested against smooth, localized test functions, and the resulting linear system is solved with sparse regression. The paper shows that the weak form naturally handles white measurement noise, with coefficient error scaling favorably with signal-to-noise ratio while reducing noise sensitivity, and provides rigorous justification for the weak formulation. `[Explicit]` The theory and experiments focus on white noise; temporally correlated noise, irregular sampling, and calibrated uncertainty intervals are not the focus.

## Method

- `[Explicit]` Multiply the governing equation by smooth compactly supported test functions and integrate by parts to move derivatives onto test functions.
- `[Explicit]` Galerkin discretization on the observation grid; generalized least squares / sparse thresholding.
- `[Explicit]` Noise analysis: weak form accounts for white noise; coefficient error scales favorably with SNR.
- `[Explicit]` Experiments include ODE/PDE benchmarks with noise; future work mentions direct comparison with conventional SINDy.

## Results and Evidence Assessment

- `[Explicit]` In the noise-free regime, WSINDy recovers coefficients to high accuracy; under white noise it identifies correct nonlinearities with favorable error scaling.
- `[Explicit]` The integral formulation reduces noise amplification from differentiation.
- `[Inferred]` For correlated noise, the white-noise error analysis does not directly apply; correlation can bias the weak-form residual and coefficient estimates.
- `[Inferred]` The quadrature/test-function construction can in principle accommodate non-uniform samples, but irregular sampling is not systematically evaluated in this paper.

## Limitations and Gaps Relevant to T8

1. **White-noise assumption.** `[Explicit]` Theory is for white measurement noise; correlated noise not covered.
2. **Irregular sampling not studied.** `[Inferred]` No non-uniform/missing sampling experiments.
3. **No calibrated uncertainty.** `[Inferred]` WSINDy improves point recovery but does not provide calibrated confidence/forecast intervals.
4. **Model selection thresholds.** `[Inferred]` Sequential thresholding remains a tuning choice; stability under noise/dependence not quantified.

## T8 Relevance and Actionable Takeaways

- `[Explicit]` WSINDy is a standard noise-robust SINDy baseline and is combined with E-SINDy in Multi-Fidelity SINDy.
- `[Recommendation]` Use WSINDy as a baseline and test whether its weak form remains reliable under temporally correlated noise and irregular sampling; compare against strong-form SINDy.
- `[Recommendation]` T8 should not claim novelty for the weak formulation itself.

## Access Notes

- Full text retrieved from arXiv HTML (`2005.04339v3`); abstract, method, noise analysis, and conclusions examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
