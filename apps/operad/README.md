# operad

Coding agents are good at one change at a time. The work around it is still yours: opening a branch, running the tests, asking for a review, sending the findings back, merging. operad does that part. It runs on your own computer, uses the agents you already have, and comes to you when a decision is yours.

## Tasks that go through your steps

![A project's page: three tasks waiting to be accepted, each with its code, checks and review](preview0.png)

A task is coded, checked, reviewed and merged, each step in its own session and in its own copy of the project. Your project says which checks must pass, which agent writes, which one reviews, and which files only you may accept. Several tasks run side by side, and one can wait for another.

When a review finds a real problem, the finding goes back to the agent that wrote the code, and the checks and the review run again.

![A task's page: the review found a missing test, and the agent added it](preview1.png)

## Any coding agent

Claude Code, Codex, pi, Grok and Antigravity work with the logins you already have. Let one write and another review, or keep a cheaper model for the small tasks. operad shows how much of each plan is left.

## Bots that remember

![A chat with a bot about a release](preview2.png)

A bot is a chat with an agent that keeps its memory. Ask it where a release stands and it looks at the tasks; ask for a change and it opens a task. A bot has topics for separate subjects, can work on a schedule, and can answer in Telegram.

## A wiki you share

Notes are plain Markdown files with links between them. You and your bots read and write the same pages, so what one bot learned is there for the next.

## On your own computer

The server runs on your Mac, and no cloud service of ours sits between it and you. Tasks, chats and notes stay there; the agents talk to their own providers as they always do. A project's checks and agents can also run on a Linux machine of yours.

## Made with Native Shell

The desktop app is one Native Shell app, with a menu bar panel, notifications and light, dark and paper themes in English and Chinese.
