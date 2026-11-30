# Prompt Templates

Copy-paste templates for common tasks. Each one is built to produce a usable
result on the first try — that is where most token savings come from.

## How to use

1. Copy the template.
2. Replace `{placeholders}`.
3. Delete lines that do not apply.
4. Keep the constraints and the output format.

The first message should always contain three things: **goal**, **constraints**,
and **output format**.

## Templates

| Template | Use case | Main saving |
| --- | --- | --- |
| [rewrite.md](rewrite.md) | Editing text for a target tone or length | No rewrite loops |
| [summarize.md](summarize.md) | Condensing documents or threads | Smaller context |
| [handoff.md](handoff.md) | Moving a long chat to a new one | Drops history |
| [plan.md](plan.md) | Large or ambiguous tasks | Avoids long wrong answers |
| [review.md](review.md) | Code or text review | Fewer follow-ups |
| [extract.md](extract.md) | Text to structured data | One-shot parsing |

## General rules

- Ask for output only, not commentary.
- Set a hard limit: words, bullets, rows.
- Include one example when the format matters.
- If a result is close, request a targeted edit instead of a full rewrite.
