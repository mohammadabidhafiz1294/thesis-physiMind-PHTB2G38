# Thesis Research Workspace — Scientific Machine Learning for Physical and Dynamical Systems

This repository workspace contains the research-design, literature-audit, and learning-roadmap materials for a master's-level thesis project on reliable scientific machine learning. It is **not** an experimental code repository yet: no model has been trained, no benchmark has been run, and no dataset has been generated.

The workspace currently compares five candidate research directions, records one approved priority order, and prepares the documentation needed for a future implementation and GitHub release. The approved priority is **T8 primary**, **T6 backup 1**, **T5 backup 2**, with **T1 and T3 deferred**. The priority is unchanged by the existence of T1/T3 learning roadmaps.

## Current Status

- **Research audit and selection:** complete (design/literature audit only).
- **Bengali learning roadmaps:** T8, T6, T5, T1, and T3 are present; each topic has a single roadmap file.
- **Repository preparation:** documentation, data-management policy, `.gitignore`, and GitHub readiness audit are present.
- **Implementation, experiments, benchmark validation, and manuscript:** not started.
- **Git status:** this workspace has an initialized `.git` directory but no commits, remote, push, or publication has been performed.
- **License and citation metadata:** `LICENSE` and `CITATION.cff` are **not created**; both require user decisions (see [License and citation status](#license-and-citation-status)).
- **Data:** no data has been generated or downloaded. `04_data/` contains only its policy document.
- **T5 reference conventions carried forward:** `N=2400` convergence gate; the lowest double-well pair is a small-gap doublet with `E1−E0≈0.0686` at `λ=0`, not an exact degeneracy.

## Scope and Objectives

The project investigates when reliability, uncertainty, and identifiability claims for scientific machine-learning models are trustworthy under realistic data limitations. The immediate objective is to finish a defensible research design and choose one feasible topic under the stated constraints:

- local hardware: 8 GB RAM;
- CPU-friendly, small-scale experiments;
- 3–4 months;
- no paid tools or paid compute;
- no guarantee of Q1/Q2 acceptance.

The five candidate directions and their current status are summarised below. All scores, feasibility statements, and novelty judgements are **recommendations**, not empirical findings.

## Topic Priority

| Priority | Topic                                                                                                                           | Status       | One-line focus                                                                                   | Decision source                                          |
| -------: | ------------------------------------------------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
|    **1** | **T8 — Reliability Assessment of Sparse Dynamical System Discovery under Irregular Sampling and Correlated Measurement Noise**  | **PRIMARY**  | Calibration and failure detection for SINDy under correlated noise and irregular sampling        | `00_project_management/FINAL_RESEARCH_RECOMMENDATION.md` |
|    **2** | **T6 — Physicality-Preserving and Reliability-Aware Neural Surrogates for Low-Dimensional Lindblad Dynamics**                   | **BACKUP 1** | State-level vs channel-level CPTP physicality for small open quantum systems                     | Same                                                     |
|    **3** | **T5 — Uncertainty-Calibrated Reliability Assessment of Physics-Informed Eigenstate Tracking**                                  | **BACKUP 2** | Calibrated PINN eigenstate tracking under sparse parameter sampling and potential perturbations  | Same                                                     |
|    **4** | **T1 — Spatially Varying Reliability and Identifiability of Sparse-Electrode EIT under Model Mismatch**                         | **DEFERRED** | Regional identifiability and calibration for sparse-electrode EIT with contact/position mismatch | Same                                                     |
|    **5** | **T3 — Reliability-Calibrated Hamiltonian Neural Networks under Partial Observation, Correlated Noise, and Irregular Sampling** | **DEFERRED** | Latent-state recovery and calibration for HNNs with partial observation and dependent noise      | Same                                                     |

**Priority rule:** T8 remains primary, T6 backup 1, T5 backup 2; T1 and T3 remain deferred. Learning roadmaps for T1/T3 are preparation material and do **not** promote either topic. Any switch must follow the documented triggers in `FINAL_RESEARCH_RECOMMENDATION.md` and `FINAL_12_16_WEEK_RESEARCH_PLAN.md`.

## Detailed Topic Descriptions

### T8 — SINDy Reliability under Irregular Sampling and Correlated Noise (PRIMARY)

- **Working title:** *Reliability Assessment of Sparse Dynamical System Discovery under Irregular Sampling and Correlated Measurement Noise.*
- **Question:** How do support recovery, coefficient-interval coverage, and forecast-interval coverage of SINDy variants degrade under temporally correlated measurement noise and irregular sampling, and do dependence-aware resampling/weighting procedures restore calibration?
- **Proposed contribution:** a small synthetic ODE benchmark (Lorenz, Duffing, Van der Pol, Lotka–Volterra) with controlled AR(1)-style correlated noise and uniform/jittered/missing-block sampling; metrics separating support recovery, coefficient inference, forecast accuracy, calibration, and failure detection; comparison of standard/weak-form SINDy, E-SINDy, Conformal SINDy, PSI-SINDy where feasible, and block-bootstrap/HAC/weighted-conformal variants.
- **Data:** self-generated synthetic trajectories only; no external dataset required.
- **Compute assessment:** `CPU sufficient for initial experiments`; small ODEs and libraries are laptop-friendly.
- **Novelty boundary:** do not claim first SINDy UQ, first ensemble/conformal/post-selection inference, or first weak-form SINDy. PSI-SINDy already reports correlated-noise undercoverage; the gap is the joint irregular-sampling + correlated-noise calibration and failure-detection benchmark.
- **Key references:** `01_research_topics/T8_SINDy_Reliability.md`, `00_project_management/T8_NOVELTY_OVERLAP_AUDIT.md`, `03_learning_roadmaps/T8_LEARNING_ROADMAP.md`.

### T6 — Physicality-Preserving Lindblad Neural Surrogates (BACKUP 1)

- **Working title:** *Physicality-Preserving and Reliability-Aware Neural Surrogates for Low-Dimensional Lindblad Dynamics.*
- **Question:** Do neural surrogate parameterizations maintain state-level physicality (trace, Hermiticity, positive semidefiniteness) across long rollouts and parameter shifts; is a parameter-conditioned propagator CPTP for valid inputs; and do physicality/uncertainty diagnostics predict failure?
- **Proposed contribution:** a 1–2 qubit benchmark comparing direct density-matrix output, purification/PSD-state, Kraus/Choi/unitary-dilation, and generator-based parameterizations; state-level and channel-level CPTP tests; long-time/parameter-shift reliability; failure-detection metrics.
- **Data:** self-generated exact/numerical Lindblad references; no external dataset required.
- **Compute assessment:** `CPU sufficient for initial experiments`; 2×2 and 4×4 density matrices are small.
- **Novelty boundary:** do not claim first neural Lindblad solver or first purification-based physicality; Ahmed (2026) already documents positivity violations and a fidelity–physicality trade-off. The gap is the joint state-level vs channel-level comparison under rollout/parameter shift and physicality-aware failure detection.
- **Key references:** `01_research_topics/T6_Lindblad_Neural_Surrogates.md`, `00_project_management/T6_NOVELTY_OVERLAP_AUDIT.md`, `03_learning_roadmaps/T6_LEARNING_ROADMAP.md`.

### T5 — Uncertainty-Calibrated PINN Eigenstate Tracking (BACKUP 2)

- **Working title:** *Uncertainty-Calibrated Reliability Assessment of Physics-Informed Eigenstate Tracking under Sparse Parameter Sampling and Potential Perturbations.*
- **Question:** When a parameter-conditioned PINN ensemble is trained with physics loss at only a handful of parameter values, are its uncertainty intervals for low-lying eigenvalues/eigenstates calibrated at held-out parameters and under Hamiltonian perturbations?
- **Proposed contribution:** a 1D double-well Schrödinger benchmark (`A=4`, `a=1.5`, `λ∈[-1,1]`), sparse `λ` grids, held-out calibration/test splits, in-distribution and extrapolation tests, perturbation families, ensemble uncertainty, variance scaling, split conformal calibration, and failure-detection diagnostics.
- **Reference conventions:** finite-difference reference; `N=2400` convergence gate; lowest pair at `λ=0` is a small-gap doublet with `E1−E0≈0.0686`, not exact degeneracy.
- **Data:** self-generated synthetic numerical data; no experimental or personal data.
- **Compute assessment:** initial deterministic baseline is `CPU sufficient for initial experiments`; expanded ensemble/perturbation sweeps are `GPU beneficial but optional` (no GPU is assumed or promised).
- **Novelty boundary:** modest novelty; do not claim first PINN eigensolver, first PINN UQ, or calibration of a global theory uncertainty as neural predictive calibration. Vitoria et al. (2026) already studies Rayleigh–Ritz eigenstate tracking; the gap is calibrated reliability under sparse parameter sampling and Hamiltonian shift.
- **Key references:** `01_research_topics/T5_Schrodinger_PINN_Eigenstate_Tracking.md`, `00_project_management/T5_NOVELTY_OVERLAP_AUDIT.md`, `00_project_management/T5_POST_PILOT_VALIDATION.md`, `03_learning_roadmaps/T5_LEARNING_ROADMAP.md`.

### T1 — Sparse-Electrode EIT Reliability under Model Mismatch (DEFERRED)

- **Working title:** *Spatially Varying Reliability and Identifiability of Sparse-Electrode Electrical Impedance Tomography under Contact-Impedance and Electrode-Position Mismatch.*
- **Question:** How does electrode sparsity change spatially resolved sensitivity/identifiability; how do contact-impedance and electrode-position mismatch bias reconstruction and uncertainty separately and jointly; and do Bayesian and physics-informed neural reconstructions fail in the same regions?
- **Proposed contribution:** a controlled 2D synthetic complete-electrode-model (CEM) benchmark with electrode-count and mismatch sweeps, regional identifiability/sensitivity maps, calibration metrics, mismatch diagnostics, and Bayesian vs lightweight neural baselines.
- **Data:** self-generated synthetic CEM measurements; optional external check with the public KTC23 experimental phantom dataset only after access/license verification. KTC23 is a public experimental dataset; EIDORS is reconstruction software, not an experimental dataset.
- **Compute assessment:** initial small 2D meshes are `CPU sufficient for initial experiments`; expanded full-resolution Bayesian sampling or neural baselines may be `GPU or larger memory may be required for expanded experiments`. No GPU is assumed or promised.
- **Novelty boundary:** do not claim first EIT UQ, first CEM/contact-impedance analysis, or first PINN/neural EIT. Bazahica et al. (2025), Pragliola et al. (2024), Agnelli et al. (2021), Yang et al. (2026), and Smyl et al. (2025) already cover major pieces.
- **Key references:** `01_research_topics/T1_Sparse_Electrode_EIT.md`, `00_project_management/T1_NOVELTY_OVERLAP_AUDIT.md`, `03_learning_roadmaps/T1_LEARNING_ROADMAP.md`.

### T3 — Reliability-Calibrated Hamiltonian Neural Networks (DEFERRED)

- **Working title:** *Reliability-Calibrated Hamiltonian Neural Networks under Partial Observation, Correlated Noise, and Irregular Sampling.*
- **Question:** How do partial observation, correlated noise, and irregular sampling degrade long-horizon rollout and latent-state recovery of HNN variants; do Bayesian/ensemble/dropout/GP intervals retain nominal coverage; and can diagnostics detect non-identifiable or unreliable rollouts?
- **Proposed contribution:** a small-system synthetic Hamiltonian benchmark (harmonic oscillator, pendulum, Duffing/Hénon–Heiles, coupled oscillators) with full/positions-only/subset observation, AR(1)-style noise, uniform/jittered/missing-block sampling, HNN/NHODE/ASRNN-style/BHNN/dropout/ensemble/GP comparisons, and latent-recovery/failure-detection diagnostics.
- **Data:** self-generated synthetic Hamiltonian trajectories and exact/high-accuracy references; no external dataset required.
- **Compute assessment:** `CPU sufficient for initial experiments`; state dimension 2–6 and short-to-medium rollouts are laptop-friendly. Baseline reimplementation is the larger cost.
- **Novelty boundary:** do not claim first partial-observation HNN, first Bayesian HNN, first HNN uncertainty decomposition, or first noisy Hamiltonian learning. ASRNN, NHODE, BHNN, trajectory-consistent dropout, and GP Hamiltonian methods already cover those pieces.
- **Key references:** `01_research_topics/T3_Hamiltonian_Neural_Networks.md`, `00_project_management/T3_NOVELTY_OVERLAP_AUDIT.md`, `03_learning_roadmaps/T3_LEARNING_ROADMAP.md`.

## Research Questions and Potential Contributions

| Topic | Research questions                                                                                                                                                                                                                                                                                                                                                               | Potential contribution (proposed, not validated)                                                                                                                          |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| T8    | (RQ1) How do exact support recovery, FDR, and model-selection stability degrade with correlated noise and irregular sampling? (RQ2) Do ensemble/conformal/post-selection intervals retain nominal coverage, and does dependence-aware resampling/weighting restore calibration? (RQ3) Can uncertainty/diagnostic scores predict support or forecast failures better than chance? | Diagnostic/calibration benchmark for small ODEs with controlled noise/sampling generators, separated support/coefficient/forecast metrics, and dependence-aware variants. |
| T6    | (RQ1) Do parameterizations maintain trace, Hermiticity, and positive semidefiniteness across long rollouts and parameter shifts? (RQ2) Is a parameter-conditioned surrogate CPTP for valid inputs, and how can this be tested on small systems? (RQ3) Do physicality/uncertainty scores predict accuracy or physicality failures?                                                | 1–2 qubit state-level vs channel-level physicality comparison, CPTP tests, long-time/parameter-shift protocol, physicality-aware failure detection.                       |
| T5    | (RQ1) Are ensemble intervals calibrated under sparse parameter sampling? (RQ2) How do accuracy and calibration change under extrapolation and potential perturbations? (RQ3) Can post-hoc calibration improve in-distribution calibration, and when does it fail under shift?                                                                                                    | Calibrated reliability protocol for parametric PINN eigenstate tracking, with leakage-free splits, perturbation shift, and failure detection.                             |
| T1    | (RQ1) How does electrode sparsity change spatially resolved identifiability? (RQ2) How do contact-impedance and electrode-position mismatch bias reconstruction/uncertainty? (RQ3) Do Bayesian and neural uncertainty remain calibrated, and do failure regions coincide? (RQ4) Can forward-model/observable diagnostics flag unreliable regions?                                | Controlled 2D synthetic CEM benchmark with regional sensitivity/identifiability maps, mismatch sweeps, calibration metrics, and diagnostic comparison.                    |
| T3    | (RQ1) How do partial observation, correlated noise, and irregular sampling degrade rollout/latent recovery? (RQ2) Do Bayesian/ensemble/dropout/GP intervals retain nominal coverage? (RQ3) When is the latent state/energy recoverable, and can diagnostics detect failure? (RQ4) Do accuracy, calibration, and identifiability rankings agree?                                  | Small-system reliability benchmark with partial-observation/noise/sampling controls, latent-recovery diagnostics, and calibrated failure detection.                       |

## Risks and Novelty Questions

Novelty is **qualified and provisional**: the searches were bounded literature audits, not systematic reviews, and absence of a directly overlapping paper is not proof of novelty. A targeted literature refresh is required before implementation or any novelty claim.

| Topic | Must-not-claim                                                                                                                                 | Open novelty question                                                                                                                    | Main risks                                                                                                                           |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| T8    | First SINDy UQ; first ensemble/conformal/post-selection inference; first weak-form SINDy.                                                      | Does joint correlated noise + irregular sampling break calibration in ways dependence-aware procedures can repair?                       | PSI-SINDy reimplementation; negative result; correlated-noise/effective-sample confounding.                                          |
| T6    | First neural Lindblad solver; first purification-based physicality; first positivity-violation report.                                         | Is channel-level CPTP behaviour maintained under long rollouts and parameter shift, and can physicality/uncertainty scores flag failure? | Channel-level optimization/expressivity; small-system scope; overlap with Ahmed (2026).                                              |
| T5    | First PINN eigensolver; first PINN UQ; first eigenstate tracking; calibration of a global theory uncertainty as neural predictive calibration. | Are ensemble intervals calibrated under sparse parameter sampling and Hamiltonian shift?                                                 | Ensemble CPU cost; modest novelty; conformal guarantees invalid under shift; reference discretization error.                         |
| T1    | First EIT UQ; first CEM/contact-impedance analysis; first PINN/neural EIT; general clinical EIT.                                               | How do sparse electrodes and contact/position mismatch interact to produce spatially varying identifiability and miscalibration?         | CEM implementation; Bayesian sampling cost; neural baseline instability; crowded UQ/neural EIT literature; high implementation cost. |
| T3    | First partial-observation HNN; first Bayesian HNN; first HNN uncertainty decomposition; first noisy Hamiltonian learning.                      | Do uncertainty and identifiability diagnostics remain trustworthy under partial observation + correlated noise + irregular sampling?     | Latent non-identifiability; crowded 2026 baseline field; reimplementation effort; GP scaling.                                        |

## Data Sources and Acquisition

The project is **synthetic-first**. No public experimental or observational dataset is required for T8, T6, T5, or T3. T1's primary benchmark is also synthetic; the public KTC23 dataset is an optional external check only. No data has been generated or downloaded during repository preparation.

### Data categories

1. **Synthetic simulation data** — generated locally from known equations, Hamiltonians, Lindblad generators, or CEM forward models with fixed seeds and documented parameters. These are the primary data for T8, T6, T5, T3, and T1.
2. **Public experimental/observational datasets** — externally measured data. The only one identified and verified for this workspace is **KTC23** (optional T1 external check). It is an experimental phantom EIT dataset, not a simulation.
3. **Analytical/numerical reference data** — exact or high-accuracy reference solutions computed from known systems (e.g. harmonic oscillator, amplitude damping, finite-difference Schrödinger spectra, CEM homogeneous-tank checks). These are computed, not externally acquired.

### Source table

Verification date: **2026-12-23**. "Design only" means no file or dataset has been generated.

| ID  | Category                           | Source / dataset                                                                                                                                      | Topic(s)           | URL / DOI                                                          | License / terms                                                          | Format                                                                                                                                                                        | Verification status                                                                                | Intended use                             |
| --- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| D1  | Synthetic simulation               | Synthetic ODE trajectories (Lorenz, Duffing, Van der Pol, Lotka–Volterra)                                                                             | T8                 | N/A — self-generated                                               | Author to choose; no external license                                    | Planned CSV/NPZ                                                                                                                                                               | Design only; not generated                                                                         | Primary benchmark                        |
| D2  | Synthetic simulation               | Synthetic 1D Schrödinger spectra/eigenfunctions (double-well family and perturbations)                                                                | T5                 | N/A — self-generated                                               | Author to choose; no external license                                    | Planned NPZ/CSV                                                                                                                                                               | Design only; not generated                                                                         | Primary benchmark                        |
| D3  | Synthetic simulation               | Synthetic Lindblad density-matrix trajectories and reference propagators                                                                              | T6                 | N/A — self-generated                                               | Author to choose; no external license                                    | Planned NPZ/CSV                                                                                                                                                               | Design only; not generated                                                                         | Primary benchmark                        |
| D4  | Synthetic simulation               | Synthetic Hamiltonian trajectories and latent states                                                                                                  | T3                 | N/A — self-generated                                               | Author to choose; no external license                                    | Planned NPZ/CSV                                                                                                                                                               | Design only; not generated                                                                         | Primary benchmark                        |
| D5  | Synthetic simulation               | Synthetic 2D CEM EIT measurements with phantom and mismatch parameters                                                                                | T1                 | N/A — self-generated                                               | Author to choose; no external license                                    | Planned NPZ/CSV                                                                                                                                                               | Design only; not generated                                                                         | Primary benchmark                        |
| D6  | Analytical/numerical reference     | Exact/numerical reference solutions for harmonic oscillator, amplitude damping/dephasing, finite-difference eigenproblems, and homogeneous CEM checks | T8, T6, T5, T3, T1 | N/A — computed locally                                             | Author to choose; no external license                                    | Planned NPZ/CSV                                                                                                                                                               | Design only; not generated                                                                         | Ground truth / convergence checks        |
| D7  | Public experimental                | **Kuopio Tomography Challenge 2023 (KTC 2023)**, v3, University of Eastern Finland                                                                    | T1 (optional)      | https://zenodo.org/records/10986692; DOI `10.5281/zenodo.10986692` | **CC BY 4.0**                                                            | MATLAB `.mat` data in ZIP archives; record file list at verification: `Codes_Matlab.zip`, `Codes_Python.zip`, `EvaluationData.zip`, `EvaluationData_full.zip` (~6.2 MB total) | **Verified** from Zenodo record metadata on 2026-12-23: open access, v3, CC BY 4.0; not downloaded | Optional external-validity check only    |
| D8  | Public experimental (not selected) | Any other public EIT/experimental or observational dataset proposed later                                                                             | T1 (optional)      | Not selected                                                       | `Requires verification — do not treat as an established dataset source.` | Unknown                                                                                                                                                                       | `Requires verification — do not treat as an established dataset source.`                           | Do not use without separate verification |

**KTC23 notes:** the record describes boundary current-injection and voltage measurements from a cylindrical water chamber with resistive/conductive inclusions; v3 contains limited and full EIT data and corrected ground-truth images. It is **experimental phantom data**, not a synthetic mismatch benchmark; it does not provide controlled contact-impedance/electrode-position mismatch ground truth. Any use requires attribution under CC BY 4.0, a recorded version/DOI, and preprocessing documentation.

**Software is not data:** EIDORS is electrical-impedance-tomography reconstruction software (MATLAB/Octave), not an experimental dataset. Its official download page lists release v3.12 (29 December 2024), and it should not be cited as evidence of experimental EIT data. Verify its version and license before any reuse. Similarly, PySINDy, QuTiP, SciPy, scikit-fem, and PyTorch are software dependencies, not datasets.

**Acquisition rules:** synthetic data are regenerated from code/configs once implemented; KTC23 is downloaded only if T1 is activated and license/access are rechecked; no credentials are stored in the repository; no data are committed while the data-management policy is pending.

## Compute Feasibility

Verification date: **2026-12-23**. The project hardware constraint is an Apple M1 MacBook Air with 8 GB RAM, CPU-only. No Colab/Kaggle notebook has been run for this project, and no GPU validation has been performed. Platform limits below are as stated on official documentation at verification time and can change.

### Official documentation checked

| Platform / library               | Official URL                                                                | Verified statements relevant to this project                                                                                                                                                                                                                                                                                                                      |
| -------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Google Colab FAQ                 | https://research.google.com/colaboratory/faq.html                           | Free Colab is not guaranteed and not unlimited; usage limits fluctuate. Free notebooks can run for at most **12 hours**, depending on availability and usage patterns; idle timeouts apply. Free VMs use a "standard system memory profile" (paid plans offer high-memory machines subject to availability); GPU/TPU types vary over time and are not guaranteed. |
| Kaggle Notebooks documentation   | https://www.kaggle.com/docs/notebooks                                       | At the time of access: **12 hours** execution for CPU and GPU sessions, **9 hours** for TPU sessions; **20 GB** auto-saved disk (`/kaggle/working`); CPU environment 4 cores/30 GB RAM; P100 environment 1 GPU/4 cores/29 GB RAM; T4×2 environment 2 GPUs/4 cores/29 GB RAM. Free GPU availability is limited and may queue.                                      |
| SciPy `eigh` documentation       | https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.eigh.html | Solves standard/generalized Hermitian or real-symmetric eigenproblems; returns ascending eigenvalues and normalized eigenvectors; supports `subset_by_index`, `subset_by_value`, and LAPACK `driver` options. Used for the T5 finite-difference reference.                                                                                                        |
| QuTiP installation documentation | https://qutip.readthedocs.io/en/stable/installation.html                    | Recommended install: `pip install qutip`; documented requirements include Python **3.12+**, NumPy **1.26.0+**, SciPy **1.13+**; optional dependencies exist. Proposed for T6 exact Lindblad references; not installed/tested here.                                                                                                                                |
| QuTiP solver API                 | https://qutip.readthedocs.io/en/stable/apidoc/solver.html                   | Provides master-equation/`mesolve` solvers for Lindblad-type dynamics (alongside Schrödinger and other solvers). Proposed for T6 references, not tested here.                                                                                                                                                                                                     |
| PySINDy documentation            | https://pysindy.readthedocs.io/en/latest/                                   | Package for SINDy/system identification; proposed for T8 baselines if available; fallback is direct STLS/STRidge and weak-form regression. Not installed/tested here.                                                                                                                                                                                             |
| scikit-fem documentation         | https://scikit-fem.readthedocs.io/en/latest/                                | Pure-Python finite-element assembly library (documented Python 3.11+); proposed for T1 CEM discretization; not installed/tested here.                                                                                                                                                                                                                             |
| EIDORS download page             | https://eidors3d.sourceforge.net/download.shtml                             | Lists EIDORS release v3.12 (29 December 2024) and optional FEM models; software for EIT/diffuse optical tomography reconstruction, not a dataset.                                                                                                                                                                                                                 |

### Per-topic assessment

| Topic                       | Local CPU (M1, 8 GB)                                                                                                                                  | Google Colab (free tier)                                                                                       | Kaggle Notebooks (free tier)                                                                                           | Assessment label(s)                                                                                                          |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| T8 SINDy                    | Small ODEs/libraries; expected minutes–hours per batch; sequential fits and checkpointing recommended.                                                | Feasible for CPU runs; 12 h session limit means split long sweeps and save checkpoints to Drive.               | CPU environment is ample for small ODEs; 12 h limit and 20 GB working disk are sufficient if results are checkpointed. | `CPU sufficient for initial experiments`                                                                                     |
| T6 Lindblad surrogates      | 2×2/4×4 density matrices and small MLPs; CPU-only feasible.                                                                                           | Feasible; CPU runtime is sufficient for 1–2 qubit experiments.                                                 | Feasible; no GPU needed for the proposed small systems.                                                                | `CPU sufficient for initial experiments`                                                                                     |
| T5 PINN eigenstate tracking | Deterministic 1D PINN and small ensembles are CPU-feasible; ensemble/perturbation sweeps may be slow.                                                 | CPU feasible for baseline; GPU is optional and not guaranteed. Keep ensemble budgets fixed and checkpoint.     | CPU/GPU both feasible for small 1D models; GPU can reduce ensemble time but availability is limited.                   | Initial: `CPU sufficient for initial experiments`; expanded: `GPU beneficial but optional`                                   |
| T1 Sparse-electrode EIT     | Small 2D FEM and lightweight baselines are CPU-feasible; full pixel-wise Bayesian sampling and neural training may exceed comfortable laptop budgets. | CPU feasible for small meshes; long sampling runs risk 12 h session limits; GPU/high-memory is not guaranteed. | CPU environment is adequate for small meshes; expanded sampling/neural runs may need GPU or more memory.               | Initial: `CPU sufficient for initial experiments`; expanded: `GPU or larger memory may be required for expanded experiments` |
| T3 Hamiltonian NNs          | 2–6 state dimensions, short/medium rollouts, small ensembles; CPU-only feasible.                                                                      | Feasible for small models; split sweeps across sessions and save checkpoints.                                  | CPU environment is sufficient; GPU optional.                                                                           | `CPU sufficient for initial experiments`                                                                                     |

**Important:** these are feasibility judgements, not measured runtimes. No Colab/Kaggle run, GPU benchmark, or scaling test was performed. Free-tier availability is not guaranteed; a 12-hour session limit is not a promise of 12 hours of usable compute. Do not design a protocol that depends on GPU access.

## Repository Structure

```text
research_workspace/
├── README.md                         # this file
├── .gitignore                        # selective ignores; see data-management policy
├── requirements.txt                  # minimal proposed baseline; not tested
├── 00_project_management/
│   ├── FINAL_RESEARCH_RECOMMENDATION.md
│   ├── FINAL_CROSS_TOPIC_COMPARISON.md
│   ├── FINAL_12_16_WEEK_RESEARCH_PLAN.md
│   ├── FINAL_QA_REPORT.md
│   ├── GITHUB_READINESS_AUDIT.md
│   ├── MASTER_BIBLIOGRAPHY.md
│   ├── RESEARCH_PROGRESS.md
│   ├── POST_T5_WORKSPACE_AUDIT.md
│   ├── POST_T5_EVIDENCE_AUDIT.md
│   ├── T5_POST_PILOT_VALIDATION.md
│   ├── T1_NOVELTY_OVERLAP_AUDIT.md
│   ├── T3_NOVELTY_OVERLAP_AUDIT.md
│   ├── T5_NOVELTY_OVERLAP_AUDIT.md
│   ├── T6_NOVELTY_OVERLAP_AUDIT.md
│   ├── T8_NOVELTY_OVERLAP_AUDIT.md
│   ├── T5_FINAL_REPORT.md
│   ├── DOWNLOADED_PAPER_INVENTORY.md
│   └── MCP_TOOL_AUDIT.md
├── 01_research_topics/
│   ├── T1_Sparse_Electrode_EIT.md
│   ├── T3_Hamiltonian_Neural_Networks.md
│   ├── T5_Schrodinger_PINN_Eigenstate_Tracking.md
│   ├── T6_Lindblad_Neural_Surrogates.md
│   └── T8_SINDy_Reliability.md
├── 02_paper_reading_notes/
│   ├── T1/  (5 notes)
│   ├── T3/  (5 notes)
│   ├── T5/  (7 notes)
│   ├── T6/  (5 notes)
│   └── T8/  (5 notes)
├── 03_learning_roadmaps/
│   ├── T1_LEARNING_ROADMAP.md
│   ├── T3_LEARNING_ROADMAP.md
│   ├── T5_LEARNING_ROADMAP.md
│   ├── T6_LEARNING_ROADMAP.md
│   └── T8_LEARNING_ROADMAP.md
├── 04_data/
│   └── README.md                      # data-management policy; no data generated
└── 05_Research_papers/
    ├── Thesis-Research-Plan.md
    └── *.pdf (9 local PDFs; ignored by Git)
```

**Research papers folder:** `05_Research_papers/` contains the nine local PDFs and `Thesis-Research-Plan.md`. The PDFs are for local reading only, are ignored by Git, and are not redistributed; see the literature/citation policy.

## Environment and Reproducibility

- **No runnable code or notebooks exist yet.** `requirements.txt` is a **minimal proposed baseline** (`numpy`, `scipy`, `matplotlib`, `pandas`, `scikit-learn`) and has **not been installed or tested**. Do not treat it as a validated environment lock.
- **Proposed Python baseline:** Python 3.12+ is recommended if QuTiP is used (QuTiP installation docs list Python 3.12+, NumPy 1.26.0+, SciPy 1.13+). This is a documentation-based recommendation, not a tested environment.
- **Topic-specific candidate dependencies (proposed/untested):**

| Topic | Candidate packages                                                                               | Notes                                                                                                           |
| ----- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| T8    | NumPy, SciPy, pandas, scikit-learn, PySINDy (optional)                                           | If PySINDy is unavailable, implement STLS/STRidge and weak-form regression directly.                            |
| T6    | NumPy, SciPy, PyTorch, QuTiP (optional reference)                                                | Exact reference can use `scipy.linalg.expm` or QuTiP `mesolve`; compare implementations before trusting either. |
| T5    | NumPy, SciPy (`scipy.linalg.eigh`), PyTorch, Matplotlib                                          | Reference eigenpairs and PINN training; no GPU assumed.                                                         |
| T3    | NumPy, SciPy, PyTorch, scikit-learn (GP/ensemble utilities)                                      | Symplectic rollout and small ensembles; GP baseline may use scikit-learn or an equivalent.                      |
| T1    | NumPy, SciPy (sparse FEM), scikit-fem (optional), Matplotlib, PyTorch (optional neural baseline) | EIDORS is MATLAB/Octave software, not a Python package; not required for the synthetic benchmark.               |

- **Future setup (only after implementation is approved):**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
# Review requirements.txt first; it is proposed and untested.
# pip install -r requirements.txt
```

- **Reproducibility rules for future code:** fix and record seeds; store generator configs and solver tolerances; record package versions; keep train/validation/calibration/test splits separate; log every trial; checkpoint raw results; do not commit large generated data; use `04_data/README.md` for manifests and provenance.
- **No environment/configuration changes were made** to OpenCode, MCP servers, FreeLLMAPI, Headroom, or the local shell during this preparation.

## Data-Management Policy

The full policy is in [`04_data/README.md`](04_data/README.md). In summary:

- **Generated vs externally acquired:** T8/T6/T5/T3/T1 primary data are synthetic; KTC23 is optional external experimental data for T1 only.
- **Folder layout:** planned `raw/`, `processed/`, `derived/`, `manifests/`, and `outputs/`; none contain data now.
- **Raw/processed/derived:** raw = immutable generator/acquired output; processed = cleaned/split arrays; derived = metrics/figures/summaries; manifests record lineage.
- **Metadata/manifest:** every dataset records generator/config, seed, code version, shape, units, checksum, license, and creation date.
- **Storage and commit policy:** large generated data, checkpoints, and outputs are ignored by `.gitignore`; small manifests/READMEs and code/configs are tracked. Do not commit KTC23 raw files; download through a documented script and cite CC BY 4.0.
- **No data is committed or generated now.** Checksums for future files should use SHA-256; the policy documents the manifest schema.

## Literature and Citation Policy

- Use author–year citations with DOI or arXiv identifiers where available. The master bibliography is [`00_project_management/MASTER_BIBLIOGRAPHY.md`](00_project_management/MASTER_BIBLIOGRAPHY.md) (66 numbered entries).
- Distinguish **full-text read**, **screening-level full text**, **metadata/abstract only**, and **local PDF available but not read**. Do not present metadata-only sources as full-text evidence.
- Keep novelty language conditional ("not found in the examined sources"); refresh the literature before implementation and before any manuscript claim.
- Do not fabricate citations, page numbers, equations, or results. Extracted PDF/HTML text can garble symbols and tables; re-check critical numbers against the original page before reuse.
- The local PDFs in `05_Research_papers/` are for reading only, are ignored by Git, and are **not redistributed** here. Cite the published/arXiv versions; respect publisher and arXiv terms.
- No `CITATION.cff` has been created. Citation metadata (authors, title, version, DOI) must be supplied by the user before release.
- Journal-fit statements in `FINAL_RESEARCH_RECOMMENDATION.md` are qualitative judgements, not acceptance predictions.

## Limitations

- This is a **research-design and literature-audit workspace**, not an implementation or experimental report.
- Literature searches were bounded, not systematic; several sources were read only at metadata/abstract level. Novelty is provisional.
- No experiments, code, notebooks, datasets, model training, or benchmark validation exist. All metrics, thresholds, runtimes, and scores are recommendations.
- No Colab/Kaggle run or GPU validation was performed; compute assessments are based on official documentation and problem size, not measured benchmarks.
- T5's synthetic 1D double well is idealized; T8/T3 are small-system synthetic; T6 is limited to 1–2 qubits; T1 is limited to 2D synthetic CEM (and optional KTC23 external check).
- KTC23 is an experimental phantom dataset with limited-data challenge structure; it does not provide controlled contact-impedance/electrode-position mismatch ground truth. Any use requires separate preprocessing and license compliance.
- License and citation metadata are absent; the workspace is **not publication-ready** and should not be published or pushed until the user decides these items.
- T1 and T3 are deferred; their roadmaps do not change the approved priority.

## Future Work

1. **T8 primary:** run a targeted literature refresh; implement the synthetic ODE reference generator and noise/sampling generators; verify convergence; build SINDy/weak-form/E-SINDy and dependence-aware baselines; freeze metrics and run the pilot/main sweep only after approval.
2. **T6 backup 1:** verify the channel-level CPTP parameterization gate; implement exact 1–2 qubit Lindblad references; compare state-level vs channel-level physicality.
3. **T5 backup 2:** use the revised `N=2400` reference gate and subspace-overlap diagnostic; test ensemble calibration under sparse parameter sampling and perturbations.
4. **T1 deferred:** if activated, implement and verify the CEM forward solver first; use KTC23 only after re-verifying access/license; keep the 2D synthetic scope.
5. **T3 deferred:** if activated, run a targeted baseline refresh and implement a reduced baseline set (HNN, NHODE-style, ensemble, GP); treat latent non-identifiability as a reportable outcome.
6. **Repository release:** decide `LICENSE` and `CITATION.cff`, add tested environment pins, add code/tests, verify manifests/checksums, run secret/link checks, then initialize Git only with explicit approval.

## Research-Status Disclaimer

This workspace contains research ideas, literature audits, learning roadmaps, and repository-preparation documentation. It does **not** contain experimental results, trained models, benchmark validation, a confirmed novelty claim, a manuscript, or a submission. The approved priority is a recommendation under the stated constraints: **T8 primary, T6 backup 1, T5 backup 2, T1 deferred, T3 deferred**. No statement here should be read as a guarantee of publication, acceptance, or performance. The workspace has no commits, license, or citation file, and is not ready for public release without the pending user decisions and implementation work described above.

## License and citation status

- **`LICENSE`:** absent. No open-source license has been chosen. Until the user adds one, default copyright applies; do not redistribute or publish this workspace as open source.
- **`CITATION.cff`:** absent. Author names, title, version, release date, and DOI/URL must be provided by the user.
- **Decision owner:** user (author/supervisor). These are intentionally **pending** and were not guessed during repository preparation.

## Key Project Documents

- [Final research recommendation](00_project_management/FINAL_RESEARCH_RECOMMENDATION.md)
- [Cross-topic comparison](00_project_management/FINAL_CROSS_TOPIC_COMPARISON.md)
- [12–16-week research plan](00_project_management/FINAL_12_16_WEEK_RESEARCH_PLAN.md)
- [Master bibliography](00_project_management/MASTER_BIBLIOGRAPHY.md)
- [Research progress tracker](00_project_management/RESEARCH_PROGRESS.md)
- [Prior final QA report](00_project_management/FINAL_QA_REPORT.md)
- [GitHub readiness audit](00_project_management/GITHUB_READINESS_AUDIT.md)
- [Data-management policy](04_data/README.md)
- [T8 brief](01_research_topics/T8_SINDy_Reliability.md) · [T6 brief](01_research_topics/T6_Lindblad_Neural_Surrogates.md) · [T5 brief](01_research_topics/T5_Schrodinger_PINN_Eigenstate_Tracking.md) · [T1 brief](01_research_topics/T1_Sparse_Electrode_EIT.md) · [T3 brief](01_research_topics/T3_Hamiltonian_Neural_Networks.md)
- [T8 roadmap](03_learning_roadmaps/T8_LEARNING_ROADMAP.md) · [T6 roadmap](03_learning_roadmaps/T6_LEARNING_ROADMAP.md) · [T5 roadmap](03_learning_roadmaps/T5_LEARNING_ROADMAP.md) · [T1 roadmap](03_learning_roadmaps/T1_LEARNING_ROADMAP.md) · [T3 roadmap](03_learning_roadmaps/T3_LEARNING_ROADMAP.md)
