# PCA-Based Mall Customer Segmentation

## Project Overview
This project performs customer segmentation using **Principal Component Analysis (PCA)** and clustering techniques on the Mall Customers dataset. The goal is to reduce dimensionality and identify groups of customers based on their spending behavior.

Customer segmentation helps businesses:
- Understand customer purchasing patterns
- Target marketing campaigns
- Improve customer engagement

---

## Dataset
The dataset contains information about mall customers.

Features include:
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1–100)

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Methodology

### 1. Data Preprocessing
- Load dataset
- Handle categorical variables
- Normalize features

### 2. Dimensionality Reduction
Apply **Principal Component Analysis (PCA)** to reduce the number of features while preserving important variance.

### 3. Customer Segmentation
Apply **K-Means Clustering** on the PCA-transformed dataset.

### 4. Visualization
Visualize customer clusters using PCA components.

---

## Project Structure