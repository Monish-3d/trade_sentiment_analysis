# Trader Performance vs Market Sentiment
**Data Science Intern – Round 0 Assignment | Primetrade.ai**

---

## Overview

This project analyzes how Bitcoin market sentiment (Fear/Greed) relates to trader behavior and performance on the Hyperliquid platform. The goal is to uncover patterns that could inform smarter trading strategies.

---

## Datasets

| File | Description |
|------|-------------|
| `fear_greed_index.csv` | Daily Bitcoin Fear/Greed index with classification and numeric value |
| `historical_data.csv` | Hyperliquid trade records including account, direction, PnL, size, etc. |

---

## Setup & How to Run

### Requirements

Make sure you have Python 3.8+ installed. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

### Running the Notebook

1. Clone or download this repository
2. Place both CSV files in the same folder as the notebook
3. Open the notebook:

```bash
jupyter notebook trader_sentiment_analysis.ipynb
```

4. Run all cells top to bottom (`Kernel > Restart & Run All`)

Charts will be saved automatically to a `charts/` folder.

---

## Project Structure

```
dataScience_assignment/
│
├── trader_sentiment_analysis.ipynb   # Main analysis notebook
├── fear_greed_index.csv              # Sentiment dataset
├── historical_data.csv               # Trades dataset
├── README.md                         # This file
└── charts/                           # Auto-created when notebook is run
    ├── 01_performance_by_sentiment.png
    ├── 02_pnl_distribution.png
    ├── 03_behavior_by_sentiment.png
    ├── 04_direction_by_sentiment.png
    ├── 05_segment_analysis.png
    ├── 06_trade_size_distribution.png
    ├── 07_daily_volume_sentiment.png
    └── 08_feature_importance.png
```

---

## Methodology

### Data Preparation (Part A)
- Loaded both datasets and checked shape, missing values, and duplicates
- Parsed `Timestamp IST` (format: `DD-MM-YYYY HH:MM`) to extract date
- Simplified sentiment to binary: `Extreme Fear` → `Fear`, `Extreme Greed` → `Greed`
- Merged datasets on date using an inner join
- Created daily per-trader metrics: total PnL, win rate, trade count, avg size, long/short ratio

### Analysis (Part B)
- **Q1:** Compared PnL, win rate, and % profitable days across Fear vs Greed days
- **Q2:** Compared behavioral metrics (trade frequency, size, directional bias) by sentiment
- **Q3:** Segmented traders by trade frequency (Low/Mid/High) and overall profitability (Net Winner/Loser), then analyzed performance within segments by sentiment

### Actionable Output (Part C)
Proposed 2 strategy rules based on analysis findings.

### Bonus
- Built a simple Random Forest classifier to predict whether a trader will be profitable on a given day, using sentiment and behavioral features

---

## Key Insights

1. **Greed days have higher average PnL** — traders perform better when sentiment is positive, though median PnL differences are smaller (a few big trades skew the mean)

2. **More trades, smaller sizes on Fear days** — traders panic-trade more frequently but reduce individual position sizes, suggesting defensive behavior

3. **High-frequency traders struggle on Fear days** — the segment that trades most frequently shows the worst PnL during fearful markets, while low-frequency traders are less affected

4. **Net winners stay profitable in both sentiments** — but their edge shrinks considerably on Fear days, while net losers bleed more

---

## Strategy Recommendations

**Strategy 1 – Reduce trade frequency on Fear days**  
High-frequency traders should cut planned trades by ~30–40% on Fear days and focus only on high-conviction setups.

**Strategy 2 – Scale position sizes by sentiment**  
On Fear days, keep position size ≤ 50% of normal. On Greed days, lean towards long positions as the long/short ratio is historically more favorable.

---

## Notes / Limitations

- Leverage data was not directly available in the dataset
- Sentiment was simplified from 4 categories to 2 (Fear/Greed)
- Some trade dates fell outside the sentiment dataset date range and were excluded
- The predictive model is a simple proof-of-concept, not production-ready
