# batch 3 forward tests (2026-12-23)

## Rules (frozen 2026-11-21)

Forward tests frozen 2026-11-21 (paper only, never on the tickets; see LEDGER.md):
  OUTSIDE  after a BTC 'outside' day (daily candle sweeps the previous day's high AND low and closes inside it), go long
           the equal-weight basket of eligible coins for the next day (08:00 to 08:00 SGT). Costs 0.06% per side.
  OIFOLLOW the reverse of OIFADE (data-suggested): weekly basket long the 7 coins whose open-interest value rose most vs
           its 30-day norm, short the 7 where it fell most; portfolio engine with costs and funding.
Forward window: from 2026-11-22.
    python3 studies/batch3_forward.py

## Summary

| test | events | avg % | total % | backtest |
|---|---|---|---|---|
| OUTSIDE | 2 | -0.77 | -1.53 | +1.15%/event (old +1.31, 12m +0.74), ~1.4 events/month |
| OIFOLLOW | 30 | -0.076 | -2.56 | reverse of OIFADE (Sharpe -1.33 / -0.97 for the fade): data-suggested, unproven |

## Outside-day events

| outside day (SGT close) | basket next day % |
|---|---|
| 2026-11-28 | -4.24 |
| 2026-11-30 | 2.71 |
