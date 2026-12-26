# Reviewing the research

[Profile](https://github.com/tonykark1) · [CV](https://github.com/tonykark1/tonykark/blob/main/Antonios_Karkantzelis_CV.pdf)

The links below point to fixed research revisions. To reproduce a check, use the commit in its link and run commands from that repository's root. For full estimation, follow the project's environment and data instructions in a clean checkout.

## Model validation and pricing

**Why did the one-year exposure change?** The upstream calculation truncated the exposure profile but retained integration weights from the longer grid. The [worked calculation](https://github.com/tonykark1/counterparty-market-risk-validation/blob/aa9bbc20d652a744333648fb47d3f05a015896aa/README.md#check-the-one-year-exposure) uses the [saved exposure profile](https://github.com/tonykark1/counterparty-market-risk-validation/blob/aa9bbc20d652a744333648fb47d3f05a015896aa/02_counterparty_exposure/netted_profile.csv) and recomputes the integral over the first year. Expect USD 637,055. The [boundary tests](https://github.com/tonykark1/counterparty-market-risk-validation/blob/aa9bbc20d652a744333648fb47d3f05a015896aa/tests/test_integration.py) check that later intervals cannot supply weights. Rebuilding the five underlying studies also requires [pinned upstream engines](https://github.com/tonykark1/counterparty-market-risk-validation/blob/aa9bbc20d652a744333648fb47d3f05a015896aa/upstream_manifest.json) and market downloads. Adjusted prices can change after the snapshot.

**Can two calibrated models disagree?** Compare the [Bermudan study](https://github.com/tonykark1/lmm-model-validation/blob/3bc6d772dbd08fa90ac742dce01857c939594270/docs/summary.md) with the [QuantLib results](https://github.com/tonykark1/lmm-model-validation/blob/3bc6d772dbd08fa90ac742dce01857c939594270/validation/results/quantlib_crosscheck.csv). The 20 bp difference measures sensitivity to the model on synthetic targets. The QuantLib comparison tests Hull–White prices separately. To repeat the pricing comparison, run `Rscript validation/run_studies.R cross_model 8` after package setup. Preserve the worker count because the nested simulation partitions random draws by worker.

## Forecast evaluation

**Does a better density imply better tail risk estimates?** Count positive values in each of the [market table](https://github.com/tonykark1/dynamic-tail-shape/blob/1453eea82ed6a491bc3ee7016de406d2c3c8ba77/docs/market-results.csv) columns `Log_gain` and `FZ99_change`. The first counts improvements and the second counts deteriorations. Run `Rscript --vanilla tests/test_shape.R` for numerical checks. Recreating the full panel requires the underlying price histories. See the [evaluation limits](https://github.com/tonykark1/dynamic-tail-shape/blob/1453eea82ed6a491bc3ee7016de406d2c3c8ba77/README.md#limitations).

**How strong is the evidence for stochastic volatility?** In [the H1 comparison](https://github.com/tonykark1/bvar-structural-instability/blob/7a7b9b910317e053d86e6497aa47a09ff48ceea2/reports/executive-summary.md), inspect the adjusted p-value and precision flags alongside the mean score difference. The 120 monthly vintages use a frozen revised evaluation sample. After setup, `Rscript run.R test` runs tests and `Rscript run.R smoke` exercises the small configuration. The [full procedure](https://github.com/tonykark1/bvar-structural-instability/blob/7a7b9b910317e053d86e6497aa47a09ff48ceea2/README.md#reproduce) includes separate precision checks.

## Replication and identification

**Which stage reproduces?** The [Italian replication audit](https://github.com/tonykark1/dml-time-series-replication/blob/76f9db818bbfc12acc4d192ebddde132416dbd69/DISCREPANCIES.md) separates the calculation conditional on archived residuals from refitting the nuisance models. The [two-study guide](https://github.com/tonykark1/dml-time-series-replication/blob/76f9db818bbfc12acc4d192ebddde132416dbd69/REPRODUCTION.md) pins the Greek application and explains the distinct samples and inference procedures. With both checkouts available, run `Rscript --vanilla scripts/check_studies.R ../greece-bank-capital-dml` to check saved evidence. The Greek placebo and coverage results limit causal interpretation.

## Earlier studies

The [Bitcoin futures pilot](https://github.com/tonykark1/btc-realized-volatility/tree/118262e76e23c2d3554c4dc839532db04322cad8/studies/har-rv) and spot study share an audit. Their horizons and data stay separate. The [original portfolio audit](https://github.com/tonykark1/mvsk) preserves the earlier experiment alongside the [later allocation study](https://github.com/tonykark1/mvsk-vs-mean-variance-oos). Each historical version retains its own solver and evaluation rules.
