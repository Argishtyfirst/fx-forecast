# Weekly report, 2026-11-21

Statistical estimate. Not financial advice.

## Statistical models (last 250 trading days)

Backtest run 2026-11-21. Target: the 80% band holds 75-85% of outcomes.

| Pair | Horizon | Served | 80% band | 50% band | 95% band | Best challenger (MAE ratio, DM p) |
|---|---|---|---|---|---|---|
| EUR/AMD | 1D | random_walk | 80.4% | 49.6% | 96.0% | lightgbm (1.078, 1.00) |
| EUR/AMD | 1W | random_walk | 80.8% | 46.0% | 97.2% | forward (1.028, 0.96) |
| EUR/AMD | 1M | random_walk | 74.4% | 47.2% | 95.6% | lightgbm (1.048, 0.70) |
| USD/AMD | 1D | random_walk | 80.0% | 52.0% | 93.6% | lightgbm (1.033, 0.78) |
| USD/AMD | 1W | random_walk | 78.8% | 43.2% | 96.8% | forward (1.244, 1.00) |
| USD/AMD | 1M | random_walk | 76.0% | 33.2% | 90.4% | lightgbm (0.854, 0.12) |
| RUB/AMD | 1D | random_walk | 78.4% | 52.0% | 96.8% | lightgbm (1.008, 0.62) |
| RUB/AMD | 1W | random_walk | 73.6% | 37.6% | 96.4% | lightgbm (0.963, 0.27) |
| RUB/AMD | 1M | random_walk | 70.4% | 43.2% | 88.4% | forward (1.028, 0.68) |
| GBP/AMD | 1D | random_walk | 81.2% | 54.8% | 94.8% | lightgbm (1.081, 1.00) |
| GBP/AMD | 1W | random_walk | 82.8% | 48.8% | 96.8% | forward (1.007, 0.75) |
| GBP/AMD | 1M | random_walk | 83.6% | 58.0% | 94.4% | lightgbm (0.910, 0.18) |
| EUR/USD | 1D | random_walk | 78.4% | 47.2% | 94.0% | lightgbm (1.008, 0.78) |
| EUR/USD | 1W | random_walk | 77.6% | 42.4% | 93.6% | forward (1.003, 0.70) |
| EUR/USD | 1M | random_walk | 73.6% | 41.6% | 95.6% | lightgbm (0.990, 0.43) |
| GBP/USD | 1D | random_walk | 81.2% | 50.8% | 94.4% | lightgbm (1.032, 1.00) |
| GBP/USD | 1W | random_walk | 82.4% | 51.2% | 96.0% | forward (1.000, 0.52) |
| GBP/USD | 1M | random_walk | 85.6% | 55.2% | 99.2% | forward (1.001, 0.66) |
| RUB/USD | 1D | random_walk | 80.0% | 50.4% | 96.4% | lightgbm (1.030, 0.86) |
| RUB/USD | 1W | random_walk | 73.2% | 36.4% | 96.8% | lightgbm (0.944, 0.15) |
| RUB/USD | 1M | random_walk | 66.8% | 42.0% | 96.8% | forward (1.040, 0.71) |

## AI view (live track record)

Scored only on forecasts made before the outcome was known. It decides the verdict only after 250 scored forecasts that meet the promotion rule.

