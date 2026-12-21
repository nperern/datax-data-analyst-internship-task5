# datax-data-analyst-internship-task5
# Task 5: E-Commerce Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Plotting-11557C)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview
**Objective:** Extract actionable insights, trends, anomalies, and data quality issues from e-commerce order data using systematic statistical profiling and visual exploration.  
**Tools & Stack:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), Google Colab.

This repository contains an end-to-end Exploratory Data Analysis (EDA) of a 500-order e-commerce dataset (`2025-01-01` to `2025-12-31`), covering data auditing, missing value detection, univariate distributions, outlier analysis, feature correlations, category-level revenue breakdowns, and business recommendations.

---

## 📂 Repository Structure

```text
ecommerce-eda-task5/
├── data/
│   └── ecommerce_orders.csv          # 500-row synthetic e-commerce dataset
├── charts/
│   ├── histograms.png                # Univariate distributions (KDE + Histograms)
│   ├── boxplots.png                  # Outlier detection boxplots
│   ├── correlation_heatmap.png       # Feature correlation matrix
│   ├── pairplot_by_category.png      # Pairplot of numeric features by category
│   └── revenue_category_analysis.png # Revenue vs unit price & completed revenue
├── reports/
│   └── ecommerce_eda_report.pdf      # Executive EDA PDF report
├── eda_analysis.ipynb                # Full Google Colab / Jupyter Notebook
├── INTERVIEW_QUESTIONS.md            # Analytics interview Q&A based on this EDA
└── README.md                         # Project documentation
