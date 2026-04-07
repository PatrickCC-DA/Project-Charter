Data Project Charter: Hospitality Operations Audit
Project Lead: Patricio Carpena

Status: Scoping Phase

1. Project Background & Context
Business Opportunity: The hospitality sector (Hotels and Cafes) often faces high revenue volume but narrow profit margins. The goal of this audit is to identify where operational inefficiencies—such as high return rates, excessive shipping costs, or underperforming regions—are impacting the bottom line.

Current Situation: We are using a multi-table dataset (Orders, Returns, and Users) to simulate a real-world business environment where data must be cleaned and joined to find insights.

2. Objectives (The "Success" Metrics)
The primary objective is to deliver a suite of SQL queries and a final report that answers:

Which specific product categories or regions are "Profit Drains"?

How do key metrics like Average Daily Rate (ADR) and Return Rates fluctuate over time?

Are shipping costs appropriately scaled to the profit of the items being moved?

3. Execution Roadmap
Phase 1: Data Integration & Cleaning

Standardizing date strings into SQL-friendly date objects.

Handling null values in the "Product Base Margin" column to ensure accurate profit calculations.

Joining the Orders table with the Users table to map managers to their specific regions.

Phase 2: Core Analysis (KPI Generation)

Calculating high-level metrics (Total Sales, Net Profit, Profit Margin).

Performing a "Returns Audit" to find the correlation between product categories and return frequency.

Building time-series queries to identify seasonal trends in customer spending.

Phase 3: Insights & Recommendations

Summarizing the data into three actionable business recommendations for the management team.

4. Technical Requirements (The Stack)
SQL: The primary language for data extraction and transformation (ETL).

Excel/Power BI: (Optional) For creating the final visual layer of the data.

GitHub: To host the project documentation, schema files, and the final SQL script.

5. Constraints & Assumptions
Data Integrity: We assume the Returns table is a complete record of all non-successful transactions.

Scope: This project focuses on operational efficiency and does not include marketing or human resources data at this stage.
