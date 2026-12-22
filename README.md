# Excel Sales Performance Dashboard

## Project Overview

An interactive Excel dashboard exploring retail sales and profitability by product, region, state, city, and year. The workbook contains 499 source records.

## Dashboard Preview

![Sales Performance Dashboard](Sales%20Performance%20Dashboard.png)

Open [Sales Performance Dashboard.xlsx](Sales%20Performance%20Dashboard.xlsx) in Microsoft Excel and select the **DashBoard** sheet.

The layout places four KPI cards at the top, slicers on the left, and eight PivotCharts in two rows.

## Key Metrics

| KPI | Value | Meaning |
| --- | ---: | --- |
| Total Sales | $129,357.02 | Sum of recorded sales |
| Total Profit | $5,340.64 | Sum of recorded profit |
| Total Discount | 85.31 | Sum of record-level discount rates |
| Total Quantity | 1,964 | Units recorded as sold |

The discount KPI sums rates and does not represent a dollar amount. The overall profit margin, calculated from the source totals, is 4.13%.

## Dashboard Charts

### Top Row

- Sales by category
- Sales by region
- Sales by year
- Profit by year

### Bottom Row

- Top 10 sub-categories by sales
- Sales by state and category
- Top 10 cities by sales
- Top 10 states by sales

## Interactive Filters

Use the slicers for Year, Category, Region, Ship Mode, State, City, and Product Name to explore the connected PivotTables and PivotCharts. Use the clear-filter button on a slicer to reset its selection.

## Key Findings

- Technology led category sales at $52,041.53. Furniture recorded $45,847.61 in sales and a $3,141.46 loss.
- Central led regional sales at $45,502.31 but recorded an $849.61 loss. West generated $4,902.24 in profit.
- Source records with discounts above 20% recorded a combined $12,762.87 loss. Product mix and pricing may also influence this result.

The profit breakdowns and discount-band finding were calculated from the source records.

## Tools Used

- Microsoft Excel
- PivotTables
- PivotCharts
- Slicers

## Objective

Present sales and profit together so users can identify strong sales, investigate losses, and explore differences across products and regions.

## Data Notes

Annual charts use the workbook's Year field. Some Year and Month values differ from Order Date. Validate date fields and reporting coverage before drawing conclusions about growth or seasonality.

