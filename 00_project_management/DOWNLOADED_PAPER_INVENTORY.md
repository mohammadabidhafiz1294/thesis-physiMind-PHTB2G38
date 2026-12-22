# Downloaded Paper Inventory

- **Inventory date:** 2026-12-22
- **Scope:** All PDFs in `05_Research_papers/`. Original files are preserved unchanged; this inventory only describes them.
- **Project focus:** T5 pilot (physics-informed eigenstate tracking under uncertainty).
- **Readability method:** PDF metadata and page-by-page text extraction with PyPDF2; MarkItDown MCP conversion was additionally run on the four T5-relevant PDFs without a tool error. Text extraction does not guarantee that every equation, table, or figure is correctly represented in extracted text.
- **Scanned/unreadable PDFs:** None detected among the nine files.

## 1. Inventory Table

| # | PDF filename | Title | Authors | Year | Venue | DOI | arXiv ID | Pages | Topic relevance | Text extraction status | Full-text reading status |
|---:|---|---|---|---:|---|---|---|---:|---|---|---|
| 1 | `Applications of Symmetric Circulant Matrices to Isotropic Markov Chain Models and Electrical Impedance Tomography.pdf` | Applications of Symmetric Circulant Matrices to Isotropic Markov Chain Models and Electrical Impedance Tomography | Eugene Demidenko | 2017 | *Advances in Pure Mathematics*, 7, 188–198 | [10.4236/apm.2017.72010](https://doi.org/10.4236/apm.2017.72010) | — | 11 | T1 primary; T2 background | Text extractable | Full text available but not yet read (outside T5 pilot) |
| 2 | `Discovering governing equations from data by sparseidentification of nonlinear dynamical systems.pdf` | Discovering governing equations from data by sparse identification of nonlinear dynamical systems | Steven L. Brunton, Joshua L. Proctor, J. Nathan Kutz | 2016 | *PNAS*, 113(15), 3932–3937 | [10.1073/pnas.1517384113](https://doi.org/10.1073/pnas.1517384113) | [1509.03580](https://arxiv.org/abs/1509.03580) | 6 | T8 primary | Text extractable | Full text available but not yet read (outside T5 pilot) |
| 3 | `Electrical impedance tomography.pdf` | Electrical impedance tomography | Liliana Borcea | 2002 | *Inverse Problems*, 18(6), R99–R136 | [10.1088/0266-5611/18/6/201](https://doi.org/10.1088/0266-5611/18/6/201) | — | 38 | T1 primary; T2 background | Text extractable | Full text available but not yet read (outside T5 pilot) |
| 4 | `First principles physics-informed neural network for quantum wavefunctions and eigenvalue surfaces.pdf` | First principles physics-informed neural network for quantum wavefunctions and eigenvalue surfaces | Marios Mattheakis, Gabriel R. Schleder, Daniel T. Larson, Efthimios Kaxiras | 2022 | arXiv preprint (NeurIPS 2022 ML4PS workshop paper) | [10.48550/arXiv.2211.04607](https://doi.org/10.48550/arXiv.2211.04607) | [2211.04607](https://arxiv.org/abs/2211.04607) | 6 | **T5 primary** | Text extractable; MarkItDown conversion succeeded | **Full text retrieved and read** (T5) |
| 5 | `Learning quantum eigenspaces under geometric symmetry breaking with Rayleigh–Ritz physics-informed neural networks.pdf` | Learning quantum eigenspaces under geometric symmetry breaking with Rayleigh–Ritz physics-informed neural networks | Leonardo dos Santos Vitoria, Mikael de Alcantara Santos, Gregório Candido dos Santos Valadares de Almeida, Daniela Cristina da Silva Rodrigues Vitoria, Gilvan de Jesus Pirôpo | 2026 | *Physica Scripta*, 101, 406001 | [10.1088/1402-4896/aeac8e](https://doi.org/10.1088/1402-4896/aeac8e) | — | 21 | **T5 closest competitor** | Text extractable; MarkItDown conversion succeeded | **Full text retrieved and read** (T5) |
| 6 | `Mathematical Problems in Engineering - 2010 - Liu - Chaotic Time Series Analysis.pdf` | Chaotic Time Series Analysis | Zonghua Liu | 2010 | *Mathematical Problems in Engineering*, 2010, Article ID 720190 | [10.1155/2010/720190](https://doi.org/10.1155/2010/720190) | — | 31 | T7 primary | Text extractable | Full text available but not yet read (outside T5 pilot) |
| 7 | `NeurIPS-2019-Hamiltonian Neural Networks.pdf` | Hamiltonian Neural Networks | Sam Greydanus, Misko Dzamba, Jason Yosinski | 2019 | NeurIPS 32 | — | [1906.01563](https://arxiv.org/abs/1906.01563) | 11 | T3 primary | Text extractable | Full text available but not yet read (outside T5 pilot) |
| 8 | `PINNs Data-driven Solutions of Nonlinear PDE.pdf` | Physics Informed Deep Learning (Part I): Data-driven Solutions of Nonlinear Partial Differential Equations | Maziar Raissi, Paris Perdikaris, George Em Karniadakis | 2017 | arXiv preprint | [10.48550/arXiv.1711.10561](https://doi.org/10.48550/arXiv.1711.10561) | [1711.10561](https://arxiv.org/abs/1711.10561) | 22 | **T5 foundation** (general PINN); cross-cutting for T2/T4/T7 | Text extractable; MarkItDown conversion succeeded | **Full text retrieved and read** (T5) |
| 9 | `Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles.pdf` | Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles | Balaji Lakshminarayanan, Alexander Pritzel, Charles Blundell | 2017 | NeurIPS 30 | — | [1612.01474](https://arxiv.org/abs/1612.01474) | 15 | **T5 uncertainty method**; cross-cutting for T1/T7 | Text extractable; MarkItDown conversion succeeded | **Full text retrieved and read** (T5) |

## 2. Topic Coverage Summary

| Topic | Local PDFs directly relevant | Missing for topic |
|---|---|---|
| T1 — EIT identifiability and UQ | Borcea (2002); Demidenko (2017) | Bayesian/UQ and sparse-electrode EIT papers |
| T2 — Electroquasistatic model mismatch | Borcea (2002) as broad inverse-problem background only | No T2-specific PDF |
| T3 — Hamiltonian neural networks | Greydanus et al. (2019) | Partial/noisy observation papers |
| T4 — FNO and OOD generalization | None | All T4-specific papers |
| T5 — Schrödinger PINN eigenstate tracking | Mattheakis et al. (2022); Vitoria et al. (2026); Raissi et al. (2017); Lakshminarayanan et al. (2017) | External retrieval completed for T5 pilot: Wu et al. (2025), Mahmood et al. (2026a,b) read in full; 11 adjacent candidates screened at abstract level (see `MASTER_BIBLIOGRAPHY.md`) |
| T6 — Lindblad neural surrogates | None | All T6-specific papers |
| T7 — Lyapunov-aware chaotic forecasting | Liu (2010) | Neural forecasting and calibration papers |
| T8 — SINDy reliability | Brunton et al. (2016) | Noise/irregular-sampling and uncertainty papers |

## 3. Verification Notes

- Page counts come from the actual PDFs (`PyPDF2`). The 21-page Vitoria et al. file is the publisher-formatted Physica Scripta article; the accessible local file identifies itself as Phys. Scr. 101 (2026) 406001.
- arXiv metadata for items 4, 7, 8, and 9 was cross-checked through the arXiv MCP; the returned PDF URLs included the versions shown in the paper reading notes.
- The Raissi file is the 2017 two-part treatise **Part I** preprint (22 pages), not the later journal article with a different title/page layout. It is cited here under its actual downloaded title.
- DOI and arXiv links are given for verification. No claim is made that every publisher landing page is open access.
- Full-text reading status for the T5 papers is updated in Section 1 after the reading notes are completed. Papers marked “outside T5 pilot” were not read in this execution.
- External T5 full-text papers read (not present in the local PDF inventory): Wu et al. (2025, arXiv:2505.24194v1), Mahmood et al. (2026a, arXiv:2609.22189v1), and Mahmood et al. (2026b, arXiv:2612.16017v1); reading notes are in `02_paper_reading_notes/T5/`. Eleven additional candidates were screened at abstract level only (see `MASTER_BIBLIOGRAPHY.md`).
- All seven T5 papers marked “Full text retrieved and read” have dedicated reading notes; non-T5 local PDFs remain unread by design.
