# E-Commerce Sales & Customer Analytics: Power BI

An end-to-end business intelligence project: raw CSVs → cleaned star-schema data model → DAX measures → an interactive multi-page Power BI report covering sales, profit, customers, marketing and operations of an e-commerce business.

> **Status:** Milestones 1 to 3 complete (dataset and questions, Power Query cleaning, star schema and date table). Next: DAX measure set 1.

---

## Roadmap

| Step | Milestone | Done when | Status |
|------|-----------|-----------|--------|
| C2·D19 | Kick off: pick a dataset with several related tables | Repo exists and the README lists the 5 business questions | ✅ Done  |
| C3·D3 | Power Query cleaning and dimension/fact split | Every table has named steps, correct data types and no errors | ✅ Done  |
| C3·D6 | Star schema, relationships and a date table | Model view shows one fact table, 3+ dimensions and clean relationships | ✅ Done |
| C3·D10 | DAX measure set 1 | Measures table with totals, ratios and a running total, using variables | ⬜ |
| C3·D15 | DAX set 2: time intelligence | YoY and period-to-date measures checked against hand-computed values | ⬜ |
| C3·D17 | Report pages: drill-through, tooltips, bookmarks | Three pages that answer the 5 business questions | ⬜ |
| C3·D20 | Row-level security and publish to Power BI Service | Two roles tested with View as; report published; screenshot saved | ⬜ |
| C4·D1 | Write the project README | Model diagram, measure definitions and report screenshots are in the repo | ⬜ |

---

## Dataset

- **Source:** Kaggle, *E-Commerce Sales Analytics Dataset* by Shair Khan: https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics
- **License:** CC0: Public Domain (free to copy, modify and redistribute, hence why the raw CSVs are committed to this repo)
- **Intended use (per the data card):** learning, portfolio work, research and analytics practice, not production decisions without validation
- **Period:** 2021-01-01 to 2025-12-31 (5 years)
- **Scale:** 138,116 orders · ~25,000 customers · 1,175 products

| File | Contents | Grain (verified in M2) |
|------|----------|----------------------|
| `customer__master.csv` | 11 columns: demographics, segment, location, `customer_acquisition_cost` | One row per customer |
| `product_catalog.csv` | 9 columns: category, sub-category, brand, supplier, unit price, cost, rating | One row per product |
| `order_items.csv` | 12 columns: quantity, price, discount, tax, shipping, net sales, cost, profit | One row per order line (397,569 rows over 138,116 orders; 87 order x product pairs repeat) |
| `ecommerce_sales_customer_analytics.csv` | 46 columns: order status, channel, payment, delivery, returns, reviews, marketing, loyalty, profit, CLV | One row per order (138,116 rows, 'order_id' unique) |
| `dataset_statistics.csv` | Single summary row published by the dataset author | Reference only |

### Reference totals (published by the dataset author)

| Metric | Value |
|--------|-------|
| Total transactions | 138,116 |
| Total revenue | 177,134,263.74 |
| Total profit | 76,146,395.76 |
| Average order value | 1,282.50 |
| Average rating | 3.68 |
| Return rate | 6.85% |
| Cancellation rate | 6.08% |

> The order-level file reproduces the published revenue (177,134,263.74) and profit (76,146,395.76) exactly. The line-level file ('order_items.csv') sums to about 8.6% more (net sales 192,398,877; profit 82,698,039; quantity 842,366 vs 775,555). See issue 10 below.

---

## Primary Business Questions
 
### 1. Profitability: where does the money actually come from?
**Which categories, sub-categories and brands generate the most profit, and where do discounts erode margin?**
- **Tables:** `Fact_OrderItems`, `Dim_Product`
- **Key columns:** `net_sales`, `product_cost`, `profit`, `discount_percentage`, `discount_amount`, category / sub-category / brand / supplier
- **Measures:** Net Sales, Profit, Profit Margin %, Avg Discount %, margin by discount band
 
