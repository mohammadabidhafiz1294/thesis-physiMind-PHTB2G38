# Research Papers Folder Change & T5 Roadmap Consolidation Audit

- **Date:** 2026-12-23
- **Scope:** directory move/rename of the local research papers folder and consolidation of the T5 learning roadmap.
- **Result:** completed; PDF contents were not modified.

## 1. Research Papers Folder

- **Old path:** `05_Research_parpers/` (renamed from the earlier `Resaerch papers/` reference).
- **New path:** `05_Research_papers/`.
- **Contents:** nine local PDFs and `Thesis-Research-Plan.md`.
- **Git handling:** `05_Research_papers/*.pdf` added to `.gitignore`; PDFs remain local reading copies and are not redistributed. `Thesis-Research-Plan.md` stays trackable.

### Files updated

| File | Change |
|---|---|
| `05_Research_papers/Thesis-Research-Plan.md` | Updated `Resaerch papers/` references to `05_Research_papers/` |
| `README.md` | Added `05_Research_papers/` to the structure tree; updated folder, PDF-policy, Git-status, and roadmap references |
| `00_project_management/DOWNLOADED_PAPER_INVENTORY.md` | Updated scope from project root to `05_Research_papers/` |
| `.gitignore` | Added `05_Research_papers/*.pdf` |
| `00_project_management/GITHUB_READINESS_AUDIT.md` | Added a dated superseded note; historical findings left intact |
| `00_project_management/POST_T5_WORKSPACE_AUDIT.md` | Added a dated superseded note; historical findings left intact |

### Remaining note

`quantum-eigenstate-tracking-research-shortlist.json` was previously listed as a root-level file outside the workspace. It is not present in the workspace now; this audit does not recreate or delete it. If it was moved elsewhere, update any future references to its new location.

## 2. T5 Learning Roadmap Consolidation

- **Kept:** `03_learning_roadmaps/T5_LEARNING_ROADMAP.md` (longer original, now updated).
- **Deleted:** `03_learning_roadmaps/T5_LEARNING_ROADMAP_BACKUP_v2.md`.
- **Corrections merged into the kept file:**
  - Double-well at `λ=0`: small-gap tunneling doublet with `E1−E0≈0.0686`, not exact degeneracy; next gap `E2−E1≈2.404`.
  - G1 reference gate: `N=2400` vs `N=4800` (median `3.76×10⁻⁶`, max `7.17×10⁻⁶`); `N=1200` vs `N=2400` median `1.5×10⁻⁵` fails the `<10⁻⁵` condition.
  - Updated C1 reference grid, H2 gate formula/examples, and I2 practical exercise.

### References updated

- `README.md` — roadmap status, T5 key references, structure tree, and roadmap links.
- `00_project_management/RESEARCH_PROGRESS.md` — P7 roadmap reference.
- `00_project_management/FINAL_12_16_WEEK_RESEARCH_PLAN.md` — T5 roadmap note.
- `00_project_management/FINAL_QA_REPORT.md` — roadmap reference and historical note.
- `00_project_management/GITHUB_READINESS_AUDIT.md` — dated superseded note (old integrity hash no longer applies to the updated file).
