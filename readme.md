**🏠 House Price Prediction using XGBoost**
This project predicts the price of a house based on various features such as the number of bedrooms, bathrooms, square footage, and location. It uses the powerful XGBoost Regressor to achieve high accuracy.

**🚀 Overview**
The goal is to build a machine learning model that can estimate house prices by learning patterns from historical data.

**🛠️ Tools Used**
Python: The core programming language.

Pandas & NumPy: For data cleaning and mathematical operations.

Matplotlib & Seaborn: For visualizing data trends and correlations using heatmaps.

XGBoost: The machine learning algorithm used for regression.

Scikit-learn: For splitting data and calculating performance metrics.

**📊 Dataset Features**
The model analyzes several house characteristics, including:

Living Area: Square footage of the house.

Bedrooms/Bathrooms: Total count in the house.

Condition & Grade: Quality and design of the construction.

Location: Zipcode, latitude, and longitude.

Target: The price of the house.

**📝 Project Steps**
Data Loading: Importing the dataset into a Pandas DataFrame.

Data Exploration: Checking for missing values and viewing statistical summaries (mean, standard deviation, etc.).

Visualization: Using a Correlation Heatmap to see which features (like sqft_living) have the strongest impact on the price.

Model Training: Splitting the data into training and testing sets, then training the XGBoost Regressor.

Evaluation: Using regression metrics like R-squared and Mean Absolute Error (MAE) to check how close the predictions are to the actual prices.

**📈 Key Findings**
The model identifies that features like square footage and grade are often the most important factors in determining a house's value.

Heatmaps are used to visualize how features interact, ensuring the model focuses on the most relevant data.