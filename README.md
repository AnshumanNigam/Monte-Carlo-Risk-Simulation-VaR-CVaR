### Project Title

Monte Carlo Simulation of a Correlated Multi-Asset Portfolio for VaR and CVaR Estimation

### Aim

To model the future risk profile of a diversified equity portfolio by simulating correlated stochastic asset returns using Monte Carlo methods, and to estimate tail-risk metrics including Value-at-Risk (VaR) and Conditional Value-at-Risk (CVaR).

### Objective

Simulate thousands of possible future portfolio trajectories under market uncertainty
Incorporate realistic cross-asset correlations using covariance and Cholesky decomposition
Estimate downside risk through VaR and CVaR
Analyze distribution of terminal portfolio value

### Portfolio Composition

The portfolio includes diversified global assets spanning major market risk factors:

- **SPY** — broad U.S. equity market exposure  
- **NVDA** — high-growth technology  
- **JPM** — financial sector cyclicality  
- **XOM** — energy/commodity cycle  
- **GLD** — safe-haven hedge  
- **AAPL, MSFT** — large-cap technology stability


This selection captures market beta, sector rotation, and defensive diversification.

### Methodology
1. Data Acquisition
Historical daily closing prices were downloaded using Yahoo Finance over a ~1-year lookback window.

2. Return Modeling
Log returns were computed to align with geometric Brownian motion assumptions.


3. Parameter Estimation
Mean return vector and covariance matrix were estimated from historical returns.

4. Correlated Return Simulation
Multivariate normal shocks were generated and transformed using Cholesky decomposition:

5. Portfolio Aggregation
Simulated asset returns were combined using portfolio weights to generate portfolio return paths.

6. Monte Carlo Simulation
10,000+ scenarios of 100-day portfolio evolution were simulated under stochastic dynamics.

7. Risk Metrics
Terminal portfolio values were converted to PnL to compute:

VaR (5th percentile loss)
CVaR (expected loss beyond VaR)

### Results

95% VaR: ≈ 2.3% of portfolio value
95% CVaR: ≈ 6.3% of portfolio value

### Interpretation:
Under normal conditions, the portfolio is unlikely to lose more than ~2–3% over the horizon, while extreme tail scenarios produce average losses exceeding 6%.

