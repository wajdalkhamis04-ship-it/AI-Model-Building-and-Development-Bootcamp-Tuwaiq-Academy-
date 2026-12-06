# Problem Statements and Dataset Description

Supervised Learning Assignment: Regression Project

## Regression project: Order Value Prediction

### Problem statement

Knowing how much an order is likely to be worth helps with revenue forecasting, inventory planning and identifying high-value customers. This project builds a model that predicts the **value of an order in SAR** from the basket (quantity, product category), the sales channel, payment and promo details, and the customer's profile. Six regression algorithms (Linear Regression, KNN, Decision Tree, Random Forest, Gradient Boosting and SVR) are tuned and compared using MAE, RMSE and R² to identify the best-performing model.

**Target:** `item_subtotal_sar`.

## Dataset description (the same for both projects)

The projects use two related datasets from the bootcamp, joined on `customer_id`.

### 1. customer\_transactions\_challenge.csv

4,887 rows, one per order.

| Column | Description |
| --- | --- |
| `transaction_id`, `customer_id` | Order and customer identifiers |
| `order_date` | Date of the order (mixed formats in the raw file) |
| `sales_channel` | App, Web or Store |
| `product_category` | Fashion, Grocery, Home, Electronics, Kids, Beauty or Sports |
| `quantity` | Number of units ordered |
| `item_subtotal_sar` | Value of the items in SAR |
| `discount_sar`, `shipping_fee_sar`, `refund_amount_sar` | Discount, shipping fee and refund amount in SAR |
| `order_status` | Delivered, Returned or Cancelled |
| `payment_method` | Card, Wallet, Buy Now Pay Later or Cash |
| `promo_code` | Promo used (WEEKEND, FREESHIP, SAVE15, WELCOME10, VIP20) or none |

### 2. customer\_profiles\_challenge.csv

420 rows, one per customer.

| Column | Description |
| --- | --- |
| `customer_id` | Customer identifier (join key) |
| `customer_since` | Date the customer joined |
| `city` | Riyadh, Jeddah, Dammam, Madinah, Abha or Tabuk |
| `loyalty_tier` | Bronze, Silver, Gold or Platinum |
| `age`, `household_size`, `annual_income_sar` | Demographic and income information |
| `preferred_channel` | App, Web or Store |
| `support_tickets_90d`, `app_sessions_30d` | Recent support and app engagement activity |
| `marketing_opt_in` | Whether the customer accepted marketing messages |

### Data quality notes

The raw files contain duplicate transaction IDs, inconsistent spellings (27 variants of 7 categories), three date formats, impossible ages and household sizes, negative quantities, extreme order values and missing values. All of these are handled in the cleaning step. After removing cancelled orders, invalid rows and outliers, about **4,500 completed orders** remain for modelling.
