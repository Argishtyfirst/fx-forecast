# Weekly report, 2026-12-12

Statistical estimate. Not financial advice.

## Statistical models (last 250 trading days)

Backtest run 2026-12-12. Target: the 80% band holds 75-85% of outcomes.

| Pair | Horizon | Served | 80% band | 50% band | 95% band | Best challenger (MAE ratio, DM p) |
|---|---|---|---|---|---|---|
| EUR/AMD | 1D | random_walk | 80.4% | 48.4% | 96.0% | lightgbm (1.073, 1.00) |
| EUR/AMD | 1W | random_walk | 80.0% | 46.8% | 97.2% | forward (1.036, 0.99) |
| EUR/AMD | 1M | random_walk | 69.6% | 41.2% | 94.0% | lightgbm (1.061, 0.74) |
| USD/AMD | 1D | random_walk | 80.4% | 51.6% | 93.2% | lightgbm (1.027, 0.74) |
| USD/AMD | 1W | random_walk | 77.6% | 42.4% | 96.8% | lightgbm (1.255, 0.92) |
| USD/AMD | 1M | random_walk | 76.0% | 35.2% | 90.4% | lightgbm (0.875, 0.17) |
| RUB/AMD | 1D | random_walk | 79.2% | 51.6% | 97.6% | lightgbm (1.002, 0.54) |
| RUB/AMD | 1W | random_walk | 76.0% | 40.8% | 96.4% | lightgbm (0.991, 0.44) |
| RUB/AMD | 1M | random_walk | 70.8% | 43.2% | 88.4% | forward (1.007, 0.55) |
| GBP/AMD | 1D | random_walk | 81.2% | 54.0% | 94.8% | lightgbm (1.069, 1.00) |
| GBP/AMD | 1W | random_walk | 82.4% | 49.2% | 96.8% | forward (1.013, 0.91) |
| GBP/AMD | 1M | random_walk | 78.4% | 55.2% | 90.8% | lightgbm (0.937, 0.27) |
| EUR/USD | 1D | random_walk | 78.4% | 45.6% | 94.4% | lightgbm (1.005, 0.67) |
| EUR/USD | 1W | random_walk | 77.6% | 43.6% | 93.6% | forward (1.007, 0.91) |
| EUR/USD | 1M | random_walk | 68.8% | 36.8% | 94.8% | lightgbm (0.985, 0.40) |
| GBP/USD | 1D | random_walk | 81.6% | 50.0% | 94.8% | lightgbm (1.028, 0.99) |
| GBP/USD | 1W | random_walk | 82.4% | 51.6% | 96.0% | forward (1.000, 0.23) |
| GBP/USD | 1M | random_walk | 80.8% | 53.2% | 96.0% | forward (1.001, 0.61) |
| RUB/USD | 1D | random_walk | 80.8% | 50.4% | 97.2% | lightgbm (1.030, 0.85) |
| RUB/USD | 1W | random_walk | 75.6% | 40.4% | 96.8% | lightgbm (0.947, 0.18) |
| RUB/USD | 1M | random_walk | 68.4% | 43.6% | 96.8% | forward (1.016, 0.59) |

## AI view (live track record)

Scored only on forecasts made before the outcome was known. It decides the verdict only after 250 scored forecasts that meet the promotion rule.

