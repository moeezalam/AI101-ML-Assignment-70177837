# AI-101 ML Assignment — Three Data Modalities

Introduction to Artificial Intelligence (AI-101), Fall 2026, The University of Lahore — instructor Dr. Muhammad Awais.

| Field | Value |
|---|---|
| Name | Moeez Alam |
| Roll No. | 70177837 |
| Section | BSRAI - B |

## Graded tasks (one per pool)

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A — Numerical | A2 — Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177837_A2_Report.pdf](A2_Concrete_Strength/report/70177837_A2_Report.pdf) |
| B — Numerical + Text | B1 — Fake Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177837_B1_Report.pdf](B1_Fake_Job_Postings/report/70177837_B1_Report.pdf) |
| C — Sequence-to-Sequence | C3 — Image Captioning (Flickr8k) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177837_C3_Report.pdf](C3_Image_Captioning/report/70177837_C3_Report.pdf) |

Bonus tasks: none. LaTeX sources of the reports are in each task's `report/source/` folder. AI use is disclosed in [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and at the end of every report.

## Repository layout

```
AI101-ML-Assignment-70177837/
|-- README.md, AI_DISCLOSURE.md, requirements.txt, .gitignore
|-- A2_Concrete_Strength/   A2_notebook.ipynb, figures/, report/, data/README.md
|-- B1_Fake_Job_Postings/   B1_notebook.ipynb, figures/, report/, data/README.md
`-- C3_Image_Captioning/    C3_notebook.ipynb, figures/, report/, data/README.md
```

## How to run

Python 3.11.

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows (source .venv/bin/activate on Linux/macOS)
pip install -r requirements.txt
# C3 trains on a GPU: install the CUDA build of PyTorch, e.g.
# pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
jupyter nbconvert --to notebook --execute --inplace A2_Concrete_Strength/A2_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace B1_Fake_Job_Postings/B1_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace C3_Image_Captioning/C3_notebook.ipynb
```

Datasets are not committed. Each notebook downloads its data on first run (A2 with `ucimlrepo`; B1 and C3 with `kagglehub`, no Kaggle token needed); see each task's `data/README.md`. Random seeds are fixed and printed at the top of every notebook. Saved runs used an RTX 3060 Laptop GPU (6 GB) for C3 and the laptop CPU for A2 and B1.
