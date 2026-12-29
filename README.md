# Review my bot

A skill that reads your chatbot's files and tells you what could be better. **It never changes or runs your bot.**

Say **"review my bot"**. Your agent reads the prompt, code, README and notes, works out what the bot is meant to do, and gives you:

- What already works and should be left alone
- Up to seven suggestions, each with the exact place, the reason and what to check first
- Questions only you can answer

You choose what to use.

## Why it only suggests

A bot that has been running for a while is full of small fixes. A strange line in the prompt may be the answer to a problem somebody spent days on. A tool that "cleans it up" can undo that work without anyone noticing.

So this one looks for the reason behind a rule before it questions it, and leaves every decision to you.

## Install

For Claude Code, copy the `skills/review-my-bot` folder into `~/.claude/skills/`. Then open your bot's project and type:

> /review-my-bot

There is nothing else to install.

## What to expect

- **In Claude Code, editing files and running commands are blocked** during the review. The block ends with your next message, so asking your agent to make the changes afterwards is up to you.
- **In other agents, read-only is an instruction, not a block.** I've only used this with Claude.
- **It is told to skip** secret keys, customer chats and databases. Your agent does read your prompt and code, so it has the same access to them as in any other session.
- **Suggestions can be wrong.** Nothing is tested. Keep a copy of your bot and try one change at a time.

## What's inside

It is four short text files and no code, so you can read all of it before you install it.

| | |
|---|---|
| [`SKILL.md`](skills/review-my-bot/SKILL.md) | The steps and the rules |
| [`comparing.md`](skills/review-my-bot/references/comparing.md) | Finding where a bot's files disagree |
| [`problems.md`](skills/review-my-bot/references/problems.md) | Common problems and where to look |
| [`suggesting.md`](skills/review-my-bot/references/suggesting.md) | What makes a suggestion worth giving |

MIT licence.
