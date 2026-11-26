# Data — Flickr8k (image captioning)

Source: Kaggle, `adityajn105/flickr8k`
https://www.kaggle.com/datasets/adityajn105/flickr8k

Original dataset: M. Hodosh, P. Young and J. Hockenmaier, "Framing Image Description as a Ranking Task: Data, Models and Evaluation Metrics", JAIR 47, 2013.
8,091 JPEG photos (`Images/`) and `captions.txt` (40,455 rows: `image,caption`, five captions per image).

The notebook downloads the data automatically with `kagglehub` (public dataset, no API token needed). The images are read directly from the kagglehub cache and are **not** copied into this repository:

```python
import kagglehub
path = kagglehub.dataset_download("adityajn105/flickr8k")   # e.g. ~/.cache/kagglehub/datasets/adityajn105/flickr8k/versions/1
```

Files the notebook writes into this folder (all git-ignored):

| File | Content |
|---|---|
| `features_resnet50.npy`, `features_efficientnet_b0.npy` (+ `.json`) | cached frozen-CNN features of all 8,091 images and the extraction time |
| `checkpoints/<model>_epochXX.pt` | model weights after every training epoch |
| `checkpoints/<model>_best.pt`, `<model>_last.pt` | best-validation-loss weights; last epoch with optimiser state |
| `<model>_history.json` | per-epoch train/val loss and training time |

Delete these files to force the notebook to re-extract features and retrain from scratch.
