# Monte Carlo option pricing in C++

How much error can antithetic sampling remove at a fixed number of simulated prices? This C++17 experiment prices a European call with no dividends and checks two estimates against the Black–Scholes solution.

## Reproduce the comparison

```sh
g++ -std=c++17 -O2 -Wall -Wextra -pedantic OptionPricing.cpp -o pricing
./pricing > results.csv
```

The program checks the reference price, two expiry payoffs and the zero-volatility limit. A failed check stops the run. The CSV contains one row per sample size.

| Input | Value |
|---|---:|
| Spot and strike | 100 |
| Maturity | 1 year |
| Annual volatility | 20% |
| Continuously compounded rate | 5% |
| Black–Scholes price | 10.450583572 |
| Trials per sample size | 500 |

## Method

A European call depends only on the stock price at expiry. The simulation draws that price directly under geometric Brownian motion, then discounts the positive part of the difference between the stock price and strike.

For each pair of payoffs, the standard estimator uses two independent normal draws. The antithetic estimator pairs the first draw with its negative. Both evaluate exactly the same number of payoffs. Sharing the first draw makes the two estimates correlated.

Across the 500 trials, the benchmark measures root mean square error (RMSE) against the analytical price. The last column is `100 * (1 - paired_rmse / plain_rmse)`. A positive value indicates a reduction in RMSE. It does not measure a change in variance or execution time.

## Scope

The model assumes constant rates and volatility. It uses synthetic inputs and has no brokerage or market data connections. This is an AI-assisted study implementation. Results are generated when the program runs.
