# Zenith Markets

**Algorithmic Cryptocurrency Trading System with Reinforcement Learning**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.0-092E20?style=flat-square&logo=django&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.6+-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-5.3+-37814A?style=flat-square&logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-5.0+-DC382D?style=flat-square&logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-Proprietary-red?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active%20Development-blue?style=flat-square)

*This is a portfolio showcase repository. The full source code and development history are maintained in a private repository. For access inquiries, contact the author.*

---

## Overview

Zenith Markets is an end-to-end algorithmic trading platform for cryptocurrency markets that fuses traditional technical analysis with deep reinforcement learning to generate, execute, and manage trading signals autonomously. The system operates across multiple timeframes (1m to 1d) and multiple cryptocurrency pairs, applying a hybrid decision engine where ~61% of signal weight is derived from algorithmic indicators and ~39% from a continuously retrained PPO (Proximal Policy Optimization) agent.

Built to address the challenge of combining deterministic rule-based strategies with adaptive machine learning in volatile crypto markets, the platform provides institutional-grade risk management, including per-timeframe position limits, dynamic leverage scaling (2x-5x based on confidence), trailing stops, volatility filters, and automatic signal timeout enforcement. All configuration is exposed through a Django Admin interface styled with the Unfold theme, enabling real-time parameter tuning without code changes.

The system also features a Bayesian hyperparameter optimization (HPO) engine powered by Optuna, enabling walk-forward backtesting and automated parameter tuning with multi-objective scoring (Sharpe ratio, profit factor, win rate, drawdown). A real-time dashboard built with HTMX, Chart.js, and Alpine.js provides live portfolio metrics, market charts with technical overlays, RL convergence tracking, and system health monitoring -- all without full page reloads.

---

## Key Features

### Signal Generation and Fusion Engine
- Hybrid algorithmic + reinforcement learning signal fusion with dynamic weight adjustment
- Six technical indicators: Ichimoku Cloud, MACD, RSI, ADX, Bollinger Bands, ATR
- Dynamic RL weight recalibration based on rolling 50-signal prediction accuracy (range: 0.20-0.50)
- Configurable minimum confidence thresholds per signal source

### Reinforcement Learning Pipeline
- PPO agent (Stable-Baselines3) with custom Gymnasium trading environment
- 21-feature normalized observation space (OHLCV + all technical indicators)
- Continuous retraining triggered by trade count, time interval, or performance degradation
- 170+ model checkpoints with TensorBoard integration for training metrics
- Versioned model persistence with automatic latest-model symlink

### Risk Management Engine
- Per-timeframe position limits and capital allocation (1m through 1d)
- Dynamic leverage calculation (2x-5x) with confidence-based interpolation
- Stop-loss adjustment proportional to sqrt(leverage) for consistent dollar risk
- ATR-based volatility filtering with configurable extreme-volatility rejection
- Trailing stop activation at 60% of take-profit target
- Automatic signal timeout (2h to 48h) scaled by timeframe
- Maximum daily loss circuit breaker

### Hyperparameter Optimization (HPO)
- Optuna-powered Bayesian optimization with TPE sampler
- Multi-objective scoring: Sharpe ratio, profit factor, win rate, total return, max drawdown
- Walk-forward validation with configurable train/test split
- One-click parameter application from the admin dashboard

### Real-Time Dashboard
- HTMX-powered live metrics (capital, P&L, win rate, active signals) with 10-second refresh
- Chart.js market charts with SMA, EMA, and Bollinger Band overlays
- RL agent convergence visualization across training sessions
- System health monitoring (Redis, Celery, Binance API, RL model status)
- Manual signal generation, model retraining, and system reset controls

### Market Data Pipeline
- CCXT-based multi-timeframe OHLCV ingestion from Binance (public API, no keys required)
- Automated indicator calculation and storage on every candle close
- Celery Beat scheduling with crontab-aligned fetch intervals per timeframe

---

## Tech Stack

| Category | Technology | Version |
|---|---|---|
| **Backend Framework** | Django | 5.0 |
| **ML / RL** | PyTorch + Stable-Baselines3 | 2.6+ / 2.2+ |
| **RL Environment** | Gymnasium | 0.29+ |
| **HPO** | Optuna | 3.5+ |
| **Technical Analysis** | pandas-ta | 0.3.14+ |
| **Market Data** | CCXT (Binance) | 4.1+ |
| **Task Queue** | Celery + Redis | 5.3+ / 5.0+ |
| **Scheduler** | django-celery-beat | 2.5+ |
| **WebSockets** | Django Channels + Daphne | 4.0+ |
| **Admin UI** | Django Unfold | 0.16+ |
| **Frontend** | HTMX + Chart.js + Alpine.js + Bootstrap 5 | 1.9 / 4.4 / 3.13 / 5.3 |
| **Database** | MySQL 8.0 / SQLite (dev) | 8.0+ |
| **Training Visualization** | TensorBoard | 2.15+ |
| **Data Processing** | pandas + NumPy | 2.1+ / 1.26+ |

