# Customer Segmentation Using Machine Learning

An unsupervised learning project that groups customers by demographics, income, and purchasing behaviour to support targeted marketing and customer engagement.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Methodology](#methodology)
- [Results](#results)
- [Business Recommendations](#business-recommendations)
- [Dashboard Preview](#dashboard-preview)
- [Deliverables](#deliverables)
- [How to Run](#how-to-run)
- [Conclusion](#conclusion)
- [Author](#author)

## Overview

Businesses serve customers with very different needs and spending habits. This project applies K-Means clustering to identify distinct customer segments and translate them into actionable marketing strategies.

## Dataset

The **Customer Personality Analysis** dataset contains 2,240 customer records and 29 original attributes, covering:

- Demographics and income
- Product spending
- Purchase channels
- Marketing campaign responses

**Dataset Source:** [Customer Personality Analysis – Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)

The dataset is not included in this repository. Download it and place `marketing_campaign.csv` inside the `dataset` folder before running the notebook.

## Tech Stack

| Purpose | Tools |
|---|---|
| Language | Python |
| Data manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine learning | Scikit-learn |
| Development environment | Jupyter Notebook |

## Methodology

### Workflow

1. Data collection and loading
2. Data inspection and exploratory data analysis
3. Data cleaning and missing-value handling
4. Feature engineering
5. Feature selection and standardization
6. K-Means clustering
7. Cluster evaluation (Elbow Method and Silhouette Score)
8. Customer profiling and visualization
9. Business recommendations

### Data Preprocessing

- Addressed 24 missing values in the income field using median imputation.
- Applied age and income filters to remove 28 records.
- Engineered `Age`, `Total_Spending`, and `Total_Purchases` features.
- Selected eight numerical features for clustering.
- Standardized numerical features using `StandardScaler`.

The final modelling dataset contains **2,212 customer records**.

## Results

| Metric | Value |
|---|---|
| Algorithm | K-Means |
| Number of clusters | 3 |
| Silhouette Score |
