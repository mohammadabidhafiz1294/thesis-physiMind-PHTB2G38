# Reading Note T1-03 — Simultaneous Reconstruction of Conductivity, Boundary Shape and Contact Impedances (Agnelli et al., 2021)

## Bibliographic Record

- **Title:** Simultaneous reconstruction of conductivity, boundary shape and contact impedances in electrical impedance tomography
- **Authors:** J. P. Agnelli, V. Kolehmainen, M. Lassas, P. Ola
- **Identifier:** arXiv:2104.02043v2 (5 Apr 2021)
- **Venue status:** arXiv preprint (no journal reference verified in this session)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper addresses EIT absolute imaging when the exact boundary shape and contact impedances are unknown. It notes that even small errors in boundary shape or contact impedance can produce large reconstruction artifacts, and extends shape-deformation reconstruction methods to simultaneously reconstruct conductivity, contact impedance, and boundary shape. Feasibility is illustrated with experimental EIT data from a phantom tank, reporting robust and accurate reconstructions of conductivity and boundary shape. `[Inferred]` This is the closest T1 paper on model-mismatch identifiability: it demonstrates the sensitivity of EIT reconstructions to contact impedance and boundary shape, but it is a deterministic simultaneous-reconstruction method rather than a spatially varying uncertainty-calibration study.

## Method

- `[Explicit]` Absolute imaging with shape-deforming reconstruction; simultaneous reconstruction of conductivity, contact impedance, and boundary shape.
- `[Explicit]` Uses conformal deformations and minimization of geometric property errors (e.g. electrode lengths).
- `[Explicit]` Experimental EIT data from a phantom tank.

## Results and Evidence Assessment

- `[Explicit]` Small errors in boundary shape or contact impedance can produce large artifacts in reconstructions.
- `[Explicit]` Feasibility demonstrated with experimental phantom data; robust/accurate reconstruction of conductivity and boundary shape reported.
- `[Inferred]` Uncertainty quantification/calibration is not the focus; no sparse-electrode identifiability maps.

## Limitations and Gaps Relevant to T1

1. **Deterministic reconstruction, not UQ.** `[Inferred]` No posterior coverage or reliability calibration.
2. **Sparse electrode configurations not the central variable.** `[Inferred]`
3. **No neural/learned baseline comparison.** `[Inferred]`

## T1 Relevance and Actionable Takeaways

- `[Explicit]` Provides direct evidence that contact-impedance and boundary-shape mismatch are major error sources; T1 can cite this as motivation for mismatch-aware reliability.
- `[Recommendation]` Use simultaneous reconstruction as a baseline/benchmark; T1 adds spatially varying identifiability and calibrated uncertainty.

## Access Notes

- Full text retrieved from arXiv HTML (`2104.02043v2`); abstract, introduction, method, and results examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
