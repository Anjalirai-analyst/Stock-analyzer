# Complete Stock Analyzer

Simple interactive stock price analyzer using Python + yfinance.

Enter a ticker → see current price, daily change, and historical chart with 7 & 30-day moving averages (2023 data).

## Features

- Real-time quote + % change
- Daily price chart + 7-day & 30-day SMA
- Loop interface (type `Q` to quit)
- Basic error handling

## Installation

```bash
git clone https://github.com/YOUR-USERNAME/complete-stock-analyzer.git
cd complete-stock-analyzer

# Recommended: virtual environment
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows

pip install yfinance pandas numpy matplotlib seaborn
USAGE
jupyter notebook "Complete Stock Analyzer.ipynb"

Type any ticker (e.g. MSFT, AAPL, RELIANCE.NS)
Type Q to exit.

##Requirements

Python 3.9+
yfinance
pandas
numpy
matplotlib
seaborn (optional styling)

License
MIT
Made with ❤️ by Anjali Rai
Last updated: 2026
