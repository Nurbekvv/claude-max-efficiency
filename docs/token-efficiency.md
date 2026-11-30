# Token Efficiency Guide

Every message in a conversation resends the entire history, so long chats get
expensive fast. Most token waste is not caused by long answers — it is caused by
unclear prompts, repeated context, and conversations that should have ended
earlier.

This guide covers the habits that give the biggest savings with the least effort.

## 1. Keep conversations focused

- **One topic per chat.** Start a new chat when you switch tasks.
- **Close finished threads.** A solved problem does not need to stay in context.
- **Use handoff summaries.** Before leaving a long thread, ask:
  "Summarize the decisions, constraints, and open questions in 10 bullets."
  Paste that summary into a new chat and continue there.

## 2. Write prompts that do not need rework

Rework is the most expensive kind of waste: a vague prompt leads to clarification
rounds, corrections, and regenerations.

Put three things in the first message:

1. **Goal** — what the result is for.
2. **Constraints** — length, tone, format, what to avoid.
3. **Output format** — exactly what you want back.

Weak:

> Help me with my project description.

Efficient:

> Rewrite this project description in 3 sentences, formal tone, no buzzwords.
> Return only the text, no preamble.

## 3. Control output length

- Ask for the format you actually need: bullets, a table, JSON.
- Set explicit limits: "max 5 bullets", "under 100 words".
- Say what to skip: "no introduction", "no summary", "code only".
- Do not request explanations you will not read.

## 4. Manage context

- **Do not paste entire documents.** Include only the sections relevant to the task.
- **Use Projects and custom instructions** for background that applies to many
  conversations instead of repeating it every time.
- **Remove stale instructions** that no longer apply — they cost tokens on every
  message.
- **Attach files instead of pasting** where the interface supports it.

## 5. Reuse what works

- Save prompts that produce good results as templates.
- Keep a small personal prompt library for recurring tasks: rewriting, reviews,
  summaries, planning.
- Store persistent preferences in custom instructions, not in every prompt.

## 6. Pick the right model

- Simple formatting, rewriting, and extraction do not need the strongest model.
- Use the strongest model for reasoning, planning, and difficult debugging.
- Matching the model to the task is often a larger saving than any prompt tweak.

## 7. Avoid waste loops

- Do not press regenerate repeatedly. Change the prompt or add an example instead.
- For large tasks, ask for an outline first, approve it, then expand. This prevents
  producing a long answer in the wrong direction.
- If an answer is 80% right, ask for a targeted edit instead of a full rewrite.

## 8. Measure

- Watch your usage limits and notice which tasks consume the most.
- Track common tasks before and after optimizing the prompt.
- Treat token usage as a metric, not a guess.

## Quick checklist

- [ ] New topic — new chat
- [ ] Goal, constraints, and format in the first message
- [ ] Output length specified
- [ ] Only relevant context included
- [ ] Reusable prompt saved
- [ ] Right model selected

## Example: wasteful vs efficient

**Wasteful**

> I have a long document here [pastes 20 pages]. Can you look at it and tell me
> what you think? Maybe improve it?

Problems: no goal, no format, full document, open-ended answer, likely several
follow-up rounds.

**Efficient**

> Here are the 3 paragraphs that describe pricing [pastes 3 paragraphs].
> Rewrite them for a non-technical audience, max 120 words, keep all numbers.
> Return only the rewritten text.

Same task, a fraction of the tokens, and usually a better result on the first try.
