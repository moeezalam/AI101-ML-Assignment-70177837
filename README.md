# AI-101 ML Assignment — Three Data Modalities

| Field | Value |
|---|---|
| Name | [Name] |
| Roll No. | [RollNo] |
| Section | [Section] |

## Graded tasks

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A | A2 — Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [A2 report (PDF)](A2_Concrete_Strength/report/A2_Report.pdf) |
| B | B1 — Fake Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [B1 report (PDF)](B1_Fake_Job_Postings/report/B1_Report.pdf) |
| C | C3 — Image Captioning | _in progress_ | |

Bonus tasks: none.

## How to run

```bash
python -m venv .venv            # Python 3.11
.venv\Scripts\activate          # Windows (source .venv/bin/activate on Linux/macOS)
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace A2_Concrete_Strength/A2_notebook.ipynb
jupyter nbconvert --to notebook --execute --inplace B1_Fake_Job_Postings/B1_notebook.ipynb
```

Datasets are not committed; see each task's `data/README.md`.
