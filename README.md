#  Stock Market Direction Prediction Using Machine Learning

##  Project Overview

This project investigates whether short-term stock price direction can be predicted using historical market data and engineered technical indicators.

Using Apple Inc. (AAPL) as a case study, the objective is to determine whether machine learning models can extract statistically consistent signals from noisy financial time-series data and translate them into economically meaningful trading strategies.

---

##  Data Source

The dataset was collected from **Kaggle**:

> S&P 500 Historical Data  
> Source: https://www.kaggle.com/datasets/camnugent/sandp500  

The dataset contains 5 years of daily OHLCV (Open, High, Low, Close, Volume) data for S&P 500 companies.

For this project, AAPL was selected as the representative stock for modeling and strategy evaluation.

---

##  Methodology

### 1️ Data Preprocessing
- Filtered AAPL stock data
- Converted date to time-series index
- Calculated daily returns
- Removed missing values
- Avoided data leakage using time-series split

### 2️ Feature Engineering

Engineered technical indicators representing different market behaviors:

- Moving Averages (SMA_20, SMA_50)
- Momentum
- Volatility
- Volume Change
- Daily Returns

These features capture trend, risk, and behavioral market dynamics.

### 3️ Model Selection

Models Used:
- Logistic Regression (baseline)
- Random Forest (primary model)
- Optional: XGBoost (advanced)

TimeSeriesSplit was used to preserve chronological order and prevent look-ahead bias.

---

##  Evaluation Metrics

Instead of relying only on classification accuracy, the model was evaluated using:

- ROC-AUC Score
- Cross-validated performance
- Strategy cumulative returns
- Sharpe Ratio
- Maximum Drawdown
- Win Rate

---

##  Strategy Backtesting

Predicted signals were converted into trading positions:

- Long (1) if predicted upward movement
- Flat (0) otherwise

Performance was compared against:
- Buy-and-hold market strategy
- Random benchmark strategy

---

##  Robustness Analysis

To ensure practical viability, the project includes:

- High vs Low volatility regime analysis
- Random strategy benchmark comparison
- Transaction cost sensitivity testing
- Risk-adjusted performance evaluation

This ensures results are economically meaningful and not overfitted.

---

##  Key Insights

- Financial markets exhibit modest but non-random predictive patterns.
- Momentum and short-term trend indicators contribute most to predictions.
- Strategy profitability is highly sensitive to transaction costs.
- Performance varies across volatility regimes, highlighting the importance of regime awareness.

---

##  Limitations

- Single-stock analysis (AAPL only)
- No macroeconomic or sentiment features included
- No live trading execution modeling
- Financial markets are non-stationary

Future work includes walk-forward validation, portfolio-level extension, and macro/sentiment integration.

---

##  How to Run

1. Clone the repository:

```bash
git clone https://github.com/kchaitralatha-bit/Stock-Market-Direction-Prediction.git

Install required packages:

pip install -r requirements.txt

Open the notebook:

jupyter notebook

Run all cells sequentially.
