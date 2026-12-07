# Data — Wine Reviews (WineEnthusiast)

Source: Kaggle, `zynicide/wine-reviews` (owner: zackthoutt), file `winemag-data-130k-v2.csv`
https://www.kaggle.com/datasets/zynicide/wine-reviews

Licence (as shown in the Kaggle dataset metadata, `licenseName`): **CC BY-NC-SA 4.0**.

Collection (from the dataset description): reviews scraped from WineEnthusiast (winemag.com) in June 2017 and re-scraped on 22 November 2017 (dataset version 4), adding the review title, taster name and taster Twitter handle.

Citation: zackthoutt (Kaggle user), "Wine Reviews," Kaggle dataset, version 4, 2017. https://www.kaggle.com/datasets/zynicide/wine-reviews

The notebook downloads the data automatically with `kagglehub` (public dataset, no API token needed) and copies `winemag-data-130k-v2.csv` into this folder (not committed):

```python
import kagglehub
path = kagglehub.dataset_download("zynicide/wine-reviews")
```
