Artificial Intelligence Project – Customer Segmentation Using Decision Tree

Project Overview

This project focuses on customer segmentation and prediction using Artificial Intelligence and Machine Learning techniques. It uses a Decision Tree Classification algorithm to predict customer segments based on their purchasing behaviour, annual spending, shopping visits, average basket value, membership duration, and city.

The project includes data exploration, data cleaning, data visualization, model building, and performance evaluation using Python.

Objectives

Understand and explore customer-related data.

Perform data cleaning and preprocessing.

Identify patterns and relationships through data visualization.

Build a Decision Tree Classification model.

Predict customer segments such as Bronze, Silver, and Gold.

Evaluate model performance using classification metrics.

Tools and Technologies Used

Python

Google Colab

Pandas – Data manipulation and analysis.

NumPy – Numerical operations.

Matplotlib – Data visualization.

Seaborn – Statistical data visualization.

Scikit-learn – Machine Learning model development and evaluation.

Project Workflow

1. Data Exploration

Displayed the first and last five records.

Checked dataset dimensions and structure.

Examined data types and summary statistics.

2. Data Cleaning and Preprocessing

Identified missing values.

Checked missing value percentages.

Treated invalid negative values in annual spending and membership years.

Replaced missing numerical values using median.

Replaced missing categorical values using mode.

Removed duplicate customer records using Customer ID.

3. Data Visualization

Created four visualizations to understand customer behaviour:

Customer Segment Distribution – Shows the distribution of Bronze, Silver, and Gold customers.

Annual Spend Distribution – Displays the distribution of customer spending.

Annual Spend vs Visits – Identifies the relationship between customer visits and annual spending across different segments.

Correlation Heatmap – Shows correlations between numerical variables.

4. Machine Learning Model

Developed a Decision Tree Classification model using Scikit-learn.

Target Variable: customer_segment

Input Features:

City

Annual Spend

Visits Per Year

Average Basket Value

Membership Years

The dataset was divided into 80% training data and 20% testing data.

The model uses:

Gini Criterion

Maximum Depth: 4

Minimum Samples per Leaf: 10

Balanced Class Weights

5. Model Evaluation

Evaluated the model using:

Accuracy Score

Classification Report

Confusion Matrix

Decision Tree Visualization

Feature Importance Analysis

6. Customer Segment Prediction

Used the trained Decision Tree model to predict the customer segment of a new customer using sample customer information.

Key Learning Outcomes

Understanding the complete data analysis process.

Learning data cleaning and preprocessing techniques.

Developing meaningful data visualizations.

Understanding Decision Tree Classification.

Evaluating machine learning model performance.

Applying Artificial Intelligence techniques to customer segmentation.

Conclusion

This project demonstrates how Artificial Intelligence and Machine Learning can be applied to customer data analysis. The Decision Tree Classification model helps identify customer segments based on their purchasing patterns and customer-related characteristics.

It provides practical exposure to Python programming, data visualization, data preprocessing, and predictive modelling.

Author

Arpit Keshari

Project: Artificial Intelligence – Customer Segmentation Using Decision Tree
