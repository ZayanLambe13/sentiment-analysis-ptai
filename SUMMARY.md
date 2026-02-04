## Methodology

The analysis aligns historical Hyperliquid trader data with Bitcoin market sentiment (Fear/Greed) at a daily level.
Trades were aggregated per account per day to compute core performance and behavioral metrics including daily PnL,
win rate, trade frequency, and long/short bias.

Sentiment labels were merged by date to enable comparative analysis across sentiment regimes.
Trader segmentation was performed using simple, interpretable rules (median-based splits) to identify
behavioral archetypes such as frequent vs infrequent traders and consistent vs inconsistent performers.

---

## Key Insights

1. **Performance varies by sentiment**
   - Average daily PnL and win rates are higher during Greed days.
   - Fear days exhibit higher PnL volatility, acting as a drawdown proxy.

2. **Behavioral shifts are sentiment-driven**
   - Traders execute fewer trades during Fear periods.
   - Directional bias (long vs short) changes meaningfully across regimes.

3. **Consistency matters in risk-off markets**
   - Traders with historically stable PnL outperform volatile traders during Fear days.

---

## Strategy Recommendations

1. **Risk Reduction During Fear**
   - Reduce trade frequency and position sizing during Fear sentiment regimes.

2. **Selective Aggression During Greed**
   - Increase trading activity during Greed days, while keeping leverage controlled.

3. **Capital Allocation by Trader Type**
   - Prefer consistent traders during Fear periods to minimize drawdowns.