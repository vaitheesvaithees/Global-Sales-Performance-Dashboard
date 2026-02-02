# 🌍 Global Sales Performance Dashboard

## 📌 Project Overview
This project analyzes *global sales data* to evaluate overall business performance across regions, countries, segments, and product categories.  
The dashboard provides actionable insights into *sales, profit, orders, quantity, and year-over-year (YOY) growth*.

---

## 🎯 Business Objectives
- Track total sales, profit, and orders globally
- Analyze performance by region, country, and segment
- Identify top-performing categories and products
- Measure YOY growth to understand business trends
- Support strategic decision-making using data insights

---

## 📊 Dashboard Preview
![Global Sales Performance Dashboard](DASHBOARD.jpg)

---

## 📈 Key KPIs
- *Total Orders*
- *Total Quantity Sold*
- *Total Sales*
- *Average Sales*
- *Total Profit*
- *YOY Growth %*

---

## 📉 Key Visuals & Insights

### 🔹 Sales by Segment
Analyzes sales contribution from:
- Consumer  
- Corporate  
- Home Office  

Helps identify the most profitable customer segment.

---

### 🔹 Sales & Profit by Country
Compares *total sales and profit* across countries to identify:
- High-revenue markets  
- Low-profit or loss-making regions  

---

### 🔹 Sales by Region
Visualizes sales distribution across:
- Central  
- North  
- South  

Supports regional performance analysis.

---

### 🔹 Sales by Category
Shows contribution of:
- Furniture  
- Office Supplies  
- Technology  

Helps understand product demand and revenue drivers.

---

### 🔹 Year-Over-Year (YOY) Growth
Tracks sales growth trends over multiple years to evaluate:
- Business expansion
- Seasonal or market fluctuations

---

## 🧮 DAX Measures Used

```DAX
TOTAL_SALES = SUM('ORDERSDATA'[Sales])
TOTAL_PROFIT = SUM(ORDERSDATA[Profit])
Total Quantity = SUM(ORDERSDATA[Quantity])
Total Orders = DISTINCTCOUNT(ORDERSDATA[Order_ID])
YOY = 
VAR CY=SUM(ORDERSDATA[Sales])
VAR PY=CALCULATE(SUM(ORDERSDATA[Sales]),SAMEPERIODLASTYEAR(dimdate[Date].[Date]))
RETURN
DIVIDE(CY-PY,PY)

---

## ✅ Conclusion
The Global Sales Performance Dashboard provides a comprehensive view of business performance across regions, countries, segments, and product categories. By analyzing key metrics such as total sales, profit, orders, quantity, and YOY growth, stakeholders can quickly identify high-performing markets and areas that require improvement.

This dashboard supports data-driven decision-making by highlighting sales trends, profitability patterns, and regional contributions, enabling organizations to optimize strategy, improve operational efficiency, and drive sustainable growth.