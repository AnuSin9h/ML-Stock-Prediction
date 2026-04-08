# 🚀 Quick Reference Guide

## Current Run Path (April 2026)

Use the FastAPI web app as the primary interface:

```bash
# Windows
python -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8501

# Mac/Linux
python3 -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8501
```

Open: http://localhost:8501

Supported upload formats in Upload + Train:
- csv
- tsv
- txt
- json
- xlsx
- parquet
- feather

Data source resolution priority used during analysis:
1. ML/dataset
2. nifty50/NIFTY 50
3. Yahoo Finance fallback

---

## 1. Installation (2 minutes)

```bash
# Windows (PowerShell)
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8501

# Mac/Linux (bash)
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8501
```

**Access dashboard**: `http://localhost:8501`

---

## 2. Quick Usage

### Get Stock Prediction

```python
from backend.predictions import PredictionService

service = PredictionService()
result = service.predict_stock('RELIANCE.NS')

# Result fields:
result['predictions']['decision']       # 'BULLISH' or 'BEARISH'
result['predictions']['confidence']     # 0.0 to 1.0
result['technical_indicators']['rsi_14']
result['regime_analysis']['current_regime']
result['backtest_results']
result['risk_metrics']['volatility']
```

### Optimize Portfolio

```python
tickers = ['RELIANCE.NS', 'TCS.NS', 'INFY.NS']
portfolio = service.analyze_portfolio(tickers)

# Access results:
portfolio['optimizations']['max_sharpe']['allocation']
portfolio['optimizations']['max_sharpe']['return']    # Expected return %
portfolio['optimizations']['max_sharpe']['risk']      # Expected volatility %
portfolio['optimizations']['max_sharpe']['sharpe_ratio']
portfolio['correlation_matrix']
```

### Backtest Strategy

```python
from backend.backtesting import BacktestEngine
from backend.data_ingestion import DataIngestion

ingestion = DataIngestion(lookback_days=365)
data = ingestion.process_stock_data('RELIANCE.NS')

backtest = BacktestEngine(initial_capital=100000)
signals, _ = backtest.simple_ma_strategy(data['close'])
results = backtest.backtest_strategy(data['close'], signals)

print(f"Return: {results['total_return']:.2f}%")
print(f"Sharpe: {results['sharpe_ratio']:.2f}")
print(f"Max DD: {results['max_drawdown']:.2f}%")
```

---

## 3. Common Tasks

### Task: Fetch Stock Data

```python
from backend.data_ingestion import DataIngestion

ingestion = DataIngestion(lookback_days=365)
data = ingestion.process_stock_data('RELIANCE.NS')

print(data.columns)      # See all columns
print(data.shape)        # (365, 21) example
print(data[['close', 'sentiment', 'rsi_14']])
```

### Task: Create Features

```python
from backend.feature_engineering import FeatureEngineer

engineer = FeatureEngineer()
features_df = engineer.create_features(raw_data)

print(engineer.get_feature_list())  # See feature categories
print(features_df.head())
```

### Task: Train Models

```python
from backend.models import LSTMPredictor, XGBoostPredictor
from sklearn.preprocessing import StandardScaler

# Prepare data
X_scaled = scaler.fit_transform(X_train)

# LSTM
lstm = LSTMPredictor(sequence_length=60)
lstm.build_model(n_features=X_train.shape[1])
lstm.train(X_train, y_train, X_val, y_val, epochs=20)
predictions = lstm.predict(X_test)

# XGBoost
xgb = XGBoostPredictor()
xgb.train(X_train, y_train, X_val, y_val)
predictions = xgb.predict(X_test)
importance = xgb.get_feature_importance()
```

### Task: Explain Predictions

```python
from backend.explainability import ModelExplainer

explainer = ModelExplainer(model, X_train, feature_names=feature_cols)
explainer.create_explainer('xgboost')

# Single prediction explanation
explanation = explainer.explain_prediction(X_test, index=0)
print(explainer.explain_prediction_text(X_test, index=0))

# Global feature importance
importance = explainer.get_feature_importance_shap(X_test, top_k=10)
```

### Task: Detect Market Regime

```python
from backend.regime_detection import RegimeDetector

detector = RegimeDetector(n_regimes=3)
regimes, features = detector.detect_regimes(price_data)

print(f"Current regime: {detector.get_current_regime()}")
characteristics = detector.get_regime_characteristics(price_data, regimes)
print(characteristics)
```

---

## 4. NIFTY 50 Stocks Available

Top 10 (for quick testing):
```python
'RELIANCE.NS'      # Reliance Industries
'TCS.NS'           # Tata Consultancy Services
'INFY.NS'          # Infosys
'WIPRO.NS'         # Wipro
'HDFC.NS'          # HDFC Bank
'ICICIBANK.NS'     # ICICI Bank
'AXISBANK.NS'      # Axis Bank
'MARUTI.NS'        # Maruti Suzuki
'BAJAJFINSV.NS'    # Bajaj Finserv
'LT.NS'            # Larsen & Toubro
```

Access all:
```python
from backend.data_ingestion import NIFTY50_STOCKS
print(NIFTY50_STOCKS.keys())
```

---

## 5. Configuration Settings

**File**: `frontend/config.py`

