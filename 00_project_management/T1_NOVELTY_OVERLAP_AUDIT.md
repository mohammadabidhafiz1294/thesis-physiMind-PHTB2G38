# T1 Novelty and Overlap Audit — Sparse-Electrode EIT Reliability under Model Mismatch

- **Audit date:** 2026-12-23
- **Working direction:** Spatially Varying Reliability and Identifiability of Sparse-Electrode Electrical Impedance Tomography under Contact-Impedance and Electrode-Position Mismatch
- **Evidence labels:** `Explicit`, `Inferred`, `Recommendation`; access statuses per `POST_T5_EVIDENCE_AUDIT.md`.
- **Search scope:** arXiv MCP discovery (queries on EIT + uncertainty/Bayesian, sparse electrodes/identifiability/contact impedance, physics-informed/deep learning, complete electrode model + UQ), bounded 2020–2026; metadata/abstract screening of 11 candidates; full-text examination of 5 closest plus official DOI metadata checks. Not a systematic review.

## 1. Candidate Papers Screened

| # | Paper | Identifier / venue | Date | Access status | Relevance |
|---|---|---|---|---|---|
| 1 | Bazahica, Kaarnioja & Roininen, *Uncertainty quantification for EIT using quasi-Monte Carlo methods* | arXiv:2411.11538v2; *Inverse Problems* 41(6), 65002 (2025), DOI 10.1088/1361-6420/add6d0 | 2024-11-18 | **Full text read**; journal metadata verified | Closest posterior-UQ competitor; CEM; parametric CEM for model inaccuracy |
| 2 | Yang et al., *A physics-embedded dual-learning imaging framework for EIT* | arXiv:2412.17827v2; *Neural Networks* 197, 108464 (2026), DOI 10.1016/j.neunet.2025.108464 | 2024-12-10 | **Full text read**; journal metadata verified | Closest physics-informed/neural EIT reconstruction competitor |
| 3 | Agnelli, Kolehmainen, Lassas & Ola, *Simultaneous reconstruction of conductivity, boundary shape and contact impedances in EIT* | arXiv:2104.02043v2 | 2021-04-05 | **Full text read** | Closest model-mismatch identifiability competitor (deterministic) |
| 4 | Dardé & Staboulis, *Electrode modelling: The effect of contact impedance* | arXiv:1312.4202v2 | 2013-12-15 | **Full text read** | Foundational CEM/contact-impedance analysis |
| 5 | Pragliola, Calvetti, Somersalo et al., *An efficient hierarchical Bayesian method for the Kuopio tomography challenge 2023* | arXiv:2405.03343v1 | 2024-05-06 | **Full text read** | Experimental-data Bayesian EIT baseline with contact impedance |
| 6 | Smyl, Tallman, Homa, Flournoy, Hamilton & Wertz, *Physics Informed Neural Networks for Electrical Impedance Tomography* | *Neural Networks* 188, 107410 (2025), DOI 10.1016/j.neunet.2025.107410 | 2025-08 | Metadata/abstract only (DOI + repository landing page verified) | Peer-reviewed PINN EIT competitor |
| 7 | Arsene, *Computational Comparison of Optimal Experimental Design Strategies for Two- and Three-Dimensional Lung EIT* | arXiv:2611.38687v1 | 2026-11-28 | Metadata/abstract only | Electrode/OED design landscape |
| 8 | Dong, Liu et al., *Data-efficient Tactile Sensing with Electrical Impedance Tomography* | arXiv:2411.12658v2 | 2024-11-19 | Metadata/abstract only | Sparse-electrode tactile EIT application |
| 9 | Zhu & Liu, *Adaptive Nesterov Momentum Method for EIT with the CEM* | arXiv:2608.25837v1 | 2026-08-26 | Metadata/abstract only | CEM numerical optimization baseline |
| 10 | Hajikarimian & Karimi, *Simulation to Experiment Generalization in Reconstruction-Free EIT* | arXiv:2612.02191v1 | 2026-12-01 | Metadata/abstract only | Learned EIT generalization/shift |
| 11 | Alghamdi et al., *CUQIpy: II. Computational uncertainty quantification for PDE-based inverse problems* | arXiv:2305.16951v2 | 2023-05-26 | Metadata/abstract only | General PDE inverse UQ framework |

