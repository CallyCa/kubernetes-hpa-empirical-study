# Horizontal Pod Autoscaler Configuration and Maintenance Study

This repository contains the data and Jupyter notebooks used to study how Kubernetes Horizontal Pod Autoscaler (HPA) manifests are configured and maintained in public GitHub repositories.

The reproducible analysis uses a frozen corpus with a reference timestamp of **2026-04-24 14:10:15 UTC**. The final file-level dataset contains 9,764 HPA-containing files from 7,013 repositories and 16,506 metric definitions. The search stage reached 12,741 candidate repositories.

The package includes the HPA Feature Richness Score (HFRS), five configuration archetypes, six configuration smells (S1–S6), maintenance analyses, sensitivity subsets, and the timestamp-validated Phase 6 co-evolution sample.

**Archived artifact:** <https://doi.org/10.5281/zenodo.21422468>

## Repository structure

| Path | Description |
| --- | --- |
| `1_mine_hpa_empirical_study.ipynb` | Documents the mining pipeline and, in frozen mode, rebuilds the corrected derived datasets without querying GitHub. |
| `notebook2/2_1_classify_hpa.ipynb` | API-version, temporal, and field-adoption analyses. |
| `notebook2/2_2_classify_hpa.ipynb` | Metric types, targets, combinations, and behavior-policy analyses. |
| `notebook2/2_3_classify_hpa.ipynb` | Corrected HFRS, richness classes, archetypes, bootstrap intervals, and YAML recomputation check. |
| `notebook2/2_4_classify_hpa.ipynb` | Repository-level and behavior-policy analyses. |
| `notebook2/2_5_classify_hpa.ipynb` | Additional hypotheses, metric ordering, and feature-model evidence. |
| `notebook3/3_1_msr_repository_analysis.ipynb` | Repository maintenance, toy-project heuristic, HFRS, and temporal analyses. |
| `notebook3/3_2_msr_repository_analysis.ipynb` | Reported inferential tests, sensitivity subsets, S1–S6 configuration smells, and Phase 6 analyses. |
| `data/` | Frozen inputs, corrected derived CSV files, validation artifacts, and generated figures. |
| `data.zip` | Downloadable archive containing the same versioned files stored in `data/`. |
| `repos_history.zip` | Preserved manifest-history archive used by the analyses that inspect earlier file versions. |
| `provenance/` | Notebook 1 from the preserved April 24, 2026 execution, including its original outputs. |
| `requirements.txt` | Python dependencies required by the notebooks. |

The older files under `minimal-notebooks/` are retained from the `main` branch for historical reference. They are not part of the validated execution sequence described below.

## Frozen datasets

| File | Rows | Purpose |
| --- | ---: | --- |
| `phase3_latest.csv` | 9,795 | Accepted HPA documents found in 9,770 physical files. |
| `phase3_file_commits_latest.csv` | 9,770 | Valid file-specific last-commit date for every validated HPA path. |
| `phase4_latest.csv` | 16,506 | One row per extracted metric definition. |
| `hpa_repo_aggregated.csv` | 12,741 | Candidate-repository metadata and repository-level HPA maintenance fields. |
| `hpa_hfrs.csv` | 9,764 | Compact corrected HFRS view. |
| `hpa_hfrs_full.csv` | 9,764 | Corrected HFRS components, classes, archetypes, maintenance fields, and toy-project indicators. |
| `hfrs_correction_audit.csv` | 55 | Files whose HFRS changed after the AR2 or API-compatible behavior corrections. |
| `phase6_commit_timeline_raw_169.csv` | 8,926 | Raw audit timeline associated with 169 repository names. |
| `phase6_commit_timeline_final.csv` | 6,654 | Timestamp-valid timeline covering 130 repositories: 50 Active, 50 Outdated, and 30 In-between. |
| `phase6_coevolution_raw_169.csv` | 241 | Raw co-evolution records preserved for audit. |
| `phase6_coevolution_final.csv` | 173 | Valid HPA-to-repository commit pairs from 116 repositories. |

The six validated HPA files that do not appear in Phase 4 contain unresolved placeholders or malformed metric structures. They do not provide usable metric-level records.

## Methodological decisions implemented in the notebooks

- The analytical unit for file-level results is the physical YAML file identified by owner, project, and path. Seventeen files contain more than one HPA document and are aggregated at file level.
- All 9,770 validated HPA paths have a file-specific last-commit date. `pushed_at` was not substituted for a missing file date.
- HFRS AR2 requires `maxReplicas` to be a finite integer. Thirty-eight retained textual placeholders no longer receive the AR2 point.
- Control Richness is counted only for `autoscaling/v2beta2` and `autoscaling/v2`. Raw behavior blocks under unsupported APIs remain available for S5.
- The five archetypes are `Minimal legacy`, `Basic v2-family migration`, `Dual-resource`, `Behavior-aware`, and `Signal-rich`.
- The final configuration-smell catalogue contains only S1–S6. Preliminary R7 and R8 combinations are not included in results or figures.
- The final reported pairwise inferential tests are two-sided. Mann–Whitney comparisons use a consistently signed rank-biserial correlation.
- The archetype intervals use a file-level nonparametric bootstrap with 10,000 resamples, seed 42, and percentile limits at 2.5% and 97.5%.
- The final sensitivity table contains exactly six scenarios: all data, Active repositories, HPA file age at most two years, at least one star, at least ten stars, and file commit year 2024 or later.

