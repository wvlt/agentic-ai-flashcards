# The model is stateless

![The model is stateless](01-core.svg)

**Video 4 - LLMs have no memory**
**Lesson 10 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Why does the model forget your name on the next call?

## Back
Because nothing is stored on the server between calls. Memory is the list you resend.

## Say it
Each API call starts from zero. If you do not send it, the model does not know it.

## In the notebook
Call once with your name, call again with only the new question, watch it fail, then call with the full list.
