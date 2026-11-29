# PLP Assignment 4 — Student Performance EDA and Duka Board Report

This repository contains two analytics engagements: (1) a county education-office exploratory analysis of 1,200 synthetic student records and (2) a Duka Electronics H1 2026 board report based on 1,000 synthetic sales orders.

## Repository contents

- `generate_data.py` — supplied student generator (seed 55) and Week 3 Duka generator (seed 2026).
- `student_eda.ipynb` — Structure, Univariate, Bivariate, Multivariate and Hypotheses analysis.
- `board_report.ipynb` — board storyboard, chart code, makeover and report-generation workflow.
- `student_performance.csv`, `duka_sales.csv` — generated source datasets.
- `figures/` — EDA charts, board charts, makeover and dashboard preview images.
- `reports/duka_board_report.png` — one-page visual board report.
- `dashboard.md` — Looker Studio publication checklist and dashboard preview references.
- `requirements.txt` — Python dependencies.

## How to run

Use Python 3.10 or later. From this repository folder:

```bash
python -m pip install -r requirements.txt
python generate_data.py
jupyter notebook
```

Open `student_eda.ipynb` and `board_report.ipynb`. Run each notebook from top to bottom. Both notebooks expect the CSV files in the repository root and save charts into `figures/`.

## Five key student EDA insights

1. Mean student average score: **72.01/100**.
2. **99 learners (8.2%)** are below 60 and fall in the At Risk band.
3. Study hours and average score have a positive Pearson correlation of **0.704**.
4. Attendance rate and average score have a positive Pearson correlation of **0.359**.
5. **Nairobi** has the highest county At Risk share (**9.2%**). Private-school average scores are higher in this generated sample; this is an association, not a causal conclusion.

## One-page Duka board report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

## Board Summary (150 words)

Duka Electronics generated KES 71.79 million from 1,000 orders in the first half of 2026, selling 3,012 units. Nairobi led branches, contributing 36.4% of revenue, while laptops led products at KES 41.54 million. April delivered the strongest monthly revenue, at KES 13.52 million; June closed at KES 10.90 million. Online orders represented 32% of transactions and had an average order value close to in-store purchases. This suggests digital demand could grow without relying on smaller baskets. The board should protect laptop availability, investigate the June slowdown, and test targeted online campaigns. Branch managers outside Nairobi should identify product and channel opportunities. These figures describe synthetic data and do not explain profitability, stock availability, customer acquisition cost, or seasonality beyond six months. Before committing budget, management should validate margins, inventory constraints, and campaign performance using records. Track revenue, units, average order value, and gross margin, with clear owners for each action.

## Reproducibility and interpretation

Both datasets are synthetic and reproducible from fixed seeds. Student bands use the exact thresholds: At Risk below 60, Meeting from 60 to below 75, and Exceeding 75 or above. The Duka report analyses revenue, not profit. Review the limitations sections before using the results for real-world decisions.
