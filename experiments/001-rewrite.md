# Experiment 001: Vague vs Structured Rewrite Prompt

**Date:** 2026-11-30
**Status:** ready to run
**Question:** Does a structured rewrite prompt produce a shorter, usable result with
fewer follow-ups than a vague "improve this" prompt, without lowering quality?
**Hypothesis:** The structured prompt is usable on the first try, 40–60% shorter,
with equal or better quality.

## Setup

- Model: {fill in — use the same model for every run}
- Settings: default, one new chat per run
- Input: the fixed draft below
- Runs per variant: 3

### Fixed input

> Hey, so basically I've been thinking for a while about making some kind of
> project that would be about Claude and how to use it better, because I feel
> like a lot of people are using it but not really getting everything out of it,
> and also wasting a lot of tokens without realizing it. The main idea is to make
> things more stable and efficient, both for work stuff and for everyday life
> things, and also to help people understand how to use it properly so they don't
> have to keep re-asking the same things over and over. I want to test things,
> write down what works, and share it with other people who might find it useful.

## Variant A — Baseline

```
Improve this text:

{text}
```

## Variant B — Structured

```
Rewrite the text below.

Goal: a project description for a GitHub README.
Audience: developers and people who use AI tools daily.
Tone: professional, clear, no hype.
Length: max 70 words.
Keep: the core idea — stability, efficiency, fewer tokens, work and everyday
life, and sharing tested practices.
Avoid: buzzwords, filler, and phrases like "in today's world".
Return only the rewritten text, no preamble.

Text:
{text}
```

## How to measure (subscription)

The subscription does not show exact token counts, so use these proxies:

- **Words:** paste each output into a word counter.
- **Estimated tokens:** words × 1.33 for English. Label it as an estimate.
- **Quality:** score 1–5 with the rubric in [README.md](README.md).
- **Follow-ups:** count correction messages needed to make the result usable.

## Results

| Variant | Run | Words | Est. tokens | Quality (1–5) | Follow-ups |
| --- | --- | --- | --- | --- | --- |
| A | 1 | | | | |
| A | 2 | | | | |
| A | 3 | | | | |
| B | 1 | | | | |
| B | 2 | | | | |
| B | 3 | | | | |

## Observations

{fill after the runs}

## Conclusion

- Average words: A = …, B = …
- Average quality: A = …, B = …
- Decision: adopt / reject / test again

## Notes

{limitations, surprises, follow-up questions}
