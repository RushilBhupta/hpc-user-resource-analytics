# HPC User Behavior & Resource Analytics

**Rushil Bhupta | M.S. Statistics (Analytics), University of Illinois Urbana-Champaign | STAT 427, May 2026**

An individual contribution to the Illinois Campus Cluster usage analysis group project. I used Python to explore user-level submission behavior, resource allocation patterns, concentration and inequality, and exploratory heavy-user classification in SLURM accounting data.

## Reported findings

| Metric | Recorded result |
| --- | ---: |
| Initial log rows | 6,123,161 |
| Distinct known users (initial data) | 1,125 |
| Top-decile users' share of submissions | **93.66%** |
| Submission-count Gini coefficient | **0.9451** |
| Historical Random Forest ROC-AUC (held-out users) | 0.8257 |
| Historical Random Forest accuracy | 0.8577 |
| Majority-class accuracy baseline (same test set) | 0.9004 |
| Heavy-user recall / F1 | 0.32 / 0.31 |

The top-decile share and Gini are computed over the known-user records after dropping invalid submission timestamps. The concentration metrics demonstrate how strongly job counts were concentrated among a small fraction of users. A row represents an accounting record, not necessarily a unique SLURM job.

![Reported job contribution and classification metrics](reported_results.png)

## My analysis

- Aggregated submission behavior by user and account using pandas.
- Examined time-of-day submission patterns and CPU allocation size categories.
- Implemented top-decile share, usage segmentation, Lorenz curves and Gini coefficients.
- Explored Random Forest classification using CPU, GPU, runtime and account-level features; assessed held-out performance with ROC-AUC, confusion matrix and minority precision/recall.
- Added a GPU-excluded sensitivity model and data-quality checks in the portfolio version.

## Data, scope and privacy

Source: A course-provided, processed extract of 2025 SLURM accounting logs from the Illinois Campus Cluster. The original prepared file is not included, and access to it is not assumed. The raw logs, identifiers, account labels, saved notebook outputs, and full group report are not distributed.

The notebook defaults to a reproducible **synthetic example**. Its results are not actual cluster results. A researcher with authorized access to the prepared data can use the documented schema and path. Only aggregate numerical outputs and anonymous charts are produced.

## Limitations

- The historical literal GPU parser extracts requested counts, not actual utilization or GPU-hours. Implausibly large parsed values were visible in the original notebook; the GPU concentration and total-use claims have therefore been omitted from this portfolio. A second original Gini calculation used only a subset of GPU users. The corrected method requires a defensible maximum request before real-data GPU concentration is calculated.
- The historical model classifies users based on features from the same observed period. Removing the job-count target-defining feature does not eliminate possible leakage through aggregate features. It does not establish future predictive performance.
- The historical model's accuracy was below the all-majority baseline, despite useful ranking signal in ROC-AUC. Heavy-user recall was modest. Further temporal validation, calibration, and assessment of precision/recall would be necessary before operational use.
- Account allocations are not necessarily departmental allocations, nor are summed CPU allocations CPU-hours.
- The aggregate values above are from the submitted notebook's recorded outputs. They have not been independently recomputed on the original data. The reorganized notebook was smoke-tested only on synthetic data.

## Reproduction

```bash
python -m pip install -r requirements.txt
jupyter notebook user_resource_analysis.ipynb
```

To use a locally authorized CSV, set `CLUSTER_CSV` before launching Jupyter. Required input columns: `User`, `Account`, `JobID`, `AllocCPUS`, `ReqTRES`, `ElapsedRaw`, `Submit`. For real GPU concentration only, optionally set `MAX_VALID_GPU_REQUEST` to a domain-validated cap. Do not commit raw data or generated user-level outputs.

## Attribution

The original STAT 427 group project was by Rushil Bhupta, Jiachen Cong, Vladislav Fedorov, Rishab Sakalkale, and Yanlin Wang. This repository represents Rushil's own user behavior and resource inequality analysis, including his heavy-user classifier; it does not claim ownership of the team's independent queue, efficiency, or waiting-time modeling work.
