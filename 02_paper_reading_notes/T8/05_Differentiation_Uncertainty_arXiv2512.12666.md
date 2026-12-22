# Reading Note T8-05 — Differentiation-Method Uncertainty in Equation Discovery (Khilchuk et al., 2025)

## Bibliographic Record

- **Title:** Differentiation methods as a systematic uncertainty source in equation discovery
- **Authors:** Maria Khilchuk, Ilya Markov, Alexander Hvatov
- **Identifier:** arXiv:2512.12666v1 (14 Dec 2025)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper argues that numerical differentiation is usually treated as a fixed preprocessing step in equation discovery, but the choice of differentiation method systematically introduces uncertainty affecting both discovered equation form and parameter estimates. Evaluating six differentiation techniques across PDEs and noise levels with SINDy and EPDE, it finds consistent methodological biases: high-resolution schemes can amplify measurement noise while heavily regularized methods can mask real variations. `[Inferred]` This is relevant to T8's reliability framing because it shows that a major source of uncertainty is the derivative-estimation pipeline rather than only the sparse-regression step, but it does not provide calibrated intervals or study correlated noise/irregular sampling.

## Method

- `[Explicit]` Compares six numerical differentiation techniques on PDE discovery benchmarks under diverse noise levels using SINDy and EPDE.
- `[Explicit]` Uses weak-form discrepancy measures for evaluation.
- `[Explicit]` Analyzes how differentiation choice changes equation form and coefficients.

## Results and Evidence Assessment

- `[Explicit]` Differentiation choice systematically biases both equation form and parameter estimates.
- `[Explicit]` High-resolution schemes can magnify measurement noise; heavily regularized methods may mask physical variation.
- `[Inferred]` The paper is a sensitivity/uncertainty-source study, not a calibrated UQ method; it does not report coverage or confidence intervals.

## Limitations and Gaps Relevant to T8

1. **No calibrated inference.** `[Inferred]` Reports methodological bias, not coverage-validated intervals.
2. **No correlated noise or irregular sampling focus.** `[Inferred]` Noise levels are varied; temporal correlation and non-uniform sampling are not central.
3. **ODE vs PDE emphasis.** `[Inferred]` Benchmarks are mainly PDE discovery; small ODE systems (T8's preferred setting) are less represented.

## T8 Relevance and Actionable Takeaways

- `[Recommendation]` Treat differentiation-method choice as a controlled factor in T8 experiments (e.g. finite differences vs weak form), and report its contribution to support/coefficient variability.
- `[Recommendation]` Cite this as evidence that uncertainty in SINDy reliability is multi-source (differentiation, sparse regression, model selection), which motivates a diagnostic benchmark.

## Access Notes

- Full text retrieved from arXiv HTML (`2512.12666v1`); abstract, method, results, and limitations examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
