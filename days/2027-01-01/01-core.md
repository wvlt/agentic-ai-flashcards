# Repeats, budgets, and writes

![Repeats, budgets, and writes](01-core.svg)

**Video 9 - Keeping agents safe**
**Lesson 21 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Name three stops that are not 'no more tool calls'.

## Back
max_steps, token or time budget, repeated same call, truncated reply, and a write that lacks approval.

## Say it
Stop on repeated identical tool calls, on a token budget, and before a write tool runs without approval.

## In the notebook
Refuse cancel_order when allow_writes is false. Then run a tight token budget and read the stop string.
