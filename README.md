# Ahmad's AI Trading Bot System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![Alpaca](https://img.shields.io/badge/Alpaca-Markets-yellow?style=for-the-badge&logo=alpaca&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991?style=for-the-badge&logo=openai&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Status](https://img.shields.io/badge/Status-Live%20Paper%20Trading-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)

**10 autonomous AI-powered intraday trading bots running in parallel on Alpaca Markets.**
*Each bot runs its own strategy, scans the market at open, and trades every minute — guided by a GPT-4.1 decision engine.*

[View Architecture](#architecture) · [Tech Stack](#tech-stack) · [Strategy Overview](#strategies) · [Notifications](#notifications)

</div>

---

## The Problem

Intraday trading requires:
- Constant market monitoring across dozens of tickers
- Split-second decision making based on multiple technical signals
- Strict risk management with stop-losses on every position
- Emotional discipline to skip bad setups and cut losses fast

No human can do all of this simultaneously across 10 different strategies, 6.5 hours a day, every trading day.

---

## The Solution

A fleet of **10 fully autonomous trading bots**, each hardcoded with a distinct intraday strategy, all powered by the same **AI decision engine**. The system:

1. **Scans** the full market pre-open (9:00–9:30 AM ET) to build a fresh watchlist every day
2. **Monitors** every symbol on a 1-minute interval throughout the trading session
3. **Consults the AI brain** before every single trade — feeding it 15+ technical indicators, volume data, price action, and market context
4. **Places orders** only when the AI confirms genuine edge
5. **Manages risk** with automatic stop-losses, profit targets, and a daily circuit breaker
6. **Reports** real-time performance to Telegram — no fake data, ever

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   MASTER LAUNCHER                        │
│         Spawns & monitors all 10 bot processes          │
└──────────────────────┬──────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
  ┌──────────┐   ┌──────────┐   ┌──────────┐
  │  BOT 01  │   │  BOT 05  │   │  BOT 10  │  ... (×10)
  │ Gap & Go │   │   RSI    │   │Pre-market│
  └────┬─────┘   └────┬─────┘   └────┬─────┘
       │              │              │
       └──────────────┼──────────────┘
                      ▼
          ┌───────────────────────┐
          │    SHARED FRAMEWORK   │
          │  ┌─────────────────┐  │
          │  │  AI ENGINE      │  │
          │  │  GPT-4.1-mini   │  │
          │  │  Approve/Reject │  │
          │  │  Adjust trades  │  │
          │  └────────┬────────┘  │
          │           │           │
          │  ┌────────▼────────┐  │
          │  │  BASE BOT       │  │
          │  │  Order Manager  │  │
          │  │  Risk Engine    │  │
          │  │  1-min Loop     │  │
          │  └────────┬────────┘  │
          └───────────┼───────────┘
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │  ALPACA  │  │ TELEGRAM │  │  LOGGER  │
  │  Paper   │  │  Alerts  │  │  Files   │
  │  API     │  │  @Bot    │  │  /logs/  │
  └──────────┘  └──────────┘  └──────────┘
```

---

## Strategies

| # | Bot | Strategy | Core Signal | Session |
|---|-----|----------|-------------|---------|
| 1 | 🚀 Gap & Go | Momentum | Pre-market gap + volume surge | First 30 min |
| 2 | 📐 Opening Range | ORB | First 15-min range breakout | Morning |
| 3 | 📊 VWAP | Reclaim/Rejection | Price crosses VWAP with volume | All day |
| 4 | 📈 EMA Cross | Trend | EMA 9/21 crossover + volume | Morning |
| 5 | 🔄 RSI Reversion | Mean Reversion | RSI extreme + reversal candle | Morning |
| 6 | 💥 BB Squeeze | Volatility | Bollinger squeeze then expansion | All day |
| 7 | 📰 News Catalyst | Momentum | High-impact news + price action | First 30 min |
| 8 | ⚡ MACD Scalper | Trend | MACD crossover in trend direction | Morning |
| 9 | 🧱 S/R Bounce | Support/Resistance | Price bounces off key levels | All day |
| 10 | 🌅 Pre-market | Breakout | Break of pre-market high/low | First 30 min |

---

## The AI Decision Engine

Every candidate trade is evaluated by **GPT-4.1-mini** before execution. The AI receives:

| Input Category | Data Points |
|---|---|
| Price Action | Open, high, low, close, last 5 candles |
| Volume | Last bar volume, average volume, volume ratio |
| Trend | EMA 9, EMA 21, trend direction |
| Momentum | RSI 14, MACD histogram, signal line |
| Volatility | ATR 14, Bollinger Band width and position |
| Levels | VWAP, swing high/low, distance to resistance |
| Context | Time of day, trading session, risk/reward ratio |

The AI can **approve**, **reject**, or **adjust** any trade. It will override the strategy formula if the broader context says the setup is weak.

---

## Risk Management

Every bot enforces a strict risk framework — hardcoded, never bypassed:

- **$100 max risk per trade** (1% of $10K allocation)
- **Minimum 1.5:1 risk/reward** required before any trade
- **Stop-loss on every position** — set at order placement
- **Daily circuit breaker** — bot halts if daily loss exceeds 2%
- **No trades in last 5 minutes** before market close
- **No trades during midday chop** (11 AM–2 PM ET) unless exceptional

---

## Notifications

Real-time alerts via a private **Telegram bot**. Accuracy-first — every number pulled directly from Alpaca API:

| Alert | Trigger |
|---|---|
| 🚨 Circuit Breaker | Bot hit daily loss limit |
| ⭐ Outperformer | A bot is 20%+ above the average |
| 🎯 Milestone | $500, $1K, $2K, $5K profit crossed |
| 📊 Hourly Digest | Top performer + real portfolio P&L |
| 📋 EOD Leaderboard | Full ranking of all 10 bots at 3:55 PM ET |

---

## Screenshots

> *Screenshots will be added after first live trading session*

| Dashboard | Telegram Alert | EOD Leaderboard |
|---|---|---|
| `SCREENSHOTS/dashboard.png` | `SCREENSHOTS/telegram_alert.png` | `SCREENSHOTS/eod_leaderboard.png` |

---

## Setup

> **This is a proprietary system. Source code is not publicly available.**
> For licensing or partnership inquiries, contact the author.

**Requirements (for reference):**
- Python 3.11+
- Alpaca Markets account (paper or live)
- OpenAI API key
- Telegram bot token

---

## Performance Tracking

See [METRICS.md](METRICS.md) for live performance benchmarks.

---

## Disclaimer

This system is built for educational and research purposes on a paper trading account. Past paper trading performance does not guarantee future live trading results. Always trade responsibly.

---

<div align="center">

**Built by Ahmad** · *May 2026* · Powered by Alpaca + GPT-4.1 + Telegram

*This repository is a portfolio showcase. All source code is proprietary.*

</div>
