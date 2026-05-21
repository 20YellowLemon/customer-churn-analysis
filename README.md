# 📉 Customer Churn Analysis & Prediction

> A complete end-to-end Machine Learning pipeline that analyzes telecommunication customer data, preprocesses it for modeling, trains a Random Forest Classifier (RFC), and evaluates its ability to predict which customers are likely to churn.

---

## 📚 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Features](#2-features)
3. [Prerequisites & Dependencies](#3-prerequisities--dependencies)
4. [Dataset](#4-dataset)
5. [Project Structure](#5-project-structure)
6. [License](#6-license)

---

## 1. Project Overview

**Churn** refers to the loss of clients or subscribers who stop doing business with a company. In the telecommunication industry, retaining existing customers is significantly more cost-effective that acquiring new ones — make churn prediction a high-value business problem.

This code builds a **binary classification pipeline** that:

1. Loads and explores the Telco Customer Churn dataset.
2. Cleans and preprocesses raw data (type corrections, encoding, scaling).
3. Trains a **Random Forest Classifier (RFC)** to predict whether a customer will churn.
4. Evaluates model performance using accuracy score and confusion matrix.

---

## 2. Features

- ✅ Automated null detection and type correction for mixed-formal columns.
- ✅ Label encoding for all categorical variables in a single loop.
- ✅ 80/20 train-test split with a fixed random seed for reproductibility.
- ✅ Standard scaling applied correctly — fit on train, transform on test.
- ✅ Random Forest Classifier (RFC) with default hyperparameters as a strong baseline.
- ✅ Accuracy score and visual confusion matrix output.
- ✅ Runs end-to-end in Google Colab with zero configuration.

---

## 3. Prerequisities & Dependencies

### Python Version

Python **3.7 or higher** is required.

### Installation

**Local Environment:**
```bash
pip install numpy pandas seaborn matplotlib scikit-learn
```

**Google Colab:** All libraries are pre-installed. No additional setup required.

**Conda Environment:**
```bash
conda install numpy pandas seaborn matplotlib scikit-learn
```

---

## 4. Dataset

### Source

The code uses the **Telco Customer Churn** dataset, publicly available on [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

### Dataset Overview

The dataset contains **7,043 rows** and **21 columns** representing individual telecommunication customers and their service attributes.

---

## 5. Project Structure

```
customer-churn-prediction/
│
├── customer_churn_analysis_prediction.py   ← Main script / notebook
├── Telco-Customer-Churn.csv                ← Dataset (download separately)
└── README.md                               ← This documentation file
```

---

## 6. License

This project is released for educational and analytical use. The Telco Customer Churn dataset is subject to its own terms on Kaggle — please review those before using the data in commercial applications. scikit-learn is distributed under the **BSD License**.