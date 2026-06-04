# 🛒 Algerian E-Commerce Sales Analysis (2023–2024)

A full data analysis project on a simulated Algerian e-commerce dataset (2,000 orders),
covering data cleaning, SQL analysis, and an interactive Power BI dashboard.

---

## 📊 Dashboard Preview

### Page 1 — Revenue & Orders Overview
![Dashboard Page 1](screenshots/dashboard_page1.png)

### Page 2 — Trends & Order Status
![Dashboard Page 2](screenshots/dashboard_page2.png)

---

## 📈 Key Visuals

### Revenue by Wilaya
![Revenue by Wilaya](screenshots/chart_revenue_wilaya.png)

### Orders by Category
![Orders by Category](screenshots/chart_orders_category.png)

### Revenue Trend by Month
![Revenue Trend](screenshots/chart_revenue_trend.png)

### Order Status Breakdown
![Order Status](screenshots/chart_order_status.png)

---

## 🔍 Key Findings

- **Alger** generates the highest revenue, followed by **Oran** and **Constantine** — reflecting Algeria's population distribution
- **Electronics** is the most ordered category at **21.61%** of all orders
- Revenue in **2024 is more stable** than 2023 — less volatility month to month, suggesting business maturity
- **Cash on Delivery** is the dominant payment method, typical for the Algerian market
- Only **8.65%** of orders were cancelled or returned — a healthy rate for e-commerce

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Excel + Power Query | Data cleaning & transformation |
| PostgreSQL | Data storage & SQL analysis |
| Python (pandas, sqlalchemy) | Loading data into PostgreSQL |
| Power BI | Interactive dashboard |
| Jupyter Notebook (VS Code) | SQL queries & exploration |
| Git + GitHub | Version control |

---

## 📁 Project Structure

```
├── screenshots/                    # Dashboard & chart exports
│   ├── dashboard_page1.png
│   ├── dashboard_page2.png
│   ├── chart_revenue_wilaya.png
│   ├── chart_orders_category.png
│   ├── chart_revenue_trend.png
│   └── chart_order_status.png
├── algerian_ecommerce_raw.xlsx     # Raw + cleaned dataset (Power Query)
├── algerian_ecommerce_analysis.ipynb  # SQL queries via Python
├── ecommerce.pbix                  # Power BI dashboard file
└── README.md
```

---

## 🗄️ Dataset

- **Rows:** 2,000 orders (cleaned to 1,896 after removing dirty data)
- **Period:** January 2023 – December 2024
- **Columns:** order_id, order_date, customer_id, customer_name, gender, wilaya, category, product_name, quantity, unit_price, discount_%, total_price, payment_method, order_status, revenue_after_discount
- **Wilayas covered:** 20 Algerian wilayas
- **Categories:** Electronics, Clothing, Home & Kitchen, Sports, Books, Beauty, Food & Grocery, Toys

---

## 🧹 Data Cleaning (Power Query)

Issues found and fixed in the raw dataset:

| Issue | Action Taken |
|---|---|
| Null `customer_id` | Removed rows |
| Null `unit_price` | Removed rows |
| Null `wilaya` | Replaced with "Unknown" |
| Null `category` | Replaced with "Unknown" |
| Negative `total_price` | Converted to absolute value |
| `order_date` as text | Changed to Date type |
| Added `revenue_after_discount` | Calculated column: unit_price × quantity × (1 - discount/100) |

---

## 🔎 SQL Analysis

Five business questions answered using PostgreSQL:

```sql
-- 1. Which wilaya generates the most revenue?
SELECT wilaya, SUM(revenue_after_discount)
FROM orders_raw_cleaned
GROUP BY wilaya
ORDER BY SUM(revenue_after_discount) DESC;

-- 2. Which product category has the most orders?
SELECT category, COUNT(*) AS number_orders
FROM orders_raw_cleaned
GROUP BY category
ORDER BY number_orders DESC;

-- 3. Monthly revenue trend across 2023–2024
SELECT DATE_TRUNC('month', order_date) AS date, SUM(revenue_after_discount)
FROM orders_raw_cleaned
GROUP BY date
ORDER BY date;

-- 4. Most used payment method
SELECT payment_method, COUNT(quantity)
FROM orders_raw_cleaned
GROUP BY payment_method
ORDER BY COUNT(quantity) DESC;

-- 5. Percentage of cancelled or returned orders
SELECT ((SELECT COUNT(*) FROM orders_raw_cleaned
         WHERE order_status IN ('Cancelled', 'Returned')) * 100.0)
       / (SELECT COUNT(*) FROM orders_raw_cleaned) AS percentage;
```

---

## ▶️ How to Run

1. Open `algerian_ecommerce_raw.xlsx` — cleaned data is in the `orders_raw_cleaned` sheet
2. Create a PostgreSQL database named `e_commerce`
3. Run `algerian_ecommerce_analysis.ipynb` to load data into PostgreSQL
4. Open `ecommerce.pbix` in Power BI Desktop and refresh the connection

---

## 👤 Author

**Amara Sami Anis**
M.Sc. Information Systems & Software Engineering
University of Bouira, Algeria
[GitHub](https://github.com/AmaraSami)
