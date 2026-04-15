# 📊 Marketing Campaign Analysis Project

## 🧠 Project Overview
 
This project aims to analyze customer data to evaluate the effectiveness of marketing campaigns and identify the most purchased products.

The analysis includes:

* Exploratory Data Analysis (EDA)
* Statistical testing
* Data transformation
* Data modeling
* Interactive dashboard creation using Power BI

---

## 🎯 Objectives

* Understand customer behavior through data exploration
* Measure the impact of marketing campaigns on sales
* Identify top-performing products
* Build an interactive dashboard for business insights

---

## 🛠️ Tech Stack

* **Python**: pandas, numpy, scipy, matplotlib, seaborn
* **Power BI Desktop**: Power Query, Data Modeling, DAX
* **Version Control**: Git, GitHub

---

## 📁 Dataset Description

The dataset contains:

* Customer demographics (age, income, education, etc.)
* Purchase behavior (web, store, catalog)
* Campaign responses
* Product spending

---

# 🔍 Step 1: Exploratory Data Analysis (EDA)

### ✅ Key Tasks:

* Data loading and structure inspection
* Identifying variable types (numerical vs categorical)
* Descriptive statistics (mean, median, std, min, max)
* Detecting missing values and duplicates
* Data visualization (histograms, boxplots, bar charts)

### 📊 Key Insights:

* Campaign acceptance rate is low (~15%)
* Strong variability in customer income
* Presence of outliers in `Year_Birth`
* Some products (e.g., wines) dominate sales

---

# 🧹 Data Cleaning & Feature Engineering

### ✔ Handling Missing Values:

* Filled `Income` using median

### ✔ Outliers Treatment:

* Removed unrealistic ages

### ✔ New Features Created:

* `Age`
* `Children`
* `Total_Spending`
* `Total_Purchases`

---

# 📈 Step 2: Statistical Analysis

### 🧪 Tests Performed:

* **t-test**
  → Compare spending between customers who accepted campaigns vs not

* **ANOVA**
  → Compare performance across multiple campaigns

* **Chi-Square Test**
  → Analyze relationship between categorical variables (e.g., country vs response)

* **Correlation Analysis**
  → Identify relationships between variables

### 📌 Key Findings:

* Campaigns have a significant impact on spending (if p < 0.05)
* Income is strongly correlated with total spending
* Some campaigns perform better than others

---

# 🔄 Step 3: Data Transformation (Power Query)

### ✔ Transformations Applied:

* **Unpivot Campaigns** → Single campaign column
* **Unpivot Products** → Product + Amount
* **Unpivot Platforms** → Platform + Purchases

### ✔ Data Cleaning:

* Renamed columns
* Removed unnecessary fields
* Ensured correct data types

### ✔ Data Structure:

* Fact tables: Campaigns, Products, Platforms
* Dimension table: Customers

---

# 🧩 Step 4: Data Modeling (Power BI)

### 🔗 Relationships:

* Customers (1) → Campaigns (*)
* Customers (1) → Products (*)
* Customers (1) → Platforms (*)

### ⚙️ Model Validation:

* Tested using slicers and visuals
* Ensured filters propagate correctly

---

## 📊 DAX Measures

```DAX
Total Sales = SUM(Products[Amount])

Customers per Campaign = 
CALCULATE(
    DISTINCTCOUNT(Campaigns[ID]),
    Campaigns[Accepted] = 1
)

Total Purchases = SUM(Platforms[Purchases])

Campaign Success Rate = 
DIVIDE(
    SUM(Campaigns[Accepted]),
    COUNT(Campaigns[Accepted])
)

Avg Spending = 
DIVIDE(
    [Total Sales],
    DISTINCTCOUNT(Customers[ID])
)
```

---

# 📊 Step 5: Dashboard – Campaign Performance

### 📌 Key Visualizations:

* Number of customers per campaign
* Revenue by campaign and product
* Product sales distribution (stacked bar chart)
* Purchases by platform (Web, Store, Catalog)

### 🎛️ Features:

* Interactive slicers
* Dynamic filtering
* Clean and business-oriented design

---

# 💡 Business Insights

* Campaign effectiveness is relatively low → optimization needed
* High-income customers spend significantly more
* Certain products generate most of the revenue
* Platform preference impacts purchasing behavior

---

# 🚀 Recommendations

* Target high-income customers with personalized campaigns
* Focus marketing budget on top-performing campaigns
* Promote best-selling products
* Optimize underperforming channels

---

# 📦 Deliverables

* 📓 Python Notebook (EDA + Statistical Analysis)
* 📊 Power BI Dashboard
* 📁 Cleaned and transformed dataset

---

# 👨‍💻 Author

* Data Analyst Project
* Built with Python & Power BI
* MARRRA MOHAMED

---

# ⭐ If you found this project useful, feel free to star the repo!
"# Optimisation-et-analyse-des-performances-des-campagnes-marketing-" 
"# Optimisation-et-analyse-des-performances-des-campagnes-marketing" 
