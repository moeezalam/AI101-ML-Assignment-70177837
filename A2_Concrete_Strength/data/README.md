# Data — Concrete Compressive Strength

Source: UCI Machine Learning Repository, dataset id 165 (I.-C. Yeh, 1998), licence CC BY 4.0.
https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

The notebook downloads the data automatically with `ucimlrepo` and caches it as `data/concrete.csv` (not committed):

```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
```
