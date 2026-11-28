# E-Commerce Retail Analytics Using Python

## Project Overview
This project focuses on performing end-to-end retail analytics on a real-world online retail dataset. The analysis explores sales performance, customer purchasing behavior, product performance, and revenue trends using Python.

The main objective is to transform raw retail transaction data into meaningful business insights that can support better business decisions.

## Objectives
- Analyze real-world e-commerce transaction data.
- Perform data cleaning and preprocessing.
- Calculate total revenue and average order value.
- Identify top-performing products and countries.
- Analyze customer purchasing behavior.
- Study monthly and daily sales trends.
- Generate meaningful business insights through visualizations.

## Dataset
**Dataset:** UCI Online Retail Dataset

**Source:** https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains online retail transactions from a UK-based online retailer.

**Important Columns:**
- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

### 1. Data Collection
Downloaded the Online Retail dataset and loaded it into Python using Pandas.

### 2. Data Exploration
- Examined dataset structure and dimensions.
- Checked column names and data types.
- Generated statistical summaries.

### 3. Data Cleaning
- Identified missing values.
- Removed duplicate records.
- Excluded cancelled transactions.
- Removed invalid quantities and prices.
- Converted invoice dates into datetime format.

### 4. Feature Engineering
Created a new Revenue column using:

**Revenue = Quantity × Unit Price**

### 5. Exploratory Data Analysis
Performed analysis on:
- Monthly revenue trends.
- Top 10 products by revenue.
- Top 10 countries by revenue.
- Top 10 customers by revenue.
- Revenue by day of the week.
- Average order value.
- Monthly order counts.

### 6. Data Visualization
Used Matplotlib and Seaborn to create visual
