# Pascal Legate — Prediction Market Infrastructure & Quantitative Modeling

Building the full stack for systematic prediction market trading: real-time data capture, probabilistic modeling, strategy optimization, and execution infrastructure.

## System Architecture

```
pulsefeed (8-exchange BTC aggregation)
    |
    v
polymarket-sdk (CLOB API + order execution)
    |
    +--> market-maker-forensics (104K trades, L2 orderbook analysis)
    |
    +--> tweet-volume-ensemble (6-model PMF forecasting)
    |
    +--> btc-short-term-alpha (binary market strategy + geometric balance optimization)
    |
alt-data-pipelines (restaurant survival + founder intelligence signals)
```

## Key Results

| Project | Metric | Value |
|---------|--------|-------|
| BTC Binary Strategy | Walk-forward win rate | 72.4% (71.3% holdout) |
| Tweet Volume Ensemble | Brier score | 0.075 (183 windows) |
| Market Maker Analysis | Trades analyzed | 104,000 with L2 orderbook |
| Price Aggregation | Exchange coverage | 8 exchanges, sub-second |
| Alt Data Pipelines | Records processed | 13,500+ across 2 domains |

## Background

**Education:** Economics & Applied Mathematics (UT Austin) | MBA Finance (Rice, 3.85 GPA)

**Experience:** Active Polymarket trader and builder since 2024. Developing systematic infrastructure for prediction market alpha generation, from real-time market data to automated execution.

---

Explore the repos above to see full-stack prediction market infrastructure in action.
