# 🛒 E-Commerce Sales Analytics | End-to-End Data Engineering & Business Intelligence Project

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-Database-orange?logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Spark-PySpark-E25A1C?logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/Databricks-Data%20Engineering-red?logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/Delta%20Lake-Storage-blue" />
  <img src="https://img.shields.io/badge/Architecture-Medallion-success" />
  <img src="https://img.shields.io/badge/Dashboard-AI%2FBI-purple" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" />
</p>

**Project Domain:** E-Commerce | Data Engineering | Sales Analytics | Business Intelligence

**Programming Languages:** Python | SQL

**Technologies:** Databricks | PySpark | Apache Spark | Delta Lake

**Architecture:** Medallion Architecture – Bronze | Silver | Gold

**Data Engineering Methods:** Data Ingestion | Data Transformation | Data Cleaning | Data Validation | Data Aggregation | Data Quality Checks

**Analytics Methods:** SQL Queries | KPI Calculation | Revenue Analysis | Customer Analysis | Product Performance Analysis | Payment Analysis

**Visualization:** Databricks AI/BI Dashboard

---

## 📌 1. Project Overview

The **E-Commerce Sales Analytics** project focuses on transforming e-commerce sales data into structured, analytics-ready information and presenting meaningful business insights through an interactive Gold Layer dashboard.

The project demonstrates an end-to-end data engineering and analytics workflow using the Medallion Architecture.

Raw e-commerce data is organized into three processing layers:

- **Bronze Layer:** Stores the ingested raw data.
- **Silver Layer:** Processes and standardizes data, performs validation, and handles duplicate or rejected records.
- **Gold Layer:** Creates business-oriented analytical datasets for reporting and dashboard development.

The Gold Layer contains analytical datasets covering delivered orders, city-wise sales, category-wise sales, product performance, and payment analysis.

These datasets support business reporting through an AI/BI dashboard containing sales KPIs, revenue trends, product rankings, payment analysis, and order lifecycle metrics.

### Main Project Highlights

- End-to-end e-commerce sales analytics workflow.
- Medallion Architecture implementation.
- Bronze, Silver, and Gold data layers.
- Data cleaning and validation.
- Duplicate and rejected record checks.
- SQL-based analytical aggregations.
- City-wise and category-wise revenue analysis.
- Product performance and ranking.
- Payment method analysis.
- Order status and delivery performance analysis.
- Gold Layer AI/BI dashboard.

## 🎯 2. Project Objectives

- Build an end-to-end e-commerce analytics workflow.
- Understand the Medallion Architecture.
- Organize raw, cleaned, and aggregated data into separate layers.
- Transform raw sales information into structured datasets.
- Perform data standardization and validation.
- Identify duplicate records and rejected data.
- Develop Gold Layer analytical tables.
- Calculate important business KPIs.
- Analyze revenue and order trends.
- Understand city-wise sales performance.
- Identify top-performing and low-performing products.
- Analyze payment methods and revenue contribution.
- Monitor order lifecycle and delivery performance.
- Develop a dashboard for business reporting and decision-making.

## 🛠️ 3. Technologies and Tools Used

| Category | Technologies |
|---|---|
| Programming Languages | Python, SQL |
| Data Processing | Apache Spark, PySpark |
| Data Engineering Platform | Databricks |
| Storage Format | Delta Lake |
| Architecture | Medallion Architecture |
| Data Transformation | Spark SQL, PySpark |
| Data Analysis | SQL Aggregations |
| Data Quality | Validation, Duplicate Checks |
| Data Visualization | Databricks AI/BI Dashboard |
| Version Control | Git, GitHub |

### Key Technologies Explained

**Python:** Used for programming and data engineering workflows.

**SQL:** Used for querying, filtering, aggregating, and analyzing structured sales data.

**PySpark:** Used for distributed data processing and transformations.

**Apache Spark:** Provides the processing engine for working with structured datasets.

**Databricks:** Provides the environment for data engineering, analytics, and dashboard development.

**Delta Lake:** Supports reliable data storage and management in the data pipeline.

**Medallion Architecture:** Organizes data into Bronze, Silver, and Gold layers to support progressive data refinement.

