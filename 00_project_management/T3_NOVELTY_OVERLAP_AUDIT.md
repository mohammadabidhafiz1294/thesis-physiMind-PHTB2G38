# T3 Novelty and Overlap Audit — Hamiltonian Neural Networks under Partial and Noisy Observations

- **Audit date:** 2026-12-23
- **Working direction:** Reliability-Calibrated Hamiltonian Neural Networks under Partial Observation, Correlated Noise, and Irregular Sampling
- **Evidence labels:** `Explicit`, `Inferred`, `Recommendation`; access statuses per `POST_T5_EVIDENCE_AUDIT.md`.
- **Search scope:** arXiv MCP discovery queries on Hamiltonian neural networks with partial/noisy observations, uncertainty, symplectic/structure-preserving learning, latent Hamiltonian learning, and Hamiltonian Gaussian processes; 2019–2026; metadata/abstract screening of 13 candidates; full-text examination of 5 closest. Not a systematic review.

## 1. Candidate Papers Screened

| # | Paper | Identifier / version | Date | Access status | Relevance |
|---|---|---|---|---|---|
| 1 | Thapar & Gupta, *Machine Learning Hamiltonian Dynamical Systems with Sparse and Noisy Data* | arXiv:2604.17470v1 | 2026-04-19 | **Full text read** | Closest sparse/irregular/correlated-noise Hamiltonian learning (ASRNN) |
| 2 | Meltzer, Eidnes & Stasik, *Learning partially observed systems with neural Hamiltonian ODEs* | arXiv:2605.23510v1 | 2026-05-22 | **Full text read** | Closest partial-observation competitor (NHODE) |
| 3 | Vosberg et al., *Bayesian Hamiltonian Neural Networks for Scalable Probabilistic Dynamics Learning* | arXiv:2612.18115v1 | 2026-12-11 | **Full text read** | Closest probabilistic HNN competitor (BHNN) |
| 4 | Tachibana & Roberts, *Trajectory-Consistent Dropout for Uncertainty Decomposition in HNNs* | arXiv:2612.19956v1 | 2026-12-12 | **Full text read** | Closest HNN uncertainty-decomposition competitor |
| 5 | McLennan et al., *Learning Generalized Hamiltonian Dynamics with Stability from Noisy Trajectory Data* | arXiv:2509.07280v1 | 2025-09-08 | **Full text read** | Probabilistic GP Hamiltonian learning from noisy data |
| 6 | Moradi et al., *Port-Hamiltonian Neural Networks with Output Error Noise Models* | arXiv:2502.14432v1 | 2025-02-20 | Full text retrieved (screening extracts) | Output-error noise modelling for port-Hamiltonian NNs |
| 7 | Moradi et al., *Physics-Informed Learning Using HNNs with Output Error Noise Models* | arXiv:2305.01338v1 | 2023-05-02 | Metadata/abstract only | Earlier output-error HNN noise model |
| 8 | Greydanus, Dzamba & Yosinski, *Hamiltonian Neural Networks* | NeurIPS 2019; local PDF | 2019 | Local PDF available; foundational (not re-read in this audit) | Original HNN baseline |
| 9 | Eidnes et al., *Pseudo-Hamiltonian Neural Networks with State-Dependent External Forces* | arXiv:2206.02660v4 | 2022-06-06 | Metadata only | Pseudo-Hamiltonian competitor family |
| 10 | Chen et al., *Symplectic Recurrent Neural Networks* | arXiv:1909.13334v2 | 2019-09-29 | Metadata only | Symplectic baseline family |
| 11 | Rath et al., *Symplectic Gaussian Process Regression of Hamiltonian Flow Maps* | arXiv:2009.05569v1 | 2020-09-11 | Metadata only | Hamiltonian GP family |
| 12 | Beckers et al., *Gaussian Process Port-Hamiltonian Systems* | arXiv:2305.09017v1 | 2023-05-15 | Metadata only | GP port-Hamiltonian UQ family |
| 13 | Oh et al., *Gaussian Process Data-Driven Hamiltonian for Probabilistic Safe Set Construction* | arXiv:2611.31764v1 | 2026-11-24 | Metadata only | Downstream probabilistic Hamiltonian use |

## 2. Feature-Level Overlap Matrix

