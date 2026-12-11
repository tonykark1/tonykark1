# Antonios Karkantzelis

**Quantitative finance · Financial model validation · Applied econometrics**

I build research and numerical validation projects in R and Python, with a focus on derivatives pricing, market and counterparty risk, volatility forecasting, and macro-financial econometrics. My work emphasizes independent benchmarks, out-of-sample evaluation, numerical checks, and transparent reporting of negative results.

[**CV**](https://github.com/tonykark1/tonykark/blob/main/Antonios_Karkantzelis_CV.pdf) · [**LinkedIn**](https://www.linkedin.com/in/antonios-karkantzelis-710470234/)

## Selected research

### Derivatives pricing and financial risk

| Project | Key finding / contribution |
| --- | --- |
| [**Interest-rate model validation**](https://github.com/tonykark1/lmm-model-validation) | Multi-curve LMM and overnight-rate forward market model in R, covering caplet and swaption calibration, Bermudan pricing, martingale and convergence tests, and Hull–White benchmarks. Two models calibrated to the same co-terminal European swaptions produce a 20 bp Bermudan pricing difference in the reported example. |
| [**Counterparty and market risk validation**](https://github.com/tonykark1/counterparty-market-risk-validation) | Five studies covering VaR/ES, EE/EPE/PFE, SA-CCR, CVA/xVA and FRTB IMA. Independent benchmarks identify an EEPE boundary-weighting issue. Every tested VaR model fails at least one full-period coverage test. FRTB assessment remains conditional on proxy data. |

### Volatility and density forecasting

| Project | Key finding / contribution |
| --- | --- |
| [**Point-in-time volatility forecasting**](https://github.com/tonykark1/point-in-time-volatility-forecasting) | Release-dated macro data, purged chronological validation and 127,218 model–date–horizon forecasts. In matched-feature tests, macro releases significantly improve Elastic Net forecasts only at the one-day horizon. |
| [**Bitcoin realized volatility**](https://github.com/tonykark1/btc-realized-volatility) | HARQ improves one-day QLIKE by 5.67% relative to HAR-RV across 608 walk-forward origins. Better volatility forecasts do not reliably translate into better trading performance after costs. |
| [**Bayesian VARs and structural instability**](https://github.com/tonykark1/bvar-structural-instability) | Across 120 monthly FRED-MD vintages, stochastic volatility reduces mean one-month CRPS by 17% relative to constant covariance. Adjusted inference and convergence diagnostics leave formal hypotheses inconclusive. |
| [**When bonds stop hedging stocks**](https://github.com/tonykark1/when-bonds-stop-hedging-stocks) | DCC-GARCH and wavelet analysis of horizon-dependent stock–bond dependence. Exploratory macro relationships weaken under confirmatory testing. Predictive performance is not established. |

### Econometrics and decision-making

| Project | Key finding / contribution |
| --- | --- |
| [**Time-series double machine learning replication**](https://github.com/tonykark1/dml-time-series-replication) | Independent R implementation and audit of an *Econometrics Journal* (2026) paper. Conditional on the authors' archived nuisance residuals, second-stage estimates reproduce to numerical precision, with 15 discrepancies documented. |
| [**Greek bank capital and GDP**](https://github.com/tonykark1/greece-bank-capital-dml) | Application of time-series DML to Greek macroprudential data. Placebo failures and undercoverage in simulations argue against causal interpretation. |
| [**Systematic multi-asset and energy research**](https://github.com/tonykark1/systematic-energy-lab) | R/C++20 research pipeline with a frozen 2026 energy holdout. Adaptive intervals improve empirical coverage from 87.1% to 90.4%. The linear point-forecast improvement is not statistically significant. |

## Research approach

- Compare models against interpretable baselines and independent numerical benchmarks.
- Separate model selection from evaluation and respect information availability and time ordering.
- Report uncertainty, failed tests, sensitivity checks and limits of interpretation.
- Provide code, reports, and reproducibility instructions where possible. Data access and rerun requirements are documented in individual repositories.

**Tools:** R, Python, SQL, C++20 · Monte Carlo simulation · GARCH / HAR · Bayesian VAR · DML · VaR / ES · SA-CCR · interest-rate models

Open to technical discussions, research feedback and opportunities in quantitative risk, model validation and applied financial research.
