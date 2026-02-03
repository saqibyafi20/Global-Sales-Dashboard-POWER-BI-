# Global Sales Analysis Dashboard (Power BI)
## 📌 Project Overview

This project presents an end-to-end Global Sales Analysis built using Microsoft Power BI.<br>
The dashboard analyzes yearly global sales performance across regions, customers, and time, focusing on sales trends, profitability, and business insights.<br>

The project demonstrates data modeling, DAX calculations, and interactive dashboard design, following industry best practices.<br>
## 🎯 Objectives

1) Analyze global sales and profit performance.<br>
2) Identify high-performing and low-performing regions.<br>
3) Track time-based trends using a custom calendar.<br>
4) Enable interactive decision-making using slicers and KPIs.

## 🛠 Tools & Technologies

1) Microsoft Power BI.<br>
2) DAX (Data Analysis Expressions).<br>
3) Data Modeling (Star Schema).<br>
4) Power Query (ETL).<br>

## 🗂 Data Model Design

The project follows a Fact & Dimension table approach for scalability and performance.<br>

🔹 Fact Table<br>
* Fact_Sales<br>
* Sales Amount<br>
* Profit<br>
* Quantity<br>
* Order Date<br>
* Customer ID<br>
* Product ID<br>
* Region<br>

🔹 Dimension Tables<br>

* Dim_Calendar (Custom Calendar Table)<br>
* Dim_Customer<br>
* Dim_Product<br>
* Dim_Region<br>
✔ Relationships were created in Model View using a star schema for optimal performance.<br>

## 📅 Custom Calendar Table

A custom calendar table was created to enable:<br>

* Year<br>
* Quarter<br>
* Month<br>
* Month Name<br>
* Day<br>
* Year-over-Year (YoY) analysis<br>
* Time intelligence calculations<br>
* This allows accurate trend analysis and KPI calculations.<br>
* 
## 📐 DAX Measures Created

Key measures created using DAX include:<br>

* Total Sales<br>
* Total Profit<br>
* Profit Margin (%)<br>
* Sales YoY Growth<br>
* Profit YoY Growth<br>
* These measures power KPIs, cards, and visuals across the dashboard.<br>

## 📊 Dashboard Features

Executive Overview Page<br>
* Total Sales<br>
* Total Profit<br>
* Profit Margin<br>
* YoY Growth KPIs<br>
* Interactive Visuals<br>
* Sales & Profit by Region<br>
* Monthly Sales Trends<br>
* High vs Low Performing Regions<br>
* Slicers<br>
* Year<br>
* Region<br>
* Product Category<br>
✔ Fully interactive and dynamic dashboard design.<br>

## 🔍 Key Business Insights

1) Certain regions contribute high sales but low profit, indicating pricing or cost issues.<br>
2) A small number of regions generate majority of total profit.<br>
3) Sales show seasonal patterns, with peak performance in specific months.<br>
4) YoY growth highlights consistent improvement in selected markets, while others show decline.<br>

## 💡 Business Recommendations

1) Focus on high-margin regions for expansion.<br>
2) Review pricing and cost structure in low-profit regions.<br>
3) Leverage seasonal trends for targeted marketing campaigns.<br>
4) Optimize product strategy based on region-wise performance.<br>

## 🚀 What This Project Demonstrates

1) Strong understanding of Power BI fundamentals.<br>
2) Real-world data modeling & DAX usage.<br>
3) Ability to generate business-driven insights.<br>
4) Dashboard design with executive storytelling.<br>

## Author:
Saqib Yafi
   
