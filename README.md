# Lim Zhe Yee

Financial engineer working on market microstructure, volatility modelling and ML for trading.

- BEng Electrical & Electronic Engineering, NTU (2022)
- MSc Financial Engineering, WorldQuant University (2025)
- WorldQuant BRAIN Challenge Gold
- Python, C++, SQL, MATLAB

## Quant Projects

Six end-to-end projects, each with tests. Every backtest reports what survives realistic costs and multiple-testing correction.

| Project | What it does |
| --- | --- |
| [market-data-pipeline](https://github.com/zheyuzy/market-data-pipeline) | Daily OHLCV pipeline (Alpaca API → SQLite) with microstructure features: Corwin-Schultz/Roll spreads, Amihud illiquidity, Kyle lambda |
| [alpha-factor-research](https://github.com/zheyuzy/alpha-factor-research) | Momentum, value and quality factors, validated with purged CV, Deflated Sharpe, PBO and IC decay |
| [time-series-forecasting](https://github.com/zheyuzy/time-series-forecasting) | ARIMA vs LSTM vs Transformer, walk-forward, with Diebold-Mariano tests and cost-aware economic PnL |
| [options-pricing-greeks](https://github.com/zheyuzy/options-pricing-greeks) | Black-Scholes, binomial, Monte Carlo — plus Heston with calibration, SABR and SVI volatility surface |
| [volatility-trading-model](https://github.com/zheyuzy/volatility-trading-model) | GARCH family (GJR/EGARCH, Student-t), HAR-RV forecasts, QLIKE evaluation, implied-vs-realized signal |
| [portfolio-optimisation](https://github.com/zheyuzy/portfolio-optimisation) | Mean-variance, Black-Litterman, risk parity and HRP, with RMT-denoised covariance and Almgren-Chriss costs |

Each repo also has a **BTC sidekick** built on Deribit public data: option chain with mark IV, DVOL index, funding history and perp OHLCV.

## BTC Live Trading

[btc-live-trading](https://github.com/zheyuzy/btc-live-trading) — event-driven backtest/paper engine for Deribit BTC perpetuals. Same strategy code in both modes: next-bar fills, inverse-perp PnL in BTC, 8h funding ledger, drawdown kill switch. Strategies (funding carry, trend/vol-target, DVOL variance risk premium) must pass promotion gates — Deflated Sharpe > 0.95, PBO < 0.15, every trial logged — before they are allowed near live trading.

## Other Work

- [GARCH-LSTM-model-on-ETH-BTC-pair](https://github.com/zheyuzy/GARCH-LSTM-model-on-ETH-BTC-pair) — hybrid GARCH+LSTM volatility model for ETH/BTC with walk-forward backtests
- [menutify](https://github.com/zheyuzy/menutify) — React + Node app that turns Spotify top tracks into a menu-style image
- [HKN](https://github.com/zheyuzy/HKN) — minimal Hacker News client (TypeScript, React)
- [DumbAIss](https://github.com/zheyuzy/DumbAIss) — macOS app for side-by-side AI responses without API keys (Swift)

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zheyuzy/)
[![Email](https://img.shields.io/badge/Email-111111?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:zheyuzheyee@gmail.com)
