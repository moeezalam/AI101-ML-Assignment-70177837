# Data — Breast Cancer Wisconsin (Diagnostic)

Source: UCI Machine Learning Repository, dataset id 17 (W. Wolberg, O. Mangasarian, N. Street, W. Street; donated 31 Oct 1995), DOI 10.24432/C5DW2B.
https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

Licence (as shown on the UCI page): Creative Commons Attribution 4.0 International (CC BY 4.0).

Citation shown on the UCI page: Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). Breast Cancer Wisconsin (Diagnostic) [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B

569 samples, 30 real-valued features (mean, standard error and "worst" of 10 cell-nucleus measurements), plus `ID` and `Diagnosis` (M = malignant, 212; B = benign, 357). No missing values.

The notebook downloads the data automatically with `ucimlrepo` and caches it as `data/wdbc.csv` (not committed):

```python
from ucimlrepo import fetch_ucirepo
wdbc = fetch_ucirepo(id=17)
```

The same data ships with scikit-learn (`sklearn.datasets.load_breast_cancer`, target 0 = malignant); the notebook checks that both copies are identical and then uses malignant = 1 as the positive class.
