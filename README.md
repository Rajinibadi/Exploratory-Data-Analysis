# Exploratory-Data-Analysis
 exploratory data analysis (EDA) on the Titanic dataset using Python.It includes handling missing values, encoding categorical variables, scaling numerical features, visualizing distributions and outliers, and identifying survival patterns based on gender, class, and age.
# 🛳️ Titanic Dataset - Exploratory Data Analysis (EDA)

This repository performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python libraries like **Pandas**, **Seaborn**, **Matplotlib**, and **NumPy**.

## 📌 Objective
To explore and visualize patterns in the Titanic dataset and gain insights into factors affecting passenger survival.

---

## 📊 Steps Performed

1. **Loading the Dataset**
   - Read data from Titanic-Dataset.csv
   - Inspected initial records using df.head()

2. **Data Summary**
   - Checked datatypes and null values with df.info()
   - Computed summary statistics (mean, median, std, etc.)
   - Identified missing values using df.isnull().sum()`

3. **Visualizations**
   - **Missing Value Heatmap**: To identify where data is missing.
   - **Histograms**: For Age and Fare distributions.
   - **Boxplots**: For detecting outliers.
   - **Count Plots**: For categorical features like Sex, Pclass, Embarked.
   - **Correlation Matrix Heatmap**: To find relationships between features.

4. **Key Insights**
   - Females and 1st class passengers had higher survival rates.
   - Passengers with higher fare were more likely to survive.
   - Age and Fare showed significant outliers.
   - Cabin column had many missing values.
   - Embarked had very few missing entries (just 2).
---

## 📁 Folder Contents

- Titanic-Dataset.csv – Raw Titanic data.
- titanic_eda.ipynb – Python notebook with all visualizations and code.
---

## 🔧 Libraries Used

- pandas
- numpy
- seaborn
- matplotlib.pyplot

---

## ✅ Final Note

This EDA serves as a foundational step before building any machine learning model. Understanding data helps in better preprocessing and model performance.

---

