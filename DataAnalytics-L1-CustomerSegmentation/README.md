# 👥 Customer Segmentation Analysis

## Oasis Infobyte – Data Analytics Internship

### Task 2: Customer Segmentation Analysis

---

## 📌 Project Overview

This project performs Customer Segmentation using RFM Analysis and K-Means Clustering on an Online Retail transaction dataset.

The objective is to group customers based on their purchasing behaviour and identify meaningful customer segments that can help businesses improve marketing, customer retention, engagement, and personalization strategies.

---

## 🎯 Objective

The main objectives of this project are:

- Analyse customer purchasing behaviour
- Clean and preprocess retail transaction data
- Create customer-level RFM features
- Analyse Recency, Frequency, and Monetary values
- Transform and standardize the data
- Determine an appropriate number of clusters using the Elbow Method
- Apply K-Means Clustering
- Identify meaningful customer segments
- Generate business recommendations for each segment

---

## 📂 Dataset

The project uses the **Online Retail Dataset**.

The dataset contains transaction-level retail information including:

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

The original dataset contains more than 541,000 transaction records.

---

## 🧹 Data Cleaning

Before performing customer segmentation, the dataset was cleaned by:

- Removing records with missing Customer IDs
- Removing duplicate records
- Removing cancelled transactions
- Removing non-positive quantities
- Removing non-positive unit prices
- Converting Customer IDs into an appropriate format
- Creating a `TotalPrice` feature

### Total Price

TotalPrice was calculated as:

`TotalPrice = Quantity × UnitPrice`

After cleaning, **4,338 unique customers** were available for customer segmentation.

---

## 📊 RFM Analysis

RFM Analysis was used to represent customer purchasing behaviour.

### Recency

Measures how recently a customer made a purchase.

Lower Recency indicates that the customer purchased more recently.

### Frequency

Measures the number of unique transactions made by a customer.

Higher Frequency indicates that the customer purchases more often.

### Monetary

Measures the total amount spent by a customer.

Higher Monetary value indicates a more valuable customer.

---

## 🔄 Data Transformation and Scaling

The RFM variables contained different ranges and skewed distributions.

To prepare the data for K-Means Clustering:

1. Log transformation was applied using `log1p()`.
2. StandardScaler was used to standardize the transformed RFM features.

This reduced the effect of highly skewed values and ensured that Recency, Frequency, and Monetary contributed on comparable scales during clustering.

---

## 📉 Elbow Method

The Elbow Method was used to determine an appropriate number of customer clusters.

K-Means models were evaluated for different values of K using Within-Cluster Sum of Squares (WCSS/Inertia).

Based on the elbow curve, **K = 3** was selected for the final customer segmentation model.

---

## 🤖 K-Means Clustering

K-Means Clustering was applied to the standardized RFM features.

The model divided **4,338 customers into three meaningful customer segments**.

---

## 👥 Customer Segments

### 🌟 Cluster 0 – High-Value / Loyal Customers

**Number of Customers:** 769

Average characteristics:

- Recency: **17.06 days**
- Frequency: **13.35 orders**
- Monetary Value: **7,898.46**

These customers purchase recently, purchase frequently, and generate the highest customer value.

---

### ⚠️ Cluster 1 – At-Risk / Low-Engagement Customers

**Number of Customers:** 1,872

Average characteristics:

- Recency: **167.36 days**
- Frequency: **1.35 orders**
- Monetary Value: **361.00**

These customers have not purchased recently and demonstrate low purchase frequency and spending.

---

### 📈 Cluster 2 – Regular / Potential Customers

**Number of Customers:** 1,697

Average characteristics:

- Recency: **44.20 days**
- Frequency: **3.38 orders**
- Monetary Value: **1,259.58**

These customers demonstrate moderate engagement and have the potential to become high-value customers.

---

## 💡 Business Recommendations

### High-Value / Loyal Customers

- Introduce VIP and loyalty reward programs
- Provide exclusive offers
- Offer early access to new products
- Provide personalized product recommendations
- Focus strongly on customer retention

### Regular / Potential Customers

- Use personalized promotions
- Introduce loyalty points
- Implement cross-selling strategies
- Recommend products based on purchase history
- Encourage customers to increase purchase frequency

### At-Risk / Low-Engagement Customers

- Launch customer re-engagement campaigns
- Provide win-back offers
- Use limited-time discounts
- Send personalized email reminders
- Investigate reasons for customer inactivity

---

## 📊 Key Results

| Segment | Customers | Avg Recency | Avg Frequency | Avg Monetary |
|---|---:|---:|---:|---:|
| High-Value / Loyal | 769 | 17.06 | 13.35 | 7,898.46 |
| At-Risk / Low-Engagement | 1,872 | 167.36 | 1.35 | 361.00 |
| Regular / Potential | 1,697 | 44.20 | 3.38 | 1,259.58 |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- K-Means Clustering
- RFM Analysis

---

## 📁 Project Structure

    DataAnalytics-L1-CustomerSegmentation/
    │
    ├── Data/
    │   └── Online Retail.xlsx
    │
    ├── Customer_Segmentation.ipynb
    ├── Customer_Segmentation_Results.csv
    └── README.md

---

## 📈 Project Workflow

    Online Retail Dataset
            ↓
       Data Inspection
            ↓
       Data Cleaning
            ↓
       RFM Analysis
            ↓
      Log Transformation
            ↓
       StandardScaler
            ↓
        Elbow Method
            ↓
     K-Means Clustering
            ↓
     Customer Segments
            ↓
     Business Insights
            ↓
      Recommendations

---

## 🏁 Conclusion

This project successfully used RFM Analysis and K-Means Clustering to segment 4,338 customers based on their purchasing behaviour.

Three meaningful customer groups were identified:

- High-Value / Loyal Customers
- Regular / Potential Customers
- At-Risk / Low-Engagement Customers

The results demonstrate how machine learning-based customer segmentation can help businesses develop targeted marketing campaigns, improve customer retention, identify growth opportunities, and make data-driven business decisions.

---

## 👨‍💻 Author

**Shreejay Jadhav**

Data Analytics Intern – Oasis Infobyte