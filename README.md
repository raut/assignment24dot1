# Capstone Project
## 'Will this call option finish in the money?' Final Report

### Problem Statement
The basic question to be answered as part of this investigation is: can machine learning techniques be applied to stock market data to effectively predict the class of call options for a specific stock at expiry, up to 180 days in to the future?

A call option is a financial contract that gives the buyer the right to buy a specific amount of an underlying asset, such as a stock, at a set price (the ‘strike’ price) before a specific date (the expiration date). For example, purchasing a call option contract on the stock AAPL for 100 shares with strike price $400 and expiry December 20 2026 results in the right to purchase 100 shares of AAPL at $400 per share before December 20 2026. If AAPL jumps to $500 before expiry, profit can easily be realised by exercising the contract and purchasing the shares. Such a successful bet in this case results in a call option that is ‘in-the-money’ (ITM) at expiry. If AAPL was trading below $400 all the way up until expiry the option contract is effectively worthless and would be classified as ‘out-of-the-money’ (OTM). So, options at expiry have binary classification as either ITM or OTM all the way up until expiry where one of those labels sticks. (Technically, there is a third classification called 'at-the-money' (ATM) at expiry which is when the strike is equal to -- or within cents of -- the price of the stock at expiry. ATM contracts are effectively worthless as they offer no advantage to simply purchasing the underlying asset at market prices and so logically can be merged with the OTM class.) These classifications are also referred to as 'moneyness' for a given option contract.

A primary challenge to overcome as part of undertaking this exercise is one of resources. The large Wall Street firms have budgets in the millions of dollars to spend on data acquisition as well as engineering talent; here, we will attempt to apply our machine learning techniques to data generally available to the public at low or no cost.

A potential benefit of useful predictions of moneyness is in informing investment strategies for regular folks on small budgets without access to the systems that the Wall Street players have. As an example, consider a small stock market investor at home who has implemented a covered call writing strategy (writing option contracts on their own stock holdings). Having insight into the moneyness of the call option contracts they have written allows the investor to proactively buy back, or extend the expiry of, contracts that are likely to be unfavourable (rolling up or out, or both).

### Model Outcomes
When considering machine learning techniques that could help us answer this question, consider that ultimately this is a classification problem. For a given call option position, we are asking if the contract will likely be either ITM or OTM at expiry — a binary classification. We will not be asking any models to spit out a predicted price, or price range — simply a binary classification. For this study, both regression and classification techniques were applied, all of which used supervised learning algorithms, meaning that the outcome of our 'moneyness' was known during the training of the models.

### Data Acquisition
The high-level data that was gathered as part of this study are listed below, along with the sources for that data. In some cases, we needed multiple sources due to reliability and/or completeness issues. Data was pulled for the stocks AAPL, NVDA and TSLA, as well as the indexes SPY and QQQ (options can be traded on these too, so we have options data available).

| Source | Data | Why? |
|---|---|---|
| **Yahoo! Finance** | Daily open, high, low, close (OHLC) prices, adjusted close, volume, splits and dividends, earnings dates | A widely-used source of financial data, with many client programming libraries available for it. Basic time-series stock market pricing data which ultimately decides the classification of an option at expiry. Earnings dates are important to capture as those dates often dramatically swing prices for a given stock. |
| **Alpha Vantage** (paid source) | Historical, full, daily options chains with bid, ask, volume, Open Interest (OI), Implied Volatility (IV) and Greeks | A reliable and free source of comprehensive options-trading data could not be found for this study. These metrics are used extensively in the analysis and pricing of options contracts. |
| **OptionsDX** | Free end-of-day options chains | Used primarily to cross-check the options chain data received from Alpha Vantage. Limited dates and tickers available. |
| **DoltHub** | Earnings dates | Yahoo! Finance had an incomplete data set for the studied date range. |
| **CBOE**  | VIX, VIX3M daily closes | The CBOE publishes these two indexes which represent the expected 30-day and 3-month S&P 500 volatility, respectively. This is commonly referred to as the "fear index" of the markets. |
| **FRED**  | Daily 3- and 6-month Treasury yields DGS3MO, DGS6MO | This is the Federal Reserve Economic Data (FRED) database and these treasury yields are used as the 'risk-free rate', which is required for some of our derived features. |

