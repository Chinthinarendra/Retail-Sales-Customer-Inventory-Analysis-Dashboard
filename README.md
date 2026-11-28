# Retail-business-performance-Dashboard
An interactive Power BI report that analyzes sales, customer, and inventory performance for an e-commerce business. Data is modeled as a star schema, with a transaction fact table linked to customer and product dimensions and a date table, and sourced from a MySQL database.
## Project Preview
Retail Business Performance
![Project Preview](dashboard1.png)
Customer Performance Analysis
![Project Preview](dashboard2.png)
Inventory Performance Analysis
![Project Preview](dashboard3.png)
### What the project is
This is an end-to-end Data Analytics project that uses a MySQL database and Microsoft Power BI to analyse retail business performance.
The project focuses on analysing sales revenue, profitability, customer purchasing behaviour and inventory levels. Data is stored and managed in MySQL, where SQL queries are used to extract, clean, validate and analyse the data. Power BI is then connected to MySQL to create interactive dashboards that present business insights through KPIs, charts, tables and slicers.
### What data or topic it covers
This project covers Retail Sales, Customer Behaviour and Inventory Management Analysis using retail business data stored in a MySQL database and visualised through Power BI dashboards.
The project focuses on three major areas:
1. Retail Sales & Business Performance
- Total Revenue and Total Profit.
- Profit Percentage and Average Order Value.
- Total Orders and Sales Performance.
- Product Category and Subcategory Analysis.
- Revenue by Sales Channel (Online, Retail Store, B2B Portal and Phone Order).
- Top 10 Products based on Revenue, Profit and Quantity Sold.
2. Customer Behaviour & Performance
- Total Customer Count.
- Customer Distribution by Gender.
- Customer Segmentation by Age Groups (18–75).
- Revenue and Orders by Gender.
- Customer Ratings Analysis.
- Purchasing Behaviour across Product Categories.
3. Inventory Management
- Total Products and Total Inventory Level.
- Current Inventory Level.
- Product-wise Inventory Comparison.
- Inventory Distribution by Sales Channel.
- Total Sold Quantity by Product Category.
- Stock Availability and Inventory Performance.
4. Data dimensions covered:
- Customer information
- Product categories and subcategories
- Sales transactions
- Order dates
- Sales channels
- Revenue and profit
- Inventory and sold quantities
- Customer demographics and ratings
Transforming retail business data into meaningful insights to understand sales trends, customer purchasing patterns, product profitability and inventory performance, supporting data-driven business decisions.

## From Data to Dashboard
The project follows an end-to-end data analytics workflow, starting with raw retail data and transforming it into meaningful business insights through MySQL and Power BI.
## Project workflow:
- Data Collection:Gathered retail business data containing customer details, product information, sales transactions and inventory records.
- Database Management:Stored and organised the retail dataset in MySQL using structured tables and relationships.
- Data Cleaning:Used SQL queries to identify and handle duplicate records, missing values, inconsistent data and invalid entries.
- Data Validation:Performed SQL checks to ensure data accuracy, consistency and reliability.
- Exploratory Data Analysis (EDA):Used SQL queries, aggregations and joins to analyse sales trends, customer behaviour, product profitability and inventory performance.
- Power BI Integration:Connected the MySQL database to Power BI and transformed the data using Power Query.
- Dashboard Development:Created three interactive dashboards using DAX measures, KPIs, charts, tables and slicers.
- Business Insights:Identified sales performance, profitable product categories, customer purchasing patterns and inventory trends to support business decisions.
- Technology flow: MySQL → SQL Analysis → Power Query → DAX → Power BI Dashboards → Business Insights

### Source Data
- Tabledata1
![Source Data](table1-data.png)
- Tabledata2
![Source Data](table2-data.png)
- Tabletdata3
![Source Data](table3-data.png)
- Tabledata4
![Source Data](table4-data.png)

### Dashboard Features
- Interactive KPI cards for Revenue, Profit, Orders and Customers.
- Sales and profitability analysis by product category.
- Customer segmentation by age and gender.
- Product-wise inventory performance analysis.
- Sales channel performance comparison.
- Dynamic slicers for Year, Month, Quarter and Product Category.
- DAX measures and interactive visualisations.
- Drill-down and cross-filtering for detailed analysis.

## Files Included

| File | Description |
|---|---|
| `DASHBOARD-supply-chain.pbix` | Completed power bi dashboard |
| `dashboard1.png` | Preview of the dashboard |
| `table1,2,3,4-data.png` | Preview of the source data |
| `README.md` | Project documentation |

## How to Download and Use

1. Download `DASHBOARD-supply-chain.pbix`.
2. Open the powerbi file using Microsoft Powerbi.
3. Navigate to the dashboard worksheet.
4. Use the available filters and slicers to explore the results.

[Download the Powerbi Dashboard](DASHBOARD-supply-chain.pbix)

## Tools and Skills

**Tools:**

- MySQL – Database Management
- SQL – Data Cleaning, Validation & Analysis
- Microsoft Power BI – Dashboard Development
- Power Query – Data Transformation
- DAX – Measures and KPI Calculations
- Microsoft Excel – Data Handling

**Technical Skills:**

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Data Validation
- SQL Joins & Aggregate Functions
- Data Visualisation
- Business Intelligence
- KPI Development
- Analytical Reporting
