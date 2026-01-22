📌 Project Title

Market Basket Optimization using ECLAT Algorithm

📖 Introduction

Market Basket Optimization is a data mining technique used to analyze customer transaction data and discover hidden patterns in purchasing behavior. It helps identify which products are frequently bought together.

In this project, the ECLAT (Equivalence Class Clustering and bottom-up Lattice Traversal) algorithm is used. ECLAT is an unsupervised learning algorithm that works efficiently by using a vertical data format to find frequent itemsets.

🎯 Objective of the Project

To analyze customer purchase transactions

To discover frequent item combinations

To understand relationships between products

To apply unsupervised learning for pattern discovery

🧠 Algorithm Used – ECLAT

Uses vertical data representation

Stores transactions as item → transaction ID (TID) sets

Computes frequent itemsets using intersection of TID sets

Faster than Apriori for large datasets

🛠️ Tools & Technologies Used

Programming Language: Python

Platform: Jupyter Notebook

Libraries Used:

pandas

numpy

mlxtend

matplotlib / seaborn

📂 Dataset Description

Transaction-based dataset

Each row represents a customer transaction

Contains multiple items per transaction

No predefined output labels (unsupervised learning)

📊 Key Measures

Support: Frequency of itemsets in the dataset

Itemsets with support above the minimum threshold are considered frequent

📈 Results

Frequent itemsets were successfully generated

Identified commonly purchased product combinations

Revealed hidden purchasing patterns in customer data
