# AI-Based Intrusion Detection: Reproducibility Package

This package contains the researcher's CICIDS2017 and UNSW-NB15 Colab notebooks.

## Contents

- `notebooks/CICIDS2017_experiments_clean.ipynb` — CICIDS2017 audit and model experiments (72 code/markdown cells in source).
- `notebooks/UNSW_NB15_experiments_clean.ipynb` — UNSW-NB15 audit and final official-test experiments.
- `requirements.txt` — broad dependencies only; not an exact environment lock.
- `.gitignore` — excludes datasets, outputs, credentials and large files.

## Obtain the datasets

- CICIDS2017: put the original MachineLearningCVE CSV files in `data/CICIDS2017/MachineLearningCSV/` or edit `data_folder` in the first notebook cell.
- UNSW-NB15: put `UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv` in the notebook working directory, or change the read paths in its first loading cell.

The CICIDS2017 notebook saves intermediate files under `data_folder.parent/experimentXX/`. The portable input path has **not been tested end-to-end**. The UNSW notebook expects the official CSV files in its working directory; upload them through the Colab Files panel or supply local files.
