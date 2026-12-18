# Superstore Sales & Profitability Analysis Dashboard | Power BI

**Project Overview** <br>

This project uses Microsoft Power BI to analyze historical Superstore retail sales data and transform raw transactional data into actionable business insights.
The interactive dashboard provides an overview of sales performance, profitability, customer contributions, regional performance, product performance, and shipping efficiency to support data-driven decision-making.

**Dataset Overview** <br>
-	Dataset: Superstore Sales
-	Records: 9,994
-	Columns: 21
-	Data includes: Orders, customers, products, geography, shipping, sales, discounts, and profits.

**Reference Link for Dataset:** <br>

https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

**Tools & Technologies** <br>

-	Microsoft Power BI
-	Power Query
-	DAX (Data Analysis Expressions)
-	Data Modeling (Star Schema)

**Data Preparation & Modeling** <br>

-	Corrected data types and cleaned text fields.
-	Removed duplicate records.
-	Investigated missing postal codes.
-	Created Shipping Days and Year columns.
-	Designed a Star Schema consisting of one fact table (FactSales) and five dimension tables:
	- DimDate
	- DimCustomer
	- DimProduct
	- DimGeography
	- DimShipping
 
**Key Performance Indicators (KPIs)** <br>

  Six DAX measures were developed:
-	Total Sales
-	Total Profit
-	Total Orders
-	Total Quantity
-	Profit Margin
-	Average Order Value

**Dashboard Visualizations** <br>

The interactive dashboard includes:
-	Sales by Month
-	Sales by Region
-	Profit by Category
-	Sales by Segment
-	Sales by Ship Mode
-	Sales by Sub-Category
-	Average Shipping Days

Interactive slicers allow users to filter results by Year, Region, Category, and Customer Segment.

**Key Business Insights** <br>

The analysis identified several findings:
-	Technology generates the highest sales among product categories.
-	The West region generates the highest sales.
-	Tables, Bookcases, and Supplies generate negative total profits.
-	Higher sales do not necessarily translate into higher profits.
-	The Consumer segment contributes 50.56% of total sales.
-	Standard Class generates the highest sales but also has the longest average shipping duration.

**Business Recommendations** <br>

Based on the analysis, potential improvement opportunities include:
-	Reviewing pricing and costs for loss-making sub-categories.
-	Prioritizing product profitability over revenue alone.
-	Strengthening regional sales performance.
-	Improving customer retention strategies.
-	Evaluating shipping efficiency and delivery expectations.

**Future Improvements** <br>

-	Develop sales forecasting.
-	Introduce customer retention analysis.
-	Incorporate inventory performance analysis.
-	Implement automated data refresh.
-	Integrate additional historical sales data.

**Project Objective** <br>

Demonstrate practical Power BI skills in data cleaning, transformation, data modeling, DAX development, dashboard design, and business analysis.
