# Agents.md — desafio-ml-bioinfo

## Project
Binary classification of protein sequences (amino acids) using MathFeature-extracted features (AAC, DPC, Entropy, CNC → 502 features). Kaggle-style submission: `results/submission.csv` with `ID,TARGET`.

## Environment & Dependencies
- **Python 3.11+** (see `.python-version`)
- **Package manager: `uv` or `conda`**. Both supported — see `environment.yml` and `pyproject.toml`.
  - conda: `conda env create -f environment.yml`
  - uv: `uv venv .venv && uv sync`
- **MathFeature** is an external dependency cloned from https://github.com/Bonidia/MathFeature.git — it is **not** installed via pip; must be cloned into repo root. Listed in `.gitignore`.

## Workflow (all in Jupyter notebooks)
```
notebooks/
├── preprocessing.ipynb        # count_sequences.py via MathFeature
├── feature_extraction.ipynb   # AAC, DPC, CNC, Entropy via MathFeature scripts
├── concatenate.ipynb          # merges feature CSVs into train/test combined
└── complete_analysis.ipynb    # EDA → feature selection → modeling → ensemble → submission
```
Run notebooks in that order. `complete_analysis.ipynb` is the most comprehensive (EDA + modeling + Optuna tuning + ensemble).

## Key Paths
- Raw data: `data/raw/{Neg,Pos}_train_fasta.fa`, `seqs_test.fa` (FASTA format, **`.fa` extension, not `.txt`**)
- Processed features: `data/processed/{train,test}/*_processed_*.csv`
- Combined features: `data/processed/train_combined_features.csv`, `test_combined_features.csv` (gitignored)
- Submission: `results/submission.csv`
- MathFeature scripts: `MathFeature/methods/ExtractionTechniques-Protein.py`, `MathFeature/methods/EntropyClass.py`

## Important Constraints
- **No test framework** configured. No linting, typechecking, or CI.
- Feature CSVs and combined data are in `.gitignore`; must be regenerated if missing.
- `.venv/`, `MathFeature/`, and `catboost_info/` are gitignored.
- All paths in notebooks are now **relative** — portable across machines.

## Notes
- Submission format: CSV with header `ID,TARGET`, one row per test sequence.
- Random seed used: `42` (in `complete_analysis.ipynb`).
- Old abandoned notebooks (`02_feature_engineering`, `03_modelagem`) have been deleted — only the 4 canonical pipeline notebooks remain.
