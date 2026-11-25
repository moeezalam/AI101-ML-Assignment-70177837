# AI-101 ML Assignment — Three Data Modalities

| Field | Value |
|---|---|
| Name | [Name] |
| Roll No. | [RollNo] |
| Section | [Section] |

## Graded tasks

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A | A2 — Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [report](A2_Concrete_Strength/report/) |
| B | B1 — Fake Job Postings | _in progress_ | |
| C | C3 — Image Captioning | _in progress_ | |

Bonus tasks: none.

## How to run

```bash
python -m venv .venv            # Python 3.11
.venv\Scripts\activate          # Windows (source .venv/bin/activate on Linux/macOS)
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace A2_Concrete_Strength/A2_notebook.ipynb
```

Datasets are not committed; see each task's `data/README.md`.
