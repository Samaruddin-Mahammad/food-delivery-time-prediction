# Food Delivery Time Prediction

## 1. Project Overview

Food Delivery Time Prediction is a Machine Learning project that aims to predict the estimated time required to deliver food orders to customers.

The project analyses different factors related to food delivery, such as delivery person information, distance, weather conditions, traffic conditions and other available features.

The goal is to develop a regression model that can estimate delivery time and help improve delivery planning and customer satisfaction.

## 2. Business Problem

Food delivery companies need accurate delivery time estimates to improve customer experience and operational efficiency.

Incorrect delivery estimates can result in customer dissatisfaction and poor delivery planning.

This project uses historical delivery data and machine learning techniques to predict delivery time in minutes.

## 3. Project Objectives

- Analyse historical food delivery data.
- Perform data cleaning and preprocessing.
- Explore relationships between delivery features and delivery time.
- Develop machine learning regression models.
- Evaluate and compare model performance.
- Identify important features affecting delivery time.

## 4. Dataset

**Dataset:** Food Delivery Time Prediction (`train.csv`)

**Location:** `Data/train.csv`

The dataset contains historical food delivery records, including information about delivery personnel, order details, environmental conditions and delivery time.

**Target variable:** `Time_taken(min)`

## 5. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib / Plotly
- Scikit-learn
- Jupyter Notebook
- Git and GitHub

## 6. Project Methodology

The project follows these steps:

1. **Data Collection:** Load the food delivery dataset.
2. **Data Inspection:** Examine dataset dimensions, columns, data types and missing values.
3. **Data Cleaning:** Handle missing values, duplicates and inconsistent data.
4. **Feature Engineering:** Prepare useful features for machine learning.
5. **Exploratory Data Analysis:** Analyse delivery-time patterns using visualizations.
6. **Data Preprocessing:** Prepare numerical and categorical features.
7. **Model Training:** Train regression models to predict delivery time.
8. **Model Evaluation:** Evaluate predictions using regression metrics.
9. **Feature Importance:** Identify the features that contribute to model predictions.

## 7. Model Evaluation

The models are evaluated using:

- **MAE (Mean Absolute Error):** Average absolute prediction error.
- **MSE (Mean Squared Error):** Average squared prediction error.
- **RMSE (Root Mean Squared Error):** Square root of the average squared prediction error.
- **R² Score:** Measures how much variation in delivery time is explained by the model.

### Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Model 1 | Add result | Add result | Add result |
| Model 2 | Add result | Add result | Add result |
| Best Model | Add result | Add result | Add result |

*Replace the placeholders with your actual notebook results.*

## 8. Project Screenshots

### 1. Delivery Time Distribution
![Delivery Time Distribution](screenshots/Delivery%20time%20distribution.png)

### 2. Delivery Time by Traffic Density
![Delivery Time by Traffic Density](screenshots/Delivery%20time%20by%20traffic%20density.png)

### 3. Delivery Time by Weather
![Delivery Time by Weather](screenshots/Delivery%20time%20by%20weather.png)

### 4. Distance and Delivery Time
![Distance and Delivery Time](screenshots/Distance%20and%20delivery%20time.png)

### 5. Model Comparison Chart
![Model Comparison Chart](screenshots/Model%20comparison%20chart.png)

### 6. Top 15 Important Features
![Top 15 Important Features](screenshots/Top%2015%20Important%20Features.png)

### 7. Actual vs Predicted Delivery Time
![Actual vs Predicted Delivery Time](screenshots/Actual%20vs%20predicted%20delivery%20time.png)

- Exploratory data analysis
- Delivery time distribution
- Actual vs predicted delivery time
- Model performance comparison
- Feature importance
>>>>>>> Stashed changes

### 3. Delivery Time by Traffic Density
![Delivery Time by Traffic Density](screenshots/Delivery%20time%20by%20traffic%20density.png)

### 4. Distance and Delivery Time
![Distance and Delivery Time](screenshots/Distance%20and%20delivery%20time.png)

### 5. Actual vs Predicted Delivery Time
![Actual vs Predicted](screenshots/Actual%20vs%20predicted%20delivery%20time.png)

### 6. Model Comparison
![Model Comparison](screenshots/Model%20comparison%20chart.png)

### 7. Top 15 Important Features
![Feature Importance](screenshots/Top%2015%20Important%20Features.png)
Example:

```text
screenshots/
├── eda_overview.png
├── delivery_time_distribution.png
├── model_comparison.png
├── model_evaluation.png
└── feature_importance.png
```

## 9. Conclusion

This project demonstrates how machine learning regression techniques can be used to estimate food delivery time from historical delivery data.

The project includes data preprocessing, exploratory data analysis, feature engineering, model training and evaluation.

The final model can help provide estimated delivery times and support better delivery planning.

## 10. Repository Structure

```text
food-delivery-time-prediction/
│
├── Data/
│   └── train.csv
│
├── Notebooks/
│   └── Food-Delivery-Time-Prediction.ipynb
│
├── screenshots/
│
├── .gitignore
├── README.md
└── requirements.txt
```

## 11. How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Samaruddin-Mahammad/food-delivery-time-prediction.git
```

2. Open the project folder:

```bash
cd food-delivery-time-prediction
```

3. Install the required packages:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Notebooks/Food-Delivery-Time-Prediction.ipynb` and run the cells.

---

**Project:** Food Delivery Time Prediction  
**Author:** Samaruddin Mahammad
