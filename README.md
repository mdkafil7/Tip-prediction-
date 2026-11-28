# Tip-prediction
Machine learning project of tip prediction in restaurant with Flask and Scikit-learn

Dataset Source
This project uses the Seaborn Tips dataset, an example dataset provided through the Seaborn Python library.
The dataset is loaded using the following Python code:
import seaborn as sns

tips = sns.load_dataset('tips')
The dataset is retrieved from the official Seaborn example dataset repository on GitHub:
Dataset Repository: https://github.com/mwaskom/seaborn-data
Direct CSV File: https://github.com/mwaskom/seaborn-data/blob/master/tips.csv
Dataset Description
The Tips dataset contains restaurant billing and tipping information, including:
total_bill: Total restaurant bill
tip: Tip amount paid
sex: Customer gender
smoker: Whether the customer is a smoker
day: Day of the week
time: Lunch or dinner
size: Number of people in the dining group
Data Preparation
In this project, a new target column named large_tip is created from the existing tip column. It is assigned a value of 1 when the tip is greater than $3 and 0 otherwise.
The tip and large_tip columns are then separated from the input features as required for model training.

step by step explanation:
# --- 1. Data Loading and Preprocessing --- #
# Load the tips dataset
# For logistic regression, target column is a derived column as mentioned below:
# Let's create one: 'large_tip' (True if tip is > $3, False otherwise)
# Define features (X) and target (y)
# Identify categorical and numerical features
# Create a preprocessing pipeline for categorical and numerical features
# One-hot encode categorical features, pass through numerical features
# Create the full pipeline: preprocessing + Logistic Regression
# Split data into training and testing sets
# --- 2. Model Training and Pickling --- #
# Train the model
# Evaluate the model
# Define the filename for the pickled model
# Save the trained model using pickle
# --- 3. Flask Application Setup --- #
# --- Flask API for Training (re-trains and saves the model) --- #
# --- Flask API for Prediction (loads and uses the pickled model) --- #
# Load the pre-trained model
# Get JSON data from the request
# sample data - {"total_bill": 20.0, "sex": "Female", "smoker": "No", "day": "Sun", "time": "Dinner", "size": 2}
# Convert input data to a DataFrame
# Ensure the column order and names match the training data
# Make prediction
# --- Run Flask App --- #
# To trigger re-train:
# curl -X GET http://127.0.0.1:5000/train
# To trigger predict
# curl -X POST -H "Content-Type: application/json" -d '{"total_bill": 20.0, "sex": "Female", "smoker": "No", "day": "Sun", "time": "Dinner", "size": 2}' http://127.0.0.1:5000/predict
# curl -X POST -H "Content-Type: application/json" -d "{\"total_bill\": 20.0, \"sex\": \"Female\", \"smoker\": \"No\", \"day\": \"Sun\", \"time\": \"Dinner\", \"size\": 2}" http://127.0.0.1:5000/predict
