# Homework 3 — Survival Analysis (Telecom Churn)

This repository contains a complete survival analysis workflow in Python for a telecom churn dataset using **Accelerated Failure Time (AFT)** models from `lifelines`.

## Project structure

```
homework3-survival-analysis/
├── survival_analysis.ipynb
├── requirements.txt
├── README.md
└── data/
    └── telecom_churn.csv
```

## Setup

Create and activate a virtual environment (recommended), then install dependencies:

```bash
pip install -r requirements.txt
```

## Run

Start Jupyter and open the notebook:

```bash
jupyter notebook
```

Then open `survival_analysis.ipynb` and run all cells top-to-bottom.

## Summary of findings

The best-fitting model was **LogNormal AFT** (lowest AIC: 2966.44, C-index: 0.786).

Significant churn predictors:
- **Reduce churn risk**: older age, longer address stability, E-service / Plus / Total service plans
- **Increase churn risk**: internet subscription, unmarried status, voice subscription

Customer CLV was computed as predicted remaining tenure × $50/month revenue.  
Average CLV: **$6,880** | Median CLV: **$2,873**  
11 customers are at risk of churning within 12 months, representing **$1,925 in CLV at risk**.  
Suggested annual retention budget: **$385** (20% of CLV at risk).

Key recommendation: target internet-only and unmarried subscribers with retention offers,  
and upsell Basic service customers to richer plans.