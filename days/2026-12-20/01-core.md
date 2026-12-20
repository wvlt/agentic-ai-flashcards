# Tokens, usage, and temperature

![Tokens, usage, and temperature](01-core.svg)

**Video 3 - Reading the reply**
**Lesson 9 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
What does usage.prompt_tokens count?

## Back
The input of that call: system, history, tool menu, and tool results. Not a running total unless you add it up.

## Say it
Tokens are the chunks you pay for. Temperature is how randomly the model picks the next chunk.

## In the notebook
Print usage for a hello, then again with a long system prompt.