---

## Architecture

```
+--------------------+       +-------------------------+       +------------------+
|                    |       |                         |       |                  |
|  Real-Time         | HTMX  |   Django Application    | ORM   |   MySQL /        |
|  Dashboard         |<----->|   (Views + API Layer)   |<----->|   SQLite         |
|  (Chart.js/Alpine) |       |                         |       |                  |
|                    |       +----------+--------------+       +------------------+
+--------------------+                  |
                                        |  Celery Tasks
                              +---------+---------+
                              |                   |
                    +---------v------+   +--------v---------+
                    |                |   |                  |
                    | Signal Fusion  |   | Market Data      |
                    | Engine         |   | Pipeline (CCXT)  |
                    |                |   |                  |
                    +---+-------+---+   +------------------+
                        |       |
              +---------v--+ +--v-----------+
              |            | |              |
              | Algorithmic| | RL Agent     |
              | Indicators | | (PPO Model)  |
              | (6 TA)     | | + Gymnasium  |
              |            | | Environment  |
              +-----------++ +---------+----+
                           |           |
                           v           v
                    +------+-----+  +--+-----------+
                    |            |  |              |
                    | Risk       |  | HPO Engine   |
                    | Management |  | (Optuna)     |
                    |            |  |              |
                    +------------+  +--------------+
```

**Design Patterns:**
- **Service Layer** -- `SignalFusionEngine`, `RiskManager`, `TechnicalIndicators` encapsulate business logic independent of Django models
- **Strategy Pattern** -- Indicator calculation and signal generation are composable and independently configurable
- **Observer Pattern** -- Celery Beat acts as a scheduler that triggers tasks on market events (candle closes)
- **Repository Pattern** -- Django ORM provides data access; model methods encapsulate domain operations (`close_signal`, `update_after_trade`)
- **Configuration-Driven Architecture** -- All trading parameters are database-backed and editable at runtime through Django Admin

---

## Project Structure

```
zenith-markets/
|-- zenith_markets/           # Django project configuration
|   |-- settings.py           # App config, Celery, Channels, Unfold theme
|   |-- celery.py             # 10 scheduled tasks (market fetch, signals, RL)
|   |-- urls.py               # Root URL routing
|   |-- asgi.py / wsgi.py     # Server entry points
|
|-- core/                     # Account management and system configuration
|   |-- models.py             # TradingAccount, BotConfiguration, AdvancedConfiguration
|   |-- management/commands/  # init_data command for bootstrapping
|
|-- trading/                  # Technical analysis engine
|   |-- indicators.py         # Ichimoku, MACD, RSI, ATR, ADX, Bollinger Bands
|   |-- risk_management.py    # Position sizing, leverage, volatility filters
|   |-- models.py             # IndicatorConfiguration, MarketData (OHLCV + indicators)
|
|-- rl_agent/                 # Reinforcement learning pipeline
|   |-- agent.py              # PPO model training, saving, inference
|   |-- environment.py        # Custom Gymnasium env (21-feature observation space)
|   |-- models.py             # RLTrainingSession, RLRetrainingSchedule
|   |-- tasks.py              # Celery task for automated retraining
|
|-- signals/                  # Signal generation and lifecycle management
|   |-- generator.py          # SignalFusionEngine (algo + RL fusion, dynamic weights)
|   |-- models.py             # TradingSignal (full lifecycle: PENDING -> ACTIVE -> CLOSED)
|   |-- tasks.py              # Signal generation, monitoring, trailing stops, timeouts
|
|-- market_data/              # Exchange data ingestion
|   |-- tasks.py              # CCXT-based OHLCV fetcher with indicator calculation
|   |-- management/commands/  # Manual data sync and bulk fetch commands
|
|-- optimization/             # Hyperparameter optimization
|   |-- hpo_engine.py         # Optuna-based optimizer with TPE sampler
|   |-- backtest_engine.py    # Walk-forward backtesting simulator
|   |-- models.py             # OptimizationRun, OptimizationTrial
|
|-- dashboard/                # Real-time monitoring interface
|   |-- views.py              # 15 API endpoints (metrics, signals, market data, HPO)
|   |-- api_views.py          # Chart.js data endpoints (P&L timeline, win rates)
|   |-- urls.py               # REST API routing
|
|-- monitoring/               # Performance logging
|   |-- tasks.py              # Hourly performance metrics logging
|
|-- templates/dashboard/      # Frontend templates
|   |-- index.html            # Main dashboard (Bootstrap 5, HTMX, Chart.js, Alpine.js)
|   |-- components/           # Partial templates for HTMX swap targets
|
|-- models/                   # RL model artifacts
|   |-- rl_agent_latest.zip   # Current production model
|   |-- rl_agent_v*.zip       # 170+ versioned checkpoints
|   |-- tensorboard/          # Training metrics (167 PPO runs)
|
|-- analysis/                 # Backtesting and analysis scripts
|-- scripts/                  # Operational scripts (monitoring, config application)
|-- docs/                     # Technical documentation and optimization reports
```

