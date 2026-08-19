# 📊 Exploratory Data Analysis on Retail Sales Data

## Oasis Infobyte – Data Analytics Internship

### Task 1: EDA on Retail Sales Data

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on a retail sales dataset to identify sales patterns, understand customer behaviour, analyse product category performance, and generate actionable business insights.

The project was completed as part of the **Oasis Infobyte Data Analytics Internship**.

---

## 🎯 Objective

The main objective of this project is to analyse retail transaction data and extract meaningful insights that can support business decision-making.

The analysis focuses on:

- Understanding the structure and quality of the dataset
- Performing descriptive statistical analysis
- Analysing monthly and quarterly sales trends
- Understanding customer demographics
- Evaluating product category performance
- Identifying relationships between numerical variables
- Generating actionable business recommendations

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Dataset

The retail sales dataset contains **1,000 transaction records**.

### Dataset Features

- Transaction ID
- Date
- Customer ID
- Gender
- Age
- Product Category
- Quantity
- Price per Unit
- Total Amount

---

## 🧹 Data Preparation

The following data preparation steps were performed:

- Inspected dataset shape and structure
- Checked column data types
- Checked for missing values
- Checked for duplicate records
- Converted the `Date` column to datetime format
- Validated transaction amounts
- Inspected categorical values
- Created Month and Quarter features
- Created customer Age Groups for demographic analysis

---

## 📊 Exploratory Data Analysis

### 1. Descriptive Statistics

Calculated descriptive statistics for numerical variables, including:

- Mean
- Median
- Mode
- Standard Deviation

---

### 2. Time Series Analysis

Sales performance was analysed over time using:

- Monthly Sales Trend
- Quarterly Sales Trend

---

### 3. Customer Demographics Analysis

Customer behaviour was analysed based on:

- Age-group distribution
- Revenue by age group
- Gender distribution
- Revenue by gender

---

### 4. Product Category Analysis

Product performance was evaluated using:

- Units sold by product category
- Revenue by product category
- Category performance comparison

---

### 5. Correlation Analysis

A correlation heatmap was created to understand relationships between:

- Age
- Quantity
- Price per Unit
- Total Amount

---

### 6. Additional Analysis

Revenue was also compared across **Product Category and Gender** to understand differences in purchasing behaviour between customer groups.

---

## 📈 Key Findings

- **May 2023** recorded the highest monthly sales.
- **Q4 2023** was the highest-performing quarter.
- Customers aged **51–60** generated the highest revenue.
- **Clothing** was the best-selling product category by quantity, with **894 units sold**.
- **Electronics** generated the highest total revenue at **156,905**.
- `Price per Unit` showed a strong positive correlation of **0.85** with `Total Amount`.
- `Quantity` showed a moderate positive correlation of **0.37** with `Total Amount`.
- Customer `Age` showed almost no linear relationship with `Total Amount`, with a correlation of approximately **-0.06**.

---

## 💡 Business Recommendations

### 1. Strengthen the Electronics Strategy

Electronics generated the highest total revenue. The business should maintain strong inventory availability and consider targeted promotions, premium-product campaigns, and product bundles to increase revenue further.

### 2. Capitalise on Clothing Demand

Clothing recorded the highest sales volume with **894 units sold**. Promotions, seasonal campaigns, cross-selling, and bundle offers could help convert this strong demand into greater revenue.

### 3. Target the 51–60 Customer Segment

Customers aged **51–60** generated the highest revenue. Targeted marketing campaigns, personalised offers, and loyalty programmes could be developed for this valuable customer segment.

### 4. Prepare for High-Sales Periods

May 2023 and Q4 2023 showed particularly strong sales performance. The business should investigate the factors contributing to these periods and use the findings for inventory planning and promotional scheduling.

### 5. Balance Sales Volume with Product Value

`Price per Unit` has a strong positive relationship with transaction revenue. Therefore, the business should balance high-volume products with higher-value products rather than focusing only on the number of units sold.

---

## ⚠️ Dataset Limitations

The dataset contains product category information but does not contain individual product names or product IDs.

Therefore, a top-10 individual product analysis could not be performed reliably. Product performance was instead analysed at the category level using total units sold and total revenue.

The dataset date range also includes an incomplete 2024 period, so comparisons involving January 2024 or Q1 2024 should be interpreted cautiously.

---

## 📌 Overall Results

- **Total Transactions:** 1,000
- **Total Revenue:** 456,000
- **Total Units Sold:** 2,514
- **Product Categories:** 3
- **Highest Revenue Category:** Electronics
- **Best-Selling Category by Quantity:** Clothing
- **Highest Revenue Age Group:** 51–60

---

## 📁 Project Structure

```text
DataAnalytics-L1-EDARetailSales/
│
├── Data/
│   └── retail_sales_dataset.csv
│
├── images/
│   ├── monthly_sales_trend.png
│   ├── quarterly_sales_trend.png
│   ├── age_group_revenue.png
│   ├── gender_revenue.png
│   ├── category_sales.png
│   ├── category_revenue.png
│   ├── correlation_heatmap.png
│   └── category_gender_revenue.png
│
├── EDA_Retail_Sales.ipynb
│
└── README.md