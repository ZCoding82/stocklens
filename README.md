# StockLens 📈

**AI‑powered stock analysis, screener, and backtesting platform**

A full‑stack project designed to showcase modern **data engineering, ML, backend API design, and frontend visualization** skills. StockLens fetches market data, runs **technical + ML signals**, provides a **portfolio simulator & backtester**, and renders a sleek **React/Tailwind** UI.

---

## 🚀 Highlights (What reviewers will notice)

* **Live quotes + historical candles** via pluggable data providers (e.g., Alpha Vantage, Polygon, Finnhub; or cached parquet files for demos)
* **Technical indicators**: SMA/EMA, RSI, MACD, Bollinger Bands, ATR, Stochastic
* **AI/ML scoring**: gradient boosting short‑term momentum classifier with SHAP‑style feature attributions (optional)
* **Screener** with composable filters (price, volatility, volume, trend, indicator crossovers)
* **Backtester**: vectorized engine with slippage, fees, and position sizing policies (fixed‑fractional, Kelly‑approx, risk parity)
* **Portfolio simulator**: DCA strategies, rebalance rules, risk metrics (CAGR, Sharpe, max drawdown, ulcer index)
* **Alerting**: email/webhook alerts for indicator events

> **Recruiter‑friendly**: clean code, tests, docs, Docker, CI, and one‑click deploy to Render.

---

## 🧱 Architecture

```
StockLens/
├─ backend/ (FastAPI + Python)
│  ├─ app/
│  │  ├─ main.py              # API bootstrap, routers include
│  │  ├─ config.py            # Settings & env handling (pydantic)
│  │  ├─ deps.py              # DI, rate‑limit, auth
│  │  ├─ routers/
│  │  │  ├─ quotes.py         # /api/quotes, /api/candles
│  │  │  ├─ indicators.py     # /api/indicators/*
│  │  │  ├─ screener.py       # /api/screener
│  │  │  ├─ portfolio.py      # /api/portfolio/*
│  │  │  ├─ backtest.py       # /api/backtest
│  │  │  └─ alerts.py         # /api/alerts
│  │  ├─ services/
│  │  │  ├─ data_providers.py # AlphaVantageProvider, PolygonProvider, FileProvider
│  │  │  ├─ indicators.py     # sma, ema, rsi, macd, bbands, atr, stoch
│  │  │  ├─ screener.py       # filter registry & engine
│  │  │  ├─ backtester.py     # vectorized backtest core
│  │  │  ├─ portfolio.py      # simulator, metrics
│  │  │  └─ ml.py             # features, model, predict, explain
│  │  ├─ db/
│  │  │  ├─ models.py         # SQLAlchemy ORM
│  │  │  ├─ schema.sql        # DDL (for quick start)
│  │  │  └─ seed.py           # sample tickers/watchlists
│  │  ├─ utils/
│  │  │  ├─ caching.py        # Redis/TTL cache
│  │  │  ├─ time.py
│  │  │  └─ logging.py
│  │  └─ tests/
│  │     ├─ test_indicators.py
│  │     ├─ test_backtester.py
│  │     └─ test_api.py
│  ├─ Dockerfile
│  └─ requirements.txt
├─ frontend/ (React + Vite + Tailwind + shadcn/ui)
│  ├─ src/
│  │  ├─ pages/ (Dashboard, Stock, Screener, Backtest, Portfolio, Alerts)
│  │  ├─ components/ (Chart, TickerSearch, ScreenerForm, MetricCard, EquityCurve)
│  │  ├─ lib/api.ts           # API client (axios)
│  │  └─ main.tsx
│  ├─ index.html
│  ├─ package.json
│  └─ Dockerfile
├─ docker-compose.yml
├─ .env.example
├─ README.md (this file)
└─ render.yaml (one‑click deploy)
```

---

## 🔐 Environment & Config

Create `.env` from the example:

```
# Backend
APP_ENV=dev
SECRET_KEY=change-me
DATABASE_URL=postgresql+psycopg2://postgres:postgres@db:5432/stocklens
REDIS_URL=redis://redis:6379/0
PROVIDER=alpha_vantage
ALPHAVANTAGE_API_KEY=your_key
POLYGON_API_KEY=
FINNHUB_API_KEY=
CORS_ORIGINS=http://localhost:5173

# Alerts
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
ALERT_FROM=no-reply@stocklens.local
```

---

## 🚀 Quick Start

### Development

```bash
# Clone the repository
git clone https://github.com/ZCoding82/stocklens.git
cd stocklens

# Copy environment file
cp .env.example .env
# Edit .env with your API keys

# Start with Docker Compose
docker-compose up -d

# Or run locally:
# Backend
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

### Production Deploy

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/ZCoding82/stocklens)

---

## 📊 Features

### Technical Analysis
- **20+ Technical Indicators**: Moving averages, momentum oscillators, volatility bands
- **Custom Timeframes**: 1min to 1day candles
- **Multi-asset Support**: Stocks, ETFs, crypto (depending on data provider)

### AI/ML Scoring
- **Momentum Prediction**: Short-term price direction classifier
- **Feature Engineering**: Technical indicators + market microstructure
- **Model Explainability**: SHAP values for feature importance

### Portfolio Management
- **Backtesting Engine**: Vectorized performance with realistic costs
- **Risk Metrics**: Sharpe ratio, max drawdown, volatility, beta
- **Position Sizing**: Fixed, percentage, Kelly criterion, risk parity

### Real-time Alerts
- **Indicator Triggers**: RSI oversold, MACD crossover, breakouts
- **Price Alerts**: Support/resistance levels, percentage moves
- **Delivery Options**: Email, webhook, in-app notifications

---

## 🛠️ Technology Stack

**Backend**
- FastAPI (Python 3.11+)
- SQLAlchemy + PostgreSQL
- Redis (caching)
- Pandas + NumPy (data processing)
- Scikit-learn (ML)
- Celery (background tasks)

**Frontend**
- React 18 + TypeScript
- Vite (build tool)
- Tailwind CSS + shadcn/ui
- TanStack Query (data fetching)
- Recharts (visualization)
- Zustand (state management)

**Infrastructure**
- Docker + Docker Compose
- GitHub Actions (CI/CD)
- Render.com (deployment)

---

## 📈 API Examples

### Get Stock Quote
```bash
curl "http://localhost:8000/api/quotes/AAPL"
```

### Technical Indicators
```bash
curl "http://localhost:8000/api/indicators/rsi/AAPL?period=14"
```

### Screen Stocks
```bash
curl -X POST "http://localhost:8000/api/screener" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": [
      {"field": "rsi", "operator": "<", "value": 30},
      {"field": "volume", "operator": ">", "value": 1000000}
    ]
  }'
```

---

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test

# E2E tests
npx playwright test
```

---

## 📝 License

MIT License - see [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

---

**Built with ❤️ for the financial technology community**backend
