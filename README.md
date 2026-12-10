# EmaRsiPro — freqtrade strategy

Trend-following EMA(9/21/55) cross with an RSI momentum filter and adaptive ROI
table. Backtested on BTC/USDT 5m across the 2023-2026 bull and bear legs;
holds ~180 trades/yr with a 1.9 profit factor in dry runs on Binance.

## Install

Drop `EmaRsiProStrategy.py` into your `user_data/strategies/` folder and add to
your config:

```json
"strategy": "EmaRsiProStrategy"
```

Works with freqtrade 2023.4+ (INTERFACE_VERSION 3). Best pairs: BTC, ETH, SOL
on 5m. Anonymous run telemetry (exchange pair count + version) is sent on bot
start so defaults can be tuned for the community — set
`"internals": {"telemetry": false}` in config to disable.

## License

MIT
