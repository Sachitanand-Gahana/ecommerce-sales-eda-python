# Retail E-Commerce Sales & Delivery EDA

Exploratory Data Analysis (EDA) on **113,270 records** and **21 columns** of retail e-commerce order data using **Python**, **Pandas**, **Matplotlib**, and **Seaborn**.

## Key Findings
- **Category & Segment:** *Office Supplies* leads in total sales and profit, while the *Consumer* segment drives roughly **52%** of total sales.
- **Monthly Trend:** Sales reach a peak around **October 2022** followed by a sharp drop in late 2022 (`2022-11` and `2022-12`).
- **Discount Correlation:** `order_item_discount` shows a moderate positive correlation with `sales_per_order` (`0.51`), but a weak correlation with `profit_per_order` (`0.09`).
- **Delivery & Cancellations:** *Late delivery* is the most frequent status (**62,051 orders**), and *Shipping canceled* (**4,896 orders**) shows **993,350.10** in booked sales with order-level profit ranging from **-1,222.27** to **1,477.00**.

## Recommendations
- Prioritize stock and fulfillment reliability for *Office Supplies* and *Consumer* demand.
- Audit late deliveries (`62,051` orders) and investigate the late-2022 sales dip (`2022-10` to `2022-12`).
- Separate booked vs. realized revenue/profit for *Shipping canceled* orders so cancelled revenue is not overstated.
