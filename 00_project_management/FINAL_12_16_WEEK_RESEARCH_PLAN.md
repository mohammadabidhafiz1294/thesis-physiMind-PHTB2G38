# Final 12–16-Week Research Plan — Primary Topic T8

- **Primary topic:** T8 — Reliability Assessment of Sparse Dynamical System Discovery under Irregular Sampling and Correlated Measurement Noise
- **Backups:** T6 (backup 1), T5 (backup 2)
- **Plan date:** 2026-12-23
- **Constraints:** Apple M1 MacBook Air, 8 GB RAM; CPU-only; no paid tools; no experimental implementation is claimed by this document—this is a plan.
- **Rule:** Weekly gates are stop/go checks; do not proceed to a later phase with a failed earlier gate without documenting the deviation.

## 1. Scope and Deliverables

**Research question:** How do support recovery, coefficient-interval coverage, and forecast-interval coverage of SINDy variants degrade under temporally correlated measurement noise and irregular sampling, and do dependence-aware resampling/weighting procedures restore calibration?

**Core deliverables (by week 16):**
1. Reproducible synthetic ODE data/noise/sampling generator with fixed seeds and documented marginal variance.
2. Reference implementation of SINDy/STLS, weak-form SINDy, E-SINDy, and at least two dependence-aware variants (block bootstrap, HAC-style or weighted conformal).
3. PSI-SINDy and Conformal SINDy baseline status documented (implemented, partially implemented, or cited-only).
4. Main factorial results: support F1/FDR, coefficient-interval coverage/width, forecast-interval coverage/width, failure AUROC/AUPRC, runtime.
5. Calibration plots, ablation/interaction plots, and a limitations/negative-results section.
6. Draft manuscript (not submitted) and reproducibility appendix.

## 2. Week-by-Week Plan (16 Weeks; Compressible to 12)

| Week | Phase | Tasks | Gate / Output |
|---:|---|---|---|
| 1 | Setup & literature refresh | Re-run targeted arXiv/DOI search; read any new PSI-SINDy/Conformal SINDy follow-ups; confirm novelty language; set up repo, environment, seeds, logging | Literature refresh note; no direct-overlap red flag |
| 2 | Reference generator | Implement Lorenz, Duffing, Van der Pol, Lotka–Volterra; high-accuracy ODE integration; convergence checks; define library and true supports | **G1:** reference trajectories converged; noise-free SINDy recovers true support on at least 2 systems |
| 3 | Noise & sampling generators | Implement AR(1) correlated noise preserving marginal variance; uniform, jittered, missing-block sampling; compute empirical autocorrelation/\(N_{\rm eff}\) checks | **G2:** empirical marginal variance and lag-1 correlation match targets |
| 4 | Core SINDy baselines | Implement finite-difference SINDy/STLS, weak-form SINDy, E-SINDy (row bootstrap); tune thresholds on validation only; sanity plots | **G3:** baselines run end-to-end on one system; no leakage |
| 5 | UQ baselines | Implement Conformal SINDy (split/EnbPI-style as feasible); assess PSI-SINDy feasibility (code availability or reimplementation) | **G4:** at least 3 baselines produce intervals; PSI status documented |
| 6 | Dependence-aware variants | Block bootstrap E-SINDy; HAC-style weighted regression/interval; block/weighted conformal; block-length selection | **G5:** variants run on pilot grid; runtime recorded |
| 7 | Pilot sweep | Small grid: 2 systems × \(\rho\in\{0,0.6\}\) × 2 sampling × 2 noise levels; check metric distributions and failure labels | Pilot report; fix metric definitions if needed |
| 8 | Pre-registration & main sweep setup | Freeze primary metrics, thresholds, seeds, trial count (\(M=20\)–\(50\)); estimate CPU time; launch main sweep in batches | Pre-registration note; compute budget check |
| 9 | Main sweep part 1 | Non-chaotic systems (Duffing, Van der Pol, Lotka–Volterra) across full factorial; save raw results | Raw results table; no missing cells |
| 10 | Main sweep part 2 | Lorenz/chaotic system; forecast horizon and rollout metrics; failure-label construction | Complete results matrix |
| 11 | Analysis | Support/coverage/width/failure AUROC summaries; interaction plots; confidence intervals over seeds; compare dependence-aware vs row bootstrap | Main figures draft |
| 12 | Ablations | Derivative method, threshold, block length, noise correlation vs effective sample size; sensitivity to library collinearity | Ablation figures/tables |
| 13 | Robustness & negative results | Check whether results survive alternative library/noise generator; document failures and scope limits; decide framing (positive vs negative benchmark) | Framing decision memo |
| 14 | Manuscript draft | Write methods/results/discussion; integrate limitations; reproducibility appendix | Full draft v1 |
| 15 | Internal review | Check claims vs evidence labels; verify all numbers trace to result files; check novelty wording; code cleanup | Draft v2; QA checklist |
| 16 | Finalize & buffer | Buffer for reruns/extra seeds; finalize figures; prepare journal-targeted abstract; archive code/data | Final draft + artifact bundle |

