# Sales-Intelligence-Customer-Insights-Dashboard

An interactive **Power BI dashboard** built using the **NexusGoods E-commerce Dataset** to analyze sales performance, customer behavior, payment preferences, and order trends. The project leverages **Power Query**, **Star Schema Data Modeling**, and **DAX** to transform raw transactional data into actionable business insights.

---

##  Project Overview

Organizations often struggle with scattered sales data spread across multiple files, making it difficult to monitor business performance and identify growth opportunities.

This project consolidates raw e-commerce datasets into a structured Power BI model and provides an interactive dashboard for monitoring key business metrics in real time.

---

##  Business Objectives

* Analyze overall sales performance.
* Track key business KPIs.
* Understand customer purchasing behavior.
* Identify top-performing product categories.
* Analyze payment preferences.
* Monitor order fulfillment status.
* Visualize monthly sales trends.
* Enable interactive filtering for business users.

---

## 🛠️Tools & Technologies

* **Power BI Desktop**
* **Power Query (ETL)**
* **DAX (Data Analysis Expressions)**
* **Star Schema Data Modeling**
* **CSV Datasets**

---

##  Dataset

The project uses **9 related datasets**:

* Customers
* Orders
* Order Items
* Products
* Sellers
* Payments
* Reviews
* Product Category Translation
* Geolocation

---

##  ETL Process (Power Query)

The following transformations were performed before loading the data model:

* Imported multiple CSV files.
* Promoted first row as headers where required.
* Removed invalid and null records.
* Corrected data types.
* Converted date columns using locale settings.
* Validated data quality using Column Quality.
* Loaded clean data into the Power BI model.

---

##  Data Modeling

Designed a **Star Schema** to improve reporting performance.

### Fact Table

* Order Items

### Dimension Tables

* Customers
* Orders
* Products
* Sellers
* Payments
* Reviews
* Product Category Translation
* Date Table

Relationships were created using **One-to-Many (1:*)** cardinality with single-direction filtering.

---

##  Date Table

Created a dedicated Date Table to support time intelligence.

Included:

* Year
* Month
* Quarter
* Month Number
* Month-Year
* Month-Year Sort

---

## DAX Measures

Developed reusable DAX measures including:

* Total Sales
* Total Orders
* Total Customers
* Average Order Value (AOV)
* Average Review Score
* Total Payment Value
* Review Count

---

##  Dashboard Features

The dashboard includes:

* KPI Cards

  * Total Sales
  * Total Orders
  * Total Customers
  * Average Order Value
  * Average Review Score

* Top Product Categories by Sales

* Monthly Sales Trend

* Payment Type Distribution

* Order Status Distribution

* Customer Review Distribution

* Top Sellers by Sales

Interactive slicers allow filtering by:

* Product Category
* Payment Type
* Order Status

---

##  Key Business Insights

* Sales showed steady growth throughout 2017 and peaked in early 2018.
* Credit Card was the most preferred payment method.
* Most customers provided 4-star and 5-star reviews, indicating high customer satisfaction.
* Health & Beauty, Watches & Gifts, and Bed & Bath generated the highest sales.
* The majority of orders were successfully delivered, reflecting efficient order fulfillment.

---

##  Dashboard Preview

<img width="725" height="493" alt="Dashboard" src="https://github.com/user-attachments/assets/5ffa09ec-cc15-4bf8-9abf-e5ef2a7c58ee" />


## Project Structure

```
Sales-Intelligence-Customer-Insights-Dashboard/
│
├── Dashboard.png
├── NexusGoods_Sales_Dashboard.pbix
├── Dataset/
├── README.md
```

---

##  Skills Demonstrated

* Power BI Dashboard Development
* Power Query (ETL)
* Data Cleaning & Transformation
* Data Modeling (Star Schema)
* DAX Measures
* Data Visualization
* Business Intelligence Reporting
* Interactive Dashboard Design

---

##  Outcome

This project demonstrates the complete Power BI development lifecycle—from raw data preparation and modeling to interactive dashboard creation—helping stakeholders monitor sales performance, customer behavior, and business KPIs through an intuitive reporting solution.

##  Note

The Power BI (.pbix) file is larger than GitHub's web upload limit (25 MB).

If you'd like to review the complete Power BI project, please contact me via LinkedIn or email. The dashboard screenshot and complete project documentation are available in this repository.
