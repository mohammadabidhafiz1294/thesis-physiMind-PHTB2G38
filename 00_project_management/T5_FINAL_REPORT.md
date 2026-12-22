# T5 Pilot — Final Report

- **Project:** T5 — Uncertainty-Calibrated Reliability Assessment of Physics-Informed Eigenstate Tracking under Sparse Parameter Sampling and Potential Perturbations
- **Report date:** 2026-12-23
- **Scope executed:** T5 pilot only: MCP audit, workspace/inventory, literature discovery, reading notes, Bengali learning roadmap, 16-section research brief, novelty/overlap audit, bibliography, progress update.
- **Stopped after T5:** No T2/T3/T4/T6/T7/T8 work was started. No experimental implementation, no dataset generation, no PDF generation, no configuration changes, no modification of existing PDFs or plan files.
- **Cost/tool rule:** No paid tools or paid API calls were used.

---

## 1. MCP and Tool Findings

Full audit: `00_project_management/MCP_TOOL_AUDIT.md`.

| Tool/source | Finding | Use in this pilot |
|---|---|---|
| arXiv MCP | Connected; 19 tools discovered (search, abstract, download/read, LaTeX, citation graph, watches) | Discovery searches, abstracts, metadata/version checks |
| Semantic Scholar via Composio | Active connection; metadata/reference/citation tools | Metadata support; batch requests hit HTTP 429, so calls stayed small/sequential and the bibliography relies mainly on arXiv/publisher records |
| MarkItDown MCP | Available | Conversion attempted for the four local T5 PDFs without a tool error |
| FreeLLMAPI `web_search` | Ready through existing free configuration | Supplementary official-page lookup for the published Wu et al. record; no duplicate paid search provider used |
| Local PDF reader / PyPDF2 | Available | Page counts, text extraction, and full reading of the seven T5 papers |
| Official arXiv/APS/DOI pages | Accessible for verification | Confirmed titles, versions, and DOI/volume/article information |
| SciSpace MCP | Not configured in this session | Not represented as used |
| Paid Composio toolkits (Strale, Serper, PDF.co, Tavily-through-Composio) | Not invoked | Excluded by the no-paid-tools rule |

**Tool constraints confirmed:** arXiv rate limits handled sequentially; Semantic Scholar 429s acknowledged; no configuration changed.

---

## 2. PDFs Read

**All seven were read in full and marked `Full text retrieved and read`.**

| # | Paper | Source/access | Reading note |
|---:|---|---|---|
| 1 | Mattheakis, Schleder, Larson & Kaxiras (2022), *First principles physics-informed neural network for quantum wavefunctions and eigenvalue surfaces*, arXiv:2211.04607v3 (6 pp.) | Local PDF; NeurIPS 2022 ML4PS workshop paper | `02_paper_reading_notes/T5/01_Mattheakis_2022_arXiv2211.04607.md` |
| 2 | Vitoria et al. (2026), *Learning quantum eigenspaces under geometric symmetry breaking with Rayleigh–Ritz physics-informed neural networks*, Phys. Scr. 101, 406001 (21 pp.) | Local PDF; DOI 10.1088/1402-4896/aeac8e | `02_paper_reading_notes/T5/02_Vitoria_2026_PhysScr101_406001.md` |
| 3 | Raissi, Perdikaris & Karniadakis (2017), *Physics Informed Deep Learning (Part I)*, arXiv:1711.10561v1 (22 pp.) | Local PDF | `02_paper_reading_notes/T5/03_Raissi_2017_PartI_arXiv1711.10561.md` |
| 4 | Lakshminarayanan, Pritzel & Blundell (2017), *Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles*, arXiv:1612.01474v3 (15 pp.) | Local PDF; NIPS 2017 | `02_paper_reading_notes/T5/04_Lakshminarayanan_2017_DeepEnsembles_arXiv1612.01474.md` |
| 5 | Wu, Liu, Li & Wang (2025), *Energy-embedded neural solvers for one-dimensional quantum systems*, Phys. Rev. A 112, 062611; arXiv:2505.24194v1 (28 pp.) | External arXiv v1 PDF read; published APS record verified separately | `02_paper_reading_notes/T5/05_Wu_2025_PRA112_062611.md` |
| 6 | Mahmood, Arshad, Naseer & Raya (2026a), *Physics-Informed Classical and Quantum Neural Networks for One-Dimensional Schrödinger Eigenvalue Problems*, arXiv:2609.22189v1 (20 pp.) | External arXiv PDF | `02_paper_reading_notes/T5/06_Mahmood_2026a_arXiv2609.22189.md` |
| 7 | Mahmood, Raya, Mahmoud & Ahmad (2026b), *Physics-informed calibration of the heavy-quarkonium potentials and a matched classical–quantum neural benchmark for the radial Schrödinger problem*, arXiv:2612.16017v1 (12 pp.) | External arXiv PDF | `02_paper_reading_notes/T5/07_Mahmood_2026b_arXiv2612.16017.md` |

