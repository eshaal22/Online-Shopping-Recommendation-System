# Online Shopping Recommendation System

## 1. Project Overview

The Online Shopping Recommendation System is a Machine Learning project developed using Python. The main purpose of this project is to analyze online shopping data and predict whether a customer is likely to purchase a product.

The system uses a Random Forest Classifier to learn patterns from customer and product information. Based on these patterns, it predicts the possibility of a purchase and generates a list of the top 10 product records with the highest predicted purchase probabilities.

This project demonstrates how Machine Learning can help understand customer purchasing behavior and support product recommendations in online shopping platforms.

## 2. Project Information

- **Project Name:** Online Shopping Recommendation System
- **Project Type:** Machine Learning Project
- **Main Algorithm:** Random Forest Classifier
- **Programming Language:** Python
- **Development Environment:** Visual Studio Code and Jupyter Notebook

## 3. Group Members

1. Hareem Rafiq
2. Eshaal Atif

## 4. University Information

**University:** Muhammad Ali Jinnah University  
**Department:** Computer Science

## 5. Problem Statement

Online shopping platforms contain large amounts of customer and product information. Understanding customer purchasing behavior and predicting which products customers may purchase can be challenging.

This project addresses this problem by using Machine Learning to analyze shopping data and predict purchase behavior. It also identifies product records with higher purchase probabilities.

## 6. Project Objectives

- Analyze online shopping data.
- Understand customer purchasing patterns.
- Perform data cleaning and preprocessing.
- Train a Machine Learning model.
- Predict whether a customer will purchase a product.
- Evaluate model performance using different evaluation metrics.
- Generate the top 10 product records based on predicted purchase probability.
- Save the trained model and project results.

## 7. Technologies and Libraries Used

| Technology / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data handling and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Creating graphs |
| Seaborn | Data visualization |
| Scikit-learn | Machine Learning and evaluation |
| Jupyter Notebook | Writing and running Python code |
| Pickle | Saving and loading the trained model |

## 8. Dataset Description

The dataset used in this project contains 2,000 records and 19 columns. It was created for this project to represent online shopping activities and customer purchasing behavior.

### Dataset Information

- Total Records: 2,000
- Total Columns: 19
- Missing Values: 0
- Duplicate Records: 0
- Number of Products: 24
- Target Column: `Will_Purchase`

### Dataset Columns

| Column Name | Description |
|---|---|
| Customer_ID | Unique customer identification |
| Product_ID | Unique product identification |
| Product_Name | Name of the product |
| Category | Product category |
| Brand | Product brand |
| Price_USD | Product price in USD |
| Discount_Percentage | Discount offered on the product |
| Rating | Product rating |
| Review_Count | Number of product reviews |
| Stock_Quantity | Available product stock |
| Customer_Age | Customer age |
| Previous_Purchases | Customer's previous purchases |
| Product_Views | Number of product views |
| Added_To_Cart | Whether the product was added to cart |
| Purchase_History_Category | Customer purchase history category |
| Session_Duration_Minutes | Time spent on the shopping session |
| Season | Shopping season |
| Device | Device used by the customer |
| Will_Purchase | Indicates whether a purchase occurred |

### Target Variable

The target variable is `Will_Purchase`.

- **0:** No Purchase
- **1:** Purchase

The model uses the other available features to predict this target variable.

## 9. Project Methodology

The project was completed through the following steps.

### Step 1: Data Collection

A dataset containing 2,000 online shopping records was prepared for the project.

### Step 2: Data Exploration

The dataset was explored using Pandas to understand its structure, columns, data types, and statistical information.

The following checks were performed:

- First five records
- Dataset shape
- Dataset information
- Statistical summary
- Missing values
- Duplicate records
- Purchase distribution

### Step 3: Data Visualization

Graphs were created to understand the dataset and identify useful patterns.

The visualizations include:

- Product category distribution
- Product price distribution
- Product rating distribution
- Purchase distribution
- Purchase rate by category
- Discount and purchase relationship

