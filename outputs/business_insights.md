# Business Insights

## Calculated Fields — Logic and Business Purpose

### 1. Profit Margin
```
SUM([Profit]) / SUM([Sales])
```
**Why:** Raw profit values don't tell leadership whether a category, region, or segment is *efficiently* profitable — a high-sales area can still have a thin margin. Profit Margin normalizes profit against sales so performance is comparable across groups of very different sizes.
**Key finding:** Overall margin is **15.35%**, but this hides a wide range: Technology runs at **18.22%** while Furniture runs at just **6.89%**.

### 2. Cost
```
SUM([Sales]) - SUM([Profit])
```
**Why:** Gives leadership a direct cost figure (implied cost of goods + operations) without needing a separate cost column in the source data, useful for cost-control conversations.
**Key finding:** Total implied cost across the business is **₹183.7M** against ₹217.0M in sales.

### 3. Average Order Value (AOV)
```
SUM([Sales]) / COUNTD([Order ID])
```
**Why:** Total sales alone conflates order volume with order size. AOV isolates how much a typical transaction is worth, which matters for marketing spend decisions and customer-segment targeting.
**Key finding:** AOV is **₹51,670.87**, but this is heavily influenced by sales mix — Technology orders trend higher in value (machines, copiers, phones) than Office Supplies.

### 4. Return Rate
```
SUM([Return Flag]) / COUNTD([Order ID])
```
**Why:** Returns directly erode profit and signal product or fulfillment quality issues. Tracking return rate (not just raw return counts) lets leadership compare risk across groups of different sizes fairly.
**Key finding:** Overall return rate is **4.55%**, but it triples to **9.14%** in the Home Office × Furniture intersection — a specific, addressable risk pocket rather than a generalized problem.

### 5. Shipping Delay Bucket
```
IF [Delivery Days] <= 1 THEN "0-1 days (Fast)"
ELSEIF [Delivery Days] <= 3 THEN "2-3 days (Standard)"
ELSEIF [Delivery Days] <= 5 THEN "4-5 days (Slow)"
ELSE "6+ days (Very Slow)"
END
```
**Why:** A raw "delivery_days" measure (0–9) is too granular for an executive view — bucketing into four business-meaningful tiers makes the shipping performance chart readable and actionable.
**Key finding:** Delivery speed does **not** cleanly predict return rate — the "2–3 days (Standard)" bucket actually has the highest return rate (5.09%), not the slowest bucket, which goes against the assumption that slower shipping always drives more returns.

---

## Top Business Insights

### 1. Technology is the business's profit engine; Furniture is its drag
Technology generates 71% of sales and 84% of profit at an 18.22% margin. Furniture, by contrast, generates only 6.89% margin and carries the highest return rate (7.67%) of any category. **269 of 288 total loss-making orders (93%) are Furniture orders.**

### 2. Discounting above ~25% turns orders unprofitable
Profit margin declines almost linearly as discount increases — from 20.56% margin at 0% discount down to **−4.95% margin at 35% discount**. The correlation between discount and profit margin is **−0.596**. Loss-making orders carry an average discount of 27.3%, double the company-wide average of 13.7%.

### 3. Returns concentrate in a specific, identifiable segment
The highest-risk combination in the business is **Home Office customers buying Furniture**, with a 9.14% return rate — roughly 3x Technology's category-wide rate (3.03%). This is a targeted opportunity for a policy or quality intervention rather than a company-wide fix.

### 4. Regional performance is balanced, but East stands out on both ends
East has the smallest sales volume of the four regions (₹48.9M) but the **highest profit margin (15.55%)** — and simultaneously the **highest return rate (4.91%)**. This combination is worth deeper investigation into what's driving both outcomes.

### 5. Standard Class shipping dominates volume despite being the slowest
58% of all orders (2,435 of 4,200) ship via Standard Class, averaging 4.71 days — far slower than Same Day's 0.40 days. Despite this, Standard Class does not have a meaningfully worse return rate than faster modes, suggesting shipping speed is not the primary lever for reducing returns.

### 6. Sales growth is modest and uneven, not a clean upward trend
Year-over-year sales grew **+4.3%** (₹106.2M → ₹110.8M) and profit grew **+2.2%**, but month-to-month performance is choppy, with troughs in August 2024 (₹6.30M) and April 2025 (₹7.19M). Leadership should treat the YoY growth as fragile rather than a steady trajectory.

## Recommendations for Leadership
1. **Cap discounts on Furniture** at or below 20%, where margin is still positive (13.25%+), rather than allowing the 25–35% range that is currently driving most losses.
2. **Investigate the Home Office × Furniture return pattern** specifically — likely candidates are product fit/sizing expectations or assembly-related dissatisfaction, both common in furniture e-commerce.
3. **Protect and invest further in Technology** — it is disproportionately responsible for company profit and has the lowest return risk; a small relative increase in Technology's already-large sales base would move overall company profit more than equivalent effort elsewhere.
4. **Audit East region's Furniture returns (9.77%, the single highest cell in the region × category matrix)** separately from its strong margin performance — these two facts coexisting suggests a localized, fixable process issue rather than a market-wide weakness.