The four local T5 PDFs were also inventoried among nine total local PDFs; the five non-T5 local PDFs remain unread by design and unchanged.

---

## 3. arXiv Papers Discovered and Fully Read

- **Discovered/screened:** 14 external T5-related candidates beyond the four local T5 PDFs (arXiv metadata/abstracts retrieved on 2026-12-22), plus local records cross-checked against arXiv.
- **Fully read (3 external):**
  - arXiv:2505.24194v1 → Wu et al. (2025), published as Phys. Rev. A 112, 062611 (DOI `10.1103/s3qz-xdgp`).
  - arXiv:2609.22189v1 → Mahmood et al. (2026a).
  - arXiv:2612.16017v1 → Mahmood et al. (2026b).
- **Fully read from local PDFs with arXiv versions (3):** arXiv:2211.04607v3 (Mattheakis et al., 2022), arXiv:1711.10561v1 (Raissi et al., 2017), arXiv:1612.01474v3 (Lakshminarayanan et al., 2017). Vitoria et al. (2026) is a journal article read from the local PDF and has no arXiv ID in the inventory.
- **arXiv discovered but not read in full (11):** abstract-only, listed in Section 4.

---

## 4. Abstract-Only, Metadata-Only, and Other Unread Papers

### Abstract only (11)

arXiv:2406.17037v3 (Agrawal et al., 2025); arXiv:2407.20669v2 (Brevi et al., 2024); arXiv:2507.03126v4 (Fernandez Bonder & Salort, 2025/2026); arXiv:2608.21845v1 (Liu et al., 2026); arXiv:2512.21349v1 (Mian, 2025); arXiv:2408.04690v1 (Panahi et al., 2024); arXiv:2501.10684v2 (Raj et al., 2025); arXiv:2506.04375v1 (Rowan et al., 2025); arXiv:2508.01072v1 (Solinas et al., 2025); arXiv:2609.26169v1 (Spyrou et al., 2026); arXiv:2606.05940v1 (Tshipi & Cornell, 2026). Full references and links are in `00_project_management/MASTER_BIBLIOGRAPHY.md`.

### Metadata only

None in the T5 source set. Metadata records were used to verify full-text papers, but every T5 source listed as read has full-text evidence; no source was classified as `Metadata only` overall.

### Other unread statuses

- **5 local non-T5 PDFs — `Full text available but not yet read`:** Borcea (2002), Brunton et al. (2016), Demidenko (2017), Greydanus et al. (2019), Liu (2010). These are outside T5 scope.
- **Inaccessible:** none among the T5 core set. The publisher PDF of Wu et al. (2025) was not accessed; the arXiv v1 PDF was read instead, and the published metadata/abstract page was verified.

---

## 5. Three Closest Papers

| Rank | Paper | Closest because | Key gap for T5 |
|---|---|---|---|
| 1 | **Vitoria et al. (2026)**, Phys. Scr. 101, 406001 | Strongest neural **eigenstate tracking** across degeneracy, symmetry breaking, and avoided crossings; projection/subspace Ritz methods; modal-overlap diagnostics; 20/50-seed stability | No calibrated predictive UQ, no sparse-λ sample-budget study, no perturbation-shift calibration analysis; idealized infinite wells |
| 2 | **Wu et al. (2025)**, Phys. Rev. A 112, 062611 | Strong recent deterministic 1D PINN ground/excited-state solver across potentials with energy embedding and fidelity evaluation | Fixed potentials; deterministic single-run errors; no parameter-conditioned tracking, UQ, calibration, or perturbations |
| 3 | **Mattheakis et al. (2022)**, arXiv:2211.04607v3 | Parametric PINN eigenfunction/eigenvalue surface ancestor; energy head and variational warning | Single molecule/state; deterministic; no UQ, sparse-R budget study, or perturbations; strong LCAO prior |

