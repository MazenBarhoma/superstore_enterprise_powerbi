# Superstore Enterprise BI — Power BI Analytics Solution

An enterprise, multi-page **Power BI** analytics solution integrating sales, profitability, customer intelligence, and shipping SLA operations using **`Sample_Superstore_2019.xls`** paired with a companion shipping SLA dataset (**`Ship_Mode_SLA.csv`**).

Developed by **Mazen Barhoma** as **Mini-Project 5** in the **Digital Egypt Pioneers Initiative (DEPI) — Data Analysis Track**.

---

## Dashboard Preview

### 1. Executive Overview
Headline KPIs (**\$2.30M** Total Sales, **\$286.41K** Total Profit, **12.5%** Profit Margin, **5,009** Orders, **5.9%** Return Rate), a **Sales Trend / Profit Trend** bookmark toggle over the 48-month trend vs. 3-month rolling average, Regional & Category performance breakdowns, synced **2016–2019** cross-page slicers (`2020` excluded cleanly via visual-level filter), and a **Regional Executive Scorecard**.

![Executive Overview](screenshots/01_executive_overview.png)

### 2. Profitability & Discounts
Margin-erosion deep dive showing **Total Profit by Sub-Category** (conditional green/red formatting), **Discount Band Impact on Sales & Profit Margin %** (`+29.51%` undiscounted down to `-48.16%` at `>30%` discount), **\$468.43K** in loss-making sales, and the **Product Profitability Audit** sorted by worst losses first.

![Profitability & Discounts](screenshots/02_profitability_and_discounts.png)

### 3. Customer Intelligence
Customer portfolio overview (**793** customers, **\$458.56** Avg Order Value, **98.5%** repeat customer rate), **Sales & Profit by Customer Segment**, yearly **New vs. Returning Customer** acquisition/retention cohorts, and a drill-through enabled **Customer Leaderboard**.

![Customer Intelligence](screenshots/03_customer_intelligence.png)

### 4. Operations & Fulfillment
Operational SLA compliance (**3.96** avg shipping days, **71.4%** On-Time Delivery, **5.9%** return rate, **\$180.50K** returned sales), **Order Volume & SLA On-Time % by Ship Mode**, **Return Rate % by Sub-Category**, **Ship Mode SLA Scorecard** joined from `Ship_Mode_SLA.csv`, and **Ordered Sales vs. Shipped Sales** powered by `USERELATIONSHIP` on `Ship Date`.

![Operations & Fulfillment](screenshots/04_operations_and_fulfillment.png)

### 5. Customer 360 Profile (Hidden Drill-Through Page)
Triggered via right-click drill-through on any customer (`Customer[Customer Name]`): features a **← Back** navigation button, customer-level KPI cards, **Customer Spend & Profit by Category**, and **Customer Order & Line-Item History**.

![Customer 360 Profile](screenshots/05_customer_360_profile.png)

### 6. Executive Tooltip (Dynamic Report Page Tooltip)
Compact `360×240` snapshot card triggered on hover over main visuals, featuring a dynamic header powered by `Orders[Tooltip Title]` that displays the hovered Category, Sub-Category, Discount Band, Ship Mode, Segment, Region, or Year-Month.

![Executive Tooltip](screenshots/06_executive_tooltip.png)

---

## Key Executive Insights

- **Overall Trajectory (2016–2019):** Total revenue reached **\$2,296,919.49** with **\$286,409.08** profit (**12.47%** margin) across **5,009** distinct orders and **793** customers (**98.5%** repeat rate). After a mild **-2.78%** dip in 2017 (`$470.53K`), sales rebounded **+29.47%** in 2018 (`$609.21K`) and **+20.36%** in 2019 (`$733.22K`).
- **Discount Margin Erosion:** Undiscounted orders generate **\$1,087,908.47** at a **+29.51%** margin (**+\$320,987.60** profit), whereas **High (>30%)** discounts drop to **-48.16%** margin (**-\$125,006.78** loss) on **\$259,543.49** in sales. Across all orders, **\$468,425.78** in revenue comes from loss-making line items, led down by **Tables** (`-$17,725.48`, `-8.56%`), **Bookcases** (`-$3,472.56`, `-3.02%`), and **Supplies** (`-$1,189.10`, `-2.55%`).
- **Regional Performance & Return Risk:** **West** leads in sales (**\$725,457.82**) and profit (**\$108,418.45**, **14.9%** margin) but carries an **11.7%** return rate (~**3.7×** higher than East `3.1%`, Central `3.3%`, and South `2.9%`). **Central** trails in profitability at **7.9%** margin (**\$39,706.36**).
- **Fulfillment SLA Compliance:** Overall on-time delivery sits at **71.4%** (**3.96** avg shipping days). **Same Day** achieves **95.5%** on-time (`0.04`d avg vs. `0`d SLA), whereas **First Class** drops to **60.0%** (`2.18`d avg vs. `2`d SLA). Returns total **296** orders (**5.9%**) representing **\$180.50K** in returned sales.

---

## Data Sources & Power Query (M)

1. **`Sample_Superstore_2019.xls`** — Three sheets (`Orders`, `People`, `Returns`) loaded via parameter `ExcelFilePath`.
2. **`Ship_Mode_SLA.csv`** — Companion external SLA target lookup (`Same Day = 0d`, `First Class = 2d`, `Second Class = 4d`, `Standard Class = 5d`) loaded via parameter `SlaFilePath`.

