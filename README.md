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

## Modeling

Logistic Regression, Random Forest, Gradient Boosted Trees, Multi-Layer
Perceptron (MLP), and an LSTM were trained on call option expiry horizons of 1,
3, 5, 7, 14, 30, 60, 90 and 180 days out. An Ensemble model utilising soft
voting was also deployed. The models were evaluated at each time horizon based
on *balanced* accuracy. 

## Results

Did we acheive our accuracy target in predicting the class of the option at
expiry? The asnwer is 'yes' with an asterisk. On the locked test year (12 monthly
expiries, December 2025 to November 2026):

* Every model tells ITM from OTM far better than chance: about **0.83–0.85
  balanced accuracy** over all horizons, against a 50 % target.
* Compared to the option market's own probability, the Black–Scholes `N(d2)`
  (derived from the option's implied volatility, no machine learning involved),
  scores **0.836** on the same test. Most of the models' skill is already in the
  option's price.
* Only **Logistic Regression** beats `N(d2)` over all horizons: Brier skill
  **+0.054** (95 % interval 0.016 to 0.090), so its Brier score (the error of
  its probabilities) is about 5 % lower.
* The clearest gains are at **180 days**, where the passing models improve on
  `N(d2)` by 10–17 %.

That aforementioned asterisk is that the Black-Scholes forumula, which was
discovered and used as a feature during the investigation, is effectively 
giving us a probabliity that could be used directly to classify options classes.
(A sidenote is that the co-inventors
[ultimately won a Nobel prize](https://en.wikipedia.org/wiki/Black–Scholes_model)
for its creation, so this is no trivial pricing feature.)

Ultimately, we could say we met the performance target and equaled the market's
own prediction, even slightly edging it out at long time horizons. Acheiving that
using publicly-available data is a result.

Notebook 03 (sections 13–17) has the full tables, the per-horizon pass/fail results and the
discussion.

## Limitations

* **Paid data.** The main option chains come from Alpha Vantage (a paid service).
  They are included here for evaluation only; once removed, rebuilding them
  requires an API key and about 3 hours to download historical options data.
* **One test year.** The verdict rests on 12 expiries in one market regime, so
  intervals are wide.
* **Stale quotes.** End-of-day option quotes can lag the close on days with
  large late moves, which adds noise to the option features.
* **Not a trading strategy.** Predicting ITM ignores the option's price, spreads
  and costs but could be used as part of a covered call strategy, for example.

## Links to each notebook

[`01_data_ingestion.ipynb`](01_data_ingestion.ipynb)

[`02_feature_engineering.ipynb`](02_feature_engineering.ipynb)

[`03_modeling_and_evaluation.ipynb`](03_modeling_and_evaluation.ipynb)
