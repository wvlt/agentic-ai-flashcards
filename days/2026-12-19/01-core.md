# finish_reason

![finish_reason](01-core.svg)

**Video 3 - Reading the reply**
**Lesson 8 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
What does finish_reason length mean?

## Back
The reply hit max_tokens and was cut off. Do not treat it as a finished answer.

## Say it
finish_reason says why the model stopped: stop, length, or tool_calls.

## In the notebook
Call with max_tokens=16 on a long prompt and read finish_reason before you print content.
