# Reading Note T1-04 — Electrode Modelling: The Effect of Contact Impedance (Dardé & Staboulis, 2013)

## Bibliographic Record

- **Title:** Electrode modelling: The effect of contact impedance
- **Authors:** Jérémi Dardé, Stratos Staboulis
- **Identifier:** arXiv:1312.4202v2 (15 Dec 2013)
- **Venue status:** arXiv preprint (no journal reference verified in this session)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper analyzes electrode modelling in EIT, focusing on the effect of contact impedance. It treats the complete electrode model (CEM) as the most realistic model for current-to-voltage measurements because it accounts for electrode geometry and contact impedances, and studies regularity/stability of the associated forward and inverse problems, with theoretical results backed by two-dimensional numerical experiments. It notes that when contact impedances are small, numerical instability can be avoided by replacing CEM with the shunt model (perfect contacts). `[Inferred]` This is foundational mathematical background for T1's contact-impedance mismatch question, not a competing UQ or sparse-electrode reliability study.

## Method

- `[Explicit]` Mathematical analysis of CEM with contact impedance; reference problem to infer regularity of the potential and electrode potentials.
- `[Explicit]` Discussion of CEM versus shunt/continuum models; 2D numerical experiments.

## Results and Evidence Assessment

- `[Explicit]` CEM accounts for electrode geometry and contact impedance and is the most realistic measurement model.
- `[Explicit]` Numerical instability can arise for small contact impedances; shunt model is a limit.
- `[Inferred]` No uncertainty calibration, sparse-electrode identifiability, or neural reconstruction.

## Limitations and Gaps Relevant to T1

1. **Theoretical/forward-model focus.** `[Inferred]` Not an inverse-problem reliability benchmark.
2. **No sparse-electrode or UQ analysis.** `[Inferred]`

## T1 Relevance and Actionable Takeaways

- `[Recommendation]` Cite for the CEM definition and the role of contact impedance; use as mathematical prerequisite.
- `[Recommendation]` Do not treat as a competitor for T1's contribution.

## Access Notes

- Full text retrieved from arXiv HTML (`1312.4202v2`); abstract, introduction, and key results examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
