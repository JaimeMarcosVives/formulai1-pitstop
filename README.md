# FORMULAI1! – Optimal Pit Stop Prediction

ML group project (SA04, Zuyd University of Applied Sciences). We predict the optimal pit stop lap (pit stop window) for an F1 driver using historical lap times, circuit characteristics and past pit stop data.

## Team

| Member | Main role |
|---|---|
| All | Project coordination and evaluation (shared) |
| Jaime | Data engineer – data selection, pipeline, data quality and cleaning |
| César | Data analyst – EDA, visualisations and specialisation topic |
| María | ML engineer – modelling, test design and hyperparameter tuning |

## Data

Kaggle – [Formula 1 World Championship (1950 – 2020)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020) (Ergast data).

The original CSV files are in `DATASET/` and are never modified. Missing values are written as `\N`, so read them with `pd.read_csv(path, na_values="\\N")`. Cleaned data goes to `DATASET/processed/`.

## Structure

```
formulai1-pitstop/
├── CODE/              notebooks and code
├── DATASET/           original CSV files (read-only)
│   └── processed/     cleaned datasets (created by the notebooks)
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
