# Akhmad Rafiudin

**Workflow Automation Developer & Crypto/Web3 Research Analyst**

I build practical Python bots and data tools that ship as verifiable public code — API integrations, web scrapers, scheduled jobs, and Solana DEX data bots. Every project below is a real, working repository with a test suite.

## Featured Projects

### Solana DEX Pre-Flight Risk Verdict & Data Bot
Paper-trading data bot for Solana DEX (PumpSwap) with a RugCheck-based verdict gate (SAFE / CAUTION / RISKY), live liquidity and top-10 holder concentration checks, and trailing-breakeven exits. Runs on GitHub Actions + cron.
- [thejabrics-jpg/hermes-paper-bot](https://github.com/thejabrics-jpg/hermes-paper-bot)

### High-Speed Streaming CSV Reader
A fast, dependency-free CSV reader in JavaScript that returns exactly the same answers as csv-reader 1.0.0 — including broken CSV handling — at roughly 5.8x the speed. Single-pass, slice-based scanner.
- [thejabrics-jpg/csv-reader-speed-01](https://github.com/thejabrics-jpg/csv-reader-speed-01)

### Deterministic Sokoban Pathfinding Solver
A push-optimal Sokoban solver that splits levels into rooms, solves each with push-level BFS plus player-reachability pruning, and stitches solutions together. Scores 1,000,000 (push optimum) on the practice set.
- [thejabrics-jpg/sokoban-solver-01](https://github.com/thejabrics-jpg/sokoban-solver-01)

### Zero-Dependency PNG Compression Pipeline
Lossless PNG recompression for 1280x720 RGBA screenshots: per-image colour-form screening, per-row filter selection, and zlib level 9. Scores 705.452 / 1,000,000 (baseline 420.399), 8/8 exact lossless, in 12.3s for 8 instances.
- [thejabrics-jpg/png-squeeze-01](https://github.com/thejabrics-jpg/png-squeeze-01)

## Available for Fixed-Price Sprints on Contra

I take fixed-price sprints on [Contra](https://contra.com/thejabrics_vsctixn6):

- **Python Automation Sprint — $120 fixed, 5 days**: Python 3.12 script/bot, API integration, Excel/CSV processing, web scraping, README, 1 live test run, 1 revision.
  https://contra.com/s/RlbvPWEN-python-automation-sprint
- **Solana DEX Data Bot — $250 fixed, 7 days**: DexScreener live price/liquidity, top-10 holder concentration, structured SAFE/CAUTION/RISKY verdict, Telegram/webhook alerts, README, 1 revision.
  https://contra.com/s/33Xvb7AZ-solana-dex-data-bot

Scope: data, analytics, and alerts only — no trade execution, no fund custody, no private keys, and no financial advice.
