# SuperTrend Alert — MQL4 Script

A MetaTrader 4 script that computes the **SuperTrend indicator** natively each cycle by calculating ATR-based upper and lower bands around the current close, applying the standard SuperTrend flip logic via `WasAbove` persistent boolean state, and firing buy or sell signal alerts when price crosses through the SuperTrend line — using `PrevSuperTrend` global state to maintain the prior cycle's SuperTrend value for band-flip continuity across loop iterations.

---

## Overview

The SuperTrend indicator, popularized by Olivier Seban in his book *Tout le Monde Peut Gagner en Bourse*, is a trend-following overlay that plots a dynamic support/resistance line that alternates between trailing below price (bullish phase) and trailing above price (bearish phase). Unlike moving averages, the SuperTrend flips its position discretely when price crosses through it — producing cleaner, more decisive directional signals. The line is constructed using ATR to define the band width: the basic upper band is `close + Multiplier × ATR` and the basic lower band is `close − Multiplier × ATR`. The final SuperTrend value uses the prior SuperTrend to enforce continuity: in a bullish phase, the SuperTrend trails at `MathMax(basicLowerBand, PrevSuperTrend)`; in a bearish phase it trails at `MathMin(basicUpperBand, PrevSuperTrend)`. This ensures the line never regresses against the trend direction — it can only move in the direction that tightens the trail. This script monitors SuperTrend flip events in real time via the `WasAbove` boolean and fires alerts the moment a directional transition is confirmed.

---

## Features

- **Native SuperTrend computation** — `atr = iATR(TradeSymbol, Timeframe, ATRPeriod, 0)`; `basicUpperBand = iClose(..., 1) + ATRMultiplier × atr`; `basicLowerBand = iClose(..., 1) − ATRMultiplier × atr`
- **Prior-state continuity enforcement** — `superTrend = WasAbove ? MathMax(basicLowerBand, PrevSuperTrend) : MathMin(basicUpperBand, PrevSuperTrend)` — the `WasAbove` flag determines which band is active and `MathMax/Min` with `PrevSuperTrend` prevents band regression
- **Strict flip detection** — `WasAbove && currentClose < superTrend` → **Sell Signal**; `!WasAbove && currentClose > superTrend` → **Buy Signal** — both require prior-state disagreement with current position
- **`WasAbove` and `PrevSuperTrend` persistent state** — both globals updated unconditionally at cycle end; `WasAbove = isAbove` and `PrevSuperTrend = superTrend` maintain continuity across the full session
- **SuperTrend value in alert message** — `AlertSuperTrend()` includes `"SuperTrend Value: %.5f"` via `StringFormat()` for immediate level reference
- **Three notification channels:** sound alert, email, and mobile push
- **Lightweight loop** — polls once per minute (`Sleep(60000)`)
- All flip events logged to the MT4 **Experts** tab with SuperTrend value and timeframe

---

## How It Works

1. Every minute, `iATR()` computes volatility; upper and lower basic bands constructed from bar-1 close
2. `superTrend` computed using `WasAbove` flag and `MathMax/Min(band, PrevSuperTrend)`
3. `isAbove = currentClose > superTrend`; flip conditions evaluated via `WasAbove`:
   - `WasAbove && !isAbove` → **Sell Signal Detected**
   - `!WasAbove && isAbove` → **Buy Signal Detected**
4. `WasAbove = isAbove` and `PrevSuperTrend = superTrend` updated at cycle end

---

## Input Parameters

| Parameter       | Type            | Default     | Description                                         |
|-----------------|-----------------|-------------|-----------------------------------------------------|
| `TradeSymbol`   | string          | `EURUSD`    | Symbol for analysis                                 |
| `Timeframe`     | ENUM_TIMEFRAMES | `PERIOD_H1` | Timeframe for analysis                              |
| `ATRPeriod`     | int             | `14`        | ATR period for band width calculation               |
| `ATRMultiplier` | double          | `3.0`       | Multiplier applied to ATR for band width            |
| `EnableAlerts`  | bool            | `true`      | Fire an on-screen/sound alert                       |
| `EnableEmail`   | bool            | `false`     | Send an email notification                          |
| `EnablePush`    | bool            | `false`     | Send a mobile push notification                     |

---

## Alert Message Format

```
Buy Signal detected on EURUSD (Timeframe: PERIOD_H1)
SuperTrend Value: 1.08145
```

---

## Installation

1. Copy `SuperTrend_Alert_001.mq4` to `MQL4/Scripts/` in your MT4 data folder
2. Compile in MetaEditor (F7)
3. Drag onto any chart from Navigator → Scripts
4. Configure inputs and click **OK**

---

## Requirements

- MetaTrader 4 (`#property strict` compatible build)
- MQL4 compiler (MetaEditor)

---

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
