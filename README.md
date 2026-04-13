# ARTI308 – Lab 7: Logistic Regression

## Overview

This lab covers **Logistic Regression** for binary classification applied to two datasets.

---

## Part 1: Titanic — Survival Prediction

**Dataset:** titanic_train.csv | **Rows:** 891 | **Target:** `Survived` (0/1)  
**Problem:** Predict whether a passenger survived the Titanic disaster

### Data Cleaning Steps
| Issue | Fix |
|---|---|
| Age: 177 missing (~20%) | Imputed by Pclass median (37 / 29 / 24) |
| Cabin: 687 missing (~77%) | Dropped entirely |
| Embarked: 2 missing | Dropped rows |
| Sex, Embarked | One-hot encoded (drop_first=True) |
| Name, Ticket | Dropped (no signal) |

### Results
| Metric | Deceased (0) | Survived (1) | Overall |
|--------|-------------|--------------|---------|
| Precision | 0.82 | 0.84 | 0.83 |
| Recall | 0.91 | 0.68 | 0.82 |
| F1-Score | 0.86 | 0.75 | 0.82 |
| **Accuracy** | — | — | **82.4%** |

---

## Part 2 (Assignment): Advertising — Ad Click Prediction

**Dataset:** advertising.csv | **Rows:** 1,000 | **Target:** `Clicked on Ad` (0/1)  
**Problem:** Predict whether a user will click on an advertisement

### Features Used
`Daily Time Spent on Site`, `Age`, `Area Income`, `Daily Internet Usage`, `Male`

### Key EDA Insights
- Two perfectly separated clusters in `Time on Site` vs `Internet Usage`
- Older users with low internet usage → more likely to click
- Younger power users → less likely to click ads

### Results
| Metric | No Click (0) | Clicked (1) | Overall |
|--------|-------------|-------------|---------|
| Precision | 0.96 | 0.98 | 0.97 |
| Recall | 0.98 | 0.96 | 0.97 |
| F1-Score | 0.97 | 0.97 | 0.97 |
| **Accuracy** | — | — | **96.67%** |

---

## Repository Contents

| File | Description |
|---|---|
| `README.md` | This summary |
| `titanic_train.csv` | Titanic training data |
| `titanic_test.csv` | Titanic test data |
| `advertising.csv` | Advertising dataset |
| `ARTI308_Lab7_Solved.ipynb` | Complete solved notebook (both parts) |
