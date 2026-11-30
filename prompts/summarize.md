# Summarize

**When to use:** you need the essence of a long document or conversation.

## Template

```
Summarize the text below.

Purpose: {decision / handoff / study notes / quick read}
Length: {max N bullets or max N words}
Focus on: {topics that matter}
Omit: {examples, background, repetition}
Format: {bullets / short paragraph / table}
Return only the summary.

Text:
{text}
```

## Why it saves tokens

- A fixed purpose prevents generic summaries that you then have to re-ask.
- Limits keep the summary short enough to reuse as context later.
- "Omit" removes the parts you already know.

## Tip

For very long documents, summarize section by section, then summarize the section
summaries. This keeps every request small.
