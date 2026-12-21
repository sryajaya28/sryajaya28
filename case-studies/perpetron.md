# Perpetron: an AI that makes trading calls, and a system that refuses to trust them

> Personal research project. Paper trading on real market data; no service is offered to anyone. Nothing here is investment advice.

## The problem

AI tools will happily tell you whether to take a trade. What they can't tell you is whether listening to them helps. A language model has already seen past prices, so backtesting its calls isn't honest, and a few lucky weeks look exactly like skill.

I wanted evidence I would trust with my own money on one question: do an AI's calls on crypto perpetual futures beat plain rules? I also wanted a system where the AI can never override my risk rules, even when it's confidently wrong.

## How it works

The system runs hourly on Binance USDT-M perpetuals (BTC, ETH, SOL, BNB, XRP, HYPE, XAUT) and has gone through two designs.

**Version 1: the AI as a filter.**

1. Rule-based templates find trade setups. Every price, stop and target comes from code.
2. The AI says take or skip for each setup, with a thesis and evidence.
3. A deterministic policy check enforces my **Trading Constitution**, a versioned set of limits the AI can't see or change.
4. Accepted trades are simulated on paper, replayed from closed bars, idempotent and fail-closed.
5. A **shadow account** takes every setup without asking the AI. The gap between the two accounts is the measured value of the AI's decisions, judged only on new data.
6. Strategies change only through registered experiments and walk-forward validation with gates locked before each study.

**Version 2: the AI as strategist, code as referee.** The AI now proposes each pair's strategy and its entry and target prices, but it must write every strategy as an executable rule spec. Code backtests that spec on history and forward-tests it daily, ranks ideas by expected value after costs, sizes every trade and enforces the constitution. Once a day, the AI reviews its own trade journal.

## Safety by design

The plan reaches small live trading in three stages: paper, a one-week testnet software check, then small live only for strategy versions that pass the gates.

- **The AI never holds the controls.** It can't see the constitution, account size or any key, and never touches the exchange.
- **Gates before money.** Pre-registered validation (walk-forward testing, a trial registry, deflated Sharpe ratio, a one-look holdout), then my explicit promotion.
- **Hard limits on live.** A capital cap, daily and total loss limits, isolated margin only, a kill switch, and an exchange-side stop and target on every position.
- **A key that can't steal.** Trade-only, no withdrawals, restricted to the server's IP.
- **Everything is reconstructable.** Every decision can be rebuilt from stored records, and database triggers enforce the governance rules so a bug can't quietly skip them.
- **Private by default.** The dashboard runs on a private network with no public ports.

## Product thinking

- **Measure the thing you actually care about.** The question wasn't "is the AI profitable" but "does the AI add value over plain rules". The shadow account turns that into a number.
- **Pre-register, then look.** Validation gates are locked before each study, so results can't be tuned to look good afterwards.
- **Let evidence say no.** Live trading starts only when a strategy passes. The system is designed to refuse, and a refusal is a valid result.
- **Change the design when the evidence says so.** Version 1 showed that setup supply, not the AI, limited how many trades happened. Version 2 moved to 15-minute candles and let the AI propose strategies, while keeping code in control of sizing and limits.

## How it was built

Built entirely by Claude Code from my specs: a full PRD with hypotheses and pass criteria, the Trading Constitution, 18 live-execution requirements, and a technical plan with itemized tasks.

- Each session starts from three small docs capped at about 6,000 tokens by a test, and rewrites the state doc instead of appending to it.
- Every "done when" gets a test, and guard tests are checked by deliberately breaking the code. 180+ test files, 22 schema migrations, CI on every push.
- Sessions commit on their own when checks pass, but must stop and ask before anything that spends money, places real orders or touches accounts.

**Stack:** Python 3.12, Postgres with plain SQL, Streamlit, on a small VPS on a private network.

## Status

The paper loop runs 24/7 on a server, on the version 2 desk. The learning and live stages haven't started; live trading begins only for a strategy version that passes the gates.

The repository is private. Read access for a review is available on request.
