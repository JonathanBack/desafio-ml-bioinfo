# Protein Sequence Classification

Binary classification of protein (amino acid) sequences using numerical features extracted via [MathFeature](https://github.com/Bonidia/MathFeature) and gradient boosting ensembles.

**Task:** Kaggle-style binary classification (Positive = 1, Negative = 0) of 3,880 training and 970 test protein sequences.

**Best result:** 86.0% accuracy (CV), 94.0% ROC-AUC via Voting Ensemble of LightGBM, XGBoost, and CatBoost.

## Pipeline

```
data/raw/*.fa  →  preprocessing  →  feature_extraction  →  concatenate  →  complete_analysis
```

Sequentially run the notebooks in `notebooks/`:

| Notebook | Purpose |
|----------|---------|
| `preprocessing.ipynb` | Sequence counting, length statistics, redundancy check |
| `feature_extraction.ipynb` | Extract AAC (20), DPC (400), CNC (80), and Shannon Entropy (2) → 502 features |
| `concatenate.ipynb` | Merge individual feature CSVs into unified train/test datasets |
| `complete_analysis.ipynb` | EDA, baseline modeling, Optuna tuning, ensemble, submission |

## Features

| Feature Type | Count | Description |
|-------------|-------|-------------|
| AAC | 20 | Frequency of each of the 20 amino acids |
| DPC | 400 | Frequency of consecutive amino acid pairs (20×20) |
| CNC | 80 | Complex networks-based graph descriptors (k=3) |
| Shannon Entropy | 2 | Sequence randomness / complexity |

## Results

| Model | Accuracy (CV) | ROC-AUC | F1-Score |
|-------|--------------|---------|----------|
| **Voting Ensemble (Top 3)** | **86.0%** | **94.0%** | **85.8%** |
| LightGBM | 85.3% | 93.4% | 85.2% |
| XGBoost | 85.1% | 93.1% | 84.9% |
| Random Forest | 84.7% | 93.2% | 84.3% |
| CatBoost | 85.1% | 93.1% | 84.9% |
| MLP (sklearn) | 83.0% | 91.8% | 82.8% |
| Keras DNN | 78.9% | — | — |

Validation: 5-fold stratified cross-validation. Metric: accuracy (Kaggle standard).

## Setup

### Prerequisites

- Python 3.11+
- [MathFeature](https://github.com/Bonidia/MathFeature.git) (clone into repo root)

```bash
git clone https://github.com/Bonidia/MathFeature.git
```

### Option A: conda

```bash
conda env create -f environment.yml
conda activate desafio-ml-bioinfo
```

### Option B: uv

```bash
uv venv .venv
source .venv/bin/activate
uv sync
```

## Reproducing

1. Place FASTA files in `data/raw/`:
   - `Neg_train_fasta.fa` — Negative training sequences
   - `Pos_train_fasta.fa` — Positive training sequences
   - `seqs_test.fa` — Test sequences
2. Run notebooks in order: `preprocessing` → `feature_extraction` → `concatenate` → `complete_analysis`
3. Submission: `results/submission.csv` (format: `ID,TARGET`)

## Project Structure

```
├── data/
│   ├── raw/              # FASTA input files
│   └── processed/        # Extracted feature CSVs
├── notebooks/            # Jupyter notebooks (pipeline order)
├── results/              # Submission file and evaluation figures
├── MathFeature/          # External feature extraction library
├── environment.yml       # Conda environment
├── pyproject.toml        # uv / pip project metadata
└── README.md
```

## Tech Stack

Python 3.11, scikit-learn, LightGBM, XGBoost, CatBoost, Optuna, TensorFlow/Keras, MathFeature, Biopython, pandas, numpy, matplotlib, seaborn.

## License

MIT
