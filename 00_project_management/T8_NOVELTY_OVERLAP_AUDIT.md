# T8 Novelty and Overlap Audit — SINDy Reliability under Noise and Irregular Sampling

- **Audit date:** 2026-12-23
- **Working direction:** Reliability Assessment of Sparse Dynamical System Discovery under Irregular Sampling and Correlated Measurement Noise
- **Evidence labels:** `Explicit`, `Inferred`, `Recommendation`; access statuses per `POST_T5_EVIDENCE_AUDIT.md`.
- **Search scope:** arXiv MCP discovery (queries on weak-form SINDy, correlated noise, irregular/non-uniform sampling, Bayesian SINDy, confidence intervals, noise/sampling), bounded 2020–2026; metadata/abstract screening of 11 papers; full-text examination of 5 closest competitors plus screening-level full-text retrieval of 2 more. Not a systematic review.

## 1. Candidate Papers Screened

| # | Paper | Identifier / version | Date | Access status | Relevance |
|---|---|---|---|---|---|
| 1 | Islam et al., *PSI-SINDy: Post-Selection Inference for Sparse Identification of Nonlinear Dynamics* | arXiv:2610.11486v1 | 2026-10-08 | **Full text read** | Closest competitor: selection bias, measurement error, shared noise, CIs/tests |
| 2 | Fasel, *Sparse Identification of Nonlinear Dynamics with Conformal Prediction* | arXiv:2507.11739v1 | 2025-07-15 | **Full text read** | Closest competitor: conformal forecast/model-selection/coefficient intervals |
| 3 | Fasel, Kutz, Brunton & Brunton, *Ensemble-SINDy* | arXiv:2111.10992v1 | 2021-11-22 | **Full text read** | Foundational ensemble UQ baseline |
| 4 | Messenger & Bortz, *Weak SINDy: Galerkin-Based Data-Driven Model Selection* | arXiv:2005.04339v3 | 2020-05-09 | **Full text read** | Noise-robust weak-form baseline (white noise) |
| 5 | Khilchuk, Markov & Hvatov, *Differentiation methods as a systematic uncertainty source in equation discovery* | arXiv:2512.12666v1 | 2025-12-14 | **Full text read** | Differentiation-pipeline uncertainty source |
| 6 | Zacchei et al., *Multi-Fidelity SINDy* | arXiv:2606.15690v1 | 2026-06-14 | Full text retrieved (screening extracts) | Heteroscedastic-noise weighted E-SINDy + Weak SINDy |
| 7 | Gao, Kutz & Font, *Mesh-free sparse identification of nonlinear dynamics* | arXiv:2505.16058v1 | 2025-05-21 | Full text retrieved (screening extracts) | Arbitrary sensor placement, neural AD, high noise |
| 8 | Banna et al., *Unrolled-SINDy* | arXiv:2510.18611v1 | 2025-10-21 | Abstract only | Sparsely sampled data (PDE), unrolling |
| 9 | Larrañaga, Fasel & Brunton, *How Low Can You Go? Active Learning for Sparse Model Discovery* | arXiv:2606.12182v1 | 2026-06-10 | Abstract only | Ultra-low-data active learning with E-SINDy uncertainty |
| 10 | Hirsh, Barajas-Solano & Kutz, *Sparsifying Priors for Bayesian Uncertainty Quantification in Model Discovery* | arXiv:2107.02107v1 | 2021-07-05 | Metadata/abstract only | Bayesian SINDy UQ |
| 11 | Champneys & Rogers, *BINDy — Bayesian identification of nonlinear dynamics with reversible-jump MCMC* | arXiv:2408.08062v3 | 2024-08-15 | Metadata/abstract only | Bayesian model-selection UQ |

## 2. Feature-Level Overlap Matrix

Legend: ✓ explicitly addressed; ~ partial/acknowledged; — not addressed; ? not evaluated in the examined text.

