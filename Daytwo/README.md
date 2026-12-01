# Week 12 Class 2 EDA

## Questions
- Univariate 1: How is `bmi` distributed? What is its typical value and spread?
- Univariate 2: How does `target` (disease progression) vary?
- Bivariate 1: Does `bmi` appear associated with `target`?
- Bivariate 2: How does `bp` relate to `target`?

## Dataset
Source: scikit-learn diabetes (`load_diabetes`), public educational research data, predictors already standardised. 442 records, 10 predictors + target. File: `03_DATA/diabetes_PUBLIC_unmodified.csv` - unmodified. No causal or clinical interpretation.

## Findings with evidence
1. **bmi is centred near 0 and roughly symmetric.** Evidence: Univariate summary mean ~0, median ~ -0.004, histogram centred near 0. Interpretation: Most values cluster near the average because predictors were standardised.
2. **bmi is positively associated with target.** Evidence: Scatterplot of `bmi` vs `target` slopes upward, Pearson r = 0.59. Interpretation: Higher bmi tends to go with higher target in this sample. Association, not causation.
3. **bp is also positively associated with target, but weaker than bmi.** Evidence: Scatterplot of `bp` vs `target` slopes upward, Pearson r = 0.44, lower than 0.59 for bmi. Interpretation: Higher bp tends to go with higher target, but with more spread and a weaker relationship.

## Limitations
1. **Association is not causation.** This is observational, historical data. We cannot say bmi or bp causes target to rise.
2. **Limited and preprocessed data - not for medical use.** Only 442 anonymised records, predictors already standardised with no original units, no population details. Results describe this dataset only and must not be used for health advice or generalisation.

## How to run
`python -m pip install -r requirements.txt` and open notebook in VS Code/Jupyter; use kernel from the project environment. Open `student_eda_STARTER.ipynb` and click Run All.