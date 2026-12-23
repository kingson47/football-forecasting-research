# Football Forecasting Research

A Python research platform that tests football forecasting models on data they have not seen yet. It is a research project: it places no bets. The source code is private.

## How it works

```mermaid
flowchart LR
    A[Football data API] --> B[Scheduled ingestion]
    B --> C[Data validation]
    C --> D[(SQLite stores)]
    D --> E[Models]
    E --> F[Stored predictions]
    F --> G[Time-aware evaluation against baselines]
    G --> H[Dashboard]
```

## Design choices

- **Time-based splits**, so a model is never trained on matches that happen after the ones it is tested on.
- **Prospective evaluation**: predictions are recorded before results are known and are not edited afterwards.
- **Separate offline and forward results**, so backtests are not presented as live evidence.
- **No automated betting.**

## Models under study

- League-prior model for the top five European leagues (frozen reference)
- Goals-based Poisson challenger
- International matches model
- Champions League cross-competition baseline

## Stack

Python, SQLite, React, Linux VPS

## Status

Forward results are still being collected, so no performance claims are made yet.
