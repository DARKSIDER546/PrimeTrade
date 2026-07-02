# PrimeTrade.ai Data Science Assignment

## Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

The main goal is to understand whether market sentiment has any impact on trading outcomes and to identify patterns that could be useful for improving trading strategies.

---

## Dataset

The analysis uses two datasets:

**Historical Trader Data**
- Account
- Coin
- Execution Price
- Trade Size
- Side (BUY/SELL)
- Closed PnL
- Timestamp
- Other trade-related information

**Bitcoin Fear & Greed Index**
- Date
- Fear & Greed Value
- Market Sentiment Classification

---

## Approach

The project was completed in the following steps:

1. Loaded both datasets using Pandas.
2. Checked the datasets for missing values and duplicate records.
3. Converted timestamps into a common date format.
4. Merged the trading data with the Fear & Greed Index based on the trading date.
5. Performed exploratory data analysis to study trader performance under different market conditions.
6. Created visualizations to compare profitability, win rates, trading activity, and other performance metrics.
7. Summarized the findings and provided recommendations based on the analysis.

---

## Analysis Performed

The notebook includes:

- Dataset overview
- Data cleaning
- Data merging
- Executive summary using key performance indicators
- Market sentiment analysis
- Profitability analysis
- Win rate analysis
- BUY vs SELL comparison
- Coin-wise performance
- Top trader analysis
- Correlation analysis
- Statistical testing
- Final observations and recommendations

---

## Project Structure

```
PrimeTrade_Assignment/
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── PrimeTrade_Assignment.ipynb
├── README.md
└── requirements.txt
```

---

## Requirements

Install the required libraries before running the notebook.

```bash
pip install -r requirements.txt
```

or

```bash
pip install pandas numpy matplotlib seaborn scipy
```

---

## Running the Project

1. Place both datasets inside the `data` folder.
2. Open `PrimeTrade_Assignment.ipynb`.
3. Run the notebook from the first cell to the last cell.

---

## Summary

The analysis explores how trader performance changes under different market sentiment conditions. It compares profitability, trading behavior, and win rates across Fear and Greed periods to identify meaningful patterns. The findings can help in understanding how market sentiment influences trading decisions and may assist in developing better trading strategies.

---

## Author

Bandanpreet Singh

MCA (Artificial Intelligence & Machine Learning)

Chandigarh University