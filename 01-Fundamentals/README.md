# 01 - Power BI Fundamentals: Power Query & Data Modeling

This folder contains foundational Power BI exercises focused on importing raw data, cleaning and transforming datasets in **Power Query**, and building relational **Data Models**.

---

## 🛠️ Key Skills & Techniques Practiced

* **Data Ingestion:** Connecting Power BI Desktop to Excel workbooks and flat files.
* **Data Cleaning & Shaping:** Filtering rows, handling null values, changing data types, and standardizing column headers.
* **Transformations (Power Query):** 
  * Creating **Custom Columns** and **Conditional Columns** for business logic.
  * Grouping and aggregating data using **Group By**.
  * Reshaping tables with **Pivot** and **Unpivot** operations.
* **Combining Queries:** Merging (Joins) and Appending multiple tables into unified datasets.
* **Data Modeling:** Defining primary/foreign keys and configuring table relationships in Model View.

---

## 📂 Folder Contents

* `01-power-query-and-data-modeling/power-query-transformations-and-modeling.pbix` – Main Power BI Desktop file containing all Power Query steps and model relationships.
* `screenshots/` – Visual documentation of the Power Query Applied Steps and Data Model diagram.

---

## 📸 Visual Walkthrough

### 1. Data Model & Table Relationships
![Data Model Diagram](./screenshots/model-view.png)

### 2. Power Query Transformations (Applied Steps)
![Power Query Applied Steps](./screenshots/power-query-steps.png)

---

## 💡 Key Takeaways
* Performing data cleaning and shaping in **Power Query** upstream keeps the data model lightweight and improves report performance.
* Establishing clean **one-to-many relationships** in Model View prevents duplicate aggregations and ensures accurate filtering across tables.
