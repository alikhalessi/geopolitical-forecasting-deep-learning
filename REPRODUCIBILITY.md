# Reproducibility status

**Status: documentation-only portfolio artifact; independent reproduction not yet possible.** Inventory inspected on 14–15 December 2026. No experiments were rerun as part of this documentation review.

| Artifact | Availability |
| --- | --- |
| Research method | [docs/methodology.md](docs/methodology.md) |
| Presentation | [slides/final_presentation.pdf](slides/final_presentation.pdf) (file presence verified, contents not reviewed in this audit) |
| Dependencies | [requirements.txt](requirements.txt), versions not pinned |
| Data sample | data/sample/ contains only .gitkeep |
| Training, features, models, evaluation, ingestion | src/ subdirectories contain only .gitkeep |
| Notebooks | notebooks/ contains only .gitkeep |
| Figures, tables, numeric metrics | results/ subdirectories contain only .gitkeep |

## Required before claiming reproducibility

- Recover the original code/notebooks and exact source revision from the authorized research environment.
- Document data selection, GDELT source/version, proxy construction, split dates and leakage checks.
- Recover the exact Python, PyTorch, CUDA and Puhti job configuration; record seeds and commands.
- Export de-identified, permission-cleared samples and exact evaluation tables or a deterministic reconstruction procedure.
- Document model hyperparameters, evaluation metrics and baseline definitions.
- Run a small end-to-end reproduction and record observed outputs and failures.

## Interpretation

The reported GRU-versus-MLP result is exploratory. The model family, feature representation and dataset scale change together. A factorial or ablation design would be required to isolate their effects. The target is an engineered proxy, not verified real-world conflict intensity.

Do not publish raw HPC data, credentials, personal data or material without rights review. The existing license is not changed by this documentation update.