### Key Power Query M Transformations
- **Parameterized Sources & Incremental Refresh Readiness:** Configured `ExcelFilePath`, `SlaFilePath`, `RangeStart` (`2015-01-01`), and `RangeEnd` (`2021-01-01`) parameters.
- **BIFF8 Legacy Excel Handling & Deduplication:** Matched `.xls` `$`-suffixed sheet names (`Orders$`/`Orders`), removed trailing blank rows, deduplicated exact duplicate order lines (`9,993` clean rows), and deduplicated `504` multi-line rows in `Returns` down to `296` unique returned orders.
- **Data Quality Fixes:** Imputed `11` missing `Postal Code` records in `Burlington, VT` (`05401`) and zero-padded `438` 4-digit East Coast ZIP codes to 5-character text strings; resolved `32` `Product ID`s sharing duplicate product names via a surrogate `ProductKey`.
- **Conformed Calendar Dimension:** Built M-generated `Date` table spanning **2016–2020** (`1,827` rows) so late-2019 orders shipped in early 2020 evaluate cleanly.

---

## Star Schema Data Model & DAX Measures

### Star Schema (6 Tables)
- **Fact:** `Orders` (`9,993` rows)
- **Dimensions:** `Date` (`1,827` rows — active relationship on `Order Date`, inactive relationship on `Ship Date`), `Product` (`1,894` rows), `Customer` (`793` rows), `Geography` (`632` rows enriched with `Regional Manager` & `Manager Email`), and `Ship Mode` (`4` rows).

### Explicit DAX Measures (33 Measures in `Orders`)
- **Core Financials & Loss Analysis:** `Total Sales`, `Total Profit`, `Total Cost`, `Profit Margin %`, `Total Quantity`, `Avg Discount %`, `Loss-Making Sales`, `Loss Amount`.
- **Time Intelligence & Role-Playing Date:** `Sales PY`, `Sales YoY $`, `Sales YoY %`, `Profit PY`, `Profit YoY %`, `Sales YTD`, `Sales QTD`, `Sales Rolling 3M`, and `Shipped Sales` (`USERELATIONSHIP('Orders'[Ship Date], 'Date'[Date])`).
- **Customer Cohorts:** `Total Orders`, `Total Customers`, `Avg Order Value`, `New Customers`, `Returning Customers`, `Repeat Customers`, `Repeat Customer Rate %`.
- **Operations & SLA:** `Returned Orders`, `Return Rate %`, `Returned Sales`, `Avg Shipping Days`, `On-Time Orders`, `On-Time Delivery %`.
- **Dynamic UX & Formatting:** `Profit Bar Color`, `Sales YoY Color`, and `Tooltip Title`.

---

## Row-Level Security (RLS)

Configured inside `Superstore_Enterprise_BI.SemanticModel/definition/roles/`:
- **4 Static Regional Roles:** `Region_West`, `Region_East`, `Region_Central`, `Region_South`.
- **1 Dynamic Role (`Regional_Manager_Dynamic`):** `'Geography'[Manager Email] = USERPRINCIPALNAME()`, testable in Power BI Desktop via **Modeling > View as** (`Other user`: `anna.andreadi@superstore.com`, `chuck.magee@superstore.com`, `kelly.williams@superstore.com`, or `cassandra.brandow@superstore.com`).

---

## Interactive Features & Performance

- **Custom Dark-Navy Sidebar Navigation:** Cross-page `PageNavigation` buttons with per-page active state plus a global `Reset Filters` (`ClearAllSlicers`) action in the header.
- **Synced Slicers (`Year`, `Region`, `Segment`):** Synced across all 4 visible pages; the `Order Year` slicer hides `2020` cleanly via a visual-level measure filter (`Total Sales is not blank`) without truncating `Ship Date` rows in `Date`.
- **Bookmarks, Drill-Through & Dynamic Tooltip:** Toggles between `Sales Trend` and `Profit Trend` (`Data = OFF`), supports right-click customer drill-through to `Customer 360 Profile`, and shows contextual hover titles in `Executive Tooltip`.
- **Model Optimization:** Hidden surrogate/foreign-key columns (`isAvailableInMdx: false`), strict numeric types, pre-sorted `Year-Month` and `Discount Band` keys, and zero calculated-column bloat on high-cardinality keys.

---

## Repository Structure

```text
.
├── Superstore_Enterprise_BI.pbix            # Standalone Power BI Desktop file (ready to open)
├── Superstore_Enterprise_BI.pbip            # Power BI Project entry point
├── Superstore_Enterprise_BI.Report/         # PBIR report definition (pages, visuals, bookmarks)
├── Superstore_Enterprise_BI.SemanticModel/  # TMDL semantic model (tables, M queries, DAX, RLS)
├── Sample_Superstore_2019.xls               # Primary dataset (Orders, People, Returns)
├── Ship_Mode_SLA.csv                        # Companion SLA dataset (target SLA days by Ship Mode)
└── screenshots/                             # Rendered PNG captures of all 6 report pages
```

### How to Open
1. Clone or download this repository.
2. Open **`Superstore_Enterprise_BI.pbix`** (or **`Superstore_Enterprise_BI.pbip`** in **Power BI Desktop** with PBIP/PBIR features enabled).
3. *(Optional Refresh)*: All imported data is cached in the `.pbix`/model; if running **Refresh** in Power Query, update the `ExcelFilePath` and `SlaFilePath` parameters to point to your local clone directory.

---

## Author

**Mazen Barhoma**  
Software Engineering Student & Data Analyst — DEPI Data Analysis Track (Mini-Project 5)
