# Mall-customers
Mall Customer Segmentation using K-Means Clustering

Project Description:

This project uses the K-Means Clustering algorithm, an unsupervised machine learning technique, to segment mall customers based on their annual income and spending score.

Working Process:

Import Libraries: Imported Pandas, Matplotlib, K-Means, and StandardScaler for data analysis and clustering.
Load Dataset: Loaded the Mall Customers dataset using Pandas.
Data Exploration: Examined the dataset to understand customer details such as age, gender, annual income, and spending score.
Feature Selection: Selected Annual Income and Spending Score as the main features for customer segmentation.
Feature Scaling: Applied StandardScaler to normalize the selected features.
Elbow Method: Used the Elbow Method to identify the optimal number of clusters.
Model Training: Applied the K-Means algorithm to group customers into different clusters.
Data Visualization: Used Matplotlib to visualize customer groups with different colors and display cluster centroids.
New Customer Prediction: Predicted which cluster a new customer belongs to based on their income and spending score.

Outcome:

Successfully grouped mall customers into different segments based on their spending behavior and annual income. This analysis helps businesses understand customer preferences, identify potential target customers, and develop effective marketing strategies.

Tools & Technologies:

Python
Pandas
Matplotlib
Scikit-learn
Jupyter Notebook
