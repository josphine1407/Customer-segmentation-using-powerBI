# Customer Segmentation using Power BI

## Overview

This project demonstrates a customer segmentation analysis using Power BI. Leveraging transactional data from the `Online Retail.xlsx` dataset, the `.pbix` file (`Customer-segmentation Dashboard using powerBI.pbix`) provides insightful visualizations, segmentation techniques (e.g., RFM analysis, revenue-based clustering), and interactive dashboards to help understand customer behavior.

## Project Contents

- `Online Retail.xlsx`: Dataset containing transaction-level data, including fields such as `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, and `CustomerID`.
- `Customer-segmentation Dashboard using powerBI.pbix`: Power BI Desktop file with data model, metrics, and interactive dashboards.

## Objectives

- **Segment Customers**: Classify customers into meaningful groups (e.g., high-value, frequent buyers, one-time purchasers) using metrics like Recency, Frequency, and Monetary (RFM), and revenue ranking.
- **Visualize Insights**: Use charts like pie charts, bar charts, KPI cards, and tables to convey key insights:
  - Total and average revenue per customer  
  - Customer count by segment  
  - Revenue distribution across segments  
  - Repeat vs. new customers  
- **Enable Interaction**: Provide users with slicers/filters for timeframe, geography, product categories, and more to explore segments.

## Key Features

- KPI cards: Total revenue, number of customers, average revenue per customer  
- Segmentation pie chart: e.g., “Top 20%”, “Mid 50%”, “Bottom 30%” by revenue  
- Customer Lifetime Value table: Showing revenue per customer  
- Visual splits: Repeat vs new customers  
- Trend visualizations: Sales or active customers over time  
- Filters: Date, country, product fields  

## Methodology

1. **Data Source**: Cleaned and loaded `Online Retail.xlsx` into Power BI.
2. **Measures & Calculations**:
   - `Revenue = SUMX(OnlineRetail, OnlineRetail[Quantity] * OnlineRetail[UnitPrice])`
   - Summarize revenue by `CustomerID`  
   - Rank customers (e.g., using RANKX) and segment into tiers (e.g., top 20%, mid 50%, bottom 30%)
3. **Dashboard Construction**:
   - Use DAX measures to build KPIs and segment logic  
   - Arrange visuals: KPIs at top, segmentation chart, trend lines, tables
4. **Interactivity**: Include slicers (date, country, product) to dynamically adjust visuals  

## How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/josphine1407/Customer-segmentation-using-powerBI.git
2. **Open in Power BI**

Download the repository and open Customer-segmentation Dashboard using powerBI.pbix in Power BI Desktop.

If needed, import or refresh data using Online Retail.xlsx.

3. **Explore**

Interact with slicers and visuals to explore customer segments.

Edit or add visuals, KPIs, or segmentation logic to suit your analysis.

## Possible Extensions

Add RFM scoring (Recency, Frequency, Monetary) and clustering

Incorporate demographic or geographic data for more refined segmentation

Export visuals or create report pages focused on specific segments

Use machine learning clustering (e.g., K-means or GMM) to create dynamic segments

## References & Resources

Online Retail dataset: Browse the original transactional data

Power BI segmentation techniques: RFM segmentation and visualization best practices

Academic clustering method comparison: GMM found effective for RFM-based segmentation

##  TL;DR
``` plain text 

| Step | File or Task |
|------|--------------|
| 1 | Clone this repo |
| 2 | Open the `.pbix` file |
| 3 | Refresh data if needed |
| 4 | Explore customer segments using KPIs, charts, filters |
| 5 | Customize for your data or business questions |

---


