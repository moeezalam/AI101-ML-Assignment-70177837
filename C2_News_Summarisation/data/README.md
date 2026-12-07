# Data — XSum (Extreme Summarisation, BBC news)

Source: Hugging Face dataset `EdinburghNLP/xsum`
https://huggingface.co/datasets/EdinburghNLP/xsum

Original dataset: S. Narayan, S. B. Cohen and M. Lapata, "Don't Give Me the Details, Just the Summary! Topic-Aware Convolutional Neural Networks for Extreme Summarization", EMNLP 2018.
226,711 BBC articles, each with a one-sentence summary; official splits 204,045 / 11,332 / 11,334 (train / validation / test). Columns: `document`, `summary`, `id`.

**Licence:** the Hugging Face dataset card lists the licence as `unknown` (its "Licensing Information" section is empty). The articles are BBC content; they are used here for coursework only.

The notebook downloads the three official parquet files automatically with `huggingface_hub` (public, no token needed) if they are missing:

```python
from huggingface_hub import hf_hub_download
hf_hub_download('EdinburghNLP/xsum', 'data/train-00000-of-00001.parquet', repo_type='dataset', local_dir='data/xsum')
# same for validation-00000-of-00001.parquet and test-00000-of-00001.parquet
```

Files the notebook writes into this folder (all git-ignored):

| File | Content |
|---|---|
| `xsum/data/{train,validation,test}-00000-of-00001.parquet` | the official XSum splits (about 330 MB) |
| `cache/m1_best.pt`, `cache/m1_history.json` | Model 1 (GRU + attention) best-validation-loss weights and per-epoch losses / training time |
| `cache/t5_small_xsum/`, `cache/t5_history.json` | fine-tuned t5-small (weights + tokenizer) and its loss history / training time |
| `cache/preds_*.json` | generated summaries of Model 1 and Model 2 for the validation and test subsets (and the shorter-input runs) |
| `cache/hallucination_sheet.txt` | the 20 test articles + Model 2 summaries used for the hallucination check |

Delete `cache/` to retrain both models and regenerate every summary from scratch.
