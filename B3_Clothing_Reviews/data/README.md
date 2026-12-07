# Data — Women's E-Commerce Clothing Reviews

Source: Kaggle, `nicapotato/womens-ecommerce-clothing-reviews`
https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews

- Title on Kaggle: "Women's E-Commerce Clothing Reviews" (23,486 reviews x 10 variables; uploaded by nicapotato, version 1, last updated 2018-02-03).
- Licence (as shown in Kaggle's dataset metadata, checked 2026-12-07): **CC0: Public Domain**.
- Origin according to the dataset page: real, anonymised commercial data from a women's clothing e-commerce retailer; company names in the reviews were replaced by "retailer".
- Citation: nicapotato, "Women's E-Commerce Clothing Reviews," Kaggle dataset, 2018. https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews

The notebook downloads the data automatically with `kagglehub` (public dataset, no API token needed), keeps the kagglehub cache in `data/kagglehub_cache/` and copies the CSV to `data/womens_clothing_reviews.csv`. Nothing in this folder except this README is committed.

```python
import kagglehub
path = kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")
# file: "Womens Clothing E-Commerce Reviews.csv"
```
