# Top 500 Cities – Data Analysis Project

## 📌 Project Overview
This project performs exploratory data analysis (EDA), data cleaning, and feature engineering on the **Top 500 Cities** dataset.  
The goal is to prepare a clean and enriched dataset suitable for further analytical or machine learning tasks.

---

## 📂 Dataset
- **Source**: Top_500_cities.csv  
- **Description**: Contains global city rankings, scores, and performance-related indicators.
- **Size**: 500 rows × multiple numeric and categorical features.

---

## 🔍 Exploratory Data Analysis (EDA)
The following analyses were performed:
- Dataset structure inspection (shape, data types)
- Missing value analysis
- Distribution analysis using histograms and boxplots
- Correlation analysis using a heatmap

### Key Findings:
- No duplicate rows were found.
- Some categorical columns contain missing values.
- Numeric features show skewed distributions and outliers.
- Global Ranking is negatively correlated with Current Score, as expected.

---

## 🧹 Data Cleaning
- Removed duplicate rows.
- Filled missing numeric values using median.
- Filled missing categorical values using mode.
- Standardized column names for consistency.

---

## 🛠 Feature Engineering
- One-hot encoding applied to selected categorical variables.
- Created ratio-based features from numeric columns.
- Applied quantile-based binning to numeric features.
- Generated a final dataset ready for modeling.

---

## 📁 Project Structure
