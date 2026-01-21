\# WineQualityChecker



This repository contains an notebook file where we apply Linear Algebra and Probability techniques to analyze the Wine Quality Dataset.

The dataset consists of 1599 rows and 12 columns, with features such as acidity, alcohol content, pH, residual sugar, and others, alongside the target variable, wine quality.

In this we are using vectors, matrices, eigenvalues, eigenvectors, and basic probability concepts.



Working of the WineQualityChecker:

1\. Loads the dataset and handle any missing data by replacing null values with the mean

value of the respective column.

2\. Extract the following columns as vectors: alcohol,citric acid.

3\. Select two features (alcohol and density) from the dataset and calculates the covariance matrix using np.cov(X.T), where X is the feature matrix consisting of the selected columns.

4\. Performs eigen decomposition on the covariance matrix in the above step. Then identifies the top 2 eigenvalues of the covariance matrix and also identifies the corresponding eigenvectors.

5\. Calculates the most common wine quality and interprets the distribution of wine quality scores

