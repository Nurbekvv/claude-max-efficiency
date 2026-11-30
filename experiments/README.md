# Experiments

How this project tests claims instead of guessing.

## Principles

- One question per experiment.
- Fixed input, same model, same settings.
- At least 3 runs per variant to reduce variance.
- Quality is scored, not felt.
- Record everything, including failures.

## What to measure

| Metric | How to get it |
| --- | --- |
| Input tokens | API `usage.input_tokens`, or estimate from characters |
| Output tokens | API `usage.output_tokens`, or estimate |
| Total tokens | input + output |
| First-try quality | 1–5 rubric below |
| Follow-ups | number of correction messages |
| Time to usable result | minutes |

A Claude subscription does not expose exact per-chat token counts. Use the API
for precise numbers. For subscription-only runs, treat results as relative
comparisons and label estimates clearly.

## Quality rubric

| Score | Meaning |
| --- | --- |
| 5 | Usable as-is |
| 4 | Minor edits |
| 3 | Significant edits |
| 2 | Mostly wrong, but useful parts |
| 1 | Unusable |

## Procedure

1. Write the question and the hypothesis.
2. Fix the input and the settings.
3. Run the baseline 3 times.
4. Run the candidate 3 times.
5. Score every run.
6. Fill in the results table.
7. State the decision: adopt, reject, or test again.

## Files

- [001-rewrite.md](001-rewrite.md) — vague vs structured rewrite prompt.
- [TEMPLATE.md](TEMPLATE.md) — copy this for each experiment.
- [results.csv](results.csv) — running log of all experiments.

## Rules for honest results

- Do not change two variables at once.
- Keep failed runs in the log.
- Report averages, not the best run.
- If the difference is small, call it inconclusive.
