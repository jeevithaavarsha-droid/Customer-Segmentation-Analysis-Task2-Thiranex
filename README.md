# Customer Segmentation Analysis Using Machine Learning and Power BI

## Project Overview

This project focuses on customer segmentation using the K-Means clustering algorithm to identify customer groups based on purchasing behaviour, spending patterns, age, and purchase frequency. An interactive Power BI dashboard provides visual insights to support data-driven business decisions.

## Project Objectives

- Analyze customer purchasing behaviour.
- Identify meaningful customer segments using machine learning.
- Understand customer spending patterns and product preferences.
- Develop an interactive Power BI dashboard.
- Recommend targeted marketing strategies.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Microsoft Power BI

## Dataset

- Total Customers: 3,900
- Original Features: 18
- Customer Segments: 7
- Missing Values: 0
- Dataset: [Customer Shopping Trends Dataset – Kaggle](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset)

## Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Feature Engineering
5. Feature Standardization
6. Elbow Method
7. Silhouette Score Analysis
8. K-Means Clustering
9. Customer Segment Profiling
10. Business Insights
11. Power BI Dashboard Development

## Customer Segments

| Cluster | Customer Segment | Customers |
|---|---|---:|
| 0 | Frequent Shoppers | 535 |
| 1 | Young Repeat Shoppers | 544 |
| 2 | Young Budget Shoppers | 608 |
| 3 | Budget Repeat Shoppers | 590 |
| 4 | Young High Spenders | 530 |
| 5 | Older Moderate Spenders | 572 |
| 6 | Older High-Value Shoppers | 521 |

## Model Performance

- Algorithm: K-Means Clustering
- Selected Number of Clusters: 7
- Silhouette Score: 0.2291
- Total Customers Segmented: 3,900

Seven clusters achieved the highest Silhouette Score among the tested cluster counts. The score indicates relatively weak cluster separation, making the results suitable for exploratory customer analysis.

## Power BI Dashboard

The interactive dashboard includes:

- Total Customers
- Total Purchase Amount
- Average Purchase Amount
- Average Customer Age
- Total Customer Segments
- Gender Distribution
- Age Group Analysis
- Location Analysis
- Customer Segment Distribution
- Subscription Status

## Dashboard Preview

![Customer Segmentation Dashboard](Dashboard.png)

## Key Business Insights

- Young High Spenders have the highest average purchase amount of $82.91.
- Young Budget Shoppers represent the largest customer segment.
- Frequent Shoppers have the highest estimated annual purchase frequency.
- Older High-Value Shoppers demonstrate high spending and previous purchase counts.
- Customer segmentation can support personalized promotions, loyalty programs, and targeted marketing.

## Conclusion

This project demonstrates the practical application of machine learning and business intelligence in customer analytics. By combining K-Means clustering with Power BI visualization, the project provides exploratory insights into customer behaviour and supports targeted marketing recommendations.



## Skills Demonstrated

Python | Machine Learning | K-Means Clustering | Data Analysis | Data Visualization | Power BI | Business Intelligence | Customer Analytics
