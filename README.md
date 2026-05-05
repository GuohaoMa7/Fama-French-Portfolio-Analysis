# Fama-French Factor Model Analysis of an Equal-Weighted U.S. Stock Portfolio

## Project Overview

This project applies Fama-French factor models to analyze the return drivers of an equal-weighted U.S. stock portfolio. The portfolio consists of ten large-cap U.S. stocks across technology, financial services, energy, and healthcare sectors.

The goal of this project is to evaluate whether the portfolio generated abnormal excess returns after controlling for common risk factors, including market risk, size, value, momentum, profitability, and investment factors.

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

Additional factor data were also collected for the extended models. The Momentum factor was used in Project 1.1, and the Fama-French Five-Factor dataset was used in Project 1.2 and Project 1.3. The additional factors include:

- MOM: Momentum factor
- RMW: Profitability factor
- CMA: Investment factor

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

In later project updates, the analysis is extended by adding the Momentum factor and the Fama-French Five-Factor model. Project 1.1 compares FF3 with FF3 + Momentum, while Project 1.2 compares FF3, FF5, and FF3 + Momentum using R-squared, adjusted R-squared, alpha, alpha p-value, AIC, BIC, and factor significance. Project 1.3 further extends the analysis by splitting the sample into full sample, post-2020, and AI-driven periods, and by comparing the return contribution of AI-related stocks with non-AI comparison stocks.

## Baseline FF3 Key Results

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

## Project 1.2 Update: Comparing FF3, FF5, and FF3 + Momentum Models

This update extends the previous analysis by adding the Fama-French Five-Factor model and comparing three models:

1. Fama-French Three-Factor model
2. Fama-French Five-Factor model
3. Fama-French Three-Factor model with Momentum factor

The purpose of this comparison is to determine which model provides stronger explanatory power for the portfolio's excess return.

### Model Comparison Results

| Model | Alpha | Alpha P-Value | R-squared | Adjusted R-squared | AIC | BIC |
|---|---:|---:|---:|---:|---:|---:|
| FF3 | 0.000553 | 0.000075 | 0.892323 | 0.892108 | -11465.008185 | -11443.734027 |
| FF5 | 0.000562 | 0.000030 | 0.900197 | 0.899865 | -11575.532711 | -11543.621474 |
| FF3 + Momentum | 0.000556 | 0.000066 | 0.892773 | 0.892487 | -11469.323613 | -11442.730915 |

The FF5 model provides the strongest explanatory power among the three models. It has the highest R-squared and adjusted R-squared, as well as the lowest AIC and BIC.

### Factor Significance Summary

The market factor remains the most important explanatory factor across all models. The SMB and HML factors are statistically significant and negative, suggesting that the portfolio is more exposed to large-cap and growth-oriented stocks.

In the FF5 model, the CMA factor is statistically significant, while the RMW factor is not statistically significant. This suggests that the investment factor adds explanatory value, but the profitability factor does not contribute strongly in this sample.

In the FF3 + Momentum model, the Momentum factor is statistically significant with a negative coefficient, suggesting negative momentum exposure.

Overall, the FF5 model is the strongest model for explaining the portfolio's excess return during the sample period.

## Project 1.3 Update: Post-2020 AI-Driven Market Analysis

This update extends the previous factor model comparison by analyzing how the portfolio behaved during different market environments, especially after 2020 and during the AI-driven market period from 2023 to 2024.

The analysis compares three periods:

1. Full sample period: 2019-2024
2. Post-2020 period: 2020-2024
3. AI-driven period: 2023-2024

The purpose is to examine whether the portfolio's factor exposure and return performance changed after 2020, and whether AI-related stocks became a major driver of portfolio returns during the AI-driven market environment.

### FF5 Period Comparison

The Fama-French Five-Factor model was estimated separately for the full sample, post-2020 period, and AI-driven period.

| Period | Observations | Alpha | Alpha P-Value | Market Beta | SMB Beta | HML Beta | RMW Beta | CMA Beta | R-squared | Adjusted R-squared |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Full Sample: 2019-2024 | 1508 | 0.000562 | 0.000030 | 1.154284 | -0.159702 | -0.090852 | 0.032440 | -0.324437 | 0.900150 | 0.899817 |
| Post-2020: 2020-2024 | 1257 | 0.000648 | 0.000014 | 1.153942 | -0.178118 | -0.094201 | 0.012011 | -0.292163 | 0.907247 | 0.906876 |
| AI-Driven Period: 2023-2024 | 501 | 0.000508 | 0.008543 | 1.195107 | -0.164799 | -0.122712 | 0.166989 | -0.461984 | 0.866496 | 0.865148 |

