Sales & Supply Chain Performance Dashboard with Power BI

📖 Project Overview
This project presents a comprehensive analysis of the DataCo Global supply chain dataset. The primary goal was to transform raw, transactional data into a dynamic and interactive Power BI dashboard that provides actionable insights into sales performance, operational efficiency, and profitability.

The analysis moves beyond simple data visualization to answer critical business questions, demonstrating a complete workflow from data cleaning and modeling to advanced DAX calculations and final dashboard design.

Dataset: DataCo Smart Supply Chain for Big Data Analysis
Source: https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

🛠️ Project Methodology
The project was executed in three key phases:

1. Data Cleaning & Modeling (The Foundation)
The journey began with a single, large CSV file. Using Power Query Editor, the raw data was cleaned, transformed, and structured into a robust Star Schema. This involved:

Separating the flat file into logical dimension tables (Customers, Products, Departments, Date) and a central fact table (Orders).

Correcting data types, handling missing values, and ensuring data integrity.

Establishing proper relationships between the tables in the Model View to create the analytical backbone of the report.

2. DAX Measure Creation (The Engine)
With a solid data model in place, a suite of powerful measures was created using DAX (Data Analysis Expressions). These measures are the engine of the dashboard, allowing for complex, dynamic calculations. Key measures include:

Basic Aggregations: Total Sales, Total Profit, Profit Margin %, Total Orders.

Operational KPIs: Late Delivery Rate %, Avg Shipping Time (Days), Perfect Order Rate %.

Time Intelligence: Sales Previous Year, Sales YoY Growth %.

Advanced Analytics: Avg Profit Per Order.

3. Analysis & Dashboarding (The Story)
To test the model and measures, five real-world business questions were analyzed, each with its own dedicated report page. The insights from these analyses were then consolidated into a final, single-page executive dashboard designed for high-level strategic overview and detailed exploration.

📈 Key Business Questions Addressed
Quarterly Performance: How did sales and profit margin trend over the last two full years, and which quarters drove the most YoY growth?

Shipping Efficiency: What is the overall late delivery rate, which shipping modes are least reliable, and how does this impact different departments?

High-Value Customers: Who are the top customers by profit, and what are their common characteristics (segment, product category)?

Product Profitability: Which product categories have the highest/lowest profit margins, and are the best-selling products also the most profitable?

Regional Opportunity: Which geographical markets are most significant by order volume, and which yield the highest average profit per order?

🚀 The Final Dashboard
The final dashboard is a comprehensive, one-page summary of the business's health. It includes:

KPI Banner: At-a-glance metrics for Sales, Profit, Orders, and Delivery performance.

Time-Based Trends: Analysis of sales and profit over time.

Product Performance Analysis: A scatter plot identifying high-volume vs. high-margin products.

Operational Bottlenecks: A clear breakdown of late delivery rates by shipping mode.

Geographical Insights: A map visualizing sales volume and profitability by country.

Interactive Slicers: Allowing for dynamic filtering by date and customer segment.

💻 Tools Used
Microsoft Power BI Desktop: The primary tool for data modeling, analysis, and visualization.

Power Query (M Language): For all ETL (Extract, Transform, Load) processes.

DAX (Data Analysis Expressions): For creating all calculated measures and KPIs.
