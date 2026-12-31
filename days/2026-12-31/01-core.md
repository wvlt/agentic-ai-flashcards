# Errors as results

![Errors as results](01-core.svg)

**Video 9 - Keeping agents safe**
**Lesson 20 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Customer 999 is missing and the tool raises ValueError. What should the loop do?

## Back
Catch it, append content 'error: unknown customer', and let the model explain. The next cell still runs.

## Say it
If a tool raises, catch it and send the error text back as the tool message. Do not kill the notebook.

## In the notebook
Raise on customer 999, watch the traceback, then wrap it and watch a normal answer.
