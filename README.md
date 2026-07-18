# 🚀 The Ultimate Weapon

> A powerful **TradingView Pine Script v6** indicator that automatically identifies and draws **Support & Resistance Supply/Demand Zones** from both the current timeframe (LTF) and a higher timeframe (HTF).

---

## 📌 Features

* ✅ Automatic Support Zones
* ✅ Automatic Resistance Zones
* ✅ Higher Timeframe (HTF) Zone Detection
* ✅ Lower Timeframe (LTF) Zone Detection
* ✅ Pivot-based Supply & Demand Zones
* ✅ Custom Higher Timeframe Selection
* ✅ Auto Delete Old Zones
* ✅ Strongest Zone Mode
* ✅ Fully Customizable Inputs
* ✅ Lightweight & Fast

---

## 📷 What It Does

The indicator detects swing highs and swing lows using pivot points and converts them into **Supply (Resistance)** and **Demand (Support)** zones.

It can display:

* **Current Timeframe Zones (LTF)**
* **Higher Timeframe Zones (HTF)**

This helps traders identify:

* Major support areas
* Major resistance areas
* Institutional buying/selling zones
* Potential reversal points
* High-probability trade locations

---

## ⚙️ Inputs

| Input                | Description                                           |
| -------------------- | ----------------------------------------------------- |
| Pivot Length         | Number of candles used to detect swing highs/lows     |
| Higher TF            | Timeframe used for HTF zones (default: 60 Minutes)    |
| Show LTF Zone        | Show current timeframe zones                          |
| Show HTF Zone        | Show higher timeframe zones                           |
| Auto Delete Old Zone | Removes previous zones when a new one is created      |
| Only Strongest Zone  | Displays only the latest support and resistance zones |

---

## 🎨 Zone Colors

### Lower Timeframe (LTF)

* Gray Zones
* Used for nearby support and resistance

### Higher Timeframe (HTF)

* Orange Zones
* Represents stronger institutional supply and demand areas

---

## 📈 How It Works

### Resistance Zone

When a pivot high is detected:

* Upper boundary = Candle High
* Lower boundary = Candle Body High

A resistance box is drawn automatically.

---

### Support Zone

When a pivot low is detected:

* Upper boundary = Candle Body Low
* Lower boundary = Candle Low

A support box is created automatically.

---

### Higher Timeframe Logic

The script requests OHLC data from a higher timeframe using TradingView's `request.security()` function.

It then:

* Detects HTF pivot highs
* Detects HTF pivot lows
* Draws larger supply and demand zones
* Extends zones further into future candles

This allows traders to combine macro and micro market structure.

---

## 💡 Best Use Cases

This indicator works well for:

* Forex
* Stocks
* Crypto
* Commodities
* Indices
* Futures

---

## 📊 Recommended Timeframes

### Scalping

* 1 Minute
* 3 Minute
* 5 Minute

HTF:

* 15M
* 30M

---

### Intraday

* 5 Minute
* 15 Minute

HTF:

* 1H
* 4H

---

### Swing Trading

* 1 Hour
* 4 Hour

HTF:

* Daily
* Weekly

---

## 📖 How to Use

1. Open **TradingView**.
2. Open the **Pine Editor**.
3. Paste the script into the editor.
4. Click **Save**.
5. Click **Add to Chart**.
6. Adjust the indicator settings:

   * Choose the Pivot Length.
   * Select your preferred Higher Timeframe.
   * Enable or disable LTF and HTF zones.
   * Turn on **Auto Delete** if you only want recent zones.
   * Enable **Only Strongest Zone** to reduce chart clutter.
7. Use the plotted zones as potential support and resistance areas for your trading strategy.

---

## 🎯 Trading Tips

* Buy near strong demand zones after confirmation.
* Sell near strong supply zones after confirmation.
* Combine the indicator with trend analysis.
* Use candlestick confirmations before entering trades.
* HTF zones generally carry more significance than LTF zones.
* Avoid trading solely based on zones without proper risk management.

---

## 🔧 Requirements

* TradingView
* Pine Script Version 6

---

## 📜 License

This project is provided for educational and personal use. Modify and improve it as needed.

---

## ⚠️ Disclaimer

This indicator is intended for educational and analytical purposes only. It does not provide financial advice or guarantee profitable trades. Always perform your own analysis and apply sound risk management before making trading decisions.
#