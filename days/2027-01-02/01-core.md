# A trace is a tree of spans

![A trace is a tree of spans](01-core.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
What is the parent span of a normal run?

## Back
The AGENT span from decorating the loop. LLM children come from autolog. TOOL children come from decorating functions.

## Say it
A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.

## In the notebook
Run the 15% question, open the viewer, click the first LLM span and the calculator TOOL span.
