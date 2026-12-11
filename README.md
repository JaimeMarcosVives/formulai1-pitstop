# FORMULAI1! – Optimal Pit Stop Prediction

ML group project (SA04, Zuyd University of Applied Sciences). We predict the optimal pit stop lap (pit stop window) for an F1 driver using historical lap times, circuit characteristics and past pit stop data.

## Team

Jaime, César, María and Matias.

There are no fixed roles: everyone works on every part of the project (data preparation, EDA, modelling, evaluation and coordination). Within each notebook the work is split into sections, and each section is marked with the name of the member who did it, e.g. `## 3. Exploratory data analysis  *(César)*`.

## Assessment (PI6 rubric)

Deliverable: a **portfolio** with the prototype, the report (extended abstract: problem statement, approach, realization, conclusion, as per the template) and a poster (as per the template). The portfolio must be complete enough to verify everything claimed in the extended abstract.

> ⚠️ A complete **technology and contribution statement** is mandatory. Without it the grade is **0**.

Grade = weighted average of these aspects (each scored 0 / 4 / 6 / 8 / 10):

| Aspect | Weight | What is assessed |
|---|---|---|
| Individual assignment | 4 | Quality of each member's individual assignment |
| Planning and organisation | 2 | Context, project objective and weekly tasks; reasonable, actionable steps, documented in the project overview |
| Data preparation | 4 | Research (incl. the specialisation topic), method choices, implementation and results of the data preparation |
| Modelling | 4 | Research, method choices, implementation and results of the modelling |
| Evaluation | 4 | Research, method choices, implementation and results of the evaluation |
| Report | 2 | All steps documented and grounded, showing the chain of evidence within the portfolio |

To score 8 a part must be *complete, aligned with the project goal and well substantiated*; 10 means it also *exceeds the requirements*. In practice: every choice in the notebooks needs a Markdown cell explaining **why** (with sources where possible), not only what.

## Data

Kaggle – [Formula 1 World Championship (1950 – 2020)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020) (Ergast data).

The original CSV files are in `DATASET/` and are never modified. Missing values are written as `\N`, so read them with `pd.read_csv(path, na_values="\\N")`. Cleaned data goes to `DATASET/processed/`.

## Structure

```
formulai1-pitstop/
├── CODE/              notebooks and code
├── DATASET/           original CSV files (read-only)
│   └── processed/     cleaned datasets (created by the notebooks)
├── CLAUDE.md          shared context for Claude sessions (project, rubric, conventions)
├── GUIA_EQUIPO.md     team workflow guide (Spanish)
├── README.md
└── requirements.txt
```

## Notebooks (run in this order)

1. `01-DataUnderstanding.ipynb` – explore the data
2. `02-DataCleaning.ipynb` – cleaning and outlier detection
3. `03-TargetBaseline.ipynb` – target variable, data split and baseline model
4. `04-Models.ipynb` – machine learning models
5. `05-ComparisonFineTuning.ipynb` – fine-tuning and model comparison
6. `app.py` – prototype application with the best model

## Setup

Requirements: **Python 3.11 or higher** (check with `python --version`).

**Windows**

```
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**Mac / Linux**

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open the folder in VS Code and select the `.venv` kernel (Select Kernel → Python Environments → .venv).

Full step-by-step guide and team workflow (in Spanish): [GUIA_EQUIPO.md](GUIA_EQUIPO.md)
