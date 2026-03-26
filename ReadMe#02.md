# 🛍️ Customer Segmentation using K-Means Clustering

## 📌 Project Overview
This project focuses on segmenting mall customers into distinct groups based on their purchasing behavior using **K-Means Clustering**.

The objective is to help businesses understand customer patterns and improve targeted marketing strategies.

---

## 🎯 Objectives
- Perform Exploratory Data Analysis (EDA)
- Identify optimal number of clusters
- Apply K-Means clustering algorithm
- Visualize customer segments
- Use PCA for dimensionality reduction

---

## 📊 Dataset
- Dataset: Mall Customers Dataset
- Features used:
  - Annual Income (k$)
  - Spending Score (1-100)

---

## ⚙️ Technologies Used
- Python 🐍
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## 🔄 Workflow

### 1️⃣ Data Exploration
- Checked dataset shape and structure
- Visualized relationships using pairplot

### 2️⃣ Feature Selection
- Selected relevant features for clustering

### 3️⃣ Feature Scaling
- Applied StandardScaler for normalization

### 4️⃣ Elbow Method
- Used WCSS (Within-Cluster Sum of Squares)
- Determined optimal number of clusters (K=5)

### 5️⃣ K-Means Clustering
- Applied KMeans algorithm
- Assigned cluster labels to customers

### 6️⃣ Visualization
- Scatter plot of customer segments
- PCA visualization for better understanding

---

## 📈 Results
- Identified 5 customer segments:
  - High Income, High Spending (Target Customers)
  - High Income, Low Spending
  - Low Income, High Spending
  - Low Income, Low Spending
  - Average Customers

---

## 📊 Visualizations
- Pairplot (EDA)
- Elbow Curve
- Cluster Plot
- PCA Visualization

---

## 🔍 Key Learnings
- Understanding unsupervised learning
- Importance of feature scaling
- Cluster evaluation techniques
- Real-world business applications of clustering

---

## 🚀 Future Improvements
- Use advanced clustering (DBSCAN, Hierarchical)
- Add more features (Age, Gender)
- Build dashboard using Streamlit
- Deploy as a web app

---

## 🔗 How to Run

```bash
git clone https://github.com/your-username/customer-segmentation.git
cd customer-segmentation
pip install -r requirements.txt
python main.py