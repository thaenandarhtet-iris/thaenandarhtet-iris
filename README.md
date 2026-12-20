# Hi, I'm Iris

**Industrial Engineering student at Georgia Tech**, concentrating in Data Science and Analytics and exploring the AI and Operations Research for Decision Making concentration. Currently minoring in Mathematics.

I build tested data pipelines, models and analyses that turn raw data into numbers people can trust, and I check that they reconcile. My projects range from live market data feeds and point-in-time financial data to analytics engineering, forecasting and LLM evaluation.

I'm looking for internships in **data engineering, data science and analytics, quantitative and financial data, and research**.

- Pipelines that run end to end from one command, with data tests and CI on every push
- Streaming and batch ingestion in Python: WebSocket feeds, APIs, filings, scrapes
- Modelling with dbt and SQL: dimensional models, slowly changing dimensions, point-in-time joins
- Analysis that informs decisions: forecasting, causal estimates, model evaluation

## Interests

- **Market and financial data:** feeds you can prove complete, and historical data with no look-ahead.
- **Data quality and validation:** tests that show a pipeline recovers what is known to be in the data.
- **Forecasting and causal inference:** turning forecast error into decisions, and estimating effects like promotion lift when prices weren't set at random.
- **Evaluating LLM systems:** measuring when a model is right, where it fails, and why.

## Projects

### [Crypto Market Data Feed Normalizer](https://github.com/thaenandarhtet-iris/crypto-feed-normalizer)
Connects to the live WebSocket feeds of Coinbase, Kraken and Binance.US and turns their trades, quotes and Kraken L2 book updates into one schema in hourly Parquet files, checking the data as it arrives. Over a 7-day run on a cloud VM it normalized 700M rows with 0 dropped, matched 495M Kraken book updates against the exchange's CRC32 checksums, and caught real feed problems: a 7-minute Kraken book freeze behind a healthy connection, and 101 trades Kraken never sent. Every raw message is kept, and a full day replayed through the same code matched the live output row for row (98.4M rows).

`Python` `asyncio` `WebSockets` `Parquet` `DuckDB` `Docker` `pytest`

### [Point-in-Time Equity Warehouse](https://github.com/thaenandarhtet-iris/pit-equity-warehouse)
A daily feature warehouse built from SEC XBRL filings and Tiingo prices for a sampled S&P 500 history that keeps the companies that left the index. Every value is keyed to the day it became public, so a backtest can't see the future. Built the naive way for comparison, 67% of feature rows cite a filing that wasn't public yet or differ from the point-in-time value, with a median look-ahead of 373 days. It handles 9,006 restated values point-in-time, and a dbt test fails on any look-ahead.

`dbt` `DuckDB` `SQL` `Python` `SEC EDGAR` `pytest`

### [SaaS Subscription Analytics Pipeline](https://github.com/thaenandarhtet-iris/saas-analytics-pipeline)
dbt + DuckDB pipeline modelling three years of subscription revenue: SCD Type 2 subscriptions, one shared customer-by-month model behind every monthly metric, an MRR bridge that reconciles exactly to the month-end snapshot, churn and cohort retention, and a [Tableau Public dashboard](https://public.tableau.com/app/profile/iris.htet/viz/saas-analytics-dashboard/Dashboard). 14 models and 59 data tests, plus 13 pytest tests that check the data generator produces the patterns it was configured with, all run in CI on every push.

`dbt` `DuckDB` `SQL` `Python` `pytest` `Tableau` `GitHub Actions`

### [TalkToData: English to SQL](https://github.com/thaenandarhtet-iris/talktodata-text-to-sql-assistant)
Ask a question in plain English and get the SQL, the result table and a one-sentence answer. It uses the Claude API, runs as a read-only database user, and is scored on a 25-question test set: 100% with schema hints vs 80–84% without them, with every miss traced to a guessed code value. Next on the roadmap: embedding retrieval so only the relevant schema reaches the prompt, and clustering failures on a harder benchmark to find error types automatically.

`Python` `LLM` `evaluation` `MySQL` `Streamlit` `Docker` `pytest`

### [RetailStock Demand Forecaster](https://github.com/thaenandarhtet-iris/retailstock-demand-forecaster)
Prophet forecasts for 500 retail SKUs (11.6% error vs 21.3% for a naive baseline), turned into safety stock and reorder points. Sizing the buffer from forecast error instead of past sales variability needed 48% less stock and gave fewer stockouts.

**2.0 adds price and promotion analysis** on Walmart M5 data: promotion lift by difference-in-differences (median +58%, yet only about half of promotions made money), per-item price elasticity with shrinkage, a rolling backtest of price-aware forecasts, and a daily-scraped competitor price index built from Open Prices data.

`Python` `Prophet` `pandas` `time series` `causal inference` `Selenium` `Tableau`

## Tools

**Languages:** SQL, Python
**Data engineering:** dbt, DuckDB, MySQL, Parquet, streaming ingestion (asyncio, WebSockets), data testing, CI/CD with GitHub Actions, Docker
**Analysis:** pandas, Prophet, time series forecasting, regression, difference-in-differences, backtesting
**LLMs:** Claude API, prompt design, evaluation with gold sets and ablations
**Data collection:** WebSocket feeds, REST APIs, SEC filings, Selenium, scheduled scrapes
**Visualisation:** Tableau, Streamlit, matplotlib
**Engineering practice:** Git, pytest, reproducible one-command pipelines
