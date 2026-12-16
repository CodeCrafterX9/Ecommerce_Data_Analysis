# Olist E-commerce Analysis: Sales, Customer Retention & Delivery Performance

An end-to-end product analytics case study on the Olist Brazilian e-commerce marketplace. I analysed revenue trends, customer retention and delivery performance, and quantified how late deliveries hurt customer satisfaction, then turned the findings into product recommendations.

![KPI summary](charts/01_kpi_summary.png)

## Business problem

Management wants to understand where revenue comes from, whether customers come back, and how delivery performance affects customer satisfaction.

**Questions answered**

| Area | Questions |
|---|---|
| Sales | Total revenue? Month-wise trend? Top 10 categories? Average order value? |
| Customers | Unique customers? Repeat-customer %? Which states order the most? Cohort retention? |
| Delivery | Average delivery time? How many orders are late? Do late orders get worse reviews? |
| Sellers | Top 10 sellers by revenue? Which sellers deliver late most often? |

## Dataset

[Olist Brazilian E-commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): ~100K orders placed between 2016 and 2018 across 9 relational tables (orders, order items, payments, reviews, customers, sellers, products, geolocation, category translation).

## Key metrics & definitions

| Metric | Definition |
|---|---|
| Revenue | `price + freight_value`; cancelled/unavailable orders excluded; booked on `order_approved_at` (all payments are prepaid) |
| AOV | Revenue / valid orders |
| Customer | `customer_unique_id` (`customer_id` is generated per order, so it can't identify repeat buyers) |
| Late order | Delivered after the estimated delivery date (delivered orders only) |
| Cohort | Customers grouped by month of first order; retention = % ordering again *n* months later |

Trend charts use full months only (Jan 2017 – Aug 2018) because 2016 and late 2018 are incomplete. Currency is Brazilian Real (R$).

## Key findings
1. Revenue grew 142% YoY (Jan–Aug 2018 vs Jan–Aug 2017). Peak month: May 2018 at R$1.2M.
2. Top 10 categories = 62% of revenue; #1 is 'health_beauty' (9.1%).
3. Top 3 states = 67% of orders → heavy geographic concentration (SP alone: 42%).
4. Only 3.0% of customers ordered more than once; avg month-1 cohort retention is 0.46%.
5. 8.1% of deliveries were late; late orders score 2.57★ vs 4.29★ on-time (gap 1.73).
6. Slowest region: AM at 26.4 days vs national average 12.6.
7. Top 10 sellers = 12.9% of revenue; 40 sellers (≥30 orders) have a late rate above 2× the platform average.
   
### Selected charts

| Revenue trend | Cohort retention |
|---|---|
| ![Revenue trend](charts/02_revenue_trend.png) | ![Cohort retention](charts/07_cohort_retention.png) |

| Late delivery vs reviews | Sellers |
|---|---|
| ![Late vs reviews](charts/09_late_vs_reviews.png) | ![Sellers](charts/10_sellers.png) |

## Tech stack

Python · pandas · DuckDB (SQL) · matplotlib · seaborn · Jupyter

## Repository structure

```
├── base_data/                    # raw Olist CSVs (not committed)
├── charts/                       # exported PNG charts
├── notebook.ipynb   # visual analysis & insights
├── cohort.ipynb                  # SQL/pandas analysis (metric calculations)
└── README.md
```

## Limitations
- Public dataset from 2016–2018. The late-delivery → review relationship is correlational, not causal.
- Retention is based on `customer_unique_id`, so customers who change identity count as new.
- Revenue excludes payment-gateway fees, post-delivery refunds and seller commissions.
