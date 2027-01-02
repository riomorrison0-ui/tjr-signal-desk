# Gold strategy shoot-out: Andrea Unger's gold systems vs TJR

Data: **binance_paxg** 5m, 2020-08-28 → 2027-01-01. Settings picked on data before 2025-01-01, judged on data after it. 0.01 lots, max 2% risk, spread $0.3 per trade, entries at signal-candle close, UK hours 07–20.

## £200 account (stop ≤ $5.2)

| strategy | settings | IS trades | IS win % | IS avg R | **OOS trades** | **OOS win %** | **OOS avg R** | OOS PF | OOS £ | trades/mo | worst streak |
|---|---|---|---|---|---|---|---|---|---|---|---|
| pdbreak | — not enough trades within this risk limit | | | | | | | | | | |
| compress | — not enough trades within this risk limit | | | | | | | | | | |
| channel | `{"n": 192, "sl_atr": 2.0, "tp_mult": 3.0}` | 656 | 26.7 | -0.163 | 140 | 24.3 | -0.143 | 0.83 | £-43.01 | 10.5 | 19 |
| cci | — not enough trades within this risk limit | | | | | | | | | | |
| tjr | — not enough trades within this risk limit | | | | | | | | | | |
| london | `{"stop": "mid", "tp_mult": 1.0, "lo": 0.5, "hi": 1.5, "end_uk": 1100}` | 78 | 51.3 | -0.053 | 1 | 0.0 | -1.065 | 0.0 | £-3.79 | 1.4 | 10 |
| orb | `{"open_uk": 1430, "minutes": 30, "stop": "range", "tp_mult": 1.0}` | 157 | 52.9 | -0.035 | 10 | 20.0 | -0.698 | 0.2 | £-19.5 | 2.2 | 7 |
| ibretr | `{"open_uk": 1430, "entry_in": 0.25, "tgt_out": 0.5, "stop_in": 1.0}` | 106 | 50.0 | -0.048 | 8 | 37.5 | -0.316 | 0.42 | £-6.99 | 1.5 | 5 |
| holygrail | `{"tf": "15min", "adx_min": 30, "sl_atr": 1.5, "tp_mult": 1.0}` | 86 | 43.0 | -0.202 | 1 | 100.0 | 0.152 | None | £0.54 | 1.6 | 9 |
| rsi2 | `{"tf": "1h", "lo": 20, "hi": 80, "sl_atr": 1.5, "tp_mult": null}` | 99 | 60.6 | 0.111 | 1 | 100.0 | 3.529 | None | £10.78 | 2.2 | 4 |
| bbfade | `{"tf": "30min", "dev": 2.0, "adx_max": 20, "sl_atr": 0.5}` | 626 | 57.5 | 0.082 | 42 | 38.1 | -0.037 | 0.94 | £-10.3 | 9.0 | 8 |
| session | — not enough trades within this risk limit | | | | | | | | | | |
| cci_fast | `{"tf": "15min", "level": 300, "sl_usd": 0, "sl_atr": 2.0, "tp_mult": 2.0}` | 99 | 36.4 | -0.018 | 6 | 33.3 | -0.132 | 0.83 | £2.48 | 1.4 | 7 |
| imom | `{"from_uk": 800, "to_uk": 1330, "thresh_atr": 1.0, "hold_to_uk": 1700, "sl_atr": 1.0, "tp_mult": null}` | 74 | 21.6 | -0.266 | 3 | 66.7 | 2.379 | 7.7 | £22.25 | 1.6 | 13 |
| nr7 | `{"sl_mult": 0.3, "tp_mult": 1.5}` | 63 | 33.3 | -0.229 | 2 | 50.0 | 0.179 | 1.34 | £1.26 | 1.1 | 6 |

**Pick for £200:** bbfade `{"tf": "30min", "dev": 2.0, "adx_max": 20, "sl_atr": 0.5}`

## £1000 account (stop ≤ $26.0)

