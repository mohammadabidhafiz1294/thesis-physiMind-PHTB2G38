# Reading Note T8-01 — PSI-SINDy (Islam et al., 2026)

## Bibliographic Record

- **Title:** PSI-SINDy: Post-Selection Inference for Sparse Identification of Nonlinear Dynamics
- **Authors:** Ashraful Islam, Shuichi Nishino, Tomohiro Shiraishi, Ichiro Takeuchi
- **Identifier:** arXiv:2610.11486v1 [stat.ML, cs.LG] (8 Oct 2026)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations and table entries not typeset/page-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` SINDy selects a sparse subset of candidate terms from noisy trajectory data, but using the same trajectory for selection and significance testing introduces selection bias; SINDy also has measurement error in the candidate-term design and shared noise between response and design. PSI-SINDy introduces a four-view Gaussian data-thinning construction that separates selection, testing response, corrected design, and instrument, then derives exact conditional inference for a realized instrumental-variable coefficient and asymptotic inference for the selected best linear approximation (BLA) coefficient. It reports hypothesis tests and confidence intervals for selected dynamical terms, evaluated on Type I error, power, coverage, and interval width, including larger libraries and multistate systems. `[Inferred]` This is the closest T8 competitor on statistical reliability of selected SINDy terms; its own experiments show that under correlated noise coverage falls well below nominal, which directly supports a remaining gap for dependence-aware uncertainty assessment.

## Method

- `[Explicit]` Observation model with additive measurement noise; weak-form SINDy setup is used.
- `[Explicit]` Identifies statistical challenges: (i) selection bias from using the same data to select and test; (ii) measurement error in the design (candidate terms built from noisy states); (iii) shared noise between response and design.
- `[Explicit]` Four-view data thinning decomposes one observed trajectory into mutually independent views for selection, testing response, corrected design, and instrument.
- `[Explicit]` Exact conditional inference for the realized IV coefficient; relates IV and BLA coefficients; asymptotic inference for the selected BLA.
- `[Explicit]` Reports Type I error, confidence-interval coverage and width, and the effect of accounting for uncertainty in the difference between auxiliary and noise-free targets.
- `[Explicit]` Experiments include simulated settings, a supercapacitor discharge dataset, libraries up to `P = 20` candidates, and four multistate systems.

## Results and Evidence Assessment

- `[Explicit]` Under independent noise, selected-coefficient BLA coverage is near nominal (e.g. 95.23% averaged across devices with supplied noise scale).
- `[Explicit]` Under correlated noise, coverage is 81.86% (supplied scale, averaged across devices) and substantially lower with estimated scale; all 25 upper endpoints were below 95%; the paired supplied-minus-estimated coverage difference is 15.85 percentage points.
- `[Explicit]` Multistate experiments extend beyond the scalar BLA theorem: gap adjustment improves coverage, but nominal coverage is not uniformly attained.
- `[Explicit]` The authors state that finite-sample calibration and extensions to multistate systems, broader libraries, dependent noise, and estimated noise variance remain open.
- `[Explicit]` A missing term has no selected-coefficient interval, and its absence is not a structural-zero test.

## Limitations and Gaps Relevant to T8

1. **Correlated noise not solved.** `[Explicit]` The paper's own correlated-noise sensitivity analysis shows undercoverage; the authors list dependent noise as open.
2. **Estimated noise variance is harder.** `[Explicit]` Coverage degrades when the noise scale is estimated rather than supplied.
3. **Irregular sampling not studied.** `[Inferred]` The weak-form setup is not evaluated under non-uniform or missing observation schedules.
4. **Multistate calibration not uniform.** `[Explicit]` Nominal coverage is not uniformly attained in multistate experiments.
5. **Structural-zero testing absent.** `[Explicit]` Missing terms are not tested for absence.

## T8 Relevance and Actionable Takeaways

- `[Explicit]` PSI-SINDy already addresses selection bias, measurement error in candidate terms, and shared response–design noise, so T8 must not claim novelty for post-selection inference or coefficient confidence intervals in SINDy as such.
- `[Inferred]` The remaining defensible gap is the behaviour of reliability statements (support recovery, coefficient intervals, forecast intervals) under **temporally correlated noise and irregular sampling**, and whether dependence-aware resampling/weighting restores calibration.
- `[Recommendation]` Use PSI-SINDy's metrics (Type I error, coverage, interval width) as baselines and add support-recovery stability and forecast-interval coverage.
- `[Recommendation]` Cite its correlated-noise undercoverage result as direct motivation, not as a claim that no one has noticed the issue.

## Access Notes

- Full text retrieved from arXiv HTML (`2610.11486v1`); key sections (abstract, introduction, related work, experiments, conclusion) examined via text extraction.
- No code executed; no table value re-checked against a typeset PDF.
