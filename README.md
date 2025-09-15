# 📈 PSX KMI30 Viewer

This is a **console-based tool** that connects to the PSX Terminal WebSocket and shows **real-time updates** for all KMI30 stocks.  
The data refreshes every few seconds and is displayed in clean tables with colors for quick insights.

## Features
- Real-time **KMI30 stock data** via WebSocket feed  
- **Color rules**:
  - 🟢 Green → stock price up  
  - 🔴 Red → stock price down  
  - 🟡 Yellow / 🟠 Orange → your invested stocks (bad/good)  
  - 🟡 Gold → top 5 overall  
- Tables:
  - Market summary  
  - Top 5 gainers / losers  
  - Sector performance  
  - Your invested stocks (optional)
---

## Requirements
Install Python 3.9+ and the required packages:

```
pip install websocket-client rich requests
````

## Usage

### Run without invested stocks:

python main.py

### Run with invested stocks:

```
python main.py -i HUBC,FFC,TRG
```

* Use `-i` with a comma-separated list of symbols (up to 30).
* If `-i` is not given, the “Invested” table is hidden.

## Notes

* Works only during **PSX trading hours** (9:30 AM – 3:30 PM PKT).
* If you get **rate-limited**, wait a few minutes before restarting.
* Internet connection is required.
* Possibly Per IP rate limiting
