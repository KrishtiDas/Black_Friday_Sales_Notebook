# 🛒 Black Friday Sales Prediction: Exploratory Data Analysis & Feature Engineering

## 📌 Overview

This project performs **Exploratory Data Analysis (EDA), data preprocessing, and feature engineering** on the Black Friday retail sales dataset containing **550,068 customer purchase records**.

The analysis focuses on understanding customer purchasing behavior across demographics, product categories, and purchase amounts. The cleaned dataset is prepared for future **machine learning-based purchase prediction**.

## 💻 KAGGLE LINK :::: 
https://www.kaggle.com/code/krishtidas04/black-friday-sales-notebook

(for reference )

## 📂 Dataset
The dataset contains **550,068 rows and 12 columns**, including:

* Customer demographics — gender, age, occupation, marital status
* Location information — city category and years of stay in the current city
* Product information — product ID and product categories
* Purchase amount — target variable for future prediction

## 🧹 Data Preprocessing

### Initial Data Inspection

* Dataset size: **550,068 rows × 12 columns**
* Duplicate records: **0**
* Column names standardized to lowercase for cleaner and consistent coding.

### Feature Transformation

* Converted `stay_in_current_city_years` from categorical/string values into numerical values.
* Converted `"4+"` into `4` to make the feature completely numerical.
* Standardized categorical representations such as marital status.

### Missing Value Handling

Missing values were present only in the secondary product-category columns:

| Column               | Missing Values |
| -------------------- | -------------: |
| `product_category_1` |              0 |
| `product_category_2` |        173,638 |
| `product_category_3` |        383,247 |

Instead of dropping records or applying a global statistical value, a **group-based mode imputation strategy** was implemented.

A reusable `fill_nan_category` function was created to fill missing product categories based on the customer's **occupation group**, helping preserve the underlying category patterns.

**Result:** All **550,068 records** were retained.

## 📊 Exploratory Data Analysis

### 💰 Purchase Distribution

Purchase amounts were analyzed using distribution and box plots.

Key observations:

* Most transactions are concentrated around the **5,000–10,000** range.
* The dataset contains higher-value transactions representing premium purchases.
* Purchase amounts show variation across different customer and product segments.

### 👥 Gender Analysis

Male customers account for approximately **75% of transactions** and contribute substantially more to overall purchase volume.

However, the individual purchase distributions of male and female customers are relatively similar, suggesting that the difference in total spending is primarily driven by **transaction volume rather than dramatically different per-transaction spending**.

### 💍 Marital Status Analysis

Unmarried customers (`marital_status = 0`) generate a higher overall transaction volume than married customers (`marital_status = 1`).

Despite this difference in volume, the individual purchase distributions between the two groups remain broadly similar.

### 🛍️ Product Analysis

Analysis of `product_id` and product categories revealed that:

* Sales are concentrated among specific products and categories.
* A small number of products contribute substantially to overall transaction volume.
* Male customers account for the majority of purchases across major product categories.
* Several top-selling products appear consistently across different customer segments.

## 🔎 Key Insights

1. **Gender Dominance:** Male customers generate roughly 75% of transactions and account for a significantly larger share of total expenditure.
2. **Marital Status:** Unmarried customers contribute a higher overall purchase volume than married customers.
3. **Consistent Individual Spending:** Despite demographic differences in transaction volume, individual purchase distributions remain relatively similar.
4. **Product Concentration:** A limited number of products and categories dominate sales activity.
5. **Customer Segmentation:** Demographic and product-level features provide useful signals for understanding purchasing behavior.

## 🚀 Future Scope

The cleaned dataset, `bfs_clean_data.csv`, can be used as the foundation for machine learning models that predict customer purchase amounts.

Potential models include:

* Random Forest Regressor
* XGBoost
* LightGBM
* Gradient Boosting
* Neural Networks

Future work can include:

* Feature encoding and scaling
* Feature importance analysis
* Model training and hyperparameter tuning
* Cross-validation
* Purchase amount prediction
* Model performance comparison

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Kaggle Notebook**
* **Machine Learning**

## 📁 Project Output

The preprocessing pipeline produces:

`bfs_clean_data.csv`

This file contains the cleaned and feature-engineered dataset with missing categorical values handled and all original records preserved.

## 🎯 Conclusion

The analysis transforms a large and incomplete retail dataset into a structured dataset suitable for predictive modeling.

The EDA highlights important behavioral patterns, particularly the dominance of male and unmarried customer segments in transaction volume and the concentration of sales among specific product categories. These insights can help support **customer segmentation, targeted marketing, recommendation systems, and purchase prediction**.

**Key Takeaway:** While male and unmarried customers generate the highest transaction volumes, individual spending behavior is relatively consistent across demographic groups. Therefore, combining demographic information with product-level features can provide a stronger foundation for predicting customer purchase amounts.
