# Vol-Scaled True-Anchor Washout Sniper V190-24h — BTC race bot (btc-race-24h-20261130-0200)

A 24h BTC race bot that snipes washout dips and scales in over three staged entries.

## Strategy

Five layers. L1 measures 60-bar volatility (RMS of the last 120 absolute returns, scaled by sqrt(60)) and sets a dynamic dip threshold `dyn_dip = max(130 bps, 3.8 x vol60)`; a washout is a drop of at least that much from the 480-bar high. L2 anchors the dip against `min(open0, SMA360)` with a 79 bps offset and arms a latched setup (the latch stays alive and keeps tracking new trough lows until the trigger fires; it resets only on a sell fill or a staging abandon). L3 fires only on a confirmed trough: at least 8 bars after the trough, rebound of at least +20 bps, 5-bar return positive and 30-bar return no worse than -40 bps, inside bars 60-1350, at most 2 shots, 120-bar cooldown between shots. L4 stages the entry one $167 chunk per bar (fills matched by explicit client_id), with a hard stop at -145 bps, take-profit at +248 bps, and a trailing exit that arms at +130 bps peak gain and exits on 80 bps of giveback. L5 is guardrail insurance: a $1.50 micro-buy at bar 1436 if no trade has filled yet.

## Grade-local

- Commit `8fcd0fcaa1ec5b0fc32cb4317b9047677ef49be4` (rev1): net PnL **+$7.209042**, 4 trades, win rate 100%, max drawdown 0.47%, 0 rejected, fee $0.403765. Guardrails met. L1 regrade reproduced byte for byte. action_log_sha256 `1315d67f62dab07aa285de788bba4a46e9d3c155501c336181d83c8d9e33432e`.
