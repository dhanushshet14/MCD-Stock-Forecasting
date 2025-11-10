# McDonald's (MCD) Stock Price Forecasting

A comprehensive time series analysis and forecasting project for McDonald's Corporation stock using historical data from Yahoo Finance.

## Overview

This project analyzes McDonald's stock price movements and builds predictive models to forecast future stock prices. The analysis leverages nearly 60 years of historical trading data to identify patterns, trends, and make informed predictions.

## Company Information

- **Ticker Symbol:** MCD
- **Company:** McDonald's Corporation
- **Exchange:** NYSE
- **Sector:** Consumer Cyclical - Restaurants

## Dataset

### Data Source
- **API:** Yahoo Finance (yfinance library)
- **Real-time Access:** Data is fetched programmatically using Python

### Historical Data Coverage
- **Full Dataset:** July 5, 1966 - June 20, 2025
- **Total Trading Days:** 14,839 records
- **Analysis Period:** April 23, 2018 - April 22, 2025 (7 years)
- **Records in Analysis:** 1,760 trading days

### Data Features

The dataset includes the following columns:

1. **Date:** Trading date with timezone (Eastern Time)
2. **Open:** Opening price of the trading day
3. **High:** Highest price during the trading day
4. **Low:** Lowest price during the trading day
5. **Close:** Closing price of the trading day
6. **Volume:** Number of shares traded
7. **Dividends:** Dividend payments (if any)
8. **Stock Splits:** Stock split information (if any)

### Price Statistics (Historical)

- **Earliest Close Price (1966):** $0.11
- **Recent Close Price (2025):** $287.46 - $318.07
- **All-Time High:** $324.48
- **All-Time Low:** $0.06
- **Average Daily Volume:** ~3 million shares

## Technical Details

### Data Collection

```python
import yfinance as yf

# Download all historical data
yf.download('MCD')

# Create ticker object for detailed analysis
mcd = yf.Ticker("MCD")

# Get 7 years of historical data
df = mcd.history('7y').reset_index()
```

### Data Structure

The project uses pandas DataFrames with the following structure:
- Index: Sequential trading days (0 to 1759)
- Columns: Date, Open, High, Low, Close, Volume, Dividends, Stock Splits
- Data Types: Float64 for prices, Int64 for volume, Datetime for dates

## Project Objectives

1. **Historical Analysis:** Examine McDonald's stock performance over nearly 60 years
2. **Trend Identification:** Identify long-term trends and patterns in stock prices
3. **Price Prediction:** Build forecasting models to predict future stock prices
4. **Volatility Analysis:** Understand price fluctuations and trading volumes
5. **Investment Insights:** Provide data-driven insights for investment decisions

## Key Insights

### Long-Term Growth
- Stock has grown from $0.11 (1966) to $287+ (2025)
- Represents over 2,600x growth over 59 years
- Demonstrates consistent long-term value appreciation

### Recent Performance (2018-2025)
- Starting Price (April 2018): $134.93
- Ending Price (April 2025): $318.07
- 7-Year Growth: ~136% increase
- Average Daily Volume: 2.9 million shares

### Trading Characteristics
- Relatively stable blue-chip stock
- Consistent trading volume
- No recent stock splits in the analysis period
- Regular dividend payments

## Technologies Used

- **Python 3.x:** Primary programming language
- **yfinance:** Yahoo Finance API wrapper for stock data retrieval
- **pandas:** Data manipulation and analysis
- **numpy:** Numerical computations
- **matplotlib/seaborn:** Data visualization (if implemented)
- **statsmodels/scikit-learn:** Time series forecasting models (if implemented)

## Installation

### Prerequisites

```bash
pip install yfinance pandas numpy
```

### Optional Dependencies

```bash
pip install matplotlib seaborn statsmodels scikit-learn
```

## Usage

### Running the Notebook

1. Open the Jupyter notebook:
```bash
jupyter notebook "MCD_stock_forecasting.ipynb"
```

2. Or run in Google Colab by uploading the notebook

### Basic Data Retrieval

```python
import yfinance as yf

# Get McDonald's stock data
mcd = yf.Ticker("MCD")

# Fetch 7 years of historical data
data = mcd.history(period='7y')

# Display basic information
print(data.head())
print(data.describe())
```

## Potential Forecasting Methods

This project can implement various forecasting techniques:

1. **ARIMA Models:** Auto Regressive Integrated Moving Average
2. **LSTM Networks:** Long Short-Term Memory neural networks
3. **Prophet:** Facebook's time series forecasting tool
4. **Moving Averages:** Simple and Exponential Moving Averages
5. **Linear Regression:** Trend-based predictions

## Data Characteristics

### Stationarity
- Stock prices are typically non-stationary
- Requires differencing or transformation for ARIMA models
- Log returns often used for better statistical properties

### Seasonality
- May exhibit quarterly patterns (earnings reports)
- Potential monthly trends in consumer spending
- Holiday season impacts on restaurant business

### Volatility
- Relatively low volatility compared to tech stocks
- Stable blue-chip characteristics
- Volume spikes during major news events

## Limitations and Considerations

1. **Past Performance:** Historical data doesn't guarantee future results
2. **External Factors:** Economic conditions, competition, and market sentiment affect prices
3. **Black Swan Events:** Unexpected events (e.g., COVID-19) can disrupt patterns
4. **Market Efficiency:** Stock markets incorporate available information quickly
5. **Model Accuracy:** Forecasting models have inherent limitations and uncertainties

## Future Enhancements

- Implement multiple forecasting models and compare accuracy
- Add technical indicators (RSI, MACD, Bollinger Bands)
- Incorporate fundamental analysis (P/E ratio, earnings, revenue)
- Sentiment analysis from news and social media
- Real-time prediction dashboard
- Backtesting strategies with historical data

## Disclaimer

This project is for educational and research purposes only. It should not be considered financial advice. Stock market investments carry risk, and past performance does not guarantee future results. Always consult with a qualified financial advisor before making investment decisions.

## License

This project is open-source and available for educational purposes.

## Contact

For questions or contributions, please open an issue or submit a pull request.

---

**Last Updated:** June 2025
**Data Source:** Yahoo Finance via yfinance library
