# T6 Novelty and Overlap Audit — Physicality-Preserving and Reliability-Aware Neural Surrogates for Lindblad Dynamics

- **Audit date:** 2026-12-23
- **Working direction:** Physicality-Preserving and Reliability-Aware Neural Surrogates for Low-Dimensional Lindblad Dynamics
- **Evidence labels:** `Explicit`, `Inferred`, `Recommendation`; access statuses per `POST_T5_EVIDENCE_AUDIT.md`.
- **Search scope:** arXiv MCP discovery queries on Lindblad + neural networks/surrogates, complete positivity/physicality, quantum channels/Kraus/Choi, neural ODE open quantum systems, structure-preserving CPTP schemes; 2022–2026 window; bounded screening of 12 candidates; full-text examination of 5 closest.

## 1. Candidate Papers Screened

| # | Paper | Identifier / version | Date | Access status | Relevance |
|---|---|---|---|---|---|
| 1 | Florencio Díaz, Guerrero García & Romera Gutiérrez, *Quantum-Classical Neural Networks for Solving Lindblad Master Equations* | arXiv:2610.22691v1 | 2026-10-15 | **Full text read** | Direct neural Lindblad solver with purification-based state physicality |
| 2 | Ahmed, *When does dissipation help neural surrogates learn open quantum dynamics?* | arXiv:2606.23894v1 | 2026-06-22 | **Full text read** | Closest reliability/physicality trade-off study (NODE surrogates, positivity violations) |
| 3 | de Lima, Cunha & Castelano, *Inverse PINNs procedure for detecting noise in open quantum systems* | arXiv:2507.12552v1 | 2025-07-16 | **Full text read** | Inverse PINN for Lindblad parameter identification |
| 4 | Qamar et al., *Quantum Filtering and Stabilization ... Augmented Neural ODEs* | arXiv:2509.07196v2 | 2025-09-08 | **Full text read** | Latent-state neural ODE for non-Markovian filtering/control |
| 5 | Du & Figueroa, *Learning spatially structured open quantum dynamics with regional-attention transformers* | arXiv:2509.06871v1 | 2025-09-08 | **Full text read** | Scalable transformer surrogate for structured open systems |
| 6 | Hu, Appelo & Cheng, *Arbitrary High Order Low-rank CPTP Schemes for Lindblad Equations* | arXiv:2511.12012v1 | 2025-11-15 | Metadata/abstract only | Non-neural numerical CPTP baseline |
| 7 | Sulc, *Quantum Noise Tomography with PINNs* | arXiv:2509.11911v1 | 2025-09-15 | Metadata/abstract only | Adjacent PINN noise-tomography work |
| 8 | Aziz & Faryad, *Physics-inspired neural networks and the quasi-inverse of quantum channels* | arXiv:2506.11716v3 | 2025-06-13 | Full text retrieved (screening extracts) | Channel-level CPTP behaviour of learned qubit maps |
| 9 | Wang et al., *Forked PINNs for Non-Markovian Open Quantum Dynamics and Control* | arXiv:2607.12567v1 | 2026-07-14 | Metadata/abstract only | Adjacent non-Markovian PINN |
| 10 | van den Berg et al., *Large-scale Lindblad learning from time-series data* | arXiv:2512.08165v2 | 2025-12-09 | Metadata/abstract only | Lindblad generator learning at scale |
| 11 | Chen & Kuo, *Unraveling Quantum Environments: Transformer-Assisted Learning in Lindblad Dynamics* | arXiv:2505.06928v1 | 2025-05-11 | Metadata/abstract only | Transformer learning in Lindblad dynamics |
| 12 | Lin, Luo & Yao, *Real-time Dynamics of the Schwinger Model as an Open Quantum System with Neural Density Operators* | arXiv:2402.06607v2 | 2024-02-09 | Metadata/abstract only | Neural density operators for open systems |

## 2. Feature-Level Overlap Matrix

Legend: ✓ addressed; ~ partial; — not addressed; ? not evaluated.

| Feature | Florencio Díaz 2026 | Ahmed 2026 | de Lima 2025 | Qamar 2025 | Du 2025 | Hu 2025 (numerical) |
|---|---|---|---|---|---|---|
| Neural Lindblad/forward solver | ✓ | ✓ | ~ (inverse) | ~ (latent) | ✓ | — (numerical) |
| Density-matrix positivity/Hermiticity/trace | ✓ (purification, state-level) | ~ (checked, not enforced) | ~ | — | — | ✓ |
| Channel-level CPTP guarantee | — | — | — | — | — | ✓ (scheme-level) |
| Long-time physicality drift analysis | — | ✓ (positivity violations tracked) | — | — | — | — |
| Parameter-shift generalization | — | ~ (dissipation sweep) | ~ | ~ (configurations) | ~ | — |
| Calibrated predictive uncertainty | — | — | — | — | — | — |
| Physicality-aware uncertainty/failure signal | — | ~ (fidelity vs physicality diagnostics) | — | — | — | — |
| Low-dimensional qubit CPU setting | ~ | ~ (spin chains) | ✓ | ✓ | — | ~ |

## 3. Overlap Findings

1. **Neural Lindblad solvers exist** (Florencio Díaz et al., 2026; inverse PINN of de Lima et al., 2025). T6 must not claim novelty for "neural network solves the Lindblad equation".
2. **State-level physicality via purification exists** (Florencio Díaz et al.); it does not prove a learned map is CPTP for all valid inputs across a parameter shift. `[Inferred]` The brief must keep this distinction explicit.
3. **Physicality–accuracy trade-off is already documented** by Ahmed (2026): NODE surrogates can violate positivity (`λ_min < 0`), fidelity recovery costs admissibility, and CPTP-constrained architectures are left as future work. This is the closest direct overlap with T6's reliability motivation.
4. **No examined paper provides a CPTP-structured, parameter-conditioned low-dimensional surrogate with calibrated physicality-aware uncertainty** under parameter shifts. `[Inferred]`
5. **Non-neural CPTP numerical schemes** (Hu et al., 2025) exist as structure-preserving baselines; T6 must not claim novelty for CPTP integration itself.
6. **Channel-level CPTP learning** is studied in an adjacent quasi-inverse setting (Aziz & Faryad, 2025), showing that learned qubit maps can be CPTP for small noise; not a Lindblad surrogate reliability study.

## 4. Evidence-Supported Gap

`[Inferred]` A defensible narrow gap remains: **physicality-preserving parameter-conditioned neural surrogates for low-dimensional Lindblad dynamics that maintain state- and channel-level physicality under long-time rollout and parameter shift, with physicality-aware uncertainty/failure detection calibrated against exact small-system references.** The contribution is a reliability/physicality protocol and comparison of parameterizations (direct density-matrix output vs Kraus/Choi/unitary-dilation parameterizations), not a generic Lindblad neural network.

## 5. Go / Revise / No-Go Decision

**Decision: GO (conditional).** The gap is testable with 1–2 qubit systems and CPU-friendly exact references, and no examined paper covers the joint claim. Conditions: keep the scope to low-dimensional systems; explicitly separate state-level from channel-level physicality; use CPTP numerical solvers as ground truth/baselines; treat the quantum-circuit ansatz as optional (not required).

## 6. Limitations of This Audit

- Bounded arXiv search; 12 candidates screened; 5 full-text notes; some entries metadata/abstract only and not used for detailed claims.
- No journal-version verification; arXiv HTML extraction; equations/tables not page-checked.
- No experiments or numerical T6 results were produced.
