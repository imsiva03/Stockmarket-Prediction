# Stock Market Prediction and Portfolio Optimization

An interactive Python application that combines machine learning, stock market analytics, risk evaluation, and Modern Portfolio Theory (MPT) to explore historical stock behavior and compare portfolio allocations.

Built with Streamlit, the application provides a single dashboard for analyzing historical prices, visualizing risk and return, simulating portfolios, and evaluating stock price prediction models.

> **Disclaimer:** This project is intended for educational and research purposes. Estimated returns, portfolio allocations, and model predictions are not guarantees of future performance or financial advice.

## Key features

- **Stock analysis:** Retrieve and visualize historical adjusted closing prices for US and Indian stocks, including custom tickers.
- **Risk analysis:** Calculate daily returns, annualized expected returns, volatility, Sharpe ratios, covariance, and correlation.
- **Portfolio optimization:** Simulate between 1,000 and 20,000 long-only portfolios using Monte Carlo sampling.
- **Efficient frontier:** Visualize the simulated risk–return trade-off and highlight maximum Sharpe, minimum volatility, highest-return, and lowest-return portfolios.
- **Portfolio comparison:** Compare simulated maximum-Sharpe allocation against equal-weight allocation, with allocation charts and an illustrative INR investment calculator.
- **Machine learning:** Evaluate Random Forest and Linear Regression models using lagged prices and rolling statistics.
- **Interactive dashboard:** Explore Plotly charts, tables, model metrics, and CSV exports from five dashboard sections.

## Technology stack

| Component | Technology |
| --- | --- |
| Language | Python |
| Dashboard | Streamlit |
| Market data | Yahoo Finance via yfinance |
| Data processing | Pandas, NumPy |
| Machine learning | Scikit-learn |
| Visualization | Plotly |
| Portfolio analysis | Modern Portfolio Theory, Monte Carlo simulation |

## Getting started

### 1. Prerequisites

- Python 3.11 or 3.12 recommended
- Git
- Internet access to retrieve market data from Yahoo Finance
- A web browser

### 2. Clone the repository

```bash
git clone https://github.com/imsiva03/Stockmarket-Prediction.git
cd Stockmarket-Prediction
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows (Command Prompt):**

```bat
.venv\Scripts\activate.bat
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Run the application

```bash
python -m streamlit run app.py
```