| strategy | settings | IS trades | IS win % | IS avg R | **OOS trades** | **OOS win %** | **OOS avg R** | OOS PF | OOS £ | trades/mo | worst streak |
|---|---|---|---|---|---|---|---|---|---|---|---|
| pdbreak | `{"sl_usd": 20, "tp_mult": 2.0, "hold_days": 1, "window_end_uk": 17}` | 654 | 44.5 | -0.064 | 258 | 39.1 | 0.024 | 1.04 | £95.64 | 12.2 | 10 |
| compress | `{"sl_usd": 20, "tp_mult": 3.0, "squeeze": 0.9}` | 233 | 45.9 | -0.002 | 95 | 41.1 | 0.074 | 1.15 | £108.53 | 4.5 | 6 |
| channel | `{"n": 192, "sl_atr": 2.0, "tp_mult": 3.0}` | 980 | 24.8 | -0.255 | 587 | 29.0 | 0.008 | 1.01 | £145.76 | 20.6 | 16 |
| cci | `{"level": 300, "sl_usd": 8, "tp_mult": 3.0}` | 121 | 37.2 | 0.211 | 39 | 25.6 | -0.087 | 0.89 | £-20.87 | 2.2 | 8 |
| tjr | `{"entry": "fvg", "target": "2R", "bias": "none", "m15": true, "accept_atr": 1.5, "confirm_bars": 24, "zones": "both"}` | 66 | 50.0 | 0.191 | 27 | 37.0 | -0.129 | 0.79 | £-15.74 | 1.2 | 7 |
| london | `{"stop": "range", "tp_mult": 0.75, "lo": 0.0, "hi": 9.0, "end_uk": 1300}` | 726 | 48.3 | -0.089 | 101 | 58.4 | 0.047 | 1.14 | £61.95 | 11.3 | 8 |
| orb | `{"open_uk": 1430, "minutes": 30, "stop": "range", "tp_mult": 1.0}` | 922 | 46.2 | -0.105 | 331 | 49.5 | -0.014 | 0.97 | £-7.45 | 16.4 | 12 |
| ibretr | `{"open_uk": 1430, "entry_in": 0.25, "tgt_out": 0.5, "stop_in": 1.0}` | 411 | 54.0 | 0.033 | 140 | 50.7 | 0.013 | 1.04 | £27.47 | 7.2 | 8 |
| holygrail | `{"tf": "1h", "adx_min": 30, "sl_atr": 1.0, "tp_mult": 1.0}` | 62 | 56.5 | 0.041 | 9 | 22.2 | -0.582 | 0.27 | £-53.79 | 1.0 | 6 |
| rsi2 | `{"tf": "30min", "lo": 20, "hi": 80, "sl_atr": 1.5, "tp_mult": 1.0}` | 2232 | 63.2 | 0.07 | 937 | 61.5 | 0.041 | 1.14 | £179.18 | 41.8 | 7 |
| bbfade | `{"tf": "15min", "dev": 2.0, "adx_max": 20, "sl_atr": 0.5}` | 1703 | 64.3 | 0.058 | 569 | 56.2 | 0.039 | 1.1 | £-72.09 | 30.3 | 7 |
| session | `{"enter_uk": 1300, "exit_uk": 1600, "side": "SELL", "sl_usd": 20}` | 1131 | 48.2 | -0.006 | 500 | 45.0 | 0.077 | 1.18 | £595.92 | 21.4 | 15 |
| cci_fast | `{"tf": "30min", "level": 300, "sl_usd": 0, "sl_atr": 2.0, "tp_mult": 1.5}` | 239 | 36.0 | -0.095 | 61 | 39.3 | -0.065 | 0.88 | £-106.97 | 4.1 | 9 |
| imom | `{"from_uk": 700, "to_uk": 1300, "thresh_atr": 1.5, "hold_to_uk": 2000, "sl_atr": 2.0, "tp_mult": null}` | 123 | 45.5 | -0.002 | 25 | 32.0 | -0.356 | 0.42 | £-131.78 | 2.1 | 9 |
| nr7 | `{"sl_mult": 1.0, "tp_mult": 1.0}` | 130 | 43.8 | -0.077 | 12 | 50.0 | -0.001 | 1.0 | £2.85 | 2.2 | 6 |

**Pick for £1000:** cci `{"level": 300, "sl_usd": 8, "tp_mult": 3.0}`

## £2000 account (stop ≤ $52.0)