Legend: ✓ explicitly addressed; ~ partial/acknowledged; — not addressed; ? not evaluated in examined text.

| Feature | ASRNN 2026 | NHODE 2026 | BHNN 2026 | Traj-Dropout 2026 | GP-Hamiltonian 2025 | OE-PHNN 2025 |
|---|---|---|---|---|---|---|
| Hamiltonian/structure-preserving learning | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Sparse/irregular sampling | ✓ | ~ | — | — | ~ (sparse GP) | — |
| Observation noise | ✓ (incl. correlated) | — | — | ~ (initial-condition noise) | ✓ | ✓ (output-error) |
| Partial observation / latent state | — | ✓ | — | — | — | — |
| Predictive uncertainty | — | — | ✓ (closed-form) | ✓ (epistemic/aleatoric) | ✓ (GP) | ~ (noise model) |
| Calibrated coverage / calibration metrics | — | — | ? | ? | ? | — |
| Uncertainty decomposition | — | — | ~ | ✓ | — | — |
| Distribution-shift/failure detection | — | — | ~ | ~ (shift response) | — | — |
| Joint partial observation + correlated noise + calibrated UQ | — | — | — | — | — | — |

## 3. Overlap Findings

1. **Sparse/irregular/noisy Hamiltonian learning is already addressed.** `[Explicit]` ASRNN (Thapar & Gupta, 2026) predicts long-term dynamics with two irregularly spaced time points per trajectory and correlated noise, and recovers symbolic structure. T3 must not claim novelty for sparse/irregular/noisy Hamiltonian learning as such.
2. **Partial observation is already addressed.** `[Explicit]` NHODE (Meltzer et al., 2026) combines HNNs with neural ODEs and an encoder for hidden initial states; it explicitly notes latent non-identifiability and does not provide calibrated uncertainty.
3. **Probabilistic HNNs already exist.** `[Explicit]` BHNN (Vosberg et al., 2026) provides closed-form Bayesian last-layer uncertainty for energy-consistent dynamics; trajectory-consistent dropout (Tachibana & Roberts, 2026) separates epistemic and aleatoric HNN uncertainty; GP Hamiltonian methods (McLennan et al., 2025; Rath et al., 2020; Beckers et al., 2023) provide probabilistic alternatives.
4. **Output-error noise modelling exists for port-Hamiltonian NNs.** `[Explicit]` Moradi et al. (2025) incorporate output-error noise models for noisy measurements.
5. **No examined paper jointly studies** partially observed Hamiltonian systems with correlated observation noise and irregular sampling while evaluating calibrated predictive uncertainty and failure detection. `[Inferred]`
6. **Latent non-identifiability is acknowledged, not calibrated.** `[Explicit]` NHODE notes latent trajectories may not be identifiable; T3 can turn this into an explicit reliability/identifiability diagnostic rather than only a caveat.

## 4. Evidence-Supported Gap

`[Inferred]` A defensible narrow gap remains: **how calibrated uncertainty and latent-state identifiability behave for Hamiltonian neural surrogates when only part of the state is observed and the observed channels have temporally correlated noise and irregular sampling; and whether dependence-aware ensembling/Bayesian or GP uncertainty flags rollout and latent-recovery failures.** The contribution is a reliability benchmark/diagnostic and comparison of uncertainty procedures for small Hamiltonian systems, not a new HNN architecture.

`[Recommendation]` Keep novelty conditional ("not found in the examined sources"). Do not claim first partial-observation HNN, first Bayesian HNN, first HNN uncertainty decomposition, or first noisy Hamiltonian learning.

## 5. Go / Revise / No-Go Decision

**Decision: GO (conditional).** The gap is testable on 2D/4D Hamiltonian systems with CPU-friendly exact references; baselines are available or reimplementable. Conditions: use ASRNN, NHODE, BHNN, trajectory-consistent dropout, and a GP baseline; keep scope to small systems; report latent non-identifiability and negative results.

## 6. Limitations of This Audit

- Bounded arXiv search; 13 candidates screened; 5 full-text notes plus one screening-level full-text retrieval.
- Several classic baselines (HNN, Pseudo-HNN, SympNets, Hamiltonian GPs) are metadata-only or locally available but not re-read here; their roles are landscape/baseline only.
- arXiv HTML extraction; equations/tables not page-checked.
- No experiments, code, or numerical T3 results were produced.
