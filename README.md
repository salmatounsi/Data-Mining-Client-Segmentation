# Customer Segmentation – Data Mining Project

A data mining project focused on analyzing customer behavior, identifying purchasing patterns, and building meaningful customer segments to support data-driven decision-making.

## Project Overview

Understanding customer behavior is essential for businesses to improve their strategies and better serve their customers.

This project explores transactional data from **MedinaMarket** to identify distinct customer profiles based on their purchasing activity, spending habits, and recency of transactions.

The objective is to transform raw data into meaningful insights through statistical analysis and unsupervised learning techniques.

## Objectives

- Explore and understand customer purchasing behavior.
- Clean and prepare customer and transaction data.
- Identify relevant behavioral indicators.
- Reduce data dimensionality and study relationships between variables.
- Apply and compare different clustering approaches.
- Identify meaningful customer segments.

## Methodology

The project follows several stages:

**01. Data Preparation**

- Data cleaning and preprocessing.
- Handling missing values and duplicate records.
- Preparing customer-level analytical features.

**02. Exploratory Data Analysis**

- Analysis of customer purchasing patterns.
- Study of spending, purchase frequency, and recency.
- Exploration of relationships between customer characteristics.

**03. Feature Analysis & Dimensionality Reduction**

- RFM-based customer analysis.
- Principal Component Analysis (PCA).
- Interpretation of principal components and explained variance.

**04. Customer Segmentation**

Several unsupervised learning approaches were explored:

- K-Means
- Hierarchical Clustering (CAH)
- DBSCAN
- Gaussian Mixture Models (GMM)
- K-Medoids

**05. Evaluation & Comparison**

- Silhouette Score.
- Adjusted Rand Index (ARI).
- BIC for Gaussian Mixture Models.
- Comparison of clustering structures and segment distributions.

## Key Results

The K-Means approach identified **three main customer segments**.

| Segment | Customers | Share of Revenue |
|---|---:|---:|
| Segment 0 | 290 | 2.11% |
| Segment 1 | 617 | 86.93% |
| Segment 2 | 593 | 10.97% |

The selected K-Means configuration achieved a **Silhouette Score of 0.3382**.

The analysis highlights significant differences in customer contribution to total revenue and provides a basis for understanding customer profiles.

## Project Deliverables

| File | Description |
|---|---|
| [Jupyter Notebook](notebooks/Projet_DM_MedinaMarket.ipynb) | Complete analysis and implementation |
| [Project Report](reports/Data_Mining.pdf) | Detailed methodology, experiments and findings |
| [Segmentation Results](results/segments.csv) | Final customer-to-segment assignments |

## Team

- **Salma Tounsi**
- **Isra Kachroudi**

## Project Context

Academic Data Mining Project – ENSIT, Tunisia.

