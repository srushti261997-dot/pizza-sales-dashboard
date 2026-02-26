# 🍕 Pizza Sales Dashboard – Power BI Project

## 📌 Project Overview

The **Pizza Sales Dashboard** is an interactive Power BI report designed to analyze pizza sales performance.
It provides insights into revenue, orders, quantity sold, top-selling pizzas, and sales trends over time.

This dashboard helps stakeholders:

* Monitor business performance
* Identify top & low-performing products
* Track sales growth
* Make data-driven decisions

---

## 📊 Dashboard Preview

*(You can upload screenshots of your dashboard here in GitHub)*

Example Sections:

* KPI Cards
* Sales Trend Analysis
* Category Performance
* Top & Bottom Selling Pizzas
* Order Distribution

---

## 🗂️ Dataset Information

**Database Table:** `[dbo].[pizza_sales]`
**Main Columns Used:**

* Order ID
* Order Date
* Pizza Name
* Pizza Category
* Pizza Size
* Quantity
* Unit Price
* Total Price

---

## 📈 Key Metrics (DAX Measures)

### 1️⃣ Total Revenue

```DAX
Total Revenue = SUM(pizza_sales[total_price])
```

### 2️⃣ Total Orders

```DAX
Total Orders = DISTINCTCOUNT(pizza_sales[order_id])
```

### 3️⃣ Total Quantity Sold

```DAX
Total Quantity = SUM(pizza_sales[quantity])
```

### 4️⃣ Average Order Value

```DAX
Avg Order Value = DIVIDE([Total Revenue], [Total Orders], 0)
```

### 5️⃣ Sales Growth %

```DAX
Sales Growth % = 
DIVIDE(
    [Total Revenue] - [Last Year Revenue],
    [Last Year Revenue],
    0
)
```

---

## 📊 Dashboard Features

### 🔹 KPI Cards

* Total Revenue
* Total Orders
* Total Quantity
* Average Order Value

### 🔹 Charts Used

* Line Chart → Sales Trend by Date
* Bar Chart → Sales by Category
* Column Chart → Sales by Size
* Top 5 & Bottom 5 Pizzas
* Monthly & Yearly Comparison

### 🔹 Slicers

* Order Date
* Pizza Category
* Pizza Size

---

## 🎯 Business Insights

* Identifies peak sales months
* Shows best-performing pizza categories
* Helps understand customer preferences
* Tracks revenue growth trends

---

## 🛠️ Tools & Technologies Used

* **Power BI Desktop**
* **DAX**
* **Power Query**
* **SQL Server (SSMS)**

---

## 🚀 How to Use This Project

1. Download the `.pbix` file from this repository.
2. Open in Power BI Desktop.
3. Refresh data source (if connected to SQL Server).
4. Interact with slicers and visuals.

---

## 📌 Future Improvements

* Add Profit Margin analysis
* Add Forecasting
* Add Customer Segmentation
* Add Drill-through pages

---

## 📷 Suggested Screenshots to Add

You should add:

* Main Dashboard Page
* Sales Trend Page
* Top/Bottom Pizza Page

---

If you want, I can also give you:

* ✅ A more **professional GitHub-ready version**
* ✅ A **resume project description (3–4 lines)**
* ✅ A **LinkedIn project description**
* ✅ A version with **icons and badges**
* ✅ A complete project structure format**

Tell me where you want to use it (GitHub / Resume / LinkedIn). 😊