The post-2020 period has the highest R-squared and adjusted R-squared, suggesting that the FF5 model explains portfolio excess returns slightly better after 2020 than in the full sample period.

However, the AI-driven period has a lower R-squared than both the full sample and the post-2020 period. This suggests that the AI-driven market environment may have introduced return patterns that are not fully captured by the traditional Fama-French Five-Factor model.

The market beta remains above 1 across all three periods and is highest during the AI-driven period. This indicates that the portfolio became more sensitive to market movements during the AI-related rally.

The SMB and HML coefficients remain negative across all periods, suggesting that the portfolio continued to have a large-cap and growth-oriented tilt. The stronger negative CMA coefficient during the AI-driven period also suggests stronger exposure to companies with aggressive investment characteristics.

### AI-Related Stock Return Contribution

To examine the role of AI-related stocks, the portfolio was divided into two groups:

- AI-related group: AAPL, MSFT, NVDA, AMZN, META, GOOGL
- Non-AI comparison group: TSLA, JPM, XOM, UNH

| Period | Group | Total Return | Annualized Return | Annualized Volatility |
|---|---|---:|---:|---:|
| Full Sample: 2019-2024 | Total Portfolio | 5.738093 | 0.375485 | 0.260892 |
| Full Sample: 2019-2024 | AI-Related Group | 6.152157 | 0.389261 | 0.302319 |
| Full Sample: 2019-2024 | Non-AI Comparison Group | 4.451602 | 0.327638 | 0.272317 |
| Post-2020: 2020-2024 | Total Portfolio | 3.677709 | 0.362468 | 0.273908 |
| Post-2020: 2020-2024 | AI-Related Group | 3.658621 | 0.361352 | 0.317103 |
| Post-2020: 2020-2024 | Non-AI Comparison Group | 3.203335 | 0.333572 | 0.286866 |
| AI-Driven Period: 2023-2024 | Total Portfolio | 1.594441 | 0.615331 | 0.184403 |
| AI-Driven Period: 2023-2024 | AI-Related Group | 2.301561 | 0.823529 | 0.239596 |
| AI-Driven Period: 2023-2024 | Non-AI Comparison Group | 0.735630 | 0.319610 | 0.199922 |

The results show that AI-related stocks were a major driver of portfolio performance, especially during the AI-driven period from 2023 to 2024.

During the AI-driven period, the AI-related group generated a total return of 230.16% and an annualized return of 82.35%, while the non-AI comparison group generated a total return of 73.56% and an annualized return of 31.96%.

This suggests that the portfolio's strong performance after 2023 was mainly supported by AI-related stocks such as NVDA, MSFT, META, GOOGL, AMZN, and AAPL. However, the AI-related group also had higher annualized volatility, meaning that stronger returns were accompanied by higher risk.

Overall, Project 1.3 shows that the post-2020 and AI-driven market environments changed the portfolio's return behavior. The portfolio became more market-sensitive, more growth-oriented, and more strongly driven by AI-related large-cap technology stocks.

## Visualizations

The project includes four main visualizations:

1. Cumulative return of the equal-weighted portfolio
2. Estimated Fama-French factor exposures
3. Actual versus predicted portfolio excess return
4. Cumulative return comparison between the total portfolio, AI-related stock group, and non-AI comparison group

These figures are saved in the `output/` folder.

## Report

The original project report is available in the `report/` folder:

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
│   ├── fama_french_analysis.ipynb
│   ├── fama_french_analysis_v1_1_momentum.ipynb
│   ├── fama_french_analysis_v1_2_ff5_comparison.ipynb
│   └── fama_french_analysis_v1_3_post2020_ai_market_analysis.ipynb
│
├── output/
│   ├── cumulative_return.png
│   ├── factor_coefficients.png
│   ├── actual_vs_predicted_excess_return.png
│   ├── ff3_regression_results.csv
│   ├── ff3_regression_summary.txt
│   ├── ff4_momentum_regression_results.csv
│   ├── ff4_momentum_regression_summary.txt
│   ├── ff3_vs_ff4_momentum_comparison.csv
│   ├── ff5_regression_results.csv
│   ├── ff5_model_metrics.csv
│   ├── ff5_regression_summary.txt
│   ├── ff3_vs_ff5_vs_ff3_momentum_comparison.csv
│   ├── factor_significance_comparison.csv
│   ├── ai_vs_non_ai_cumulative_return.png
│   ├── project_1_3_ff5_period_comparison.csv
│   └── project_1_3_ai_return_contribution_comparison.csv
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
