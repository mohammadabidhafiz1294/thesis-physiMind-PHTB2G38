# Post-T5 Evidence Audit

- **Audit date:** 2026-12-23
- **Purpose:** fix the evidence vocabulary and record which claims in the existing T5 workspace are supported, inferred, or still unverified before extending the project to four new topics.
- **Rule:** extracted PDF text alone does not prove that equations, tables, or figures were correctly interpreted. No source is promoted to “full text read with equations/tables/figures checked” unless that check actually occurred.

## 1. Evidence and Access Labels Used Across Post-T5 Files

**Claim labels**

- **Explicit** — directly stated or shown in an accessible source (or a reproducible numerical check performed in this audit).
- **Inferred** — a reasoned interpretation supported by the source evidence.
- **Recommendation** — a proposed design, score, or decision, not a finding.

**Access statuses**

- `Metadata only`
- `Abstract only`
- `Full text retrieved`
- `Full text read`
- `Full text read with equations checked`
- `Full text read with tables and figures checked`
- `Supplementary material checked`
- `Inaccessible`

**Publication type** is recorded separately: peer-reviewed journal article, peer-reviewed conference paper, workshop paper, preprint, or thesis.

## 2. Audit of T5 Reading-Note Statuses

| Note | Paper | Status claimed | What this audit verified | Limitation |
|---|---|---|---|---|
| 01 | Mattheakis et al. (2022), arXiv:2211.04607v3 | Full text retrieved and read | Local 6-page PDF exists; equations (1)–(3) and the “256 GB memory” sentence appear on extracted pages 3–5; method narrative is consistent with the paper | No page-image check of figures; equation symbols reconstructed from text |
| 02 | Vitoria et al. (2026), Phys. Scr. 101, 406001 | Full text retrieved and read | Local 21-page publisher-formatted PDF exists; DOI and title verified from the file | Figures/tables not re-checked in this audit |
| 03 | Raissi et al. (2017), arXiv:1711.10561v1 | Full text retrieved and read | Local 22-page PDF exists; it is the two-part 2017 preprint, not the later JCP article | No equation re-check in this audit |
| 04 | Lakshminarayanan et al. (2017), arXiv:1612.01474v3 | Full text retrieved and read | Local 15-page PDF exists | No equation/table re-check in this audit |
| 05 | Wu et al. (2025), PRA 112, 062611; arXiv:2505.24194v1 | Full text retrieved and read | Bibliographic record cross-checked; full text was arXiv v1, not publisher PDF | Published-version wording not checked |
| 06 | Mahmood et al. (2026a), arXiv:2609.22189v1 | Full text retrieved and read | arXiv record exists; 20-page preprint; table caveats are already recorded | Specific table values not re-checked against the page images |
| 07 | Mahmood et al. (2026b), arXiv:2612.16017v1 | Full text retrieved and read | arXiv record exists; 12-page preprint; calibration target is potential parameters/global theory error | Preprint status |

No T5 note claims equation- or table-checked status; the uniform label is therefore honest but coarse. For post-T5 reading notes the more specific labels above are used.

## 3. Claims in the T5 Brief That Need Qualification

| Claim (location) | Evidence status | Audit assessment |
|---|---|---|
| Parametric PINNs learn eigenvalue/eigenfunction surfaces over a physical coordinate (T5 §3, citing Mattheakis et al.) | Explicit | Supported by the local paper: E(R) and ψ(r;R) for H₂⁺ ground state |
| Rayleigh–Ritz PINNs track degenerate subspaces and avoided crossings (T5 §3, citing Vitoria et al.) | Explicit | Supported by the recorded reading of the 21-page article |
| Energy head can fall below reference while ⟨H⟩ does not (T5 §3, citing Mattheakis et al.) | Explicit | The extracted PDF (p. 4) states the variational violation; the cause is inferred |
| Mahmood et al. (2026b) calibrate potential parameters, not neural predictive intervals | Explicit | Consistent with the reading note and title/abstract scope |
| Two lowest states of `A=4, a=1.5, λ=0` double well are a “near-degenerate tunneling doublet” | Unverified design claim | Not established by any cited source. A finite-difference check is needed before the brief asserts near-degeneracy. Because this audit must not run experimental implementation, it is recorded as a design assumption and a Phase-1 validation flag, not as a fact. |
| T5 novelty statement | Qualified/provisional | Correctly limited to “not found in the searched sources”; 11 adjacent candidates abstract-only; no full-text screening of all of them |
| Calibration metrics apply to eigenvalue regression | Explicit (methodology) | Coverage/ECE/NLL/interval score are standard regression calibration metrics (Lakshminarayanan et al. 2017 and subsequent literature); the T5 mapping is an inference |
| Discretization error separated from model uncertainty | Proposal | E1 convergence gate is a sound plan; it has not been executed |

## 4. Known Gaps in the T5 Evidence Base

1. No systematic full-text screening of the 11 abstract-only adjacent candidates.
2. No full-text check of general probabilistic PINN-UQ work beyond the three selected closest papers.
3. No mathematical or numerical check of the synthetic Hamiltonian design.
4. No empirical baseline results (physics-only PINN ensemble) — everything is protocol.
5. Publisher-version vs arXiv-version differences not checked for Wu et al. (2025) and Mahmood et al. (2026a,b).
6. Older foundational literature on PINN failure modes and uncertainty (e.g. Bayesian PINNs, conformal prediction for regression) was not part of the T5 pilot.

## 5. Rules Applied to the Four New Topics

- Every topic receives a bounded search (target 5–10 screened candidates) using the arXiv MCP, with FreeLLMAPI `web_search` used only for official-page/DOI/journal cross-checks.
- Closest 2–4 accessible competitors are read from full text (arXiv PDF/HTML via the MCP or local PDFs) before writing a reading note.
- Any metadata-only or abstract-only source is marked as such and never used for detailed method/number claims.
- Preprints, workshop papers, and journal articles are distinguished.
- Scores are recommendations informed by evidence; provisional scores are marked when evidence is thin.
