# Sample Superstore Sales & Profit Analytics

An end-to-end analytics portfolio project using **SQL, Power Query, data modeling, DAX, and Power BI** to explore sales and profitability in the Sample Superstore dataset.

## Project overview

Sales leaders need a clear view of performance across products, customers, locations, and time. This project transforms the Sample Superstore workbook into an analytics model and interactive dashboard, helping users explore sales trends, compare profit across categories and states, and investigate how discounts relate to profitability.

## Dashboard preview

![Sample Superstore Power BI dashboard](screenshots/dashboard-overview.png)


## Business questions

- How do Sales and Profit change over time?
- Which product categories generate the most profit?
- Which states have positive or negative profit?
- How do discounts relate to profit across product categories?
- How do results change when filtering by year, region, or category?

## Dataset

- **Dataset:** Sample Superstore
- **Workbook sheets:** Orders, People, Returns
- **Orders fields used:** Order and ship dates, customer and product details, geography, Sales, Quantity, Discount, and Profit
- **Source:** Sample Superstore workbook used for this learning project. Add the original source and its usage terms here if you have them.
- **Data included in this repository:** No raw dataset is included. Refer to the source and confirm its usage terms before sharing a copy.

## Skills demonstrated

- **SQL:** filtering, grouping, aggregation, and result validation
- **Power Query:** data types, cleaning, deduplication, and transformations
- **Data modeling:** fact and dimension tables, grain, keys, and relationships
- **DAX:** measures, filter context, `CALCULATE`, `DIVIDE`, and time intelligence
- **Power BI:** dashboard design, slicers, conditional formatting, and visual selection

## Data model

The model is designed around order-line sales:

- **FactSalesOrderLine:** one row per order line; contains Sales, Profit, Quantity, and Discount
- **DimCustomer:** customer and segment details
- **DimProduct:** product, category, and sub-category details
- **DimGeography:** country, state, city, postal code, and region
- **DimDate:** calendar attributes used for order-date and ship-date analysis
- **DimShipMode:** shipping method
- **Returns:** handled at the order level to avoid counting a returned order once per order line

Dimension tables filter the sales fact through one-to-many relationships. Returns should be analyzed at its own order-level grain to reduce the risk of double-counting.

## Key findings

*Use these as a starting point. Recheck figures against your final Power BI file and state the filter context for each insight.*

- **Overall Sales:** Approximately **$2.30M** with no slicers applied.
- **Overall Profit:** Approximately **$286K** with no slicers applied.
- **Overall Profit Margin:** Approximately **12.47%** with no slicers applied.
- **Profit by category:** Technology and Office Supplies contribute more total profit than Furniture in the current dashboard view.
- **Profit by state:** The dashboard highlights both high-profit and loss-making states; use the state chart and its filters to identify locations for further review.
- **Discounts and profit:** The scatterplot helps explore the relationship between discount and profit. It shows association, not proof that discounts cause a profit change.

## Measures

| Measure | Definition |
|---|---|
| Total Sales | Sum of order-line Sales |
| Total Profit | Sum of order-line Profit |
| Profit Margin | Total Profit divided by Total Sales |
| Sales YTD | Sales from the start of the year through the selected date |
| Sales Same Period Last Year | Sales for the comparable date period in the prior year |

## Repository structure

```text
sample-superstore-analytics/
├── README.md
├── sql/
│   └── analysis.sql
├── powerbi/
│   └── sample-superstore-dashboard.pbix
├── screenshots/
│   └── dashboard-overview.png
└── docs/
    └── data-model.md
