# Stiver

Live at [stiver.io](https://stiver.io), in English and Bahasa Indonesia.

## Why

I wanted to see my income, spending, investments and debts in one app. Budgeting apps only cover spending, investment apps only cover the portfolio, and most of them convert everything to one currency. My savings, shares and loans aren't all in the same currency, so the totals never made sense.

## What it does

- Tracks spending against monthly budgets, and against one-off budgets for things like a trip
- Tracks investments with buys, sells, average cost and profit or loss, using live prices for crypto, US and Indonesian stocks, and gold
- Tracks loans and money lent against real accounts, so a repayment moves money into an account and lowers the balance owed
- Shows net worth across all of it, with each account kept in its own currency
- Lets a household share one set of books, with every record showing who added or changed it

## Decisions worth explaining

I defined activation before launch: a new user counts as activated if, within 7 days, they add something besides spending (an investment, a loan, money lent or a second currency). If most people only log expenses, Stiver is really a budgeting app, and I'd want to know that early.

Engagement is measured weekly. People tend to log several days of spending at once, so a daily metric would make them look inactive.

There's no bank syncing. Bank API coverage in Indonesia is patchy, and storing bank credentials is a security liability I didn't want to take on yet.

## How it's built

Plain JavaScript on Vercel, Supabase for auth and the database, PostHog for analytics. Row-level security means each user can only read their own data or their household's.

Every change goes to staging first. Changes are sorted into three risk tiers based on the files they touch. Changes to money, auth or the database get an extra review and a manual check from me before release. A smoke test runs against production after each release.

## What I'd do differently

I started with several AI agents in separate roles (PM, tech lead, QA, designer) passing work between them. It cost around $48 per release, and one five-day session alone cost $274. I switched to a single fresh session per task, and releases now cost under a dollar. Details are in [how I work with Claude Code](how-i-build-with-ai.md).
