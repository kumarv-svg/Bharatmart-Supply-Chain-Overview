
# Supply Chain Performance & Delay Analytics

### End-to-End Data Analytics Using Excel, MySQL & Power BI

## 1. Project Overview

An end-to-end data analytics project focused on evaluating BharatMart's supply chain performance across orders, procurement, inventory, suppliers, warehouses, shipments, and deliveries.

Using Excel, MySQL, and Power BI, the project identifies operational bottlenecks, delivery delays, inventory risks, and fulfillment gaps to support data-driven business decisions.

## 2. Business Problem Statement

Inefficiencies in procurement, inventory management, order fulfillment, and delivery can increase operational costs and reduce customer satisfaction.

The business needs to identify the reasons behind delivery delays, evaluate supplier and warehouse performance, and understand inventory shortages to improve overall supply chain efficiency.

## 3. Project Objectives

- Evaluate end-to-end supply chain performance.
- Identify delivery delays and operational bottlenecks.
- Measure supplier and warehouse reliability.
- Analyze inventory health, stockouts, and backorders.
- Evaluate OTIF and order fulfillment performance.
- Develop data-driven business recommendations.

## 4. Dataset Information

The project uses a simulated relational supply chain dataset covering the complete operational process.

**Dataset Tables:**

- Customers
- Products
- Suppliers
- Warehouses
- Orders
- OrderItems
- PurchaseOrders
- Inventory
- Shipments
- Carriers
- DeliveryEvents
- Calendar

## 5. Tools & Technologies

| Tool | Purpose |
|---|---|
| Excel | Data cleaning, KPI calculations, PivotTables, data validation, and exploration |
| MySQL | SQL queries and business analysis |
| Power Query | Data transformation |
| Power BI | Dashboard development and visualization |
| DAX | KPI calculations and measures |

## 6. Project Workflow

1. Data understanding and validation.
2. Data cleaning and preparation using Excel.
3. Exploratory Data Analysis using PivotTables.
4. Business analysis using MySQL.
5. Data modeling and transformation using Power Query.
6. KPI development using DAX.
7. Interactive dashboard development in Power BI.
8. Business insights and recommendations.

## 7. Data Cleaning & Preparation

Performed the following activities using Excel:

- Removed duplicate records.
- Handled missing values.
- Standardized categorical fields.
- Validated date and numerical data types.
- Checked inconsistent operational values.
- Validated relationships using common business keys.

## 8. Exploratory Data Analysis (EDA)

Used Excel PivotTables to investigate:

- Monthly order and sales performance.
- Regional order and supplier performance.
- Warehouse stockout analysis.
- ABC classification and inventory performance.
- Delivery performance by region and priority.
- Product category fulfillment and backorders.
- Warehouse operational performance.
- Monthly shipment and delivery performance.
- Carrier delivery and supplier performance overview.

## 9. SQL Analysis

Used MySQL to analyze relational supply chain data and investigate operational performance across orders, suppliers, inventory, shipments, and deliveries.

**SQL Concepts Applied:**

- Joins
- Aggregate Functions
- GROUP BY and ORDER BY
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Ranking

**Analysis Performed:**


**Analysis Performed:**

1. **Order Performance Analysis:** Calculated **total orders, total order value, and average order value (AOV)**, and analyzed monthly order volumes.
2. **Customer Purchase Analysis:** Identified customers who placed more than five orders and ranked the **top 10 customers** based on total order value.
3. **Product Demand Analysis:** Identified products with the highest total ordered quantities and calculated **product-level order fulfillment rates**.
4. **Regional Sales Analysis:** Identified regions generating the highest order value and compared order performance across regions.
5. **Supplier Performance Analysis:** Ranked suppliers by purchase order value, identified suppliers with the lowest on-time delivery performance, and analyzed supplier contributions to overall supply-chain delays.
6. **Regional Supplier Ranking:** Identified the **top three suppliers in each region** based on on-time delivery percentage using **SQL Window Functions**.
7. **Warehouse & Inventory Analysis:** Identified warehouses with the highest inventory value, calculated warehouse-level fill rates, and identified products at risk of stockouts.
8. **Overall Fulfillment Analysis:** Calculated BharatMart's overall **On-Time In-Full (OTIF) percentage** to evaluate supply-chain fulfillment performance.
9. **Carrier Performance Analysis:** Identified carriers with the highest delivery delay and damage rates.
10. **Inventory Risk Analysis:** Identified products at risk of stockouts to highlight potential inventory shortages.
11. **Product Ranking Analysis:** Identified the **top three products in each category** based on total ordered quantity using **SQL Window Functions**.
12. **Warehouse OTIF Comparison:** Compared warehouse-level OTIF percentages against the overall company OTIF percentage to identify underperforming warehouses.
13. **Customer Delivery Impact Analysis:** Identified the **10 customers most affected by delivery delays** to understand customer-level delivery issues.



