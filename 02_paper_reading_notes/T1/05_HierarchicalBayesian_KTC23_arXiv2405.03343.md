# Reading Note T1-05 — Hierarchical Bayesian EIT for Kuopio Tomography Challenge 2023 (Pragliola et al., 2024)

## Bibliographic Record

- **Title:** An efficient hierarchical Bayesian method for the Kuopio tomography challenge 2023
- **Authors:** Monica Pragliola, Daniela Calvetti, Erkki Somersalo, et al. (author list from arXiv record)
- **Identifier:** arXiv:2405.03343v1 (6 May 2024)
- **Venue status:** arXiv preprint (no journal reference verified in this session)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper introduces a hybrid version of the Sparsity-Promoting Iterative Alternating Sequential (SP-IAS) algorithm for the nonlinear EIT inverse problem and applies it to the Kuopio Tomography Challenge 2023 (KTC23) datasets. It uses a hierarchical Bayesian formulation with a joint prior on conductivity and contact impedance (including a thin resistive layer at electrodes characterized by contact impedance) and computes MAP estimates. `[Inferred]` This is a strong experimental-data Bayesian EIT baseline that includes contact impedance in the model; it does not focus on sparse-electrode identifiability calibration or neural reconstruction reliability.

## Method

- `[Explicit]` Hierarchical Bayesian model with joint prior on conductivity and contact impedance; CEM forward model with electrode contact impedance.
- `[Explicit]` Hybrid SP-IAS algorithm for nonlinear EIT; implementation details provided.
- `[Explicit]` Numerical tests with KTC23 datasets.

## Results and Evidence Assessment

- `[Explicit]` Extensive numerical tests with KTC23 datasets are presented.
- `[Inferred]` Evaluation is reconstruction quality/MAP estimation, not posterior interval calibration under sparse electrodes.

## Limitations and Gaps Relevant to T1

1. **MAP-focused; calibration not central.** `[Inferred]`
2. **Sparse-electrode configuration not the main variable.** `[Inferred]`
3. **Experimental benchmark available (KTC23).** `[Explicit]` Useful for T1 data-availability assessment.

## T1 Relevance and Actionable Takeaways

- `[Explicit]` Demonstrates that public challenge data (KTC23) and hierarchical Bayesian EIT with contact impedance exist.
- `[Recommendation]` Use KTC23 as a possible experimental validation dataset; cite this method as a Bayesian baseline.
- `[Recommendation]` T1 should verify dataset accessibility and licensing before relying on KTC23.

## Access Notes

- Full text retrieved from arXiv HTML (`2405.03343v1`); abstract, method, and numerical-results sections examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
