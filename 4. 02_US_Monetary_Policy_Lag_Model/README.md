# US Federal Reserve Interest Rate & Consumer Spending Lag Model (2015–2026)

Author: Husnain  | Applied Economics & Quantitative Analytics  
Data Source: Federal Reserve Economic Data (FRED Live Servers — `FEDFUNDS`, `CPIAUCSL`, `RSXFSN`)  
Tools: Python (`pandas`, `statsmodels`, `matplotlib`)

---

 1. Business & Economic Question
When the US Federal Reserve raises interest rates, how many months does it take before consumers slow down their retail spending? Using 129 months of live US macroeconomic data (2015–2026), this project measures the exact delay (lag) and impact of interest rate hikes on Year-over-Year (YoY) retail sales growth.

 2. Key Findings
- 4-Month Transmission Delay (Peak Lag): Interest rate hikes hit consumer retail spending hardest 4 months later** (`r = -0.411`).
- Spending Slowdown (`coef = -1.495`): Every 1% increase in the Federal Funds Rate reduces YoY retail spending growth by 1.50 percentage points four months later (`p < 0.001`).
- Model Stability & Data Context: The regression model is statistically significant (`R² = 0.169`, `Cond. No. = 4.88`), while accounting for extreme pandemic-era spending spikes (2020–2021).

