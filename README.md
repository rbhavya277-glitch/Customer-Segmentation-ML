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

This project applies K-Means clustering to identify distinct customer segments based on demographics, income, spending habits, and purchasing behaviour.

## Dataset

The Customer Personality Analysis dataset contains 2,240 customer records and 29 original attributes.

Source: [Customer Personality Analysis – Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)

The dataset is not included in this repository. Download it and place `marketing_campaign.csv` inside the `dataset` folder.

## Tech Stack

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology

1. Data loading and exploration
2. Data cleaning and missing-value handling
3. Feature engineering
4. Feature selection
5. Standardization using StandardScaler
6. K-Means clustering
7. Elbow Method and Silhouette Score evaluation
8. Customer profiling and visualization
9. Business recommendations

### Data Preprocessing

- Handled 24 missing income values using median imputation.
- Applied age and income filters, removing 28 records.
- Created Age, Total_Spending, and Total_Purchases features.
- Selected eight numerical features for clustering.
- Applied StandardScaler.

Final modelling dataset: **2,212 records**.

## Results

| Metric | Value |
|---|---|
| Algorithm | K-Means |
| Number of clusters | 3 |
| Silhouette Score | 0.2542 |

### Model Selection

Although K=2 achieved a higher silhouette score (0.3074), K=3 was selected as a business-oriented compromise because it provided three interpretable customer profiles.

The silhouette score of 0.2542 indicates considerable cluster overlap. These segments should therefore be treated as broad behavioural profiles.

### Customer Segments

| Segment | Customers | Share | Average Income | Average Spending |
|---|---:|---:|---:|---:|
| High-Value | 546 | 24.68% | 76,955.09 | 1,372.56 |
| Moderate-Value | 721 | 32.59% | 57,597.27 | 676.18 |
| Low-Spending | 945 | 42.72% | 33,214.58 | 112.52 |

## Business Recommendations

| Segment | Recommended Strategy |
|---|---|
| High-Value | Loyalty rewards and premium product recommendations |
| Moderate-Value | Cross-selling and targeted marketing campaigns |
| Low-Spending | Affordable bundles and personalized promotions |

## Dashboard Preview

![Customer Segmentation Dashboard](outputs/visualizations/customer_segmentation_dashboard.png)

## Deliverables

- Customer segment analysis
- Cluster comparison report
- Customer segmentation dashboard
- Trained K-Means model
- Fitted StandardScaler object
- Jupyter Notebook

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/rbhavya277-glitch/Customer-Segmentation-ML.git
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Download the dataset from Kaggle and place it in the `dataset` folder as `marketing_campaign.csv`.

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/customer_segmentation.ipynb` and run the cells in order.

## Conclusion

This project demonstrates how unsupervised machine learning can reveal patterns in customer behaviour and provide useful customer profiles for targeted marketing and business decision-making.

## Author

**Bhavya Naga Lakshmi**
