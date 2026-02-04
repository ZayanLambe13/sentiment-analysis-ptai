# Trader Performance vs Market Sentiment Analysis

## Objective
This project analyzes how Bitcoin market sentiment (Fear vs Greed) influences trader behavior and performance on Hyperliquid.  
The goal is to identify behavioral patterns and derive actionable trading insights.

---

## Datasets
1. **Bitcoin Fear & Greed Index**
   - Columns: timestamp, value, classification, date

2. **Hyperliquid Historical Trader Data**
   - Includes: account, side, size_usd, closed_pnl, trade_id, timestamp, etc.

---

## Methodology
- Converted all timestamps to daily granularity
- Aggregated trades at **account × day** level
- Engineered metrics:
  - Daily PnL
  - Win rate
  - Trade frequency
  - Long/Short ratio
- Merged trader data with sentiment data by date
- Compared performance and behavior across Fear vs Greed regimes
- Segmented traders by behavior (frequency, consistency, bias)

---

## Key Insights
- Trader performance differs significantly between Fear and Greed days
- Trade frequency and directional bias change with sentiment
- Consistent traders outperform volatile traders during Fear regimes

---

## Strategy Recommendations
- Reduce activity and risk during Fear sentiment
- Allow selective aggression during Greed sentiment
- Prefer consistent traders in risk-off markets

---

## Project Structure
sentiment-analysis-ptai/
│
├── data/
│ ├── fear_greed_index.csv
│ └── historical_data.csv
│
├── notebooks/
│ └── analysis.ipynb
│
├── charts/
│ ├── pnl_fear_vs_greed.png
│ ├── trades_by_sentiment.png
│ └── leverage_bias.png
│
├── README.md
└── requirements.txt


---

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook

Open analysis.ipynb and run all cells sequentially.