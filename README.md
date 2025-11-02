# Data Science Assignment: Trader Behavior vs. Market Sentiment

**Candidate:** Chhagundeep Singh

---

## 1. Project Objective

This project analyzes over 211,000 historical trades to determine the relationship between trader behavior (profitability, risk, and volume) and market sentiment (using the Fear & Greed Index). The goal is to identify statistically significant patterns and provide actionable strategic recommendations for the Web3 Trading Team.

---

## 2. Submission Contents

This submission follows the standardized format as requested in the assignment instructions.

ds_Chhagundeep/ 
├── notebook_1.ipynb # Main Google Colab notebook with all code and analysis. 
├── csv_files/ 
│ ├── historical_data.csv (Full dataset used in analysis) 
│ └── fear_greed_index.csv (Full dataset used in analysis) 
├── outputs/ 
│ ├── correlation_analysis.png 
│ ├── position_sizing_analysis.png 
│ ├── risk_adjusted_performance.png 
│ ├── sentiment_vs_performance.png 
│ └── side_sentiment_analysis.png 
│ └── time_series_analysis.png
│ └── win_loss_analysis.png
├── ds_report.pdf # Final report with insights and recommendations. 
└── README.md # This file.

---

## 3. How to Review This Submission

There are two ways to review this project:

1.  **PDF Report (Recommended for Summary):**
    For a high-level summary of findings, key insights, and actionable recommendations, please read the **`ds_report.pdf`** file.

2.  **Google Colab Notebook (For Code Review):**
    For a full interactive review of the code, methodology, and step-by-step analysis, please use the following Google Colab link:

    `[Your Google Colab Link Here - Set share to 'Anyone with the link can view']`

---

## 4. Summary of Key Findings

A full analysis is available in the PDF report and notebook, but the key findings are:

* **Profitability vs. Sentiment:** "Extreme Greed" is the most profitable and efficient phase on a per-trade basis (Avg. PnL: **+$74.74**), while "Extreme Fear" is the least (Avg. PnL: **+$34.72**).
* **Volume vs. Sentiment:** "Fear" is the most active phase, with the highest trade volume (39.5% of all trades) and the largest total PnL ($4.1M), suggesting traders are most active during uncertainty.
* **Behavioral Cycle (Buy vs. Sell):** The data supports a "Buy-the-Fear, Sell-the-Greed" model.
    * **During Fear:** Buying is more profitable (Avg. PnL: **+$55.49**).
    * **During Extreme Greed:** Selling is vastly more profitable (Avg. PnL: **+$129.61**).
* **Risk & Position Sizing:** Traders use their **largest** average position sizes ($\$6,763$) during high-risk "Fear" periods and their **smallest** ($\$3,142$) during high-efficiency "Extreme Greed" periods.
* **Statistical Significance:** An ANOVA test confirms that the differences in profit between sentiment categories are **statistically significant** (p < 0.001).