---

## Database Models

**12 models across 6 modules:**

| Module | Model | Purpose |
|---|---|---|
| **core** | `Cryptocurrency` | Trading pair definitions (BTC/USDT, ETH/USDT, SOL/USDT, FIL/USDT) |
| **core** | `Timeframe` | Supported intervals (1m, 5m, 30m, 1h, 1d) |
| **core** | `TradingAccount` | Capital tracking, P&L, win rate, drawdown, daily reset |
| **core** | `BotConfiguration` | Signal weights, risk parameters, leverage settings (M2M to Crypto/TF) |
| **core** | `AdvancedConfiguration` | Per-timeframe limits, volatility thresholds, capital buffers |
| **trading** | `IndicatorConfiguration` | Tunable periods for all 6 technical indicators |
| **trading** | `MarketData` | OHLCV candles + 20 computed indicator columns (indexed, unique_together) |
| **signals** | `TradingSignal` | Full signal lifecycle with 30+ fields (entry, SL, TP, P&L, confidence) |
| **rl_agent** | `RLTrainingSession` | Training history with metrics (reward, loss, convergence, duration) |
| **rl_agent** | `RLRetrainingSchedule` | Adaptive retraining triggers (trade count, time, win rate, loss streak) |
| **optimization** | `OptimizationRun` | HPO run metadata (trials, best score, Sharpe, params, applied status) |
| **optimization** | `OptimizationTrial` | Individual trial results (params, score, P&L, trade stats) |

**Key Relationships:**
- `MarketData` -> `Cryptocurrency` + `Timeframe` (FK, composite unique constraint)
- `TradingSignal` -> `Cryptocurrency` + `Timeframe` (FK, multiple indexes)
- `BotConfiguration` <-> `Cryptocurrency` + `Timeframe` (M2M)
- `OptimizationTrial` -> `OptimizationRun` (FK cascade)
- `RLRetrainingSchedule` -> `RLTrainingSession` (FK nullable)

---

## API Endpoints

### Dashboard and Metrics
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Main real-time dashboard |
| GET | `/api/metrics/` | Account metrics (capital, P&L, win rate) -- supports HTMX |
| GET | `/api/signals/` | Recent trading signals with tab counts -- supports HTMX |
| GET | `/api/status/` | System health (Redis, Celery, Binance, RL) -- supports HTMX |
| GET | `/api/rl-stats/` | RL training session history and current stats |

### Market Data
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/market/<symbol>/<timeframe>/` | OHLCV + indicators for Chart.js rendering |
| GET | `/api/market/latest-prices/` | Latest prices for all active cryptocurrencies |

### Trading Actions
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/trigger-generate-signal/` | Manually generate a trading signal |
| POST | `/api/close-signal/<id>/` | Close an active signal at current market price |
| POST | `/api/trigger-retrain/` | Trigger RL agent retraining via Celery |
| POST | `/api/reset-system/` | Reset all signals and capital (requires confirmation) |

