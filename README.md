## 1. Project overview
This project presents an interactive Excel sales dashboard (`DASHBOARD` sheet) analyzing Amazon India sales performance across states, cities, product categories, and customer types using `Amazon_India_Sales_2026-2.xlsx`. It is built for business stakeholders, sales/category managers, and mentors reviewing revenue, profit, and customer segments.

## 2. Dataset
- **Source File:** `Amazon_India_Sales_2026-2.xlsx` (`Sales_Data` sheet containing 200 order rows, starting with `ORD001` through `ORD020` in the top rows, with columns including `Date`, `Order ID`, `State`, `City`, `Category`, `Product Name`, `Sales_Amount`, `Profit`, `Customer_Type`, `CORRECT_Date`, and date-check columns).
- **Date Range:** January 10, 2026 (`10-01-2026`) to June 1, 2026 (`01-06-2026`).
- **Brief Requirements:** Built to summarize sales and profit across states, cities, categories, and `Prime` vs. `Normal` customers with an interactive `DASHBOARD` view.

## 3. Data preparation
- **Checks done:** Reviewed the 200-row dataset and order entries (`ORD001`–`ORD020`) for consistency across dates, states, cities, categories, product names, `Sales_Amount`, `Profit`, and supporting columns, along with date-verification checks (`CORRECT_Date` and `TRUE` validation flags).
- **Fields I created:** Worked across the 200-row `Sales_Data` table and linked summary/dashboard metrics on the `DASHBOARD` sheet to track sales and profit by category, location, and customer type.
- **Order status handling:** Included all tracked order rows consistently in the baseline sales and profit calculations based on the available columns in `Sales_Data`.

## 4. KPI definitions
- **Total Sales** = Sum of `Sales_Amount` across the selected orders/filters.
- **Total Profit** = Sum of `Profit` across the selected orders/filters.
- **Profit Margin %** = `(Total Profit / Total Sales) * 100` (calculated as `0` if `Total Sales` is `0`).

## 5. Dashboard preview
https://github.com/MasrathAI-HYD/amazon-india-sales-dashboard/commit/108c7766434803fe61e66ebc3b4891f8221b426e#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R20

## 6. Key findings & recommendations
### Key Findings
1. Revenue and profit span multiple product categories (`Home`, `Books`, `Electronics`, `Beauty`, `Fashion`) and customer segments (`Prime` and `Normal`) across 200 rows from `10-01-2026` to `01-06-2026`.
2. Individual orders show clear differences in ticket size and profit — for example, `ORD006` (`75,915` sales, `15,183.00` profit) and `ORD008` (`69,255` sales, `13,851.00` profit) vs. smaller orders like `ORD016` (`5,584` sales, `1,116.80` profit).
3. Sales activity is spread across multiple states and cities (such as Kochi, New Delhi, Kolkata, Hyderabad, Mumbai, and Bengaluru), showing wide geographic reach across the dataset.

### Recommendations
1. Prioritize inventory and promotions on top-performing categories and higher-value orders while monitoring lower-ticket items.
2. Compare `Prime` and `Normal` customer buying behavior on the `DASHBOARD` sheet to plan targeted offers and retention campaigns.
3. Keep key analytical columns clearly organized for slicer-driven reporting and review high-variance records across the full 200-row table.

