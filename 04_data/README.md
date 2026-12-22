# Data Management Policy

This document defines how data will be organized, generated, documented, licensed, checked, and committed in this workspace. **No data has been generated, downloaded, or committed yet.** The workspace currently contains research-design and documentation files only.

## 1. Data Categories and Scope

| Category | Definition | Current status | Topics |
|---|---|---|---|
| Synthetic simulation data | Data generated locally from known equations, Hamiltonians, Lindblad generators, or a complete-electrode-model (CEM) forward model with recorded parameters and seeds | Planned; not generated | T8, T6, T5, T1, T3 (primary benchmarks) |
| Analytical/numerical reference data | Exact or high-accuracy reference values computed from known systems, used as ground truth or convergence checks | Planned; not generated | All five topics |
| Public experimental/observational data | Externally measured data obtained from a public repository under its own terms | None acquired; KTC23 is an optional, verified candidate for T1 only | T1 (optional external check) |

**Rule:** synthetic, reference, and external experimental data must remain clearly separated in filenames, manifests, and reports. Do not describe synthetic data as experimental, or reconstruction software as a dataset.

## 2. Folder Layout (Planned)

The following structure is reserved under `04_data/`. Empty data folders are not created during repository preparation.

```text
04_data/
├── README.md                 # this policy
├── raw/                      # immutable generated or acquired source data (ignored)
├── processed/                # cleaned, filtered, or split arrays (ignored)
├── derived/                  # metrics, summaries, and figures (ignored)
├── manifests/                # small human-readable provenance manifests (tracked)
└── outputs/                  # checkpoints, logs, and run artifacts (ignored)
```

- `raw/`: one subdirectory per topic or dataset, e.g. `raw/T8/`, `raw/KTC23/`. Treat files as read-only after creation. Regenerate rather than edit in place.
- `processed/`: arrays after cleaning, train/validation/calibration/test splitting, or unit conversion. Record the parent raw files and processing script/config.
- `derived/`: evaluation metrics, aggregate tables, figures, and report-ready summaries. Derived artifacts must be reproducible from raw + processed + code/config.
- `manifests/`: small JSON or YAML files describing each dataset or run. Keep these tracked in Git so that ignored data remain identifiable.
- `outputs/`: model checkpoints, long logs, temporary arrays, and run outputs. Never commit these by default.

## 3. Raw, Processed, and Derived Distinctions

| Layer | Mutability | Example | Commit policy |
|---|---|---|---|
| Raw | Immutable; regenerated from config/code or downloaded once | Synthetic ODE trajectory `.npz`; KTC23 `.mat` archive | Ignored; record source, seed/config, checksum, license in manifest |
| Processed | Reproducible from raw | Train/test split arrays; normalized measurements | Ignored; record processing command and parent checksums |
| Derived | Reproducible from processed + evaluation code | Metric tables, calibration plots, failure-detection summaries | Ignored unless a tiny summary is explicitly selected for tracking; record provenance |
| Manifest | Small metadata record | `manifests/T8_pilot_seed_001.json` | Tracked; no secrets or large embedded arrays |

**Rule:** if a file cannot be regenerated or traced to a manifest, do not treat it as a result.

## 4. Metadata and Manifest Schema

Every generated or acquired dataset must have a manifest entry before results are reported. Minimum fields:

| Field | Meaning |
|---|---|
| `dataset_id` | Stable short identifier, e.g. `T8_synthetic_pilot_v1` |
| `category` | `synthetic`, `analytical_reference`, or `public_experimental` |
| `topic` | `T8`, `T6`, `T5`, `T1`, `T3`, or `shared` |
| `description` | One-paragraph description of content and intended use |
| `source` | Generator script/config path, or external URL/DOI and version |
| `license` | License or terms; for synthetic data, the author's intended terms (pending user decision) |
| `created_utc` | ISO-8601 creation timestamp |
| `generator` | Code path and commit/version identifier; command-line invocation |
| `config` | Key parameters or path to the exact config file |
| `seeds` | All random seeds, including data, noise, sampling, split, and model seeds where relevant |
| `shape_units` | Array shapes, coordinate conventions, and physical units |
| `parents` | Parent dataset IDs and SHA-256 checksums for processed/derived files |
| `checksum_sha256` | SHA-256 of each raw/processed/derived file (or archive) |
| `split_policy` | How train/validation/calibration/test are separated; leakage notes |
| `provenance_notes` | Known caveats, preprocessing steps, and software versions |

