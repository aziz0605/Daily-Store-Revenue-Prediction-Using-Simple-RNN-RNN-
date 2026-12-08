# Daily Store Revenue Prediction Using SimpleRNN (RNN)

## Project Overview

This project focuses on predicting daily store revenue using a **Simple Recurrent Neural Network (SimpleRNN)**.

The model uses historical store data, including customer footfall, advertisement spending, promotional discounts, weekend information, and temperature to predict daily revenue.

The project is developed using Python, TensorFlow, Keras, and Scikit-learn.

## Objectives

- Predict daily store revenue using an RNN model.
- Understand time-series data and sequential patterns.
- Apply data preprocessing and feature scaling.
- Build and train a SimpleRNN model.
- Evaluate prediction performance using regression metrics.
- Visualize actual and predicted revenue.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras
- Google Colab

## Dataset Information

The dataset contains daily store information with the following columns:

| Column | Description |
|---|---|
| Date | Date of the store record |
| Footfall | Number of customers visiting the store |
| Ad_Spend | Advertisement spending |
| Promo_Discount_Pct | Promotional discount percentage |
| Is_Weekend | Indicates whether the day is a weekend |
| Temperature_C | Temperature in Celsius |
| Daily_Revenue | Daily store revenue (Target) |

## Project Workflow

1. Import Required Libraries
2. Load the Dataset
3. Data Understanding and Preprocessing
4. Select Features and Target
5. Train-Test Split (80:20)
6. Feature Scaling using MinMaxScaler
7. Create Time-Series Sequences
8. Build the SimpleRNN Model
9. Train the RNN Model
10. Make Predictions
11. Evaluate Model Performance
12. Visualize Training and Validation Loss
13. Visualize Actual vs Predicted Revenue
14. Actual vs Predicted Scatter Plot
15. Save Predictions and Trained Model

## Model Architecture

The SimpleRNN model contains:

- Input Layer
- SimpleRNN Layer (64 Units)
- Dropout Layer (0.1)
- SimpleRNN Layer (32 Units)
- Dense Layer (16 Units)
- Output Layer (1 Unit)

**Optimizer:** Adam

**Loss Function:** Mean Squared Error (MSE)

**Sequence Length:** 10 Days

**Epochs:** 100 (with Early Stopping)

## Model Evaluation

The model performance is evaluated using the following metrics:

- **R² Score:** Measures how well the model explains the variation in revenue.
- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving more weight to larger errors.

The actual metric values are displayed after running the notebook.

## Visualizations

The project includes:

- Training Loss vs Validation Loss
- <img width="855" height="470" alt="image" src="https://github.com/user-attachments/assets/a1999521-b2ee-4b8b-bf9a-c300947352ec" />

- Actual vs Predicted Daily Revenue
- <img width="1023" height="470" alt="image" src="https://github.com/user-attachments/assets/14abe14d-0934-48e1-aa78-1be219bfa5bb" />

- Actual vs Predicted Revenue Scatter Plot
- <img width="635" height="547" alt="image" src="https://github.com/user-attachments/assets/a0ba407e-b110-47d8-bf94-0f756ee53e6b" />


## Output Files

After running the notebook, the following files are generated:

- `sales_revenue_predictions.csv` – Contains actual and predicted revenue values.
- `sales_revenue_rnn_model.keras` – Saved trained RNN model.

## How to Run

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Upload the required CSV dataset when prompted.
4. Run all notebook cells.
5. View the model evaluation results and visualizations.

## Required Dataset Columns

Make sure your CSV file contains these columns:

`Date`, `Footfall`, `Ad_Spend`, `Promo_Discount_Pct`, `Is_Weekend`, `Temperature_C`, `Daily_Revenue`

## Conclusion

This project demonstrates how Recurrent Neural Networks can be applied to time-series forecasting for daily store revenue prediction.

It provides practical experience in data preprocessing, feature scaling, sequence creation, deep learning model development, evaluation, and visualization.

---

**Project Type:** Machine Learning / Deep Learning

**Algorithm:** Simple Recurrent Neural Network (SimpleRNN)

**Target Variable:** Daily_Revenue
#AUTHOR:
A.ABDUL  AZIZ
