# Case Study: Evaluating Spot Gold as a Short-Term Inflation Hedge (2021–2026)

**Author:** Kuntheaduongchett Keo  
**Focus Areas:** Financial Market Analysis, Macroeconomic Research, Quantitative Data Modeling  
**Tools Used:** Microsoft Excel (Pivot Tables, Statistical Functions), Academic Literature Synthesis  

---

## 1. Executive Summary
Empirical literature and 5-year market data (2021–2026) both confirm that while Spot Gold preserves purchasing power over multi-decade horizons, **it fails to act as a reliable short-term hedge against monthly or annual inflation**. 

Statistical testing of monthly Spot Gold returns against U.S. Consumer Price Index (CPI) changes reveals a **weak negative correlation of `-0.179`** alongside high monthly return volatility (`5.13%`). In the short run, gold prices are governed primarily by interest rate regimes, borrowing costs, US Dollar strength, and financial-market liquidity rather than monthly inflation prints. Quantitative strategies should therefore treat gold as a long-term, regime-dependent asset rather than an immediate inflation-tracking signal.

---

## 2. Academic Literature Synthesis

### Key Thematic Findings
* **Long-Run Equilibrium vs. Short-Run Noise:** Cointegration testing confirms that gold and general price levels share a long-run equilibrium over extended eras (Ghosh et al., 2002). However, short-term deviations are wide and persistent, driven by real interest rates, leasing rates, and currency shifts.
* **Regime and Structural Dependency:** Gold’s hedging power is nonlinear and unstable across different economic climates (Beckmann & Czudaj, 2013). Gold responds differently depending on monetary policy regimes, financial stress, and structural market breaks.
* **Time-Varying Persistence:** Fractional integration analysis demonstrates that inflation shocks decay at different speeds than gold price adjustments (Aye et al., 2016). Because financial capital reprices instantly while physical inflation moves slowly, short-term market sentiment frequently overrides macroeconomic fundamentals.

### Literature Matrix

| Study | Sample & Scope | Core Methodology | Primary Conclusion |
| :--- | :--- | :--- | :--- |
| **Ghosh et al. (2002)**<br>*Gold as an Inflation Hedge?* | US & UK macroeconomic data (1976–1999) | **Cointegration Analysis** | Gold maintains purchasing power over long horizons, but short-term price volatility is dictated by interest rates and exchange rate shifts. |
| **Beckmann & Czudaj (2013)**<br>*Gold as an Inflation Hedge in a Time-Varying Coefficient Framework* | Major economies including US, UK, Eurozone, & Japan (1970–2011) | **Markov-Switching Vector Error Correction Model** | Hedging effectiveness is strictly conditional. It varies significantly by country, monetary regime, and structural market breaks. |
| **Aye et al. (2016)**<br>*Does Gold Act as a Hedge Against Inflation in the UK?* | Historical UK price indices (1750–2014) | **Fractional Cointegration Analysis** | The gold-inflation link breaks down over specific historical sub-periods, proving that short-run financial shocks routinely override inflation signals. |

---

## 3. Empirical Market Analysis (2021–2026)

### Data Provenance & Methodology
* **Spot Gold Data:** Monthly historical prices sourced from **Investing.com**.
* **Macroeconomic Inflation Data:** U.S. Consumer Price Index for All Urban Consumers (`CPIAUCSL`) sourced from the **Federal Reserve Bank of St. Louis (FRED)**.
* **Data Preparation:** Aligned monthly observations chronologically from late 2021 through 2026, computed monthly percentage returns `(Current - Previous) / Previous`, and isolated baseline missing entries prior to statistical aggregation.

### Summary Statistical Metrics

| Metric | Excel Formula Used | Calculated Output | Interpretation |
| :--- | :--- | :--- | :--- |
| **Average Monthly Return** | `=AVERAGE()` | **1.41%** (`0.0141`) | Strong overall upward trend across the 5-year sample window (~18.3% annualized). |
| **Monthly Volatility (Std. Dev.)** | `=STDEV.S()` | **5.13%** (`0.0513`) | Wide month-to-month price swings (~17.8% annualized volatility). |
| **Gold vs. CPI Correlation** | `=CORREL()` | **-0.179** | Weak negative linear relationship; monthly gold returns did not track monthly CPI changes. |

---

## 4. Yearly Regime Breakdown (Pivot Table Analysis)

Grouping monthly averages by calendar year uncovers the exact market mechanics predicted by the academic literature:

| Year | Avg. Monthly Gold Return | Avg. Monthly US CPI Change | Market Regime & Analytical Takeaway |
| :--- | :--- | :--- | :--- |
| **2021** | *Baseline Entry* | **0.80%** (`0.0080`) | Starting baseline period as post-pandemic inflation accelerated sharply. |
| **2022** | **0.04%** (`0.0004`) | **0.52%** (`0.0052`) | **Peak Inflation, Stalled Gold:** Despite multi-decade high CPI growth, aggressive Federal Reserve rate hikes kept gold returns flat. |
| **2023** | **1.12%** (`0.0112`) | **0.28%** (`0.0028`) | **Disinflation Begins:** As monthly CPI growth cooled by nearly half, gold began rallying. |
| **2024** | **2.08%** (`0.0208`) | **0.23%** (`0.0023`) | **Strong Bull Run:** Gold doubled its monthly growth pace while inflation stabilized near normal targets. |
| **2025** | **4.29%** (`0.0429`) | **0.24%** (`0.0024`) | **Peak Gold Surge:** Gold posted massive monthly gains driven by rate-cut expectations and macro demand despite steady, low inflation. |
| **2026** | **-0.65%** (`-0.0065`) | **0.36%** (`0.0036`) | **Regime Reversal:** Monthly CPI ticked upward while gold experienced a negative pullback. |
| **Grand Total** | **1.41%** (`0.0141`) | **0.34%** (`0.0034`) | **5-Year Sample Average** |

---

## 5. Conclusions & Algorithmic Trading Implications
1. **Validation of Academic Theory:** In 2022, when U.S. inflation peaked (`0.52%`/month), gold returned near zero (`0.04%`/month) due to rising real interest rates—directly validating **Ghosh et al. (2002)**. Conversely, gold's strongest rally occurred in 2024–2025 *after* inflation cooled, confirming the regime-dependent behavior identified by **Beckmann & Czudaj (2013)**.
2. **Signal Design Warning:** For systematic or algorithmic strategies, entering long gold positions solely on high monthly CPI releases produces unreliable short-term performance (`r = -0.179`).
3. **Next Steps for Research:** Future testing should replace raw monthly CPI prints with **Real Interest Rates (10-Year TIPS yields)** and **U.S. Dollar Index (DXY)** momentum to identify stronger short-term explanatory factors for Spot Gold returns.
