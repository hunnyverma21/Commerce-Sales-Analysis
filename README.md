# E-Commerce Sales Analysis

## 📌 Project Overview

This project analyzes an e-commerce sales dataset using Python, Pandas,
NumPy, and Matplotlib. The goal is to clean raw sales data, perform
exploratory data analysis, calculate important business metrics,
visualize sales patterns, and extract useful business insights.

## 🎯 Objectives

-   Load and understand e-commerce sales data
-   Clean and prepare the dataset
-   Analyze sales, quantity, customers, and orders
-   Identify top-performing products and categories
-   Analyze sales by state and payment method
-   Study monthly sales trends
-   Create meaningful data visualizations
-   Generate business insights from the analysis

## 🛠️ Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Jupyter Notebook

## 📂 Project Structure

``` text
Ecommerce_Sales_Analysis/
│
├── data/
│   ├── raw/
│   │   └── ecommerce_sales_raw.csv
│   │
│   └── cleaned/
│       └── ecommerce_sales_cleaned.csv
│
├── notebooks/
│   └── ecommerce_sales_analysis.ipynb
│
├── README.md
└── requirements.txt
```

## 📊 Dataset

The dataset contains 1,000 e-commerce orders with 12 original columns.

### Main Columns

  Column           Description
  ---------------- ----------------------------
  Order_ID         Unique order identifier
  Order_Date       Date of the order
  Customer_ID      Unique customer identifier
  Product          Product purchased
  Category         Product category
  Quantity         Number of units purchased
  Unit_Price       Price per unit
  Discount         Discount applied
  Sales            Final sales amount
  Payment_Method   Method used for payment
  City             Customer city
  State            Customer state

During analysis, additional columns were created:

-   `Month`
-   `Month_Name`
-   `Year`
-   `Gross_Sales`

## 🔄 Analysis Workflow

``` text
Raw Data
   ↓
Load CSV
   ↓
Data Inspection
   ↓
Data Cleaning
   ↓
Feature Creation
   ↓
Exploratory Data Analysis
   ↓
Business Metrics
   ↓
Data Visualization
   ↓
Business Insights
```

## 🧹 Data Cleaning

The following steps were performed:

-   Converted `Order_Date` to datetime format
-   Checked for missing values
-   Checked for duplicate records
-   Checked unique order IDs
-   Verified quantities and prices
-   Reviewed categories, states, and payment methods
-   Removed duplicate rows where necessary
-   Created additional analytical columns

## 📈 Key Analysis

The project calculates:

-   Total Sales
-   Average Order Value
-   Total Quantity Sold
-   Total Orders
-   Total Customers
-   Total Gross Sales
-   Sales by Category
-   Quantity by Category
-   Sales by Product
-   Sales by State
-   Sales by Payment Method
-   Monthly Sales

## 📊 Visualizations

The project includes:

1.  Sales by Category
2.  Top 10 Products by Sales
3.  Monthly Sales Trend
4.  Sales by State
5.  Payment Method Distribution
6.  Category-wise Sales Distribution

## 💡 Business Insights

The analysis is used to identify:

-   Best-performing product category
-   Best-selling products
-   Highest-revenue state
-   Most-used payment method
-   Highest-sales month
-   Overall sales performance
-   Customer purchasing patterns
-   Impact of discounts on sales

## 🚀 How to Run the Project

### 1. Install required libraries

``` bash
pip install pandas numpy matplotlib jupyter
```

### 2. Open Jupyter Notebook

``` bash
jupyter notebook
```

### 3. Open

``` text
notebooks/ecommerce_sales_analysis.ipynb
```

### 4. Run the notebook cells in order

Make sure the raw CSV is located at:

``` text
data/raw/ecommerce_sales_raw.csv
```

## 📌 Learning Outcomes

Through this project, I practiced:

-   Pandas DataFrame operations
-   CSV data handling
-   Data cleaning
-   Datetime manipulation
-   GroupBy analysis
-   Aggregation
-   Sorting and filtering
-   KPI calculation
-   Exploratory Data Analysis
-   Matplotlib visualization
-   Business-oriented data interpretation

## 👨‍💻 Author

**Hunny**

B.Tech Computer Science (AI/ML) Student

## ⭐ Conclusion

This project demonstrates an end-to-end Python data analysis workflow,
starting from raw e-commerce data and progressing through cleaning,
analysis, visualization, and business insights. It serves as a practical
portfolio project for developing data analyst skills.
