# Thesis Research Plan — Destination Topic & Reading List

Updated: 2026-12-19

## 1. Destination topic (locked)

**T5 — Quantum Eigenstate Tracking** (ranked #1 of 5 candidates)

Narrow angle: **uncertainty-calibrated reliability of physics-informed neural network (PINN) eigenstate tracking under sparse Hamiltonian-parameter sampling.**

- **Why this one:** fits a 3–4 month thesis; combines a real physics problem (Schrödinger eigenpairs as a parameter varies) with a small, testable ML claim; no lab or big compute needed.
- **Novelty gap:** current PINN eigenproblem papers solve for eigenpairs at fixed parameters, or study symmetry/degeneracy. They do not measure how *reliable* the tracked eigenstate is when the parameter is only sparsely sampled and the model must report its own uncertainty.
- **Fallback order:** T1 EIT Identifiability → T3 Hamiltonian Identification → T8 SINDy → T7 Lyapunov Forecasting.

## 2. Roadmap

| Phase | Weeks | Work | Exit test |
|---|---|---|---|
| 0. Reading & gap lock | 1 | Read Tier 1 + Tier 1b papers; write 1-page gap statement | Can state what each closest paper does and does not do |
| 1. Baseline reproduction | 2–3 | Reproduce fixed-parameter PINN eigenpair solve (1D/2D solvable potentials: harmonic oscillator, infinite well) | Eigenvalue error ≤ 1e-3 and norm/orthogonality loss logged |
| 2. Core experiment | 4–8 | Parameterised H(λ); train on sparse λ set; predict held-out λ; Deep Ensemble uncertainty; calibration (interval coverage, ECE); eigenstate ordering / gap crossing | Sparse-vs-dense curve + calibration plots |
| 3. Ablations & write-up | 9–14 | Ablate physics loss, ensemble, sampling density; fallback trigger if tracking fails; final thesis | Draft chapters done |

**Fallback trigger:** if baseline reproduction fails by end of Week 3, or tracking stays unreliable under degeneracy after Week 6 → switch to T1 (EIT Identifiability).

## 3. Reading list

### Tier 1 — Core, already downloaded in `05_Research_papers/`

| # | Paper | Role | Venue / ID |
|---|---|---|---|
| 1 | Schleder, Kaxiras, Mattheakis (2022), *First principles physics-informed neural network for quantum wavefunctions and eigenvalue surfaces* | Direct method baseline | arXiv:2211.04607 |
| 2 | *Learning quantum eigenspaces under geometric symmetry breaking with Rayleigh–Ritz physics-informed neural networks* (2026) | Closest competitor; symmetry breaking & degeneracy | Physica Scripta, DOI 10.1088/1402-4896/aeac8e |
| 3 | Raissi, Perdikaris, Karniadakis (2019), *Physics-informed neural networks* | PINN foundation | J. Comput. Phys., DOI 10.1016/j.jcp.2018.10.045 |
| 4 | Lakshminarayanan, Pritzel, Blundell (2017), *Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles* | Uncertainty baseline + calibration | NeurIPS, arXiv:1612.01474 |

### Tier 1b — Core, to fetch next (verified in SciSpace search, DOIs resolve)

| # | Paper | Role | Venue / ID |
|---|---|---|---|
| 5 | Mattheakis, Jin, Protopapas (2022), *Physics-informed neural networks for quantum eigenvalue problems* | Orthogonality / norm loss for eigenpairs | IJCNN, DOI 10.1109/IJCNN55064.2022.9891944, arXiv:2203.00451 |
| 6 | *A tutorial on the use of PINNs to compute the spectrum of quantum systems* (2024) | Practical training recipes for spectra | Technologies 12(10):174, DOI 10.3390/technologies12100174, arXiv:2407.20669 |
| 7 | *Hamiltonian learning via inverse physics-informed neural networks* (2025) | Parameter inference; links to T3 | Phys. Rev. Research, DOI 10.1103/nx97-zjdf, arXiv:2506.10379 |
| 8 | Deng (2023), *PINNs for discovering localised eigenstates in disordered media* | Eigenstates under varying/disordered potentials | J. Comput. Sci., DOI 10.1016/j.jocs.2023.102136 |
| 9 | *Physics-informed classical and quantum neural networks for 1D Schrödinger eigenvalue problems* (2026) | Optional; recent benchmark | arXiv:2609.22189 |

### Tier 2 — Method foundations, downloaded

- Greydanus et al. (2019), *Hamiltonian Neural Networks*, NeurIPS — Hamiltonian structure prior (also T3 baseline), arXiv:1906.01563.

### Tier 3 — Fallback topics, downloaded (read only on pivot)

| Topic | Paper | ID |
|---|---|---|
| T1 EIT Identifiability | Borcea (2002), *Electrical impedance tomography* | Inverse Problems, DOI 10.1088/0266-5611/18/6/201 |
| T1 EIT Identifiability | *Applications of Symmetric Circulant Matrices to Isotropic Markov Chain Models and Electrical Impedance Tomography* | in `05_Research_papers/` |
| T8 SINDy | Brunton, Proctor, Kutz (2016), *Discovering governing equations from data by sparse identification of nonlinear dynamical systems* | PNAS, DOI 10.1073/pnas.1517384113 |
| T7 Lyapunov Forecasting | Liu (2010), *Chaotic Time Series Analysis* | Mathematical Problems in Engineering |

**Parked:** 98 QML / variational quantum circuit records (2021–2026) from an earlier Semantic Scholar scan. Not part of the T5 core; format them only if the topic pivots.

## 4. Reading rule

- Tier 1 + 1b: read once fully (method + experiments + limitations).
- Tier 3: skim abstract only; do not spend time until a fallback triggers.
- After each Tier 1/1b paper: add one line to the gap statement — what it does, what it leaves open for sparse-parameter eigenstate reliability.
