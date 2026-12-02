# LSTM-Daily-Minimum-Temperature-Forecasting

## 1. Introduction

This project demonstrates the implementation of a Long Short-Term Memory (LSTM) neural network for time-series forecasting using historical weather data.

LSTM is a type of Recurrent Neural Network (RNN) designed to process sequential data by maintaining and updating information through its internal memory mechanism. Unlike conventional feedforward neural networks, LSTM can learn relationships between observations across different time steps, making it suitable for applications involving sequential data.

In this project, an LSTM model is developed to predict daily minimum temperatures using historical weather measurements. The model analyzes temperature records from the previous 30 days to estimate the minimum temperature of the following day.

The implementation is developed using Python and TensorFlow/Keras in Google Colab.

### Project Objectives

- Understand the application of LSTM in processing sequential and time-series data.
- Prepare and preprocess historical temperature measurements for model training.
- Develop and train an LSTM model using TensorFlow/Keras.
- Evaluate the model using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).
- Visualize and compare actual temperatures with predicted temperatures.

## 2. Case Description

### Problem Statement

Weather forecasting is an important real-world application because weather conditions, particularly temperature, change over time and can be influenced by previous observations.

The problem addressed in this project is the prediction of daily minimum temperatures based on historical weather measurements.

The objective is to develop an LSTM model that can identify patterns and relationships in historical temperature data and use them to estimate future temperatures.

### Proposed Solution

An LSTM neural network is used to analyze historical temperature measurements and predict the minimum temperature of the next day.

The model uses a sliding window approach, where 30 consecutive days of temperature measurements serve as the input for predicting the temperature of the following day.

For example:

| Input Data | Prediction Target |
|---|---|
| Day 1–30 | Day 31 |
| Day 2–31 | Day 32 |
| Day 3–32 | Day 33 |
| Day 4–33 | Day 34 |

This approach allows the model to learn sequential patterns and utilize information from previous observations when generating predictions.

### Why LSTM?

LSTM is selected because it is specifically designed to learn dependencies in sequential data. Its cell state and gating mechanisms help preserve relevant information across multiple time steps.

This makes it suitable for time-series forecasting problems where previous observations may influence future values.

## 3. Data Description

### Dataset Information

The dataset used in this project is the **Daily Minimum Temperatures in Melbourne dataset**.

The dataset contains historical daily minimum temperature measurements recorded in Melbourne, Australia, between 1981 and 1990.

| Attribute | Description |
|---|---|
| Dataset Name | Daily Minimum Temperatures |
| Location | Melbourne, Australia |
| Time Period | 1981–1990 |
| Number of Observations | 3,650 |
| Data Frequency | Daily |
| Features | Date, Temperature |
| Temperature Unit | Degrees Celsius |
| File Format | CSV |

### Dataset Source

The dataset is available from the following source:

https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv

### Data Preprocessing

Before training the LSTM model, several preprocessing steps are performed:

1. **Data Loading:** The CSV dataset is loaded using Pandas.
2. **Date Conversion:** The date column is converted into a datetime format.
3. **Normalization:** Temperature values are normalized between 0 and 1 using MinMaxScaler.
4. **Data Splitting:** The dataset is divided chronologically into 80% training data and 20% testing data.
5. **Sequence Creation:** A sliding window of 30 consecutive observations is created to predict the temperature of the next day.

The input data is structured into three dimensions:

`(Samples, Time Steps, Features)`

For this project, each input sequence contains 30 time steps and one feature, representing daily minimum temperature.

## 4. Performance Analysis

### Model Configuration

The LSTM model uses the following architecture and training parameters:

| Component | Configuration |
|---|---|
| First LSTM Layer | 64 units |
| First Dropout Layer | 0.2 |
| Second LSTM Layer | 32 units |
| Second Dropout Layer | 0.2 |
| Output Layer | Dense (1 unit) |
| Optimizer | Adam |
| Loss Function | Mean Squared Error |
| Epochs | 20 |
| Batch Size | 32 |
| Input Sequence Length | 30 days |

### Evaluation Metrics

The model is evaluated using two metrics:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between the predicted and actual temperatures.
- **Root Mean Squared Error (RMSE):** Measures the magnitude of prediction errors while giving larger errors greater weight.

### Experimental Results

After training and testing the model, the following results were obtained:

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 1.854 °C |
| Root Mean Squared Error (RMSE) | 2.396 °C |

### Results Interpretation

The model achieved an MAE of 1.854 °C, meaning that its predictions differ from the actual temperatures by approximately 1.854 °C on average.

The RMSE of 2.396 °C indicates that the model also experiences some larger prediction errors, as RMSE gives greater weight to larger differences.

Based on the prediction graph, the predicted temperatures generally follow the overall trends of the actual temperature measurements. However, the model sometimes struggles to capture sudden temperature fluctuations and extreme changes, resulting in differences between the predicted and actual values.

Overall, the results demonstrate that the LSTM model can learn useful patterns from historical weather data and apply them to predict future temperatures. Although the predictions are not perfectly accurate, the model successfully demonstrates the application of LSTM in a real-world time-series forecasting problem.

## 5. Coding

### Technologies and Libraries

The implementation uses the following technologies:

- **Python:** Main programming language.
- **Google Colab:** Cloud-based development environment.
- **TensorFlow/Keras:** Building and training the LSTM model.
- **Pandas:** Loading and processing the dataset.
- **NumPy:** Numerical operations and array manipulation.
- **Matplotlib:** Visualizing temperature data and prediction results.
- **Scikit-learn:** Data normalization and model evaluation.

### Implementation Workflow

The project follows these implementation steps:

1. Import the required libraries.
2. Load the historical temperature dataset.
3. Visualize the temperature measurements.
4. Normalize and prepare the data.
5. Create training and testing sequences.
6. Build the LSTM architecture.
7. Train the model using the training dataset.
8. Generate predictions using the testing dataset.
9. Evaluate the model using MAE and RMSE.
10. Visualize the actual and predicted temperatures.

### Source Code

The complete implementation, including data preprocessing, LSTM model construction, model training, evaluation, and visualization, is available in the Google Colab notebook.

**Google Colab Notebook:** https://colab.research.google.com/drive/1-uZOvyRqLDKsDfIgXHijLcRWkuC3t3r5?usp=sharing

**Dataset:** https://github.com/jbrownlee/Datasets/blob/master/daily-min-temperatures.csv

---

## Conclusion

This project demonstrates the use of Long Short-Term Memory (LSTM) networks for predicting daily minimum temperatures using historical weather data.

By processing temperature measurements from the previous 30 days, the model learns sequential patterns and uses the information to estimate the temperature of the following day.

The experimental results show an MAE of 1.854 °C and an RMSE of 2.396 °C. These results indicate that the model can capture general temperature trends, although it still has difficulty predicting sudden temperature fluctuations.

Through this implementation, the fundamental concepts of RNN and LSTM, including sequential data processing, hidden states, memory mechanisms, training, and model evaluation, are demonstrated in a practical real-world application.