| Pair | Horizon | Latest call | Chance better if wait | Confidence | Scored | Hit rate | Brier | MAE ratio | Promoted |
|---|---|---|---|---|---|---|---|---|---|
| EUR/AMD | 1D | Sell now (2026-11-20) | 45% | low | 11 of 250 | 81.8% | 0.221 | 0.894 | no |
| EUR/AMD | 1W | Sell now (2026-11-20) | 41% | medium | 7 of 250 | 100.0% | 0.173 | 0.768 | no |
| EUR/AMD | 1M | Sell now (2026-11-20) | 38% | high | 1 of 250 | 100.0% | 0.144 | 0.700 | no |
| USD/AMD | 1D | Leaning sell now (2026-11-20) | 46% | low | 11 of 250 | 50.0% | 0.245 | 1.004 | no |
| USD/AMD | 1W | Sell now (2026-11-20) | 43% | medium | 7 of 250 | 57.1% | 0.242 | 1.104 | no |
| USD/AMD | 1M | Sell now (2026-11-20) | 38% | high | 1 of 250 | 100.0% | 0.130 | 0.718 | no |
| RUB/AMD | 1D | Leaning sell now (2026-11-20) | 47% | low | 11 of 250 | 54.5% | 0.242 | 0.983 | no |
| RUB/AMD | 1W | Sell now (2026-11-20) | 44% | medium | 7 of 250 | 42.9% | 0.259 | 1.312 | no |
| RUB/AMD | 1M | Sell now (2026-11-20) | 39% | medium | 1 of 250 | 100.0% | 0.194 | 0.565 | no |
| GBP/AMD | 1D | Sell now (2026-11-20) | 44% | medium | 11 of 250 | 81.8% | 0.233 | 0.877 | no |
| GBP/AMD | 1W | Sell now (2026-11-20) | 41% | medium | 7 of 250 | 85.7% | 0.206 | 0.803 | no |
| GBP/AMD | 1M | Sell now (2026-11-20) | 37% | high | 1 of 250 | 100.0% | 0.168 | 0.729 | no |
| EUR/USD | 1D | Leaning sell now (2026-11-20) | 47% | low | 11 of 250 | 72.7% | 0.229 | 0.905 | no |
| EUR/USD | 1W | Sell now (2026-11-20) | 44% | medium | 7 of 250 | 100.0% | 0.186 | 0.813 | no |
| EUR/USD | 1M | Sell now (2026-11-20) | 39% | medium | 1 of 250 | 100.0% | 0.168 | 0.611 | no |
| GBP/USD | 1D | Sell now (2026-11-20) | 45% | low | 11 of 250 | 90.9% | 0.223 | 0.788 | no |
| GBP/USD | 1W | Sell now (2026-11-20) | 42% | medium | 7 of 250 | 71.4% | 0.226 | 0.880 | no |
| GBP/USD | 1M | Sell now (2026-11-20) | 39% | medium | 1 of 250 | 100.0% | 0.168 | 0.682 | no |
| RUB/USD | 1D | Leaning sell now (2026-11-20) | 48% | low | 11 of 250 | 54.5% | 0.245 | 0.995 | no |
| RUB/USD | 1W | Leaning wait (2026-11-20) | 52% | low | 7 of 250 | 14.3% | 0.293 | 1.537 | no |
| RUB/USD | 1M | Sell now (2026-11-20) | 44% | medium | 1 of 250 | 100.0% | 0.176 | 0.028 | no |

Model and prompt: gemini-3.8-flash@ai-p5.

## Pipeline health

| Job | Last success (UTC) | Latest status |
|---|---|---|
| frankfurter_ecb | 2026-11-20 22:49 | success |
| frankfurter_cba | 2026-11-20 22:49 | success |
| fred | 2026-11-20 22:49 | success |
| ecb_data_portal | 2026-11-20 22:49 | success |
| boe_cbr_rates | 2026-11-20 22:49 | success |
| cba_rates | 2026-11-21 01:23 | success |
| fed_rss | 2026-11-21 09:37 | success |
| ecb_rss | 2026-11-21 09:37 | success |
| cba_news | 2026-11-21 01:24 | success |
| atlanta_fed | 2026-11-21 01:24 | success |
| forecast | 2026-11-21 13:19 | success |
| backtest | 2026-11-21 13:19 | success |
| score_statements | 2026-11-21 09:37 | success |
| ai_view | 2026-11-20 22:51 | success |
| ai_analysis | 2026-11-21 13:21 | success |
