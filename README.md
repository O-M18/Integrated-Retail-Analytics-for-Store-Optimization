# Integrated Retail Analytics for Store Optimization

## Project Overview

This project leverages data-driven analytics to optimize retail store performance by integrating **store segmentation**, **market basket analysis**, and **time series forecasting**. Using weekly sales data across 45 stores, combined with economic indicators, holidays, and store-specific characteristics, the framework provides actionable insights to improve inventory management, promotional strategies, and demand forecasting.

---

## Objectives

- **Segment stores** based on sales patterns and operational characteristics to identify high-performing and underperforming groups.  
- **Analyze sales-driving factors** using market basket analysis to uncover patterns between markdowns, store types, and promotions.  
- **Forecast weekly sales** using SARIMAX and Prophet models, incorporating exogenous variables like CPI, fuel prices, unemployment, temperature, and holidays.  
- **Provide actionable insights** for data-driven decision-making and operational efficiency.

---

## Dataset

The project uses weekly sales data with the following key columns:

- `Store`, `Dept`, `Date`, `Weekly_Sales`, `Type`, `Size`  
- Economic and operational indicators: `CPI`, `Fuel_Price`, `Unemployment`, `Temperature`  
- Promotions and markdowns: `MarkDown1` to `MarkDown5`  
- `IsHoliday`, `Year`, `Month`  

---

## Key Components

### 1. Store Segmentation
- KMeans clustering to group stores by sales, size, and economic indicators.  
- One-hot encoding used for categorical variables like store type.  
- Silhouette score to evaluate cluster quality.  

### 2. Market Basket Analysis
- FP-Growth and association rules applied on weekly aggregated data.  
- Identifies combinations of markdowns, store types, and holidays driving sales.  
- Insights aggregated across stores to inform promotional strategies.  

### 3. Time Series Forecasting
- SARIMAX and Prophet models predict weekly sales trends.  
- Exogenous factors included for more accurate forecasts.  
- Log-transform applied to stabilize variance.  
- Models saved with `joblib` for reusability and future predictions.  

---

## Outcome

The project provides a scalable and reusable framework for retail analytics, enabling stores to:

 - Make informed marketing and promotion decisions

 - Optimize inventory and reduce stock-outs

 - Accurately forecast sales using economic and seasonal factors