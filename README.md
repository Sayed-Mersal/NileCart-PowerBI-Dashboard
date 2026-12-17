# NileCart — E-Commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard analyzing six months of e-commerce data for **NileCart**, an Egyptian online store. The project answers six business questions about products, sales timing, customers, payment methods, order outcomes, and the purchase funnel.

![NileCart Dashboard](dashboard.png)

## Business questions

1. Which products and categories generate the most and least revenue?
2. How does revenue move month by month, and which weekday performs best?
3. Which governorates and age groups drive sales?
4. Which payment methods do customers prefer?
5. How do completed, returned, and cancelled orders compare, and where does traffic come from?
6. Where do visitors drop out of the purchase funnel?

## Data

| Table | Rows | Notes |
|---|---:|---|
| Orders | 1,043 | 1 Jan – 30 Jun 2026 |
| Customers | 1,500 | After deduplication |
| Products | 26 | |
| Sessions | 12,000 | Web traffic and funnel steps |

## Data cleaning (Power Query)

- Unified city names that appeared with different casing and trailing spaces (for example `Cairo`, `Cairo `, `CAIRO`) using Trim and Capitalize Each Word, resulting in 11 governorates.
- Removed 12 duplicate customer records (1,512 → 1,500).
- Filled missing Gender and AgeGroup values with `Unknown` instead of dropping rows.
- Fixed date parsing: order dates were day-first text (`13/01/2026`), which Power BI initially read as month-first and errored from row 45. Converting with the English (United Kingdom) locale parsed all dates correctly.

## Definitions

- **Revenue counts completed orders only.** Returned and cancelled orders are excluded from revenue, average order value, and product/category rankings. A status slicer still allows viewing all statuses.
- **Return rate** = returned orders ÷ all orders.
- **Conversion rate** = completed orders ÷ sessions.

## Key findings

- Total completed revenue: **830,093** from **889** completed orders; average order value **933.74**.
- Return rate **10.64%** (111 of 1,043 orders); conversion rate **7.41%** (889 of 12,000 sessions).
- Best month: **April 2026** with 191,074 revenue and 181 completed orders. January was the weakest full month at 93,310 and 101 orders.
- Top product: **Smart Watch** (75,905). Weakest: **Phone Case** (8,160).
- Top category: **Fashion** (259,092), ahead of Electronics.
- Top governorate: **Cairo** (298,196), followed by Alexandria (146,480) and Giza (134,284).
- Cash on Delivery is the most used payment method among completed orders, ahead of Credit Card, Wallet, and InstaPay.
- **Funnel:** 12,000 sessions → 10,180 viewed a product → 3,627 added to cart → 2,727 reached shipping → 1,284 reached payment → 975 purchased. The biggest drop is between viewing a product and adding to cart: **64.4%** of product viewers never add anything, which points to product-page pricing, trust, or call-to-action issues rather than checkout friction.

## Dashboard features

- Five KPI cards: Total Revenue, Completed Orders, Average Order Value, Return Rate, Conversion Rate.
- Slicers for Month, Governorate (City), Category, Payment Method, and Order Status.
- Charts for top/bottom products, revenue by category, monthly and daily revenue, revenue by weekday, governorate, and age group, orders by payment method and status, sessions by traffic source, and the purchase funnel.
- DAX measures for revenue, completed orders, average order value, return rate, conversion rate, and funnel steps.
- A Calendar table drives the month slicer and time analysis.

## Tools

Power BI Desktop · Power Query · DAX · Excel

## Author

**Sayed Mersal** — Junior Data Engineer & Data Analyst, Giza, Egypt.
LinkedIn: https://www.linkedin.com/in/sayedmersal · GitHub: https://github.com/Sayed-Mersal
