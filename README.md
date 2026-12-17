# Supermart Grocery Sales — Retail Analytics (Excel)

An exploratory and summary retail sales analysis built in Microsoft Excel using the **Supermart Grocery Sales** dataset (`Supermart Grocery Sales - Retail Analytics Dataset.xlsx`), covering **9,994 order records** from **2015 to 2018**.

## Repository Contents

- `Supermart Grocery Sales - Retail Analytics Dataset.xlsx` — Workbook containing the raw order data (`Supermart Grocery Sales - Retai`), pivot/summary tables (`Sheet1`), and an empty placeholder tab (`Sheet2`).
- `README.md` — Project documentation and key findings.

## Dataset Overview

The dataset contains **9,994 rows** and **12 columns** spanning order dates from **2015-01-03** to **2018-12-30**:

| Column | Description | Data Type |
| :--- | :--- | :--- |
| `Order ID` | Unique identifier for each order | Text |
| `Customer Name` | Name of the customer | Text |
| `Category` | High-level grocery product category (7 categories) | Text |
| `Sub Category` | Granular product sub-category | Text |
| `City` | Order city | Text |
| `Order Date` | Date the order was placed | Date (`2015`–`2018`) |
| `Region` | Sales region (`West`, `East`, `Central`, `South`, `North`) | Text |
| `Sales` | Order sales value | Numeric (Integer) |
| `Discount` | Discount rate applied to the order | Numeric (Decimal) |
| `Profit` | Profit generated from the order | Numeric (Decimal) |
| `State` | State location | Text |
| `Order Year` | Year extracted from the order date | Numeric (Integer) |

## Key Summary Metrics & Findings (From `Sheet1`)

- **Total Sales:** `14,956,982`
- **Total Profit:** `3,747,121.20`
- **Average Discount:** `22.68%` (`0.2268`)

### Sales by Category

| Category | Total Sales |
| :--- | ---: |
| Eggs, Meat & Fish | 2,267,401 |
| Snacks | 2,237,546 |
| Food Grains | 2,115,272 |
| Bakery | 2,112,281 |
| Fruits & Veggies | 2,100,727 |
| Beverages | 2,085,313 |
| Oil & Masala | 2,038,442 |
| **Grand Total** | **14,956,982** |

### Sales by Year

| Order Year | Total Sales |
| :--- | ---: |
| 2015 | 2,975,599 |
| 2016 | 3,131,959 |
| 2017 | 3,871,912 |
| 2018 | 4,977,512 |
| **Grand Total** | **14,956,982** |

### Sales by Region

| Region | Total Sales |
| :--- | ---: |
| West | 4,798,743 |
| East | 4,248,368 |
| Central | 3,468,156 |
| South | 2,440,461 |
| North | 1,254 |
| **Grand Total** | **14,956,982** |

### Sub-Category & Regional Highlights in `Sheet1`

- **Top Sub-Categories by Sales:** `Health Drinks` (`1,051,439` sales; `267,469.79` profit), `Soft Drinks` (`1,033,874` sales; `258,135.97` profit), and `Cookies` (`768,213` sales; `190,643.70` profit).
- **Regional Category Breakdown:** Includes sales summaries across regions for `Bakery`, `Beverages`, `Eggs, Meat & Fish`, `Food Grains`, `Fruits & Veggies`, `Oil & Masala`, and `Snacks`.

## Tools & Workflow

- **Microsoft Excel:** Data inspection, pivot tables, and sales/profit aggregations.

## Notes & Future Improvements

- Clean up empty/unused tabs (such as `Sheet2`) and organize pivot tables into clearly named sheets if expanding the workbook.
- Add calculated fields or charts (e.g., profit margin by category/sub-category and discount impact on profit) to deepen the analysis.

## Author

- **[Your Name]** — [Your GitHub / LinkedIn Link]

---

## Additional Workbook: `Supermarket Sales Analysis Dashboard (V.2).xlsx`

An interactive Excel dashboard built on the **BlinkIT Grocery Data** sheet, covering **8,523 product-outlet records** across **12 columns**, with drill-down details (`Detail1`), summary pivot tables (`Sheet1` — 6 charts), and a dashboard layout (`Sheet2` — 4 charts).

### Dataset Overview (`BlinkIT Grocery Data`)

| Column | Description | Data Type |
| :--- | :--- | :--- |
| `Item Fat Content` | Fat content classification (`Low Fat`, `Regular`, `LF`, `reg`) | Text |
| `Item Identifier` | Unique product code | Text |
| `Item Type` | Product category (16 item types) | Text |
| `Outlet Establishment Year` | Year the outlet opened | Numeric (Integer) |
| `Outlet Identifier` | Unique outlet code | Text |
| `Outlet Location Type` | City tier (`Tier 1`, `Tier 2`, `Tier 3`) | Text |
| `Outlet Size` | Store size (`Small`, `Medium`, `High`) | Text |
| `Outlet Type` | Store format (`Supermarket Type1/2/3`, `Grocery Store`) | Text |
| `Item Visibility` | Shelf visibility share of the item | Numeric (Decimal) |
| `Item Weight` | Weight of the product | Numeric (Decimal) |
| `Sales` | Item sales value | Numeric (Decimal) |
| `Rating` | Customer rating (1–5) | Numeric (Integer) |

### Key Summary Metrics & Findings (From `Sheet1`)

- **Total Sales:** `1,201,681.49`
- **Average Sales:** `140.99` | **Median Sales:** `143.01`
- **Sales Range:** `31.29` (Min) – `266.89` (Max)
- **Average Item Visibility:** `0.0661` (`6.61%`)
- **Top 4 Categories Share:** `50.60%` (Remaining 12 categories: `49.40%`)

### Sales by Top Categories (`Item Type`)

| Item Type | Total Sales | Share of Total |
| :--- | ---: | ---: |
| Fruits and Vegetables | 178,124.08 | 14.82% |
| Snack Foods | 175,433.92 | 14.60% |
| Household | 135,976.53 | 11.32% |
| Frozen Foods | 118,558.88 | 9.87% |
| Dairy | 101,276.46 | 8.43% |
| Canned | 90,706.73 | 7.55% |
| Baking Goods | 81,894.74 | 6.82% |
| Other Categories (9) | 319,709.15 | 26.61% |
| **Grand Total** | **1,201,681.49** | **100.00%** |

### Sales by Outlet Type

| Outlet Type | Total Sales |
| :--- | ---: |
| Supermarket Type1 | 787,549.89 |
| Grocery Store | 151,939.15 |
| Supermarket Type2 | 131,477.78 |
| Supermarket Type3 | 130,714.67 |
| **Grand Total** | **1,201,681.49** |

### Sales by Item Fat Content

| Item Fat Content | Total Sales |
| :--- | ---: |
| Low Fat | 732,462.58 |
| Regular | 409,413.12 |
| LF | 43,857.11 |
| reg | 15,948.68 |
| **Grand Total** | **1,201,681.49** |

### Workbook Notes

- **`Detail1`:** Pivot drill-down sheet capturing **152 records** for *Fruits and Vegetables* sold in *Grocery Store* outlets.
- **Data Cleaning Opportunity:** `Item Fat Content` contains unstandardized labels (`LF` vs. `Low Fat`, `reg` vs. `Regular`) that can be merged to tighten reporting.
- **Tab Naming:** Renaming `Sheet1` (e.g., `Summary & Pivots`) and `Sheet2` (e.g., `Dashboard`) will make the workbook easier to navigate.