| Feature | PSI-SINDy | Conformal SINDy | E-SINDy | Weak SINDy | Differentiation study | Multi-Fidelity SINDy |
|---|---|---|---|---|---|---|
| Sparse support/model selection | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Coefficient confidence intervals | ✓ (post-selection) | ✓ (feature conformal) | ~ (bootstrap stats) | — | — | ~ (ensemble) |
| Forecast prediction intervals | — | ✓ | ✓ (probabilistic) | — | — | — |
| Selection-bias correction | ✓ | — | — | — | — | — |
| Measurement error in design/library | ✓ | ~ (acknowledged) | ~ | ~ (white noise) | ~ | ✓ (heteroscedastic weights) |
| Shared response–design noise | ✓ | — | — | — | — | — |
| **Temporally correlated noise** | ~ (undercoverage shown; open) | — (exchangeability caveat) | — | — (white-noise theory) | — | — |
| **Irregular/non-uniform sampling** | ? | ? | ? | ? (possible in principle) | ? | ? |
| Multistate/vector-valued systems | ~ (not uniform coverage) | ~ | ✓ | ✓ | ~ | ~ |
| Calibrated coverage/Type I error/power | ✓ | ✓ (marginal) | ~ | — | — | — |
| Failure detection under shift | — | — | — | — | — | — |

## 3. Overlap Findings

1. **PSI-SINDy is the strongest direct competitor.** `[Explicit]` It already corrects selection bias and design measurement error and provides tests/CIs for selected terms. Therefore "post-selection confidence intervals for SINDy" is **not** a novel contribution for T8.
2. **Correlated noise is a demonstrated unresolved failure.** `[Explicit]` PSI-SINDy's own correlated-noise analysis reports selected-coefficient coverage of 81.86% (supplied scale) and much lower with estimated scale versus nominal 95%, and the authors list dependent noise and estimated variance as open. Conformal SINDy notes exchangeability is violated for time series and relies on time-series conformal variants; it does not evaluate correlated *measurement* noise.
3. **Irregular sampling is not systematically evaluated** in the examined papers. `[Inferred]` Weak-form SINDy and mesh-free SINDy can in principle tolerate non-uniform samples, but no examined paper reports calibrated reliability of support recovery/coefficient/forecast intervals under controlled irregular sampling.
4. **Ensemble and conformal UQ exist** (E-SINDy, Conformal SINDy, Multi-Fidelity SINDy); T8 cannot claim novelty for these methods.
5. **Differentiation choice is a systematic uncertainty source** (Khilchuk et al.), supporting a multi-source reliability framing but not providing calibrated inference.
6. **No examined paper jointly studies** dependence-aware uncertainty (support recovery + coefficient intervals + forecast intervals) under correlated noise and irregular sampling with calibration diagnostics and failure detection.

## 4. Evidence-Supported Gap

`[Inferred]` A narrow, defensible gap remains: **how and when reliability statements from SINDy—support-recovery stability, coefficient-interval coverage, and forecast-interval coverage—degrade under temporally correlated measurement noise and irregular sampling, and whether dependence-aware uncertainty procedures (block bootstrap / HAC-style weighting / block or weighted conformal / weak-form variants) restore calibration.** The contribution is a diagnostic and calibration benchmark for small ODE systems, not a new SINDy solver.

`[Recommendation]` Novelty must be phrased conditionally ("not found in the examined sources") until a milestone literature refresh. If a direct overlap appears, reframe to a benchmark/diagnostic study.

## 5. Go / Revise / No-Go Decision

**Decision: GO (conditional).** The contribution is testable, low-compute, and distinct from PSI-SINDy/Conformal SINDy/E-SINDy at the feature level (joint correlated noise + irregular sampling + calibration/failure detection). Required conditions: keep the scope to small ODEs, use PSI-SINDy/Conformal SINDy/E-SINDy/Weak SINDy as baselines, and report negative results if calibration does not degrade.

## 6. Limitations of This Audit

- Bounded arXiv search; 11 candidates screened; 5 papers read in full and 2 examined at screening level.
- No full-text access to paywalled journal versions; arXiv versions may differ.
- Abstract-only entries (Unrolled-SINDy, Active Learning, Bayesian SINDy, BINDy) are used only for landscape mapping, not for detailed method/number claims.
- No code was run and no numerical T8 results were produced.
