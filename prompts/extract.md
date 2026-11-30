# Extract to JSON

**When to use:** turning text into structured data you can reuse.

## Template

```
Extract data from the text below.

Schema:
{schema}

Rules:
- Return only valid JSON, no markdown fences.
- Use null for missing values.
- Do not invent data.
- If a value is ambiguous, use the closest exact quote.

Text:
{text}
```

## Example schema

```json
{
  "name": "string",
  "date": "YYYY-MM-DD",
  "amount": "number",
  "currency": "string",
  "notes": "string | null"
}
```

## Why it saves tokens

- Structured output can be reused without re-reading the source.
- "No markdown fences" avoids cleanup.
- "Do not invent data" reduces corrections and retries.
