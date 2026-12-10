# How I build with Claude

I steer by looking at things, not by reading code. Claude builds, GitHub issues hold the plan, and I stop at the points where a screenshot or a plot tells me more than a diff. This repo describes the setup. The parts are in separate repos.

## The idea

1. **Grill first.** Claude asks one question at a time, each with a recommended answer, until the scope and done criteria are concrete. All the questions happen here.
2. **Plan in issues.** Each issue is one vertical slice with a check that can fail. Issues carry a model label (`model:sonnet` or `model:opus`) and `Blocked by #N` lines. The repo and its issues are the record, so a fresh session can pick up the work.
3. **One fresh session per issue.** A chat that builds issue after issue re-reads its whole history on every call. In one 40-issue build that history was 56% of the cost, at 325k tokens per call. A fresh session starts near 30k and hands off through the repo. This is `/codeclr`.
4. **Review gates.** About once per milestone the build stops on its riskiest visible slice. Claude writes a screenshot or plot and a short note into `review/<issue>/`. I look and answer Approve or Request changes.
5. **Fix the repo, not the chat.** When Claude gets something wrong twice, the correction goes into the repo's CLAUDE.md, a test or a hook.

## The parts

| Repo | What it does |
| --- | --- |
| [claude-codeclr](https://github.com/Bjorn-Pettersson/claude-codeclr) | The workflow, the `/codeclr` and `/codereg` skills, and `codeloop.py`, which runs issues one after another until a gate, a finished milestone or a blocker. |
| [herdr-project-map](https://github.com/Bjorn-Pettersson/herdr-project-map) | A Herdr panel for the roadmap, the review gates with their buttons, diagrams and ADRs. Its verdict goes back to the waiting agent. |
| [herdr-claude-usage](https://github.com/Bjorn-Pettersson/herdr-claude-usage) | A Herdr popup and sidebar panel for the 5-hour and weekly limits and what each agent's context holds. |

They work alone. Together, the loop builds, the map shows where it stopped, and the usage panel shows what it cost.

## What is not here

My own Herdr layouts, the launcher, the overnight queue and my writing setup depend on my machine and folders. They are not shipped.

## Limits

- The loop merges its own PRs after a subagent review. Use it where that is acceptable.
- The cost figures come from one project. Measure your own with `session-cost.py`.
- Everything assumes GitHub, `gh` and Claude Code.

## Licence

MIT.
