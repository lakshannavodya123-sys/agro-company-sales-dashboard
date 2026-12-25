# Agro Company Sales Dashboard

A one-page Power BI executive summary of sales performance for Agro Company, from January 2020 to June 2022.

![Agro Company performance summary](screenshots/performance-summary.png)

## What it shows

- Latest month revenue, sales and returns against their targets
- Sales records by product category and subcategory
- Sales and return rate for each product
- The top product by profit and by quantity sold
- Sales by country on a map, with a continent filter

## Main findings

- In the latest month, revenue was $26.9 million, 41.7% below the $46.2 million target.
- Latest month sales were 4,092, 35.2% below the target of 6,316. Returns (96) were on target.
- Vegetables had the most sales records (12,097), and tuna was the top subcategory (4,042).
- Oak Woodz - Salmon was the top product by profit, and Agro Pro - Cabbage by quantity sold.
- Overall, 6.6% of the 25,164 sales records were returned.

## How it was built

- **Data model:** sales and returns tables linked to calendar, product, category, subcategory and territory lookup tables
- **DAX:** measures for revenue, profit, return rate, previous month returns and targets
- **Visuals:** KPI visuals against targets, treemap, bar chart with colour scale, matrix with data bars, map, date range and continent slicers

## How to open it

Download `Agro_Company_Sales_Performance.pbix` and open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).

## More Power BI projects

- [Sri Lanka Tourism Story Dashboard](https://github.com/lakshannavodya123-sys/sri-lanka-tourism-dashboard)
- [PearlMove HR Analytics Dashboard](https://github.com/lakshannavodya123-sys/pearlmove-hr-analytics-dashboard)
- [Agro Company Sales Dashboard](https://github.com/lakshannavodya123-sys/agro-company-sales-dashboard)
- [Sample Sales Dashboard](https://github.com/lakshannavodya123-sys/power-bi-sample-sales-dashboard)
