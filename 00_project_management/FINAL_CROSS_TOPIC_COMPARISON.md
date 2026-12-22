# Final Cross-Topic Comparison — T5, T8, T6, T1, T3

- **Date:** 2026-12-23
- **Scope:** comparison of the five post-T5 candidate topics only: T5 (PINN eigenstate tracking), T8 (SINDy reliability), T6 (Lindblad neural surrogates), T1 (sparse-electrode EIT), T3 (Hamiltonian neural networks).
- **Evidence basis:** T5 pilot plus `T5_POST_PILOT_VALIDATION.md`; T8/T6/T1/T3 briefs and novelty audits in this workspace. Scores are `[Recommendation]` judgments, not empirical findings.
- **Scoring:** 1–5, high = favorable. Row 11 is "failure-risk resilience" (5 = low failure risk). "Provisional" means the evidence base is a bounded literature audit and no experiments were run.
- **Hard constraints:** Apple M1 MacBook Air, 8 GB RAM, CPU-friendly small-scale work, 3–4 months, no paid tools, no guarantees about Q1/Q2 acceptance.

## 1. Fourteen-Row Comparison

| # | Criterion | T5 PINN eigenstate tracking | T8 SINDy reliability | T6 Lindblad surrogates | T1 Sparse-electrode EIT | T3 Hamiltonian NNs |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Novelty differentiation | 3 | **4** | **4** | 3 | 3 |
| 2 | Literature opportunity | 3 | **4** | **4** | 3 | 3 |
| 3 | Mathematical feasibility | 4 | **5** | 3 | 3 | 4 |
| 4 | Data availability | 5 | **5** | **5** | 4 | **5** |
| 5 | Ground-truth reliability | 5 | **5** | **5** | 4 | **5** |
| 6 | Baseline availability | 3 | 4 | 3 | 3 | 3 |
| 7 | Compute feasibility (M1/8 GB) | 3 | **5** | **5** | 3 | 4 |
| 8 | Experimental simplicity | 3 | 4 | 3 | 2 | 3 |
| 9 | Validation quality | 4 | **5** | 4 | 4 | 4 |
| 10 | Timeline feasibility (12–16 weeks) | 3 | **5** | 4 | 2 | 3 |
| 11 | Failure-risk resilience (5 = low risk) | 3 | 4 | 3 | 2 | 3 |
| 12 | Manuscript potential | 4 | 4 | **5** | 4 | 3 |
| 13 | **Overall average (provisional)** | **3.58** | **4.50** | **4.00** | **3.08** | **3.58** |
| 14 | **Final decision** | **Backup 2** | **Primary** | **Backup 1** | **Deferred** | **Deferred** |

## 2. Ranking and Rationale

1. **T8 — SINDy reliability (primary).** `[Recommendation]` Highest overall score (4.50). Small ODEs and sparse regression are CPU-trivial; ground truth is exact; PSI-SINDy's own correlated-noise undercoverage and the unexamined irregular-sampling regime give a concrete, testable gap. Main risk: PSI-SINDy reimplementation and possible negative calibration result.
2. **T6 — Lindblad neural surrogates (backup 1).** `[Recommendation]` Strongest manuscript potential (5) and clear physicality gap (state-level vs channel-level CPTP, long-time/parameter-shift reliability), with tiny 2×2/4×4 systems. Main risk: channel-level CPTP parameterization is mathematically and optimization-wise harder; timeline is moderate.
3. **T5 — PINN eigenstate tracking (backup 2).** `[Recommendation]` Already passed post-pilot validation with concrete revisions and a pre-existing Bengali roadmap, exact synthetic references, and a defensible calibration gap. It ties T3 on average but wins the tie-break because Phase 1 numerical validation and the T5 protocol are already done. Main risk: ensemble PINN training on 8 GB CPU and modest novelty relative to Vitoria et al. (2026).
4. **T3 — Hamiltonian NNs (deferred).** `[Recommendation]` Feasible and well-grounded, but the 2026 literature is unusually crowded (ASRNN, NHODE, BHNN, trajectory-consistent dropout, GP Hamiltonian methods), and partial-observation latent non-identifiability could dominate results. Defer unless T8 and T6 are both blocked.
5. **T1 — Sparse-electrode EIT (deferred).** `[Recommendation]` Interesting mismatch/identifiability question, but the highest implementation cost (CEM finite-element forward solver, Bayesian sampling, neural baseline) and the lowest timeline/compute scores. Defer.

## 3. Sensitivity of the Ranking

- `[Inferred]` If PSI-SINDy cannot be reimplemented, T8's baseline availability drops, but E-SINDy/Weak SINDy/Conformal SINDy still support a viable benchmark. T8 remains first unless the gap is found to be directly covered in full text.
- `[Inferred]` If channel-level CPTP parameterizations fail early, T6 falls behind T5. T5 is therefore the recommended fallback if T6's week-4 gate fails.
- `[Inferred]` If the user prioritizes theoretical/quantum-information depth over implementation speed, T6 could be chosen over T8 despite the higher mathematical risk. The scores do not encode personal preference.
- `[Explicit]` No score is an acceptance probability, and no topic has been experimentally validated except T5's numerical reference check.

## 4. Evidence Caveats

- T8/T6/T1/T3 were assessed with bounded arXiv searches and 5 full-text notes each; not systematic reviews.
- Some competitor metadata/abstract entries were not read in full and were used only for landscape mapping.
- All T8/T6/T1/T3 scores are provisional until implementation gates are passed.
- T5's post-pilot validation revised two claims (small-gap doublet, `N = 2400` reference gate); see `T5_POST_PILOT_VALIDATION.md`.
