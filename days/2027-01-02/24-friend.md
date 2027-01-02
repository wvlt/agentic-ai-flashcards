# A trace is a tree of spans

![A trace is a tree of spans](24-friend.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 24 of 38 on the same lesson
**Angle:** explain without jargon

Read the diagram first, then the note under it.

## Front
Explain it to someone who does not write Python.

## Back
A flight recorder. The boxes are already nested: trip, each radio call, each lever pulled. In one line: A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.
