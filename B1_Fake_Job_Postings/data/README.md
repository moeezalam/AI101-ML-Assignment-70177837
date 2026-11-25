# Data — Real or Fake Job Posting Prediction (EMSCAD)

Source: Kaggle, `shivamb/real-or-fake-fake-jobposting-prediction`
https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

Original corpus: Employment Scam Aegean Dataset (EMSCAD), University of the Aegean.

The notebook downloads the data automatically with `kagglehub` (public dataset, no API token needed) and copies `fake_job_postings.csv` into this folder (not committed):

```python
import kagglehub
path = kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")
```
