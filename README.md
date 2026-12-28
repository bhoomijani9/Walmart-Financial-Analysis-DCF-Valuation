# Walmart Inc. | Financial Statement Analysis & DCF Valuation

## Project Overview

An end-to-end corporate financial analysis and Discounted
Cash Flow (DCF) valuation project using Walmart's publicly
reported financial statements and Python.

The project evaluates profitability, liquidity, solvency,
working capital efficiency, cash flow generation and
intrinsic company valuation.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Project Scope

- Historical financial analysis: FY2024–FY2026
- Financial statement reconciliation
- Profitability, liquidity and solvency analysis
- ROA, ROE and ROIC analysis
- Working capital and cash conversion cycle
- Historical FCF and FCFF analysis
- Five-year financial forecasting: FY2027–FY2031
- CAPM and WACC estimation
- Discounted Cash Flow valuation
- Enterprise-to-equity valuation bridge
- 49-combination valuation sensitivity analysis
- Reverse DCF analysis
- Eight-chart executive financial dashboard

## Key Financial Findings

- Analyzed three years of financial statements covering
  $713.16 billion in FY2026 annual revenue.
- Identified a 35.76% reduction in estimated cash conversion
  cycle from 5.09 days to 3.27 days.
- Evaluated FY2026 analyst-calculated ROIC of 16.02%
  against estimated WACC of 7.07%.
- Developed five-year driver-based FCFF projections.
- Estimated an enterprise value of approximately $447.01
  billion under base-case assumptions.
- Evaluated 49 combinations of WACC and terminal growth.
- Identified a market-implied perpetual growth rate of
  5.28% using reverse DCF analysis.

## DCF Valuation Summary

Valuation reference date: March 13, 2026.

| Valuation Metric | Result |
|---|---:|
| Cost of Equity | 7.21% |
| Pretax Cost of Debt | 5.75% |
| Estimated WACC | 7.07% |
| Terminal Growth Rate | 2.50% |
| Enterprise Value | $447.01B |
| Equity Value | $399.66B |
| Intrinsic Value per Share | $50.13 |
| Historical Market Price | $126.52 |
| Model-Implied Valuation Gap | -60.38% |
| Market-Implied Terminal Growth | 5.28% |
| Terminal Value Contribution | 83.52% |

The valuation results are conditional on the selected
forecast and discount rate assumptions and do not
constitute a current investment recommendation.

## Executive Financial Dashboard

![Executive Dashboard](Walmart_Executive_Financial_DCF_Dashboard.png)

## Financial Forecasting

### Revenue Forecast

![Revenue Forecast](Walmart_Revenue_Forecast.png)

### FCFF Forecast

![FCFF Forecast](Walmart_FCFF_Forecast.png)

## DCF Sensitivity Analysis

![DCF Sensitivity Heatmap](Walmart_DCF_Sensitivity_Heatmap.png)

## Valuation Scenarios

![Valuation Scenarios](Walmart_DCF_Valuation_Scenarios.png)

## Reverse DCF Analysis

Holding the five-year cash flow projections and estimated
WACC constant, the reverse DCF model estimates that a
perpetual growth rate of 5.28% is required to reconcile
the valuation with the historical market price.

This result illustrates the sensitivity of intrinsic
valuation to long-term assumptions rather than
establishing actual investor expectations.

## Project Notebook

[View Complete Python Analysis](Walmart_Financial_Analysis_DCF_Valuation.ipynb)

## Data Sources

- [Walmart FY2026 Form 10-K](https://www.sec.gov/Archives/edgar/data/104169/000010416926000055/wmt-20260131.htm)
- [Walmart FY2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/104169/000010416925000021/wmt-20250131.htm)
- [Walmart FY2024 Form 10-K](https://www.sec.gov/Archives/edgar/data/104169/000010416924000056/wmt-20240131.htm)
- [Walmart FY2026 Earnings Presentation](https://stock.walmart.com/sec-filings/all-sec-filings/content/0000104169-26-000032/earningspresentationfy26.htm)
- [Federal Reserve – 10-Year Treasury Yield](https://fred.stlouisfed.org/series/DGS10)
- [Walmart Historical Stock Prices](https://finance.yahoo.com/quote/WMT/history/)

## How to Run This Project

1. Download the Python notebook.
2. Open it in Google Colab or Jupyter Notebook.
3. Install the required libraries if necessary.
4. Run all notebook cells.
5. Review the generated financial datasets,
   valuation models and visualizations.

## Model Validation

The notebook includes automated validation checks for:

- Income statement reconciliation
- Balance sheet reconciliation
- Financial forecast integrity
- NOPAT and FCFF reconciliation
- Capital structure weights
- Enterprise-to-equity valuation
- Intrinsic share value calculation
- Sensitivity analysis
- Reverse DCF reconciliation

## Methodology and Limitations

- Historical valuation date: March 13, 2026.
- Historical financial data is based on public disclosures.
- Forecast assumptions are analyst-generated.
- Equity beta and equity risk premium are analyst assumptions.
- Historical borrowing costs approximate the cost of debt.
- Book debt approximates market-value debt.
- Minority interests are measured at book value.
- Balance sheet data is dated January 31, 2026.
- Operating working capital is based on selected accounts.
- First-year forecast cash flows are prorated.
- Terminal value assumes sustainable final-year margins
  and reinvestment intensity.
- Approximately 83.52% of enterprise value is attributable
  to discounted terminal value.
- Subsequent financial disclosures are excluded.

## Skills Demonstrated

Financial Statement Analysis | Corporate Finance |
Financial Modeling | DCF Valuation | FCFF | WACC |
CAPM | Working Capital Management | Financial Forecasting |
Sensitivity Analysis | Reverse DCF | Python |
Data Visualization | Financial Reporting

## Disclaimer

This is an independent educational financial modeling
project and does not constitute investment advice or
an official Walmart valuation.

## Author

Bhoomi Jani
