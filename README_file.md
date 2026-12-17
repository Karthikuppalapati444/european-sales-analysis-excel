# Irish Retail Sales Analysis 2025 (Excel)

![Dashboard](dashboard.png)

## Overview
I cleaned and analysed 2025 sales data for an electronics and office-supplies retailer selling across 10 Irish counties. The goal was to find which counties, provinces, products and sales channels bring in the most revenue, and how sales change through the year.

**Tools:** Microsoft Excel (data cleaning formulas, Tables, PivotTables, PivotCharts, dashboard design)

## Dataset
*Note: this is a simulated practice dataset built to mirror real retail data, including common data-quality problems.*

- `Irish_Sales_2025_raw.csv`: the original data (414 rows, 10 columns)
- `Irish_Sales_2025_clean.xlsx`: the cleaned data, PivotTables and dashboard

| Column | Description |
|---|---|
| OrderID | Unique order number |
| OrderDate | Date of the order |
| County / Province | Where the sale happened (e.g. Cork, Munster) |
| Product / Category | What was sold |
| Units | Quantity sold |
| UnitPrice_exVAT | Price per unit in EUR, excluding VAT |
| SalesChannel | Online, Store or Partner |
| CustomerType | Business or Consumer |

## Data cleaning steps
1. Removed 14 duplicate rows (414 → 400)
2. Standardised county names, e.g. "Co. Dublin", "dublin" and "Dublin City" → Dublin, and Irish-language names such as "Corcaigh" → Cork and "Gaillimh" → Galway
3. Removed extra spaces and fixed capitalisation in product names with `PROPER(TRIM())`. Hidden trailing spaces were splitting products into duplicates in PivotTables.
4. Fixed a file encoding problem: "€" had been imported as "â‚¬", so 59 prices were stored as text and silently left out of SUM. I converted them back to numbers.
5. Checked that all dates were real Excel dates and gave them one format (DD/MM/YYYY)
6. Removed 20 rows with missing or impossible quantities (blank or 999 units), because the true values couldn't be recovered (400 → 380)
7. Filled 18 missing CustomerType values with "Unknown"
8. Added calculated columns: Revenue_exVAT, VAT (23%), Revenue_incVAT and Month

## Analysis
PivotTables and charts for:
- Revenue by county and province
- Revenue by category and product
- Monthly revenue trend
- Revenue by sales channel and customer type
- Average unit price by county

## Key insights
- **Total revenue:** €598,377 excluding VAT (€736,004 including VAT) from 380 orders, with an average order value of €1,575
- **Dublin dominates:** 37.6% of revenue, about 3.2× the next county (Cork). Leinster as a whole brings in 58%.
- **Electronics lead:** they make up 60% of sales, and Monitors are the top product at €209,395
- **Strong Q4 peak:** October and November together bring in 33% of the year's revenue
- **Online is the biggest channel:** 49% of revenue
- **Kilkenny** has the highest average order value (€1,855), even though Dublin has the most orders

## Recommendations
- Plan stock and marketing for the October–November peak
- Grow the online channel outside Dublin, where county revenue is lower
- Find out why Kilkenny orders are larger. It could be a model for other counties.

## What I learned
Cleaning took longer than the analysis itself. Problems like a hidden space or a wrong file encoding don't cause any visible error, but they change the results. Checking totals at every step (COUNT, SUM, UNIQUE) caught each of them. Next, I plan to rebuild this dashboard in Power BI.
