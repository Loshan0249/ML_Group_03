# E-Commerce Delivery Delay & Customer Churn Predictor
CCS4340 Machine Learning, Group 03

## Members
| Name | Index number | Model |
|---|---|---|
| Ravishka Rathnayaka | CIT-24-01-0251 | Regularised Logistic Regression (linear) |
| Loshan Mihisara | CIT-24-01-0249 | Random Forest (baseline) and XGBoost (tuned) |
| Lasindu Dilshan | CIT-24-01-0488 | Multilayer Perceptron (neural network) |

## Problem statement
Late deliveries cause bad reviews, and unhappy customers often do not buy again. We predict which orders are likely to arrive late and which customers are likely to be dissatisfied, so sellers and logistics teams can act early.

**Category:** Supervised learning

## Dataset
- Name: Brazilian E-Commerce Public Dataset by Olist
- Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
- Licence: CC BY-NC-SA 4.0
- Size: about 100,000 orders (2016-2018), 9 CSV files

## The step beyond
- **Reframe:** the data has no churn label and most customers buy only once, so churn risk is defined as a review score of 1-2. The predicted delay probability is an input to this model.
- **Enrich:** seller-to-customer distance from geolocation data, plus leakage-free features (estimated delivery days, approval hours, freight-to-price ratio, product volume, historical seller delay rate).

**Why:** it links delivery performance to the risk of losing a customer.

## Setup
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
Download the data as described in [data/README.md](data/README.md).

## Run the demo
```bash
streamlit run app/app.py
```
The demo is not built yet.

## Results
Metrics: precision, recall, F1, ROC-AUC, PR-AUC and confusion matrix. Results will be added after training.
