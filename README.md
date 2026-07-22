# Stock Screening and Prediction Platform

A full-stack investment analysis platform that helps users screen, compare, and forecast stocks using an "Inverted Pyramid" approach, starting from broad market screening and narrowing down to detailed per-company analysis. Built by a team of five for UNSW SENG3011.

## Demo
[![Demo](https://img.youtube.com/vi/xpmHcQKwBno/maxresdefault.jpg)](https://youtu.be/xpmHcQKwBno)
## Features

- **Stock screener**: filter and rank S&P companies by sector, fundamentals, and custom scoring, powered by a ranking engine and score-based comparison tables
- **Price prediction**: XGBoost model trained on TA-Lib technical indicators (full indicator function set as features) across daily/hourly/minute resolutions, for stocks and major crypto pairs
- **Valuation**: DCF fair-value estimates with enhanced valuation charts, P/E comparisons against sector averages, and historical performance / free-cash-flow charts
- **ESG & sentiment**: per-company ESG indicators and news sentiment analysis
- **Investment guidance**: goal- and risk-profile-based suggestions 
- **Dashboards**: candlestick charts, spider charts, ranked company tables, and company detail pages
- **Auth**: user registration/login with hashed passwords

## Architecture

```
frontend/    React (Vite + Tailwind), Cypress e2e + Jest component tests
src/         Flask API
  app.py             routes: auth, screener, prediction, valuation, sentiment
  price_pred.py      XGBoost price forecasting
  screener_scoring.py, ranking_engine.py   screening logic
  dcf_valuation.py, fundamentals*.py       valuation & fundamentals
  esg.py, sentiment*.py                    ESG and sentiment
  data_layer/        SQLite cache + data access over remote sources
tests/       pytest suite (run in CI via GitHub Actions)
```

Data sources: Alpaca (prices), Financial Modeling Prep (fundamentals), yfinance. User data lives in PostgreSQL on AWS RDS; market data is cached in tiers (in-memory, SQLite) to limit API calls.

## Setup

Backend (Linux/WSL — TA-Lib requires a C build):

```bash
python -m venv venv && source venv/bin/activate
# install the TA-Lib C library first (see https://github.com/ta-lib/ta-lib), then:
pip install -r requirement.txt

export ALPACA_PUBLIC_KEY='...'
export ALPACA_SECRET_KEY='...'
export FMP_API_KEY='...'      # https://site.financialmodelingprep.com/

cd src
flask run
```

Frontend:

```bash
cd frontend
npm install
npm run build    # served by Flask from frontend/dist
```

Note: full functionality requires the team's AWS RDS instance to be active; API keys from Alpaca and FMP are free-tier.

## Testing

```bash
pytest tests/                 # backend
cd frontend && npx cypress run  # e2e
```
