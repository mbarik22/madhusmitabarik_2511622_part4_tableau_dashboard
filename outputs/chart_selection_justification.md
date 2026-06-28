# Chart Selection Justification

Each view below was selected to match its business question, not chosen for visual variety. This document explains the choice and the design principles applied.

---

## 1. Sales Trend View — Line Chart
**Business question:** How is sales/profit changing over time?
**Chart:** Line chart, X = Month(Order Date), Y = SUM(Sales), with SUM(Profit) on a secondary axis.
**Why this and not a bar chart:** Sales across 24 months (Jan 2024–Dec 2025) is fundamentally about *trend and momentum* — a line chart's continuous slope makes acceleration, deceleration, and seasonality immediately visible. A bar chart with 24 bars would force the viewer to mentally connect the dots themselves.
**Design principles applied:** Consistent color (one color for sales, one for profit on dual axis), gridlines kept light, axis starts at zero to avoid exaggerating month-to-month swings.

## 2. Regional Performance View — Filled Map + Bar Chart
**Business question:** Which region/state performs best?
**Chart:** Filled map colored by SUM(Profit) at the state level, paired with a region-level bar chart sorted by SUM(Sales) descending.
**Why this and not a pie chart:** Geographic performance has an inherent spatial dimension that only a map preserves — leadership can see *where* performance clusters, not just rank it. The companion bar chart adds the precise numeric comparison a map's color shading can't deliver on its own (color intensity is good for "more/less," poor for "exactly how much more").
**Design principles applied:** Sequential color scale (not diverging, since region/state profit is rarely negative at this aggregation level), bars sorted by measure rather than alphabetically, map legend clearly labeled.

## 3. Category Profitability View — Treemap / Highlight Table
**Business question:** Which categories/sub-categories drive profit or losses?
**Chart:** Treemap with Category → Sub-Category hierarchy, size = SUM(Sales), color = Profit Margin (diverging red–green).
**Why this and not a simple bar chart:** The business question spans two levels of hierarchy (category and sub-category) simultaneously. A flat bar chart would require two separate charts to show both levels; a treemap encodes size (box area = sales volume) and performance (color = margin) for both levels in one view, making it immediately clear that Furniture's problem is consistent across all four of its sub-categories, not one outlier dragging the average down.
**Design principles applied:** Diverging color scale centered on a neutral margin value, labels kept to category/sub-category name + margin %, sorted implicitly by box size (sales volume).

## 4. Customer Segment View — Grouped Bar Chart
**Business question:** How does performance compare by customer segment?
**Chart:** Grouped bar chart, X = Customer Segment, Y = SUM(Sales) and SUM(Profit) side by side, with Return Rate as a label.
**Why this and not a pie chart:** The three segments are nearly equal in size (~33% each) — a pie chart is notoriously poor at distinguishing slices of similar size, while a bar chart's aligned baseline makes the small-but-real differences (e.g., Home Office's higher return rate) immediately visible.
**Design principles applied:** Consistent segment color used across every other view referencing segment, bars sorted by Sales descending, clear value labels rather than relying on axis gridlines alone.

## 5. Shipping Performance View — Bar Chart
**Business question:** Which shipping mode causes delay, and does it affect returns?
**Chart:** Bar chart, X = Ship Mode, Y = AVG(Delivery Days), secondary measure (Return Rate) shown via color intensity or a dual-axis line.
**Why this and not a line chart:** Ship Mode is a categorical variable, not a sequential or time-based one — connecting the four modes with a line would falsely imply an ordered progression between them. A bar chart correctly treats each mode as a discrete, independently comparable category.
**Design principles applied:** Bars sorted by delivery speed (fastest to slowest) for intuitive left-to-right reading, single consistent color per ship mode reused across the dashboard.

## 6. Discount vs. Profit View — Scatter Plot
**Business question:** How does discount relate to profit?
**Chart:** Scatter plot, X = Discount, Y = Profit (or Profit Margin), one mark per order (or aggregated mean per discount level), colored by Category.
**Why this and not a bar chart of discount buckets:** This is a relationship between two continuous variables — discount level and profit. A scatter plot is the only chart type designed to reveal correlation, trend, and outliers without imposing artificial category boundaries. Bucketing into bars (which we still use *separately* in the bucketed Discount Tier field for a different purpose) would have smoothed over the near-linear decline and hidden the inflection point near 25–35% where margin turns negative.
**Design principles applied:** Trend line overlay enabled to make the negative correlation explicit, color used to show that loss-making points cluster in Furniture, axis not truncated (full discount range 0–35% shown) to avoid exaggerating the decline.

## 7. Return Analysis View — Highlight Table
**Business question:** Which segment/region/category combinations carry the highest return risk?
**Chart:** Highlight table, rows = Customer Segment, columns = Category, color intensity = Return Rate.
**Why this and not a stacked bar or pie chart:** Returns analysis is inherently two-dimensional (segment × category, or region × category) — a highlight table is the only chart type in the required list that lets a viewer scan a full matrix and immediately spot the single highest-risk cell (Home Office × Furniture at 9.14%) through color alone, without needing to mentally compare dozens of separate bar segments.
**Design principles applied:** Single-hue sequential color scale (not diverging, since return rate has no natural "good" negative value), cell labels showing exact percentage alongside color, consistent color scale range across the whole table so intensity is comparable cell-to-cell.

---

## Design Principles Applied Dashboard-Wide
- **Correct chart selection:** every chart type above was chosen to match the *type* of business question (trend → line, relationship → scatter, hierarchy → treemap, matrix → highlight table, categorical comparison → bar), not for visual variety.
- **Consistent color usage:** Category and Region each have one fixed color used in every view where they appear, so the eye doesn't have to re-learn the legend per sheet.
- **Avoidance of misleading scales:** bar chart axes start at zero; the discount-vs-profit scatter shows the full 0–35% range rather than zooming into a misleading subset.
- **Minimal clutter:** gridlines are kept light or removed where not essential; only the KPI cards and chart titles carry bold text.
- **Business-friendly formatting:** currency fields formatted with ₹ symbol and comma separators; percentages formatted to 1–2 decimal places, not raw decimals.
