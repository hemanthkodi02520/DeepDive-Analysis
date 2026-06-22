# Task 3: Deep-Dive Analysis & Interactive Dashboarding

## Overview

This project was completed as part of the ApexPlanet Data Analytics Internship Program (Task 3). The objective of this task was to perform a deep-dive business analysis and develop an interactive dashboard using Power BI.

## Project Objective

The goal of this project is to:

* Define and track key business KPIs.
* Perform customer segmentation analysis.
* Identify sales trends and customer behavior patterns.
* Build an interactive dashboard for business decision-making.

## Dataset Information

The dataset contains sales transaction records with the following fields:

* Order ID
* Order Date
* Customer ID
* Customer Name
* Age
* Gender
* Region
* Product Category
* Product Name
* Quantity
* Unit Price
* Sales Amount
* Customer Type

Total Records: 1000

## Key Performance Indicators (KPIs)

### 1. Total Sales

Measures total revenue generated from all transactions.

Formula:
Total Sales = SUM(Sales_Amount)

### 2. Total Orders

Measures the total number of orders placed.

Formula:
Total Orders = COUNT(Order_ID)

### 3. Total Customers

Measures the number of unique customers.

Formula:
Total Customers = DISTINCTCOUNT(Customer_ID)

### 4. Average Order Value

Measures the average revenue generated per order.

Formula:
Average Order Value = Total Sales / Total Orders

### 5. Average Customer Age

Measures the average age of customers.

Formula:
Average Age = AVERAGE(Age)

## Deep-Dive Analysis: Customer Segmentation

Customer segmentation was performed using Customer Type.

Segments:

* New Customers
* Regular Customers
* Premium Customers

The analysis helps understand customer distribution and purchasing behavior across different customer groups.

## Dashboard Features

The Power BI dashboard includes:

### KPI Cards

* Total Sales
* Total Orders
* Total Customers
* Average Order Value
* Average Customer Age

### Visualizations

* Monthly Sales Trend (Line Chart)
* Sales by Region (Bar Chart)
* Sales by Product Category (Column Chart)
* Customer Type Distribution (Pie Chart)

### Interactive Filters

* Region
* Order Date
* Product Category

## Key Insights

* Sales performance can be monitored across different regions.
* Product categories contribute differently to overall revenue.
* Customer segmentation provides insights into customer distribution.
* Interactive filtering enables dynamic business analysis.

## Tools Used

* Power BI Desktop
* Microsoft Excel
* GitHub

## Repository Contents

* Dataset
* Power BI Dashboard (.pbix)
* Dashboard Screenshots
* README.md
* Project Documentation

## Conclusion

This project demonstrates the use of Power BI for KPI tracking, customer segmentation, and interactive dashboard development. The dashboard provides actionable insights that support data-driven business decisions.