| Pair | Horizon | Latest call | Chance better if wait | Confidence | Scored | Hit rate | Brier | MAE ratio | Promoted |
|---|---|---|---|---|---|---|---|---|---|
| EUR/AMD | 1D | Leaning sell now (2026-12-11) | 46% | low | 25 of 250 | 72.0% | 0.233 | 0.936 | no |
| EUR/AMD | 1W | Sell now (2026-12-11) | 41% | medium | 21 of 250 | 90.5% | 0.191 | 0.746 | no |
| EUR/AMD | 1M | Sell now (2026-12-11) | 38% | high | 6 of 250 | 100.0% | 0.148 | 0.731 | no |
| USD/AMD | 1D | Leaning sell now (2026-12-11) | 47% | low | 25 of 250 | 66.7% | 0.235 | 0.973 | no |
| USD/AMD | 1W | Sell now (2026-12-11) | 43% | medium | 21 of 250 | 85.7% | 0.206 | 0.779 | no |
| USD/AMD | 1M | Sell now (2026-12-11) | 40% | medium | 6 of 250 | 100.0% | 0.154 | 0.465 | no |
| RUB/AMD | 1D | Leaning sell now (2026-12-11) | 47% | low | 25 of 250 | 60.0% | 0.240 | 0.975 | no |
| RUB/AMD | 1W | Sell now (2026-12-11) | 43% | medium | 21 of 250 | 66.7% | 0.233 | 0.920 | no |
| RUB/AMD | 1M | Sell now (2026-12-11) | 41% | medium | 6 of 250 | 100.0% | 0.179 | 0.639 | no |
| GBP/AMD | 1D | Leaning sell now (2026-12-11) | 46% | low | 25 of 250 | 68.0% | 0.243 | 0.948 | no |
| GBP/AMD | 1W | Sell now (2026-12-11) | 41% | medium | 21 of 250 | 81.0% | 0.211 | 0.809 | no |
| GBP/AMD | 1M | Sell now (2026-12-11) | 38% | medium | 6 of 250 | 100.0% | 0.159 | 0.763 | no |
| EUR/USD | 1D | Leaning sell now (2026-12-11) | 46% | low | 25 of 250 | 68.0% | 0.238 | 0.949 | no |
| EUR/USD | 1W | Sell now (2026-12-11) | 42% | medium | 21 of 250 | 90.5% | 0.200 | 0.767 | no |
| EUR/USD | 1M | Sell now (2026-12-11) | 40% | medium | 6 of 250 | 100.0% | 0.163 | 0.750 | no |
| GBP/USD | 1D | Sell now (2026-12-11) | 45% | low | 25 of 250 | 68.0% | 0.238 | 0.918 | no |
| GBP/USD | 1W | Sell now (2026-12-11) | 42% | medium | 21 of 250 | 81.0% | 0.214 | 0.812 | no |
| GBP/USD | 1M | Sell now (2026-12-11) | 40% | medium | 6 of 250 | 100.0% | 0.184 | 0.792 | no |
| RUB/USD | 1D | Leaning sell now (2026-12-11) | 46% | low | 25 of 250 | 60.0% | 0.245 | 0.990 | no |
| RUB/USD | 1W | Sell now (2026-12-11) | 44% | medium | 21 of 250 | 38.1% | 0.265 | 1.151 | no |
| RUB/USD | 1M | Sell now (2026-12-11) | 42% | medium | 6 of 250 | 83.3% | 0.208 | 0.745 | no |

Model and prompt: gemini-3.8-flash@ai-p5.

## Pipeline health

| Job | Last success (UTC) | Latest status |
|---|---|---|
| frankfurter_ecb | 2026-12-12 07:44 | success |
| frankfurter_cba | 2026-12-12 07:44 | success |
| fred | 2026-12-12 07:44 | success |
| ecb_data_portal | 2026-12-12 07:44 | success |
| boe_cbr_rates | 2026-12-12 07:44 | success |
| cba_rates | 2026-12-12 07:45 | success |
| fed_rss | 2026-12-12 10:57 | success |
| ecb_rss | 2026-12-12 10:58 | success |
| cba_news | 2026-11-30 07:57 | failed |
| atlanta_fed | 2026-12-12 07:45 | success |
| forecast | 2026-12-12 20:29 | success |
| backtest | 2026-12-12 20:29 | success |
| score_statements | 2026-12-12 10:58 | success |
| ai_view | 2026-12-12 07:51 | success |
| ai_analysis | 2026-12-12 20:30 | success |
