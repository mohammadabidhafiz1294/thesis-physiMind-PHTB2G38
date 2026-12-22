# Reading Note T8-03 — Ensemble-SINDy (Fasel et al., 2021)

## Bibliographic Record

- **Title:** Ensemble-SINDy: Robust sparse model discovery in the low-data, high-noise limit, with active learning and control
- **Authors:** Urban Fasel, J. Nathan Kutz, Bingni W. Brunton, Steven L. Brunton
- **Identifier:** arXiv:2111.10992v1 (22 Nov 2021)
- **Venue status:** arXiv preprint (no journal reference verified in this session)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` E-SINDy applies bootstrap aggregating (bagging) to SINDy: sparse regression is performed on bootstraps of the measured data or on library terms, producing an ensemble of SINDy models. Inclusion probabilities of candidate terms and coefficient statistics provide uncertainty quantification and probabilistic forecasts; low-inclusion terms are thresholded and the aggregate model is used for forecasting. The paper reports substantial improvements in the low-data, high-noise regime, including PDE discovery with more than twice the measurement noise previously reported. `[Explicit]` It does not assume temporally correlated noise or irregular sampling in its bootstrap construction; the ensemble captures resampling/initialization variability, not a calibrated predictive distribution under dependence.

## Method

- `[Explicit]` Bagging over bootstrap samples of rows of the derivative/library data (or library terms); sparse regression (STLS/STRidge) on each bootstrap.
- `[Explicit]` Aggregation: mean/median coefficients, inclusion probabilities, thresholding of low-inclusion terms; "b(r)agging" uses median information.
- `[Explicit]` Probabilistic forecasts from ensemble spread; active learning and control extensions demonstrated.
- `[Explicit]` Evaluated on synthetic and real-world ODE/PDE datasets, including chaotic systems and PDEs.

## Results and Evidence Assessment

- `[Explicit]` E-SINDy improves accuracy and robustness of model discovery from noisy and limited data; uncovers PDE models with more than twice the previously reported measurement noise.
- `[Explicit]` Inclusion probabilities and ensemble statistics enable uncertainty quantification and probabilistic forecasts.
- `[Explicit]` The paper treats noise robustness and low-data limits; correlated noise, irregular sampling, and calibration of interval coverage are not the focus.
- `[Inferred]` Bootstrap resampling of rows assumes exchangeable rows; with temporally correlated noise, row bootstrap can understate dependence and produce overconfident inclusion probabilities/forecasts.

## Limitations and Gaps Relevant to T8

1. **Temporal dependence not modeled.** `[Inferred]` Standard bootstrap rows are not independent under correlated noise.
2. **Irregular sampling not studied.** `[Inferred]` No explicit non-uniform/missing sampling schedule evaluation.
3. **Calibration not assessed.** `[Inferred]` Ensemble spread/inclusion probabilities are reported, but empirical coverage of intervals and failure detection under dependence are not calibrated.
4. **Input noise.** `[Inferred]` Same design-matrix noise issue as other SINDy variants.

## T8 Relevance and Actionable Takeaways

- `[Explicit]` E-SINDy is a foundational UQ baseline for SINDy and the base of Conformal SINDy; T8 must use it as a baseline, not claim it as new.
- `[Recommendation]` Compare dependence-aware resampling (block bootstrap, HAC-style weighting) against E-SINDy's row bootstrap under correlated noise and irregular sampling.
- `[Recommendation]` Report inclusion-probability calibration (e.g. empirical frequency of true terms vs inclusion probability) alongside interval coverage.

## Access Notes

- Full text retrieved from arXiv HTML (`2111.10992v1`); abstract, method, and results/limitations examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
