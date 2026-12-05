# Weekly report, 2026-12-05

Statistical estimate. Not financial advice.

## Statistical models (last 250 trading days)

Backtest run 2026-12-05. Target: the 80% band holds 75-85% of outcomes.

| Pair | Horizon | Served | 80% band | 50% band | 95% band | Best challenger (MAE ratio, DM p) |
|---|---|---|---|---|---|---|
| EUR/AMD | 1D | random_walk | 80.4% | 49.2% | 96.0% | lightgbm (1.080, 1.00) |
| EUR/AMD | 1W | random_walk | 80.0% | 46.8% | 97.2% | forward (1.034, 0.99) |
| EUR/AMD | 1M | random_walk | 71.6% | 43.2% | 94.8% | lightgbm (1.055, 0.72) |
| USD/AMD | 1D | random_walk | 80.8% | 52.4% | 93.6% | lightgbm (1.034, 0.78) |
| USD/AMD | 1W | random_walk | 78.8% | 42.8% | 96.8% | forward (1.248, 1.00) |
| USD/AMD | 1M | random_walk | 76.0% | 36.8% | 90.4% | lightgbm (0.878, 0.18) |
| RUB/AMD | 1D | random_walk | 78.8% | 52.0% | 97.2% | lightgbm (1.004, 0.56) |
| RUB/AMD | 1W | random_walk | 75.2% | 40.0% | 96.4% | lightgbm (0.982, 0.38) |
| RUB/AMD | 1M | random_walk | 70.4% | 42.0% | 88.4% | forward (1.013, 0.59) |
| GBP/AMD | 1D | random_walk | 81.2% | 54.4% | 94.8% | lightgbm (1.078, 1.00) |
| GBP/AMD | 1W | random_walk | 82.0% | 48.8% | 96.8% | forward (1.011, 0.86) |
| GBP/AMD | 1M | random_walk | 80.4% | 56.0% | 92.4% | lightgbm (0.916, 0.22) |
| EUR/USD | 1D | random_walk | 78.4% | 45.6% | 94.4% | lightgbm (1.006, 0.69) |
| EUR/USD | 1W | random_walk | 77.2% | 42.4% | 93.6% | forward (1.006, 0.88) |
| EUR/USD | 1M | random_walk | 70.8% | 38.4% | 94.8% | lightgbm (0.991, 0.44) |
| GBP/USD | 1D | random_walk | 82.0% | 50.0% | 94.8% | lightgbm (1.030, 0.99) |
| GBP/USD | 1W | random_walk | 82.4% | 51.6% | 96.0% | forward (1.000, 0.30) |
| GBP/USD | 1M | random_walk | 82.8% | 53.2% | 97.2% | forward (1.001, 0.66) |
| RUB/USD | 1D | random_walk | 80.4% | 50.8% | 96.8% | lightgbm (1.031, 0.86) |
| RUB/USD | 1W | random_walk | 74.8% | 39.2% | 96.8% | lightgbm (0.944, 0.15) |
| RUB/USD | 1M | random_walk | 67.2% | 42.0% | 96.8% | forward (1.022, 0.62) |

## AI view (live track record)

Scored only on forecasts made before the outcome was known. It decides the verdict only after 250 scored forecasts that meet the promotion rule.

| Pair | Horizon | Latest call | Chance better if wait | Confidence | Scored | Hit rate | Brier | MAE ratio | Promoted |
|---|---|---|---|---|---|---|---|---|---|
| EUR/AMD | 1D | Sell now (2026-12-04) | 44% | low | 20 of 250 | 80.0% | 0.224 | 0.905 | no |
| EUR/AMD | 1W | Sell now (2026-12-04) | 41% | medium | 17 of 250 | 100.0% | 0.173 | 0.703 | no |
| EUR/AMD | 1M | Sell now (2026-12-04) | 38% | high | 2 of 250 | 100.0% | 0.144 | 0.688 | no |
| USD/AMD | 1D | Sell now (2026-12-04) | 45% | low | 20 of 250 | 68.4% | 0.235 | 0.931 | no |
| USD/AMD | 1W | Sell now (2026-12-04) | 42% | medium | 17 of 250 | 82.4% | 0.212 | 0.786 | no |
| USD/AMD | 1M | Sell now (2026-12-04) | 38% | high | 2 of 250 | 100.0% | 0.141 | 0.455 | no |
| RUB/AMD | 1D | Leaning sell now (2026-12-04) | 46% | low | 20 of 250 | 60.0% | 0.240 | 0.967 | no |
| RUB/AMD | 1W | Sell now (2026-12-04) | 43% | medium | 17 of 250 | 64.7% | 0.236 | 0.934 | no |
| RUB/AMD | 1M | Sell now (2026-12-04) | 41% | medium | 2 of 250 | 100.0% | 0.189 | 0.602 | no |
| GBP/AMD | 1D | Sell now (2026-12-04) | 45% | low | 20 of 250 | 75.0% | 0.237 | 0.913 | no |
| GBP/AMD | 1W | Sell now (2026-12-04) | 41% | medium | 17 of 250 | 88.2% | 0.199 | 0.768 | no |
| GBP/AMD | 1M | Sell now (2026-12-04) | 38% | medium | 2 of 250 | 100.0% | 0.164 | 0.720 | no |
| EUR/USD | 1D | Sell now (2026-12-04) | 45% | medium | 20 of 250 | 70.0% | 0.235 | 0.935 | no |
| EUR/USD | 1W | Sell now (2026-12-04) | 41% | high | 17 of 250 | 100.0% | 0.186 | 0.731 | no |
| EUR/USD | 1M | Sell now (2026-12-04) | 40% | high | 2 of 250 | 100.0% | 0.168 | 0.644 | no |
| GBP/USD | 1D | Leaning sell now (2026-12-04) | 47% | low | 20 of 250 | 75.0% | 0.234 | 0.888 | no |
| GBP/USD | 1W | Sell now (2026-12-04) | 42% | medium | 17 of 250 | 88.2% | 0.203 | 0.781 | no |
| GBP/USD | 1M | Sell now (2026-12-04) | 43% | medium | 2 of 250 | 100.0% | 0.181 | 0.720 | no |
| RUB/USD | 1D | Leaning sell now (2026-12-04) | 46% | low | 20 of 250 | 60.0% | 0.243 | 0.971 | no |
| RUB/USD | 1W | Sell now (2026-12-04) | 42% | medium | 17 of 250 | 35.3% | 0.266 | 1.176 | no |
| RUB/USD | 1M | Sell now (2026-12-04) | 44% | medium | 2 of 250 | 100.0% | 0.185 | 0.380 | no |

Model and prompt: gemini-3.8-flash@ai-p5.

## Pipeline health

| Job | Last success (UTC) | Latest status |
|---|---|---|
| frankfurter_ecb | 2026-12-04 22:45 | success |
| frankfurter_cba | 2026-12-04 22:45 | success |
| fred | 2026-12-04 22:45 | success |
| ecb_data_portal | 2026-12-04 22:45 | success |
| boe_cbr_rates | 2026-12-04 22:45 | success |
| cba_rates | 2026-12-05 07:28 | success |
| fed_rss | 2026-12-05 07:28 | success |
| ecb_rss | 2026-12-05 07:29 | success |
| cba_news | 2026-11-30 07:57 | failed |
| atlanta_fed | 2026-12-05 07:28 | success |
| forecast | 2026-12-05 14:03 | success |
| backtest | 2026-12-05 14:03 | success |
| score_statements | 2026-12-05 07:29 | success |
| ai_view | 2026-12-04 22:49 | success |
| ai_analysis | 2026-12-05 14:05 | success |
