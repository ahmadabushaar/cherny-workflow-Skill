---
name: cherny-workflow
description: "Delegate work to an AI coding agent the way Boris Cherny, creator of Claude Code, described in December 2026: bigger goals, less step-by-step, self-checking, routines. Use when the user wants to turn a rough task into a strong agent brief, asks to work 'the Boris way', wants a review of how they use Claude Code, or is about to hand over a large or recurring task."
license: MIT
---

# Cherny workflow

Unofficial. Paraphrased from the public thread by @bcherny (23 Dec 2026): https://x.com/bcherny/status/2135821781680509089
Feature names change. Check the current Claude Code docs before relying on a technical detail.

Core idea: treat the agent like a capable coworker. Give it a large goal, the context and tools it needs, and a way to check its own work. Then let it finish.

## Choose a mode

- **Brief:** the user has a task. Run the five steps, then do the task or hand over the brief.
- **Review:** the user wants to know how to work better. Compare their habits with `references/12-habits.md` and return the three most useful gaps only, each with one ready next step.

## Brief: five steps

1. **Raise the goal.** What is the larger version of the same goal? Not one bug, but every bug of that kind and a guard against its return. If the larger version changes the goal or costs much more, offer it in one line and continue with what was asked.
2. **State the outcome, not the steps.** Say what done looks like, where the data is, how thorough to be, and how often to repeat. Leave the method and the split into subagents to the agent.
3. **Define the check.** How will the agent know, end to end, that it worked? A browser, a simulator, a running service, or a number to reach. If no check exists, building one is the first task.
4. **Fill the context gap.** Ask what the agent would have needed to know to do this well: a tool, a connector, a principles file, data. Look for it before asking the user.
5. **Recurring?** If the task returns every week, propose a routine.

### Output format

```
Goal: <outcome in one sentence>
Sources: <where the data and context are>
Scope: <how thorough, what is out of scope>
Check: <how the agent proves it works>
Repeat: <once, or the interval>
Ask me before: <irreversible steps>
```

## Guardrails (added by this skill, not from the thread)

- Autonomy does not cover irreversible steps. Deleting, publishing, sending and paying need the user's approval, also in auto mode and in routines.
- Larger tasks and routines use more tokens. Say so before starting one, and extend an existing routine rather than adding a second.
- For work that is not code, keep the idea and drop the tooling: written principles and a review before delivery.

## Avoid

- Scripting every step for a strong model.
- Handing over a task without a check, then calling it done.
- Many tiny requests where one goal would do.
- Blaming the model before asking what context was missing.

## Before saying "done"

Show the evidence from step 3: a result, a number or a screenshot. If it was not checked, say so.