Open [http://localhost:8501](http://localhost:8501) in your browser if it does not open automatically. Press `Ctrl+C` in the terminal to stop the application.

No local dataset or API key is required by the current implementation. The application retrieves data from Yahoo Finance when it runs.

## Using the dashboard

1. Select stocks from the sidebar or enter additional comma-separated ticker symbols.
2. Choose the start and end dates. The default date range is approximately three years.
3. Configure the annual risk-free rate (default: 0.02, or 2%) and number of simulated portfolios (default: 5,000).
4. Select a dashboard section using the navigation controls.
5. Explore the interactive charts and download available results as CSV files.

Example ticker symbols: `AAPL`, `MSFT`, `GOOGL`, `AMZN` for US stocks; `RELIANCE.NS`, `TCS.NS`, `INFY.NS` for Indian NSE stocks. For meaningful portfolio comparisons, use assets with the same trading currency where possible; the current implementation does not perform currency conversion.

### Dashboard sections

| Section | Displays |
| --- | --- |
| Stock Analysis | Historical prices, observations, latest trading date, and price data export |
| Risk Analysis | Daily returns, risk metrics, correlation and covariance heatmaps |
| Portfolio Optimization | Simulated efficient frontier, allocation weights, portfolio comparison, investment calculator |
| Prediction (Machine Learning) | Model selection, actual vs. predicted closing prices, MAE, RMSE, R², and nominal next-price estimate |
| Final Result Summary | Combined summary of the optimization and prediction results |

## System architecture

```mermaid
flowchart TD
    U[User inputs] --> A[Streamlit dashboard]
    A --> D[Data processing]
    Y[Yahoo Finance] --> D
    D --> R[Historical return and risk analytics]
    D --> M[Lag and rolling feature engineering]
    R --> P[Monte Carlo portfolio optimization]
    M --> ML[Random Forest or Linear Regression]
    ML --> E[Prediction evaluation]
    R --> V[Charts and tables]
    P --> V
    E --> V
    V --> C[CSV exports]
```

Text alternative: the dashboard collects stock tickers and configuration from the user, retrieves market prices, and splits processing into historical risk/portfolio analytics and machine learning. Both paths produce visualizations, tables, and exportable results. Predicted prices are not used as inputs to the portfolio optimizer.

## Methodology

### Market data and preprocessing

The data module fetches adjusted closing prices for each selected ticker, combines the series, forward-fills available missing observations, and removes remaining incomplete rows. If a ticker cannot be loaded, the dashboard reports it and continues with available symbols when possible.

### Risk analytics

The application uses 252 trading days per year for annualization.

| Metric | Calculation or interpretation |
| --- | --- |
| Daily return | Percentage change in adjusted closing price |
| Expected annual return | Mean daily return × 252 |
| Annual volatility | Standard deviation of daily returns × √252 |
| Annual covariance | Daily return covariance × 252 |
| Sharpe ratio | (Expected annual return − risk-free rate) ÷ annual volatility |
| Correlation | Relationship between asset daily returns |

### Portfolio optimization

The optimization module generates positive random portfolio weights and normalizes them so that the weights sum to one. It estimates portfolio annual return, volatility, and Sharpe ratio using historical returns and the annual covariance matrix.

The application then identifies the following portfolios from the simulated sample:

- Maximum Sharpe ratio
- Minimum volatility
- Highest expected return
- Lowest expected return

An approximate efficient frontier is constructed by grouping simulated portfolios into return ranges and selecting the minimum volatility in each range. The maximum-Sharpe portfolio is also compared with a portfolio that allocates equal weights to all available stocks.

### Machine learning prediction

Two regression models are available: `Random Forest` and `Linear Regression`.

The model uses seven features derived from historical closing prices:

- Closing prices lagged by one through five trading observations
- Five-observation rolling mean, shifted by one observation
- Five-observation rolling standard deviation, shifted by one observation

The dataset is split chronologically into 80% training data and 20% testing data, without shuffling. The target is the closing price. At least 20 feature rows are required after feature creation.

| Evaluation metric | Meaning |
| --- | --- |
| MAE | Mean absolute prediction error |
| RMSE | Root mean squared prediction error |
| R² | Coefficient of determination on the test set |

Actual and predicted prices are displayed together for the held-out test period. The dashboard also shows a value labeled `Next Predicted Price`; in the current implementation it is computed using the latest existing feature row rather than a newly constructed future row, so it should not be treated as a verified next-trading-day forecast.

## Project structure

```text
Stockmarket-Prediction/
├── app.py              # Main Streamlit dashboard and navigation
├── data.py             # Yahoo Finance data retrieval and risk calculations
├── ml_model.py         # Feature engineering, regression models, evaluation
├── optimization.py     # Portfolio simulation, allocation and comparison
├── utils.py            # Dashboard styling, shared UI and CSV helpers
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Available exports

- `historical_prices.csv` — historical adjusted closing prices
- `risk_metrics.csv` — annualized asset risk and return metrics
- `portfolio_simulation.csv` — simulated portfolios, metrics, and weights
- `<ticker>_prediction_results.csv` — actual and predicted test-set prices
- `final_project_summary.csv` — combined dashboard summary

## Current limitations

- Market data retrieval depends on Yahoo Finance availability and network access. Quotes may be delayed or unavailable.
- Historical returns, correlations, and volatility are estimates and may change substantially in future markets.
- The portfolio weights and efficient frontier are approximations from randomly sampled portfolios, not guaranteed global optima. The simulation has no fixed random seed, so results may vary between runs.
- The optimizer does not use machine learning forecasts when allocating weights.
- The nominal next-price estimate does not construct a true future feature row. The model is evaluated on a single chronological split without walk-forward validation or a trading-strategy backtest.
- Currency conversion, transaction fees, taxes, liquidity constraints, and periodic portfolio rebalancing are not modeled. The INR calculator is a simple illustrative estimate, not a realized or currency-converted investment result.
- Dependencies are not fully pinned, and the repository does not include automated tests or fixed performance results.

## Future improvements

- Correct the next-observation feature construction and add walk-forward evaluation against a simple baseline.
- Add backtesting, transaction costs, and risk-adjusted performance comparisons.
- Support deterministic portfolio simulations, additional optimization methods, and portfolio constraints.
- Introduce currency-aware analysis and more asset classes.
- Pin tested dependency versions, add automated tests, and improve error handling and accessibility.
- Add dashboard screenshots and a hosted demonstration.

## Author

**Sivasankaran N M**

Repository: [imsiva03/Stockmarket-Prediction](https://github.com/imsiva03/Stockmarket-Prediction)
