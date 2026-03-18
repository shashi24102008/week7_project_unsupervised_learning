#  Minor Project: Unsupervised Learning (Fraud Detection)

##  1. Problem Understanding

Fraud detection is the process of identifying suspicious financial transactions. It is difficult because fraud cases are rare, patterns keep changing, and labeled data is often unavailable. Therefore, unsupervised learning is used to detect anomalies without relying on labels.

---

##  2. Exploratory Data Analysis (EDA)

* Dataset contains credit card transactions with anonymized features
* Highly imbalanced dataset (very few fraud cases)
* Observed distribution of features and transaction patterns
* Identified presence of outliers and skewness

---

##  3. Data Preprocessing

* Checked missing values (none found)
* Applied feature scaling (StandardScaler)
* Selected relevant features
* Justified scaling due to sensitivity of distance-based models

---

##  4. Clustering Approach (K-Means)

* Used K-Means to group similar transactions
* Optimal clusters chosen using Elbow Method
* Outliers identified as potential fraud
* Limitation: Sensitive to scaling and cluster assumptions

---

##  5. Anomaly Detection (Isolation Forest)

* Used Isolation Forest for detecting anomalies
* Works by isolating rare data points
* Effective for high-dimensional data
* Better suited for fraud detection than clustering

---

##  6. Comparison of Methods

* Isolation Forest detected more anomalies than K-Means
* K-Means is simple but less accurate for anomaly detection
* Isolation Forest is more reliable and efficient

---

##  7. Model Evaluation

(Evaluation done using actual labels)

* Confusion Matrix
* Precision
* Recall

Conclusion: Isolation Forest performed better in detecting fraudulent transactions.

---

##  8. Final Conclusion

Unsupervised learning is effective for fraud detection when labels are unavailable. Isolation Forest is recommended due to its accuracy and ability to detect rare anomalies. This approach can be useful in real-world financial systems.

---

## Tools & Technologies

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---