### Step 4: Data Preprocessing

Data preprocessing was performed before training the Machine Learning model.

The following operations were completed:

- Removed unnecessary identification columns.
- Converted categorical values into numerical values using One-Hot Encoding.
- Separated input features and the target variable.

### Step 5: Train-Test Split

The dataset was divided into two parts:

| Dataset | Percentage | Records |
|---|---:|---:|
| Training Data | 80% | 1,600 |
| Testing Data | 20% | 400 |

The training data was used to train the model, while the testing data was used to evaluate its performance.

### Step 6: Model Training

The Random Forest Classifier was selected for this project.

The model was trained using 100 decision trees. It learned patterns from the training data to predict customer purchase behavior.

### Step 7: Prediction

After training, the model was used to predict purchase outcomes on the testing dataset.

The predictions were compared with the actual purchase values.

### Step 8: Model Evaluation

Different evaluation metrics were used to measure model performance.

### Step 9: Product Recommendation

The model calculated purchase probabilities for the testing records.

The product records were sorted from highest to lowest purchase probability, and the top 10 records were selected.

### Step 10: Saving Project Outputs

The trained model, visualizations, evaluation report, and recommendation results were saved in their respective folders.

## 10. Machine Learning Algorithm

### Random Forest Classifier

Random Forest is a supervised Machine Learning algorithm used for classification and regression tasks.

It creates multiple decision trees and combines their predictions to produce a final result.

In this project, Random Forest is used for binary classification:

- 0 = No Purchase
- 1 = Purchase

The model uses 100 decision trees to learn patterns from the shopping dataset.

## 11. Model Evaluation Metrics

The model was evaluated using the following metrics.

### Accuracy

Accuracy measures the percentage of total predictions that are correct.

### Precision

Precision measures how many predicted purchases were actually purchases.

### Recall

Recall measures how many actual purchases were correctly identified by the model.

### F1-Score

F1-score combines precision and recall into a single performance measure.

### Confusion Matrix

A confusion matrix shows the correct and incorrect predictions made by the model.

### ROC-AUC Score

ROC-AUC measures how well the model distinguishes between the two classes.

## 12. Model Results

The Random Forest Classifier produced the following results on the testing dataset.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 61% |
| Precision (Purchase) | 60% |
| Recall (Purchase) | 53% |
| F1-Score (Purchase) | 56% |
| ROC-AUC | 0.641 |

These results show that the model can identify some customer purchasing patterns, although its prediction performance has room for improvement.

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| No Purchase (0) | 0.61 | 0.68 | 0.65 | 209 |
| Purchase (1) | 0.60 | 0.53 | 0.56 | 191 |
| Macro Average | 0.61 | 0.61 | 0.61 | 400 |
| Weighted Average | 0.61 | 0.61 | 0.61 | 400 |

### Confusion Matrix

```text
[[143  66]
 [ 90 101]]
```

Explanation:

- 143: Actual no-purchase records correctly predicted as no purchase.
- 66: Actual no-purchase records incorrectly predicted as purchase.
- 90: Actual purchase records incorrectly predicted as no purchase.
- 101: Actual purchase records correctly predicted as purchase.

## 13. Top 10 Product Recommendations

The following table shows the top 10 product records selected from the testing dataset based on their predicted purchase probabilities.

| Product Name | Category | Price (USD) | Purchase Probability |
|---|---|---:|---:|
| USB-C Charger | Electronics | 33.08 | 85% |
| Sunscreen | Beauty | 17.30 | 82% |
| Wireless Headphones | Electronics | 56.35 | 82% |
| Yoga Mat | Sports | 63.78 | 82% |
| Cotton T-Shirt | Fashion | 23.96 | 79% |
| Laptop Backpack | Accessories | 77.63 | 75% |
| Denim Jeans | Fashion | 34.15 | 74% |
| Cotton T-Shirt | Fashion | 26.68 | 73% |
| Winter Jacket | Fashion | 65.60 | 73% |
| Bluetooth Speaker | Electronics | 108.38 | 73% |

