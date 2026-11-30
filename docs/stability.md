# Stability Guide

The goal is not just a good answer once — it is a good answer every time, even in
long sessions. Instability usually comes from unclear instructions, stale context,
and mixing tasks, not from the model itself.

## 1. Define what "done" means

State the acceptance criteria before the task starts:

> Done means: 5 bullets, each with a concrete action, no generic advice.

Without a definition of done, the model decides for you, and the result varies
from run to run.

## 2. Use one stable prompt structure

Put the same elements in the same order every time. A consistent structure makes
results predictable and easy to debug.

```
Role: {who Claude should act as}
Goal: {what the result is for}
Context: {only what is relevant}
Constraints: {limits, rules, what to avoid}
Output format: {exact shape of the answer}
Definition of done: {acceptance criteria}
If something is missing, ask before answering.
```

## 3. Separate planning from execution

For anything large:

1. Ask for a short plan.
2. Approve or correct it.
3. Expand only the approved steps.

See [Plan First](../prompts/plan.md). This prevents long answers built on the
wrong assumption.

## 4. Keep context clean

- One topic per chat.
- Remove instructions that no longer apply.
- Put stable rules in custom instructions or Project instructions.
- When a thread drifts, create a handoff summary and continue in a new chat.

See [Handoff](../prompts/handoff.md).

## 5. Anchor with examples

One input/output example is worth more than a paragraph of description. When the
format matters, always include an example.

## 6. Constrain uncertainty

Add these rules to important tasks:

- "If information is missing, ask before answering."
- "Mark assumptions explicitly."
- "Say you do not know instead of guessing."
- "Quote the source for factual claims."

This trades a small amount of extra text for far fewer confident mistakes.

## 7. Verify important outputs

- **Facts:** ask for quotes or sources, then check them.
- **Code:** run it and run the tests.
- **Numbers:** recompute independently.
- **Decisions:** ask for the strongest counter-argument before committing.

A cheap second pass: "List every claim in your answer that needs verification."

## 8. Make revisions targeted

Point to the exact part and protect the rest:

> Change only the second paragraph. Keep everything else identical.

Full regenerations introduce new errors and waste tokens.

## 9. Use checkpoints on long tasks

After each stage, ask for a short state summary:

```
Summarize: what is done, what is next, open questions.
Max 5 bullets.
```

This keeps the thread anchored and makes it easy to resume later.

## 10. Watch for drift

Signals that the session is losing stability:

- It repeats instructions you already gave.
- It contradicts an earlier decision.
- It forgets a constraint.
- The output format changes without a request.

When this happens: stop, restate the constraints, or start a new chat from a
handoff summary. Do not keep correcting in a drifting thread.

## Checklist

- [ ] Definition of done stated
- [ ] Goal, context, constraints, and format in the first message
- [ ] Example included when the format matters
- [ ] Plan approved before a long answer
- [ ] Uncertainty rules added for important tasks
- [ ] Outputs verified where it matters
- [ ] Revisions are targeted, not full rewrites
