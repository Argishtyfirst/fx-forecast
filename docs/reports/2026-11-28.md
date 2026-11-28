# Weekly report, 2026-11-28

Statistical estimate. Not financial advice.

## Statistical models (last 250 trading days)

Backtest run 2026-11-28. Target: the 80% band holds 75-85% of outcomes.

| Pair | Horizon | Served | 80% band | 50% band | 95% band | Best challenger (MAE ratio, DM p) |
|---|---|---|---|---|---|---|
| EUR/AMD | 1D | random_walk | 80.4% | 49.6% | 96.0% | lightgbm (1.077, 1.00) |
| EUR/AMD | 1W | random_walk | 80.8% | 46.8% | 97.2% | forward (1.029, 0.96) |
| EUR/AMD | 1M | random_walk | 73.6% | 45.2% | 95.6% | lightgbm (1.052, 0.71) |
| USD/AMD | 1D | random_walk | 80.4% | 52.0% | 93.6% | lightgbm (1.030, 0.76) |
| USD/AMD | 1W | random_walk | 78.8% | 43.6% | 96.8% | forward (1.246, 1.00) |
| USD/AMD | 1M | random_walk | 76.0% | 35.2% | 90.4% | lightgbm (0.855, 0.13) |
| RUB/AMD | 1D | random_walk | 78.8% | 52.0% | 97.2% | lightgbm (1.007, 0.61) |
| RUB/AMD | 1W | random_walk | 75.2% | 39.6% | 96.4% | lightgbm (0.981, 0.38) |
| RUB/AMD | 1M | random_walk | 70.4% | 41.6% | 88.4% | forward (1.021, 0.64) |
| GBP/AMD | 1D | random_walk | 81.6% | 54.8% | 94.8% | lightgbm (1.079, 1.00) |
| GBP/AMD | 1W | random_walk | 82.8% | 48.0% | 96.8% | forward (1.007, 0.77) |
| GBP/AMD | 1M | random_walk | 82.4% | 57.6% | 94.4% | lightgbm (0.908, 0.19) |
| EUR/USD | 1D | random_walk | 78.8% | 46.8% | 94.4% | lightgbm (1.008, 0.76) |
| EUR/USD | 1W | random_walk | 78.0% | 43.6% | 93.6% | forward (1.005, 0.81) |
| EUR/USD | 1M | random_walk | 72.8% | 40.4% | 95.6% | lightgbm (0.991, 0.44) |
| GBP/USD | 1D | random_walk | 82.0% | 51.2% | 94.8% | lightgbm (1.033, 1.00) |
| GBP/USD | 1W | random_walk | 82.8% | 51.6% | 96.0% | forward (1.000, 0.39) |
| GBP/USD | 1M | random_walk | 84.8% | 54.0% | 99.2% | forward (1.001, 0.67) |
| RUB/USD | 1D | random_walk | 80.4% | 50.8% | 96.8% | lightgbm (1.035, 0.89) |
| RUB/USD | 1W | random_walk | 74.8% | 38.4% | 96.8% | lightgbm (0.950, 0.18) |
| RUB/USD | 1M | random_walk | 66.8% | 41.6% | 96.8% | forward (1.031, 0.67) |

## AI view (live track record)

Scored only on forecasts made before the outcome was known. It decides the verdict only after 250 scored forecasts that meet the promotion rule.

