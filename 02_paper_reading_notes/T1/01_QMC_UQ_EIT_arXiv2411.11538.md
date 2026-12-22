# Reading Note T1-01 — UQ for EIT using Quasi-Monte Carlo Methods (Bazahica et al., 2025)

## Bibliographic Record

- **Title:** Uncertainty quantification for electrical impedance tomography using quasi-Monte Carlo methods
- **Authors:** Laura Bazahica, Vesa Kaarnioja, Lassi Roininen
- **Journal:** *Inverse Problems* 41(6), 65002 (2025); DOI [10.1088/1361-6420/add6d0](https://doi.org/10.1088/1361-6420/add6d0)
- **Preprint:** arXiv:2411.11538v2 (18 Nov 2024)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; published version metadata verified via DOI; equations/tables not typeset-checked)
- **Publication type:** peer-reviewed journal article

## One-Paragraph Summary

`[Explicit]` The paper develops quasi-Monte Carlo (QMC) methods for uncertainty quantification in electrical impedance tomography (EIT) under the Bayesian statistical inversion paradigm. It uses the complete electrode model (CEM) and a parametric CEM that accounts for an inaccurate measurement model, approximates posterior expectations of the unknown conductivity by QMC integration over current/voltage measurements, and provides a QMC error analysis for the EIT problem with randomly shifted rank-1 lattice rules. Numerical results use simulated measurement data. `[Inferred]` This is the closest T1 competitor on posterior UQ for EIT; it addresses model inaccuracy via a parametric CEM, but it does not study sparse-electrode identifiability with contact-impedance/electrode-position mismatch as a spatially varying reliability question, nor neural reconstruction reliability.

## Method

- `[Explicit]` Bayesian inversion with CEM; parametric CEM to represent inaccurate measurement model (contact resistances/electrode model).
- `[Explicit]` QMC integration (randomly shifted rank-1 lattice rules) to compute posterior expectations for conductivity.
- `[Explicit]` Theoretical QMC error analysis for the EIT problem; localization issues of the posterior as data/noise vary are discussed.
- `[Explicit]` Numerical examples with simulated measurement data.

## Results and Evidence Assessment

- `[Explicit]` QMC rules approximate posterior expectations with error analysis; numerical examples demonstrate the approach.
- `[Explicit]` The CEM is described as the most accurate measurement model because it accounts for electrode shapes and contact resistances.
- `[Inferred]` Uncertainty is characterized through posterior expectations; the paper does not report spatially varying calibration diagnostics or sparse-electrode identifiability maps.

## Limitations and Gaps Relevant to T1

1. **Sparse-electrode identifiability not the focus.** `[Inferred]` Electrode configuration/optimization and sparse arrays are not the central experimental variable.
2. **Contact-impedance/model mismatch modeled, not sensitivity-calibrated.** `[Inferred]` Parametric CEM represents inaccuracy, but spatially varying sensitivity and posterior calibration under mismatch are not evaluated as reliability metrics.
3. **Simulated data only.** `[Explicit]` Numerical results are on simulated data.
4. **No neural/learned reconstruction comparison.** `[Inferred]` No physics-informed or learned reconstruction baseline.

## T1 Relevance and Actionable Takeaways

- `[Explicit]` Posterior UQ for EIT with CEM is already established; T1 must not claim novelty for Bayesian UQ of EIT in general.
- `[Recommendation]` Use QMC/hierarchical Bayesian posterior methods as UQ baselines and compare against identifiability-aware reconstruction reliability.
- `[Recommendation]` T1's differentiation is spatially varying reliability under sparse electrodes and contact-impedance/electrode-position mismatch, with calibration diagnostics.

## Access Notes

- Full text retrieved from arXiv HTML (`2411.11538v2`); abstract, introduction, method, and results examined via text extraction.
- Published metadata verified via DOI landing page (`10.1088/1361-6420/add6d0`).
- No code executed; no table values re-checked against the published PDF.
