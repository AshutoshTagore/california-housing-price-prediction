California House Price Prediction using Linear Regression
This project is a comprehensive data analysis and machine learning assignment focused on predicting median house values in California using the 1990 census data. The analysis employs various linear regression techniques, from a basic single-predictor model to an optimized multi-feature model with regularization.
An interactive dashboard created with HTML, CSS, and JavaScript libraries like Chart.js and Plotly.js visually presents the findings of this analysis.
📋 Table of Contents
Project Overview
Dataset
Methodology
Key Findings & Visualizations
Model Performance Summary
How to Run This Project
Technologies Used
📖 Project Overview
The primary objective is to build a linear regression model that accurately predicts median house values. The project follows a structured approach:
Data Exploration: Understand the dataset's structure, statistics, and quality.
Baseline Modeling: Create a simple linear regression model to establish a performance baseline.
Advanced Modeling: Build a multiple linear regression model, perform diagnostics, and enhance it with feature engineering.
Optimization: Use regularization techniques (Ridge and Lasso) to improve model generalization and prevent overfitting.
📊 Dataset
The project uses the California Housing dataset available via scikit-learn.
Target Variable: MedHouseVal (Median house value)
Features:
MedInc: Median income in block group
HouseAge: Median house age in block group
AveRooms: Average number of rooms per household
AveBedrms: Average number of bedrooms per household
Population: Block group population
AveOccup: Average number of household members
Latitude: Block group latitude
Longitude: Block group longitude
⚙️ Methodology
The analysis is divided into three main parts:
Part 1: Data Exploration & Single Predictor Modeling
Loaded and performed exploratory data analysis (EDA).
Built a simple linear regression model using MedInc as the sole predictor.
Part 2: Multiple Predictors & Model Diagnostics
Expanded the model to a multiple linear regression model with 5 features.
Analyzed feature relationships using a correlation matrix and heatmap to check for multicollinearity.
Validated model assumptions through residual analysis, normality checks (Q-Q plot), and outlier detection.
Part 3: Model Optimization & Enhancement
Evaluated model generalization by splitting data into training and testing sets.
Improved model performance by engineering new features (RoomsPerHousehold, BedroomsPerRoom, MedInc_Squared).
Applied Ridge (L2) and Lasso (L1) regularization to find the optimal model and prevent overfitting.
📈 Key Findings & Visualizations
The project generated several key visualizations to analyze the data and model performance:
Scatter Plot with Regression Line: Showed a clear positive linear relationship between Median Income and House Value.
Correlation Heatmap: Revealed that MedInc is the most correlated feature with the target variable and identified high multicollinearity between Latitude/Longitude and AveRooms/AveBedrms.
Residual & Q-Q Plots: Confirmed that the model's residuals were approximately normally distributed but showed signs of heteroscedasticity.
Performance Comparison Charts: Visualized the improvement in R² and RMSE as the model complexity increased.
Regularization Performance Plot: Showed that Ridge regression with an alpha of 1.0 was the optimal model among the tested options.
🏆 Model Performance Summary
The model's performance improved significantly with each step:
Model Version
R² (Testing Set)
RMSE (Testing Set)
1. Simple Linear Regression
0.4589
0.8421
2. Multiple Linear Regression
0.5090
0.8021
3. Enhanced (Feature Eng.)
0.6000
0.7240
4. Optimized (Ridge α=1.0)
0.6007
0.7233

Feature engineering provided the most substantial boost in accuracy, and Ridge regularization offered a final marginal improvement and increased robustness.
🚀 How to Run This Project
To explore this project on your local machine, follow these steps:
Clone the repository:
git clone [https://github.com/AshutoshTagore/california-house-prediction.git](https://github.com/AshutoshTagore/california-house-prediction.git)
cd california-house-prediction


Create and activate a virtual environment:
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`


Install the required libraries:
pip install -r requirements.txt


Explore the analysis:
To view the interactive dashboard, open the House_Price_Prediction_Dashboard.html file in your web browser.
To run the original Python code, start Jupyter Notebook:
jupyter notebook Tagore_Ashutosh_Code.ipynb


🛠️ Technologies Used
Data Analysis & Modeling: Python, Pandas, NumPy, Scikit-learn, Statsmodels
Data Visualization: Matplotlib, Seaborn
Interactive Dashboard: HTML, Tailwind CSS, Chart.js, Plotly.js
Development Environment: Jupyter Notebook
