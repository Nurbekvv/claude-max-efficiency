# Review

**When to use:** checking code, text, or a plan for real problems.

## Template

```
Review the {code / text / plan} below.

Focus on: {correctness / security / clarity / performance}
Report only real issues, ranked by severity.
Format: one line per issue — location, problem, fix.
Do not mention things that are fine.
No praise, no summary.

Content:
{content}
```

## Why it saves tokens

- "Only real issues" prevents long lists of generic advice.
- A fixed one-line format keeps the review compact.
- Severity ranking tells you what to fix first without follow-up questions.

## Tip

If the content is long, review it in parts and ask only about the part you are
changing.
