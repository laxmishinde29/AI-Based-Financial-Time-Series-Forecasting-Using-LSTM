# 📈 AI-Based Financial Time Series Forecasting Using LSTM

## 📌 Project Overview

This project implements an **AI-based Financial Time Series Forecasting system** using Long Short-Term Memory (LSTM), a type of Recurrent Neural Network (RNN).

The system analyzes historical Reliance stock closing prices and predicts the next day's closing price using previous 10 days of stock price data.

The project demonstrates time-series data preprocessing, sequence generation, deep learning model development, prediction, and performance evaluation.

## 🎯 Project Objectives

- Understand and implement Time Series Forecasting.
- Apply LSTM neural networks to sequential financial data.
- Predict future stock closing prices using historical data.
- Understand Min-Max Scaling and sequence generation.
- Evaluate model performance using error metrics.
- Visualize actual versus predicted stock prices.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| NumPy | Numerical Operations |
| Pandas | Data Manipulation |
| Matplotlib | Data Visualization |
| Scikit-learn | Data Scaling and Evaluation |
| TensorFlow / Keras | LSTM Model Development |

## 🧠 Algorithm Used

### Long Short-Term Memory (LSTM)

LSTM is a special type of Recurrent Neural Network designed to learn patterns from sequential data.

It maintains information over time using four important components:

1. **Forget Gate:** Decides which previous information to forget.
2. **Input Gate:** Decides which new information to store.
3. **Candidate Memory:** Creates new candidate information.
4. **Output Gate:** Determines the information passed to the next step.

LSTM is useful for time-series forecasting because it can learn relationships between previous and future observations.

## ⚙️ Project Workflow

1. Load historical Reliance stock dataset.
2. Convert dates into datetime format.
3. Sort records chronologically.
4. Extract stock closing prices.
5. Apply Min-Max Scaling to normalize values between 0 and 1.
6. Create time-series sequences using the previous 10 days.
7. Reshape input data into the 3D format required by LSTM.
8. Split the dataset into 80% training and 20% testing data.
9. Build a stacked LSTM neural network.
10. Train the model using Adam optimizer and Mean Squared Error loss.
11. Generate predictions on test data.
12. Convert scaled predictions back to original stock prices.
13. Evaluate the model using MAE, MSE, and RMSE.
14. Visualize actual versus predicted prices.
15. Predict the next day's closing price.

## 🏗️ Model Architecture

The project uses the following neural network architecture:

```text
Input Layer (10 Time Steps, 1 Feature)
              |
              v
       LSTM Layer (50 Units)
              |
              v
        Dropout (20%)
              |
              v
       LSTM Layer (50 Units)
              |
              v
        Dropout (20%)
              |
              v
      Dense Layer (25 Units)
              |
              v
      Dense Layer (1 Unit)
              |
              v
   Next-Day Price Prediction
```

### Model Configuration

- Optimizer: Adam
- Loss Function: Mean Squared Error
- Epochs: 60 (maximum)
- Batch Size: 16
- Dropout Rate: 0.2
- Time Steps: 10
- Early Stopping: Patience of 10 epochs

## 📊 Model Evaluation

The model evaluates prediction performance using three metrics:

**1. Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted prices.

**2. Mean Squared Error (MSE)**

Calculates the average squared difference between actual and predicted prices.

**3. Root Mean Squared Error (RMSE)**

Calculates the square root of MSE and measures prediction error in the original price units.

## 📉 Visualizations

The project generates two important graphs:

- Actual vs Predicted Stock Prices
- Training Loss vs Validation Loss

These visualizations help understand prediction performance and model training behaviour.

## 📂 Project Structure

```text
AI-Based-Financial-Time-Series-Forecasting/
│
├── 48_Reliance_LSTM_Time_Series.py
├── marvellous_reliance_stock_sample.csv
│
├── marvellous_actual_vs_predicted_detailed.png
├── marvellous_training_loss_detailed.png
│
├── marvellous_reliance_lstm_detailed_model.h5
├── marvellous_reliance_prediction_output.csv
│
└── README.md
```

*Note: The output files are generated automatically after successful execution. The dataset must be placed in the project directory.*

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Based-Financial-Time-Series-Forecasting.git
```

### Step 2: Navigate to the Project Directory

```bash
cd AI-Based-Financial-Time-Series-Forecasting
```

### Step 3: Install Required Libraries

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow
```

### Step 4: Add the Dataset

Place the dataset named:

```text
marvellous_reliance_stock_sample.csv
```

in the same directory as the Python script.

The CSV file must contain at least these columns:

- Date
- Close

### Step 5: Run the Project

```bash
python 48_Reliance_LSTM_Time_Series.py
```

## 📁 Generated Outputs

After successful execution, the project generates:

- `marvellous_actual_vs_predicted_detailed.png` – Actual and predicted price comparison.
- `marvellous_training_loss_detailed.png` – Training and validation loss graph.
- `marvellous_reliance_lstm_detailed_model.h5` – Trained LSTM model.
- `marvellous_reliance_prediction_output.csv` – Actual prices, predicted prices, and differences.

## 🔮 Future Enhancements

- Incorporate additional stock features such as Open, High, Low, and Volume.
- Experiment with GRU and other deep learning architectures.
- Perform hyperparameter tuning to improve model performance.
- Develop an interactive dashboard for stock price visualization.
- Explore multivariate time-series forecasting.
- Improve evaluation using leakage-free preprocessing and walk-forward validation.

## ⚠️ Disclaimer

This project is developed for educational and learning purposes only. Stock market predictions are uncertain, and the model's predictions should not be considered financial or investment advice.

## 👩‍💻 Author

**Laxmi Shinde**

B.E. Information Technology Student

GitHub: [github.com/laxmishinde29](https://github.com/laxmishinde29)

LinkedIn: [linkedin.com/in/laxmishinde](https://linkedin.com/in/laxmishinde)

---

⭐ If you find this project interesting, feel free to explore the repository!
