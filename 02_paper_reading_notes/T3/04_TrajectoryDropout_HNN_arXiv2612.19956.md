# Reading Note T3-04 — Trajectory-Consistent Dropout for HNN Uncertainty Decomposition (Tachibana & Roberts, 2026)

## Bibliographic Record

- **Title:** Trajectory-Consistent Dropout for Uncertainty Decomposition in Hamiltonian Neural Networks
- **Authors:** Yuki Tachibana, Stephen J. Roberts
- **Identifier:** arXiv:2612.19956v1 (12 Dec 2026)
- **Venue status:** arXiv preprint (no journal reference verified)
- **Access status:** **Full text read** (arXiv HTML retrieved and examined; equations/tables not typeset-checked)
- **Publication type:** preprint

## One-Paragraph Summary

`[Explicit]` The paper argues that Monte Carlo dropout in Hamiltonian Neural Networks conflicts with symplectic rollout because resampling dropout masks at every leapfrog sub-step means successive sub-steps follow different sub-networks. It proposes trajectory-consistent dropout ("Fixed-mask MC"): each stochastic rollout selects one mask from a finite bank and reuses it across the full integration path. Crossing the mask axis with an initial-condition ensemble separates epistemic (model) from aleatoric (initial-state sensitivity) uncertainty; the paper reports better noise-scale recovery and likelihood than fresh-mask baselines, and that epistemic uncertainty responds to distribution shift. `[Inferred]` This is a direct T3 competitor on uncertainty decomposition for HNN rollouts, but it does not address partial observation, correlated observation noise, or calibrated failure detection.

## Method

- `[Explicit]` Fixed-mask MC dropout: one mask per full rollout, finite mask bank; compare with fresh-mask MC.
- `[Explicit]` Cross mask axis with initial-condition ensemble to separate epistemic vs aleatoric components.
- `[Explicit]` Experiments include noise-scale recovery, likelihood, distribution shift, and limitations in appendices.

## Results and Evidence Assessment

- `[Explicit]` Fixed-mask MC recovers initial-condition noise closest to true scale and has best likelihood at that scale; fresh-mask baselines fit larger noise scale absorbing model error.
- `[Explicit]` Epistemic uncertainty responds to distribution shift.
- `[Inferred]` Uncertainty is evaluated on HNN rollouts; partial state observation and temporally correlated noise are not central.
- `[Inferred]` No explicit coverage calibration or failure-detection AUROC reported in the examined sections.

## Limitations and Gaps Relevant to T3

1. **Full-state HNN rollout assumption.** `[Inferred]` Not designed for partially observed systems.
2. **Independent-noise/initial-condition focus.** `[Inferred]` Correlated observation noise and irregular sampling not the main sweep.
3. **Calibration/failure detection not central.** `[Inferred]`

## T3 Relevance and Actionable Takeaways

- `[Explicit]` Uncertainty decomposition for HNNs already exists; T3 must differentiate on partial observation + dependence-aware calibration.
- `[Recommendation]` Use Fixed-mask MC as an uncertainty baseline; compare its epistemic/aleatoric decomposition with partial-observation encoders and ensemble/Bayesian alternatives.
- `[Recommendation]` Adopt its epistemic-vs-aleatoric framing for T3 diagnostics.

## Access Notes

- Full text retrieved from arXiv HTML (`2612.19956v1`); abstract, introduction, method, results, and limitations examined via text extraction.
- No code executed; no table values re-checked against a typeset PDF.
