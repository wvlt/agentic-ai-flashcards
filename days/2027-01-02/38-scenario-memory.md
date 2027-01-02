# A trace is a tree of spans

![A trace is a tree of spans](38-scenario-memory.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 38 of 38 on the same lesson
**Angle:** scenario: memory

Read the diagram first, then the note under it.

## Front
Apply **A trace is a tree of spans** to this situation.

Turn 1: 'My name is Sam.' Turn 3: 'What is my name?' The model only knows the name if your code resends the earlier messages.

## Back
Today's rule: A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.

If you skip it: Autolog only, then wondering why tool return values have no span.
