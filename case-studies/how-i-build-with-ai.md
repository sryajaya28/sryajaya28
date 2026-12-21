# How I build with AI

I'm a product manager, not a developer. Stiver and Perpetron were built by Claude Code from my specs. Getting good output from one session is easy. Keeping quality, cost and safety steady across hundreds of sessions takes a designed workflow, and this is mine.

## What I tried first, and why I stopped

The first version was a team of AI role agents: a Product Manager, a Tech Lead, QA and a Designer, each in its own long-running session, messaging each other. It shipped releases, but:

- One five-day session cost $274.55. Nine sessions together cost $468.29.
- Four releases cost about $48 each.
- Agents re-read each other's context on every turn and lost detail at each hand-off.

## What works

**One task = one fresh session = one branch = one pull request.** A session reads a small startup set and a 15-line task file, does one thing, proves it with tests and hands over through the PR. Follow-up work starts a new session.

| Principle | In practice |
|---|---|
| Small, capped memory | Rules, state and lessons are separate files. A test fails CI if the startup set grows past about 6,000 tokens. State is rewritten every session, never appended. |
| Risk tiers by file path | A script classifies each change. Copy and styles: CI only. App logic: plus an automated review. Money, auth and database: plus an independent review and a human check. |
| Tests are the definition of done | Every "done when" becomes a test. A hook won't let a session finish until tests pass. |
| Rules that can't bend are enforced, not requested | Secrets and force-pushes are blocked by permission rules, not by asking nicely in a prompt. |
| Scripts wait, not the model | One command waits for CI, instead of dozens of "check CI" turns. |
| Model by job | A mid-size model builds, a small one does mechanical work, the strongest only reviews risky changes. |
| Cost is a release metric | Every task records its cost against its tier's target. |

**Result:** a full release went from about $48 to $0.58, with tier targets of $0.30, $2 and $8 per task.

## Where it's going

The next step is a multi-agent autopilot where I approve only the PRD (with acceptance tests) and the design, and everything after runs on machine gates: parallel builders, an independent reviewer, a QA agent that compares staging with the approved designs, and a release agent that ships gradually with automatic rollback. Agents never talk to each other. They hand off through issues, PRs and test results, every shared file has exactly one writer, and any change to the agents themselves must pass an eval set of past tasks before it ships. Anything irreversible, like destructive migrations, access changes or spend over budget, still stops and asks me.

The whole system, templates included, is in my [starter kit](https://github.com/sryajaya28/starter-kit).
