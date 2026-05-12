# System Architecture

> **Showcase Only** — This document describes the high-level architecture. Internal logic, algorithms, and business rules are proprietary.

---

## System Overview

The system is composed of three layers: the **Execution Layer** (10 independent bot processes), the **Shared Intelligence Layer** (AI engine, risk manager, order manager), and the **Integration Layer** (Alpaca API, Telegram, logging).

---

## Full System Diagram

```mermaid
graph TB
    subgraph LAUNCHER["🚀 Master Launcher (launch_all_bots.py)"]
        L[Process Manager<br/>Health Monitor<br/>Auto-Restart]
    end

    subgraph BOTS["⚙️ 10 Strategy Bots (Independent Processes)"]
        B1[BOT 01<br/>🚀 Gap & Go]
        B2[BOT 02<br/>📐 Opening Range]
        B3[BOT 03<br/>📊 VWAP]
        B4[BOT 04<br/>📈 EMA Cross]
        B5[BOT 05<br/>🔄 RSI Reversion]
        B6[BOT 06<br/>💥 BB Squeeze]
        B7[BOT 07<br/>📰 News Catalyst]
        B8[BOT 08<br/>⚡ MACD Scalper]
        B9[BOT 09<br/>🧱 S/R Bounce]
        B10[BOT 10<br/>🌅 Pre-market]
    end

    subgraph SHARED["🧠 Shared Intelligence Layer"]
        AI[AI Engine<br/>GPT-4.1-mini<br/>Approve / Reject / Adjust]
        BASE[Base Bot Framework<br/>1-min Loop<br/>Position Manager]
        SCANNER[Market Scanner<br/>Pre-open Watchlist Builder]
        INDICATORS[Technical Indicators<br/>EMA · RSI · MACD<br/>VWAP · ATR · BB]
        RISK[Risk Manager<br/>Stop-Loss · Circuit Breaker<br/>Position Sizing]
        NOTIFY[Notifier<br/>Rate Limiter<br/>Priority Filter]
        MONITOR[Performance Monitor<br/>Bot Comparison<br/>Outperformer Detection]
    end

    subgraph INTEGRATIONS["🔌 External Integrations"]
        ALPACA[Alpaca Markets<br/>Paper Trading API<br/>Orders · Positions · Account]
        DATA[Alpaca Data API<br/>1-min Bars · 5-min Bars<br/>Snapshots · Quotes]
        GPT[OpenAI API<br/>GPT-4.1-mini<br/>Trade Analysis]
        TG[Telegram Bot<br/>Private Channel<br/>Real-time Alerts]
        LOGS[Log Files<br/>/logs/*.log<br/>Per-bot · Per-day]
    end

    L -->|spawns| B1
    L -->|spawns| B2
    L -->|spawns| B3
    L -->|spawns| B4
    L -->|spawns| B5
    L -->|spawns| B6
    L -->|spawns| B7
    L -->|spawns| B8
    L -->|spawns| B9
    L -->|spawns| B10

    B1 & B2 & B3 & B4 & B5 --> BASE
    B6 & B7 & B8 & B9 & B10 --> BASE

    BASE -->|candidate signal| AI
    BASE --> SCANNER
    BASE --> INDICATORS
    BASE --> RISK
    BASE --> NOTIFY

    AI -->|decision| BASE
    AI -->|analyze| GPT

    SCANNER -->|market data| DATA
    INDICATORS -->|price data| DATA
    BASE -->|orders| ALPACA
    BASE -->|account data| ALPACA

    NOTIFY -->|real alerts| TG
    NOTIFY --> LOGS
    MONITOR -->|reads equity| ALPACA
    MONITOR -->|digest| NOTIFY
```

---

## Daily Lifecycle

```mermaid
sequenceDiagram
    participant L as Launcher
    participant B as Bot (×10)
    participant S as Scanner
    participant AI as AI Engine
    participant A as Alpaca API
    participant T as Telegram

    Note over L,T: 9:00 AM ET — Pre-market scan
    L->>B: Wake up (all 10 bots)
    B->>S: Build today's watchlist
    S->>A: Fetch pre-market movers + volume
    S-->>B: Watchlist (top candidates)

    Note over L,T: 9:30 AM ET — Market open
    loop Every 60 seconds
        B->>A: Fetch 1-min + 5-min bars
        B->>B: Run strategy formula
        alt Signal detected
            B->>AI: Analyze trade (15+ data points)
            AI->>AI: GPT-4.1-mini evaluation
            alt Approved
                AI-->>B: ✅ Approve (+ adjustments)
                B->>A: Place order
                A-->>B: Order filled confirmation
                B->>T: Log trade (silent)
            else Rejected
                AI-->>B: ❌ Skip + reason
                B->>B: Log skip reason
            end
        end
        B->>B: Check stop-loss / target on open positions
    end

    Note over L,T: Hourly
    B->>A: Read account.equity
    B->>T: 📊 Hourly digest (real P&L)

    Note over L,T: 3:55 PM ET — End of day
    B->>A: Close all positions
    B->>A: Read final account.equity
    B->>T: 📋 EOD leaderboard (all 10 bots ranked)
```

---

## AI Decision Flow

```mermaid
flowchart TD
    A[Strategy Signal Generated] --> B{Risk/Reward ≥ 1.5:1?}
    B -- No --> SKIP1[❌ Skip — Poor R/R]
    B -- Yes --> C{Market closes in < 5 min?}
    C -- Yes --> SKIP2[❌ Skip — Too close to close]
    C -- No --> D[Build Market Context<br/>15+ data points]
    D --> E[Send to GPT-4.1-mini]
    E --> F{AI Decision}
    F -- Approved --> G{Adjustments?}
    G -- Stop/Target adjusted --> H[Apply AI adjustments]
    G -- No change --> I[Use original levels]
    H --> J[Apply size multiplier<br/>25% · 50% · 100%]
    I --> J
    J --> K[Place Order on Alpaca]
    K --> L[Confirm Fill]
    L --> M[Log with Order ID]
    F -- Rejected --> N[❌ Log skip reason<br/>Continue to next symbol]
```

---

## Component Responsibilities

| Component | File | Responsibility |
|---|---|---|
| Master Launcher | `launch_all_bots.py` | Spawns all 10 bots, monitors health, auto-restarts crashed bots |
| Base Bot | `shared/base_bot.py` | 1-minute trading loop, position management, stop-loss enforcement |
| AI Engine | `shared/ai_engine.py` | GPT-4.1-mini trade analysis, approve/reject/adjust decisions |
| Scanner | `shared/scanner.py` | Pre-market scan, watchlist construction |
| Indicators | `shared/indicators.py` | EMA, RSI, MACD, VWAP, ATR, Bollinger Bands |
| Notifier | `shared/notifier.py` | Telegram alerts, rate limiting, accuracy enforcement |
| Performance Monitor | `shared/performance_monitor.py` | Cross-bot comparison, outperformer detection |
| Config | `config/settings.py` | API credentials, risk parameters, timing constants |
| Bot 01–10 | `bots/bot0X_*.py` | Strategy-specific scan criteria, entry/exit rules |

---

*Architecture documented: May 2026 — Built by Ahmad*