### HPO Management
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/hpo-status/` | Latest optimization run status and results |
| POST | `/api/trigger-hpo/` | Launch new HPO optimization run |
| POST | `/api/apply-hpo-params/` | Apply best parameters from completed optimization |

---

## Key Modules

### core -- System Configuration
Central configuration hub with runtime-editable trading parameters. `BotConfiguration` controls signal fusion weights and risk limits. `AdvancedConfiguration` provides granular per-timeframe position limits, volatility thresholds, and capital allocation rules. Configuration changes broadcast to Celery workers for immediate effect.

### trading -- Technical Analysis Engine
Implements six indicator families from scratch using pandas: Ichimoku Cloud (tenkan/kijun/senkou/chikou), MACD with crossover detection, RSI with overbought/oversold zones, ADX with directional indicators, Bollinger Bands with band-position signals, and ATR for volatility measurement. The `AlgorithmicSignalGenerator` scores each indicator (weighted 15-25%) to produce directional signals with confidence percentages. The `RiskManager` handles position sizing, leverage calculation, stop-loss adjustment, volatility filtering, and correlation limits.

### rl_agent -- Reinforcement Learning Pipeline
Custom Gymnasium environment simulating a trading account with OHLCV + indicator observations. The PPO agent (MlpPolicy) trains on historical market data with a reward function that penalizes large losses and rewards profitable trades. Models are persisted as `.zip` files with automatic versioning and latest-model symlinks. Training is triggered by Celery on schedule or performance degradation.

### signals -- Signal Fusion and Lifecycle
The `SignalFusionEngine` is the core decision-making component. It fetches market data, computes indicators, generates both algorithmic and RL predictions, applies dynamic weight fusion, validates against risk rules, calculates position sizes, and creates fully-specified `TradingSignal` records. Signals follow a complete lifecycle: PENDING -> ACTIVE -> CLOSED_WIN/CLOSED_LOSS/CANCELLED, with trailing stop, timeout, and manual close support.

### optimization -- Hyperparameter Optimization
Optuna-based HPO engine that explores parameter spaces for risk management, signal fusion weights, confidence thresholds, and indicator periods. Uses TPE (Tree-structured Parzen Estimator) sampling with a multi-criteria objective function weighting profit factor, Sharpe ratio, win rate, total return, and drawdown.

### dashboard -- Real-Time Monitoring
Single-page application using HTMX for partial page updates, Chart.js for market and RL visualization, and Alpine.js for reactive UI state. Provides comprehensive operational control: signal generation, model retraining, HPO execution, and system reset -- all without leaving the dashboard.

---

## Screenshots

| View | Description |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | Main dashboard with live capital metrics, P&L, and win rate |
| ![Market Chart](screenshots/market-chart.png) | Interactive market chart with SMA, EMA, and Bollinger Band overlays |
| ![Signals Table](screenshots/signals-table.png) | Trading signals table with status, P&L, and confidence indicators |
| ![RL Convergence](screenshots/rl-convergence.png) | RL agent training convergence chart across sessions |
| ![Admin Panel](screenshots/admin-panel.png) | Django Unfold admin with custom dark/green Zenith theme |
| ![System Status](screenshots/system-status.png) | Real-time system health monitoring sidebar |

*Screenshots to be added.*

---

## Development Stats

| Metric | Value |
|---|---|
| **Total Python Source Files** | 90 |
| **Lines of Python Code** | ~13,800 |
| **Django Apps** | 8 (core, trading, rl_agent, market_data, signals, dashboard, optimization, monitoring) |
| **Database Models** | 12 |
| **API Endpoints** | 15 |
| **HTML Templates** | 5 |
| **Celery Scheduled Tasks** | 10 |
| **RL Model Checkpoints** | 170+ |
| **TensorBoard Training Runs** | 167 |
| **Primary Languages** | Python, JavaScript, HTML/CSS, SQL |

---

## Roadmap

- [x] Hybrid signal fusion engine (algorithmic + RL)
- [x] Six technical indicators with configurable parameters
- [x] Custom Gymnasium environment for RL training
- [x] PPO agent with continuous retraining pipeline
- [x] Per-timeframe risk management and position limits
- [x] Dynamic leverage system (2x-5x)
- [x] Trailing stop loss implementation
- [x] Signal timeout enforcement by timeframe
- [x] Extreme volatility filter
- [x] Dynamic RL weight adjustment based on performance
- [x] Real-time dashboard with HTMX and Chart.js
- [x] Optuna-based hyperparameter optimization
- [x] Celery Beat automated task scheduling
- [x] Django Unfold admin with custom theme
- [ ] Live exchange execution via API integration
- [ ] Ensemble RL models (PPO + A2C + SAC)
- [ ] Telegram notification bot for signal alerts
- [ ] Dockerized deployment with CI/CD pipeline
- [ ] Prometheus + Grafana monitoring stack

---

## License

Proprietary. All rights reserved 2025 Jose Maria Nunez Cabrera.

This repository serves as a portfolio showcase. The source code in the private repository is proprietary. Commercial use, redistribution, or derivative works are not permitted without explicit written consent.

---

## Contact

**Jose Maria Nunez Cabrera**
Technical Lead & Full-Stack Solutions Architect

- Website: [xmacorporation.com](https://xmacorporation.com)
- Email: josemaria@xmacorporation.com
- GitHub: [github.com/chemanc](https://github.com/chemanc)
- LinkedIn: [linkedin.com/in/chemanc](https://linkedin.com/in/chemanc)
- Location: Arequipa, Peru

*Building intelligent trading systems that bridge traditional quantitative analysis with modern reinforcement learning. Looking for a technical partner for your next fintech or AI-driven product? Let's connect.*
