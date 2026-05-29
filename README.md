<p align="center">
  <a href="https://www.kaggle.com/code/hassanjameelahmed/alinma-bank-share-price-historical-data-2010-2026" target="_blank">
    <img src="Alinma Stock Price History.png" alt="Alinma" alt="Alinma" width="600">
  </a>
</p>
<br>



[app.md](https://github.com/user-attachments/files/28395802/app.md)
# Alinma Bank Historical Stock Market Data (2010-2026): Predictive Modeling & Financial Analysis

## Project Description (SEO-Optimized)
Dive into comprehensive historical stock market data for Alinma Bank, one of Saudi Arabia's premier Islamic financial institutions. This dataset features daily trading records including Open, High, Low, Close, and Volume spanning over 15 years from March 2010 to January 2026. Perfect for algorithmic trading, time-series forecasting, quantitative finance research, and robust financial market analysis within the Middle East and the Saudi Exchange (Tadawul).

---

## 1. Project Requirements Document (PRD)

**Project Name:** Alinma Bank Stock Price Forecasting & Analysis  
**Objective:** To provide a clean, continuous, and structured dataset of Alinma Bank's historical trading data to facilitate time-series forecasting, volatility modeling, and financial market research.  
**Target Audience:** Data scientists, financial analysts, quantitative researchers, and algorithmic traders interested in Middle Eastern markets and Islamic banking sectors.  
**Key Deliverable:** A high-quality CSV dataset accompanied by rigorous documentation, enabling seamless ingestion into machine learning and financial modeling pipelines.

---

## 2. Dataset Information (Kaggle Ready)

This dataset contains daily trading metrics for Alinma Bank stock. The data is structured in a standard OHLCV (Open, High, Low, Close, Volume) format, making it highly suitable for time-series analysis.

### Columns and Details:
*   **`Date`**: The specific trading date (Format: MM/DD/YYYY). Represents the day the market data was recorded.
*   **`Close`**: The closing price of Alinma Bank stock at the end of the given trading day. Often used as the primary target variable for price prediction models.
*   **`High`**: The highest price at which the stock traded during that specific day.
*   **`Low`**: The lowest price at which the stock traded during that specific day.
*   **`Open`**: The opening price of the stock at the beginning of the trading session.
*   **`Volume`**: The total number of shares traded over the course of the day. A crucial indicator of market liquidity and price momentum.

---

## 3. Top 5 Kaggle Tags

To maximize visibility and categorize the project accurately on the Kaggle platform, use the following top tags:
1.  **`Finance`**
2.  **`Banking`**
3.  **`Time Series Analysis`**
4.  **`Saudi Arabia`**
5.  **`Stock Market`**

---

## 4. Dataset Coverage

**Coverage Overview:** 
The dataset comprehensively covers the daily financial market trading summary for Alinma Bank as listed on the Saudi Exchange. It captures the daily valuation fluctuations, market trends, and trading volumes, reflecting investor sentiment, macroeconomic factors, and corporate performance over a span of nearly 16 years.

### Temporal and Geospatial Scope:
*   **Start Date:** 03/03/2010
*   **End Date:** 01/29/2026
*   **Relevant City/Country:** Riyadh, Saudi Arabia

---

## 5. Provenance & Collection Methodology

### Data Source (Provenance):
The primary provenance of this data traces back to the **Saudi Exchange (Tadawul)**, the sole authorized securities exchange in Saudi Arabia. The data reflects official daily trading summaries. Transformations applied during data collection include:
*   Aggregating raw, intra-day tick data into normalized daily metrics (Open, High, Low, Close).
*   Standardizing date formats to a universal `MM/DD/YYYY` format for cross-platform compatibility.
*   Structuring the output into a flat CSV format to ensure high reusability and ease of ingestion using libraries like Pandas.

### Dataset Collecting Methodology:
Data was systematically retrieved using historical financial market APIs and verified against historical archives of major financial market aggregators tracking Tadawul. The methodology involved:
1.  **Extraction:** Pulling the daily OHLCV endpoints specific to the Alinma Bank stock ticker.
2.  **Transformation & Cleaning:** Filtering out non-trading days (weekends and Saudi national holidays) to prevent empty rows, and checking for missing (NaN) values across the timeline to ensure continuity.
3.  **Validation:** Cross-referencing extreme peaks or drops to confirm they were genuine market events rather than data anomalies.

---

## 6. Project Problems and Challenges

The biggest challenges facing this project and the subsequent analysis of this dataset include:
*   **Handling Corporate Actions:** Stock splits, dividend payouts, and rights issues can artificially skew historical prices. Analysts must determine if the prices are "Adjusted" or unadjusted when training predictive models.
*   **Macroeconomic Volatility:** Forecasting Middle Eastern banking stocks is highly susceptible to external, uncaptured variables such as global oil price fluctuations, geopolitical events, and shifts in Saudi Vision 2030 policies.
*   **Time-Series Gaps:** Dealing with irregular gaps in the timeline caused by varying market holidays (e.g., Eid holidays) requires careful handling when utilizing sequence models like LSTMs or ARIMA.

---

## 7. Data Source & Link

*   **Correct Source:** The definitive, original source of the trading data is the **Saudi Exchange (Tadawul)**, specifically the historical trading archives for Alinma Bank.
*   **Link to Source:** [Tadawul - Saudi Exchange Official Website](https://www.saudiexchange.sa/) *(Data is also commonly mirrored by verified financial aggregators like Investing.com or Yahoo Finance).*

---

## 8. Problem Development (Step-by-Step)

Understanding how the need for this dataset and project developed:

1.  **Step 1: Identifying the Market Gap:** There is a growing demand among quantitative analysts and AI researchers for robust, localized financial datasets from emerging and rapidly growing markets like Saudi Arabia, particularly focusing on major Islamic banks.
2.  **Step 2: Defining the Analytical Need:** To perform accurate time-series forecasting and algorithmic trading simulations, researchers need a continuous, high-fidelity dataset that spans multiple market cycles (bull and bear markets).
3.  **Step 3: Data Sourcing & Extraction:** We targeted the specific ticker for Alinma Bank, extracting historical daily metrics (OHLCV) from verified financial repositories, starting from early 2010 through early 2026.
4.  **Step 4: Structuring & Formatting:** The raw financial feeds were formatted into a clean CSV file, ensuring that date formats were standardized and columns were logically ordered to meet the expectations of the data science community (Kaggle standards).
5.  **Step 5: Documentation & Contextualization:** Raw data is useless without context. We developed this comprehensive PRD (app.md) to outline the dataset's scope, challenges (like handling corporate actions and holiday gaps), and provenance, empowering users to build accurate predictive models immediately upon downloading the dataset.
