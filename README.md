# E-Commerce Sales & Customer Analytics: Power BI

An end-to-end business intelligence project: raw CSVs → cleaned star-schema data model → DAX measures → an interactive multi-page Power BI report covering sales, profit, customers, marketing and operations of an e-commerce business.

> **Status:** Milestone 1 (kick-off): dataset selected and business questions defined.

---

## Roadmap

| Step | Milestone | Done when | Status |
|------|-----------|-----------|--------|
| C2·D19 | Kick off: pick a dataset with several related tables | Repo exists and the README lists the 5 business questions | 🔄 In progress |
| C3·D3 | Power Query cleaning and dimension/fact split | Every table has named steps, correct data types and no errors | ⬜ |
| C3·D6 | Star schema, relationships and a date table | Model view shows one fact table, 3+ dimensions and clean relationships | ⬜ |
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

| File | Contents | Grain (verify in M2) |
|------|----------|----------------------|
| `customer__master.csv` | 11 columns: demographics, segment, location, `customer_acquisition_cost` | One row per customer |
| `product_catalog.csv` | 9 columns: category, sub-category, brand, supplier, unit price, cost, rating | One row per product |
| `order_items.csv` | 12 columns: quantity, price, discount, tax, shipping, net sales, cost, profit | One row per order × product (assumed) |
| `ecommerce_sales_customer_analytics.csv` | 46 columns: order status, channel, payment, delivery, returns, reviews, marketing, loyalty, profit, CLV | One row per order |
| `dataset_statistics.csv` | Single summary row published by the dataset author | Reference only |

### Reference totals (reconciliation targets for Milestone 4)

| Metric | Value |
|--------|-------|
| Total transactions | 138,116 |
| Total revenue | 177,134,263.74 |
| Total profit | 76,146,395.76 |
| Average order value | 1,282.50 |
| Average rating | 3.68 |
| Return rate | 6.85% |
| Cancellation rate | 6.08% |

---

## Primary Business Questions

### 1. Profitability: where does the money actually come from?
**Which categories, sub-categories and brands generate the most profit, and where do discounts erode margin?**
- **Tables:** `order_items`, `product_catalog`
- **Key columns:** `net_sales`, `product_cost`, `profit`, `discount_percentage`, `discount_amount`, category / sub-category / brand / supplier
- **Measures:** Net Sales, Profit, Profit Margin %, Avg Discount %, margin by discount band

### 2. Growth & seasonality: how is the business trending?
**How have sales, profit and order volume changed from 2021 to 2025, and which sales channels and regions are driving growth?**
- **Tables:** orders fact, `Dim_Date`, customer region
- **Key columns:** `order_date`, `sales_channel`, `region`, `net_sales`, `profit`
- **Measures:** Orders, Net Sales, AOV, YoY %, MoM %, YTD, rolling 12-month, channel and region share

### 3. Customer value & retention: who are the best customers?
**Who are the most valuable customers, and how well are they retained across segments and regions?**
- **Tables:** `customer__master`, orders fact
- **Key columns:** `customer_segment`, `customer_type`, `is_repeat_customer`, `customer_order_count`, `customer_lifetime_value`, `customer_acquisition_cost`
- **Measures:** Active Customers, Repeat Rate, Orders per Customer, Avg CLV, Avg CAC, CLV:CAC ratio

### 4. Marketing & promotions: what is worth the spend?
**Which marketing channels, campaigns and coupons bring in profitable sales, and which just give away margin?**
- **Tables:** orders fact
- **Key columns:** `marketing_channel`, `campaign_name`, `coupon_code`, `discount_amount`, `loyalty_points_earned` / `redeemed`, `net_sales`, `profit`
- **Measures:** Sales and Profit by campaign, coupon usage rate, margin with vs without coupon, loyalty redemption rate

### 5. Operations & experience: where do things go wrong?
**Where do returns, cancellations and late deliveries concentrate, and how do they affect ratings and review sentiment?**
- **Tables:** orders fact, `product_catalog`
- **Key columns:** `order_status`, `return_status`, `return_reason`, `delivery_days`, `estimated_delivery_days`, `delivery_status`, `shipping_method`, `warehouse`, `customer_rating`, `review_sentiment`
- **Measures:** Return Rate, Cancellation Rate, On-Time Delivery %, Avg Delay (days), Avg Rating, Sentiment Mix, Revenue Lost to Returns & Cancellations

### Planned report pages
1. **Executive & Sales:** Questions 1 and 2
2. **Customers & Marketing:** Questions 3 and 4
3. **Operations & Experience:** Question 5

### Minor questions (will be added if time permits)
- Payment method and payment-status mix; where do payments fail?
- Do higher-rated products sell more (`product_rating` vs sales)?
- Supplier performance: margin and return rate by supplier
- Geographic hot spots by state and city
- Age and gender segment behaviour
- Tax and shipping cost as a share of sales
- Order patterns by day of week and time of day

---

## Known Data Issues & Assumptions (to resolve in Milestone 2)

1. **Currency:** ~60% of orders are USD, ~15% GBP, the rest other currencies, yet the reference totals are shown in `$`. The data card specifies no currency or exchange rate. Must confirm whether amounts are already normalized before aggregating across currencies.
2. **Headline revenue includes cancelled and returned orders:** AOV × 138,116 reproduces the stated total revenue. The report will distinguish Gross Revenue from Net Realized Revenue.
3. **Customer count mismatch:** ~25,000 customers in the master vs 24,911 in `dataset_statistics.csv`. Likely customers with no orders; verify.
4. **`dataset_statistics.csv` inconsistency:** "Total Products Used" (138,116) equals the transaction count, while the data has 1,175 distinct products. Not used as a reference.
5. **Null `return_status`** (~93%) means "not returned" and will be recoded.
6. **Duplicated customer attributes** in the orders file; `customer__master` will be the single customer dimension.
7. **Overlapping measures** (sales, cost, profit) exist in both order-level and item-level files; one source per measure will be chosen and the two reconciled.
8. **Provenance undocumented:** the data card does not say how the records were generated. The very high overall margin (≈ 43%) and uniform structure suggest synthetic data, so findings are illustrative, not from a real company.
9. **Card vs files mismatch:** the data card describes "150,000+" transactions, but the files contain 138,116 orders. The card also mentions order priority and loyalty tiers, which do not appear in the column lists of the downloaded files. The files are treated as the source of truth.

---

## Planned Data Model

```
Dim_Date ──< Fact_Orders >── Dim_Customer
                 │
                 └──< Fact_OrderItems >── Dim_Product
```

`Dim_Date` is built in Power BI; the other tables come from the CSVs.

**Open design question (resolve in C3·D3 / C3·D6):** the planned milestone target was one fact table with 3+ dimensions, but the orders file has no `product_id` and `order_items` has no order attributes. One option is `order_items` as the single fact with `Dim_Product`, `Dim_Customer`, `Dim_Date` and a `Dim_Order` (status, channel, payment, delivery, marketing) holding the order-level fields.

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