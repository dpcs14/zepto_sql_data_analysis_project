# zepto_sql_data_analysis_project
Project on Zepto inventory management using PostgreSql. 
---

# 📦 Zepto Inventory Data Analysis using PostgreSQL

## 📌 Project Overview

This project focuses on analyzing **Zepto’s inventory dataset** sourced from Kaggle using **PostgreSQL**.
The objective is to perform **end-to-end data analysis** — from schema design and data cleaning to generating **business-driven insights** using SQL queries.

The analysis simulates a **real-world retail inventory scenario**, helping stakeholders understand pricing, discounts, stock availability, revenue potential, and product value.

---

## 🧰 Tools & Technologies

* **Database:** PostgreSQL
* **Language:** SQL
* **Dataset Source:** Kaggle (Zepto Inventory Dataset)
* **Version Control:** Git & GitHub

---

## 📊 Dataset Description

The dataset contains product-level inventory details such as:

* Product name & category
* MRP and discounted selling price
* Discount percentage
* Available quantity
* Weight (in grams)
* Stock availability status

---

## 📊 Dataset Source
- Kaggle: [Zepto Inventory Dataset](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset)

---
## 🗂️ Database Schema

```sql
CREATE TABLE zepto (
    sku_id SERIAL PRIMARY KEY,
    category VARCHAR(120),
    name VARCHAR(150) NOT NULL,
    mrp NUMERIC(8,2),
    discountPercent NUMERIC(5,2),
    availableQuantity INTEGER,
    discountedSellingPrice NUMERIC(8,2),
    weightIngms INTEGER,
    outOfstock BOOLEAN,
    quantity INTEGER
);
```

---

## 🔍 Data Exploration

Key exploratory steps performed:

* Total row count analysis
* Sampling records for structure understanding
* Identifying **NULL values**
* Exploring unique product categories
* Analyzing **in-stock vs out-of-stock** products
* Detecting duplicate product names across multiple SKUs

---

## 🧹 Data Cleaning

To ensure data accuracy and consistency:

* Removed products with **MRP = 0**
* Converted price values from **paise to rupees**
* Validated pricing and discount fields

```sql
DELETE FROM zepto WHERE mrp = 0;

UPDATE zepto
SET mrp = mrp / 100.0,
    discountedSellingPrice = discountedSellingPrice / 100.0;
```

---

## 📈 Business Questions & Insights

### 1️⃣ Top 10 Best-Value Products (Highest Discount %)

Identified products offering maximum discounts to highlight customer value deals.

---

### 2️⃣ High-MRP Products That Are Out of Stock

Highlighted premium products (MRP > ₹300) that are unavailable, signaling potential **lost revenue opportunities**.

---

### 3️⃣ Estimated Revenue by Category

Calculated total revenue per category using:

```
discountedSellingPrice × availableQuantity
```

Helps prioritize **high-performing categories**.

---

### 4️⃣ Premium Products with Low Discounts

Identified products priced above ₹500 but offering <10% discount — useful for **pricing strategy analysis**.

---

### 5️⃣ Categories with Highest Average Discounts

Top 5 categories providing the best average discounts, helping evaluate **promotional strategies**.

---

### 6️⃣ Best Value Products by Price per Gram

Calculated **price per gram** for products above 100g to identify the most cost-effective items.

---

### 7️⃣ Product Segmentation by Weight

Products categorized as:

* **Low:** < 1kg
* **Medium:** 1kg–5kg
* **Bulk:** > 5kg

Useful for **logistics and packaging decisions**.

---

### 8️⃣ Total Inventory Weight per Category

Calculated total inventory weight to support **warehouse planning and supply chain optimization**.

---

## 🧠 Key Learnings

* Hands-on experience with **PostgreSQL schema design**
* Real-world **data cleaning and transformation**
* Writing **optimized SQL queries** for analytics
* Translating raw data into **actionable business insights**
* Understanding **retail inventory and pricing dynamics**

---

## 🚀 How to Run This Project

1. Download the dataset from Kaggle
2. Import the CSV into PostgreSQL
3. Create the table using the provided schema
4. Execute the SQL queries in sequence

---
