# Weekly report, 2026-12-26

Statistical estimate. Not financial advice.

## Statistical models (last 250 trading days)

Backtest run 2026-12-26. Target: the 80% band holds 75-85% of outcomes.

| Pair | Horizon | Served | 80% band | 50% band | 95% band | Best challenger (MAE ratio, DM p) |
|---|---|---|---|---|---|---|
| EUR/AMD | 1D | random_walk | 80.4% | 47.6% | 96.0% | lightgbm (1.067, 1.00) |
| EUR/AMD | 1W | random_walk | 78.8% | 45.2% | 97.2% | forward (1.042, 1.00) |
| EUR/AMD | 1M | random_walk | 66.0% | 40.0% | 93.2% | lightgbm (1.071, 0.77) |
| USD/AMD | 1D | random_walk | 79.2% | 50.0% | 92.8% | lightgbm (1.023, 0.71) |
| USD/AMD | 1W | random_walk | 76.0% | 40.8% | 95.2% | lightgbm (1.224, 0.90) |
| USD/AMD | 1M | lightgbm | 80.8% | 50.4% | 93.2% | lightgbm (0.840, 0.08) |
| RUB/AMD | 1D | random_walk | 79.6% | 52.4% | 97.6% | lightgbm (1.004, 0.55) |
| RUB/AMD | 1W | random_walk | 77.6% | 42.4% | 96.4% | forward (0.997, 0.40) |
| RUB/AMD | 1M | random_walk | 70.8% | 42.4% | 88.4% | forward (0.994, 0.46) |
| GBP/AMD | 1D | random_walk | 81.6% | 54.0% | 95.2% | lightgbm (1.059, 0.99) |
| GBP/AMD | 1W | random_walk | 80.8% | 47.6% | 96.0% | forward (1.017, 0.97) |
| GBP/AMD | 1M | random_walk | 76.0% | 55.2% | 87.6% | lightgbm (0.997, 0.49) |
| EUR/USD | 1D | random_walk | 78.4% | 46.8% | 94.4% | lightgbm (1.004, 0.65) |
| EUR/USD | 1W | random_walk | 76.4% | 42.8% | 93.6% | forward (1.009, 0.96) |
| EUR/USD | 1M | random_walk | 65.2% | 36.0% | 94.8% | lightgbm (0.969, 0.31) |
| GBP/USD | 1D | random_walk | 81.6% | 50.0% | 94.8% | lightgbm (1.025, 0.98) |
| GBP/USD | 1W | random_walk | 81.2% | 50.4% | 95.2% | forward (1.000, 0.14) |
| GBP/USD | 1M | random_walk | 79.2% | 53.2% | 94.4% | forward (1.000, 0.51) |
| RUB/USD | 1D | random_walk | 81.2% | 51.2% | 97.2% | lightgbm (1.033, 0.87) |
| RUB/USD | 1W | random_walk | 77.2% | 41.2% | 96.8% | lightgbm (0.981, 0.38) |
| RUB/USD | 1M | random_walk | 68.4% | 43.6% | 96.8% | forward (1.002, 0.51) |

## AI view (live track record)

Scored only on forecasts made before the outcome was known. It decides the verdict only after 250 scored forecasts that meet the promotion rule.

| Pair | Horizon | Latest call | Chance better if wait | Confidence | Scored | Hit rate | Brier | MAE ratio | Promoted |
|---|---|---|---|---|---|---|---|---|---|
| EUR/AMD | 1D | Sell now (2026-12-24) | 45% | low | 34 of 250 | 76.5% | 0.226 | 0.916 | no |
| EUR/AMD | 1W | Sell now (2026-12-24) | 42% | medium | 30 of 250 | 93.3% | 0.183 | 0.701 | no |
| EUR/AMD | 1M | Sell now (2026-12-24) | 39% | medium | 15 of 250 | 100.0% | 0.144 | 0.723 | no |
| USD/AMD | 1D | Sell now (2026-12-24) | 42% | medium | 34 of 250 | 71.9% | 0.228 | 0.939 | no |
| USD/AMD | 1W | Sell now (2026-12-24) | 38% | medium | 30 of 250 | 83.3% | 0.208 | 0.805 | no |
| USD/AMD | 1M | Sell now (2026-12-24) | 35% | high | 15 of 250 | 100.0% | 0.154 | 0.594 | no |
| RUB/AMD | 1D | Leaning wait (2026-12-24) | 53% | low | 34 of 250 | 52.9% | 0.247 | 1.004 | no |
| RUB/AMD | 1W | Sell now (2026-12-24) | 44% | low | 30 of 250 | 66.7% | 0.232 | 0.932 | no |
| RUB/AMD | 1M | Sell now (2026-12-24) | 41% | medium | 15 of 250 | 100.0% | 0.175 | 0.596 | no |
| GBP/AMD | 1D | Leaning sell now (2026-12-24) | 46% | low | 34 of 250 | 70.6% | 0.238 | 0.929 | no |
| GBP/AMD | 1W | Sell now (2026-12-24) | 42% | medium | 30 of 250 | 86.7% | 0.197 | 0.762 | no |
| GBP/AMD | 1M | Sell now (2026-12-24) | 38% | medium | 15 of 250 | 100.0% | 0.149 | 0.767 | no |
| EUR/USD | 1D | Leaning sell now (2026-12-24) | 47% | low | 34 of 250 | 67.6% | 0.238 | 0.941 | no |
| EUR/USD | 1W | Sell now (2026-12-24) | 44% | medium | 30 of 250 | 93.3% | 0.192 | 0.738 | no |
| EUR/USD | 1M | Sell now (2026-12-24) | 40% | medium | 15 of 250 | 100.0% | 0.158 | 0.732 | no |
| GBP/USD | 1D | Leaning sell now (2026-12-24) | 48% | low | 34 of 250 | 66.7% | 0.239 | 0.936 | no |
| GBP/USD | 1W | Sell now (2026-12-24) | 45% | medium | 30 of 250 | 80.0% | 0.214 | 0.827 | no |
| GBP/USD | 1M | Sell now (2026-12-24) | 40% | medium | 15 of 250 | 100.0% | 0.173 | 0.765 | no |
| RUB/USD | 1D | Leaning wait (2026-12-24) | 53% | low | 34 of 250 | 55.9% | 0.248 | 1.009 | no |
| RUB/USD | 1W | Leaning sell now (2026-12-24) | 46% | low | 30 of 250 | 40.0% | 0.263 | 1.187 | no |
| RUB/USD | 1M | Sell now (2026-12-24) | 43% | medium | 15 of 250 | 86.7% | 0.204 | 0.673 | no |

Model and prompt: gemini-3.8-flash@ai-p5.

## Pipeline health

| Job | Last success (UTC) | Latest status |
|---|---|---|
| frankfurter_ecb | 2026-12-24 21:30 | success |
| frankfurter_cba | 2026-12-24 21:30 | success |
| fred | 2026-12-24 21:31 | success |
| ecb_data_portal | 2026-12-24 21:32 | success |
| boe_cbr_rates | 2026-12-24 21:32 | success |
| cba_rates | 2026-12-26 02:54 | success |
| fed_rss | 2026-12-26 09:43 | success |
| ecb_rss | 2026-12-26 09:43 | success |
| cba_news | 2026-12-16 12:16 | failed |
| atlanta_fed | 2026-12-26 02:54 | success |
| forecast | 2026-12-26 11:29 | success |
| backtest | 2026-12-26 11:29 | success |
| score_statements | 2026-12-26 09:43 | success |
| ai_view | 2026-12-24 21:33 | success |
| ai_analysis | 2026-12-26 11:31 | success |
