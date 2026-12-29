# Making a good suggestion

Use this shape:

> **Your prompt says "open every day", but your notes say closed on Sunday.**
> **Where:** `prompt.txt` line 7, `notes.md` line 22
> **Why it matters:** customers may be told the wrong day.
> **Suggested change:** replace line 7 with "Open Monday to Saturday", if the notes are right.
> **Check first:** was one of these changed on purpose?
> **What could go wrong:** nothing, if the hours are right.
> **How sure:** high. Both lines are in your files.

- **Where** is required. No file and line, no suggestion.
- **Suggested change** is exact words or a small piece of code, ready to copy.
- **How sure:** high if the files show it, medium if you followed the code to get there, low if it is a guess. Put low ones under questions instead.

## Prefer the smallest change

1. Remove a rule that is wrong or fights another one
2. Correct code that loses facts or messages
3. Reword a vague rule
4. Fill a gap from the owner's own notes
5. Add a made-up example of a good reply
6. Add a new rule

Be most careful with the first. Suggest removing a rule only when you found why it exists, or when another rule plainly contradicts it. Otherwise ask about it.

Never suggest rewriting the whole prompt. It throws away everything the owner has learned.

## Rules a bot can follow

| Weak | Better |
|---|---|
| Be helpful | Answer the question first, then ask one question if you need more |
| Don't make things up | If the facts don't answer it, say you don't know and that the team will check |
| Handle complaints well | If the customer is upset, say sorry once and pass the chat to a person |

- Keep the owner's tone and words.
- One rule, one place.
- "The team will check" is only honest if somebody is told. Check the code.
- Keep prices, dates and names out of example replies. Bots copy them.

## If they ask about training a model

Usually not yet. It makes sense only when the code, facts and prompt are right, and the bot still fails in the same way every time. It suits habits such as tone, not facts, which change. Suggest trying a stronger model first.
