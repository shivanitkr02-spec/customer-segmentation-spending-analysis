# Customer Segmentation and Spending Pattern Analysis

## Project Overview  
This project focuses on performing **customer segmentation analysis** using demographic and transactional data to identify distinct customer groups based on income and spending behavior.  
The objective is to support **data-driven marketing, customer strategy, and revenue optimization decisions** by uncovering meaningful behavioral segments.

---

## Dataset Description  
- Structured customer dataset with **demographic and purchase behavior attributes**  
- Key variables include income, age, education, marital status, and spending across multiple product categories  
- A consolidated **total spending metric** was engineered to capture overall customer purchasing behavior  

---

## Approach & Methodology  
- Performed data cleaning and preprocessing, including handling missing income values using median imputation  
- Engineered aggregate spending features by combining multiple product-level purchase variables  
- Applied feature scaling to normalize income and spending variables  
- Implemented **K-Means clustering** to segment customers based on behavioral similarity  

---

## Model / Technique Used  
- K-Means Clustering (Unsupervised Learning)  
- Elbow Method to determine the optimal number of clusters  

Clusters were evaluated through visual inspection and cluster-level statistical summaries to ensure interpretability and business relevance.

---

## Key Results  
- Segmented **2,000+ customer records** into **4 statistically distinct customer segments**  
- Identified **~25–30% high-value customers** contributing a disproportionate share of total spending  
- Clear differentiation observed between high-value, regular, and price-sensitive customer groups  

---

## Business Impact  
- Enables targeted marketing and personalized customer engagement strategies  
- Supports optimization of marketing spend by focusing on high-ROI customer segments  
- Provides insights to enhance customer retention and revenue concentration analysis  

---

## Tools & Technologies  
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Jupyter Notebook  
