# 📊 Sales Data Cleaning and Analysis with Python

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas">
  <img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy">
  <img src="https://img.shields.io/badge/Matplotlib-Data%20Visualization-orange">
</p>

## 📌 Project Overview

This project demonstrates a complete data cleaning and exploratory analysis workflow using Python.

The original dataset intentionally contained several data quality issues, such as inconsistent text formatting, duplicated records, missing values, invalid numeric values, and dates stored in multiple formats.

The objective was to transform the raw dataset into a clean and reliable dataset suitable for analysis and visualization.

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib

---

## 🧹 Data Cleaning Process

The following transformations were performed:

* Standardized product and state names.
* Converted uppercase and lowercase text to a consistent format.
* Removed leading and trailing spaces.
* Corrected inconsistent product names.
* Replaced state abbreviations with their full names.
* Removed missing values (NaN).
* Removed duplicate records.
* Converted dates from different formats into a valid datetime format.
* Standardized date separators.
* Converted negative quantities and prices into positive values.
* Created a new **Revenue** column using:

```python
Revenue = Quantity × Unit Price
```

---

## 📈 Exploratory Data Analysis

The project includes analyses such as:

* Most frequent products
* Product sales quantity
* Product revenue
* State with the highest number of sales
* Unit price distribution
* Most common prices
* Maximum product price

---

## 📊 Visualizations

The following charts were generated using Matplotlib:

* Product Revenue
* Quantity Sold by Product
* Sales by State

---

## 📂 Output Files

After processing the data, the project generates:

* Clean CSV dataset
* Product Revenue chart
* Product Sales chart
* Sales by State chart

---

Learning Objectives

This project was developed to strengthen practical skills in:

* Data Cleaning
* Data Transformation
* Exploratory Data Analysis (EDA)
* Data Visualization
* Working with Pandas DataFrames
* Feature Creation
* Business Metrics

---

 Future Improvements

* Interactive dashboard with Streamlit
* Statistical analysis
* Automated report generation (PDF)
* SQL integration
* Machine Learning sales forecasting

---

 Author

Luana Sousa

Systems Analysis and Development Student

Passionate about Data Analysis, Machine Learning and Artificial Intelligence.