**Nearest excluded by design:** Mahmood et al. (2026b) is the closest **calibration-language** paper, but calibrates potential-model parameters and a global theory uncertainty \(\sigma_{\rm th}\) via \(\chi^2/\mathrm{dof}=1\) and LOO, not neural predictive uncertainty. Mahmood et al. (2026a) is an adjacent deterministic PINN/PIQNN eigen-solver benchmark. Raissi et al. and Lakshminarayanan et al. supply foundational PINN and ensemble-UQ methods, not direct T5 competitors.

---

## 6. Overlap Risks and Novelty Status

Full audit: `00_project_management/T5_NOVELTY_OVERLAP_AUDIT.md`.

- **Novelty status:** **Qualified/provisional.** No directly overlapping study was found in the searched sources. This is not proof of novelty.
- **Not claimable as new:** parametric PINN eigen-surfaces (Mattheakis et al.); eigenstate tracking through degeneracy/avoided crossings with projection/subspace Ritz/modal overlap (Vitoria et al.); accurate 1D multi-state PINN eigenvalues (Wu et al.; Mahmood et al. 2026a); deep ensembles/NLL (Lakshminarayanan et al.); PINN residual training (Raissi et al.); “physics-informed calibration” as an unqualified phrase (Mahmood et al. 2026b).
- **Main overlap risks:**
  1. **Vitoria et al. (2026)** on tracking: mitigate by framing T5 as a calibration/reliability protocol, not a new tracker.
  2. **Mahmood et al. (2026b)** terminology collision: define calibration operationally (coverage/ECE/NLL) and contrast with potential-fit theory uncertainty.
  3. **Abstract-only probabilistic/parametric candidates** (e.g., probabilistic PINN solvers, parametric PINN families): full-text checks required before final claims.
  4. **General PINN-UQ literature** may overlap on methodology; T5’s contribution must be tied to the eigenstate-tracking + sparse-λ + perturbation evaluation.
  5. **Concurrent 2026 preprints:** refresh search at implementation milestones.
- **Defensible contribution sentence:** “In the sources searched through 2026-12-22, we found no study that empirically evaluates whether ensemble-based predictive uncertainty for a parameter-conditioned PINN eigenstate tracker is calibrated under sparse λ sampling and potential perturbations, or whether that uncertainty predicts tracking failures.”

---

## 7. Files Created

All are inside `research_workspace/`; existing PDFs and plan files were untouched.

**Project management**
- `00_project_management/MCP_TOOL_AUDIT.md`
- `00_project_management/DOWNLOADED_PAPER_INVENTORY.md` (updated T5 read statuses)
- `00_project_management/RESEARCH_PROGRESS.md` (all phases completed)
- `00_project_management/MASTER_BIBLIOGRAPHY.md`
- `00_project_management/T5_NOVELTY_OVERLAP_AUDIT.md`
- `00_project_management/T5_FINAL_REPORT.md`

**Research topic**
- `01_research_topics/T5_Schrodinger_PINN_Eigenstate_Tracking.md` — 16 required sections in exact order

**Reading notes (7)**
- `02_paper_reading_notes/T5/01_Mattheakis_2022_arXiv2211.04607.md`
- `02_paper_reading_notes/T5/02_Vitoria_2026_PhysScr101_406001.md`
- `02_paper_reading_notes/T5/03_Raissi_2017_PartI_arXiv1711.10561.md`
- `02_paper_reading_notes/T5/04_Lakshminarayanan_2017_DeepEnsembles_arXiv1612.01474.md`
- `02_paper_reading_notes/T5/05_Wu_2025_PRA112_062611.md`
- `02_paper_reading_notes/T5/06_Mahmood_2026a_arXiv2609.22189.md`
- `02_paper_reading_notes/T5/07_Mahmood_2026b_arXiv2612.16017.md`

**Learning roadmap**
- `03_learning_roadmaps/T5_LEARNING_ROADMAP.md` — Bengali, sections A–I, T5 links throughout, 10 conceptual + 5 practical self-assessment items

---

## 8. Quality Checks Performed

