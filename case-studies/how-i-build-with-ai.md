# How I work with Claude Code

I can't code, so the process is what keeps the output reliable.

## What didn't work

On Stiver I first set up four long-running agents (PM, tech lead, QA, designer) that handed work to each other. Nine sessions cost $468, and one of them alone cost $274 over five days. Each agent kept re-reading the others' context, and details got lost at every hand-off.

## What I do now

- Each task gets one fresh session, one branch and one pull request. The session reads a short task file, does the work, and hands over through the PR.
- The docs a session reads at startup are kept small. A test fails if they grow past a set size, and the status doc gets rewritten each session rather than added to.
- Every acceptance criterion gets a test. A task isn't finished until its tests pass.
- Changes are tiered by the files they touch. Style changes only need CI. Database, auth and money changes get an independent review.
- Scripts handle waiting, such as watching CI, so sessions don't burn tokens polling.
- A cheaper model does routine work, and the strongest model is only used to review risky changes.
- Each task's cost is logged against a target for its tier.

A full release now costs well under a dollar, down from about $48.

## Next

I'm working toward a setup where I approve only the PRD and the design, and agents handle build, review, QA and release on their own. Anything that can't be undone, like deleting data, loosening access or going over budget, will still wait for me. The templates for all of this are in [starter-kit](https://github.com/sryajaya28/starter-kit).
