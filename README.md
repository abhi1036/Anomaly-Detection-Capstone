# Comparative Analysis of Anomaly Detection Algorithms

## Project Overview

Anomaly detection is a crucial machine learning task used to identify rare and unusual observations in data. It has applications in fraud detection, cybersecurity, healthcare, manufacturing, predictive maintenance, and financial risk management.

In this project, four widely used anomaly detection algorithms are implemented and compared on a real-world Credit Card Fraud Detection dataset. The objective is to evaluate each algorithm's ability to identify fraudulent transactions, compare their computational efficiency, and understand the strengths and limitations of each approach.

---

## Problem Statement

Fraudulent transactions, network attacks, equipment failures, and unusual customer behavior often occur very rarely, making them difficult to detect using traditional supervised learning techniques.

This project compares the following anomaly detection algorithms:

- Z-Score
- Isolation Forest
- Local Outlier Factor (LOF)
- One-Class SVM

The goal is to determine which algorithm performs best for detecting anomalous transactions while balancing detection performance, computational efficiency, and scalability.

---

## Dataset

**Dataset:** Credit Card Fraud Detection

- **Source:** Kaggle
- **Transactions:** 283,726 (after duplicate removal)
- **Features:** 30 numerical features
- **Fraud Cases:** 473
- **Normal Transactions:** 283,253

The dataset is highly imbalanced, with fraudulent transactions representing only **0.166%** of the data.

---

## Project Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning
4. Feature Scaling
5. Z-Score Implementation
6. Isolation Forest Implementation
7. Local Outlier Factor (LOF) Implementation
8. One-Class SVM Implementation
9. Performance Evaluation
10. Algorithm Comparison
11. Business Insights

---

## Algorithms Compared

### 1. Z-Score

- Statistical anomaly detection
- Uses transaction amount only
- Assumes approximately normal distribution
- Fast but limited for high-dimensional data

---

### 2. Isolation Forest

- Tree-based anomaly detection
- Uses all available features
- No distribution assumptions
- Efficient and scalable

---

### 3. Local Outlier Factor (LOF)

- Density-based anomaly detection
- Compares local neighborhood density
- Suitable for varying-density datasets
- Computationally expensive

---

### 4. One-Class SVM

- Learns a boundary around normal observations
- Uses nonlinear decision boundaries
- Sensitive to feature scaling
- Computationally intensive

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy

---

## Results

| Algorithm | Anomalies Detected | Precision | Recall | F1 Score |
|------------|-------------------:|----------:|--------:|---------:|
| Z-Score | 4,063 | - | - | - |
| Isolation Forest | 471 | 16.35% | 16.28% | 16.31% |
| Local Outlier Factor | 471 | 0.00% | 0.00% | 0.00% |
| One-Class SVM | 1,455 | 7.97% | 24.52% | 12.03% |

---

## Runtime Comparison

| Algorithm | Runtime |
|------------|---------|
| Z-Score | < 1 second |
| Isolation Forest | ~6.6 seconds |
| Local Outlier Factor | ~96 seconds |
| One-Class SVM | ~434 seconds |

---

## Key Findings

- **Isolation Forest** provided the best balance between detection performance, computational efficiency, and scalability.
- **One-Class SVM** detected the highest number of fraudulent transactions but produced significantly more false positives and required substantially longer execution time.
- **Local Outlier Factor (LOF)** was ineffective for this dataset, indicating that fraudulent transactions do not necessarily appear as local density anomalies.
- **Z-Score** successfully detected statistical outliers but was limited because it considered only transaction amount and ignored the remaining features.

---

## Conclusion

This project demonstrates that selecting the appropriate anomaly detection algorithm depends on the characteristics of the dataset and the problem domain.

Among the evaluated methods, **Isolation Forest** emerged as the most practical solution for large-scale credit card fraud detection due to its combination of accuracy, speed, and scalability.

---

## Future Improvements

- Hyperparameter tuning using Grid Search
- Evaluate additional anomaly detection algorithms
- Compare supervised and unsupervised approaches
- Deploy the best-performing model using Flask/FastAPI
- Create an interactive Streamlit dashboard

---

## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Scaling
- Unsupervised Machine Learning
- Anomaly Detection
- Model Evaluation
- Performance Comparison
- Data Visualization
- Business Interpretation

---

## Author

**Abhishek**

Machine Learning | Data Analytics | Python | Scikit-learn