**12-week compression:** merge weeks 1–2, 3–4, 6–7, 11–12, and 14–15; reduce pilot grid and trial count only if pre-registered and documented. Do not cut G1–G4.

## 3. Decision Gates and Switch Points

- **End of week 1:** if a direct full-text overlap covers the joint gap (correlated noise + irregular sampling + calibration/failure detection), narrow to a specific regime or switch to T6.
- **End of week 4:** if core baselines cannot recover noise-free supports or cannot run within CPU budget, simplify library/system set or switch to T6.
- **End of week 5:** if PSI-SINDy cannot be implemented, document it and proceed with Conformal/E-SINDy/Weak SINDy baselines; do not claim a PSI-SINDy comparison.
- **End of week 7:** if pilot results show no measurable effect of correlated noise or irregular sampling on any reliability metric, reframe as a negative benchmark or switch to T6.
- **End of week 10:** if compute overruns, reduce systems/trials, not primary metrics; record deviation.
- **Backup trigger:** T6 if T8 is blocked by overlap or baseline infeasibility; T5 if T6's channel-level CPTP parameterization fails its week-4 gate.

## 4. Compute and Data Budget

- **Hardware:** M1 MacBook Air, 8 GB RAM, CPU-only.
- **Expected runtime:** small ODEs and libraries of ~10–20 terms; each SINDy fit is seconds; ensemble/bootstrap fits tens to hundreds per trial; full sweep expected minutes-to-hours per batch. Use sequential execution and checkpoint raw results to disk.
- **Memory:** store only derived metrics and small trajectories; avoid large dense bootstrap matrices. Use float64 for reference checks, float32 only if memory requires.
- **Data:** entirely synthetic; no paid data or downloads. Document seeds and generator parameters.
- **Software:** Python, NumPy, SciPy, scikit-learn; PySINDy if available; otherwise implement STLS/STRidge and weak-form regression. No paid APIs.

## 5. Risks and Mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| PSI-SINDy reimplementation too hard | Medium | Treat as hard baseline; use published metrics as qualitative context; document partial status |
| Negative result (no calibration degradation) | Medium | Pre-register negative-benchmark framing; report honestly |
| Correlated-noise confounding with sample size | Medium | Fix marginal variance and total time span; report \(\rho\), \(N_{\rm eff}\), correlation length |
| Multiple comparisons / threshold tuning | Medium | Validation-only tuning; pre-register primary metrics; report all trials |
| CPU time overrun | Low–Medium | Small systems; batch checkpoints; reduce seeds only with documented deviation |
| Reviewer asks for real data/larger system | Medium | Plan an optional extension (e.g. one real ODE dataset or a 1D PDE) only after core results |
| Novelty overlap discovered late | Low–Medium | Week-1 refresh and week-13 robustness check; keep claim conditional |

## 6. Backup Plans (If Switching)

### T6 (backup 1) — 12-week sketch
- Weeks 1–2: Lindblad/GKSL and CPTP math review; exact 1-qubit references (amplitude damping, dephasing).
- Weeks 3–4: implement unconstrained, purification, and Kraus/Choi parameterizations; gate: channel-level parameterization trains on 1 qubit.
- Weeks 5–8: 1–2 qubit experiments; long-time rollout and parameter-shift sweeps.
- Weeks 9–10: physicality/failure-detection analysis; ablations.
- Weeks 11–12: manuscript draft; QA.
- **Switch point:** week 4 channel-level gate; if failed, switch to T5.

### T5 (backup 2) — 12-week sketch
- Weeks 1–2: re-run literature refresh; freeze revised G1 (\(N=2400\)) and subspace-overlap diagnostic.
- Weeks 3–4: exact reference and data splits; deterministic PINN baseline.
- Weeks 5–8: ensemble PINN training across sparse \(\lambda\) and perturbation sets; CPU budget checks.
- Weeks 9–10: calibration/failure-detection analysis; ablations.
- Weeks 11–12: manuscript draft; QA.
- **Note:** use `T5_LEARNING_ROADMAP.md` and `T5_POST_PILOT_VALIDATION.md`.

## 7. Journal Targeting and Dissemination

- **Primary target style:** Q1/Q2 computational science / applied mathematics / ML-for-science venue (e.g. *Journal of Computational Physics* style, *Physica D*, *Machine Learning: Science and Technology*, *SIAM Journal on Scientific Computing* style). Final venue choice depends on results and scope.
- **Submission package:** manuscript, reproducibility appendix, code/data archive, calibration plots, negative-results note.
- **No publishing** in this task; preprint/submission only after user approval.
- **No acceptance guarantee:** target choice is a fit judgment, not a prediction.

## 8. Weekly Progress Log Template

For each week record: date, planned task, actual work, files produced, gate status (pass/fail/waived), blockers, next action. Update `RESEARCH_PROGRESS.md` at every meaningful checkpoint and preserve raw result files.
