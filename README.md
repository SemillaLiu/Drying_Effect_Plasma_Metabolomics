# Drying_Effect_Plasma_Metabolomics
Code for the manuscript: Drying reshapes plasma metabolomics and biological interpretation (Figure 7 and Figures S7–S9).

Random forest, XGBoost, and logistic-regression classifiers predict whether a plasma
metabolite is **drying-labile** or **drying-tolerant** from 10 physicochemical descriptors
(MW, AtomCnt, FSP3, MR, VdWVol, SASA, pKaA, logS, logP, logD).

## Contents

| File | Description |
|---|---|
| `Code.ipynb` | Complete pipeline; reproduces every ML figure in figure order |
| `Dateset.csv` | Input data: 193 metabolites × 10 descriptors + class label |

## Data

`Dataset.csv` — one row per metabolite. `Label`: **0 = Drying-labile** (n = 121),
**1 = Drying-tolerant** (n = 72). Drying-labile is treated as the positive class in all
ROC/PR curves, SHAP analyses, and the drying-lability map.

## Reproducing the figures

```bash
conda create -n drying-ml python=3.10 numpy pandas scipy matplotlib scikit-learn -y
conda activate drying-ml
pip install shap xgboost jupyter
jupyter notebook ML_Figures_Final.ipynb   # Kernel -> Restart & Run All
```

All randomness is seeded (`random_state = 42`); a full run regenerates every figure and
metric deterministically. One stratified 70/30 train/test split is shared by all models.

| Notebook section | Figures |
|---|---|
| Fig. 7A–F | ROC and PR (RF vs LR), RF SHAP bar + beeswarm, SHAP dependence (logP), logD–logP drying-lability map |
| Fig. S7A–C | RF confusion matrix, 10-fold CV accuracy, learning curve |
| Fig. S8A–F | XGBoost confusion matrix, ROC, PR, 10-fold CV accuracy, SHAP bar + beeswarm |
| Fig. S9A–E | LR confusion matrix, ROC, PR, 10-fold CV accuracy, coefficients |

Tested with Python 3.10, numpy 2.2.5, pandas 2.3.3, scipy 1.15.3, matplotlib 3.10.8,
scikit-learn 1.7.2, shap 0.48.0, xgboost 3.2.0.

## Key results

| Model | AUROC | AP | Accuracy | 10-fold CV accuracy |
|---|---|---|---|---|
| Random forest | 0.918 | 0.947 | 0.897 | 0.865 ± 0.061 |
| XGBoost | 0.918 | 0.952 | 0.862 | 0.844 ± 0.069 |
| Logistic regression | 0.862 | 0.917 | 0.690 | 0.762 ± 0.079 |

