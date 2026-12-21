# Stiver: one place for your whole financial picture

**Live at [stiver.io](https://stiver.io).** Personal finance web app, in English and Bahasa Indonesia, with early users.

## The problem

I couldn't find an app that manages income, spending, investments, debt and money lent in a single place. Budgeting apps stop at spending. Investment apps stop at the portfolio. Almost all of them pick one currency and apply it to everything, so once you hold savings in one currency, shares in another and a loan in a third, the numbers stop meaning anything.

## Who it's for

- Individuals who want to know where they stand: what they save, how their investments grow, how fast their debt goes down
- Households that manage money together and need to see who did what
- People who live with more than one currency

## What I built

| You ask | Stiver shows |
|---|---|
| How much do I really save a month? | Income, spending and net per day and category, against budgets |
| Are my investments growing? | Holdings with buys, sells, average cost and profit or loss, at live prices, in your own currency |
| What do I owe, and how close am I to zero? | Loans with payments that reduce the balance, and the time left |
| Who owes me, and how much is still out? | Money lent leaves a real account, and repayments land in one |
| What am I worth? | Net worth with month-over-month change, plus a one-tap switch that hides every balance |
| Who did what with our money? | Household access: shared books, roles, and an activity feed |

Other product decisions I'm proud of: transfers between your own accounts are never counted as income or spending, each account keeps its own currency, special-occasion budgets (like a trip) sit beside monthly ones, and a sample-data mode lets people try everything without touching real data.

## Product thinking

**A headline metric that tests the thesis, not just activity.** Stiver's bet is that people want everything in one place. So activation is defined as the share of new users who, within 7 days, set up at least two kinds of things beyond spending: an investment, a loan, money lent or a second currency. If almost everyone only logs expenses, Stiver is a budgeting app with extras, and that's just as valuable to know.

**Engagement defined honestly.** The lead engagement metric is weekly, not daily, active users, because people log in batches. Churn counts from a user's last record, so someone who logs every Sunday and skips a week isn't miscounted.

**Guardrails beside growth.** Save reliability, app speed on a mid-range Android phone over 4G, price freshness and recurring-entry accuracy all have targets, because a finance app that grows while losing data has failed.

**Deliberate no's.** No bank syncing for now: coverage in Indonesia is uneven and holding bank credentials is a serious security responsibility. No trading, tax advice or investment recommendations.

## How it was built

Stiver is built by Claude Code working from my specs, with me as the only human: I set direction, approve designs and say "Release".

- **Design first.** Every UI change is designed in Figma, in phone width and dark mode, before it's built.
- **Risk tiers.** A script sorts every change by the files it touches. Styling and copy need CI only. App logic adds an automated PR review. Money, sign-in and database changes add an independent review session and my check on staging.
- **Staging before production.** Every change lands on staging first. A release merges staging into production, then a smoke test checks the critical paths on the live site.
- **Security.** Row-level security on every table, so a user sees only their own data or their household's. Money is stored as whole minor units plus a currency code. No secrets in the repository.
- **Cost as a release metric.** Every task's AI cost is recorded against a target for its tier.

**Stack:** plain HTML, CSS and JavaScript (no build step) on Vercel, Supabase for sign-in, database and row-level security, PostHog for product analytics.

## What I learned

The first version used a team of AI role agents: a PM, a Tech Lead, QA and a Designer, messaging each other. It worked, but four releases cost about $48 each, and one five-day session alone cost $274.55. Agents re-read each other's context and lost detail at every hand-off. Rebuilding the workflow around one fresh session per task, with scripts doing the waiting and tests as the definition of done, brought a full release down to $0.58. [More on the workflow](how-i-build-with-ai.md).

The repository is private. Read access for a review is available on request.
