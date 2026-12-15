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
