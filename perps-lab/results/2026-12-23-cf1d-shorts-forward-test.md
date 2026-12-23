# cf1d shorts forward test (2026-12-23)

## Rule (frozen 2026-11-21)

Rule (unchanged from the CF1D test): one signal a day at 08:00 SGT; score per coin = mean of the 4h global long/short
ratio over the last 18 bars (3 days) / its mean over the last 180 bars (30 days) - 1; SHORT the coin with the highest
score (crowd most long vs its norm), one position per coin; entry at the 08:00 SGT open; stop 3 x ATR(14, 4h), skipped
if > 15% away; take-profit 2R; time exit 72h; costs 0.06% per side.
Forward window: signals from 2026-11-22 (first 08:00 SGT open after the rules were frozen) whose 72h hold has finished.
    python3 studies/cf1d_forward.py


## Summary

| forward trades | avg R | win % | sum R | P&L at 1% risk on 50K (USDT) | worst trade R | backtest avg R (old / 12m) | backtest win % (12m) |
|---|---|---|---|---|---|---|---|
| 14 | 0.006 | 50 | 0.08 | 41 | -1.02 | 0.072 / 0.089 | 57 |

## Every forward trade

| signal (SGT) | coin | stop_pct | R | P&L on 50K at 1% risk (USDT) |
|---|---|---|---|---|
| 2026-11-22 08:00 | CFX | 0.09287879002877583 | -1.01 | -507.0 |
| 2026-11-23 08:00 | COMP | 0.06143272220964924 | -0.72 | -361.0 |
| 2026-11-26 08:00 | COMP | 0.060604091681994016 | 0.04 | 22.0 |
| 2026-11-28 08:00 | BCH | 0.07327651890837461 | -0.39 | -197.0 |
| 2026-11-30 08:00 | IMX | 0.06882464288737507 | -1.02 | -509.0 |
| 2026-12-02 08:00 | IMX | 0.0703136207234253 | 1.98 | 992.0 |
| 2026-12-07 08:00 | IMX | 0.1318699060377137 | 0.46 | 232.0 |
| 2026-12-08 08:00 | HBAR | 0.13269122502567696 | 0.35 | 175.0 |
| 2026-12-10 08:00 | STX | 0.12213185658266273 | 0.61 | 306.0 |
| 2026-12-11 08:00 | SHIB | 0.07231032000213629 | -0.14 | -71.0 |
| 2026-12-13 08:00 | WLFI | 0.1473328323408197 | 0.24 | 119.0 |
| 2026-12-14 08:00 | ENA | 0.09788563424142975 | -0.14 | -72.0 |
| 2026-12-17 08:00 | BEAMX | 0.0895346750622927 | -0.37 | -183.0 |
| 2026-12-18 08:00 | PIPPIN | 0.08888084574975925 | 0.19 | 93.0 |
