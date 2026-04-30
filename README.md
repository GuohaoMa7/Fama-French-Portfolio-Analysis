# Fama-French Three-Factor Analysis of an Equal-Weighted U.S. Stock Portfolio

## Project Overview

This project applies the Fama-French three-factor model to analyze the return drivers of an equal-weighted U.S. stock portfolio. The portfolio consists of ten large-cap U.S. stocks across technology, financial services, energy, and healthcare sectors.

The goal of this project is to evaluate whether the portfolio generated abnormal excess returns after controlling for common risk factors, including market risk, size, and value factors.

## Stock Universe

The portfolio includes the following ten U.S. stocks:

- AAPL
- MSFT
- NVDA
- AMZN
- META
- GOOGL
- TSLA
- JPM
- XOM
- UNH

The sample period covers daily observations from January 1, 2019 to December 31, 2024.

## Data Sources

Stock price data were collected from Yahoo Finance using the `yfinance` Python package. Adjusted closing prices were used to calculate daily returns.

Fama-French three-factor daily data were obtained through the `pandas_datareader` package. The factor dataset includes:

- Mkt-RF: Market excess return factor
- SMB: Size factor
- HML: Value factor
- RF: Risk-free rate

## Methodology

The project first calculates daily stock returns from adjusted closing prices. Then, an equal-weighted portfolio is constructed by taking the average daily return of the ten selected stocks.

The portfolio excess return is calculated as:

```text
Portfolio Excess Return = Portfolio Return - Risk-Free Rate
```

The Fama-French three-factor regression model is:

```text
R_p - R_f = α + β₁(Mkt-RF) + β₂(SMB) + β₃(HML) + ε
```

Ordinary least squares regression is used to estimate the portfolio alpha and factor exposures.

## Key Results

The main results are:

- Final cumulative return: 6.7381
- Total return: 573.81%
- Annualized return: 37.55%
- Annualized volatility: 26.09%
- Sharpe ratio: 1.2614
- Alpha: 0.000553
- Market beta: 1.1825
- SMB beta: -0.1185
- HML beta: -0.2151
- R-squared: 0.8923
- Adjusted R-squared: 0.8921

The results suggest that the portfolio was highly sensitive to market movements and had a strong tilt toward large-cap growth stocks. The high R-squared value indicates that the Fama-French three-factor model explained most of the variation in the portfolio's excess return.

## Project 1.1 Update: Adding the Momentum Factor

This update extends the original Fama-French Three-Factor model by adding the Momentum factor. The extended model is:

```text
Excess Return = alpha + beta1(Mkt-RF) + beta2(SMB) + beta3(HML) + beta4(MOM) + error
```

The original FF3 model has the following results:

- R-squared = 0.892323
- Adjusted R-squared = 0.892108
- Alpha = 0.000553
- Alpha p-value = 0.000075

The FF3 + Momentum model has the following results:

- R-squared = 0.892773
- Adjusted R-squared = 0.892487
- Alpha = 0.000556
- Alpha p-value = 0.000066
- MOM coefficient = -0.0298
- MOM p-value = 0.012

Adding Momentum slightly improves model fit. The improvement is statistically meaningful but economically small. The Momentum factor is statistically significant, and the negative MOM coefficient suggests negative momentum exposure. However, the market factor remains the dominant explanatory factor.

## Visualizations

The project includes three main visualizations:

1. Cumulative return of the equal-weighted portfolio
2. Estimated Fama-French factor exposures
3. Actual versus predicted portfolio excess return

These figures are saved in the `output/` folder.

## Report

The full project report is available in the `report/` folder:

- `fama_french_project_report.docx`
- `fama_french_project_report.pdf`

The report includes the project background, data description, methodology, regression results, visualizations, discussion, conclusion, and references.

## Project Structure

```text
Fama_French_Project/
│
├── data/
│   ├── stock_prices.csv
│   ├── stock_returns.csv
│   ├── merged_fama_french_data.csv
│   └── project_summary_metrics.csv
│
├── notebook/
│   └── fama_french_analysis.ipynb
│
├── output/
│   ├── ff3_regression_results.csv
│   ├── ff3_regression_summary.txt
│   ├── cumulative_return.png
│   ├── factor_coefficients.png
│   ├── actual_vs_predicted_excess_return.png
│   ├── ff4_momentum_regression_results.csv
│   ├── ff4_momentum_regression_summary.txt
│   └── ff3_vs_ff4_momentum_comparison.csv
│
├── report/
│   ├── fama_french_project_report.docx
│   └── fama_french_project_report.pdf
│
└── README.md
```

## Tools Used

- Python
- pandas
- numpy
- yfinance
- pandas_datareader
- matplotlib
- statsmodels

## Conclusion

This project demonstrates how factor models can be used to evaluate portfolio performance beyond simple return comparison. By combining Python-based data analysis, portfolio construction, regression modeling, and financial interpretation, the project provides a practical example of quantitative finance analysis.
