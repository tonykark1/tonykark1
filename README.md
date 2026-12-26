# Antonios Karkantzelis

**Quantitative risk and model validation · Derivatives pricing · Applied econometrics**

I use R and Python to investigate how model assumptions affect prices, risk estimates and forecasts.

[CV](https://github.com/tonykark1/tonykark/blob/main/Antonios_Karkantzelis_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/antonios-karkantzelis-710470234/)

## Selected research

| Project | Finding and evidence |
| --- | --- |
| [Counterparty and market risk validation](https://github.com/tonykark1/counterparty-market-risk-validation) | On a hypothetical swap book, I found that the integration weights extended beyond year one. Correcting the boundary reduced effective expected positive exposure from USD 724,000 to USD 637,000. [Validation findings](https://github.com/tonykark1/counterparty-market-risk-validation#validation-findings) |
| [Interest-rate model validation](https://github.com/tonykark1/lmm-model-validation) | Two models fitting the same synthetic European swaption targets priced an illustrative Bermudan about 20 bp apart. QuantLib independently checks the Hull–White benchmark. [One-page summary](https://github.com/tonykark1/lmm-model-validation/blob/main/docs/summary.md) · [Benchmark](https://github.com/tonykark1/lmm-model-validation/blob/main/validation/results/quantlib_crosscheck.csv) |
| [Dynamic tail shape](https://github.com/tonykark1/dynamic-tail-shape) | Time-varying Student-t tails improved density scores in all 16 equity markets but worsened joint 99% VaR/ES loss in 13. Some tests were retrospective. [Market results](https://github.com/tonykark1/dynamic-tail-shape/blob/main/docs/market-results.csv) |
| [Time-series double machine learning](https://github.com/tonykark1/dml-time-series-replication) | An R replication reproduced the Italian application's second-stage results to numerical precision using archived nuisance residuals. Fresh first-stage estimation and simulation checks revealed discrepancies. [Replication audit](https://github.com/tonykark1/dml-time-series-replication/blob/main/DISCREPANCIES.md) |
| [Bayesian VARs and structural instability](https://github.com/tonykark1/bvar-structural-instability) | Across 120 monthly vintages, stochastic volatility reduced mean one-month forecast loss (CRPS) by 17%. The evidence remains inconclusive after multiple testing (Holm p = 0.168) and failed precision checks. [Executive summary](https://github.com/tonykark1/bvar-structural-instability/blob/main/reports/executive-summary.md) |

[Technical review and reproduction guide](https://github.com/tonykark1/tonykark1/blob/main/RESEARCH.md)

## Further research

- Forecast evaluation with release-dated macro data and intraday Bitcoin data. [Point-in-time volatility](https://github.com/tonykark1/point-in-time-volatility-forecasting) · [Bitcoin realized volatility](https://github.com/tonykark1/btc-realized-volatility)
- Credit model monitoring and portfolio allocation under estimation uncertainty. [Credit risk and SQL controls](https://github.com/tonykark1/credit-risk) · [Higher-moment allocation](https://github.com/tonykark1/mvsk-vs-mean-variance-oos)
- Demand forecasting and reserve procurement under delayed feedback. [Energy research](https://github.com/tonykark1/systematic-energy-lab)
