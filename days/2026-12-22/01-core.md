# Trimming and pinning

![Trimming and pinning](01-core.svg)

**Video 4 - LLMs have no memory**
**Lesson 11 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
What can trimming silently destroy?

## Back
A fact that was only in an old message, such as the user's name or a tool result, if you did not pin it.

## Say it
Trimming drops old messages to save tokens. Pinning copies facts you must not lose into the system prompt.

## In the notebook
Build a 6-turn chat, trim to the last 2 without pinning, ask the name, then pin and retry.