## 🏗️ 4. Data Engineering Architecture – Medallion Architecture

The project follows the Medallion Architecture, which organizes data processing into three layers.

<details>
<summary><strong>Bronze Layer – Raw Data Ingestion</strong></summary>

The Bronze Layer is the initial stage of the data pipeline.

**Purpose:**
- Ingest raw e-commerce sales data.
- Preserve the original ingested records.
- Maintain a source layer for downstream processing.

**Dashboard Information:**
- Bronze Records: 3,000

</details>

<details>
<summary><strong>Silver Layer – Data Cleaning and Transformation</strong></summary>

The Silver Layer prepares raw data for analytical processing.

**Processing activities:**
- Data standardization.
- Data validation.
- Duplicate record checks.
- Clean record preparation.
- Rejected record identification.

**Dashboard Information:**
- Clean Silver Records: 3,000
- Rejected Records: 0
- Duplicate Order IDs: 0

</details>

<details>
<summary><strong>Gold Layer – Business-Ready Analytics</strong></summary>

The Gold Layer contains aggregated and analytics-ready datasets used for business reporting.

**Gold Tables:**

| Gold Table | Purpose |
|---|---|
| `gold_delivered_orders` | Delivered order information and sales analysis |
| `gold_city_sales` | City-wise sales aggregation |
| `gold_category_sales` | Category-wise sales and units analysis |
| `gold_product_sales` | Product-level sales and performance analysis |
| `gold_payment_analysis` | Payment method and revenue analysis |

These tables provide the data foundation for the E-Commerce Sales Analytics dashboard.

</details>

### Overall Data Pipeline

```text
           Raw E-Commerce Data
                    |
                    v
          BRONZE LAYER
          Raw Data Ingestion
                    |
                    v
          SILVER LAYER
       Cleaning and Standardization
       Validation and Duplicate Checks
                    |
                    v
           GOLD LAYER
       Business-Level Aggregations
                    |
        -------------------------
        |          |            |
        v          v            v
      City      Product      Payment
      Sales     Analysis     Analysis
        |          |            |
        -------------------------
                    |
                    v
          AI/BI DASHBOARD
                    |
                    v
          Business Insights
```

## 📊 5. Gold Layer Dashboard – Executive Overview

The dashboard provides an executive-level overview of e-commerce sales performance.

### Key Performance Indicators (KPIs)

The following values are taken from the project dashboard.

| KPI | Result |
|---|---:|
| Total Orders | 3,000 |
| Delivered Orders | 2,316 |
| Cancelled Orders | 419 |
| Pending Orders | 265 |
| Total Revenue (Delivered) | ₹38.75M |
| Average Order Value | ₹16.73K |
| Units Sold | 5,798 |
| Delivery Rate | 77.2% |
| Cancellation Rate | 14.0% |

**Important Metric Definitions:**

- Total Orders includes all order statuses.
- Total Revenue represents delivered orders only.
- Average Order Value is displayed as ₹16.73K.
- Delivery Rate represents the delivered proportion of orders.
- Cancellation Rate represents the cancelled proportion of orders.

## 📈 6. Sales Analysis – Revenue and Trends

The Sales Analysis section focuses on understanding revenue distribution and sales trends.

### 6.1 Revenue by City

Analyzes revenue generated across different cities.

**Business Questions:**
- Which cities generate higher revenue?
- How does revenue vary across locations?
- Which cities contribute less to overall sales?

### 6.2 Monthly Revenue Trend

Displays monthly revenue performance over time.

**Business Questions:**
- How does revenue change month by month?
- Which months show higher revenue?
- Are there visible changes in sales performance over time?

### 6.3 Revenue by Category

Analyzes revenue generated by different product categories.

**Business Questions:**
- Which categories generate the highest revenue?
- Which categories contribute less to sales?
- How is revenue distributed across categories?

### 6.4 Units Sold by Category

Measures the quantity of products sold across different categories.

**Business Questions:**
- Which categories have higher sales volumes?
- Which categories contribute more units?
- How does product demand differ by category?

### 6.5 Delivered Orders by City

Analyzes delivered order distribution across different cities.

