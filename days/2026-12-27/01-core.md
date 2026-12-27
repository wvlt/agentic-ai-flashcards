# The four rules

![The four rules](01-core.svg)

**Video 7 - The golden rules of tools**
**Lesson 16 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Name the four golden rules.

## Back
1. Assistant tool_calls message first. 2. tool_call_id must match. 3. content is a string (json.dumps dicts). 4. One tool message per call.

## Say it
Request before result, match the tool_call_id, results are strings, answer every call.

## In the notebook
Break each rule on purpose against Claude if you have it, and against Llama, and compare.
