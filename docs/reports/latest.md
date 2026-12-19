# Weekly report, 2026-12-19

Statistical estimate. Not financial advice.

## Statistical models (last 250 trading days)

Backtest run 2026-12-19. Target: the 80% band holds 75-85% of outcomes.

| Pair | Horizon | Served | 80% band | 50% band | 95% band | Best challenger (MAE ratio, DM p) |
|---|---|---|---|---|---|---|
| EUR/AMD | 1D | random_walk | 80.0% | 47.6% | 96.0% | lightgbm (1.070, 1.00) |
| EUR/AMD | 1W | random_walk | 78.8% | 46.4% | 97.2% | forward (1.041, 1.00) |
| EUR/AMD | 1M | random_walk | 67.6% | 40.0% | 93.6% | lightgbm (1.066, 0.76) |
| USD/AMD | 1D | random_walk | 80.0% | 50.8% | 93.2% | lightgbm (1.023, 0.70) |
| USD/AMD | 1W | random_walk | 77.6% | 42.4% | 96.8% | lightgbm (1.249, 0.91) |
| USD/AMD | 1M | random_walk | 76.0% | 33.2% | 90.4% | lightgbm (0.864, 0.14) |
| RUB/AMD | 1D | random_walk | 79.2% | 51.6% | 97.6% | lightgbm (1.002, 0.53) |
| RUB/AMD | 1W | random_walk | 77.6% | 41.6% | 96.4% | forward (0.998, 0.43) |
| RUB/AMD | 1M | random_walk | 70.8% | 42.8% | 88.4% | forward (0.999, 0.50) |
| GBP/AMD | 1D | random_walk | 81.2% | 53.6% | 95.2% | lightgbm (1.065, 1.00) |
| GBP/AMD | 1W | random_walk | 80.8% | 47.6% | 96.0% | forward (1.015, 0.95) |
| GBP/AMD | 1M | random_walk | 76.4% | 55.2% | 88.8% | lightgbm (0.971, 0.38) |
| EUR/USD | 1D | random_walk | 78.0% | 46.0% | 94.4% | lightgbm (1.005, 0.68) |
| EUR/USD | 1W | random_walk | 76.0% | 42.0% | 93.6% | forward (1.008, 0.94) |
| EUR/USD | 1M | random_walk | 66.8% | 36.8% | 94.8% | lightgbm (0.973, 0.34) |
| GBP/USD | 1D | random_walk | 81.6% | 49.6% | 94.8% | lightgbm (1.024, 0.98) |
| GBP/USD | 1W | random_walk | 81.2% | 50.4% | 95.2% | forward (1.000, 0.14) |
| GBP/USD | 1M | random_walk | 80.8% | 53.2% | 94.4% | forward (1.000, 0.56) |
| RUB/USD | 1D | random_walk | 80.8% | 50.4% | 97.2% | lightgbm (1.028, 0.83) |
| RUB/USD | 1W | random_walk | 77.2% | 41.2% | 96.8% | lightgbm (0.961, 0.26) |
| RUB/USD | 1M | random_walk | 68.4% | 43.6% | 96.8% | forward (1.008, 0.54) |

## AI view (live track record)

Scored only on forecasts made before the outcome was known. It decides the verdict only after 250 scored forecasts that meet the promotion rule.