- **Brief structure:** 16 `##` sections found in the exact required order; verified programmatically.
- **Reading notes:** all 7 contain `Full text retrieved and read`, all three evidence labels (`[Explicit]`, `[Inferred]`, `[Recommendation]`), and the exact missing-detail phrase `Not reported in the accessible source.` where applicable.
- **Bengali roadmap:** headings A–I present; 38 `###` subheadings; 33 “T5-সংযোগ” links; each B–H concept section has an explanation, formula, example, misconception, exercise, and related-paper line; 10 conceptual questions and 5 practical tasks verified. Unicode scan found no foreign-script characters apart from standard Bengali punctuation (danda `।`); mixed-language tokens (e.g., Indonesian fragments) were removed and the final scan was clean.
- **Public Markdown hygiene:** scan found no absolute local filesystem paths and no credentials/secrets; references use official DOI/arXiv links.
- **Reference/metadata verification:** arXiv API bulk metadata check, APS page check for Wu et al., Physica Scripta PDF/DOI check for Vitoria et al.; author/title/venue consistency checked across brief, bibliography, and report.
- **Scope checks:** no paid-tool usage claims, no implementation claims, no generated PDFs, no changes to original files; progress log records stop after T5.

---

## 9. Unresolved Issues and Caveats

1. **Novelty cannot be proven from a bounded search.** Eleven adjacent candidates remain abstract-only; full-text screening is required before any final novelty claim, especially probabilistic/parametric PINN papers.
2. **Wu et al. version caveat:** full text read as arXiv:2505.24194v1; the published PRA version may differ slightly. APS PDF was not accessed.
3. **Mahmood et al. (2026a) extraction caveats:** an anomalous PIQNN infinite-well entry and a systematic finite-well offset are flagged in the reading note; the explanatory table note was not visible in the extracted text. Numbers should be checked against original PDF pages before reuse.
4. **Preprint status:** Mahmood et al. (2026a,b) are 2026 arXiv preprints without a verified journal DOI at reading time; metadata should be refreshed at write-up.
5. **Semantic Scholar rate limits:** HTTP 429 blocked exhaustive citation-graph checks; references were verified via arXiv/publisher sources instead.
6. **Mattheakis metadata:** the arXiv record lacks a journal reference; the read version is the 6-page workshop paper. Any later journal version was not verified in this pilot.
7. **No experimental validation:** potential family, grid sizes, perturbation amplitudes, loss weights, thresholds, and Go/No-Go gates are proposals. No code, data, or empirical reliability result exists yet.
8. **External validity:** even if executed, the study is a 1D synthetic double-well benchmark; no claim about real quantum dots, nuclear systems, or quarkonium is supported.
9. **Terminology risk:** “calibration” may be read as potential-parameter calibration; T5 documents must consistently say “predictive uncertainty calibration.”

---

## 10. T5 Recommendation

### **PROCEED — conditional, protocol-first, modest novelty framing**

T5 is worth advancing to a full research plan/implementation because a coherent gap exists in the searched literature: **calibrated neural predictive uncertainty for parametric eigenstate tracking under sparse parameter sampling and potential perturbation**, with a clean synthetic reference and a leakage-free evaluation design. The closest work (Vitoria et al., 2026) provides strong tracking methods and diagnostics but not calibrated UQ or perturbation-shift reliability; Wu et al. (2025) and Mattheakis et al. (2022) are deterministic accuracy/parametric ancestors; Mahmood et al. (2026b) calibrates potential parameters, not neural predictions.

**Conditions for proceeding:**

1. Re-run the targeted literature search and read the most relevant abstract-only candidates in full before implementation.
2. Adopt the modest contribution language (no “first” or “novel architecture” claims).
3. Pass the reference and baseline gates (G0–G5) in the T5 brief before drawing reliability conclusions.
4. Report negative or mixed calibration results honestly; if there is no failure/calibration signal, reframe as a negative-result benchmark or pause.

**Pause triggers:** direct overlap found in full text; reference convergence gate fails after reasonable refinement; parameter-conditioned ensemble cannot be trained reliably within free-compute limits; novelty framing remains indistinguishable from Vitoria et al. (2026).

**Stop point:** The T5 pilot ends here. Do not start T2/T3/T4/T6/T7/T8 or experimental implementation without further instruction.
