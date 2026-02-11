# S&P 500 Data Analytics Project

## 1. Project Overview
This project analyzes the S&P 500 index and its constituent companies to uncover investment insights, evaluate market trends, and answer key financial questions. The analysis spans data quality assessment, preparation, and in-depth Exploratory Data Analysis (EDA).

**Key Objectives:**
- Identify the most valuable companies by Market Cap.
- Determine the best and worst performing stocks since 2010.
- Analyze the best days of the month for Dollar Cost Averaging (DCA).
- Discover "Investment Gems": companies with high revenue growth but relatively low market valuation.
- Evaluate the relationship between financial metrics (EBITDA, Revenue) and stock returns.

## 2. Project Structure
The project is organized into a chronological series of Jupyter Notebooks:

- **`00_Project_design.ipynb`**: Defines the project goals, seed questions, KPIs, and data sources.
- **`01_Data_quality.ipynb`**: loads raw data and identifies issues (e.g., mixed types in daily updates).
- **`02_Data_preparation.ipynb`**: Cleans and structures the data, specifically fixing the `SnP_daily_update.csv` header issues.
- **`03_EDA.ipynb`**: The core analysis notebook containing visualizations and statistical tests.
- **`04_Conclusions.ipynb`**: A summary notebook that compiles the answers to all seed questions and provides actionable investment insights.

## 3. Methodology & Data Pipeline

### 3.1 Data Loading & Quality
We utilize two primary datasets:
- `sp500_companies.csv`: Fundamental data (Sector, Market Cap, Revenue, EBITDA).
- `sp500_index.csv` & `SnP_daily_update.csv`: Historical price data.

**Key Fix:** The daily update file contained a complex header structure and mixed data types, which were resolved in the Data Preparation phase to ensure accurate time-series analysis.

### 3.2 Exploratory Data Analysis (EDA)
We performed extensive analysis on:
- **Sector Concentration:** Analyzing the Herfindahl-Hirschman Index (HHI) to understand market diversity.
- **Volatility vs Return:** Identifying high-risk, high-reward stocks (e.g., NVDA, TSLA).
- **Correlation Matrix:** Testing if EBITDA or Revenue Growth correlates with Total Return.

## 4. Key Findings

### 📅 Optimal DCA Strategy
Our analysis suggests that the **first 3 days of the month** consistently show higher average forward returns compared to the rest of the month. This supports the "turn-of-the-month" effect where capital inflows (salaries, automatic investments) drive prices up.

### 💎 Investment "Gems"
We identified a shortlist of companies exhibiting **High Revenue Growth (>90th percentile)** but **Lower Market Cap (<25th percentile)**. These represent potential undervalued growth opportunities.
*Examples identified in analysis: PODD, SMCI, STX.*

### 📊 Market Dynamics
- **Sector Bias:** The index is moderately concentrated (HHI ~0.16), with a heavy weighting towards Technology.
- **EBITDA vs Returns:** Surprisingly, EBITDA alone showed a weak correlation (0.07) with total stock returns, suggesting that market sentiment and future growth expectations (valuation multiples) are stronger drivers of price than current absolute profitability.

## 5. How to Run
1. **Environment Setup**:
   Ensure you have the necessary dependencies. You can install them using the provided `environment.yml`:
   ```bash
   conda env create -f environment.yml
   conda activate stock
   ```
   Or install key libraries manually:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

2. **Data Availability**:
   > **Note**: The file `data/raw/SnP_daily_update.csv` is excluded from this repository due to its large size (>100MB). You may need to download it from the original source or contact the author for access.

3. **Execution Order**:
   - `02_Data_preparation.ipynb`: Generates processed data (requires raw data).
   - `03_EDA.ipynb`: Full exploratory analysis.


