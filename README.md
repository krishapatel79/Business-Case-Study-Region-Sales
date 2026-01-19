# 📊 Regional Sales Data Analysis Dashboard

## Project Overview
This project focuses on analyzing **regional sales performance** using **SQL** and visualizing insights through an **interactive business dashboard**.  
The goal is to understand sales trends, regional performance, product contribution, order behavior, and sales agent effectiveness to support **data-driven business decisions**.

## Tools & Technologies
- **SQL (MySQL / PostgreSQL compatible)**
- **Power BI**
- **Relational Sales Dataset (RegionalSales2025)**

## Dataset Description
The dataset contains transactional sales data with the following key fields:
- `OrderID`
- `Date`
- `Region` (East, West, North, South)
- `Category` (Electronics, Accessories)
- `ProductName`
- `SalesAgent`
- `CustomerID`
- `OrderStatus` (Completed, Cancelled, Returned)
- `TotalAmount`

## Dashboard Features

### KPI Cards
- **Total Completed Sales**: ~1 Billion
- **Total Cancellations**: 2004 orders
- **Total Returns**: 2026 orders
- **Average Order Value (AOV)**: ₹76.64K

### Visualizations
- **Matrix / Heatmap**: Region vs Category Sales
- **Stacked Bar Chart**: Order Status by Region
- **Line Chart**: Monthly Sales Trend (Completed Orders)
- **Donut Chart**: Product-wise Sales Contribution
- **Top Sales Agents Panel**
- **Interactive Filters**:
  - Region
  - Category
  - Sales Agent

## Key Business Insights

### Sales Performance
- **Electronics** contribute ~96.45% of total revenue.
- **Accessories** contribute ~3.55% of total revenue.
- **Laptop** is the top-performing product (~44% of total sales).

### Regional Insights
- Sales are evenly distributed across regions, with **East and South slightly leading**.
- **North region** shows the highest cancellation percentage (~10.64%).
- **West region** has the highest return percentage (~10.07%).

### Monthly Trend
- Sales show a **stable upward trend** with a noticeable peak in **December**.
- Minor dip observed during mid-year months.

### Returns & Loss Analysis
- **Laptop** is the most returned product across all regions.
- Highest revenue loss due to returns observed in:
  - West
  - South
  - East

###  Sales Agent Performance
Top 5 Sales Agents by Completed Revenue:
1. Neha
2. Amit
3. Simran
4. Ravi
5. Pooja

## SQL Analysis Highlights

Key SQL operations performed:
- Revenue aggregation by **Region, Category, Product**
- **Order status distribution** (Completed, Cancelled, Returned)
- **Monthly sales trend analysis**
- **Customer return behavior** (frequent return customers)
- **Sales agent performance ranking**
- **Category contribution percentage**
- **Average Order Value calculation**

## Business Value
- Identifies **high-performing regions and products**
- Highlights **return & cancellation risk areas**
- Supports **inventory optimization**
- Improves **sales agent performance tracking**
- Enables **strategic planning using data**

##  Conclusion
This project demonstrates strong skills in:
- SQL-based data analysis
- Business-oriented KPI design
- Interactive dashboard development
- Insight-driven storytelling