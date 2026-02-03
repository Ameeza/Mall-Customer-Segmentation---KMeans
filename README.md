# Mall-Customer-Segmentation---KMeans

## 📌 Project Overview

This project applies **K-Means clustering** to segment mall customers based on their **Annual Income** and **Spending Score**.
Customer segmentation helps businesses understand purchasing behavior and design targeted marketing strategies.

---

## 📂 Dataset

* **Dataset Name:** Mall_Customers.csv
* **Source:** Mall customer data
* **Number of Records:** 200
* **Key Columns:**

  * `CustomerID` – Unique customer identifier (dropped)
  * `Gender` – Male/Female
  * `Age` – Customer age
  * `Annual Income (k$)` – Yearly income
  * `Spending Score (1-100)` – Spending behavior score

---

## 🎯 Objective

* Group customers into meaningful clusters
* Identify different customer types based on income and spending behavior
* Help businesses improve decision-making and marketing strategies

---

## 🛠️ Technologies Used

* **Programming Language:** Python
* **Libraries:**

  * pandas
  * numpy
  * matplotlib
  * scikit-learn

---

## 🔄 Project Workflow

1. Load and explore the mall customer dataset
2. Drop `CustomerID` as it does not help clustering
3. Select relevant features (Annual Income & Spending Score)
4. Apply **StandardScaler** for feature normalization
5. Run **K-Means** for multiple values of K
6. Use **Elbow Method** to find optimal number of clusters
7. Train K-Means model with selected K
8. Assign cluster labels to customers
9. Visualize clusters using scatter plots
10. Interpret clusters and label customer types

---

## 📊 Elbow Method

The elbow curve is used to determine the optimal number of clusters by analyzing inertia values.

📌 **Optimal Number of Clusters:** `K = 5`

---

## 👥 Customer Segments Identified

| Cluster | Customer Type                     | Description          |
| ------- | --------------------------------- | -------------------- |
| 0       | Low Income – Low Spending         | Careful customers    |
| 1       | High Income – High Spending       | Premium customers    |
| 2       | Low Income – High Spending        | Impulsive customers  |
| 3       | High Income – Low Spending        | Conservative wealthy |
| 4       | Average Income – Average Spending | Regular customers    |

---

## 📈 Visualization

* Scatter plot of **Annual Income vs Spending Score**
* Different colors represent different customer clusters

---

## ✅ Results

* Successfully segmented customers into 5 distinct groups
* Identified spending behavior patterns
* Provided actionable insights for targeted marketing

---

## 🎓 Key Learning Outcomes

* Understanding of **unsupervised learning**
* Hands-on experience with **K-Means clustering**
* Importance of **feature scaling**
* Practical use of **Elbow Method**
* Interpreting clusters for real-world business problems

---

## 🚀 Future Enhancements

* Include **Age** and **Gender** in clustering
* Apply **PCA** for dimensionality reduction
* Compare with other clustering algorithms (DBSCAN, Hierarchical)
* Build a dashboard using **Streamlit**

---

## 📌 Conclusion

K-Means clustering effectively segments mall customers based on purchasing behavior, enabling businesses to optimize marketing strategies and improve customer engagement.

---

