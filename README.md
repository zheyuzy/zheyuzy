# Lim Zhe Yee

Financial engineer. BEng Electrical & Electronic Engineering, NTU (2022). MSc Financial Engineering, WorldQuant University (2025). WorldQuant BRAIN Challenge Gold.

I work on market microstructure, volatility modelling, and ML for trading — mostly Python, with C++, SQL and MATLAB when needed.

## Quant Projects 2027

Six end-to-end quant finance projects, each with tests:

| Project | What it does |
| --- | --- |
| [market-data-pipeline](https://github.com/zheyuzy/market-data-pipeline) | Daily OHLCV pipeline: yfinance → SQLite raw/clean layers, corporate-action adjustment, plus microstructure features — Corwin-Schultz/Roll spreads, Amihud illiquidity, Kyle lambda |
| [alpha-factor-research](https://github.com/zheyuzy/alpha-factor-research) | Momentum (12-1), value and quality factors; long-short quintile backtests validated with purged CV, Deflated Sharpe, PBO and IC decay |
| [time-series-forecasting](https://github.com/zheyuzy/time-series-forecasting) | ARIMA vs LSTM vs Transformer, walk-forward; Diebold-Mariano tests and cost-aware economic PnL, not just RMSE |
| [options-pricing-greeks](https://github.com/zheyuzy/options-pricing-greeks) | Black-Scholes, binomial, Monte Carlo — plus Heston stochastic vol with calibration, SABR and SVI volatility surface |
| [volatility-trading-model](https://github.com/zheyuzy/volatility-trading-model) | GARCH family (GJR/EGARCH with Student-t), HAR-RV forecasts, QLIKE evaluation, implied-vs-realized signal backtest |
| [portfolio-optimisation](https://github.com/zheyuzy/portfolio-optimisation) | Mean-variance, Black-Litterman, risk parity and HRP, with RMT-denoised covariance, Almgren-Chriss costs and bootstrap Sharpe intervals |

## BTC Live Trading Framework

[btc-live-trading](https://github.com/zheyuzy/btc-live-trading) — event-driven backtest/paper engine for Deribit BTC perpetuals: same strategy code in both modes (next-bar fills, inverse-perp PnL in BTC, 8h funding ledger, drawdown kill switch). Strategies from the sidekicks above (funding carry, trend/vol-target, DVOL VRP) must pass Bailey & López de Prado promotion gates — Deflated Sharpe > 0.95, PBO < 0.15, every trial logged — before they are allowed anywhere near live trading.

## Other work

- [GARCH-LSTM-model-on-ETH-BTC-pair](https://github.com/zheyuzy/GARCH-LSTM-model-on-ETH-BTC-pair) — hybrid GARCH+LSTM volatility model for the ETH/BTC pair with walk-forward backtests
- [menutify](https://github.com/zheyuzy/menutify) — React + Node app that turns Spotify top tracks into a menu-style image
- [HKN](https://github.com/zheyuzy/HKN) — minimal Hacker News client (TypeScript, React)
- [DumbAIss](https://github.com/zheyuzy/DumbAIss) — macOS app for side-by-side AI responses without API keys (Swift)

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zheyuzy/)
[![Email](https://img.shields.io/badge/Email-111111?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:zheyuzheyee@gmail.com)
