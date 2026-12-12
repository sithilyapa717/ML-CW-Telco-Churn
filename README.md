# Telco Customer Churn Prediction

CM2604 Machine Learning – Coursework Part 1

## What is this?

A telecom company wants to know which customers are about to leave (**churn**), so it can try to keep them.

This project uses machine learning to predict that. It tries three models:

- K-Nearest Neighbours (KNN)
- Logistic Regression
- Random Forest

Each model is tested twice: with default settings, and after tuning.

## The data

- IBM Telco Customer Churn dataset (in the `data` folder)
- 7,043 customers, 21 columns
- 26.5% of the customers left, so there are far more "stayed" than "left"

## Files

| File / folder | What it is |
|---|---|
| `teleco_churn.ipynb` | All the code |
| `data/` | The dataset |
| `figures/` | Charts and result tables made by the notebook |
| `requirements.txt` | The libraries you need |

## How to run it

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook teleco_churn.ipynb
```

Then click **Run → Run All Cells**. It takes about 2 minutes.

## What I did

1. Cleaned the data
2. Explored it with charts to see who leaves
3. Split it into 80% training and 20% testing
4. Trained the three models, then tuned them
5. Compared them on the test data

## Results

| Model | Recall | F1 | ROC-AUC |
|---|---|---|---|
| KNN (tuned) | 0.588 | 0.590 | 0.832 |
| Logistic Regression (tuned) | 0.786 | 0.617 | 0.841 |
| **Random Forest (tuned)** | **0.794** | **0.633** | **0.845** |

**Best model: tuned Random Forest.** It found 297 of the 374 customers who left in the test data.

Recall matters most here, because missing a customer who is about to leave costs more than contacting one who would have stayed. The full results for all six models are in `figures/results_all_models.csv`.

![Model comparison](figures/05_model_comparison.png)

## Main findings

Customers are most likely to leave if they:

- are on a month-to-month contract
- joined recently
- have fiber optic internet
- have no online security or tech support
- pay by electronic check
