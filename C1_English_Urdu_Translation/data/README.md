# Data — OPUS-100 English–Urdu (machine translation)

Source: Hugging Face dataset `Helsinki-NLP/opus-100`, config `en-ur`
https://huggingface.co/datasets/Helsinki-NLP/opus-100

Citation: B. Zhang, P. Williams, I. Titov and R. Sennrich, "Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation", Proc. ACL 2020, pp. 1628–1639, doi:10.18653/v1/2020.acl-main.148.

Licence: the Hugging Face metadata lists `license: unknown` and the dataset card's "Licensing Information" section is empty ("More Information Needed"); no licence is stated in the sources checked. Used here for coursework only.

Content: 753,913 training, 2,000 validation and 2,000 test sentence pairs (`translation: {"en": ..., "ur": ...}`).

The notebook downloads the data automatically on the first run:

```python
from datasets import load_dataset
ds = load_dataset("Helsinki-NLP/opus-100", "en-ur", cache_dir="data/hf_datasets")
```

Pretrained Model 2 (`Helsinki-NLP/opus-mt-en-ur`, https://huggingface.co/Helsinki-NLP/opus-mt-en-ur) is downloaded by the notebook into `data/hf_models`.

Files the notebook writes into this folder (all git-ignored):

| File | Content |
|---|---|
| `hf_datasets/`, `hf_models/` | Hugging Face caches (dataset, MarianMT weights and model card) |
| `train50k.en.txt`, `train50k.ur.txt` | the cleaned 50k training subset (input for SentencePiece) |
| `spm_en.model`, `spm_ur.model` (+ `.vocab`) | SentencePiece BPE tokenisers (8k pieces, training data only) |
| `checkpoints/m1_drop{0.3,0.5}_best.pt` | Model 1 weights with the lowest validation loss, one per dropout value |
| `m1_drop{0.3,0.5}_history.json` | per-epoch train/validation loss, epoch times, training time |
| `outputs/*.json` | cached test translations (Model 1 greedy / beam 4, Model 2) with decoding time, and the validation scores used to choose the beam length penalty |

Delete these files to force the notebook to retrain and re-decode from scratch.
