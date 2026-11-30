# Rewrite

**When to use:** editing text for a different audience, tone, or length.

## Template

```
Rewrite the text below.

Goal: {what the text should achieve}
Audience: {who will read it}
Tone: {formal / neutral / casual}
Length: {max words or sentences}
Keep: {facts, numbers, names, terminology}
Avoid: {buzzwords, jargon, passive voice}
Return only the rewritten text, no preamble.

Text:
{text}
```

## Why it saves tokens

- Constraints are set before generation, so there is nothing to correct afterwards.
- "Return only" removes introductions and summaries you would not read.
- A word limit prevents the model from expanding instead of editing.

## Example

```
Rewrite the text below.

Goal: explain the pricing change to customers.
Audience: non-technical small business owners.
Tone: neutral, friendly.
Length: max 100 words.
Keep: all prices and dates.
Avoid: jargon and marketing language.
Return only the rewritten text, no preamble.

Text:
{text}
```
