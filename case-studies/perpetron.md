# Perpetron

A personal research project. It paper-trades on real market data. It's not a service, and nothing here is investment advice.

The real app runs on a private server that only I can reach, so there's no public link to it. To see how it works, try the [interactive demo](https://claude.ai/artifact/H84ZEPFyBdpbTy2nZVksgu). It's a replica with sample data, and it includes a two-minute guided tour that follows one trade from the AI's idea to the audit log.

## The question

Do an AI's trading calls on crypto perpetual futures beat simple rules? Backtesting can't answer that, because a language model has already seen historical prices. So Perpetron only judges the AI on live data as it arrives.

## How it works

Every hour, on seven Binance perpetual pairs:

1. Rule-based templates look for trade setups.
2. The AI decides whether to take each setup.
3. Code checks the trade against a fixed set of risk limits. The AI can't see or change these limits.
4. The trade is simulated on paper.
5. A separate shadow account takes every setup regardless of what the AI said. The difference between the two accounts shows what the AI's judgement is worth.

Strategies only change through recorded experiments, with the pass criteria written down before each test runs.

In the current version, the AI also proposes the strategy for each pair. It has to write the strategy as a rule set that code can backtest and run, and code still decides position size and enforces the limits.

## Safety

Live trading only starts for a strategy that has passed its tests on paper, and only after I approve it. Even then there's a capital cap, daily and total loss limits and a kill switch, and every position has a stop on the exchange. The exchange API key can trade but can't withdraw, and it only works from the server's IP address. Every decision is stored, so any trade can be reconstructed later.

## How it's built

Python, Postgres and Streamlit, running on a small private server. Claude Code built it from a PRD and technical plan that I wrote. The repo has over 180 test files, and the database enforces the governance rules itself, so a bug can't quietly skip them.

Paper trading runs around the clock. The live stage hasn't started yet.
