# Part 1: Data Audit, EDA & Business Understanding

D2C Customer Churn Capstone — 20 Marks

## Overview

This repository contains the full data audit, exploratory analysis, churn-risk hypotheses, and a business memo for a D2C personal-care brand's customer churn problem. All analysis is grounded in the provided dataset snapshot dated 2025-09-30.

## Repository Structure

```
part1/
├── eda_audit.ipynb          # Full EDA notebook — load, audit, analyse, hypothesize
├── data_quality_report.md   # Data quality issues and treatment recommendations
├── business_memo.md         # Business-facing memo with actionable findings
├── requirements.txt         # Python dependencies
├── data/                    # Place all 7 CSV files here (see Data Setup below)
└── charts/                  # Auto-generated chart outputs from the notebook
```

## Data Setup

Download the dataset from the Google Drive link provided in the assignment and place all CSV files inside the `data/` folder:

```
data/
├── customers.csv
├── orders.csv
├── support_tickets.csv
├── web_events_snapshot.csv
├── churn_labels.csv
├── rfm_modeling_snapshot.csv
└── intervention_history.csv
```

## Setup & Run

```bash
pip install -r requirements.txt
jupyter notebook eda_audit.ipynb
```

Run all cells top to bottom. Charts will be saved to the `charts/` folder automatically.

## Key Findings

- **47% overall churn rate** across 2,400 customers
- Customers inactive for 180+ days churn at **91%** — recency is the single strongest signal
- Customers with zero web sessions in the last 30 days churn at **66%**
- **57.8% of customers** are not enrolled in the loyalty program
- 12 duplicate-flagged order records and 1,872 post-snapshot orders identified — both excluded from feature computation

## Churn-Risk Hypotheses

| # | Hypothesis | Evidence |
|---|-----------|----------|
| H1 | High recency → higher churn | Churn rate jumps from 12% (0-30d) to 91% (180d+) |
| H2 | Zero sessions in 30d → higher churn | 66% churn vs 45% for active users |
| H3 | No loyalty enrollment → higher churn | Non-enrolled churn at 48% vs 45% enrolled |
| H4 | High return rate → higher churn | Customers returning 50%+ of orders churn more |
| H5 | Negative ticket sentiment → higher churn | Negative-sentiment customers show elevated churn |
