# Portfolio-Market-Risk-Analysis
Portfolio optimisation and risk analysis using Python


# Portfolio Optimisation and Market Risk Analysis

## Project Overview

This project analyses and compares three portfolio construction strategies using Python:

1. Equal Weighted Portfolio
2. Minimum Variance Portfolio
3. Markowitz Optimal Portfolio

The objective is to evaluate portfolio performance and measure financial risk using different quantitative risk management techniques.

The project builds on an existing portfolio optimisation analysis and extends it through Value at Risk (VaR), Expected Shortfall, Monte Carlo simulation, stress testing and backtesting.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook
- Excel

## Methodology

The analysis uses monthly historical returns for eight equities over approximately six years, from October 2020 to October 2026.

The following methods were implemented:

### 1. Portfolio Performance Analysis
- Average monthly returns
- Annualised returns
- Monthly and annualised volatility
- Sharpe ratio

### 2. Historical Value at Risk (VaR)
Estimated potential portfolio losses at 95% and 99% confidence levels using historical return observations.

### 3. Expected Shortfall (ES)
Measured the average loss in the worst return observations beyond the VaR threshold.

### 4. Parametric VaR
Calculated portfolio risk under a normal distribution assumption using estimated mean returns and volatility.

### 5. Monte Carlo Simulation
Generated 10,000 simulated monthly return scenarios using a multivariate normal distribution and the estimated covariance matrix of the equities.

### 6. Stress Testing
Evaluated portfolio losses under hypothetical market downturns and a technology-sector shock scenario.

### 7. Backtesting
Used a rolling 36-month historical window to assess how frequently actual portfolio returns breached estimated VaR thresholds.

## Key Results

### Portfolio Performance

| Metric | Equal Weighted | Minimum Variance | Markowitz |
|---|---:|---:|---:|
| Annualised Return | 32.69% | 30.02% | 35.57% |
| Annualised Volatility | 16.06% | 14.35% | 15.91% |
| Sharpe Ratio | 1.8308 | 1.8639 | 2.0288 |

The Markowitz portfolio achieved the highest annualised return and Sharpe ratio, while the Minimum Variance portfolio recorded the lowest annualised volatility.

### Historical VaR

| Confidence | Equal Weighted | Minimum Variance | Markowitz |
|---|---:|---:|---:|
| 95% | £5,658.75 | £5,068.62 | £6,132.14 |
| 99% | £8,591.08 | £7,972.82 | £8,422.85 |

Calculations assume an initial portfolio value of £100,000.

The Minimum Variance portfolio recorded the lowest historical VaR at both confidence levels.

### Risk Management Findings

- Minimum Variance consistently produced the lowest VaR and Expected Shortfall estimates.
- Markowitz achieved the strongest risk-adjusted performance based on the calculated Sharpe ratio.
- Historical VaR produced higher estimates than Parametric and Monte Carlo VaR in this sample.
- The technology crash scenario produced the lowest estimated loss for the Minimum Variance portfolio.

## Visualisations

The project includes visualisations comparing:

- Cumulative portfolio performance
- Annualised portfolio volatility
- 95% Value at Risk across the three methodologies

## Limitations

- The analysis uses a relatively small sample of 72 monthly observations.
- The 99% VaR and Expected Shortfall estimates are particularly sensitive to extreme observations.
- Parametric and Monte Carlo methods assume normally distributed returns.
- Stress-testing scenarios are hypothetical and do not represent forecasts.
- Backtesting uses only 36 out-of-sample observations, limiting the strength of statistical conclusions.
- Historical portfolio weights are taken from the original Excel Solver optimisation rather than being re-estimated dynamically.

## Repository Structure

```text
Portfolio-Market-Risk-Analysis/
│
├── Complete_Market_Risk_Analysis.ipynb
├── Portfolio_Risk_Results.xlsx
├── README.md
├── requirements.txt
├── cumulative_returns.png
├── portfolio_volatility.png
└── var_comparison.png
```

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install -r requirements.txt
```

3. Open `Complete_Market_Risk_Analysis.ipynb` in Jupyter Notebook or VS Code.
4. Ensure the original input workbook, `Portfolio_Analysis_Completed.xlsx`, is available in the working directory.
5. Run the notebook cells in order.

The original input workbook is not included in this repository.

## Conclusion

This project demonstrates the application of portfolio theory and quantitative risk management techniques using Python.

By comparing equally weighted, minimum variance and Markowitz portfolios, the analysis highlights the trade-offs between portfolio returns, volatility and downside risk.

The project strengthened my practical experience in financial data analysis, portfolio optimisation, statistical risk measurement and Python-based financial modelling.