### 2. Growth & seasonality: how is the business trending?
**How have sales, profit and order volume changed from 2021 to 2025, and which sales channels and regions are driving growth?**
- **Tables:** `Fact_OrderItems`, `Dim_Date`, `Dim_Customer`, `Dim_Order`
- **Key columns:** `order_date`, `sales_channel`, `region`, `net_sales`, `profit`
- **Measures:** Orders, Net Sales, AOV, YoY %, MoM %, YTD, rolling 12-month, channel and region share
 
### 3. Customer value & retention: who are the best customers?
**Who are the most valuable customers, and how well are they retained across segments and regions?**
- **Tables:** `Dim_Customer`, `Dim_Order`, `Fact_OrderItems`
- **Key columns:** `customer_segment`, `customer_type`, `is_repeat_customer`, `customer_order_count`, `customer_lifetime_value`, `customer_acquisition_cost`
- **Measures:** Active Customers, Repeat Rate, Orders per Customer, Avg CLV, Avg CAC, CLV:CAC ratio
 
### 4. Marketing & promotions: what is worth the spend?
**Which marketing channels, campaigns and coupons bring in profitable sales, and which just give away margin?**
- **Tables:** `Dim_Order`, `Fact_OrderItems`
- **Key columns:** `marketing_channel`, `campaign_name`, `coupon_code`, `discount_amount`, `loyalty_points_earned` / `redeemed`, `net_sales`, `profit`
- **Measures:** Sales and Profit by campaign, coupon usage rate, margin with vs without coupon, loyalty redemption rate
 
### 5. Operations & experience: where do things go wrong?
**Where do returns, cancellations and late deliveries concentrate, and how do they affect ratings and review sentiment?**
- **Tables:** `Dim_Order`, `Dim_Product`, `Fact_OrderItems`
- **Key columns:** `order_status`, `return_status`, `return_reason`, `delivery_days`, `estimated_delivery_days`, `delivery_status`, `shipping_method`, `warehouse`, `customer_rating`, `review_sentiment`
- **Measures:** Return Rate, Cancellation Rate, On-Time Delivery %, Avg Delay (days), Avg Rating, Sentiment Mix, Revenue Lost to Returns & Cancellations
 
### Planned report pages
1. **Executive & Sales:** Questions 1 and 2
2. **Customers & Marketing:** Questions 3 and 4
3. **Operations & Experience:** Question 5
 
### Stretch questions (add as needed)
- Payment method and payment-status mix; where do payments fail?
- Do higher-rated products sell more (`product_rating` vs sales)?
- Supplier performance: margin and return rate by supplier
- Geographic hot spots by state and city
- Age and gender segment behaviour
- Tax and shipping cost as a share of sales
- Order patterns by day of week and time of day
 
---
 
## Data Issues & Assumptions
 
