# Capstone Project
## 'Will this call option finish in the money?' Final Report

### Problem Statement
The basic question to be answered as part of this investigation is: can machine learning techniques be applied to stock market data to effectively predict the class of call options for a specific stock at expiry, up to 180 days in to the future?

A call option is a financial contract that gives the buyer the right to buy a specific amount of an underlying asset, such as a stock, at a set price (the ‘strike’ price) before a specific date (the expiration date). For example, purchasing a call option contract on the stock AAPL for 100 shares with strike price $400 and expiry December 20 2026 results in the right to purchase 100 shares of AAPL at $400 per share before December 20 2026. If AAPL jumps to $500 before expiry, profit can easily be realised by exercising the contract and purchasing the shares. Such a successful bet in this case results in a call option that is ‘in-the-money’ (ITM) at expiry. If AAPL was trading below $400 all the way up until expiry the option contract is effectively worthless and would be classified as ‘out-of-the-money’ (OTM). So, options at expiry have binary classification as either ITM or OTM all the way up until expiry where one of those labels sticks. (Technically, there is a third classification called 'at-the-money' (ATM) at expiry which is when the strike is equal to -- or within cents of -- the price of the stock at expiry. ATM contracts are effectively worthless as they offer no advantage to simply purchasing the underlying asset at market prices and so logically can be merged with the OTM class.) These classifications are also referred to as 'moneyness' for a given option contract.

A primary challenge to overcome as part of undertaking this exercise is one of resources. The large Wall Street firms have budgets in the millions of dollars to spend on data acquisition as well as engineering talent; here, we will attempt to apply our machine learning techniques to data generally available to the public at low or no cost.

A potential benefit of useful predictions of moneyness is in informing investment strategies for regular folks on small budgets without access to the systems that the Wall Street players have. As an example, consider a small stock market investor at home who has implemented a covered call writing strategy (writing option contracts on their own stock holdings). Having insight into the moneyness of the call option contracts they have written allows the investor to proactively buy back, or extend the expiry of, contracts that are likely to be unfavourable (rolling up or out, or both).

### Model Outcomes






Stock market data is time series data. A stock, like AAPL, has live market pricing data, given in US dollars on the NASDAQ, that changes second by second and may be analysed in varying timeframes. For the purposes of this project, we will consider daily values only for reasons of simplicity, accessibility of the data at low or no cost and the resolution ultimately needed to answer the subject question. 