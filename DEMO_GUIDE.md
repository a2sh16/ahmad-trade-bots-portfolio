# Demo Guide — 5-Minute Walkthrough Script

> Use this script for a Loom recording, investor demo, or portfolio video.
> Estimated time: 4–5 minutes. No implementation details revealed.

---

## Setup Before Recording

- [ ] Open Alpaca paper trading dashboard — show account overview
- [ ] Open Telegram — show your private trading bot chat
- [ ] Have terminal open with `tail -f logs/launcher_bot03_*.log` running
- [ ] Have the ARCHITECTURE diagram open in browser
- [ ] Record during market hours (9:30 AM–3:55 PM ET) for live action

---

## Script

### [0:00–0:30] Hook — The Problem

> *"Most retail traders fail not because they don't know strategies — they fail because they can't execute them with discipline, speed, and consistency across multiple setups simultaneously. I built a system to solve that."*

**Show:** The METRICS.md leaderboard (or live Alpaca dashboard)

---

### [0:30–1:30] The System — What It Is

> *"This is a fleet of 10 autonomous trading bots, each running a different proven intraday strategy, all operating in parallel on my Alpaca paper trading account. Each bot gets $10,000 to work with. The goal: double it to $20,000. The fastest strategy wins more capital."*

**Show:** The README strategy table — scroll through all 10 bots

> *"But here's what makes this different from a simple rule-based bot — every single trade goes through an AI brain before it gets placed."*

---

### [1:30–2:30] The AI Engine — The Differentiator

> *"Before any bot fires an order, it sends a full market dossier to GPT-4.1 — price action, volume, EMA trend, RSI, MACD, VWAP, Bollinger Bands, ATR, time of day, risk/reward ratio — 15+ data points. The AI reviews the setup and either approves it, rejects it, or adjusts the stop-loss and target."*

**Show:** The AI Decision Flow diagram from ARCHITECTURE.md

> *"The AI can override the strategy formula entirely. If the broader market context says the setup is a trap — it skips the trade. No blind rule-following."*

**Show:** A log file entry showing `AI SKIP | NVDA | Entry price below VWAP, weak buying interest`

---

### [2:30–3:30] Live in Action — The Trading Loop

> *"The bots run a 60-second loop during market hours. Every minute, they check their watchlist, evaluate signals, consult the AI, and manage open positions."*

**Show:** Live terminal with bot log scrolling — highlight AI decisions

> *"Risk management is hardcoded — $100 maximum risk per trade, stop-loss on every position, daily circuit breaker if losses exceed 2%. The system protects capital first."*

---

### [3:30–4:15] Notifications — Real Data Only

> *"I get Telegram alerts on my phone — but only the ones that matter. No per-trade spam. Just circuit breakers, outperformer alerts when one bot is significantly beating the others, profit milestones, and an end-of-day leaderboard."*

**Show:** Telegram chat — scroll through real alert messages

> *"Every number in these messages is pulled directly from the Alpaca API. No estimates. No fake data. The account equity is the source of truth."*

---

### [4:15–5:00] The Goal — Where This Goes

> *"We're in paper trading validation right now. Once the best strategy proves itself — doubles the $10K allocation — I move it to a $50,000 live account targeting $1,000 profit per trading day."*

**Show:** METRICS.md milestone tracker

> *"10 bots. 10 strategies. One AI brain. The best one wins."*

**Show:** Final shot of Alpaca dashboard with all positions

---

## Key Talking Points (if Q&A)

**"Why not just use an existing trading bot platform?"**
> Existing platforms are either too simple (no AI layer) or too expensive (institutional-grade). This system is purpose-built for this specific capital allocation and risk profile.

**"How does the AI know what a good trade looks like?"**
> The AI is given a detailed system prompt defining the principles of sound intraday trading — risk/reward minimums, volume requirements, trend alignment, session timing. It applies these principles to the specific data it receives for each candidate trade.

**"What happens if the AI makes a bad call?"**
> The strategy formula acts as a first filter — the AI only sees setups that already pass the strategy's criteria. The AI is a second filter, not the only filter. And all positions have stop-losses, so maximum loss per trade is capped at $100.

**"Is this live money?"**
> Currently paper trading for validation. The architecture is identical to live trading — same API, same order types, same execution. Paper trading results directly inform the live deployment decision.

---

*Demo guide prepared: May 2026 — Built by Ahmad*
