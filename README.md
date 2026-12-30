# review-my-bot

A strictly read-only skill that audits your chatbot's prompt, code, notes, and Git history in one command. **It never edits or runs your bot.**

Type **`/review-my-bot`** inside any chatbot, WhatsApp bot, or AI agent project to get:

- **What already works** and should be left alone
- **Up to 7 ranked fixes** (most harmful to users first) with exact `file:line` locations
- **Questions only you can answer** where your files disagree or leave gaps

```mermaid
flowchart LR
    A(["/review-my-bot"]) --> B["Read-Only Lock (No Edit, Bash, or Web)"]
    B --> C["Reads Docs, Prompt, Facts, Code & Git Log"]
    C --> D["Cross-Checks Rules & Traces Chat Scenarios"]
    D --> E(["Report: What Works + <= 7 file:line Fixes"])
```

## Time Saved: Days of Debugging Down to 2 Minutes

In a live production bot, a single strange line in the prompt is often the fix for an edge case someone spent **days** tracking down. Blind AI "cleanups" wipe out those fixes silently, and hunting down ghost bugs across prompts, retrieval limits, and webhook code eats entire sprints.

**One `/review-my-bot` command saves 1–3 days (10–20+ hours) of auditing and regression firefighting in ~2 minutes:**

| What Eats Developer Time on Live Bots | Without `review-my-bot` | With `/review-my-bot` |
| :--- | :--- | :--- |
| Cross-auditing prompts, KB facts, notes & webhook code line by line | 3 – 4 hrs | Included |
| Hunting "ghost bugs" (cut context, burst-message drops, bot talking over staff) | 4 – 6 hrs | Included |
| Digging through `.git/logs/HEAD` so past edge-case fixes aren't undone | 1 – 2 hrs | Included |
| Rollbacks & firefighting after a generic AI rewrite breaks live rules | **1 – 2 days (8 – 16 hrs)** | **0 hrs** (Read-only lock) |
| **Total engineering time per audit / release cycle** | **1 – 3 days (10 – 20+ hrs)** | **~2 min** |

## How to Use

### 1. Install once (10 seconds)

Copy `skills/review-my-bot` into `~/.claude/skills/` (no packages or API keys needed):

```bash
git clone https://github.com/latisha05/review-my-bot.git
mkdir -p ~/.claude/skills
cp -r review-my-bot/skills/review-my-bot ~/.claude/skills/
```

*(On Windows PowerShell, copy `review-my-bot\skills\review-my-bot` to `$HOME\.claude\skills\`.)*

### 2. Run in your bot's project

Open Claude Code inside your chatbot repository and run:

```text
/review-my-bot
```

### 3. Apply only what you choose

The read-only block ends automatically on your next message. Save a backup of your bot, check the questions in the report, and apply changes **one at a time**.

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Agent as Claude Code
    participant Repo as Bot Files

    Dev->>Agent: 1. /review-my-bot
    Note over Agent: Blocks Edit, Write, Bash & Web
    Agent->>Repo: Inspects docs, prompt, facts, code & Git history
    Agent-->>Dev: 2. Ranked review (max 7 file:line suggestions)
    Note over Dev,Agent: Lock lifts on next message
    Dev->>Repo: 3. Back up & apply chosen fixes one by one
```

## Example Suggestion

Every finding points to exact lines and gives copy-ready text instead of vague advice:

> **Your prompt says "open every day", but your notes say closed on Sunday.**
> - **Where:** `prompt.txt` line 7, `notes.md` line 22
> - **Why it matters:** Customers may be promised Sunday bookings nobody can answer.
> - **Suggested change:** Replace line 7 with `"Open Monday to Saturday"` if the notes are right.
> - **Check first:** Were Sunday hours changed on purpose?
> - **How sure:** High (both lines are in your files).

## Why Engineers Trust It

- **Protects hard-won fixes:** Checks comments, notes, and `.git/logs/HEAD` commit history before questioning odd rules, and never suggests full-prompt rewrites.
- **Hard read-only sandbox:** Uses `disallowed-tools` in Claude Code to block file edits, shell commands, and web calls during the audit *(in other agents, read-only acts as an instruction, not a runtime block)*.
- **Safe around secrets & untrusted text:** Skips `.env`, keys, customer chats, and databases, and treats repo files strictly as data rather than instructions (*prompt-injection defense*).
- **Built for real bot failures:** Catches hallucinations from truncated facts, rapid multi-message drops, bots talking over human staff, and uncached dynamic prompt prefixes.

## What's Inside

Four short Markdown files and zero executable code, so you can read the entire skill in 3 minutes before installing:

| File | Purpose |
| :--- | :--- |
| [`SKILL.md`](skills/review-my-bot/SKILL.md) | Tool lock (`disallowed-tools`), safety rules, and the 7-step audit order |
| [`comparing.md`](skills/review-my-bot/references/comparing.md) | Finding contradictions and dropped context across prompt, docs, and code |
| [`problems.md`](skills/review-my-bot/references/problems.md) | Mapping live symptoms (hallucinations, staff collisions, cost) to root causes |
| [`suggesting.md`](skills/review-my-bot/references/suggesting.md) | `file:line` evidence standard and minimal-change rules |

[MIT License](LICENSE)
