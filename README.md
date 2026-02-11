# S&P 500 Data Analytics: Uncovering Market Gems & Strategy

**Project Status:** Completed 
**Analyst:** Alejandro Vigo

## 🚀 Project Overview & Key Insights
This project goes beyond simple data visualization to answer a critical financial question: **Depending on market conditions, what is the optimal investment strategy within the S&P 500?**

By analyzing historical price data, financial fundamentals (Revenue, EBITDA), and sector performance, we uncovered three major insights that challenge conventional wisdom:

### 1. The "Turn-of-the-Month" Effect (Optimal DCA Strategy)
Our analysis confirms that **timing matters** for Dollar Cost Averaging. 
- **Finding:** The **first 3 days of the month** consistently show higher average forward returns compared to any other period.
- **Why?** Likely driven by systematic capital inflows (401k contributions, fund rebalancing) that create buying pressure.
- **Action:** Schedule automatic investments for the **1st of the month** to maximize long-term compounding.

### 2. Fundamentals < Growth (The "Tech Tax")
Contrary to value investing principles, our correlation analysis revealed that **strong fundamentals (High EBITDA, Revenue) do NOT correlate strongly with comparison stock returns** (Correlation < 0.2).
- **Finding:** The market pays a massive premium for **Future Growth** and **Narrative** (Tech sector) rather than current profitability. 
- **Risk:** The index is highly concentrated (HHI ~0.165), effectively making the S&P 500 a "Tech Sector ETF" disguised as a diversified index.

### 3. Identifying Undervalued "Gems" 💎
We built a screener to identify companies that defy the high-valuation trend—stocks with **top-tier growth** but **bottom-tier valuations**.
- **Criteria:** 
    - Revenue Growth: >90th Percentile
    - Market Cap: <25th Percentile
- **Top Picks identified:** *PODD, SMCI, STX* (at time of analysis). These represent high-risk, high-reward satellite holdings for an active portfolio.

---

## 📂 Project Structure
The analysis is structured logically across 5 notebooks. Run them in order for the full pipeline:

| Notebook | Description |
|----------|-------------|
| **`00_Project_design`** | Defines the "Seed Questions," KPIs, and data architecture. |
| **`01_Data_quality`** | Audit of raw data. Identifies issues like mixed types in daily records. |
| **`02_Data_preparation`** | **Critical Step.** Cleans the `SnP_daily_update.csv`, fixes headers, and merges datasets. |
| **`03_EDA`** | The core analysis. Visualizes distributions, correlations, and tests the DCA hypothesis. |
| **`04_Conclusions`** | Synthesizes all findings into actionable investment recommendations. |

---

## ⚙️ Setup & Usage

### 1. Environment
Clone the repo and install dependencies:
```bash
# Option A: Conda (Recommended)
conda env create -f environment.yml
conda activate stock

# Option B: Pip
pip install pandas numpy matplotlib seaborn scipy
```

### 2. Data Availability ⚠️
> **Note:** The file `data/raw/SnP_daily_update.csv` is **excluded** from this repository due to GitHub's 100MB file size limit.
> 
> To run the notebooks locally, you must:
> 1. Download the S&P 500 dataset (e.g., from Kaggle or Financial Modeling Prep).
> 2. Place the daily price CSV in `data/raw/` and rename it to `SnP_daily_update.csv`.

### 3. Running the Analysis
Launch Jupyter Lab/Notebook and execute the notebooks in numerical order (00 -> 04).
```bash
jupyter lab
```

---

## 📊 Methodology
- **Data Sources:** `sp500_companies.csv` (Fundamentals), `sp500_index.csv` (Benchmark), `SnP_daily_update.csv` (Price History).
- **Key Metrics:** CAGR, Sharpe Ratio, HHI (Concentration), Correlation Matrices.
- **Tools:** Python, Pandas, Matplotlib, Seaborn.
