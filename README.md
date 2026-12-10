# An experimental agentic coding setup - where the ball is going

This is a purely experimental setup, I believe we will see more and more code written directly by agents in the following year especially after the release of Opus5.5, I think we have seen a growing trend of agentic coding since the release of Claude code last November. This repo aims to explore the utility of antigenic doing workflows, while aiming to incorporate traditional good software practices on the 20usd Claude pro subscription and a more token conscious mindset. The workflow itself is inspired by the software development process recommended by Antrophic and further discussed by people such as Matt Pocock and his viral "grill me" skill, combined with a more design inspired and iterative mindset taken from my background in architecture. I believe that as the syntax part of coding increasingly becomes more solved it will eventually make sense to move away from the traditional user interfaces and processes to fit the agentic workflow. I believe that iteration is the mother of good design, and I have built this initial workflow out with lots of visual feedback for quick prototyping, with a custom panel for Herdr to better manage project information.

This repo explains the setup. The parts are in three other repos, and each one works on its own.

## The process

**Questions first.** Before any code, Claude asks me questions one at a time, each with its own suggested answer, until we agree on the scope and what "done" means. That's where all my input goes. After that it should need me as little as possible.

**The plan lives in GitHub issues.** Claude splits the design into issues, each a small slice that works end to end and has a test that can fail. An issue says which issues it waits for and which model should build it. Everything a later session needs goes into the repo or the issues, not the chat.

**A fresh session for every issue.** A long chat re-sends its whole history with every call. In one of my projects that history was more than half the cost, at around 325k tokens a call. A new session starts near 30k. So each session builds one issue, leaves notes in the repo, and ends. A script starts the next one.

**I look at review gates.** About once per milestone the build stops on the riskiest part I can actually see. Claude saves screenshots or a plot and a short note. I approve it or say what to change.

**Mistakes get fixed in the repo.** When Claude gets the same thing wrong twice, the fix goes into the repo's CLAUDE.md, a test or a lint rule, so the next session doesn't repeat it.

## The parts

- [claude-codeclr](https://github.com/Bjorn-Pettersson/claude-codeclr) has the workflow, the Claude Code skills, and the loop that builds issues one after another until it reaches a review gate.
- [herdr-project-map](https://github.com/Bjorn-Pettersson/herdr-project-map) is a panel for the [Herdr](https://herdr.dev) terminal app. It shows the roadmap and the review gates, and its Approve and Request changes buttons tell the waiting Claude session what I decided.
- [herdr-claude-usage](https://github.com/Bjorn-Pettersson/herdr-claude-usage) is two Herdr mods that show how much of my Claude plan I've used and what fills each session's context.

Start with claude-codeclr. The Herdr panels make it nicer to watch, but you don't need them.

## Caveats

- Claude merges its own pull requests after a separate Claude reviewer has checked them. I only do this on my own projects.
- The cost numbers above come from one of my projects. Yours will differ. `session-cost.py` in claude-codeclr measures them.
- It assumes GitHub, the `gh` command line tool and Claude Code. I run it on Linux.

## Licence

MIT.
