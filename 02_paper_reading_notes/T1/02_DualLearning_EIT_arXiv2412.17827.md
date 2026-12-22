# Reading Note T1-02 — Physics-Embedded Dual-Learning Imaging Framework for EIT (Yang et al., 2026)

## Bibliographic Record

- **Title:** A physics-embedded dual-learning imaging framework for electrical impedance tomography
- **Authors:** Xuanxuan Yang, Yangming Zhang, Haibo Chen, Gang Ma, Xiaojie Wang
- **Journal:** *Neural Networks* 197, 108464 (2026); DOI [10.1016/j.neunet.2025.108464](https://doi.org/10.1016/j.neunet.2025.108464)
- **Preprint:** arXiv:2412.17827v2
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; published metadata verified via DOI; equations/tables not typeset-checked)
- **Publication type:** peer-reviewed journal article

## One-Paragraph Summary

`[Explicit]` The paper proposes a Physics-Embedded Dual-Learning Imaging Framework for EIT that combines a CNN and a PINN, decoupling forward and inverse problems and using physics-informed guidance to enhance feature extraction while keeping the network lightweight. It positions itself against prior PINN-only EIT approaches and argues the hybrid design overcomes limitations of existing works. `[Inferred]` It is a direct physics-informed/neural EIT reconstruction competitor, but it does not focus on sparse-electrode identifiability, contact-impedance/electrode-position mismatch sensitivity, or calibrated spatially varying uncertainty.

## Method

- `[Explicit]` Hybrid framework combining CNN and PINN; forward and inverse problems decoupled.
- `[Explicit]` Physics-informed guidance for feature extraction; lightweight/efficient network design.
- `[Explicit]` Discusses prior PINN approaches for EIT and their limitations.

## Results and Evidence Assessment

- `[Explicit]` Reports a hybrid physics-embedded dual-learning framework for EIT imaging.
- `[Inferred]` Evaluation is reconstruction-oriented; no posterior calibration, coverage, or identifiability map under sparse electrodes.
- `[Inferred]` No systematic contact-impedance mismatch or electrode-position perturbation study reported in the examined text.

## Limitations and Gaps Relevant to T1

1. **No calibrated uncertainty.** `[Inferred]` Reconstruction accuracy metrics, not posterior coverage/interval calibration.
2. **No sparse-electrode identifiability analysis.** `[Inferred]`
3. **No explicit contact-impedance/electrode-position mismatch sensitivity.** `[Inferred]`
4. **Deterministic learned reconstruction.** `[Inferred]` Reliability under distribution shift not quantified.

## T1 Relevance and Actionable Takeaways

- `[Explicit]` A recent peer-reviewed hybrid CNN+PINN EIT reconstruction framework; T1 must not claim novelty for combining neural networks with physics-informed EIT.
- `[Recommendation]` Cite as a physics-informed reconstruction baseline and differentiate T1 by uncertainty calibration and identifiability under sparse electrodes/mismatch.

## Access Notes

- Full text retrieved from arXiv HTML (`2412.17827v2`); abstract, introduction, method, and limitations examined via text extraction.
- Published metadata verified via DOI landing page (`10.1016/j.neunet.2025.108464`).
- No code executed; no table values re-checked against the published PDF.
