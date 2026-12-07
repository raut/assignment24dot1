# Will this call option finish in the money?

A machine-learning study of stock call options. The basic question to be answered
is: can machine learning techniques be applied to stock market data to effectively
predict the class of call options for a specific stock at expiry, up to 180 days
in to the future? A call option will finish **In-the-Money** (`ITM`: the stock
closes above the strike price on expiry day) or **Out-of-the-Money** (`OTM`).

The study covers five tickers with long option histories (SPY, QQQ, AAPL, NVDA
and TSLA) and daily quotes for monthly-expiry options from January 2016 to late
2026, with stock prices from 2014 as warm-up.

## The notebooks

The study has been implemented as three separate notebooks, as shown below. They
need to be run in order; each one reads the files the one before it saved.

| Notebook | What it does | Colab runtime<br>(default CPU) |
|---|---|---|
| `01_data_ingestion.ipynb` | Downloads or loads prices, option chains,<br>benchmarks, VIX, rates and earnings dates;<br>audits and cleans them | about 3–8 min<br>(cached data) |
| `02_feature_engineering.ipynb` | Builds one row per option and horizon with<br>41 inputs (technical, option and ARIMA<br>features) and time-ordered splits | about 15 min |
| `03_modeling_and_evaluation.ipynb` | Trains and tunes six models, compares them<br>with two baselines, and scores them once on<br>a locked test year | about 27 min |

## Running them in Google Colab

1. Clone the repository and copy its `data/` folder to your Google Drive as
   `MyDrive/data` (see [`data/README.md`](data/README.md) for its layout and how
   to rebuild it).
2. Open a notebook in Colab and choose **Runtime → Restart session**, then
   **Runtime → Run all**.
3. Allow the Google Drive pop-up in the setup cell; the notebook reads and
   writes `MyDrive/data`.

The repository includes the cached source data notebook 01 uses, so no API key
and no downloads are needed, and Run all reproduces the reported results. The
Alpha Vantage option files are included for evaluation of this personal research
project and will be removed afterwards. Without the cached data files rebuilding
them requires an Alpha Vantage API key (see `data/README.md`). When run locally,
the notebooks use `data/` at the repository root instead of Google Drive.