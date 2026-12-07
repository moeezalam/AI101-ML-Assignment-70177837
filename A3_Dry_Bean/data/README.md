# Data — Dry Bean Dataset

Source: UCI Machine Learning Repository, dataset id 602, "Dry Bean" (donated 2020-09-13), DOI 10.24432/C50S4B.
https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

Licence (as shown on the UCI page): CC BY 4.0 (Creative Commons Attribution 4.0 International).

Citation (introductory paper, from the UCI page / `ucimlrepo` metadata):
M. Koklu and I. A. Ozkan, "Multiclass classification of dry beans using computer vision and machine learning techniques,"
Computers and Electronics in Agriculture, vol. 174, art. 105507, 2020, doi: 10.1016/j.compag.2020.105507.

Contents: 13,611 beans x 16 numeric shape features (12 dimensions, 4 shape factors) + `Class` (7 varieties). No missing values.

The notebook downloads the data automatically with `ucimlrepo` and caches it as `data/dry_bean.csv` (not committed):

```python
from ucimlrepo import fetch_ucirepo
bean = fetch_ucirepo(id=602)
```