**Dataset Limitation:**

Due to local MySQL Workbench limitations when handling the full dataset, a smaller representative dataset was used for SQL execution and validation. The same analytical logic can be applied to the complete dataset in a suitable database environment.

## 10. Dashboard & Visualizations

Developed an interactive **Executive Supply Chain Overview Dashboard** in Power BI.

### Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Orders | 10,000 |
| Total Order Value | ₹735.79M |
| Delayed Shipments | 4,276 |
| OTIF | 34.96% |
| On-Time Delivery | 57.24% |
| Fill Rate | 90.23% |
| Average Delay Days | 1.1 |
| Supplier On-Time | 57.22% |
| Backordered Quantity | 1.194M |

### Dashboard Visualizations

- Order Volume & Order Value Trend
- OTIF vs On-Time Delivery Trend
- Stockout Trend Over Time
- Warehouse OTIF Performance
- OTIF by Shipping Mode
- Inventory Health & Stock Exposure
- Product Category Fulfillment
- Delivery Delay by Event Type
- Supplier Reliability & Quality
- Shipment Delay Distribution

**Interactive Filters:** Date, Region, Priority, Sales Channel, ABC Classification, and City Tier.

## 11. Key Insights & Findings

- **Order Performance:** 10,000 orders with approximately ₹735.79M in total order value.
- **OTIF:** Only 34.96%, indicating significant order fulfillment and delivery performance gaps.
- **Delivery Performance:** 57.24% of shipments were delivered on time.
- **Shipment Delays:** 4,276 delayed shipments were identified.
- **Fill Rate:** 90.23%, indicating room for improvement in order fulfillment.
- **Supplier Reliability:** Supplier on-time delivery performance stands at 57.22%.
- **Backorders:** Approximately 1.194 million units are backordered, highlighting inventory availability risks.

## 12. Business Recommendations

- Improve OTIF by monitoring delivery timeliness and order completeness separately.
- Establish performance targets for suppliers with lower on-time delivery.
- Investigate recurring shipment delays and operational bottlenecks.
- Improve inventory replenishment to reduce stockouts and backorders.
- Monitor warehouse-level performance to identify inefficient operations.
- Evaluate shipping modes and carriers to improve delivery reliability.

## 13. Project Outcomes / Impact

- Developed an interactive dashboard for monitoring supply chain KPIs.
- Identified delivery, supplier, warehouse, and inventory performance gaps.
- Established measurable indicators for operational performance.
- Translated analytical findings into actionable business recommendations.
- Demonstrated an end-to-end data analytics workflow.

## 14. Limitations & Assumptions

- The project uses a simulated dataset and does not represent actual company performance.
- SQL analysis was performed using a smaller representative dataset.
- Analysis is limited to the available dataset fields and business rules.
- External factors such as weather, traffic, and geopolitical disruptions are not included.
- The analysis identifies patterns but does not establish direct causation.
- Real-time tracking and automated alerts are not implemented.

## 15. Future Improvements

- Implement demand forecasting using Python.
- Develop machine learning models for delivery delay prediction.
- Create supplier risk-scoring models.
- Integrate real-time shipment and inventory data.
- Implement automated alerts for delays and stockouts.
- Extend descriptive analytics into predictive analytics.
