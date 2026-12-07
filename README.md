# AdventureWorks Sales Dashboard (Power BI)

5-page interactive Power BI report built on Microsoft's AdventureWorks sample data (sample data, not real company data).

![Executive Dashboard](screenshots/exec-dashboard.png)

## Business questions answered

- How are revenue, profit, orders, and returns trending, and are we hitting targets?
- Which products and categories drive sales, and which have high return rates?
- Who are the top customers, and how do customer segments differ?
- What happens to revenue and profit if prices change by a given percentage?

## What's in the report

| Page | Purpose |
|---|---|
| Executive Dashboard | KPIs, revenue vs target, trends, category breakdown |
| Product Detail | Metric switcher (field parameter), gauges, forecast |
| Customer Detail | Single-customer drill-down, segments, forecast |
| Map | Sales by territory |
| Category Tooltip | Hover tooltip with category trend |

![Product Detail](screenshots/product-detail.png)
![Customer Detail](screenshots/customer-detail.png)

## Key features

- **42 DAX measures**: revenue, cost, profit, return rate, YTD, previous-month comparisons, 10-day and 90-day rolling totals, and targets (previous month + 10%). Full list with formulas: [DAX_measures.md](DAX_measures.md)
- **Field parameters** to switch the metric shown on visuals
- **What-if price adjustment** slider (-100% to +100%) driving adjusted revenue and profit
- **Forecasting** on line charts
- **Bookmarks and navigation** buttons for slicer panels and page switching
- Calculated columns and tables for customer segments, price points, and calendar attributes

## Data model

Star schema: `Sales Data` and `Returns Data` fact tables connected to `Product`, `Customer`, `Territory`, and `Calendar` lookup tables, with active and inactive (stock date) date relationships.

## Tools

Power BI Desktop, DAX, Power Query

## How to open

Download `AdventureWorks_Report.pbix` and open it in Power BI Desktop.

## Author

Nate Morrison | [LinkedIn](https://www.linkedin.com/in/nathaniel--morrison)
