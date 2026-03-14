# Trader Performance vs Market Sentiment Analysis

## Overview

This project analyzes the relationship between **Bitcoin market sentiment (Fear vs Greed)** and **trader behavior on the Hyperliquid platform**.
By combining sentiment data with historical trading activity, the goal is to understand whether market psychology influences trading decisions, performance, and risk-taking behavior.

The analysis focuses on identifying **patterns in trader profitability and behavior under different sentiment conditions**, and translating those patterns into **actionable trading insights**.

---

# Dataset Description

## 1. Bitcoin Market Sentiment Dataset

This dataset provides daily market sentiment classification based on the **Fear & Greed Index**.

Columns include:

* **Date** – Daily date of sentiment observation
* **Classification** – Market sentiment category (Fear or Greed)

Purpose:

* Represents **overall market psychology**
* Used to compare trader behavior across sentiment conditions.

---

## 2. Hyperliquid Historical Trader Dataset

This dataset contains **trade-level data from traders on Hyperliquid**.

Important fields include:

* **account** – Unique trader identifier
* **symbol** – Asset traded
* **execution price** – Price at which the trade was executed
* **size** – Position size
* **side / Direction** – Long or Short trade
* **Timestamp IST** – Time of execution
* **closedPnL** – Profit or loss from closed trades
* **leverage** – Leverage used for the trade

Purpose:

* Analyze trader performance and behavior under different sentiment conditions.

---

# Methodology

The analysis was conducted in several stages:

### 1. Data Cleaning

* Removed duplicate rows
* Checked for missing values
* Converted timestamps into a standardized datetime format
* Extracted **daily date values** for analysis

### 2. Dataset Alignment

To compare sentiment and trading activity:

* Trader data timestamps were converted to daily dates
* Sentiment data was also converted to daily format
* Both datasets were merged on **date**

This allowed each trade to be associated with **market sentiment for that day**.

### 3. Feature Engineering

Several analytical metrics were created:

* **Win indicator** (profitable vs losing trade)
* **Daily PnL per trader**
* **Trade frequency**
* **Average trade size**
* **Leverage distribution**
* **Long vs Short ratio**

These features help measure both **performance and behavior**.

### 4. Behavioral Analysis

Trader activity was compared between **Fear vs Greed days**, including:

* Average PnL
* Win rate
* Trading frequency
* Position sizes
* Leverage usage

### 5. Trader Segmentation

Traders were segmented into behavioral groups:

1. **High vs Low Leverage Traders**
2. **Frequent vs Infrequent Traders**
3. **Consistent vs Volatile Traders**

This segmentation helps identify **different risk profiles and strategies used by traders**.

---

# Key Insights

### Insight 1 — Increased Trading Activity During Greed

Trading frequency tends to increase during **Greed sentiment periods**, indicating that traders are more active when markets appear bullish.

This behavior suggests that traders may be reacting to market optimism and momentum.

---

### Insight 2 — High Leverage Leads to Higher Profit Variability

Traders using **high leverage show significantly higher PnL volatility**, with both larger gains and larger losses.

This indicates that leverage is a major driver of **risk exposure and profit variability**.

---

### Insight 3 — Fear Markets Show More Cautious Trading

During **Fear sentiment days**, traders tend to:

* Trade slightly less frequently
* Use smaller position sizes
* Show marginally better win rates

This may indicate that traders behave more cautiously during bearish or uncertain market conditions.

---

### Insight 4 — Frequent Traders Experience Larger Profit Swings

Frequent traders tend to show **higher variability in profitability**, suggesting that high trading frequency may increase exposure to market noise and volatility.

---

# Strategy Recommendations

Based on the observed patterns, the following strategy rules can be considered:

### Strategy 1 — Reduce Leverage During Fear Markets

During Fear sentiment periods, traders should reduce leverage and prioritize high-confidence trades.

Lower leverage helps minimize downside risk when markets are uncertain.

---

### Strategy 2 — Avoid Overtrading During Greed Markets

Trading activity increases significantly during Greed periods, which can lead to **overtrading and reduced discipline**.

Implementing trade limits or stricter risk rules may help maintain consistent performance.

---

### Strategy 3 — Apply Leverage Controls

Since high leverage significantly increases PnL volatility, traders should apply **leverage caps or risk-adjusted position sizing** to manage drawdown risk.

---

# Visualizations Generated

The analysis includes several charts:

* PnL by Market Sentiment
* Win Rate by Sentiment
* Leverage Distribution
* Long vs Short Trade Ratio
* PnL Distribution by Leverage Group
* Trade Frequency by Sentiment

These visualizations help highlight the relationship between **market psychology and trading behavior**.

---

# How to Run the Project

### 1. Clone the Repository

```
git clone https://github.com/yourusername/trader-sentiment-analysis.git
cd trader-sentiment-analysis
```

### 2. Install Required Libraries

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Run the Notebook

Open the notebook:

```
trader_sentiment_analysis.ipynb
```

Run all cells to reproduce the analysis and charts.

---

# Project Structure

```
trader-sentiment-analysis
│
├── trader_sentiment_analysis.ipynb
├── bitcoin_sentiment.csv
├── historical_trader_data.csv
├── charts
│   ├── pnl_by_sentiment.png
│   ├── leverage_distribution.png
│   ├── long_short_ratio.png
│
└── README.md
```

---

# Conclusion

This analysis demonstrates that **market sentiment influences trader behavior and risk-taking**.
Understanding these behavioral patterns can help traders and trading platforms design **better risk management strategies and more disciplined trading approaches**.

Future work could include:

* Predictive models for trader profitability
* Behavioral clustering of traders
* Interactive dashboards for sentiment-driven analysis.
