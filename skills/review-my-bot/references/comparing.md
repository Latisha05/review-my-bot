# Comparing the files

The goal is a clear picture of what this bot should do, taken from its owner's own words.

## Write down its purpose

- Who talks to it, and what they want
- What a good end to a chat looks like. An answer? A booking? A handover to a person?
- What it must never do
- Languages and tone
- What it can really do: list the tools and actions in the code, not the ones in the README

If the files don't say, that is a question for the owner. Don't fill it in with what bots usually do.

## Look for these

| Look for | Example |
|---|---|
| **Two answers to one question** | The prompt says open every day; the notes say closed on Sunday |
| **Promised but never built** | The README says angry customers go to a person; no code does that |
| **Built but never mentioned** | The code can check an order; the prompt never tells the bot it can |
| **Decided but never applied** | A note says "stop offering discounts"; the prompt still offers them |
| **Rules that fight** | "Always answer" and "never guess" |
| **Rules that can't be followed** | "Don't reply at night", but the bot is never told the time |
| **Rules nobody can check** | "Be helpful" |
| **Lost on the way** | Facts cut short, old messages dropped, staff messages left out |
| **Missing** | Nothing about what to do when it doesn't know |

To find what gets lost, read the code that builds the request. Look for limits, cuts, filters and searches between the stored chat and the model. Work out which messages and facts would be left behind in a long chat.

## When two files disagree

Don't choose by which file looks newer or more official. Use this order:

1. A dated decision in the notes that clearly replaces the older rule
2. Otherwise ask the owner, and don't guess

Code shows what the bot does. It doesn't show what the owner wants.
