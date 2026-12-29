# Problems, and where to look

One symptom can have several causes. Check the code first, then the facts, then the prompt. A problem in one often looks like a problem in the next.

## It makes things up

| Possible cause | What to look for | What to suggest |
|---|---|---|
| Facts are cut off or not found | A length limit, or a search that returns only a few results | Send all of them, or fix the search |
| The fact was never written down | It isn't in the facts | Ask the owner for it |
| The prompt pushes it to always answer | "Always", "be confident", "never say you don't know" | Let it say it isn't sure, and what happens next |
| Two places give different facts | The same topic in the prompt and the facts | Keep one. Ask which is right |

## It says "I don't know" when it does

Often a side effect of fixing the problem above. Look for a "don't guess" rule that is too wide, or facts that only imply the answer. A list of supported models doesn't say that others won't work. Suggest stating it in the facts.

## It forgets, or answers only part of the question

| Possible cause | What to look for | What to suggest |
|---|---|---|
| Only the last few messages are sent | A small history limit | Send more, or keep a summary of older messages |
| Quick messages are answered one by one | A reply starts on every message | Wait a few seconds after the last one, then answer once |
| The bot's own replies are left out | Only customer messages are loaded | Include them |

## It talks over staff, or never comes back

- Does the code know a person wrote? Some chat apps don't say who sent an outgoing message. Saving the ID of each one the bot sends solves that.
- Does anything stop the bot then? A prompt rule alone is weak: the model has to notice who wrote, work out the time, then say nothing. Suggest checking it in code first.
- Does anything look again later? If not, the customer may hear from nobody.

**If a rule needs only who and when, it belongs in code. If it needs the meaning of the words, it belongs in the prompt.**

## Wrong language or tone

Look for a rule that fixes one language, or a prompt written in only one style. Suggest replying in the language and script of the customer's last full message. Someone who speaks the language should check the replies.

## It says it is human, or promises too much

Look for a human name with an instruction to hide what it is, or a push to close the sale. Suggest that it answers honestly when asked, and a short list of what it may not promise.

## It ignores a rule that is in the prompt

1. Does the rule reach the model?
2. Does another rule or an example say the opposite?
3. Is it lost in a long list?
4. Could code do it instead?

Repeating it in capitals is not a fix.

## It is slow or expensive

Look for several model calls per reply, and for changing text, such as the time or a name, near the start of the prompt. Many services charge less when the beginning repeats, so suggest putting fixed text first and changing text last. The owner should check their provider's current rules.
