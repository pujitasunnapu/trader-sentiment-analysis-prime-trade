# Trader Behavior Insights under Market Sentiment  

## 📌 Summary  
This project explores the relationship between **crypto trader performance** and **market sentiment** using two datasets: the **Bitcoin Fear & Greed Index** and **Historical Trader Data from Hyperliquid**. The analysis aims to uncover behavioral patterns, risk-taking tendencies, and profitability signals that vary with sentiment (Fear vs. Greed), ultimately guiding smarter trading strategies.  

---

## 📑 Table of Contents  
1. [Overview](#overview)  
2. [Business Problem](#business-problem)  
3. [Dataset](#dataset)  
4. [Tools & Technologies](#tools--technologies)  
5. [Project Structure](#project-structure)  
6. [Data Cleaning & Preparation](#data-cleaning--preparation)  
7. [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)  
8. [Research Questions & Key Findings](#research-questions--key-findings)  
9. [How to Run This Project](#how-to-run-this-project)  
10. [Final Recommendations](#final-recommendations)  
11. [Author & Contact](#author--contact)  

---

## Overview  
Crypto markets are sentiment-driven, where fear and greed strongly influence trading decisions. By combining market sentiment data with granular trade-level records, this project investigates how traders behave under different sentiment phases and whether certain behaviors correlate with higher or lower performance.  

---

## Business Problem  
While market sentiment indicators (e.g., Fear & Greed Index) are widely used, their direct relationship with **actual trader performance** is less understood. The central question is:  

> How does **trader behavior (profitability, leverage, volume, risk-taking)** align or diverge from **market sentiment (fear vs greed)**, and what patterns can inform better trading strategies?  

---

## Dataset  

1. **Bitcoin Market Sentiment (Fear & Greed Index)**  
   - Columns: `date`, `classification` (Fear/Greed/Extreme Fear/Extreme Greed/Neutral).  
   - Daily sentiment scores ranging from 0 (Extreme Fear) to 100 (Extreme Greed).  

2. **Historical Trader Data (Hyperliquid)**  
   - Columns: `account`, `symbol`, `execution_price`, `size_tokens`, `size_usd`, `side`, `event_type`, `closed_pnl`, `fee`, `timestamp_unix`, etc.  
   - Over 200k rows of trader-level transactions across multiple assets.  

---

## Tools & Technologies  
- **Python (Pandas, NumPy, Matplotlib, Seaborn)** for data cleaning, processing, and visualization.  
- **Google Colab** for notebook development.  
- **GitHub** for version control and project submission.  

---

## Project Structure  

```
ds_pujita_sunnapu/
├── trader_sentiment_analysis
├── datasets/
│ └── *.csv
└── README.md
```

---

## Data Cleaning & Preparation  
- Standardized column names (snake_case).  
- Converted timestamps (`timestamp_unix`) to datetime and created daily `date` column.  
- Checked for missing values and anomalies (e.g., negative fees).  
- Verified categorical distributions (`side`, `event_type`, `symbol`).  
- Extracted Bitcoin-specific trades for alignment with sentiment data.  

---

## Exploratory Data Analysis (EDA)  
- Distribution of trades across **fear vs greed phases**.  
- Profitability patterns under different sentiment conditions.  
- Risk-taking behavior: leverage, position sizes, and event types.  
- Symbol-level focus on Bitcoin compared to other assets.  

---

## Research Questions & Key Findings  
1. Do traders take **larger risks** during periods of greed?  
2. Are trades during **fear phases** more likely to close at a loss?  
3. How do **event types (open long, close short, liquidation)** vary with sentiment?  
4. Are there identifiable trader behaviors that consistently outperform sentiment trends?   

---

## How to Run This Project  
1. Clone the repository.  
2. Upload the datasets (`fear_greed_index.csv`, `historical_data.csv`) into `csv_files/`.  
3. Open `notebook_1.ipynb` in Google Colab.  
4. Run all cells sequentially to reproduce the analysis and outputs.  

---

## Final Recommendations  
- Incorporate **sentiment-aware rules** in trading strategies (e.g., cautious exposure in fear phases, scaling in greed).  
- Use **event-type patterns** as signals (e.g., liquidations clustering in extreme fear).  
- Validate findings with live or forward-tested data before deployment.  

---

## Author & Contact  
**Pujita Sunnapu**  
pujitasunnapu@gmail.com  
[Linkedin](https://www.linkedin.com/in/pujitasunnapu/)  
[Github](https://github.com/pujitasunnapu)