# Momentum Screener

Momentum-based stock screener on the S&P500 using 12–1 momentum.

## 📂 Structure
- `notebooks/Signals.ipynb` → Daily screener linked to your Google Sheets portfolio.
- `notebooks/Backtest.ipynb` → Backtest & research notebook.
- `requirements.txt` → Python dependencies.
- `.gitignore` → Ignores cache and env files.

## 🚀 Usage

### 1. Setup
Clone the repo:
```bash
git clone https://github.com/YOURNAME/momentum-screener.git
cd momentum-screener
pip install -r requirements.txt
```

Or just open notebooks directly in **Google Colab**.

### 2. Portfolio
Keep your portfolio in a Google Sheet with a tab called **`Portfolio`**:
```
Ticker, Shares, CostBasis
AAPL,120,165.40
MSFT,80,410.00
NVDA,50,420.00
```

### 3. Run Signals
Open `notebooks/Signals.ipynb` in Colab:
- Pulls your portfolio from Google Sheets.
- Shows Top N picks (monthly momentum).
- Applies daily filters (SPY regime, MA200, min price).
- Outputs BUY/SELL/HOLD + target weights + rebalance plan.
- Writes the plan back to your Google Sheet in a **`Signals`** tab.

### 4. Backtesting
Use `notebooks/Backtest.ipynb` to:
- Compare 12–1 momentum vs pure 12m.
- Experiment with number of slots, filters, stops.
- View performance stats (CAGR, Sharpe, drawdowns).