**Business Questions:**
- How many orders are delivered in each city?
- Which cities contribute more delivered orders?
- How does delivery distribution vary geographically?

## 🏆 7. Product Performance Analysis

The Product Performance section provides insights into product-level sales and revenue.

### 7.1 Top 10 Products by Revenue

Identifies the ten products generating the highest revenue.

**Purpose:**
- Identify high-revenue products.
- Understand product-level sales performance.
- Support product prioritization.

### 7.2 Bottom 10 Products by Revenue

Identifies the ten products generating comparatively lower revenue.

**Purpose:**
- Identify lower-performing products.
- Understand differences in product revenue.
- Support further product performance analysis.

### 7.3 Product Revenue Ranking

Provides a ranked product-level summary.

The dashboard includes:

| Metric | Description |
|---|---|
| Product | Product name |
| Category | Product category |
| Revenue | Revenue generated by the product |
| Orders | Number of orders |
| Units Sold | Quantity sold |

This analysis helps understand how individual products contribute to overall e-commerce sales.

## 💳 8. Payment Analysis

The Payment Analysis section examines customer payment preferences and their contribution to sales.

### 8.1 Revenue by Payment Mode

Analyzes total revenue generated through different payment methods.

### 8.2 Orders by Payment Mode

Displays the number of orders associated with each payment method.

### 8.3 Average Order Value by Payment Mode

Compares average order value across payment methods.

### 8.4 Payment Contribution Percentage

Shows the percentage contribution of each payment method to revenue.

**Business Questions:**
- Which payment modes generate higher revenue?
- Which payment modes are used for more orders?
- How does average order value vary by payment method?
- What percentage of revenue comes from each payment mode?

## 📦 9. Order Lifecycle and Status Analysis

This section monitors order distribution and delivery performance.

### 9.1 Order Status Distribution

Visualizes the distribution of orders across:

- Delivered
- Cancelled
- Pending

### 9.2 Orders by Status

Compares the number of orders in each lifecycle category.

### 9.3 Delivery Rate

<details>
<summary><strong>Delivery Rate – 77.2%</strong></summary>

The dashboard reports a delivery rate of 77.2%.

It indicates the proportion of total orders that reached the delivered status.

</details>

### 9.4 Cancellation Rate

<details>
<summary><strong>Cancellation Rate – 14.0%</strong></summary>

The dashboard reports a cancellation rate of 14.0%.

It indicates the proportion of total orders classified as cancelled.

</details>

These metrics help monitor order fulfillment and identify areas for operational improvement.

## 🧹 10. Data Quality and Reconciliation

Data quality is an important part of the analytics pipeline.

The dashboard includes a reconciliation check to compare the raw, clean, and rejected records.

### Data Quality Results

| Data Quality Metric | Result |
|---|---:|
| Bronze Rows | 3,000 |
| Clean Silver Rows | 3,000 |
| Rejected Rows | 0 |
| Duplicate Order IDs | 0 |
| Reconciliation Status | Passed |

### Data Quality Checks

- Raw record count verification.
- Clean record count verification.
- Rejected record monitoring.
- Duplicate order ID validation.
- Bronze-to-Silver reconciliation.

**Dashboard Result:** The displayed reconciliation check passed, with 3,000 Bronze rows, 3,000 clean Silver rows, zero rejected rows, and zero duplicate order IDs.

## 📊 11. Business Insights

The dashboard helps answer important business questions.

| Analysis Area | Business Value |
|---|---|
| Revenue Analysis | Understand overall sales performance |
| City Analysis | Compare revenue across geographical locations |
| Category Analysis | Identify revenue-generating categories |
| Product Analysis | Understand top and bottom product performance |
| Payment Analysis | Evaluate customer payment preferences |
| Order Lifecycle | Monitor delivered, cancelled, and pending orders |
| Delivery Performance | Measure delivery effectiveness |
| Data Quality | Monitor record consistency and validation |

### Key Observations from the Dashboard

- The dashboard reports 3,000 total orders.
- Delivered orders account for 2,316 records.
- Total delivered revenue is ₹38.75M.
- The average order value is ₹16.73K.
- Units sold total 5,798.
- Delivery rate is 77.2%.
- Cancellation rate is 14.0%.
- The displayed data quality reconciliation passed.

