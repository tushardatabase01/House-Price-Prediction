# House-Price-Prediction
House Price Prediction – Based on Data File and Generated Business Solutions. 

# House Price Prediction – Machine Learning Project
 Project Overview

This project focuses on predicting house sale prices using the Ames Housing Dataset.
It applies data preprocessing, exploratory data analysis (EDA), feature engineering, and machine learning models to build a robust price prediction system.

 
 ## Objectives

Perform data cleaning and preprocessing (handling missing values, encoding categorical features).

Conduct EDA to identify key factors affecting house prices.

Train and evaluate machine learning regression models.

Compare models and select the best-performing one for price prediction.

 Dataset Details

Rows: 1460

Columns: 81

Target Variable: SalePrice

Examples of features:

Numerical: LotArea, OverallQual, YearBuilt, GrLivArea, GarageCars, etc.

Categorical: Neighborhood, HouseStyle, RoofStyle, Exterior, etc.

 ## Tech Stack

Programming: Python (Jupyter Notebook)

Libraries:

Pandas, NumPy – Data handling

Matplotlib, Seaborn – Visualization

Scikit-learn – ML models & evaluation

 ## Workflow

Data Preprocessing

Handled missing values in features like LotFrontage, GarageYrBlt, MasVnrArea.

Encoded categorical variables.

Scaled numerical features for ML models.

Exploratory Data Analysis (EDA)

Univariate analysis of numerical and categorical columns.

Correlation heatmap for identifying key predictors.

Distribution analysis of target variable SalePrice.

Feature Engineering

Split into numerical (38 features) and categorical (43 features).

Identified top predictors like OverallQual, GrLivArea, GarageCars, YearBuilt.

Modeling

## Applied regression models:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Gradient Boosting Regressor

Evaluated models using RMSE and R² score.

Evaluation

Random Forest and Gradient Boosting performed best with higher R² and lower RMSE.

 ## Key Insights

Overall Quality (OverallQual) and Living Area (GrLivArea) were the strongest predictors of price.

Garage size and year of construction also contributed significantly.

Advanced ensemble models outperformed simple linear regression.

# Results

Achieved strong prediction accuracy with ensemble methods.

Delivered a data-driven approach to estimate property prices.
