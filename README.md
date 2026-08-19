# Algorithmic Trading Model

A machine learning-based trading system for predicting T+5 stock price direction and evaluating a systematic long/short trading strategy.

## Overview

This project develops and evaluates a machine learning-driven trading strategy using historical stock market data.

The model predicts the direction of the stock price over a 5-trading-day horizon and converts the predictions into systematic long/short trading signals.

## Dataset

- Stock: Reliance Industries (RELIANCE.NS)
- Data period: 2011–2023
- Prediction horizon: T+5
- Train/Test split: Pre-2021 training data and 2021 onward test data

## Feature Engineering

Engineered 57 features covering:

- Technical indicators
- Momentum indicators
- Volatility measures
- Market-relative features
- Price and volume-based features

## Machine Learning Model

A Random Forest Classifier was optimized using:

- RandomizedSearchCV
- TimeSeriesSplit
- Class balancing
- Hyperparameter optimization

The final model uses 1000 trees.

## Trading Strategy

Model predictions are converted into systematic long/short signals.

Each position is held for 5 trading days, with trades evaluated using entry-day opening prices and exit-day closing prices.

## Results

| Metric | Result |
|---|---:|
| Total Return | 94.79% |
| Sharpe Ratio | 0.94 |
| Number of Trades | 123 |
| Accuracy | 53.04% |
| F1 Score | 0.5550 |
| Recall | 54.52% |

## Project Structure

```text
algorithmic-trading-random-forest/
│
├── algorithmic_trading_model.ipynb
└── README.md