### Data Preparation
Data was inspected for inconsistencies and workarounds developed. As one example, Yahoo's closing prices are 'split-adjusted', meaning historical prices are rescaled so that the stock chart has no jumps at a split. Option strikes, on the other hand, are recorded as they are listed on that day. A concrete example of the inconsistency this creates is to consider NVDA's closing price on January 3rd, 2022. On that day, the stock closed at around \$301 and options were quoted with strikes at about that value. Yahoo's split-adjusted closing price on that same day is \$30.12 because there was a 10-for-1 split two years in the future in 2024. Comparing a $30 closing price to a $300 strike price just doesn't work. A workaround was to create a second, un-split-adjusted (for lack of a better term) price for each stock with which to compare to option strikes. Other sanity checks included checking the bounds of the open-high-low-close pricing to ensure the low ≤ open, close ≤ high, all prices > 0, as well as ensuring daily volume ≥ 0 and searching for missing trading days (referencing the S&P 500 calendar).

Data was split into development and test sets. The data set used spans from January 2016 to December 2026. The latest, full, 12 months of trading data was reserved as the test set, so that spans from December 2025 through November 2026.

### Modeling
Given that this problem touches on elements of regression and classification, a variety of models were chosen for the experiment. In addition, an ARIMA (AutoRegressive Integrated Moving Average) model was fitted for the purpose of generating additional features that were later fed into the models listed below.

| Model | How it works |
|---|---|
| **Logistic regression** | Adds up the (scaled) inputs, each times a learned weight, and squashes the sum into a probability. Simple and stable. |
| **Random forest** | Many decision trees, each grown on a random sample of rows and features; their votes are averaged.  |
| **Gradient boosting** | Builds small trees one after another, each correcting the errors of the ones before. Usually the strongest model on tables of data like we have used here. |
| **MLP**<br>(multi-layer perceptron) | A small neural network: two layers of learned combinations of the inputs, plus a learned embedding of the option expiry horizon. |
| **LSTM** | A neural network that reads a sequence: the ticker's last 20, 60 or 126 trading days' worth of daily features (returns, volatility, RSI, trend, volume, VIX, implied volatility), ending at the observation day. Its summary of that history is combined with the row's own inputs before the output. |
| **Ensemble** | The average of the calibrated probabilities of the first four models, utilising "soft voting". Different models make different mistakes and averaging cancels out some of them. |

### Model Evaluation
Initially, when formulating the question to be answered here, I had wanted to define *'effectively predict the class of call options'* as better than random chance. All of the models here easily surpassed that metric. The bar should be raised, however. As part of this investigation I became aware of N(d<sub>2</sub>), part of the [Black-Scholes model](https://en.wikipedia.org/wiki/Black–Scholes_model) (the development of which earned a Nobel prize for its creators). This metric represents the probability that a call option will expire ITM and is derived from some of the other features that were gathered as part of this exercise. It does not require any fancy machine learning models to be trained for its derivation. So the real test is in comparing our results to what the market effectively uses already.

Enter Brier skill.

Brier skill is a measure of how much better or worse a model's probability predictions are compared to a simple reference baseline. Here, our baseline will be N(d<sub>2</sub>), which was calculated prior to training our models. Brier skill is simple to interpret: a negative Brier skill score indicates a model is worse than the reference; 0 means the model is no better than the reference; positive values indicate a model beats the reference.

![Validation accuracy](images/validation_accuracy.png)
**Figure 1: Balanced Accuracy and Brier Skill at each option expiry horizon for each model.**

In figure 1, it can be seen that N(d<sub>2</sub>) performs very well when compared to our models. Only Logistic Regression and LSTM beat at very long time horizons, whilst simultaneously being worse for shorter time horizons.

![Accuracy by ticker](images/accuracy_by_ticker.png)
**Figure 2: Balanced Accuracy and Brier Skill for each Ticker, all horizons combined, for each model.**

When looking at performance against individual tickers in figure 2, Brier skill shows our models are only mildly better for some stocks, worse for others.

Out of the models tested, the simplest models did best. Logistic regression and the random forest, with heavy regularisation, are as good as anything else; gradient boosting and the MLP are the least well calibrated; the LSTM's daily history gives it an edge only at long horizons. Averaging four models (the ensemble) is the most stable choice across horizons, though on the test year its Brier skill stays below that of logistic regression.

On balance, no model consistently outperformed N(d<sub>2</sub>) across all time horizons.

 ### Next Steps and Recommendations
One application of a model that effectively classified the future class of call options before expiry would be in building out a dashboard to support options trading in a non-institutional setting. Given the findings above, a recommendation to any developer of dashboards related to classifying options would be to consider simply using N(d<sub>2</sub>) instead.

 [Link to notebooks](src/)
