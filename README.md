**Project Title**

Trader Behavior Insights using Market Sentiment (Fear vs Greed Analysis)

**Objective**

The objective of this project is to analyze the relationship between Bitcoin market sentiment (Fear and Greed Index) and trader behavior using historical trading data from Hyperliquid.

The analysis focuses on understanding how market sentiment influences trader performance, trading activity, and risk-taking behavior, and how these observations can help in forming smarter trading strategies.

**Dataset Description**

Two datasets were used in this analysis:

1. Bitcoin Market Sentiment Dataset

Contains daily market sentiment classified as:
Fear
Greed

Columns:
Date
Classification

2. Historical Trader Dataset (Hyperliquid)

Contains trading activity information such as:

Account
Coin traded
Trade size
Trade direction
Execution price
Closed Profit & Loss (PnL)
Timestamp

**Data Preparation**

The following preprocessing steps were performed:
Loaded both datasets using Python (Pandas)
Checked dataset dimensions and structure
Removed duplicate records
Converted timestamps into datetime format
Extracted trading date from timestamps
Standardized column names
Aligned both datasets at daily level using date
Merged trader data with market sentiment dataset

This ensured that each trade could be analyzed under corresponding market sentiment conditions.

**Feature Engineering / Key Metrics**

To analyze trader behavior, the following metrics were created:

Daily PnL per trader/account
Number of trades per day
Average trade size (USD)
Long vs Short trade distribution
Trader activity frequency
Profitability segmentation (Profitable vs Loss-making traders)

**Analysis Approach**

The analysis was performed to answer the following questions:

1. Does trader performance differ between Fear and Greed market conditions?
2. Do traders change behavior depending on sentiment?
3. Are certain trader groups more stable or profitable?

Visualizations and grouped statistical comparisons were used to support findings.

**Key Insights**
**Insight 1 — Market Sentiment Impacts Profitability**

Average trader profitability shows noticeable variation between Fear and Greed periods. Traders generally achieve better performance during Greed sentiment compared to Fear conditions, indicating stronger market confidence during positive sentiment phases.

**Insight 2 — Trading Activity Increases During Greed Markets**

Trade frequency analysis shows higher trading participation during Greed sentiment. Traders appear more active and willing to enter positions when market outlook is positive, while Fear periods show relatively cautious behavior.

**Insight 3 — Behavioral Difference Between Trader Segments**

Trader segmentation indicates that consistently profitable traders maintain relatively stable performance across sentiments, whereas loss-making traders experience larger negative outcomes during Fear markets. This suggests that disciplined trading behavior plays an important role during volatile periods.

**Strategy Recommendations (Actionable Output)**

Based on observed patterns, the following strategy ideas are proposed:

**Strategy 1 — Risk Reduction During Fear Sentiment**

During Fear market conditions, traders may reduce trade size or exposure to limit losses caused by increased uncertainty and volatility.

**Strategy 2 — Controlled Participation During Greed Markets**

Greed sentiment periods show increased profitability opportunities; however, traders should increase participation cautiously while maintaining proper risk management.

**Strategy 3 — Behavior-Based Trading Discipline**

New or inconsistent traders should avoid overtrading during negative sentiment periods and adopt structured trading strategies similar to consistently profitable trader segments.

**Conclusion**

This analysis demonstrates that market sentiment plays an important role in influencing trader behavior and performance. Greed periods encourage higher participation and profitability, while Fear periods introduce higher risk exposure.

Understanding behavioral patterns across different trader segments can help design more disciplined and sentiment-aware trading strategies.


**Tools Used...:**

Python
Pandas
Matplotlib
Seaborn

Jupyter Notebook
