# The Lipstick Index: A Data-Driven Analysis of a Macroeconomic Theory  

**Author:** *Anurag Rai (Self)*  
**Last Updated:** Septmeber 2025  
**Keywords:** Behavioral Economics, Consumer Spending, Macroeconomic Indicators, Google Trends, FRED, yFinance, Data Science  

---

## Overview  

This project provides an **empirical, data-driven investigation of the "Lipstick Index"** — a behavioral economics hypothesis proposing that during economic downturns, consumers tend to substitute expensive luxury purchases with **small affordable indulgences**, such as lipstick.

Originally coined by **Leonard Lauder (Estée Lauder Companies)**, the Lipstick Index serves as a **counter-cyclical consumer sentiment indicator**, reflecting subtle shifts in spending behavior during recessions.

This notebook integrates multiple open data sources (FRED, Google Trends, Yahoo Finance) to **quantify, visualize, and statistically test** whether the Lipstick Index holds true across multiple business cycles, including anomalies such as the COVID-19 pandemic.

---

## Project Objectives  

- **Validate** the Lipstick Index theory using empirical macroeconomic and behavioral data.  
- **Construct** a synthetic *Lipstick Index* metric integrating both real-world and digital consumer behavior indicators.  
- **Analyze** its dynamics relative to economic states (expansion, stagnation, downturn).  
- **Test** the statistical significance of observed patterns using hypothesis testing.  

---

## Methodology  

### 1. Data Collection  
We aggregate monthly data from several **public sources**:  

| Source | Variable | Description |
|:-------|:----------|:-------------|
| **FRED** | `UNRATE`, `MRTSSM722USS`, `MRTSSM448USN`, `UMCSENT`, `A191RL1Q225SBEA`, `USREC` | Unemployment, Food & Clothing Sales, Consumer Sentiment, GDP Growth, Recession Indicators |
| **Google Trends** | `"lipstick"`, `"makeup"`, `"nail polish"`, `"foundation"`, etc. | Digital consumer attention toward cosmetics |
| **Yahoo Finance** | `ULTA`, `EL`, `TGT`, `CVS` | Stock performance of beauty and retail companies |

All data are aligned to a **monthly frequency (2004–2025)** for consistent temporal comparison.

---

### 2. Feature Engineering  

To operationalize the theory, we derive several key constructs:

| Variable | Definition |
|:----------|:------------|
| **`cosmetic_trends_proxy`** | Mean Google Trends score across beauty-related terms |
| **`cosmetic_proxy_yoy`** | Mean YoY change in beauty stock returns (ULTA, Estée Lauder) |
| **`lipstick_ratio`** | Difference between cosmetic proxy and clothing/food service YoY sales |
| **`lipstick_index`** | Composite of `lipstick_ratio` and `cosmetic_trends_proxy` |
| **`econ_state`** | Economic phase derived from GDP growth quantiles (downturn, stagnant, upturn) |

These transformations help isolate behavioral signals from raw macro data while mitigating noise and seasonality.

---

### 3. Analytical Approach  

1. **Descriptive Analysis:** Compare mean and variance of the Lipstick Index across economic states.  
2. **Correlation Analysis:** Evaluate relationships between cosmetics, clothing sales, and unemployment.  
3. **Statistical Testing:**  
   - Two-sample *t-test* (recession vs. expansion) to assess significance.  
4. **Visualization:**  
   - Multi-axis time series plots.  
   - Recession shading using NBER indicators.  
   - Counter-cyclical patterns between lipstick metrics and macro indicators.  

---

## Key Results  

| Metric | Observation |
|:--------|:-------------|
| **Lipstick Index (Recession)** | ↑ 12.95 (vs. 8.24 in expansions) |
| **t-Test (Recession vs. Expansion)** | *t = 2.08, p = 0.045* → statistically significant |
| **Correlation (Lipstick ↔ Clothing)** | **-0.988** → strong negative relationship |
| **Correlation (Lipstick ↔ Unemployment)** | **0.052** → weak but lagged relationship |

**Empirical support for the Lipstick Effect:**  
During recessions, consumers reduce spending on major discretionary goods (e.g., clothing) while maintaining or increasing purchases of small luxuries (e.g., cosmetics).

---

## Special Case: COVID-19 Anomaly  

The COVID-19 crisis (2020–2021) diverged from traditional recession dynamics:  
- **Lockdowns and mask mandates** reduced social interaction, suppressing cosmetic demand.  
- Both clothing and cosmetic sales declined simultaneously — not due to economic substitution, but due to mobility restrictions.  
- This event demonstrates the **contextual limits** of the Lipstick Index.

---

## Visual Insights  

1. **Lipstick Index vs GDP Growth:** Counter-cyclical surges during recessions.  
2. **Lipstick Index vs Clothing Sales:** Divergence visible during 2008–2009 and 2023 downturns.  
3. **Cosmetic Trends vs Unemployment:** Lagged, indirect inverse relationship.  

*(Plots rendered in notebook using Matplotlib & Seaborn with shaded recession zones.)*

---

## Interpretation  

The Lipstick Index acts as a **behavioral sentiment barometer**, capturing psychological shifts in consumer optimism more effectively than raw macroeconomic indicators.  
It complements traditional metrics like GDP or unemployment by reflecting **consumer mood and substitution behavior** in real time.

---

## Technical Stack  

| Category | Library / API |
|:----------|:--------------|
| **Data Access** | `fredapi`, `pytrends`, `yfinance` |
| **Data Processing** | `pandas`, `numpy` |
| **Visualization** | `matplotlib`, `seaborn` |
| **Statistical Testing** | `scipy.stats` |
| **Environment** | Google Colab (supports `userdata` for FRED API keys) |

---

## Reproducibility  

### Prerequisites
~~~
pip install fredapi pytrends yfinance pandas matplotlib numpy seaborn
~~~

### Configuration
Set your **FRED API key** as a Colab secret or environment variable:
~~~
from google.colab import userdata
FRED_API_KEY = userdata.get('FRED_API_KEY')
~~~

### Execution
Run the notebook sequentially from:

1. **Setup & Installs**  
2. **Data Acquisition**  
3. **Feature Engineering**  
4. **Exploratory Analysis**  
5. **Statistical Testing**  
6. **Results & Interpretation**  

## References
- Leonard A. Lauder (2001). "The Lipstick Index." Estée Lauder Companies.  
- Federal Reserve Economic Data (FRED) — [https://fred.stlouisfed.org](https://fred.stlouisfed.org)  
- Google Trends API — [https://trends.google.com](https://trends.google.com)  
- Yahoo Finance API — [https://finance.yahoo.com](https://finance.yahoo.com)  

## License
This project is released under the **MIT License**.  
Feel free to use, modify, and extend with appropriate citation.
