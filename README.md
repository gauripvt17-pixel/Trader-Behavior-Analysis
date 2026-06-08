Note: historical_data.csv exceeds GitHub's web upload size limit and was excluded from the repository. The analysis notebook contains the complete workflow used on the original dataset.

# Trader Behavior Analysis Using Market Sentiment

## Project Overview

This project investigates the relationship between cryptocurrency market sentiment and trader performance using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

Rather than focusing solely on profitability, the analysis explores how market psychology influences trader behavior, risk-taking, capital allocation, and trading efficiency.

## Business Problem

Can market sentiment explain differences in trader performance?

Understanding this relationship can help traders, analysts, and trading platforms identify behavioral patterns, improve risk management, and develop sentiment-aware trading strategies.

## Datasets

### 1. Historical Trader Dataset

Contains:

* Account
* Coin
* Execution Price
* Size USD
* Closed PnL
* Timestamp
* Fee
* Direction

### 2. Bitcoin Fear & Greed Index

Contains:

* Sentiment Score (0–100)
* Sentiment Classification
* Date

## Methodology

1. Data Cleaning
2. Timestamp Conversion
3. Feature Engineering
4. Data Integration
5. Exploratory Data Analysis
6. Sentiment-Based Performance Analysis
7. Risk Efficiency Analysis
8. Coin-Level Analysis
9. Trader Consistency Analysis
10. Behavioral Insights and Recommendations

## Feature Engineering

Additional features were created:

* trade_date
* is_profit
* hour
* day_of_week
* risk_efficiency

These features enabled deeper behavioral analysis beyond basic profitability metrics.

## Key Findings

* Extreme Greed generated the highest profitability and win rates.
* Fear periods exhibited the largest average position sizes.
* Larger positions did not necessarily produce better outcomes.
* Extreme Greed delivered the highest risk-adjusted returns.
* Consistently profitable traders demonstrated adaptability across multiple sentiment regimes.
* Market conditions appeared more influential than aggressive position sizing alone.

## Business Recommendations

* Incorporate sentiment indicators into risk-management frameworks.
* Monitor position-sizing behavior during periods of extreme sentiment.
* Evaluate performance using risk-adjusted metrics rather than raw profitability.
* Study consistently profitable traders to identify repeatable behavioral patterns.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Repository Structure

├── data/

├── notebooks/

├── images/

├── README.md

├── requirements.txt

└── .gitignore

## Author

Gauri Madan

B.Tech CSE (AI/ML)

Data Analytics & Machine Learning Enthusiast
