# 🪔 Diwali Sales Analysis – Python

## 📊 Project Overview

This project performs an **Exploratory Data Analysis (EDA)** of Diwali sales data using Python.

The analysis focuses on understanding customer purchasing behavior and identifying the customer segments, locations, occupations, and product categories that contribute most to sales.

The project analyzes sales based on factors such as:

* Gender
* Age Group
* State
* Marital Status
* Occupation
* Product Category
* Product ID
* Orders
* Sales Amount

The objective is to extract meaningful business insights from the sales data and identify the customer profiles and product categories with higher purchasing activity.

---

## 🎯 Business Objectives

The main objectives of this analysis are to:

* Understand customer purchasing behavior.
* Analyze sales performance by gender.
* Identify the age group contributing the most to sales.
* Analyze sales and order volume across states.
* Understand purchasing behavior based on marital status.
* Analyze customer distribution across occupations.
* Identify the highest-performing product categories.
* Identify the most frequently ordered products.
* Determine the customer segments with stronger purchasing power.
* Generate actionable insights from the sales data.

---

## 🗂️ Dataset

The project uses the **Diwali Sales Data.csv** dataset.

The dataset contains customer, demographic, geographic, occupational, product, order, and sales information.

### Key Dataset Fields

* `User_ID` – Unique customer identifier
* `Cust_name` – Customer name
* `Product_ID` – Product identifier
* `Gender` – Customer gender
* `Age Group` – Customer age category
* `Age` – Customer age
* `Marital_Status` – Customer marital status
* `State` – Customer state
* `Occupation` – Customer occupation
* `Product_Category` – Product category
* `Orders` – Number of orders
* `Amount` – Sales amount

---

## 🛠️ Tools & Technologies

* **Python**
* **Jupyter Notebook**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**

---

## 🔄 Data Preparation

The following data preparation steps were performed in the notebook:

### 1. Data Loading

The dataset was imported using Pandas:

```python
pd.read_csv('Diwali Sales Data.csv', encoding='unicode_escape')
```

### 2. Removing Unnecessary Columns

The following columns were removed because they were not required for the analysis:

* `Status`
* `unnamed1`

### 3. Missing Value Analysis

Missing values were identified using Pandas and their counts were examined.

Rows containing missing values were subsequently removed from the dataset.

### 4. Data Type Conversion

The `Amount` column was converted to integer format to support numerical analysis and aggregation.

### 5. Descriptive Statistics

Descriptive statistics were generated for the dataset and for key numerical fields including:

* Age
* Orders
* Amount

---

## 🔍 Exploratory Data Analysis

### 👩 Gender Analysis

The analysis compares the number of buyers and total purchasing amount between male and female customers.

The analysis shows that:

* Female customers represent the larger buyer group.
* Female customers also have higher purchasing power than male customers in the analyzed dataset.

---

### 🎂 Age Group Analysis

Customer purchasing behavior was analyzed across different age groups.

The analysis identifies the **26–35 age group** as the strongest customer segment.

The analysis also shows that females within this age group represent a particularly strong purchasing segment.

---

### 📍 State-Wise Analysis

The analysis evaluates both:

* Total number of orders
* Total sales amount

across different states.

The analysis identifies the following states as the leading contributors:

1. **Uttar Pradesh**
2. **Maharashtra**
3. **Karnataka**

These states show strong performance in both order volume and total sales.

---

### 💍 Marital Status Analysis

Customer purchasing behavior was analyzed based on marital status and gender.

The analysis indicates that **married customers, particularly women, represent a strong purchasing segment** and demonstrate higher purchasing power in the dataset.

---

### 💼 Occupation Analysis

The project analyzes customer distribution and sales amount across different occupations.

The analysis identifies customers working in the following sectors as strong contributors to purchasing activity:

* IT
* Healthcare
* Aviation

These occupations represent important customer segments for the business.

---

### 🛍️ Product Category Analysis

Product categories were analyzed based on the number of products sold and total sales amount.

The strongest product categories identified in the analysis include:

1. **Food**
2. **Clothing**
3. **Electronics**

These categories represent major contributors to product sales.

---

### 📦 Product-Level Analysis

The project also analyzes `Product_ID` based on the number of orders.

The analysis identifies the **top 10 most-ordered products**, helping identify products with comparatively high demand.

---

## 📈 Key Findings

The analysis produced the following major findings:

### 1. Gender

Female customers are the dominant buyer group and demonstrate higher purchasing power compared with male customers.

### 2. Age

Customers in the **26–35 age group** are the strongest purchasing segment, with females representing a particularly important customer group.

### 3. Geography

**Uttar Pradesh, Maharashtra, and Karnataka** are the leading states in terms of orders and sales.

### 4. Marital Status

Married customers, particularly women, show stronger purchasing activity in the analyzed dataset.

### 5. Occupation

Customers working in **IT, Healthcare, and Aviation** are among the stronger purchasing segments.

### 6. Product Categories

**Food, Clothing, and Electronics** are among the leading product categories based on the analysis.

### 7. Product Demand

The notebook also identifies the **top 10 products by order volume**, providing an indication of products with higher customer demand.

---

## 💡 Business Insights

The analysis suggests that the business could focus on the following customer segments:

* Married women
* Customers aged 26–35
* Customers located in Uttar Pradesh, Maharashtra, and Karnataka
* Customers working in IT, Healthcare, and Aviation

From a product perspective, **Food, Clothing, and Electronics** represent important categories based on the analyzed sales data.

These customer and product segments can be considered when planning targeted marketing campaigns, promotions, product recommendations, and customer-focused sales strategies.

---

## 🧠 Final Customer Profile

Based on the analysis performed in the notebook, the strongest customer profile identified is:

> **Married women in the 26–35 age group, particularly from Uttar Pradesh, Maharashtra, and Karnataka, working in IT, Healthcare, or Aviation, with a higher likelihood of purchasing products from the Food, Clothing, and Electronics categories.**

---

## 📁 Repository Structure

```text
diwali-sales-analysis-python/
│
├── README.md
│
├── Dataset/
│   └── Diwali Sales Data.csv
│
└── Project/
    └── main_Diwali_Sales_Analysis.ipynb
```

---

## 🚀 Skills Demonstrated

* Python Programming
* Exploratory Data Analysis
* Data Cleaning
* Data Preprocessing
* Missing Value Handling
* Data Type Conversion
* Pandas
* NumPy
* Matplotlib
* Seaborn
* GroupBy Analysis
* Aggregation
* Customer Segmentation
* Sales Analysis
* Data Visualization
* Business Insights
* Data Storytelling

---

## 📌 Conclusion

This project uses Python-based Exploratory Data Analysis to understand customer purchasing behavior and sales patterns in the Diwali sales dataset.

The analysis examines customer demographics, geography, marital status, occupation, product categories, and product-level order volume.

The findings indicate that **married women in the 26–35 age group**, particularly customers from **Uttar Pradesh, Maharashtra, and Karnataka** and those working in **IT, Healthcare, and Aviation**, represent important purchasing segments.

The analysis also identifies **Food, Clothing, and Electronics** as major product categories.

Overall, the project demonstrates how Python and data visualization can be used to transform raw sales data into meaningful business insights that can support customer targeting, product strategy, and marketing decisions.
.
