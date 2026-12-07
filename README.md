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

## Bonus tasks (all nine attempted)

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A — Numerical | A1 — Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177837_A1_Report.pdf](A1_Breast_Cancer/report/70177837_A1_Report.pdf) |
| A — Numerical | A3 — Dry Bean Variety Recognition | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70177837_A3_Report.pdf](A3_Dry_Bean/report/70177837_A3_Report.pdf) |
| B — Numerical + Text | B2 — Wine Review Scores | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70177837_B2_Report.pdf](B2_Wine_Reviews/report/70177837_B2_Report.pdf) |
| B — Numerical + Text | B3 — Clothing Review Ratings | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177837_B3_Report.pdf](B3_Clothing_Reviews/report/70177837_B3_Report.pdf) |
| C — Sequence-to-Sequence | C1 — English→Urdu Translation | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177837_C1_Report.pdf](C1_English_Urdu_Translation/report/70177837_C1_Report.pdf) |
| C — Sequence-to-Sequence | C2 — News Summarisation (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177837_C2_Report.pdf](C2_News_Summarisation/report/70177837_C2_Report.pdf) |

All 9 tasks: A1, A2, A3, B1, B2, B3, C1, C2, C3. The graded tasks are A2, B1 and C3; the other six count towards the bonus. LaTeX sources of the reports are in each task's `report/source/` folder. AI use is disclosed in [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and at the end of every report.

## Repository layout

```
AI101-ML-Assignment-70177837/
|-- README.md, AI_DISCLOSURE.md, requirements.txt, .gitignore
|-- <TaskID>_<Name>/   <TaskID>_notebook.ipynb, figures/, report/ (PDF + source/), data/README.md
```

## How to run

Python 3.11.

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows (source .venv/bin/activate on Linux/macOS)
pip install -r requirements.txt
# C1, C2 and C3 train on a GPU: install the CUDA build of PyTorch, e.g.
# pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
jupyter nbconvert --to notebook --execute --inplace A2_Concrete_Strength/A2_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace B1_Fake_Job_Postings/B1_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace C3_Image_Captioning/C3_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace A1_Breast_Cancer/A1_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace A3_Dry_Bean/A3_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace B2_Wine_Reviews/B2_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace B3_Clothing_Reviews/B3_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace C1_English_Urdu_Translation/C1_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace C2_News_Summarisation/C2_notebook.ipynb
```

Datasets are not committed. Each notebook downloads its data on first run (UCI datasets with `ucimlrepo` or scikit-learn, Kaggle datasets with `kagglehub` without a token, Hugging Face datasets with `datasets`); see each task's `data/README.md`. Random seeds are fixed and printed at the top of every notebook. Saved runs used the laptop CPU and an RTX 3060 Laptop GPU (6 GB).
