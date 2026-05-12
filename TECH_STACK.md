# Technology Stack

> The "why" behind every technology choice in this system.

---

## Core Language — Python 3.11

**Why Python:** The financial data science ecosystem is Python-native. Libraries like `pandas`, `numpy`, and the Alpaca SDK are first-class citizens. Python's `subprocess` module enables clean multi-process bot management. The trade-off in raw execution speed is acceptable because our minimum trade interval is 60 seconds — far above the microsecond latency where compiled languages would matter.

---

## Brokerage API — Alpaca Markets

**Why Alpaca:** Commission-free trading with a clean REST + WebSocket API, a dedicated paper trading environment (identical to live), and a well-maintained Python SDK (`alpaca-py`). Alpaca supports fractional shares, extended hours data, and real-time market data — all critical for intraday strategies. The paper trading account mirrors live execution exactly, making validation results directly transferable.

---

## AI Decision Engine — OpenAI GPT-4.1-mini

**Why GPT-4.1-mini (not GPT-4o or Claude):** Three reasons:

1. **Speed** — The trading loop runs on a 60-second interval. GPT-4.1-mini responds in under 2 seconds consistently, well within the 8-second timeout budget.
2. **Cost efficiency** — At the volume of trade evaluations (potentially 100+ per day across 10 bots), GPT-4.1-mini delivers 90% of GPT-4o's reasoning quality at a fraction of the cost.
3. **JSON reliability** — GPT-4.1-mini produces clean, parseable JSON responses with very low hallucination rate when given a strict system prompt and low temperature (0.1).

**Why an LLM at all (vs. more rules):** Rule-based systems are brittle — they cannot account for context they were not explicitly programmed for. An LLM can reason about novel combinations of signals (e.g., "volume is surging but price is below VWAP and RSI is overbought — this looks like a distribution trap, not a breakout") in a way that would require hundreds of additional if-else conditions to replicate.

---

## Market Data — Alpaca Data API

**Why Alpaca Data (not Yahoo Finance / Alpha Vantage):** Alpaca's data API is co-located with the trading API — same credentials, same SDK, same latency profile. It provides real-time 1-minute and 5-minute bars with volume, which is the minimum granularity required for intraday strategies. Yahoo Finance and Alpha Vantage introduce unnecessary external dependencies and have rate limits that would throttle a 10-bot system.

---

## Notifications — Telegram Bot API

**Why Telegram (not SMS/Email):** Telegram delivers push notifications instantly on mobile with no per-message cost. The Bot API is simple (single HTTP POST), reliable (99.9%+ uptime), and supports rich HTML formatting — enabling clean, readable alert messages. SMS (Twilio) costs ~$0.008/message and would add up to $50+/month at trading alert volumes. Email has too much latency for time-sensitive alerts.

**Why not a web dashboard:** A Telegram bot is always-on, requires no browser, and delivers alerts proactively. A web dashboard requires the user to check it. For a trading system, push beats pull.

---

## Process Management — Python subprocess + nohup

**Why subprocess (not Docker / Celery / Kubernetes):** The system is designed for a single-machine deployment on a persistent Linux server. Docker adds operational overhead without meaningful benefit at this scale. `subprocess.Popen` gives full process isolation (each bot has its own memory space, its own crash boundary) with zero infrastructure cost. The launcher's health monitor handles auto-restart on crash.

---

## Technical Indicators — Custom (pandas + numpy)

**Why custom (not TA-Lib / pandas-ta):** Full control over calculation methodology and no external C library dependencies. All indicators (EMA, RSI, MACD, VWAP, ATR, Bollinger Bands) are implemented directly using `pandas` rolling operations and `numpy` — the same libraries already in the dependency tree. This eliminates version conflicts and makes the codebase portable.

---

## Logging — Python logging + file handlers

**Why file-based logging (not a logging service):** Each bot writes to its own dated log file in `/logs/`. This provides a complete audit trail of every decision, AI skip reason, order placement, and error — without external dependencies or cost. Log files are the ground truth for debugging and strategy improvement.

---

## Summary Table

| Layer | Technology | Alternative Considered | Reason for Choice |
|---|---|---|---|
| Language | Python 3.11 | Go, Rust | Ecosystem, speed sufficient |
| Brokerage | Alpaca Markets | Interactive Brokers, TD | Free API, paper trading, clean SDK |
| AI Engine | GPT-4.1-mini | GPT-4o, Claude 3.5 | Speed + cost + JSON reliability |
| Market Data | Alpaca Data API | Yahoo Finance, Polygon | Co-located, real-time, same SDK |
| Notifications | Telegram Bot | Twilio SMS, Email | Free, instant, mobile push |
| Process Mgmt | subprocess + nohup | Docker, Celery | Zero overhead, single machine |
| Indicators | pandas + numpy | TA-Lib, pandas-ta | No C deps, full control |
| Logging | Python logging | Datadog, Splunk | Free, portable, audit trail |

---

*Tech stack documented: May 2026 — Built by Ahmad*
