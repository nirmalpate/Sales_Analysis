# Sales_Analysis
Sales Analysis Pipeline
This repository contains a comprehensive data engineering and analytics workflow designed to transform raw sales data into actionable business insights. The project utilizes Snowflake for data warehousing and transformation (SQL) and Power BI for reporting.

Project Structure
Snowflake SQL Scripts: A collection of views and CTEs (Common Table Expressions) that clean, aggregate, and model data into Fact and Dimension tables.

Power BI File (.pbix): A pre-configured report that connects to the data model to visualize KPIs, revenue trends, and customer behavior.

Data Modeling (Snowflake)
The SQL scripts follow a Star Schema approach to organize data for efficient querying and reporting.

1. Core Data Models
fact_sales_table: The primary fact table containing all transactional sales records.

dim_cust: A dimension table for customer-specific attributes (ID, Name, Location).

products: A dimension table for product attributes (ID, Name, Color, Size).

2. Analytical Views
sales_agg: Aggregates sales metrics (Order Count, Revenue, Cost) categorized by Status (Paid, Pending, Shipped, Cancelled, Returned) using multiple CTE joins.

time_series_revenue: Identifies the top-performing product category for each month based on total revenue.

location_agg: Identifies the leading sales channel for each geographical location.

3. Advanced Metrics
Pareto/Cumulative Analysis: Calculates cumulative sales sums to identify key contributors to total revenue.

Percentage Contribution: Calculates the percentage of total sales per category and location-specific sales distribution using window functions (OVER()).

Profitability: Computes total profit per product category by subtracting total costs from revenue.

Key SQL Techniques Used
Window Functions: ROW_NUMBER(), RANK(), and SUM() OVER() for cumulative totals and partitions.

Common Table Expressions (CTEs): Used extensively for modular and readable query logic.

Data Aggregation: Complex groupings to support multi-dimensional analysis.

Visualizations (Power BI)
The included sales_analysis_pipeline.pbix file transforms the Snowflake views into interactive dashboards. Key features include:

Revenue Trends: Monthly performance tracking.

Category Performance: Breakdowns of sales by product type and color.

Regional Analysis: Geographic distribution of sales and top channels per region.

Order Status Tracking: Monitoring the pipeline from 'Pending' to 'Shipped'.

Getting Started
Snowflake Setup:

Ensure you have a sales table populated in your Snowflake environment.

Run the provided SQL scripts to generate the necessary views.

Power BI:

Open sales_analysis_pipeline.pbix.

Update the Data Source settings to point to your Snowflake instance.

Refresh the data to populate the visualizations.
![cc](https://github.com/user-attachments/assets/10ef3e12-099b-45a1-8d6d-2474cb5941df)


![cc2](https://github.com/user-attachments/assets/24c05ee8-386c-49d6-a7af-6226f68a85f7)
![cc4](https://github.com/user-attachments/assets/5cb43c89-6be4-4aa2-b06c-da84f7ccd129)


License
This project is open-source and available under the MIT License.
