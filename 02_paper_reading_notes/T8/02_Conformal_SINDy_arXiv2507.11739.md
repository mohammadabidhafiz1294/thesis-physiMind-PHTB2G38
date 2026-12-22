# Reading Note T8-02 — Conformal SINDy (Fasel, 2025)

## Bibliographic Record

- **Title:** Sparse Identification of Nonlinear Dynamics with Conformal Prediction
- **Author:** Urban Fasel
- **Identifier:** arXiv:2507.11739v1 (15 Jul 2025)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper integrates conformal prediction with Ensemble-SINDy (E-SINDy) in three applications: (1) time-series prediction intervals, (2) model selection based on library feature importance, and (3) uncertainty on identified model coefficients via feature conformal prediction. It demonstrates the methods on stochastic predator–prey dynamics and several chaotic systems, reporting target coverage for forecasting and robust intervals for coefficients. `[Explicit]` The paper explicitly notes that conformal prediction assumes exchangeability, which is violated by temporally dependent time-series data, and relies on extensions such as EnbPI; it also notes that SINDy's least-squares step assumes noise only in the output (derivatives) while measurement noise affects inputs too. `[Inferred]` It provides forecast and coefficient coverage tools, but it does not evaluate calibration under correlated measurement noise or irregular sampling, and its guarantees are exchangeability-based.

## Method

- `[Explicit]` E-SINDy bootstrap ensemble (row resampling of derivatives/library matrix) as the underlying model ensemble.
- `[Explicit]` Conformal prediction assigns non-conformity scores and constructs prediction intervals; split-conformal and time-series variants (EnbPI) are discussed.
- `[Explicit]` Three applications: time-series forecasting intervals, LOCO-style feature importance for model selection, and feature conformal prediction for coefficient intervals.
- `[Explicit]` Evaluated on a stochastic predator–prey system and chaotic dynamical systems; noise is zero-mean Gaussian in most analyses, with one comparison using non-zero-mean gamma-distributed observation noise.

## Results and Evidence Assessment

- `[Explicit]` Reports that conformal prediction integrated with E-SINDy achieves desired target coverage for time-series forecasting, quantifies feature importance, and produces more robust coefficient uncertainty intervals.
- `[Explicit]` LOCO feature-importance limitation: correlated features can compensate for a removed feature, underestimating its importance; grouping correlated features is suggested.
- `[Explicit]` SINDy's least-squares assumption ignores input noise.
- `[Explicit]` Exchangeability is violated for time series; guaranteeing marginal coverage without assumptions on the data sequence is challenging.
- `[Explicit]` Future work suggests hybrid approaches such as denoising before conformal prediction.

## Limitations and Gaps Relevant to T8

1. **Exchangeability/coverage under dependence.** `[Explicit]` Temporal dependence breaks the basic conformal guarantee; time-series variants are used, but correlated *measurement noise* and irregular sampling are not systematically evaluated.
2. **Input noise ignored in the regression step.** `[Explicit]` Acknowledged by the author.
3. **Correlated features.** `[Explicit]` LOCO importance is biased with correlated features.
4. **Irregular sampling not studied.** `[Inferred]` No non-uniform/missing observation schedule experiment was found.
5. **Noise model limited.** `[Explicit]` Mostly Gaussian observation/process noise; correlated noise not a focus.

## T8 Relevance and Actionable Takeaways

- `[Explicit]` Conformal SINDy already provides prediction intervals, model-selection uncertainty, and coefficient intervals for SINDy, so T8 must not claim novelty for conformal prediction with SINDy in general.
- `[Inferred]` The remaining gap is the calibration of these intervals under **correlated noise and irregular sampling**, where exchangeability fails and input-noise bias matters.
- `[Recommendation]` Include conformal SINDy as a baseline; test block/weighted conformal variants under correlated noise and irregular sampling; report coverage, width, and failure of exchangeability.
- `[Recommendation]` Distinguish forecast-interval coverage from support-recovery reliability and coefficient-interval coverage in T8 metrics.

## Access Notes

- Full text retrieved from arXiv HTML (`2507.11739v1`); abstract, introduction, method, experiments, and limitations examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
