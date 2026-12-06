# Order Value Prediction — Regression

Predicting the value of an e-commerce order (in SAR) from the basket, sales channel and customer-profile data.

## Problem statement
Can we estimate how much an order is worth from what is known about it? Regression with target `item_subtotal_sar`, useful for revenue forecasting and customer value analysis.

## Datasets
Both files are in `data/` and are joined on `customer_id`.

| File | Rows | Description |
|---|---|---|
| `customer_transactions_challenge.csv` | 4,887 | One row per order: date, channel, category, quantity, subtotal, discount, shipping, refund, status, payment method, promo code |
| `customer_profiles_challenge.csv` | 420 | One row per customer: signup date, city, loyalty tier, age, household size, income, preferred channel, support tickets, app sessions, marketing opt-in |

## Project workflow
1. **Data cleaning:** duplicate orders, 27 spellings of 7 categories, 3 date formats, impossible ages/household sizes, negative values, extreme order values (up to 22,000 SAR), missing values. Cancelled orders (value 0) excluded.
2. **EDA:** order value distribution, value by category, quantity vs value, correlations.
3. **Feature engineering:** month, weekday, weekend flag, promo flag, customer tenure, income per person.
4. **Preprocessing:** median imputation + scaling for numeric features, "Unknown" imputation + one-hot encoding for categorical features, target scaling for KNN/SVR, all inside a scikit-learn `Pipeline` (no leakage).
5. **Models:** Linear Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVR, each tuned with `GridSearchCV` (5-fold, R²).
6. **Evaluation:** MAE, RMSE and R² on a held-out 20% test set, plus actual-vs-predicted, residual and feature-importance plots.

`discount_sar`, `refund_amount_sar` and `unit_price` are **not** used as features because they are derived from, or follow, the order value.

## Results (test set)

| Model | MAE (SAR) | RMSE (SAR) | R² |
|---|---|---|---|
| **Random Forest** | 76.2 | 115.9 | **0.530** |
| Gradient Boosting | 76.1 | 116.2 | 0.528 |
| SVR | 83.4 | 123.4 | 0.468 |
| Decision Tree | 86.0 | 125.7 | 0.448 |
| Linear Regression | 87.3 | 129.0 | 0.418 |
| KNN | 102.5 | 150.6 | 0.207 |
| *Baseline (mean)* | *117.2* | *169.2* | *0.000* |

## Best model
**Random Forest** (Gradient Boosting is practically tied). Order value is multiplicative (quantity × a category-specific unit price), which tree ensembles learn automatically; Linear Regression cannot model that interaction and KNN is hurt by the many one-hot columns.

## Conclusion
The best models reduce the error by about 35% versus predicting the mean. Quantity and product category drive the prediction; customer-profile features add little. The remaining error is mostly price variation between products within a category, which is not in the data.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook order-value-regression.ipynb
```

## Repository structure
```
├── order-value-regression.ipynb
├── data/                 # the two CSV files
├── requirements.txt
└── README.md
```

## Tools
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn.