1. **Currency (resolved):** ~60% of orders are USD, ~15% GBP, the rest AED, AUD, CAD, EUR and INR, and the data card specifies no currency or exchange rate. Average `net_sales` is 1,237-1,384 for every currency (INR orders are not ~80× larger), so amounts are already on one common scale. `currency` is treated as a descriptive label and amounts are summed without conversion.
2. **Headline revenue includes cancelled and returned orders:** AOV × 138,116 reproduces the stated total revenue. The report will distinguish Gross Revenue from Net Realized Revenue.
3. **Customer count mismatch:** ~25,000 customers in the master vs 24,911 in `dataset_statistics.csv`. Likely customers with no orders; verify.
4. **`dataset_statistics.csv` inconsistency:** "Total Products Used" (138,116) equals the transaction count, while the data has 1,175 distinct products. Not used as a reference.
5. **Blank fields** are empty text, not true nulls. `return_status` and `return_reason` (~93% blank) were recoded to "Not Returned", `campaign_name` (60%) to "No Campaign" and `coupon_code` (80%) to "No Coupon". `delivery_days`, `estimated_delivery_days`, `customer_rating`, `review_sentiment` and `customer_review` (18% blank) are left blank on purpose, because averages skip blanks and a 0 would distort them.
6. **Duplicated customer attributes** in the orders file were dropped; `Dim_Customer` (from `customer__master`) is the single customer dimension.
7. **Overlapping measures** (sales, cost, profit) exist in both order-level and item-level files. All report measures use `Fact_OrderItems`; the order-level totals are kept only as hidden `order_level_*` columns in `Dim_Order` for reconciliation (see issue 10).
8. **Provenance undocumented:** the data card does not say how the records were generated. The very high overall margin (≈ 43%) and uniform structure suggest synthetic data, so findings are illustrative, not from a real company.
9. **Card vs files mismatch:** the data card describes "150,000+" transactions, but the files contain 138,116 orders. The card also mentions order priority and loyalty tiers, which do not appear in the column lists of the downloaded files. The files are treated as the source of truth.
10. **Order-level vs line-level mismatch:** `order_items.csv` sums to about 8.6% more than the order-level file on every measure (net sales 192.4M vs 177.1M, profit 82.7M vs 76.1M, shipping 3.34M vs 3.08M, quantity 842,366 vs 775,555). Exact duplicates and repeated shipping do not explain it, and the data card gives no explanation. The model uses the line-level data (the only grain with products) and the report includes a small source-reconciliation visual. Absolute totals therefore run about 8.6% above the author's published figures.
11. **Repeated order lines:** 87 `order_id` + `product_id` pairs appear on two lines of the same order. There are no fully duplicated rows, so nothing was removed. `Fact_OrderItems` carries a generated `line_id` as its unique key.
12. **Mixed percentage scales:** `discount_percentage` is stored as a fraction (0-0.6) and typed as Percentage, while `profit_margin_percentage` is on a 0-100 scale (minimum -15.75, so some orders lose money). Margin is calculated in DAX from totals (profit ÷ sales), never by averaging the stored column, and that column is not loaded into the model.
 
---
 
## Data Model
 
One fact table (`Fact_OrderItems`, order-line grain) and four dimensions, each joined many-to-one from the fact:
 
```
          Dim_Customer      Dim_Order
              \            /
               v          v
              Fact_OrderItems
               ^          ^
              /            \
       Dim_Product       Dim_Date
```

![Model View](images/model_view.png)

 
| Table | Rows | Role |
|-------|------|------|
| `Fact_OrderItems` | 397,569 | Order lines: keys `order_id`, `product_id`, `customer_id`, `order_date`, `line_id`; measures quantity, unit price, discount, tax, shipping, net sales, product cost, profit |
| `Dim_Customer` | ~25,000 | Demographics, segment, location, acquisition cost |
| `Dim_Product` | 1,175 | Category, sub-category, brand, supplier, cost, rating |
| `Dim_Order` | 138,116 | Order attributes (status, channel, payment, shipping, delivery, returns, rating, marketing) plus hidden `order_level_*` reconciliation columns |
| `Dim_Date` | | Calculated DAX table, marked as the date table, 2021-01-01 to 2025-12-31 |
 
The staging queries `orders` and `dataset_statistics` are not loaded into the model. All four relationships are one-to-many, single direction, from each dimension to the fact table.
 
**Design decision:** `orders.csv` has no `product_id` and `order_items.csv` has no order attributes, and the two files disagree on totals by about 8.6% (issue 10). `Fact_OrderItems` is the single fact because it is the only grain that supports all five business questions, and the order-level attributes live in `Dim_Order`. The alternative, `orders` as the main fact with `order_items` as a detail table, would tie to the published totals but puts two sets of numbers on the same report page.
 
---
 
## Repository Structure
 
```
ecommerce-bi-powerbi/
├── README.md
├── data/
│   ├── raw/          # original CSVs (CC0 permits redistribution)
│   └── processed/    # cleaned exports, if any
├── powerbi/          # .pbix file and Power Query / DAX notes
├── docs/             # data dictionary, data-quality log, model diagram
├── images/           # dashboard screenshots for this README
└── .gitignore
```
 
## Tools
 
Power BI Desktop · Power Query (M) · DAX · Git / GitHub
 
## Reproducing
 
1. Download the dataset from the Kaggle link above.
2. Place the CSV files in `data/raw/`.
3. Open the `.pbix` in `powerbi/` and point the data source path to your local `data/raw/` folder.
