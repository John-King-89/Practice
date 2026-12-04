# SOXL / SOXS Combined Signal Strategy

## Instruments
- **SOXL**: Direxion 3x Bull Semiconductor ETF
- **SOXS**: Direxion 3x Bear Semiconductor ETF
- These are inverse pairs — one gains when the other drops

## Account
- Use the agentic-allowed cash account only (see config/risk_config.json)
- NEVER trade on the margin account

## Signal Framework

Three independent signal systems scored together. Each contributes +1 when active.
Score range: 0–3 per side. Higher = stronger conviction.

### 1. Momentum (MACD 12/26/9)
- **SOXL +1**: MACD histogram > 0 AND widening (current > previous bar)
- **SOXS +1**: MACD histogram < 0 AND deepening (current < previous bar)
- Neutral: histogram flat or narrowing

### 2. Mean-Reversion (RSI 14)
- **SOXL +1**: RSI was below 30 within the last 3 bars AND current RSI > 30 (oversold bounce)
- **SOXS +1**: RSI was above 70 within the last 3 bars AND current RSI < 70 (overbought fade)
- **SOXL +1 (alt)**: RSI crosses above 50 from below (momentum shift bullish)
- **SOXS +1 (alt)**: RSI crosses below 50 from above (momentum shift bearish)
- Only one RSI signal per side per scan (no double-counting)

### 3. Trend (SMA 20, daily close)
- **SOXL +1**: SOXL daily close > SMA(20)
- **SOXS +1**: SOXL daily close < SMA(20)
- Use SOXL's SMA(20) as the reference for both sides

## Alert Levels

| Score | Level    | Action                              |
|-------|----------|-------------------------------------|
| 1     | WATCH    | One signal aligned — monitor closer |
| 2     | ALERT    | Two signals aligned — prepare entry |
| 3     | STRONG   | All three aligned — high conviction |

## Position Rules
- **Max position**: 90% of buying power (keep ~$10 cash buffer)
- **Stop-loss**: -8% from entry price
- **Take-profit**: RSI > 75 on the held side, or score flips to 2+ on opposite side
- **No hold overnight if score = 0** on the held side (exit to cash at close)
- **Cash when conflicting**: if both sides score 1, stay cash
- **One position at a time**: never hold SOXL and SOXS simultaneously

## Risk Guards
- **VIX > 30**: reduce position to 50% of normal, or stay cash
- **Daily loss > 15%**: halt trading for remainder of day
- **Account below $75**: kill switch — all cash, no new trades until manual review

## Scan Cadence
- Every 30 minutes during market hours (9:30 AM – 4:00 PM ET)
- Use daily bars for SMA/trend, hourly bars for intraday momentum/RSI reads
- Alert on level changes only (don't repeat same alert)

## Alert Format
```
[SOXL/SOXS SIGNAL] <LEVEL>
Score: SOXL <n>/3  |  SOXS <n>/3
  Momentum (MACD):    <SOXL|SOXS|NEUTRAL> — histogram <value>
  Mean-Rev (RSI):     <SOXL|SOXS|NEUTRAL> — RSI <value>
  Trend (SMA20):      <SOXL|SOXS|NEUTRAL> — price <price> vs SMA20 <sma>
Price: SOXL $<x>  |  SOXS $<x>
VIX: <value>
Action: <recommendation>
```
