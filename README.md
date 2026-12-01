# The Hershey Company | Financial Valuation

An Excel-based financial modeling and valuation project for The Hershey Company (NYSE: HSY), using FY2023–FY2025 historical financial data and a five-year forecast for FY2026–FY2030. The project compares discounted cash flow (DCF) and public-company multiples, and evaluates the sensitivity of estimated equity value to operating and discount-rate assumptions.

## Valuation Summary

![Valuation Summary](valuation_summary.png)

**Reference date:** December 31, 2025 (retrospective analysis using FY2025 reports published subsequently).

## Workbook

[Download the Excel valuation model](Hershey_Company_Valuation..xlsx)

## Key results

| Metric | Model output |
| --- | ---: |
| Historical share price | $181.98 |
| Weighted average cost of capital (WACC) | 6.01% |
| Terminal growth rate | 2.00% |
| DCF enterprise value | $49.09 billion |
| DCF equity value | $44.92 billion |
| Base-case implied value per share | $221.47 |
| Difference from historical share price | +21.70% |
| Present value of terminal value / enterprise value | 84.70% |

### Valuation by method

| Method | Implied value per share |
| --- | ---: |
| DCF – Bear case | $133.67 |
| DCF – Base case | $221.47 |
| DCF – Bull case | $273.19 |
| Comparable companies – P/E | $119.37 |
| Comparable companies – EV/EBITDA | $165.93 |
| Comparable companies – EV/Revenue | $144.16 |

## Methodology

- **Historical financial analysis:** Income statement, balance sheet, cash flow and key profitability ratios. Balance sheet data cover FY2024–FY2025.
- **Financial forecast:** Revenue, operating expenses, taxes, depreciation, capital expenditure and operating working capital are projected through FY2030. Free cash flow to the firm (FCFF) is calculated as NOPAT + D&A − CapEx − change in operating working capital.
- **Cost of capital:** CAPM-based cost of equity using an industry beta adjusted for leverage, combined with an illustrative pre-tax cost of debt and market-value capital structure weights.
- **DCF valuation:** Present value of projected FCFF plus a perpetual-growth terminal value, adjusted for debt and cash to derive equity value per share.
- **Comparable companies:** Median P/E, EV/EBITDA and EV/Revenue multiples for Mondelēz International (MDLZ) and Tootsie Roll Industries (TR).
- **Sensitivity and scenarios:** A two-variable WACC/terminal-growth sensitivity table and three operating scenarios based on revenue growth and cost-of-goods-sold assumptions.

## Key assumptions and findings

The model assumes a gradual recovery in profitability following a weaker FY2025. In the base case, revenue grows by 4% annually in FY2026–FY2027 and 3% in FY2028–FY2030. Gross margin rises from 33.55% in FY2025 to 43.00% in FY2030, while operating margin rises from 12.33% to 21.86%. These are illustrative assumptions, not company guidance.

- The base-case DCF is above the historical reference price, while all three peer-multiple estimates are below it. This divergence illustrates the importance of earnings normalization and the choice of valuation methodology.
- The operating scenarios produce a wide implied value range of $133.67–$273.19 per share, even with the same WACC and terminal growth assumptions.
- Approximately 84.7% of DCF enterprise value comes from discounted terminal value, making the result particularly sensitive to long-term assumptions.

## Data sources

The model uses FY2025 annual reports for Hershey, Mondelēz and Tootsie Roll, historical market prices, [FRED](https://fred.stlouisfed.org/series/DGS10) Treasury yield data and [Aswath Damodaran's valuation datasets](https://pages.stern.nyu.edu/~adamodar/) for equity risk premium and industry beta. Detailed source references and illustrative assumptions are documented in the workbook.

## Model controls and limitations

The workbook contains five internal checks: balance sheet reconciliation, capital structure weights, DCF/base-scenario reconciliation, DCF/sensitivity-table reconciliation, and WACC exceeding terminal growth. These checks test internal consistency, not the accuracy of every external input.

The peer group is limited to two companies with different business mixes. Multiples use reported FY2025 earnings rather than normalized or forward earnings; enterprise value calculations do not fully adjust for non-operating assets. Debt and share-class treatments are simplified. The perpetual-growth approach also assumes continued FCFF growth without a separate steady-state reinvestment model. Historical reference prices and subsequently published financial statements are used retrospectively, so the analysis is not a point-in-time backtest.

## Tools and skills

Microsoft Excel · Financial statement analysis · Financial forecasting · CAPM and WACC · DCF · Comparable company analysis · Scenario and sensitivity analysis · Model integrity checks · Data visualization

*This project is for educational and portfolio purposes only. It is not investment advice or a formal appraisal.*