| strategy | settings | IS trades | IS win % | IS avg R | **OOS trades** | **OOS win %** | **OOS avg R** | OOS PF | OOS £ | trades/mo | worst streak |
|---|---|---|---|---|---|---|---|---|---|---|---|
| pdbreak | `{"sl_usd": 20, "tp_mult": 2.0, "hold_days": 1, "window_end_uk": 17}` | 654 | 44.5 | -0.064 | 258 | 39.1 | 0.024 | 1.04 | £95.64 | 12.2 | 10 |
| compress | `{"sl_usd": 20, "tp_mult": 3.0, "squeeze": 0.9}` | 233 | 45.9 | -0.002 | 95 | 41.1 | 0.074 | 1.15 | £108.53 | 4.5 | 6 |
| channel | `{"n": 192, "sl_atr": 2.0, "tp_mult": 3.0}` | 982 | 24.7 | -0.257 | 598 | 28.9 | -0.002 | 1.0 | £-14.25 | 20.8 | 16 |
| cci | `{"level": 300, "sl_usd": 8, "tp_mult": 3.0}` | 121 | 37.2 | 0.211 | 39 | 25.6 | -0.087 | 0.89 | £-20.87 | 2.2 | 8 |
| tjr | `{"entry": "fvg", "target": "2R", "bias": "none", "m15": true, "accept_atr": 1.5, "confirm_bars": 24, "zones": "both"}` | 68 | 51.5 | 0.194 | 31 | 41.9 | -0.07 | 0.88 | £14.68 | 1.3 | 7 |
| london | `{"stop": "range", "tp_mult": 1.0, "lo": 0.0, "hi": 9.0, "end_uk": 1100}` | 663 | 44.6 | -0.076 | 232 | 56.0 | 0.101 | 1.34 | £668.65 | 12.1 | 11 |
| orb | `{"open_uk": 1430, "minutes": 30, "stop": "range", "tp_mult": 1.0}` | 931 | 46.1 | -0.105 | 426 | 47.2 | -0.029 | 0.93 | £-194.72 | 17.8 | 12 |
| ibretr | `{"open_uk": 1430, "entry_in": 0.25, "tgt_out": 0.5, "stop_in": 1.0}` | 416 | 53.8 | 0.03 | 167 | 53.3 | 0.052 | 1.15 | £201.27 | 7.6 | 8 |
| holygrail | `{"tf": "1h", "adx_min": 30, "sl_atr": 1.0, "tp_mult": 1.0}` | 62 | 56.5 | 0.041 | 9 | 22.2 | -0.582 | 0.27 | £-53.79 | 1.0 | 6 |
| rsi2 | `{"tf": "30min", "lo": 20, "hi": 80, "sl_atr": 1.5, "tp_mult": 1.0}` | 2253 | 63.3 | 0.072 | 1017 | 61.4 | 0.039 | 1.13 | £267.78 | 43.0 | 7 |
| bbfade | `{"tf": "15min", "dev": 2.0, "adx_max": 20, "sl_atr": 0.5}` | 1713 | 64.4 | 0.059 | 582 | 57.2 | 0.041 | 1.1 | £-41.44 | 30.6 | 7 |
| session | `{"enter_uk": 1300, "exit_uk": 1600, "side": "SELL", "sl_usd": 20}` | 1131 | 48.2 | -0.006 | 500 | 45.0 | 0.077 | 1.18 | £595.92 | 21.4 | 15 |
| cci_fast | `{"tf": "30min", "level": 300, "sl_usd": 0, "sl_atr": 2.0, "tp_mult": 1.5}` | 245 | 36.3 | -0.084 | 87 | 39.1 | -0.033 | 0.94 | £-37.72 | 4.5 | 9 |
| imom | `{"from_uk": 700, "to_uk": 1300, "thresh_atr": 1.5, "hold_to_uk": 2000, "sl_atr": 2.0, "tp_mult": null}` | 135 | 46.7 | -0.011 | 61 | 49.2 | 0.035 | 1.08 | £128.98 | 2.7 | 10 |
| nr7 | `{"sl_mult": 1.0, "tp_mult": 1.0}` | 142 | 43.7 | -0.075 | 37 | 40.5 | -0.107 | 0.67 | £-117.76 | 2.5 | 10 |

**Pick for £2000:** cci `{"level": 300, "sl_usd": 8, "tp_mult": 3.0}`

## Portfolio £200: rsi2 + bbfade

- 768 trades, 0.47 per trading day, a trade on 29.8% of days
- win 56.9% · PF 1.19 · avg 0.084R · £170.28 · max DD £111.48 · worst streak 8 · green months 59.4%
- in-sample avg 0.086R (725) · out-of-sample avg 0.046R (43), win 39.5%, PF 1.07, £0.48
- years: 2020 +0.78R/17 · 2021 +0.28R/156 · 2022 -0.12R/198 · 2023 +0.03R/242 · 2024 +0.20R/112 · 2025 +0.10R/41 · 2026 -1.07R/2

## Portfolio £1000: cci + tjr + ibretr + holygrail + rsi2 + bbfade

- 6316 trades, 3.81 per trading day, a trade on 96.6% of days
- win 60.6% · PF 1.18 · avg 0.057R · £1798.46 · max DD £527.75 · worst streak 10 · green months 70.1%
- in-sample avg 0.068R (4595) · out-of-sample avg 0.03R (1721), win 57.5%, PF 1.08, £44.16
- years: 2020 +0.19R/362 · 2021 +0.09R/1206 · 2022 -0.01R/962 · 2023 +0.04R/951 · 2024 +0.09R/1114 · 2025 +0.06R/949 · 2026 -0.01R/769 · 2027 -0.26R/3

## Portfolio £2000: cci + tjr + ibretr + holygrail + rsi2 + bbfade

- 6478 trades, 3.91 per trading day, a trade on 97.3% of days
- win 60.8% · PF 1.18 · avg 0.058R · £2226.75 · max DD £401.38 · worst streak 10 · green months 70.1%
- in-sample avg 0.068R (4633) · out-of-sample avg 0.033R (1845), win 58.0%, PF 1.1, £367.63
- years: 2020 +0.19R/365 · 2021 +0.09R/1226 · 2022 -0.01R/967 · 2023 +0.04R/953 · 2024 +0.09R/1122 · 2025 +0.06R/969 · 2026 +0.01R/873 · 2027 -0.26R/3
