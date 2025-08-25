# Bitcoin Price Tracker

This project fetches Bitcoin price data using the **CoinGecko API**, processes it with **pandas**, and visualizes price trends over the past 30 days using **Matplotlib**. It demonstrates API integration, data handling, and financial trend analysis.

## Features
- Fetches Bitcoin market data using `requests`
- Converts JSON response into a clean pandas DataFrame
- Displays interactive line graph of Bitcoin prices over time
- Demonstrates data visualization using Matplotlib

## Technologies Used
- Python 3
- requests
- pandas
- matplotlib

## How It Works
1. The script calls the CoinGecko API with desired parameters (currency = USD, days = 30).
2. The data is parsed and stored in a pandas DataFrame.
3. A line graph of Bitcoin price vs date is plotted using Matplotlib.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/bitcoin-price-tracker.git
   cd bitcoin-price-tracker
