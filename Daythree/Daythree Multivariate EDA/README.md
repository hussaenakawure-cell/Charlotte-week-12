# Class 3 Independent Lab - Multivariate EDA: Wine Dataset

## Purpose
Investigate relationships in the scikit-learn Wine dataset using at least three variables, correlations, group comparisons and a confounding check. No causal claims are made.

## Source
Bundled unmodified Wine measurements from scikit-learn (`sklearn.datasets.load_wine`), 178 rows, 13 chemical features + `class_label` (0, 1, 2).

## How to reproduce
1. Create venv: `python -m venv .venv`
2. Activate it and install: `pip install pandas scikit-learn matplotlib seaborn jupyter`
3. Open `Class3_Multivariate_Lab_STARTER.ipynb` in VS Code
4. Select `.venv` as kernel
5. Click **Run All**

## Key Findings
1. Flavanoids is the strongest predictor: correlation with class_label = -0.85. Mean flavanoids: Class 0 = 2.98, Class 1 = 2.08, Class 2 = 0.78.
2. Proline also separates classes: correlation = -0.63. Mean proline: Class 0 = 1115.7, Class 1 = 519.5, Class 2 = 629.9.
3. Alcohol does NOT separate well: correlation = -0.33. Mean alcohol: 13.74 (Class 0), 12.28 (Class 1), 13.15 (Class 2).

## Limitations
1. Only 178 rows from one wine dataset, so results may not generalise to other wines or regions.
2. Correlation is not causation - flavanoids are associated with class, but we cannot say they cause the class.

## Next Question
If I build a classifier using only flavanoids and proline, how accurately can it predict wine class, and would adding od280/od315 (-0.79 correlation) improve it?