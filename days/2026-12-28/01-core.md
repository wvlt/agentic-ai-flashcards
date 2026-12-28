# Narrow tools, not dumps

![Narrow tools, not dumps](01-core.svg)

**Video 7 - The golden rules of tools**
**Lesson 17 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Why did get_all_orders make the total wrong, not just expensive?

## Back
The model had to add hundreds of rows itself and dropped some. The narrow tool returned one number and both models got $2223.40.

## Say it
Do the filtering and the maths in Python. Put a small result in the context window, not the raw table.

## In the notebook
Point both tools at the same question and compare usage.prompt_tokens on the second call.
