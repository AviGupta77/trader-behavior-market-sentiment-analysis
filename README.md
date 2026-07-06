# Trader Behavior and Market Sentiment Analysis

## Project Overview

This project analyzes how Bitcoin Fear and Greed market sentiment relates to trader behavior and performance on Hyperliquid.

Historical trader-level transaction data is aligned with the Bitcoin Fear & Greed Index at the daily level to evaluate differences in profitability, downside risk, trading activity, transaction size, and long/short direction patterns.

The analysis also segments traders based on trading frequency and daily PnL variability to identify how different trader groups perform across Fear and Greed market conditions.

## Objective

The objective of this analysis is to answer the following questions:

1. Does trader performance differ between Fear and Greed market conditions?
2. Do traders change trading frequency, trade size, or long/short direction behavior based on market sentiment?
3. Do frequent and infrequent traders perform differently across sentiment regimes?
4. Do lower-volatility and higher-volatility traders respond differently to Fear and Greed conditions?
5. What evidence-based risk management rules can be derived from the observed patterns?

## Dataset Overview

Two datasets were used:

### Historical Trader Data

- 211,224 transaction records
- 16 columns
- Contains account, coin, execution price, trade size, side, timestamps, direction, and closed PnL information

### Bitcoin Fear & Greed Data

- 2,644 daily sentiment records
- 4 columns
- Contains sentiment value, classification, and date

Initial data-quality checks identified no missing values and no exact duplicate rows in either source dataset.

## Methodology

Trader timestamps were converted to datetime format and transactions were aligned with the Bitcoin Fear & Greed Index using calendar dates derived from the `Timestamp IST` field.

Six trader records dated 26 October 2024 had no corresponding sentiment observation and were excluded from sentiment-based analysis. The final aligned dataset contained 211,218 transaction records.

For direct sentiment comparisons:

- `Extreme Fear` and `Fear` were grouped as **Fear**
- `Greed` and `Extreme Greed` were grouped as **Greed**
- Neutral observations were excluded from direct Fear-versus-Greed comparisons

A positive-PnL trade was defined as a transaction record with `Closed PnL > 0`. Daily trader PnL was calculated by aggregating Closed PnL by date and account.

Since portfolio equity or account-balance history was unavailable, true portfolio drawdown could not be calculated. Negative daily trader PnL magnitude was used as a **downside-loss proxy**.

The supplied dataset did not contain a leverage field. Trader segmentation therefore focused on trading frequency and daily PnL variability.

Long/short analysis used transaction records whose `Direction` explicitly contained Long or Short. Position-flip records were excluded. The resulting metric represents a **transaction-direction record ratio**, not a ratio of unique open positions.

## Key Metrics

The analysis evaluates:

- Daily PnL per trader
- Positive-PnL trade rate
- Average and median daily PnL
- Downside-loss proxy
- Losing trader-day rate
- Number of trades per day
- Average and median trade size
- Long/short direction ratio
- Daily PnL variability

## Key Insights

### 1. Fear conditions are associated with greater downside exposure

The positive-PnL trade rate was **40.79% during Fear** and **42.03% during Greed**.

However, the losing trader-day rate was **12.03% during Fear**, compared with **7.58% during Greed**. The average downside-loss proxy was also higher during Fear at **1,101.45**, compared with **926.16 during Greed**.

Although average daily trader PnL was higher during Fear, median daily PnL was lower at **122.74**, compared with **265.25 during Greed**. This difference between mean and median performance suggests that Fear-period average PnL was influenced by a smaller number of large profitable trader-days.

### 2. Trading activity and transaction size increase substantially during Fear

Fear days recorded an average of **792.73 trades per day**, compared with **294.12 trades per day during Greed**.

Average trade size increased to **7,182.01 USD during Fear**, compared with **4,574.42 USD during Greed**. Median trade size was also higher during Fear at **749.40 USD**, compared with **552.20 USD during Greed**.

The long/short direction ratio shifted from **0.81 during Greed to 1.83 during Fear**, indicating a strong change in transaction-direction patterns across sentiment regimes.

### 3. Lower-volatility traders perform more reliably during Greed

Consistent traders, defined using relatively lower daily PnL variability, increased their average daily PnL from **265.65 during Fear to 1,841.56 during Greed**.

Their losing trader-day rate declined from **12.87% during Fear to 4.74% during Greed**.

Inconsistent traders generated much higher average daily PnL but also recorded daily PnL standard deviations above **43,000** in both sentiment regimes. Their Greed-period losing trader-day rate reached **13.20%**.

The results indicate that higher average PnL among high-volatility traders should be interpreted alongside substantially greater outcome variability.

## Trader Segmentation

Two trader segmentation approaches were used.

### Frequent vs Infrequent Traders

Traders were segmented using the median total transaction-record count of **3,263.5 trades**.

- 16 Frequent Traders
- 16 Infrequent Traders

Frequent traders recorded higher positive-PnL trade rates in both sentiment regimes, while infrequent traders showed higher average PnL per transaction.

### Consistent vs Inconsistent Traders

Traders were segmented using the median daily PnL standard deviation of **12,259.78**.

- 16 Consistent Traders
- 16 Inconsistent Traders

Consistency refers to lower daily PnL variability and does not necessarily indicate profitability.

## Actionable Strategy Recommendations

### Rule 1: Apply tighter risk controls during Fear periods

Fear periods were associated with higher downside-loss exposure, a higher losing trader-day rate, substantially greater trading activity, and larger transaction sizes.

A sentiment-aware risk framework could reduce position sizes, apply stricter daily loss limits, and tighten exposure controls during Fear and Extreme Fear conditions.

### Rule 2: Adapt exposure based on trader consistency during Greed

Lower-volatility traders showed more stable outcomes during Greed, with a substantially lower losing trader-day rate.

A trading platform or risk system could classify traders using historical daily PnL variability. During Greed conditions, relatively consistent traders may retain normal or moderately increased exposure, while high-volatility traders should remain subject to stricter risk limits.

These recommendations are based on historical associations and should be validated using out-of-sample testing before live deployment.

## Visualizations

The notebook includes the following visual analyses:

1. Positive-PnL trade rate and losing trader-day rate by sentiment
2. Average daily trading activity during Fear and Greed
3. Long/short direction ratio by sentiment
4. Average daily PnL by trader consistency and sentiment

## Tools and Libraries

- Python
- Pandas
- Matplotlib
- Google Colab
- GitHub

## How to Run

1. Clone or download this repository.
2. Open `Trader_Behavior_Market_Sentiment_Analysis.ipynb` in Google Colab or Jupyter Notebook.
3. Download the historical trader dataset from the source provided with the assignment and rename it to `historical_data.csv`.
4. Use the included `fear_greed_index.csv` file as the sentiment dataset.
5. Upload `historical_data.csv` and `fear_greed_index.csv` to the Colab runtime.
6. Ensure both files are available in the notebook working directory.
7. Run all notebook cells sequentially from top to bottom.

**Note:** The historical trader dataset is not stored in this repository because the source CSV exceeds GitHub's browser upload size limit. The analysis notebook uses the original assignment dataset without modification.
## Repository Contents

- `Trader_Behavior_Market_Sentiment_Analysis.ipynb` - Complete data preparation, analysis, segmentation, visualizations, insights, and strategy recommendations
- `README.md` - Project documentation and execution instructions

## Author

**Avi Gupta**

B.Tech Computer Science Graduate  
Jaypee Institute of Information Technology, Noida
