# Case Study #2: Backtesting a 10-Month Moving Average Trend Strategy on Spot Gold (2021–2026)

**Author:** Kuntheaduongchet Kea  
**Focus Areas:** Quantitative Strategy Backtesting, Risk Management, SQL Data Engineering  
**Tools Used:** Microsoft Excel (Time-Series Modeling, Look-Ahead Bias Prevention), SQLite (Data Cleaning, Type Casting, Filtering)  

---

## 1. Executive Summary
Building on previous macroeconomic research showing that Spot Gold exhibits high short-term volatility (`5.13%`/month) and weak correlation with monthly CPI prints (`-0.179`), this project evaluates whether a systematic **10-Month Simple Moving Average (`SMA_10`)** trend-following filter improves risk-adjusted returns compared to a passive Buy & Hold approach.

Across a 50-month out-of-sample testing window (`Oct 2022 – Nov 2026`), the systematic strategy **outperformed Buy & Hold in both average monthly return (`1.89%` vs. `1.77%`) and risk reduction (`4.64%` vs. `5.30%` monthly volatility)**. Crucially, the rule exited Spot Gold at the end of June 2026, protecting capital during consecutive late-2026 drawdowns. Finally, the trading logic was migrated to SQLite, resolving CSV string-formatting issues via type casting and verifying **41 active bullish signal months**.

---

## 2. Quantitative Strategy Design & Excel Methodology

### Data Provenance & Testing Window
* **Dataset:** Monthly Spot Gold closing prices (`2021-12-01` to `2026-11-01`, 60 total observations) sourced from **Investing.com**.
* **Warm-up Period:** The first 9 months (`Dec 2021 – Aug 2022`) served as the rolling calculation baseline, leaving **50 active evaluation months** (`Oct 2022 – Nov 2026`).

### Algorithmic Rules & Execution Mechanics
1. **Trend Baseline (`SMA_10`):** Calculated the trailing 10-month simple moving average of closing prices (`=AVERAGE(B2:B11)`).
2. **Signal Generation (`Signal`):** Assigned `1` (Long Gold) when `Close_Price > SMA_10`, and `0` (Sit in Cash) when `Close_Price <= SMA_10`.
3. **Look-Ahead Bias Prevention (`Algo_Return`):** To mirror live market execution—where a monthly closing signal can only be acted upon at the start of the subsequent month—strategy returns were computed by multiplying the **prior month's signal (`t-1`)** by the **current month's gold return (`t`)**:
   ```excel
   =D11 * E12
   ```

---

## 3. Empirical Backtest Performance (Oct 2022 – Nov 2026)

| Performance Metric | Buy & Hold Benchmark | 10-Month SMA Algo Strategy | Analytical Takeaway |
| :--- | :--- | :--- | :--- |
| **Average Monthly Return** | **1.77%** (`0.0177`) | **1.89%** (`0.0189`) | **+0.12% monthly outperformance** (~+1.5% annualized edge). |
| **Monthly Volatility (Risk)** | **5.30%** (`0.0530`) | **4.64%** (`0.0464`) | **12.5% reduction in portfolio volatility** via cash allocation during downtrends. |
| **Overall Win Rate (All 50 Mos.)** | **60.0%** (`30 / 50`) | **56.0%** (`28 / 50`) | Strategy sat in cash (`0.00%` return) during 9 non-trend months. |
| **Active-Trade Win Rate** | **60.0%** (`30 / 50`) | **68.3%** (`28 / 41`) | High directional accuracy during the 41 months the model held active positions. |

### Key Finding: The 2026 Drawdown Protection Case
The primary driver of the algorithm's risk-adjusted outperformance occurred during the **2026 market reversal**:
* **Trend Breakdown (`June 2026`):** After peaking above `$5,277` in February 2026, Spot Gold suffered an `-11.69%` drop in June 2026, closing at `$4,008.48`—well below its `SMA_10` of `$4,439.21`.
* **Automated Risk Exit:** The model immediately flipped `Signal` from `1` to `0` at June's close, moving the portfolio to cash starting July 2026.
* **Capital Preservation:** By sitting on the sidelines through November 2026, the algorithm completely avoided major monthly losses in **September (`-6.55%`)** and **October (`-6.78%`)**, preserving gains accumulated during the 2023–2025 bull run.

---

## 4. SQL Database Migration & Data Engineering

To replicate the Excel signal engine inside a relational database environment (**SQLite**), raw CSV data was imported into a table named `gold_market_data`.

### Resolving CSV String-Import Anomalies
Because raw price exports contained thousand-separator commas (e.g., `"1,807.33"`) and empty warm-up cells, SQLite initially typed `close_price` and `sma_10` as `TEXT`, causing alphabetical rather than numerical comparisons. To sanitize the schema on the fly without altering source records, `REPLACE()` and `CAST(... AS REAL)` were applied:

```sql
-- Query 1: Sanitize string formatting, filter bullish trend regimes, and rank by price
SELECT 
    trade_date,
    CAST(REPLACE(close_price, ',', '') AS REAL) AS clean_price,
    CAST(REPLACE(sma_10, ',', '') AS REAL) AS clean_sma,
    ROUND(
        CAST(REPLACE(close_price, ',', '') AS REAL) - 
        CAST(REPLACE(sma_10, ',', '') AS REAL), 
    2) AS trend_spread
FROM gold_market_data
WHERE sma_10 != '' 
  AND CAST(REPLACE(close_price, ',', '') AS REAL) > CAST(REPLACE(sma_10, ',', '') AS REAL)
ORDER BY clean_price DESC;
```

### Cross-Platform Signal Verification
A companion aggregation query was executed to audit row counts against the Excel model:

```sql
-- Query 2: Verify exact count of bullish signal months against Excel backtest
SELECT COUNT(*) AS total_bullish_months
FROM gold_market_data
WHERE sma_10 != '' 
  AND CAST(REPLACE(close_price, ',', '') AS REAL) > CAST(REPLACE(sma_10, ',', '') AS REAL);
```

* **Reconciliation Result:** Returned **`41` bullish signal months** (`1` in 2022, `11` in 2023, `12` in 2024, `12` in 2025, and `5` in 2026), confirming 100% parity between the Excel spreadsheet and SQL database logic.

---

## 5. Limitations & Next Research Steps
1. **Transaction Costs & Slippage:** This backtest assumes zero brokerage commissions or bid-ask spread slippage when switching between Spot Gold and cash.
2. **Multi-Factor Filtering:** Future iterations should test combining the `SMA_10` price filter with a macroeconomic regime filter—such as **10-Year TIPS Real Yields (`DFII10`)**—to test whether macro confirmation reduces whipsaw losses during choppy sideways markets.
