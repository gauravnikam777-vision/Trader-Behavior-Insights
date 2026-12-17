# 📈 Trader Behavior Insights — Fear vs Greed Analysis

> **Core question:** Do traders actually behave differently when markets are fearful vs greedy? And does behavior predict profitability?

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)

---

## Reviewer decision brief

| Analytical question | Evidence |
|---|---|
| How were data connected? | Historical trades merged with a daily sentiment index after timestamp normalization and cleaning. |
| What was compared? | Daily PnL, trading frequency, trade size, and trader-level profitability segments. |
| What was observed? | In the analysed dataset, higher trading frequency during Fear was associated with lower PnL; performance varied across trader groups. |
| What needs validation? | Control for market regime, trading costs, position sizing, sample selection and out-of-sample performance. |

**Limitations:** Observational correlation is not causal or a predictive trading rule; the project is a descriptive analytics work sample, not investment guidance.


## ⚡ At a Glance

| | |
|:--|:--|
| **🙋 My role** | Solo analysis: merged and cleaned both datasets, built trader-level features, wrote the findings |
| **📈 Result** | **Trader segments show different observed performance** · higher trading frequency during Fear correlated with worse outcomes |
| **🛠️ Stack** | Python · Pandas · Matplotlib · Seaborn · Jupyter |
| **🔗 Live / Source** | Notebook and findings in this repo |

## 🔍 Key Findings

**1. Market sentiment measurably impacts profitability**
Average trader PnL was higher during Greed periods in this dataset. The data does not establish why.

**2. Fear makes bad traders worse — not good traders**
Consistently profitable traders maintain stable performance across both Fear and Greed. Performance patterns differed by segment; causal explanations require further testing.

**3. High trading frequency during Fear = worse outcomes**
Traders who increased trade count during Fear periods performed worse on average — This association needs out-of-sample validation.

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

## Follow-up analysis

- Compare like-for-like trader cohorts across sentiment periods.
- Test whether findings remain stable after accounting for costs and trade size.
- Evaluate predictive performance separately before interpreting a pattern as actionable.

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
- Wrote the findings and follow-up analysis questions

## 🧰 Skills Demonstrated

Python | Pandas | Data cleaning | Feature engineering | EDA | Matplotlib | Seaborn | Business insight writing

## 👤 Author

**Gaurav Nikam** — Data Analyst | MCA Graduate (2026)
[LinkedIn](https://www.linkedin.com/in/gaurav-nikam-ds) · [GitHub](https://github.com/gaurav-nikam-ds) · [Portfolio](https://gauravnikam.vercel.app)
