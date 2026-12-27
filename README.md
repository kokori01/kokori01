# Hi, I'm Koray Tümay

**Data Science · Machine Learning · Analytics Engineering**  
London, UK · Open to UK data roles

[LinkedIn](https://www.linkedin.com/in/koray-tumay/) · [Email](mailto:koraytumay2026@gmail.com)

I build evidence-led data products: reproducible pipelines, leakage-safe evaluation, explainable models and decision systems whose claims can be traced back to tests and data.

## Selected projects

### [Credit card default prediction in MATLAB](https://github.com/kokori01/credit-default-matlab)

I compared logistic regression and random forest on 30,000 credit card records. My forest was 81.97% accurate on the test set, yet it missed 868 of 1,328 defaults. Changing the threshold made a bigger difference than switching models.

- Lowering the threshold caught 394 more defaults and raised 788 more false alarms
- Five-fold validation, permutation importance and a separate test set of 6,000 customers
- [Research poster](https://github.com/kokori01/credit-default-matlab/blob/main/docs/poster.pdf) · [Video walkthrough](https://github.com/kokori01/credit-default-matlab/releases/tag/v1.0.0)

### [PlacementLens UK](https://github.com/kokori01/placement-lens-uk)

An explainable career-intelligence platform for UK data roles. It combines permitted job APIs, provenance-aware ingestion, a hybrid TF-IDF and skills ranker, normalized SQLite analytics, FastAPI and a responsive dashboard.

- 39 automated tests
- 60-record bounded market audit across three source families
- Ranking metrics implemented without claiming model quality before human labels exist

### [LoadShift UK](https://github.com/kokori01/loadshift-uk)

A production-minded forecasting and decision project for half-hourly UK electricity demand, dynamic tariffs and carbon-aware load scheduling.

- Leakage-safe seasonal-naive baseline
- DuckDB and Parquet pipeline with provenance, checksums and data-quality gates
- 21 offline tests plus Ruff, formatting and strict mypy checks across Python 3.11–3.13

### [gold-timing](https://github.com/kokori01/gold-timing)

A preregistered quantitative study of whether gold timing rules or put-spread protection improve on buy-and-hold. The result is intentionally negative: none of the tested timing rules passes the full gate.

- 21.7 years of GLD history and a 16-asset cross-sectional check
- Explicit transaction costs, financing, look-ahead tests and append-only trial logs
- 31 automated tests and a clear decomposition of protection versus whipsaw cost

## How I work

- Start with a strong, interpretable baseline.
- Use time-aware evaluation and test explicitly for leakage.
- Pair every performance claim with its assumptions, units and comparison point.
- Keep provenance, validation and reproducibility inside the project—not in a separate promise.

**Core tools:** Python, SQL, pandas, DuckDB, Parquet, FastAPI, statistical evaluation, time-series modelling, Git and CI.