Key settings:
```python
LOOKBACK_DAYS = 365              # Historical data window
SEQUENCE_LENGTH = 60             # LSTM input length
TEST_SIZE = 0.2                  # Train/test split ratio
CONFIDENCE_THRESHOLD = 0.55      # Min confidence for trade signals
INITIAL_CAPITAL = 100000         # Backtesting starting amount
TRANSACTION_COST_PCT = 0.001     # 0.1% per transaction
RISK_FREE_RATE = 0.05            # 5% annual risk-free rate
```

---

## 6. File Structure

```
nifty50_prediction_system/
├── backend/
│   ├── data_ingestion.py          ← Fetch data
│   ├── feature_engineering.py     ← Create features (50+)
│   ├── models.py                  ← LSTM & XGBoost
│   ├── explainability.py          ← SHAP explanations
│   ├── backtesting.py             ← Test strategies
│   ├── portfolio_optimization.py  ← MPT allocation
│   ├── regime_detection.py        ← Market regimes
│   ├── predictions.py             ← Main service
│   └── utils.py                   ← Utilities
│
├── frontend/
│   ├── web_app.py                 ← FastAPI app + routes
│   ├── templates/                 ← Jinja UI templates
│   ├── static/                    ← JS/CSS/assets
│   ├── app.py                     ← Streamlit app (optional)
│   └── config.py
│
├── cache/                         ← Data cache
├── logs/                          ← Log files
├── models/trained_models/         ← Saved models
│
└──  README.md, SETUP.md, ARCHITECTURE.md
```

---

## 7. Troubleshooting

| Problem | Solution |
|---------|----------|
| ImportError | `pip install -r requirements.txt` |
| Port 8501 in use | `python -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8502` |
| No data fetched | Wait 5 min (API rate limit) or cache data |
| Slow training | Reduce LOOKBACK_DAYS or use GPU |
| Memory error | Use smaller dataset or batch size |
| ModuleNotFoundError | Run from project root directory |

---

## 8. Performance Tips

**Faster execution:**
```python
# Use cached data
from backend.utils import DataCache
cache = DataCache()
cache.save('RELIANCE', data)
data = cache.load('RELIANCE')

# Parallel predictions
from joblib import Parallel, delayed
results = Parallel(n_jobs=-1)(
    delayed(service.predict_stock)(ticker) for ticker in tickers
)

# GPU for LSTM
os.environ['CUDA_VISIBLE_DEVICES'] = '0'  # Use GPU 0
```

---

## 9. Output Examples

### Prediction Output
```
{
  'ticker': 'RELIANCE.NS',
  'predictions': {
    'bullish_probability': 0.75,
    'confidence': 0.75,
    'decision': 'BULLISH'
  },
  'top_features': {
    'RSI_14': {'shap_value': 0.089, 'impact': 'Increases'},
    'MACD': {'shap_value': 0.065, 'impact': 'Increases'}
  },
  'technical_indicators': {
    'rsi_14': 35.2,
    'current_price': 2450.50,
    'sma_20': 2440.00,
    'sma_50': 2420.00
  },
  'regime_analysis': {
    'current_regime': 'Bull',
    'volatility_regime': 'Low Volatility',
    'volatility': 0.0145
  },
  'backtest_results': {
    'ma_strategy': {'return': 12.5, 'sharpe': 1.23, 'max_drawdown': -8.2}
  },
  'risk_metrics': {
    'volatility_30d': 1.85,
    'risk_level': 'Moderate Risk'
  }
}
```

### Portfolio Output
```
{
  'optimizations': {
    'max_sharpe': {
      'allocation': {
        'RELIANCE.NS': 0.25,
        'TCS.NS': 0.20,
        'INFY.NS': 0.18,
        'HDFC.NS': 0.20,
        'ICICIBANK.NS': 0.17
      },
      'return': 12.5,        # 12.5% expected annual return
      'risk': 8.3,           # 8.3% expected volatility
      'sharpe_ratio': 1.31
    }
  },
  'correlation_matrix': {...}
}
```

---

## 10. Useful Commands

```bash
# Run tests for each module
python backend/data_ingestion.py
python backend/feature_engineering.py
python backend/models.py

# Run full prediction service
python backend/predictions.py

# Start FastAPI dashboard
python -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8501

# Run with auto-reload (development)
python -m uvicorn frontend.web_app:app --reload --host 0.0.0.0 --port 8501

# Docker
docker build -t nifty50 .
docker run -p 8501:8501 nifty50

# View logs
tail -f logs/app.log           # Mac/Linux
Get-Content logs/app.log -Tail 10  # Windows
```

---

## 11. Next Steps

1. **Explore Dashboard** - Try different stocks
2. **Test Backtrading** - Compare strategies
3. **Optimize Portfolio** - Get allocation recommendations
4. **Read Explanations** - Understand predictions
5. **Deploy** - Use Docker/Cloud
6. **Customize** - Add real sentiment API
7. **Monitor** - Track performance over time

---

## 12. API Endpoints (if using FastAPI)

```bash
# Predict stock
GET /predict/RELIANCE.NS

# Get portfolio analysis
POST /portfolio
Body: {"tickers": ["RELIANCE.NS", "TCS.NS", "INFY.NS"]}

# Health check
GET /health
```

---

## 13. Resources

- **Documentation**: See README.md
- **Setup Guide**: See SETUP.md
- **Architecture**: See ARCHITECTURE.md
- **Code Comments**: Read inline comments in backend modules

---

**Need help?** Check the error logs in `logs/app.log`

**Questions?** Review the documentation files or code comments.

**Want to contribute?** Extend the modules!
