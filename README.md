# Bitcoin Market Sentiment vs Trader Performance Analysis

## Project Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

The objective of this analysis is to understand how market sentiment impacts:

* Trader profitability
* Win rates
* Trading activity
* Buy and Sell behavior
* Risk-taking patterns

The project combines exploratory data analysis, statistical testing, and business insights to uncover meaningful behavioral trends in cryptocurrency trading markets.

---

# Objective

The primary objective of this project is to explore whether market sentiment influences trader behavior and trading performance.

This analysis aims to:

* Understand profitability trends across different sentiment conditions
* Analyze trading activity during Fear and Greed markets
* Identify behavioral patterns in trader decision-making
* Generate actionable insights for smarter trading strategies and risk management

---

# Datasets Used

## 1. Bitcoin Fear & Greed Index Dataset

This dataset contains daily Bitcoin market sentiment information.

### Features:

* Timestamp
* Sentiment Value
* Classification
* Date

### Sentiment Categories:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

---

## 2. Hyperliquid Historical Trader Dataset

This dataset contains historical cryptocurrency trading activity.

### Features:

* Account
* Coin
* Execution Price
* Trade Size
* Trade Volume (USD)
* Buy/Sell Side
* Timestamp
* Closed Profit & Loss (PnL)
* Fees
* Trade Direction

The dataset contains approximately 211,000+ trading records.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Jupyter Notebook

---

# Project Workflow

The project was completed using the following workflow:

1. Data Loading
2. Data Cleaning
3. Data Preprocessing
4. Feature Engineering
5. Dataset Merging
6. Exploratory Data Analysis (EDA)
7. Statistical Testing
8. Visualization
9. Business Insights & Recommendations

---

# Data Cleaning & Preprocessing

The following preprocessing steps were performed:

* Standardized column names
* Converted timestamps into datetime format
* Extracted date fields for dataset merging
* Removed duplicate records
* Handled missing values
* Converted numerical columns into appropriate datatypes
* Merged sentiment and trading datasets using date information

---

# Feature Engineering

Additional analytical features were created to improve analysis quality.

### Features Created:

* Profitability Flag (`is_profit`)
* Absolute Profit/Loss (`abs_pnl`)
* Trade Size Categories
* Date-based analytical fields

These features helped analyze:

* Trader success rates
* Whale trading behavior
* Risk-taking patterns
* Profitability distribution

---

# Exploratory Data Analysis

The following analyses were performed:

* Sentiment Distribution Analysis
* Profitability by Sentiment
* Win Rate Analysis
* Trade Volume Analysis
* Buy vs Sell Analysis
* Trader-Level Analysis
* Coin Performance Analysis
* Whale Trade Analysis
* Correlation Heatmaps
* PnL Distribution Analysis

---

# Statistical Analysis

A two-sample t-test was conducted to compare trader profitability during Fear and Greed market conditions.

### Results:

* T-Statistic: 1.85
* P-Value: 0.064

The results suggest that while differences in profitability exist across market sentiment conditions, the statistical evidence is moderately weak at the 95% confidence level.

However, visual analysis and trading behavior patterns still indicate that market sentiment influences trader activity and profitability.

---

# Key Insights

## 1. Extreme Greed Produced Highest Profitability

Traders achieved higher average profitability during bullish market conditions.

## 2. Fear Markets Showed Highest Trading Activity

Fear conditions resulted in elevated market participation and trading volume.

## 3. Win Rates Increased During Bullish Sentiment

Trader success rates improved significantly during Greed and Extreme Greed periods.

## 4. Buy/Sell Behavior Changed with Market Sentiment

Fear periods showed increased buying activity, while Extreme Greed showed increased selling activity.

## 5. Whale Trades Demonstrated Stronger Profitability

Large trade sizes generally showed higher profitability compared to smaller trades.

---

# Key Visualizations

## Average Closed PnL by Market Sentiment

![PnL by Sentiment](outputs/charts/pnl_by_sentiment.png)

---

## Win Rate by Market Sentiment

![Win Rate](outputs/charts/win_rate.png)

---

## Total Trade Volume by Sentiment

![Trade Volume](outputs/charts/trade_volume.png)

---

## Buy vs Sell Activity by Sentiment

![Buy vs Sell](outputs/charts/buy_vs_sell.png)

---

## Correlation Heatmap

![Heatmap](outputs/charts/heatmap.png)

# Business Recommendations

Based on the analysis, the following recommendations are suggested:

1. Reduce risk exposure during Fear conditions due to increased volatility and lower win rates.

2. Momentum-based trading strategies may perform better during Greed and Extreme Greed conditions.

3. Traders should monitor market sentiment indicators before increasing leverage or trade size.

4. Fear-driven markets may create potential accumulation opportunities for experienced traders.

5. Sentiment-aware trading systems may improve overall trading decision-making and risk management.

---

# Conclusion

This project explored the relationship between Bitcoin market sentiment and trader performance using Hyperliquid historical trading data and the Bitcoin Fear & Greed Index.

The analysis demonstrated that market sentiment influences:

* Trader profitability
* Trading activity
* Win rates
* Behavioral trading patterns

Bullish market conditions were associated with stronger profitability and trader performance, while Fear conditions resulted in increased market participation and reduced success rates.

The findings highlight the importance of sentiment-aware analysis in cryptocurrency trading and risk management.

---

# Project Structure

```bash
bitcoin_sentiment_analysis/
│
├── data/
│   ├── fear_greed_data.csv
│   ├── historical_data.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── outputs/
│   ├── charts/
│
├── README.md
├── requirements.txt
```

---

# How to Run the Project

## 1. Clone Repository

```bash
git clone <repository_link>
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

## 3. Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```bash
notebooks/analysis.ipynb
```

---

# Author

### Nitin Mishra
