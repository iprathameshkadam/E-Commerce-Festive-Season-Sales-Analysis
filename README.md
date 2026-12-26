# E-Commerce-Festive-Season-Sales-Analysis
Analysed 11,200+ festive-season online retail transactions in Python to clean messy order data and pinpoint the highest-value buyer segments, top regions, and peak product categories, helping teams optimise marketing spend and inventory planning


An exploratory data analysis (EDA) project built with **Python** to uncover customer demographics, regional demand patterns, and top-performing product categories from festive-season online retail sales data.

---

## 📌 Problem Statement

During festive sale periods, e-commerce platforms process thousands of orders across diverse demographics, occupations, and states. Without structured analysis, marketing and merchandising teams struggle to identify which customer segments actually drive revenue and which product categories warrant higher inventory and ad spend.

**Solution:** Cleaned raw transaction records and performed demographic, geographic, and category-level EDA using **Pandas, NumPy, Matplotlib, and Seaborn** to surface actionable buyer personas and revenue drivers.

---

## 📁 Dataset Overview

The dataset (`E-Commerce Festive Season Sales Data.xlsx`) contains **11,251** initial records across **15** columns (**11,239** clean rows across **13** columns after removing blank fields and null amounts)[cite: 3].

### 🧾 Key Columns
- **`User_ID` / `Cust_name`:** Customer identifier and name
- **`Product_ID` / `Product_Category`:** Unique product code and category (e.g., Food, Clothing, Electronics, Auto)
- **`Gender` / `Age Group` / `Age` / `Marital_Status`:** Customer demographic details
- **`State` / `Zone`:** Geographic location of the order
- **`Occupation`:** Buyer's industry/sector (e.g., IT, Healthcare, Aviation)
- **`Orders`:** Number of units ordered
- **`Amount`:** Total purchase value (₹)[cite: 3]

---

## 🔧 Project Workflow

### 1. Data Cleaning & Preparation
- Dropped empty/unrelated system columns (`Status` and `unnamed1`).
- Identified and removed **12** rows with missing `Amount` values.
- Converted `Amount` from `float` to `int` for cleaner aggregation and reporting[cite: 3].

### 2. 📊 Exploratory Data Analysis (EDA)
- **Gender:** Compared order counts and total revenue across Male vs. Female shoppers.
- **Age Group:** Analysed purchasing volume and total spending across age brackets (`0-17` to `55+`).
- **State:** Ranked the **top 10 states** by both order volume and total revenue.
- **Marital Status:** Evaluated buyer distribution and spending split across marital status and gender.
- **Occupation:** Measured order volume and total spend across customer industries.
- **Product Category:** Identified top-performing categories by order count and sales amount[cite: 3].

---

## 💡 Key Findings & Conclusion

- **Gender & Age:** Female shoppers accounted for a larger share of orders and higher total spending than male shoppers, led by the **26–35** age group.
- **Top Regions:** **Uttar Pradesh, Maharashtra, and Karnataka** generated the highest order volume and total sales.
- **Top Sectors:** Buyers working in the **IT, Healthcare, and Aviation** sectors were the strongest revenue contributors.
- **Core Buyer Persona:** Married women aged 26–35 residing in Uttar Pradesh, Maharashtra, and Karnataka—primarily employed in IT, Healthcare, and Aviation—represent the highest-value customer segment, demonstrating the strongest purchasing propensity across the **Food, Clothing, and Electronics** categories[cite: 3].

---

## 👨‍💻 About the Author

Hey, I’m **Prathamesh Kadam** — an aspiring Data Analyst & AI/Data Science Engineer.

- 💼 **LinkedIn:** [Prathamesh Kadam](https://www.linkedin.com/in/iamprathamz/)
- 💻 **GitHub:** [@iprathameshkadam](https://github.com/iprathameshkadam)

---