**Note:** These are product records from the testing dataset with the highest predicted purchase probabilities. They are not personalized recommendations for a newly entered customer.

## 14. Project Directory Structure

```text
Online_Shopping_Recommendation/
│
├── Dataset/
│   └── online_shopping_recommendation_2000_rows.csv
│
├── Notebooks/
│   ├── 01_Data_Exploration_and_Analysis.ipynb
│   └── 02_Product_Prediction_and_Recommendation.ipynb
│
├── Models/
│   └── trained_model.pkl
│
├── Visualizations/
│   ├── product_analysis.png
│   └── evaluation_results.png
│
├── Reports/
│   ├── evaluation_report.csv
│   └── top_10_product_recommendations.csv
│
├── requirements.txt
│
└── README.md
```

## 15. Project Output Files

### Dataset Folder
Contains the online shopping dataset used in the project.

### Notebooks Folder
Contains the two Jupyter notebooks:

1. `01_Data_Exploration_and_Analysis.ipynb` – Performs data exploration and visualization.
2. `02_Product_Prediction_and_Recommendation.ipynb` – Performs preprocessing, model training, prediction, evaluation, and recommendation.

### Models Folder
Contains `trained_model.pkl`, which stores the trained Random Forest model.

### Visualizations Folder
Contains the graphs generated during data analysis and model evaluation.

### Reports Folder
Contains:
- `evaluation_report.csv`
- `top_10_product_recommendations.csv`

## 16. Installation and Requirements

Make sure Python is installed on your computer.

Open the project folder in VS Code and install the required libraries using:

```bash
pip install -r requirements.txt
```

### Required Libraries

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
notebook
```

## 17. How to Run the Project

1. Download or open the project folder.
2. Open the folder in Visual Studio Code.
3. Make sure the required Python libraries are installed.
4. Open the `Notebooks` folder.
5. Run `01_Data_Exploration_and_Analysis.ipynb` to explore and visualize the dataset.
6. Run `02_Product_Prediction_and_Recommendation.ipynb` to train the model, make predictions, evaluate performance, and generate product recommendations.
7. Check the `Models`, `Visualizations`, and `Reports` folders for saved outputs.

Run the notebook cells in their correct order.

## 18. Advantages of the Project

- Analyzes online shopping data.
- Identifies customer purchasing patterns.
- Predicts possible purchase behavior.
- Uses a Random Forest classification algorithm.
- Provides model evaluation results.
- Generates a ranked list of product records.
- Saves the trained model for later use.

## 19. Limitations

- The dataset contains 2,000 records and may not represent all real-world shopping behavior.
- The model achieved 61% accuracy on the testing data.
- Predictions depend on the quality and features of the dataset.
- The top 10 recommendations are selected from existing testing records, not from a personalized new-customer input.
- The model may produce incorrect predictions.

## 20. Future Scope

- Use a larger real-world shopping dataset.
- Improve model performance through feature engineering and parameter tuning.
- Develop a web-based user interface.
- Allow users to enter customer information and receive predictions.
- Build a personalized recommendation system.
- Add more product and customer information.

## 21. Conclusion

The Online Shopping Recommendation System demonstrates how Machine Learning can be applied to online shopping data to predict customer purchase behavior.

The project uses Python, data analysis, visualization, and the Random Forest Classifier to process shopping information and generate predictions.

The model achieved 61% accuracy and a ROC-AUC score of 0.641 on the testing dataset. It also generated a ranked list of the top 10 product records based on predicted purchase probability.

Overall, this project provides practical experience in data preprocessing, Machine Learning model training, prediction, evaluation, and product recommendation.

## 22. References

- Python Documentation: https://docs.python.org/3/
- Pandas Documentation: https://pandas.pydata.org/docs/
- NumPy Documentation: https://numpy.org/doc/
- Matplotlib Documentation: https://matplotlib.org/stable/
- Seaborn Documentation: https://seaborn.pydata.org/
- Scikit-learn Documentation: https://scikit-learn.org/stable/