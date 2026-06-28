# Executive Dashboard — Retail Sales Performance (FY2024–FY2025)

## Project Overview
This Tableau dashboard was built for a retail leadership team to monitor sales performance, profitability, customer segments, category performance, shipping performance, discount impact, and return patterns across the business. It is designed to support decision-making, not just display charts.

## Dataset Summary
- **File:** `data/dashboard_sales_data.xlsx`
- **Rows:** 4,200 orders
- **Date range:** January 1, 2024 – December 31, 2025
- **Currency:** Indian Rupees (₹)
- **Geography:** 4 business regions, 19 states, 20 cities across India

### Fields and data types

| Field | Type | Notes |
|---|---|---|
| order_id | String | Unique order identifier |
| order_date | Date | Date order was placed |
| ship_date | Date | Date order was shipped |
| customer_id | String | Customer identifier |
| customer_segment | String | Consumer, Corporate, Home Office |
| region | String | North, South, East, West |
| state / city | String (Geographic) | Indian states/cities |
| category / sub_category | String | 3 categories, 13 sub-categories |
| product_name | String | High-cardinality, not used in chart axes |
| ship_mode | String | Same Day, First Class, Second Class, Standard Class |
| sales | Number (Measure) | Sales amount |
| quantity | Number (Measure) | Units sold |
| discount | Number (Measure) | Decimal, e.g. 0.25 = 25% |
| profit | Number (Measure) | Can be negative |
| return_flag | Number (0/1) | 1 = order returned |
| delivery_days | Number (Measure) | Equals ship_date − order_date |
| customer_rating | Number (Measure) | 1–5 scale |
| campaign_channel | String | Organic, Paid, Email, Social, Referral |

## Assumptions and Data Handling Decisions
1. **`customer_rating` has 32 null values (0.76%)** — left as null and excluded from AVG() calculations rather than imputed, since Tableau's AVG() aggregation naturally ignores nulls.
2. **`campaign_channel` has 24 null values (0.57%)** — shown as a distinct "Null" bar in the campaign channel view rather than removed, to keep order counts accurate; can be relabeled "Unknown" if preferred.
3. **`discount` is stored as a decimal (0.0–0.35), not a whole-number percentage** — formatted as Percentage in Tableau directly, no conversion needed.
4. **`delivery_days` was verified against `ship_date − order_date` for all 4,200 rows with zero mismatches** — treated as fully reliable and used directly in the Shipping Delay Bucket calculation.
5. **`region` is a business grouping**, not a Tableau-native geographic field — only `state`/`city` were assigned a Geographic Role (Country: India) for map visuals.
6. No duplicate `order_id` values and no negative `sales` or `quantity` values were found; `profit` can legitimately be negative (loss-making orders) and is treated as valid data, not an error.

## Calculated Fields
See `outputs/business_insights.md` for full explanations. Summary:

| Field | Formula |
|---|---|
| Profit Margin | `SUM([Profit]) / SUM([Sales])` |
| Cost | `SUM([Sales]) - SUM([Profit])` |
| Average Order Value | `SUM([Sales]) / COUNTD([Order ID])` |
| Return Rate | `SUM([Return Flag]) / COUNTD([Order ID])` |
| Shipping Delay Bucket | `IF [Delivery Days] <= 1 THEN "0-1 days (Fast)" ELSEIF [Delivery Days] <= 3 THEN "2-3 days (Standard)" ELSEIF [Delivery Days] <= 5 THEN "4-5 days (Slow)" ELSE "6+ days (Very Slow)" END` |

## Dashboard Views
1. Sales Trend View — monthly sales/profit line chart
2. Regional Performance View — state map + region bar chart
3. Category Profitability View — category/sub-category treemap
4. Customer Segment View — segment comparison bar chart
5. Shipping Performance View — ship mode vs. delivery days/returns
6. Discount vs. Profit View — discount/profit scatter plot
7. Return Analysis View — segment × category highlight table

## How to Open
1. Open `tableau/executive_dashboard.twbx` in Tableau Desktop or Tableau Public/Reader.
2. The packaged workbook includes the data extract, so no separate data connection is required.
3. Navigate to the "Executive Dashboard" tab to view the full dashboard; individual sheets are available as separate tabs.

## Repository Structure
```
part4_tableau_dashboard/
├── data/dashboard_sales_data.xlsx
├── tableau/executive_dashboard.twbx
├── outputs/
│   ├── dashboard_story.md
│   ├── business_insights.md
│   └── chart_selection_justification.md
├── screenshots/
└── README.md
```
