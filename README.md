<div align="center">

```
   ████████╗██████╗  █████╗ ██████╗ ███████╗
   ╚══██╔══╝██╔══██╗██╔══██╗██╔══██╗██╔════╝
      ██║   ██████╔╝███████║██║  ██║█████╗
      ██║   ██╔══██╗██╔══██║██║  ██║██╔══╝
      ██║   ██║  ██║██║  ██║██████╔╝███████╗
      ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝ ╚══════╝
```

# Trading Systems Toolkit

#### Strategy & execution simulator.
#### Backtest, replay, and stress-test trading logic offline.

[![Status](https://img.shields.io/badge/status-shipped-b9ff66?style=for-the-badge&labelColor=060607)](#)
[![Role](https://img.shields.io/badge/role-Engineer-b9ff66?style=for-the-badge&labelColor=060607)](#)
[![Stack](https://img.shields.io/badge/stack-TypeScript%20·%20Node-ededed?style=for-the-badge&labelColor=060607)](#)
[![Code](https://img.shields.io/badge/code-private-1f1f24?style=for-the-badge&labelColor=060607)](#)

</div>

---

> **TL;DR** — Toolkit for testing trading logic without touching real
> capital. Backtest against historical data, replay scenarios, stress-test
> edge cases.

---

## Overview

A simulator/backtester for trading strategies. Feeds historical or
synthetic market data into the same engine that runs in production,
producing a replayable trace of decisions, intents, and outcomes.

Designed to **share code with the production engine** — same policy, same
risk layer, just a different data source.

> This repository documents the system at the **architectural level**.
> Implementation code is private.

---

## My Role

> **Engineer.** Simulator design, data pipelines, scoring.

- Replay engine
- Historical and synthetic data loaders
- Decision trace + scoring
- Stress-test harness

---

## Architecture

```mermaid
flowchart LR
    HIST[Historical Data] --> FEED[Data Feed]
    SYN[Synthetic Generator] --> FEED
    FEED --> ENG((Trading Engine))
    ENG --> TRACE[(Trace Store)]
    TRACE --> SCORE[Scoring]
    SCORE --> REP[Report]

    style ENG fill:#b9ff66,stroke:#060607,color:#060607
```

---

## Capabilities

- **Replay against history** — backtest a strategy through real data
- **Synthetic stress** — generate adversarial market conditions
- **Decision trace** — every intent, decision, execution preserved
- **Scoring** — PnL, drawdown, slippage attribution

---

## Architectural Decisions & Tradeoffs

### 1. Same engine, different data source

The simulator runs the **same** policy and risk engine as production.
Anything that passes the sim has been exercised by real code paths.

### 2. Trace, then score

The simulator records a full decision trace. Scoring is a separate, pure
step. This makes attribution and debugging trivial.

### 3. Synthetic generators for edge cases

Real history can't cover every adversarial scenario. Synthetic generators
fill the gap deliberately.

---

## Engineering Invariants

- **Never** diverge sim engine from production engine
- **Never** discard a decision trace
- **Never** score before the trace is final

---

## Related Public Documents

- [`market-making-infra`](https://github.com/eldardzh/market-making-infra) — production engine the sim mirrors
- [`prop-trading-platform`](https://github.com/eldardzh/prop-trading-platform) — adjacent trading platform

---

<div align="center">

#### **Contact**
[**eldardzh.com**](https://eldardzh.com) · [**@EldarDissmay**](https://x.com/EldarDissmay) · **dissmay21@gmail.com**

<sub>© 2026 · Eldar D.</sub>

</div>