## 2. Feature-Level Overlap Matrix

Legend: ✓ explicitly addressed; ~ partial/acknowledged; — not addressed; ? not evaluated in examined text.

| Feature | Bazahica 2025 | Yang 2026 | Agnelli 2021 | Dardé 2013 | Pragliola 2024 | Smyl 2025 |
|---|---|---|---|---|---|---|
| EIT reconstruction / inverse problem | ✓ | ✓ | ✓ | ~ (forward/analysis) | ✓ | ✓ |
| Complete electrode model | ✓ | ~ | ✓ | ✓ | ✓ | ~ |
| Contact impedance modelled | ✓ (parametric CEM) | — | ✓ (simultaneous) | ✓ | ✓ (joint prior) | ? |
| Sparse/limited electrode configuration | — | — | — | — | — | ? |
| Model-mismatch sensitivity (contact/position) | ~ | — | ✓ | ~ | ~ | ? |
| Posterior/calibrated uncertainty | ✓ | — | — | — | ~ (MAP) | — |
| Physics-informed/neural reconstruction | — | ✓ | — | — | — | ✓ |
| Spatially varying identifiability/reliability map | — | — | — | — | — | — |
| Calibration diagnostics under mismatch | — | — | — | — | — | — |

## 3. Overlap Findings

1. **Bayesian posterior UQ for EIT with CEM already exists.** `[Explicit]` Bazahica et al. (2025) develop QMC-based posterior UQ with CEM and a parametric CEM for inaccurate measurement models; therefore "posterior UQ for EIT" is not a T1 novelty claim.
2. **Physics-informed/neural EIT reconstruction already exists.** `[Explicit]` Yang et al. (2026) propose a CNN+PINN dual-learning framework; Smyl et al. (2025, *Neural Networks*) is a peer-reviewed PINN EIT paper (metadata/abstract only here). T1 must not claim novelty for combining PINNs/neural networks with EIT.
3. **Contact impedance and boundary shape are known major error sources.** `[Explicit]` Agnelli et al. (2021) state that small errors in boundary shape or contact impedance can produce large reconstruction artifacts and propose simultaneous deterministic reconstruction; Dardé & Staboulis (2013) analyze CEM contact-impedance modelling.
4. **Hierarchical Bayesian EIT with contact impedance and experimental challenge data exists.** `[Explicit]` Pragliola et al. (2024) use KTC23 datasets with a joint prior on conductivity and contact impedance.
5. **Sparse-electrode identifiability is not systematically evaluated** as a spatially varying reliability question in the examined papers. `[Inferred]` OED and sparse-electrode application papers exist (metadata only), but no examined paper reports calibration/identifiability maps under combined sparse arrays and contact/position mismatch.
6. **No examined paper compares Bayesian and neural EIT reconstruction on calibrated, spatially resolved reliability under mismatch.** `[Inferred]`

## 4. Evidence-Supported Gap

`[Inferred]` A defensible gap remains: **how sparse electrode configurations interact with contact-impedance and electrode-position mismatch to produce spatially varying identifiability and miscalibrated uncertainty, and whether Bayesian and physics-informed neural EIT reconstructions degrade differently in identifiable vs poorly identifiable regions.** The contribution is a controlled synthetic/phantom benchmark with spatially resolved calibration and mismatch-sensitivity diagnostics, not a new EIT solver.

`[Recommendation]` Keep novelty conditional ("not found in the examined sources"); do not claim first EIT UQ, first PINN EIT, or first contact-impedance modelling.

## 5. Go / Revise / No-Go Decision

**Decision: GO (conditional).** The question is testable on small 2D circular-domain phantoms with synthetic data and a CPU-feasible finite-element/complete-electrode forward model; it is distinct from the examined UQ and neural reconstruction papers. Conditions: avoid claiming general EIT UQ novelty; include CEM and mismatch controls; verify KTC23 access/licensing before using real data; keep the scope to 2D small phantoms.

## 6. Limitations of This Audit

- Bounded arXiv search; 11 candidates screened; 5 full-text notes; several entries metadata/abstract only and not used for detailed method/number claims.
- Smyl et al. (2025) and some journal records were verified via DOI/repository metadata and abstract only, not full text.
- arXiv HTML extraction; equations/tables not page-checked.
- No experiments, code, or numerical T1 results were produced.