## Installation

Python 3.9 or later is recommended.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

No GPU, Kubernetes cluster, or container runtime is required.

## Reproducing the frozen analysis

Open Jupyter from the repository root:

```bash
python -m jupyter lab
```

Run the notebooks in this order:

```text
1_mine_hpa_usage.ipynb
notebook2/2_1_classify_hpa.ipynb
notebook2/2_2_classify_hpa.ipynb
notebook2/2_3_classify_hpa.ipynb
notebook2/2_4_classify_hpa.ipynb
notebook2/2_5_classify_hpa.ipynb
notebook3/3_1_msr_repository_analysis.ipynb
notebook3/3_2_msr_repository_analysis.ipynb
```

Notebook 1 reads the execution mode from the environment. With
`HPA_RUN_LIVE_COLLECTION` unset, it defaults to frozen reproduction:

```python
RUN_LIVE_COLLECTION = (
    os.environ.get("HPA_RUN_LIVE_COLLECTION", "0").strip().lower()
    in {"1", "true", "yes"}
)
```

In this mode, it reads the frozen CSV files, uses the fixed April 2026 reference timestamp, validates Phase 6, and regenerates only the corrected derived outputs. It does not require a GitHub token and does not refresh repository metadata. Collection cells print a short message indicating that live collection was skipped. The complete April 24 outputs remain in `provenance/1_mine_hpa_usage_executed_2026-04-24.ipynb`.

Notebooks 2 and 3 read the root `data/` directory even when the notebook itself is opened from `notebook2/` or `notebook3/`. Their bootstrap cells verify the SHA-256 hashes of `hpa_repo_aggregated.csv`, `hpa_hfrs.csv`, and `hpa_hfrs_full.csv`. If a downloaded `data.zip` contains the earlier HFRS files, execution stops with an instruction to run Notebook 1 first.

On the `methodology-corrections` branch, the bootstrap cells download missing archives from:

```text
https://raw.githubusercontent.com/CallyCa/kubernetes-hpa-empirical-study/methodology-corrections/data.zip
https://raw.githubusercontent.com/CallyCa/kubernetes-hpa-empirical-study/methodology-corrections/repos_history.zip
```

The default branch can be overridden without editing the notebooks:

```bash
export HPA_DATA_BRANCH="another-branch"
```

Figures are written to:

```text
data/figures/notebook2/
data/figures/notebook3/
```

## Starting a new live collection

A new GitHub collection is intentionally separate from reproduction of the frozen results. Start Jupyter with both live-collection variables only when the goal is to construct a new corpus:

```bash
export HPA_RUN_LIVE_COLLECTION=1
export HPA_LIVE_DATA_DIR="data-live-YYYY-MM-DD"
python -m jupyter lab
```

Live collection requires a read-only GitHub token in a root `.env` file:

```text
GITHUB_TOKEN="github_pat_xxxxxxxxxxxxxxxxxxxxxxxx"
```

`HPA_LIVE_DATA_DIR` is required in live mode, and Notebook 1 rejects the frozen `data/` directory as its value. Repository metadata, file contents, search results, and activity timestamps can change, so every live run must be treated as a new dataset.

## Quick validation

Run Notebook 1 in its default frozen mode. Its validation cells must report:

```text
HPA files: 9764
Metric definitions: 16506
File dates: 9770
```

## Reproducibility scope

The frozen CSV files reproduce the reported analyses. Running the live collection later may produce different repository counts, metadata, commit dates, and maintenance classifications because GitHub changes over time.

The notebooks use English for Markdown explanations, plot labels, legends, and generated filenames. Generated plots follow the same Seaborn-based visual style.

## Ethical and legal notes

The study uses public GitHub metadata and configuration fields. The derived datasets retain repository names, file paths, commit dates, and parsed HPA fields required for traceability. They do not store credentials or commit-author identities.

Each source repository remains under its own license. Anyone redistributing original manifest content should review the corresponding repository license.

## Citation

```bibtex
@misc{rodrigues2026hpa,
  author    = {Rodrigues, Thiago Serafim and Ribeiro J{\'u}nior, Humberto F. and Mendon{\c{c}}a, Nabor das Chagas},
  title     = {Horizontal Pod Autoscaler Configuration and Maintenance Study},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.21422468},
  url       = {https://doi.org/10.5281/zenodo.21422468}
}
```
