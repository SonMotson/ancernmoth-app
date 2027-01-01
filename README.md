# Paramount Trader v2.1 — Bybit BTCUSDT Spot Simulator

A simulation-only research dashboard for testing BTCUSDT spot strategies with public Bybit market data. The default virtual starting balance is **10 USDT**.

## Simulation scope
- BTCUSDT spot market data from public Bybit V5 endpoints.
- Long-only strategy research; no leverage, shorting, live orders, deposits, transfers or withdrawals.
- No API keys or private account endpoints.
- Virtual equity only. The displayed balance is not a Bybit account balance.
- Default virtual capital: 10 USDT.
- Risk per trade is capped at 0.5%; daily loss lock is 1%; trading stops after two consecutive losses.
- One position at a time; 2R target; stop-first handling for same-candle stop/target collisions.
- Fees and slippage are applied to both entry and exit.
- Minimum order notional is enforced. A trade is skipped when the minimum viable size would exceed the risk budget.

## Research and validation
The dashboard compares four rule-based strategy variants, reports a chronological 70/30 train/test split, and runs fee/slippage stress scenarios on out-of-sample data. Backtest results are exploratory and do not establish a profitable edge. Past performance does not predict future results.

## Run tests
```sh
npm test
```

## Safety
- Public market-data endpoints only.
- No credentials are required or stored.
- No order, position, account, asset, withdrawal or transfer endpoint is called.
- Do not add exchange API secrets to the repository or paste them into chat.

## Open the simulator in a browser

The simulator is a static browser application. It must be served as a webpage; opening `index.html` in GitHub's file editor displays source code and does not run it.

GitHub Pages deployment is configured through `.github/workflows/deploy-pages.yml`. On the first setup, open **Repository Settings → Pages → Build and deployment → Source**, select **GitHub Actions**, and save. The workflow then publishes the contents of `bybit-simulator/` at:

https://sonmotson.github.io/ancernmoth-app/

After a deployment completes, open that Pages URL in Chrome. Do not open the source-code view or the raw file URL.
