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
- [Deliverables](#deliverables)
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

- Addressed missing values in the income field.
- Excluded three records with ages above 100 and one extreme-income record.
- Engineered `Age`, `Total Spending`, and `Total Purchases` features.
- Standardized numerical features using `StandardScaler`.

The final modelling dataset contains **2,212 customer records**.

## Results

| Metric | Value |
|---|---|
| Algorithm | K-Means |
| Number of clusters | 3 |
| Silhouette Score | 0.2542 |

### Customer Segments

| Segment | Customers | Share | Profile |
|---|---:|---:|---|
| High-Value | 546 | 24.68% | Highest income, spending, and purchasing activity |
| Moderate-Value | 721 | 32.59% | Moderate income and spending, good purchasing activity |
| Low-Spending | 945 | 42.72% | Lowest spending and purchases, more website visits on average |

> **Note:** A Silhouette Score of 0.2542 indicates that the clusters overlap considerably. The segments are best treated as broad behavioural profiles rather than sharply separated groups.

## Business Recommendations

| Segment | Recommended Strategy |
|---|---|
| High-Value | Loyalty rewards and premium product recommendations |
| Moderate-Value | Cross-selling and targeted marketing campaigns |
| Low-Spending | Affordable bundles and personalized promotions |

## Deliverables

- Customer segmentation dataset
- Cluster comparison report
- Customer segmentation dashboard
- Trained K-Means model
- Fitted `StandardScaler` object

## Conclusion

This project shows how unsupervised learning can reveal meaningful patterns in customer behaviour. The resulting profiles provide a practical starting point for targeted marketing and business decision-making.

## Author

**Bhavya Naga Lakshmi**
