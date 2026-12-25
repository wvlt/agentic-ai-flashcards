# The model never runs your code

![The model never runs your code](01-core.svg)

**Video 6 - Giving the model hands**
**Lesson 14 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Who executes multiply?

## Back
Your code. The model only returns tool_calls. finish_reason is tool_calls and content is usually None.

## Say it
A tool call is a request: function name plus JSON arguments. Your Python runs it.

## In the notebook
Define multiply, describe it, ask 48729 * 3817, run the function, send the result, print the final text.
