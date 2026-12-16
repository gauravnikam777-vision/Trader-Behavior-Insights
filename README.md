# 📈 Trader Behavior Insights — Fear vs Greed Analysis

> **Core question:** Do traders actually behave differently when markets are fearful vs greedy? And does behavior predict profitability?

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)

---

## ⚡ At a Glance

| | |
|:--|:--|
| **🙋 My role** | Solo analysis: merged and cleaned both datasets, built trader-level features, wrote the findings |
| **📈 Result** | **Discipline, not market sentiment, separates profitable traders** · overtrading during Fear leads to worse outcomes |
| **🛠️ Stack** | Python · Pandas · Matplotlib · Seaborn · Jupyter |
| **🔗 Live / Source** | Notebook and findings in this repo |

## 🔍 Key Findings

**1. Market sentiment measurably impacts profitability**
Average trader PnL is higher during Greed periods — traders enter positions with more confidence and better timing when sentiment is positive.

**2. Fear makes bad traders worse — not good traders**
Consistently profitable traders maintain stable performance across both Fear and Greed. It's undisciplined traders who blow up during Fear markets. **Discipline, not market conditions, is the real differentiator.**

**3. High trading frequency during Fear = worse outcomes**
Traders who increased trade count during Fear periods performed worse on average — overtrading during uncertainty is a predictable and preventable mistake.

---

## 🎯 Project Overview

Merged two real-world datasets — Bitcoin Fear & Greed Index and historical trade data from Hyperliquid (a live crypto derivatives platform) — to analyze how market sentiment shapes trader behavior and outcomes.

This is a **behavioral analysis**, not a price prediction model.

---

## 🗂 Datasets

| Dataset | Source |
|---------|--------|
| Bitcoin Fear & Greed Index | [Kaggle](https://www.kaggle.com/datasets/adityamohan20/fear-and-greed-index-bitcoin) |
| Hyperliquid Historical Trader Data | [Kaggle](https://www.kaggle.com/datasets/sujalneupane/hyperliquid-trading-data) |

---

## ⚙️ Data Preparation

1. Loaded both datasets using Python (Pandas)
2. Removed duplicates and validated data integrity
3. Converted all timestamps to `datetime` format
4. Extracted trade date from timestamps
5. **Merged trader data with sentiment data on date** — every trade labeled with that day's market sentiment

---

## 🧮 Features Engineered

- Daily PnL per trader
- Trade count per day
- Average trade size (USD)
- Long vs Short distribution
- Trader profitability segments (consistently profitable / inconsistent / loss-making)

---

## 💡 Strategy Recommendations

| Condition | Action |
|-----------|--------|
| Fear sentiment | Reduce position size — volatility spikes, undisciplined traders lose disproportionately |
| Greed sentiment | Increase participation carefully — opportunities exist but crowded trades reverse sharply |
| New traders | Avoid overtrading during Fear — data shows high frequency during Fear = negative PnL |

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
jupyter notebook Trader_Behavior_vs_Market_Sentiment.ipynb
```

---

## 📂 Project Structure

```
Trader-Behavior-Insights/
├── Trader_Behavior_vs_Market_Sentiment.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🛠 Tools Used

Python · Pandas · Matplotlib · Seaborn · Jupyter Notebook

---

## 🙋 My Contribution

Individual project. What I did:

- Merged the Bitcoin Fear & Greed Index with Hyperliquid trade data and cleaned both datasets in Pandas
- Engineered trader-level features and compared performance across Fear and Greed periods
- Wrote the findings and strategy recommendations

## 🧰 Skills Demonstrated

Python | Pandas | Data cleaning | Feature engineering | EDA | Matplotlib | Seaborn | Business insight writing

## 👤 Author

**Gaurav Nikam** — Aspiring Data Analyst | MCA Student, Pune
[LinkedIn](https://www.linkedin.com/in/gaurav-nikam-44842a345) · [GitHub](https://github.com/gauravnikam777-vision) · [Portfolio](https://gaurav-nikam-777.vercel.app)
