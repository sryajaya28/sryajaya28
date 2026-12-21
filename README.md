# <Your name>

**Product leader in crypto and fintech who ships real products with AI.** 7+ years building exchange and trading infrastructure: spot, derivatives, OTC, B2B APIs, liquidity and withdrawal security. I don't write code myself. I write the specs, design the guardrails and decide what ships, and Claude Code builds it. Below are two products I took from idea to running software that way, and the workflow I developed to do it cheaply and safely.

## Products

### Stiver: one place for your whole financial picture
**Live at [stiver.io](https://stiver.io)** · personal finance web app with early users

Income, spending, investments, debt and money lent, in every currency you actually hold. Budgeting apps stop at spending and investment apps stop at the portfolio, and almost all of them force one currency onto everything. Stiver is the net worth tracker I couldn't find.

- Multi-currency by design, with live prices for crypto, US and Indonesian stocks and commodities
- Household access: shared books where every record shows who created or changed it
- 23+ releases through staging with automated browser tests, risk tiers and a production smoke test after every release
- A success-metrics framework set before launch: one headline activation metric that tests the product thesis, with guardrail metrics for speed, data freshness and save reliability

[Read the case study](case-studies/stiver.md)

### Perpetron: an AI that makes trading calls, and a system that refuses to trust them
**Personal research project** · paper trading on real crypto market data, not investment advice

Can an AI's trading calls beat plain rules, measured honestly? Perpetron runs an hourly loop on crypto perpetual futures where the AI judges or proposes trades, but code sizes every trade, enforces a risk constitution the AI can't see, and only promotes a strategy after it passes pre-registered validation gates.

- Two designs: the AI as a filter (measured against a shadow account that takes every setup), then the AI as strategist with code as referee
- Safety by design: trade-only exchange key with no withdrawals, isolated margin, loss limits, kill switch, every decision reconstructable
- Runs 24/7 on a private server, with 180+ test files and database triggers that enforce the governance rules

[Read the case study](case-studies/perpetron.md)

## How I build with AI

Both products are built by Claude Code from my specs. The hard part wasn't prompting. It was designing a workflow that stays cheap, safe and consistent across hundreds of sessions.

| | Before | After |
|---|---|---|
| Team shape | Role agents (PM, Tech Lead, QA, Designer) messaging each other | One task = one fresh session = one branch = one PR |
| Cost | One 5-day session: $274.55. About $48 per release | A full release: $0.58. Tier targets from $0.30 to $8 per task |
| Quality gates | Manual checks | Risk tiers by file path, tests for every "done when", independent review for risky changes |
| Memory | Docs that grew forever | Startup docs capped by a test; state rewritten, never appended |

[Read how the workflow works](case-studies/how-i-build-with-ai.md) · [The starter kit I use for every new project](https://github.com/sryajaya28/starter-kit)

## Code access

Both product repositories are private. I'm happy to give read access for a review: <contact>.
