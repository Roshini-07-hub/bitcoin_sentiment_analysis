# 📊 Bitcoin Market Sentiment vs Trader Performance Analysis

## 📌 Project Overview

This project analyzes the relationship between **Bitcoin market sentiment** (Fear & Greed Index) and **trader performance** using historical trading data from the Hyperliquid platform.

The objective is to determine how different market sentiment conditions influence trader profitability, trading volume, trade direction, and overall trading behavior.

---

# 🎯 Objective

The primary objectives of this project are to:

- Analyze historical trading data.
- Analyze Bitcoin Fear & Greed Index data.
- Merge both datasets using a common date.
- Explore the relationship between market sentiment and trader performance.
- Identify patterns in profitability, trading activity, and trader behavior.
- Generate actionable insights that can support better trading strategies.

---

# 📂 Dataset Description

## 1. Historical Trader Data

This dataset contains trading activity from the Hyperliquid platform.

### Important Columns

- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side
- Timestamp IST
- Direction
- Closed PnL
- Fee
- Trade ID

---

## 2. Bitcoin Fear & Greed Index

This dataset represents the daily market sentiment of Bitcoin.

### Important Columns

- date
- classification
- value

Sentiment Categories include:

- Extreme Fear
- Fear
- Neutral
- Greed
- Extreme Greed

---

# 🛠️ Tools and Libraries Used

## Programming Language

- Python

## Development Environment

- Visual Studio Code
- Jupyter Notebook

## Python Libraries

- pandas
- numpy
- matplotlib
- seaborn

---

# 📋 Project Workflow

The project follows the standard Data Science workflow.

### Step 1

Load both datasets into Python.

### Step 2

Understand the datasets using:

- head()
- info()
- describe()
- missing values
- duplicate checking

### Step 3

Clean the data by:

- converting date columns
- handling missing values
- removing duplicate records

### Step 4

Merge trader data with Fear & Greed Index using the Date column.

### Step 5

Perform Exploratory Data Analysis (EDA).

Visualizations include:

- Market Sentiment Distribution
- Profit Distribution
- Profit by Market Sentiment
- Trade Direction Analysis
- Trading Volume
- Top Traders
- Top Coins
- Average Trade Size
- Fee Distribution
- Correlation Heatmap
- Monthly Trading Activity

### Step 6

Calculate performance metrics:

- Average Profit
- Median Profit
- Total Profit
- Win Rate
- Average Trade Size
- Average Fee

### Step 7

Generate insights and summarize findings.

---

# 📈 Key Findings

The analysis revealed several important patterns:

- Market sentiment influences trader behavior.
- Trading activity changes across Fear and Greed periods.
- Profitability varies under different market conditions.
- Extreme Greed showed the highest trader win rate in this analysis.
- Extreme Fear showed comparatively lower trader performance.
- Trading volume increased during optimistic market conditions.
- A small number of traders contributed a large share of total profits.

---

# 📊 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Git
- GitHub

---

# ▶️ How to Run the Project

## 1. Clone the repository

```bash
git clone https://github.com/<your-username>/bitcoin-sentiment-analysis.git
```

## 2. Navigate to the project folder

```bash
cd bitcoin-sentiment-analysis
```

## 3. Install the required libraries

```bash
pip install -r requirements.txt
```

## 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

## 5. Open

```
analysis.ipynb
```

Run all cells sequentially to reproduce the analysis and visualizations.

---

# 📁 Project Structure

```
BITCOIN_SENTIMENT_ANALYSIS/

│── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
│── analysis.ipynb
│── README.md
│── requirements.txt
│── report.pdf
│── images/
```

---

# 👩‍💻 Author

**Roshini Oruganti**

Data Science Assessment – Bitcoin Market Sentiment vs Trader Performance Analysis

---

# 📌 Conclusion

This project demonstrates how market sentiment can influence trader performance by integrating historical trading data with the Bitcoin Fear & Greed Index.

The analysis highlights meaningful relationships between market psychology and trading outcomes, providing insights that can support more informed trading strategies.