For external data, also record the exact record URL/DOI, version, access date, license, attribution text, and download script. For KTC23, the verified record is `https://zenodo.org/records/10986692`, DOI `10.5281/zenodo.10986692`, version v3, license **CC BY 4.0**; the data are MATLAB `.mat` files distributed in ZIP archives.

## 5. Seeds and Provenance

- Record seeds for data generation, observation noise, correlated-noise innovations, irregular sampling, train/validation/calibration/test splits, and model initialization separately.
- Do not reuse a single seed across splits or tuning/evaluation stages; document any intentional common random numbers.
- For synthetic ODE/quantum/Hamiltonian/EIT data, store the exact system parameters, solver tolerances, integrator/step size, mesh/electrode settings, and observation operator.
- Save package versions and hardware/OS details with each run manifest once code exists.
- For future KTC23 use, keep raw downloads unmodified and record preprocessing decisions (electrode conventions, normalization, filtering, and evaluation split) in a separate manifest.

## 6. Licensing and Attribution

- **Synthetic and reference data:** no external license applies; the author must choose a repository/data license before release. Until then, do not state a license for generated data.
- **KTC23:** if used, comply with **CC BY 4.0**, retain attribution, indicate changes, and cite the dataset record. Do not redistribute KTC23 raw files in this repository; provide a download script and manifest instead.
- **Software:** EIDORS, PySINDy, QuTiP, SciPy, scikit-fem, PyTorch, and other packages are software dependencies, not data sources. Their own licenses apply to their code; do not cite them as experimental datasets.
- **Unknown or unverified datasets:** do not download or use them. Mark them exactly `Requires verification — do not treat as an established dataset source.` until URL, version, license, format, and access terms are checked.

## 7. Checksums and Integrity

- Compute SHA-256 for every raw archive/file and every processed/derived artifact listed in a manifest.
- Verify checksums before reuse and after transfers; record the verification date.
- Use content hashes, not filenames alone, to establish parent–child lineage.
- If a raw file is regenerated and its checksum changes, create a new dataset version and manifest; do not silently overwrite the old record.

Example future check command (not yet run because no data exist):

```bash
shasum -a 256 04_data/raw/T8/<file>.npz
```

## 8. Storage Limits and Commit Policy

- **Do not commit generated data, model checkpoints, large logs, or run outputs.** `.gitignore` excludes the planned `04_data/raw/`, `processed/`, `derived/`, and `outputs/` contents and common checkpoint/temp paths.
- Track small manifests, code, configs, documentation, and tiny selected summary tables only after review. Do not blanket-ignore Markdown, notebooks, CSV, NPZ, HDF5, or PDF files; exclusion is based on location/size/role, not file extension alone.
- Project policy for Git: keep the tracked repository small (target well under 50 MB); any single tracked file above 5 MB requires explicit approval. These are project rules, not platform limits.
- Store large data outside Git (local workspace storage or an approved archive/Drive location) and reference it by manifest/checksum. Do not commit credentials or personal data.
- No data are committed during this preparation. `04_data/README.md` is the only file in `04_data/`.

## 9. Synthetic Reproduction Plan

Reproduction scripts do not exist yet. When implementation is approved, each topic will provide:

1. A deterministic generator script and a versioned config file with all parameters and seeds.
2. A command that recreates `raw/` data from the config.
3. A processing script that creates `processed/` splits and records parent checksums.
4. An evaluation script that creates `derived/` metrics/figures from processed data.
5. A manifest generated alongside each artifact, plus a short `README` note describing runtime and expected file sizes.

Planned synthetic sources by topic:

| Topic | Planned raw source | Planned reference/ground truth | External data |
|---|---|---|---|
| T8 | ODE trajectories with controlled correlated noise and irregular sampling | Known ODE coefficients/support and exact forecasts | None required |
| T6 | Small-system Lindblad trajectories and parameter-conditioned propagators | Exact/high-accuracy Lindblad references | None required |
| T5 | 1D double-well eigenpairs/eigenfunctions across parameter grids | Finite-difference reference with `N=2400` gate | None required |
| T1 | 2D CEM synthetic measurements with phantom/mismatch parameters | Converged CEM forward solves and homogeneous-tank checks | Optional KTC23 external check only |
| T3 | Small Hamiltonian trajectories with partial observation, correlated noise, and irregular sampling | Analytical or high-accuracy symplectic references | None required |

## 10. Current Status

- **Generated data:** none.
- **External data downloaded:** none.
- **Checksums recorded:** none (no data files).
- **License decision:** pending user choice; see root `README.md` §License and citation status.
- **KTC23 verification date:** 2026-12-23, metadata checked only; no files downloaded.
