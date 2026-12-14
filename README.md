# gold-strategy-engine
"TradingView Pine v6 indicator for gold: Fibonacci pivots, heatmap volume, multi-timeframe S/R and trendlines, confluence zones and a rules-based signal scanner."
# Unified Gold Strategy Engine (`UGS PRO+`)

**Pine Script Version:** `v6`  
**Chart Overlay:** `true`  
**Primary Asset Focus:** Gold (`GOLDM1!`, `XAUUSD`, `GC=F`) & Intraday/Swing Derivatives  

`UGS PRO+` is an all-in-one institutional market-structure and volume-absorption indicator built in Pine Script v6. It merges multi-timeframe (MTF) support/resistance, automated pivot-point levels, dynamic trendlines, Z-score volume heatmaps, and confluence order-block detection into a unified signal engine with automatic Stop-Loss (SL) and Take-Profit (TP) projections.

---

## Core Modules & Architecture

### 1. Multi-Speed Exponential Moving Averages (EMAs)
Plots four configurable EMAs to track micro-momentum, pullback zones, and macro trend bias:
* **EMA Fast (`5`):** Immediate momentum trigger (`#00E676` Green).
* **EMA Medium (`11`):** Short-term trend confirmation; crosses with EMA 5 to fire entries (`#00BCD4` Cyan).
* **EMA Pullback (`44`):** Intraday dynamic value/mean-reversion zone (`#FF9800` Orange).
* **EMA Baseline (`200`):** Macro trend filter (`#F44336` Red). Long signals require price above EMA 200; short signals require price below EMA 200.

### 2. Prime Liquidity Session Filter
Highlights high-volume trading windows and optionally restricts trade signals outside peak liquidity:
* **Default Window:** `1200–1700 UTC` (`5:30 PM – 10:30 PM IST`), Monday through Friday (`:23456`), capturing the London–New York session overlap and COMEX/MCX peak gold activity.
* **Signal Gate:** `Only Trigger Trades During Prime Window` (disabled by default) blocks BUY/SELL alerts outside the active session.

### 3. Heatmap Volume (`HMV`) Z-Score Engine
Normalizes raw volume against a rolling 610-bar baseline using standard deviation (`stdbar = (volume - SMA) / STDEV`) to color candles by institutional participation:
* **Extra High (`> 4.0σ`):** Extreme volume spike / climax (`#FF0000` Red in Heatmap mode).
* **High (`> 2.5σ`):** Institutional absorption threshold required to arm trade setups (`#FF7800` Orange).
* **Medium (`> 1.0σ`):** Above-average participation (`#FFCF03` Yellow).
* **Normal (`> -0.5σ`):** Standard market flow (`#A0D6DC` Light Teal).
* **Low (`≤ -0.5σ`):** Low-liquidity chop (`#1F9CAC` Dark Teal).
* Supports both **Heatmap** (intensity-based) and **Up/Down** (directional green/red) color modes.

### 4. Segmented Fibonacci Pivot Points
Computes classic Fibonacci pivot levels (`P`, `R1–R3`, `S1–S3`) and renders them as bounded horizontal segments (`#FFEA00` Bright Yellow) with mintick price labels:
* **Auto Timeframe Scaling:** Uses `1D` pivots on `≤ 15m` charts, `1W` pivots on `> 15m` intraday charts, `1M` on daily charts, and `12M` on higher timeframes.
* **EOD Settlement Option:** Toggle `Use Daily-based Values (EOD)` to align pivot calculations with exchange settlement closes.
* **History Control:** Retains up to `10` historical pivot sessions (`maxval = 50`) to prevent chart clutter.

### 5. Multi-Timeframe Support & Resistance (`MTF S/R`)
Detects confirmed swing highs and lows (`ta.pivothigh` / `ta.pivotlow` with `5` left / `5` right bars) across five timeframes without lookahead bias:
* **Major S/R (Solid Bold White):** `1D` (`width = 3`), `4H` (`width = 2`), and `1H` (`width = 2`).
* **Micro S/R (Translucent White):** `30M` and `15M` (`width = 1`).
* **Live Price Tags:** Displays right-aligned labels (`1D RES`, `4H SUP`, etc.) on the current bar.

### 6. Multi-Timeframe Trendline Engine
Automatically connects the two most recent swing highs (resistance trendlines in `#FF4081` Pink) and swing lows (support trendlines in `#00E676` Green), extending rays to the right:
* **Daily (`1D`):** Solid, `width = 3`
* **4-Hour (`4H`):** Solid, `width = 2`
* **2-Hour (`2H`):** Dotted, `width = 2`
* **1-Hour (`1H`):** Dashed, `width = 1`

### 7. Confluence Cluster Engine
Scans all active Fibonacci Pivot levels against all MTF S/R levels (`1D` through `30M`). Whenever two levels fall within **`±0.15%`** of each other (configurable from `0.05%` to `0.50%`), the script draws a dashed pink **Confluence Zone** box spanning the price band.

---

## Trade Execution Logic

Signals require a **two-step sequence** (Absorption Setup → Momentum Trigger) filtered by macro trend:

1. **Step 1 — High-Volume Absorption (Setup Registration):**
   * Price tests any Fibonacci Pivot (`P`, `S1–S3`, `R1–R3`) or MTF S/R level (`1D` to `15M`).
   * Candle prints **High Volume** (`stdbar >= 2.5`).
   * **Bullish Absorption:** Lower wick is at least `25%` of total candle range at support. Registers `SL = low - (0.2 × ATR(14))` and targets the next overhead Fibonacci Pivot (`TP`).
   * **Bearish Absorption:** Upper wick is at least `25%` of total candle range at resistance. Registers `SL = high + (0.2 × ATR(14))` and targets the next underlying Fibonacci Pivot (`TP`).
2. **Step 2 — EMA Crossover Confirmation (Trigger within 5 Bars):**
   * **BUY Signal:** Within `5` bars of Bullish Absorption, `EMA 5` crosses above `EMA 11` while `close > EMA 200` (and within the Prime Session if the filter is active).
   * **SELL Signal:** Within `5` bars of Bearish Absorption, `EMA 5` crosses below `EMA 11` while `close < EMA 200` (and within the Prime Session if the filter is active).
3. **Visual Projections:**
   * Plots `BUY` / `SELL` triangles, an entry summary callout box (`ENTRY`, `SL`, `TP`), and dotted projection lines extending `25` bars forward.

---

## Built-In Alerts

Configure TradingView alerts via **Add Alert → Condition → `UGS PRO+`**:

| Alert Title | Trigger Condition |
| :--- | :--- |
| **Strategy Long Alert** | Bullish absorption at support/pivot + EMA 5/11 bullish crossover (`close > EMA 200`) |
| **Strategy Short Alert** | Bearish absorption at resistance/pivot + EMA 5/11 bearish crossover (`close < EMA 200`) |
| **Extra High Vol Bar** | Volume Z-score exceeds `4.0σ` (`thresholdExtraHigh`) |
| **High Vol Bar** | Volume Z-score exceeds `2.5σ` (`thresholdHigh`) |

---

## Installation

1. Open **TradingView** and launch the **Pine Editor** at the bottom of the screen.
2. Delete any placeholder code and paste the full `UGS PRO+` v6 script.
3. Click **Save** and select **Add to chart**.
4. Open the indicator's **Settings (gear icon)** to toggle individual timeframes, adjust the UTC session window for your broker's feed, or enable `Only Trigger Trades During Prime Window`.