| Pair | Horizon | Latest call | Chance better if wait | Confidence | Scored | Hit rate | Brier | MAE ratio | Promoted |
|---|---|---|---|---|---|---|---|---|---|
| EUR/AMD | 1D | Leaning sell now (2026-12-18) | 46% | low | 30 of 250 | 73.3% | 0.229 | 0.923 | no |
| EUR/AMD | 1W | Sell now (2026-12-18) | 42% | medium | 26 of 250 | 92.3% | 0.187 | 0.737 | no |
| EUR/AMD | 1M | Sell now (2026-12-18) | 38% | medium | 11 of 250 | 100.0% | 0.144 | 0.717 | no |
| USD/AMD | 1D | Sell now (2026-12-18) | 44% | medium | 30 of 250 | 69.0% | 0.232 | 0.918 | no |
| USD/AMD | 1W | Sell now (2026-12-18) | 39% | medium | 26 of 250 | 80.8% | 0.213 | 0.790 | no |
| USD/AMD | 1M | Sell now (2026-12-18) | 35% | high | 11 of 250 | 100.0% | 0.154 | 0.496 | no |
| RUB/AMD | 1D | Leaning sell now (2026-12-18) | 47% | low | 30 of 250 | 56.7% | 0.244 | 0.997 | no |
| RUB/AMD | 1W | Sell now (2026-12-18) | 44% | medium | 26 of 250 | 69.2% | 0.228 | 0.909 | no |
| RUB/AMD | 1M | Sell now (2026-12-18) | 40% | medium | 11 of 250 | 100.0% | 0.177 | 0.621 | no |
| GBP/AMD | 1D | Leaning sell now (2026-12-18) | 46% | low | 30 of 250 | 66.7% | 0.243 | 0.944 | no |
| GBP/AMD | 1W | Sell now (2026-12-18) | 39% | medium | 26 of 250 | 84.6% | 0.204 | 0.800 | no |
| GBP/AMD | 1M | Sell now (2026-12-18) | 36% | medium | 11 of 250 | 100.0% | 0.152 | 0.777 | no |
| EUR/USD | 1D | Sell now (2026-12-18) | 44% | low | 30 of 250 | 70.0% | 0.235 | 0.937 | no |
| EUR/USD | 1W | Sell now (2026-12-18) | 41% | medium | 26 of 250 | 92.3% | 0.196 | 0.764 | no |
| EUR/USD | 1M | Sell now (2026-12-18) | 38% | medium | 11 of 250 | 100.0% | 0.157 | 0.739 | no |
| GBP/USD | 1D | Leaning sell now (2026-12-18) | 47% | low | 30 of 250 | 66.7% | 0.239 | 0.931 | no |
| GBP/USD | 1W | Sell now (2026-12-18) | 42% | medium | 26 of 250 | 84.6% | 0.207 | 0.815 | no |
| GBP/USD | 1M | Sell now (2026-12-18) | 38% | medium | 11 of 250 | 100.0% | 0.177 | 0.775 | no |
| RUB/USD | 1D | Leaning sell now (2026-12-18) | 47% | low | 30 of 250 | 53.3% | 0.250 | 1.011 | no |
| RUB/USD | 1W | Sell now (2026-12-18) | 44% | medium | 26 of 250 | 46.2% | 0.255 | 1.128 | no |
| RUB/USD | 1M | Sell now (2026-12-18) | 41% | medium | 11 of 250 | 90.9% | 0.197 | 0.671 | no |

Model and prompt: gemini-3.8-flash@ai-p5.

## Pipeline health

| Job | Last success (UTC) | Latest status |
|---|---|---|
| frankfurter_ecb | 2026-12-18 20:47 | success |
| frankfurter_cba | 2026-12-18 20:48 | success |
| fred | 2026-12-18 20:48 | success |
| ecb_data_portal | 2026-12-18 20:48 | success |
| boe_cbr_rates | 2026-12-18 20:48 | success |
| cba_rates | 2026-12-19 04:56 | success |
| fed_rss | 2026-12-19 04:56 | success |
| ecb_rss | 2026-12-19 04:56 | success |
| cba_news | 2026-12-16 12:16 | failed |
| atlanta_fed | 2026-12-19 04:56 | success |
| forecast | 2026-12-19 10:32 | success |
| backtest | 2026-12-19 10:31 | success |
| score_statements | 2026-12-19 04:56 | success |
| ai_view | 2026-12-18 20:50 | success |
| ai_analysis | 2026-12-19 10:33 | success |
