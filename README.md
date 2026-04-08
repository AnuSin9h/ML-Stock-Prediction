# 📊 NIFTY 50 Stock Prediction & Analysis System

A lightweight, portable machine learning system for predicting short-term stock direction in the NIFTY 50 using technical indicators, XGBoost models, and comprehensive backtesting.

**Status:** Ready to deploy ✅
**Last Updated:** April 2026
**Python Version:** 3.9+

---

## 🎯 Key Features

### Stock Direction Prediction
- Analyzes historical OHLCV data from Yahoo Finance
- Generates 20+ technical features (RSI, MACD, moving averages, volatility)
- Trains XGBoost classifier for BULLISH vs BEARISH predictions
- Confidence scores for each prediction

### Explainable AI
- SHAP-based feature importance analysis
- Clear explanation of prediction drivers
- Model transparency for investment decisions

### Backtesting & Validation
- Compares moving-average and RSI strategies
- Reports return, Sharpe ratio, max drawdown
- Risk metrics for informed trading

### Portfolio Tools
- Modern Portfolio Theory optimization
- Correlation analysis across stocks
- Sector-wise risk breakdown

---

## 🚀 Quick Start (5 minutes)

### Prerequisites
- **Python 3.9+** ([download](https://www.python.org/downloads/))
- **4GB RAM** (8GB+ recommended)
- **Internet connection**

### Installation

**Windows (PowerShell):**
```powershell
# Navigate to project folder
cd "C:\path\to\nifty50_prediction_system"

# Run setup script
.\run.bat
```

**Mac/Linux (Bash):**
```bash
cd /path/to/nifty50_prediction_system

# Make script executable
chmod +x run.sh

# Run setup script
./run.sh
```

### Access Dashboard
Open: **http://localhost:8501**

---

## 📁 Project Structure

```
├── backend/                    # Core ML pipeline
│   ├── data_ingestion.py      # Fetch stock data
│   ├── feature_engineering.py # Technical indicators
│   ├── models.py              # XGBoost, Random Forest
│   ├── explainability.py      # SHAP analysis
│   ├── backtesting.py         # Strategy testing
│   ├── portfolio_optimization.py
│   ├── regime_detection.py    # Market regimes
│   ├── predictions.py         # Main orchestration
│   └── utils.py
│
├── frontend/                   # Web UI (FastAPI + Bootstrap)
│   ├── web_app.py            # FastAPI app
│   ├── templates/            # HTML templates
│   └── static/               # CSS, JS, assets
│
├── data/              # Data storage
│   ├── external_nifty50/     # Pre-downloaded stock data
│   ├── raw/
│   └── processed/
│
├── tests/            # Unit & integration tests
├── requirements.txt  # Dependencies
├── INSTALL.md       # Detailed setup guide
├── QUICKSTART.md    # Usage examples
└── README.md        # This file
```

---

## 💻 Usage Examples

### 1. Get Stock Prediction via Python

```python
from backend.predictions import PredictionService

service = PredictionService()
result = service.predict_stock('RELIANCE.NS')

# Access prediction
decision = result['predictions']['decision']  # 'BULLISH' or 'BEARISH'
confidence = result['predictions']['confidence']  # 0.0-1.0

# Get technical indicators
rsi = result['technical_indicators']['rsi_14']
macd = result['technical_indicators']['macd']

# Get backtesting results
backtest = result['backtest_results']
print(f"Return: {backtest['ma_strategy']['return']:.2f}%")
print(f"Sharpe: {backtest['ma_strategy']['sharpe_ratio']:.2f}")
```

### 2. Web Dashboard

1. Navigate to http://localhost:8501
2. Select a stock from the NIFTY 50 list
3. Click **Analyze**
4. View predictions, charts, and metrics

### 3. Portfolio Analysis

```python
tickers = ['RELIANCE.NS', 'TCS.NS', 'INFY.NS', 'HDFC.NS']
portfolio = service.analyze_portfolio(tickers)

optimal = portfolio['optimizations']['max_sharpe']
print(f"Expected Return: {optimal['return']:.2f}%")
```

---

## 🔧 Configuration

Create a `.env` file for custom settings (optional):

```bash
ML_USE_GPU=auto           # auto, 1/true, 0/false
ML_RANDOM_SEED=42
DATA_LOOKBACK_DAYS=365
API_PORT=8501
```

---

## 📦 Dependencies

**Production (24 packages):**
- Data: pandas, numpy, scipy
- Web: FastAPI, Uvicorn
- ML: scikit-learn, XGBoost, SHAP
- Fetching: yfinance, requests

Installation handled automatically by `run.bat` or `run.sh`.

---

## 🧪 Running Tests

```bash
pip install -r requirements-dev.txt
pytest
```

---

## 🚨 Troubleshooting

| Issue | Solution |
|-------|----------|
| "Python not found" | Install Python 3.9+ and add to PATH |
| "Port 8501 in use" | Use different port: `--port 8502` |
| "ModuleNotFoundError" | Activate virtual environment |

See [INSTALL.md](INSTALL.md) for detailed help.

---

## 📚 Documentation

- **[INSTALL.md](INSTALL.md)** - Complete installation guide
- **[QUICKSTART.md](QUICKSTART.md)** - Code examples
- **[DISTRIBUTION.md](DISTRIBUTION.md)** - Sharing & deployment
- **[ARCHITECTURE.md](ARCHITECTURE.md)** - System design

---

## ⚠️ Disclaimer

This system is for **educational and research purposes only**. It should not be used as the sole basis for investment decisions. Always consult with financial advisors before trading.

---

## 📄 License

See [LICENSE](LICENSE)

---

**Ready to analyze NIFTY 50 stocks? Start with `./run.bat` (Windows) or `./run.sh` (Mac/Linux)! 🚀**
- ML: `tensorflow`, `xgboost`, `scikit-learn`
- Explainability: `shap`, `lime`
- Frontend: `streamlit`, `plotly`
- Utilities: `scipy`, `joblib`, etc.

### 2. **Run the Application**

**Option A: Run FastAPI Dashboard (Recommended)**
```bash
python -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8501
```

The dashboard will open at: `http://localhost:8501`

Upload + Train accepts: CSV, TSV, TXT, JSON, XLSX, Parquet, Feather.
Data source priority: ML/dataset -> nifty50/NIFTY 50 -> Yahoo Finance fallback.

**Option B: Run Backend Modules Directly**

Test data ingestion:
```bash
python backend/data_ingestion.py
```

Test feature engineering:
```bash
python backend/feature_engineering.py
```

Test models training:
```bash
python backend/models.py
```

Full prediction pipeline:
```bash
python backend/predictions.py
```

## 📦 Prepare for Sharing

Before publishing this repository, run the share-prep script to remove generated artifacts:

```powershell
./scripts/prepare_share.ps1
```

```bash
bash ./scripts/prepare_share.sh
```

Then follow the full checklist in `docs/SHARING_CHECKLIST.md`.

## 📊 How to Use

### **1. Stock Price Prediction**

```python
from backend.predictions import PredictionService

# Initialize service
service = PredictionService()

# Get prediction for RELIANCE stock
result = service.predict_stock('RELIANCE.NS')

# Output includes:
# - Bullish/Bearish decision
# - Confidence (0-1)
# - Top 10 driving factors (SHAP)
# - Technical indicators
# - Market regime
# - Risk metrics
# - Backtesting results
```

**Example Output:**
```
Prediction: BULLISH
Confidence: 75%
Top Drivers:
  1. RSI → Increases bullish (0.1234)
  2. MACD → Increases bullish (0.0956)
  3. Sentiment → Increases bullish (0.0845)
Risk: Moderate (Volatility: 1.85%)
Regime: Bull Market
Sharpe Ratio: 1.45
```

### **2. Optional Portfolio Demo**

```python
from backend.predictions import PredictionService

service = PredictionService()

# Optional backend demo for exploring allocations
tickers = ['RELIANCE.NS', 'TCS.NS', 'INFY.NS', 'HDFC.NS', 'ICICIBANK.NS']
portfolio = service.analyze_portfolio(tickers)

# Output:
# Recommended allocation (%)
# - RELIANCE: 25%
# - TCS:      20%
# - INFY:     18%
# - HDFC:     20%
# - ICICIBANK: 17%
# Expected Return: 12.5%
# Expected Risk: 8.3%
# Sharpe Ratio: 1.31
```

### **3. Backtesting a Strategy**

```python
from backend.data_ingestion import DataIngestion
from backend.backtesting import BacktestEngine

# Load data
ingestion = DataIngestion(lookback_days=365)
data = ingestion.process_stock_data('RELIANCE.NS')

# Backtest strategy
backtest = BacktestEngine(initial_capital=100000)
signals, _ = backtest.simple_ma_strategy(data['close'])
results = backtest.backtest_strategy(data['close'], signals)

# Output:
# Return: 18.5%
# Sharpe Ratio: 1.23
# Max Drawdown: -12.3%
# Trades: 28
```

### **4. Feature Explanation**

```python
from backend.explainability import ModelExplainer
from backend.models import XGBoostPredictor

# Train model
model = XGBoostPredictor()
model.train(X_train, y_train, X_test, y_test)

# Create explainer
explainer = ModelExplainer(model, X_train, feature_names=feature_cols)
explainer.create_explainer('xgboost')

# Get explanation for a prediction
explanation = explainer.explain_prediction(X_test, index=0)
print(explainer.explain_prediction_text(X_test, index=0))

# Output:
# ===== STOCK PREDICTION EXPLANATION =====
# Decision: BULLISH
# Confidence: 78%
#
# KEY DRIVERS:
# 1. RSI_14 (Increases prediction by 0.0789)
# 2. MACD_HISTOGRAM (Increases prediction by 0.0654)
# 3. Sentiment (Increases prediction by 0.0523)
# ...
```

## 🧠 Models & Algorithms

### **Deep Learning: LSTM**
- **Purpose**: Capture temporal patterns in stock prices
- **Architecture**: 2-layer LSTM (128 → 64 units) + Dense layers
- **Input**: 60-day sequences
- **Output**: Probability of price increase in 3 days

### **XGBoost Prediction**
- **Purpose**: Main classifier for bullish vs bearish direction
- **Features**: Technical indicators, momentum, volatility, and lagged values
- **Output**: Bullish probability (0-1)

### **Explainability: SHAP**
- **TreeExplainer** for XGBoost
- Shows **marginal contribution** of each feature
- Ranks features by **absolute impact**

### **Optional Portfolio Module**
- **Solver**: Sequential Least Squares Programming (SLSQP)
- **Objectives**: Maximize Sharpe Ratio or Minimize Volatility
- **Status**: Kept as an extra backend module, not part of the main dashboard flow

### **Regime Detection**
- **K-Means Clustering** on returns + volatility
- **HMM** for state transitions (optional)
- **Outputs**: Bull (high return), Bear (low return), Sideways

## 📈 Feature Engineering

**50+ Features Across Categories:**

| Category | Features |
|----------|----------|
| **Technical** | RSI, MACD, Bollinger Bands, ATR, OBV (50 total) |
| **Momentum** | Returns (1d, 5d, 20d), Volatility (20d, 60d) |
| **Moving Avg** | SMA (5,10,20,50), EMA (12,26) |
| **Volume** | Volume ratio, OBV, Volume SMA |
| **Price Action** | High/Low ratio, Price range, Position in bands |
| **Sentiment** | News sentiment (-1 to +1 normalized) |
| **Macro** | Interest rate, Inflation, USD-INR, VIX proxy |
| **Lagged** | Prices & returns lagged (1,5,10,20 days) |

## ⚙️ Configuration

Edit `frontend/config.py` to adjust:
```python
LOOKBACK_DAYS = 365              # Historical data window
SEQUENCE_LENGTH = 60             # LSTM input length
CONFIDENCE_THRESHOLD = 0.55      # Min confidence to trade
INITIAL_CAPITAL = 100000         # Backtesting starting amount
RISK_FREE_RATE = 0.05            # Annual risk-free rate
```

## 🧪 Testing

```bash
# Test individual modules
python backend/data_ingestion.py
python backend/feature_engineering.py
python backend/models.py
python backend/explainability.py
python backend/backtesting.py
python backend/portfolio_optimization.py
python backend/regime_detection.py

# Run full pipeline
python backend/predictions.py
```

## 📊 API Endpoints (Optional FastAPI)

To build a REST API (optional):

```bash
pip install fastapi uvicorn
```

Then create `backend/api.py`:
```python
from fastapi import FastAPI
from predictions import PredictionService

app = FastAPI()
service = PredictionService()

@app.get("/predict/{ticker}")
def predict(ticker: str):
    return service.predict_stock(ticker)

@app.post("/portfolio")
def optimize_portfolio(tickers: list):
    return service.analyze_portfolio(tickers)
```

Run: `uvicorn api:app --reload`

## 🐳 Docker Deployment

**Dockerfile:**
```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8501

CMD ["streamlit", "run", "frontend/app.py"]
```

**Build & Run:**
```bash
docker build -t nifty50-predictor .
docker run -p 8501:8501 nifty50-predictor
```

## ⚠️ Important Disclaimers

1. **NOT Financial Advice**: This tool is for educational and research purposes only
2. **Past ≠ Future**: Historical backtests don't guarantee future performance
3. **Market Risk**: Stock markets are volatile; always use risk management
4. **Use Professional Advice**: Consult licensed financial advisors before trading
5. **Data Quality**: Predictions depend on data quality and market conditions

## 🔧 Troubleshooting

**Issue: ImportError for tensorflow**
```bash
pip install tensorflow --upgrade
```

**Issue: No data fetched (API rate limit)**
- Yahoo Finance has rate limits
- Wait a few minutes and retry
- Or download data manually and place in `data/raw/`

**Issue: Memory error during training**
- Reduce `LOOKBACK_DAYS` in config
- Use smaller batch sizes
- Run on GPU (requires CUDA)

**Issue: Dashboard not loading**
```bash
python -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8501 --reload
```

## 📚 References

- [YahooFinance Docs](https://yfinance.readthedocs.io/)
- [TensorFlow/Keras](https://tensorflow.org/)
- [XGBoost](https://xgboost.readthedocs.io/)
- [SHAP](https://shap.readthedocs.io/)
- [Streamlit](https://streamlit.io/)
- [Modern Portfolio Theory - Markowitz](https://en.wikipedia.org/wiki/Modern_portfolio_theory)

## 📝 License

This project is provided as-is for Educational and Research purposes.

## ✉️ Contact

For issues, questions, or improvements, please create an issue in the repository.

---

**⭐ Built with**: Python, FastAPI, TensorFlow, XGBoost, SHAP, Bootstrap, Plotly

**🚀 Last Updated**: April 2026
