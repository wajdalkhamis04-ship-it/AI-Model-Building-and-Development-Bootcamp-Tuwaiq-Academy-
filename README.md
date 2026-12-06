# Customer Order Returns — Classification

Predicting whether an e-commerce order will be **returned** or delivered, using order details and customer-profile data.

## Problem statement
Returned orders are costly. Given the information available when an order is completed, can we flag the orders most likely to be returned? Binary classification: `is_returned` (1 = Returned, 0 = Delivered). Only ~9% of orders are returned, so the classes are imbalanced.

## Datasets
Both files are in `data/` and are joined on `customer_id`.

| File | Rows | Description |
|---|---|---|
| `customer_transactions_challenge.csv` | 4,887 | One row per order: date, channel, category, quantity, subtotal, discount, shipping, refund, status, payment method, promo code |
| `customer_profiles_challenge.csv` | 420 | One row per customer: signup date, city, loyalty tier, age, household size, income, preferred channel, support tickets, app sessions, marketing opt-in |

## Project workflow
1. **Data cleaning:** duplicate orders, 27 spellings of 7 categories, 3 date formats, impossible ages/household sizes, negative quantities, extreme order values, missing values. Cancelled orders excluded.
2. **EDA:** class balance, order value by category, return rate by category and channel, correlations.
3. **Feature engineering:** month, weekday, weekend flag, promo flag, discount %, free-shipping flag, customer tenure, income per person.
4. **Preprocessing:** median imputation + scaling for numeric features, "Unknown" imputation + one-hot encoding for categorical features, all inside a scikit-learn `Pipeline` (no leakage).
5. **Models:** Logistic Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVC, Naive Bayes, each tuned with `GridSearchCV` (5-fold stratified, ROC-AUC).
6. **Decision threshold** tuned for F1 on out-of-fold training predictions (the test set is never used for this).
7. **Evaluation:** Accuracy, Precision, Recall, F1, Confusion Matrix, ROC-AUC on a held-out 20% test set.

`refund_amount_sar` and `order_status` are **not** used as features because they reveal the target.

## Results (test set)

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| **Random Forest** | 0.113 | 0.566 | 0.188 | **0.590** |
| Gradient Boosting | 0.110 | 0.325 | 0.164 | 0.580 |
| Decision Tree | 0.112 | 0.711 | 0.193 | 0.579 |
| Logistic Regression | 0.093 | 1.000 | 0.171 | 0.558 |
| SVC | 0.093 | 0.651 | 0.162 | 0.524 |
| KNN | 0.092 | 0.530 | 0.157 | 0.522 |
| Naive Bayes | 0.102 | 0.843 | 0.182 | 0.519 |

Always predicting "Delivered" already gives ~91% accuracy, so accuracy is not a useful metric here (see the notebook for full accuracy and confusion matrices).

## Best model
**Random Forest** has the highest ROC-AUC (on both cross-validation and the test set). It captures non-linear interactions and tolerates noisy features, while linear/probabilistic models stay near random and distance-based models struggle with the many one-hot columns.

## Conclusion
Returns are only **weakly predictable** from these two files (ROC-AUC ≈ 0.59 vs 0.50 for random guessing), so the model should not be used to automate decisions. Richer data (product-level details, delivery time, return reasons, a customer's past return history) would help most.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook customer-returns-classification.ipynb
```

## Repository structure
```
├── customer-returns-classification.ipynb
├── data/                 # the two CSV files
├── requirements.txt
└── README.md
```

## Tools
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn.

