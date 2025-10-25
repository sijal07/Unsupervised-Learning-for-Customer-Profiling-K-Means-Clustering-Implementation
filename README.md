# Unsupervised-Learning-for-Customer-Profiling-K-Means-Clustering-Implementation







K-Means Clustering Project
📌 Project Overview
This project demonstrates the implementation of the K-Means clustering algorithm using Python. The goal is to segment customers based on their annual income and spending score using the Mall Customers dataset.

📊 Dataset
The project uses the Mall_Customers.csv dataset, which contains the following features:

CustomerID: Unique identifier for each customer

Gender: Gender of the customer

Age: Age of the customer

Annual Income (k$): Annual income in thousands of dollars

Spending Score (1-100): Score assigned by the mall based on customer behavior and spending nature

🛠️ Technologies Used
Python 3

Jupyter Notebook

Libraries:

numpy - Numerical computations

pandas - Data manipulation

matplotlib - Data visualization

scikit-learn - Machine learning algorithms

📈 Methodology
Data Import & Preprocessing:

Load the dataset using pandas

Extract relevant features (Annual Income and Spending Score)

Optimal Cluster Determination:

Use the Elbow Method to find the optimal number of clusters

Plot the Within-Cluster Sum of Squares (WCSS) against the number of clusters

K-Means Model Training:

Initialize K-Means with the optimal number of clusters (k=5)

Fit the model to the data and predict cluster labels

Results Visualization:

Create scatter plots to visualize the customer segments

Highlight cluster centroids for better interpretation

🎯 Results
The K-Means algorithm successfully identified 5 distinct customer segments:

Cluster 1: High income, low spending

Cluster 2: Moderate income, moderate spending

Cluster 3: High income, high spending

Cluster 4: Low income, high spending

Cluster 5: Low income, low spending

📁 File Structure
text
K-MEANS.ipynb          # Main Jupyter notebook with implementation
Mall_Customers.csv     # Dataset used for clustering
README.md              # Project documentation
🚀 How to Run
Clone the repository

Install required dependencies:

bash
pip install numpy pandas matplotlib scikit-learn jupyter
Open the Jupyter notebook:

bash
jupyter notebook K-MEANS.ipynb
Run all cells to see the complete analysis

📝 Key Insights
The Elbow Method confirmed that 5 clusters is optimal for this dataset

Customer segmentation can help businesses tailor marketing strategies

High-income customers show varying spending behaviors