These metrics provide an overview of sales performance, customer purchasing activity, order fulfillment, and data quality.

## 🔄 12. End-to-End Project Workflow

The project follows a structured data engineering and analytics workflow:

1. Understand the e-commerce business requirements.
2. Identify the source sales datasets.
3. Ingest raw records into the Bronze Layer.
4. Standardize and validate records in the Silver Layer.
5. Perform duplicate and rejected record checks.
6. Create Gold Layer analytical datasets.
7. Calculate sales and operational metrics.
8. Analyze revenue by city and category.
9. Analyze product-level performance.
10. Analyze payment methods and order statuses.
11. Develop the Gold Layer AI/BI dashboard.
12. Interpret the results and identify business insights.

## 📁 13. Gold Layer Tables

The project dashboard references the following Gold Layer datasets:

```text
Gold Layer
│
├── gold_delivered_orders
│
├── gold_city_sales
│
├── gold_category_sales
│
├── gold_product_sales
│
└── gold_payment_analysis
```

These datasets organize business-ready information for different analytical requirements.

## ⚙️ 14. Tools and Methods Practiced

### Data Engineering

- Data ingestion.
- Data transformation.
- Data standardization.
- Data validation.
- Duplicate detection.
- Rejected record handling.
- Layered data processing.
- Business-level aggregation.

### SQL and Analytics

- Data filtering.
- Grouped aggregations.
- Revenue calculations.
- Order count calculations.
- Average order value.
- Category-wise analysis.
- City-wise analysis.
- Product ranking.
- Payment contribution.
- Order status analysis.
- KPI development.

### Dashboard Development

- KPI cards.
- Bar charts.
- Line charts.
- Donut charts.
- Revenue ranking tables.
- Order lifecycle visualizations.
- Data quality indicators.

## 📁 15. Repository Structure

```text
E-Commerce-Sales-Analytics/
│
├── ECOMMERCE_SALES_DATABASE.sql
│
├── E-Commerce Sales Analytics _ Gold Layer Dashboard.pdf
│
└── README.md
```

The SQL script and dashboard PDF are included as the repository's visible deliverables. The complete Databricks notebooks and pipeline source files are not represented in this repository listing.

## 🚀 16. Future Enhancements

- Add detailed customer segmentation.
- Develop customer retention analysis.
- Implement advanced sales forecasting.
- Add product recommendation analytics.
- Introduce inventory performance monitoring.
- Analyze delivery delays and operational efficiency.
- Add more data quality validation rules.
- Implement automated pipeline monitoring.
- Add more interactive dashboard filters.
- Expand the Gold Layer with customer-level analytical datasets.

## 🎓 17. Learning Outcomes

Through this project, I gained practical experience in:

- Understanding end-to-end data engineering workflows.
- Applying the Medallion Architecture.
- Working with Bronze, Silver, and Gold data layers.
- Understanding data ingestion and transformation.
- Performing data cleaning and validation.
- Working with SQL and PySpark concepts.
- Creating analytics-ready Gold Layer datasets.
- Developing business-oriented KPIs.
- Analyzing sales and revenue performance.
- Understanding product and payment analytics.
- Monitoring order lifecycle metrics.
- Interpreting business dashboards.
- Converting structured data into meaningful business insights.

## 👩‍💻 18. Author

**Sony Kommu**  
Artificial Intelligence and Machine Learning

- **GitHub:** [github.com/kommusony](https://github.com/kommusony)
- **LinkedIn:** [Sony Kommu](https://www.linkedin.com/in/kommu-sony-b02544335/)

## ⭐ 19. Acknowledgement

This project represents my practical learning journey in Data Engineering, SQL, PySpark, Databricks, and Business Intelligence.

It helped me understand how raw e-commerce data can be transformed into structured, analytics-ready datasets using a layered data architecture and presented through business-focused dashboards.

---

<p align="center">
  <strong>Turning E-Commerce Data into Actionable Business Insights! 🚀</strong>
</p>

<p align="center">
  If you find this project useful, please consider giving this repository a ⭐.
</p>
