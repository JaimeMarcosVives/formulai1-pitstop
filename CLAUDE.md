# CLAUDE.md – context for Claude sessions in this repo

Shared by the whole team (Jaime, César, María, Matias). Each member uses Claude on their own machine; this file gives every session the same context. Members usually talk to Claude in Spanish; code, notebooks and the report are in English.

## Project

FORMULAI1! – SA04 Machine Learning group project (Zuyd University of Applied Sciences). Goal: predict the optimal pit stop lap (pit stop window) for an F1 driver from historical lap times, circuit characteristics and past pit stops. Data: Kaggle / Ergast F1 dataset in `DATASET/` (see README). Only the 2011–2024 seasons are used for the model (Pirelli era with comparable pit strategies).

## How the project is graded (PI6 rubric)

Deliverable: portfolio = prototype (`app.py`) + report (extended abstract: problem statement, approach, realization, conclusion) + poster, both per the course templates. The portfolio must let a reader verify every claim in the extended abstract.

- **A technology and contribution statement is mandatory: if missing, the grade is 0.** Keep track of who did what (section names in notebooks, commits from each member's own account).
- Weighted aspects, each 0/4/6/8/10:
  - Individual assignment – weight 4
  - Planning and organisation – weight 2 (context, objective, weekly tasks, actionable steps in the project overview)
  - Data preparation – weight 4 (research incl. specialisation topic, method choices, implementation, results)
  - Modelling – weight 4 (research, method choices, implementation, results)
  - Evaluation – weight 4 (research, method choices, implementation, results)
  - Report – weight 2 (all steps documented and grounded, chain of evidence)
- 8 = complete, aligned with the project goal and **well substantiated**; 10 = also exceeds the requirements.

What this means when helping:
- Every analysis/model step needs a Markdown cell explaining **why** that method was chosen (alternatives considered, sources if possible) and what the result means for the project goal. Code without substantiation scores low.
- Keep the chain of evidence: results in the report must be reproducible from the notebooks.
- Tie every step back to the goal (predicting the pit stop window).

## Conventions

- Notebooks live in `CODE/`, numbered in order (see README). Personal experiments go in `CODE/pruebas_<name>.ipynb`.
- No fixed roles: work is split by notebook sections, each marked with the author, e.g. `## 3. Exploratory data analysis  *(César)*`. Do not edit another member's section unless asked.
- Original CSVs in `DATASET/` are read-only. Read with `pd.read_csv("../DATASET/x.csv", na_values="\\N")`. Cleaned data goes to `DATASET/processed/`.
- Clear notebook outputs before committing. Small, descriptive commits. Workflow details: `GUIA_EQUIPO.md` (Spanish).
- Python ≥ 3.11, dependencies pinned in `requirements.txt`, local `.venv` (not committed).
