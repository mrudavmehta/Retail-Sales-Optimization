# EcoFarms Retail Sales Optimization

### Overview

This project analyses one year of synthetic wholesale sales data
modelled after EcoFarms, a Sydney-based organic produce distributor.\
The goal is to explore sales and profit trends across product categories
and regions, evaluate the impact of promotions, and build a simple
forecasting model to support weekly demand planning.

------------------------------------------------------------------------

### Objectives

-   Identify top-performing SKUs, categories, and regions.\
-   Quantify the effect of promotions on sales and profit.\
-   Detect seasonal and weekly demand patterns.\
-   Develop a baseline forecasting model to predict weekly sales per
    SKU.

------------------------------------------------------------------------

### Dataset Description

The dataset simulates wholesale sales for 12 SKUs across three
Australian regions (NSW, QLD, VIC) for 52 weeks in 2024.

  -----------------------------------------------------------------------
  Field                       Description
  --------------------------- -------------------------------------------
  Date                        Week-ending date

  Product_Category            Product group (Dates, Nuts, Dried Fruits,
                              Vegetables)

  SKU_Name                    Individual product name

  Region                      NSW, QLD, or VIC

  Units_Sold                  Weekly quantity sold

  Unit_Price                  Selling price per unit

  Revenue                     Units_Sold × Unit_Price

  Cost                        Supplier cost per unit

  Profit                      Revenue − (Units_Sold × Cost)

  Promotion_Flag              1 if the product was promoted during that
                              week

  Stock_On_Hand               Closing inventory for that week
  -----------------------------------------------------------------------

The dataset contains approximately 1,800 rows.

------------------------------------------------------------------------

### Exploratory Analysis

The exploratory phase focused on understanding category performance,
regional distribution, and sales trends over time.\
Key findings: - Nuts and Dates were the most profitable categories,
contributing over half of total profit.\
- NSW consistently led sales volume, while VIC showed faster relative
growth.\
- Promotions increased average weekly unit sales by roughly 30--35%.\
- Dried Fruits displayed strong seasonality in the final quarter of the
year.

The analysis also included trend charts, category-by-region pivots, and
top-SKU profit rankings.

------------------------------------------------------------------------

### Modeling Approach

A Random Forest model was used as a baseline to predict weekly units
sold per SKU and region.\
The model included: - Lag features (1- and 2-week history)\
- Four-week rolling mean\
- Promotion flag, price, stock, and calendar features (week, month)

Performance metrics:\
- Mean Absolute Error (MAE): \~10--15 units\
- Mean Absolute Percentage Error (MAPE): 7--10%

These results provide a practical level of accuracy for short-term
demand planning.

------------------------------------------------------------------------

### Business Interpretation

The project demonstrates how retail data analysis can support:\
- Stock and purchase order planning based on demand forecasts.\
- Pricing and promotion decisions using historical ROI patterns.\
- Profitability assessment across products and regions.\
- A repeatable analytics process that could scale with new data sources.

------------------------------------------------------------------------

### Tools and Technologies

-   Python (Pandas, NumPy, scikit-learn, Matplotlib)\
-   Databricks (data storage and analysis environment)\
-   GitHub (documentation and version control)

------------------------------------------------------------------------

### Next Steps

-   Extend forecasting with time-series methods such as ARIMA or
    Prophet.\
-   Build a Streamlit or Power BI dashboard for interactive
    visualization.\
-   Integrate real-time or open retail datasets for continuous analysis.

------------------------------------------------------------------------

**Author:**\
Mrudav Mehta\
Data Analyst \| Data Science Graduate\
Sydney, Australia\
[LinkedIn](https://www.linkedin.com/in/mrudav/) \|
[GitHub](https://github.com/mrudavmehta)
