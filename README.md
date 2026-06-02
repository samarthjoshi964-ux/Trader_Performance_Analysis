# Trader Performance vs Market Sentiment Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance on Hyperliquid. The goal is to identify how market sentiment influences trading behavior, profitability, and decision-making.

## Objective

* Analyze trader performance across different market sentiment conditions.
* Compare profitability during Fear, Greed, Extreme Fear, Extreme Greed, and Neutral periods.
* Identify behavioral patterns among different trader segments.
* Generate actionable trading recommendations based on the findings.

## Datasets Used

### 1. Bitcoin Fear & Greed Index

Columns:

* Timestamp
* Value
* Classification (Fear, Greed, Extreme Fear, Extreme Greed, Neutral)

### 2. Hyperliquid Historical Trader Data

Columns:

* Account
* Coin
* Execution Price
* Size Tokens
* Size USD
* Side
* Timestamp IST
* Closed PnL
* Fee
* Trade ID
* Transaction Details

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* GitHub

## Data Preparation

The following preprocessing steps were performed:

* Loaded both datasets.
* Checked for missing values and duplicates.
* Converted timestamps into a common date format.
* Merged trader data with market sentiment data using trading date.
* Created additional metrics such as:

  * Win/Loss Indicator
  * Average PnL
  * Win Rate
  * Trade Frequency
  * Average Trade Size

## Analysis Performed

### Sentiment-Based Performance Analysis

Compared:

* Average PnL
* Total PnL
* Win Rate
* Trade Count

Across:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

### Trader Segmentation

Traders were segmented into:

#### High Size vs Low Size Traders

Compared profitability and win rates based on trade size.

#### Frequent vs Infrequent Traders

Compared trading frequency against profitability.

#### Consistent Winners vs Inconsistent Traders

Compared trader performance using win-rate based classification.

## Key Findings

### 1. Extreme Greed Delivered Highest Profitability

* Average PnL: 67.89
* Win Rate: 46.49%

Traders achieved their best performance during Extreme Greed market conditions.

### 2. Fear Outperformed Normal Greed

Fear periods generated higher average profitability than normal Greed periods, indicating potential opportunities during market pullbacks.

### 3. High-Size Traders Significantly Outperformed

* High Size Avg PnL: 92.72
* Low Size Avg PnL: 4.38

Trade size showed a strong relationship with profitability.

### 4. Infrequent Traders Earned Higher Profits

* Infrequent Avg PnL: 95.22
* Frequent Avg PnL: 42.49

Selective trading appeared more effective than excessive trading activity.

### 5. Consistent Winners Maintained Strong Win Rates

* Consistent Winner Win Rate: 73.40%
* Inconsistent Trader Win Rate: 38.91%

Successful traders focused on consistency rather than aggressive trade frequency.

## Strategy Recommendations

### Strategy 1

Increase exposure during Extreme Greed periods while maintaining risk controls.

### Strategy 2

Reduce position size and trading activity during Neutral and Extreme Fear conditions.

### Strategy 3

Prioritize high-conviction trades rather than frequent trading to improve overall profitability.

## Visualizations

The project includes the following charts:

* Average PnL by Sentiment
* Win Rate by Sentiment
* Trade Count by Sentiment
* High Size vs Low Size Trader Performance
* Frequent vs Infrequent Trader Performance
* PnL Distribution by Market Sentiment

## Repository Structure

```text
Trader_Performance_Analysis/
│
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
│
├── notebook/
│   └── analysis.ipynb
│
├── charts/
│   ├── avg_pnl_by_sentiment.png
│   ├── win_rate_by_sentiment.png
│   ├── trade_count_by_sentiment.png
│   ├── trade_size_comparison.png
│   ├── frequency_comparison.png
│   └── pnl_distribution_boxplot.png
│
├── README.md
└── requirements.txt
```

## Conclusion

This analysis demonstrates that market sentiment significantly impacts trader performance. Extreme Greed periods produced the highest profitability, while selective trading and larger position sizes were associated with stronger results. These findings can help traders adapt their strategies based on prevailing market sentiment and trading behavior patterns.
