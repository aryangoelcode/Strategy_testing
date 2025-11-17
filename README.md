# Strategy Testing - S&P 500 Trading Strategy Backtester

## Overview
This project is designed to help you build and test trading strategies using historical S&P 500 data spanning the past 20 years.

## Project Details

### Data Specifications
- **Index**: S&P 500 (^GSPC)
- **Data Source**: Yahoo Finance
- **Historical Period**: November 1, 2006 through November 12, 2025 (20 years)
- **Starting Capital**: $100,000

### Objectives
The primary goal of this project is to:
1. Extract historical S&P 500 data from Yahoo Finance
2. Develop and test custom trading strategies
3. Backtest strategies against 20 years of market data
4. Evaluate strategy performance and risk metrics
5. Optimize parameters and compare different approaches

## Getting Started

### Prerequisites
- Python 3.7 or higher
- Required libraries (see Installation section)

### Installation

Install the required dependencies:

```bash
pip install pandas yfinance matplotlib numpy scipy
```

**Key Libraries:**
- **yfinance**: Download S&P 500 data from Yahoo Finance
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib**: Data visualization
- **scipy**: Statistical analysis

### Usage

1. **Data Extraction**: Use `yfinance` to download S&P 500 historical data
   ```python
   import yfinance as yf
   
   # Download S&P 500 data
   sp500 = yf.download('^GSPC', start='2006-11-01', end='2025-11-12')
   ```

2. **Strategy Development**: Create your trading logic based on technical indicators, moving averages, momentum, or other signals

3. **Backtesting**: Simulate your strategy against historical data with the initial capital of $100,000

4. **Analysis**: Review performance metrics, drawdowns, and other risk indicators

## Strategy Structure

A typical trading strategy should include:
- **Entry Signal**: Conditions to open a position
- **Exit Signal**: Conditions to close a position
- **Risk Management**: Stop-loss and take-profit levels
- **Position Sizing**: How much capital to allocate per trade

## Key Metrics to Track
- **Total Return**: Percentage gain/loss on initial capital
- **Sharpe Ratio**: Risk-adjusted return
- **Maximum Drawdown**: Largest peak-to-trough decline
- **Win Rate**: Percentage of profitable trades
- **Profit Factor**: Gross profit / Gross loss

## Project Structure

```
Strategy_testing/
├── README.md                 # This file
├── Intital.ipynb            # Main strategy development notebook
├── data/                    # Directory for downloaded data
└── strategies/              # Directory for strategy implementations (optional)
```

## Notes
- All calculations assume you start with $100,000 in capital
- Past performance does not guarantee future results
- Always test strategies thoroughly before using real capital
- Consider transaction costs and slippage in your analysis

## References
- [yfinance Documentation](https://github.com/ranaroussi/yfinance)
- [Yahoo Finance](https://finance.yahoo.com/)
- [Backtesting Best Practices](https://en.wikipedia.org/wiki/Backtesting)

## License
This project is for educational and research purposes only.