| Pair | Horizon | Latest call | Chance better if wait | Confidence | Scored | Hit rate | Brier | MAE ratio | Promoted |
|---|---|---|---|---|---|---|---|---|---|
| EUR/AMD | 1D | Sell now (2026-11-27) | 45% | low | 16 of 250 | 81.2% | 0.222 | 0.889 | no |
| EUR/AMD | 1W | Sell now (2026-11-27) | 42% | medium | 12 of 250 | 100.0% | 0.171 | 0.693 | no |
| EUR/AMD | 1M | Sell now (2026-11-27) | 38% | medium | 2 of 250 | 100.0% | 0.144 | 0.688 | no |
| USD/AMD | 1D | Sell now (2026-11-27) | 45% | low | 16 of 250 | 60.0% | 0.241 | 0.972 | no |
| USD/AMD | 1W | Sell now (2026-11-27) | 42% | medium | 12 of 250 | 75.0% | 0.221 | 0.938 | no |
| USD/AMD | 1M | Sell now (2026-11-27) | 39% | medium | 2 of 250 | 100.0% | 0.141 | 0.455 | no |
| RUB/AMD | 1D | Leaning sell now (2026-11-27) | 47% | low | 16 of 250 | 50.0% | 0.246 | 1.006 | no |
| RUB/AMD | 1W | Sell now (2026-11-27) | 45% | low | 12 of 250 | 50.0% | 0.251 | 1.128 | no |
| RUB/AMD | 1M | Sell now (2026-11-27) | 42% | medium | 2 of 250 | 100.0% | 0.189 | 0.602 | no |
| GBP/AMD | 1D | Leaning sell now (2026-11-27) | 48% | low | 16 of 250 | 75.0% | 0.235 | 0.905 | no |
| GBP/AMD | 1W | Sell now (2026-11-27) | 44% | medium | 12 of 250 | 83.3% | 0.208 | 0.785 | no |
| GBP/AMD | 1M | Sell now (2026-11-27) | 39% | high | 2 of 250 | 100.0% | 0.164 | 0.720 | no |
| EUR/USD | 1D | Sell now (2026-11-27) | 45% | low | 16 of 250 | 68.8% | 0.236 | 0.935 | no |
| EUR/USD | 1W | Sell now (2026-11-27) | 42% | medium | 12 of 250 | 100.0% | 0.184 | 0.725 | no |
| EUR/USD | 1M | Sell now (2026-11-27) | 38% | high | 2 of 250 | 100.0% | 0.168 | 0.644 | no |
| GBP/USD | 1D | Leaning sell now (2026-11-27) | 48% | low | 16 of 250 | 75.0% | 0.234 | 0.878 | no |
| GBP/USD | 1W | Sell now (2026-11-27) | 44% | medium | 12 of 250 | 83.3% | 0.209 | 0.817 | no |
| GBP/USD | 1M | Sell now (2026-11-27) | 41% | medium | 2 of 250 | 100.0% | 0.181 | 0.720 | no |
| RUB/USD | 1D | Leaning sell now (2026-11-27) | 47% | low | 16 of 250 | 50.0% | 0.250 | 1.017 | no |
| RUB/USD | 1W | Sell now (2026-11-27) | 45% | medium | 12 of 250 | 8.3% | 0.291 | 1.530 | no |
| RUB/USD | 1M | Sell now (2026-11-27) | 42% | medium | 2 of 250 | 100.0% | 0.185 | 0.380 | no |

Model and prompt: gemini-3.8-flash@ai-p5.

## Pipeline health

| Job | Last success (UTC) | Latest status |
|---|---|---|
| frankfurter_ecb | 2026-11-27 23:28 | success |
| frankfurter_cba | 2026-11-27 23:29 | success |
| fred | 2026-11-27 23:29 | success |
| ecb_data_portal | 2026-11-27 23:29 | success |
| boe_cbr_rates | 2026-11-27 23:29 | success |
| cba_rates | 2026-11-28 10:12 | success |
| fed_rss | 2026-11-28 10:12 | success |
| ecb_rss | 2026-11-28 10:12 | success |
| cba_news | 2026-11-28 10:12 | success |
| atlanta_fed | 2026-11-28 01:53 | success |
| forecast | 2026-11-28 13:58 | success |
| backtest | 2026-11-28 13:58 | success |
| score_statements | 2026-11-28 10:12 | success |
| ai_view | 2026-11-27 23:36 | success |
| ai_analysis | 2026-11-28 14:00 | success |
