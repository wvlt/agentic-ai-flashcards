# A trace is a tree of spans

![A trace is a tree of spans](34-scenario-two-cities.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 34 of 38 on the same lesson
**Angle:** scenario: two-cities

Read the diagram first, then the note under it.

## Front
Apply **A trace is a tree of spans** to this situation.

The user asks for the weather in Perth and in Tokyo. Llama often requests one city, then the other. Claude may request both at once.

## Back
Today's rule: A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.

If you skip it: Assuming a trace fixes a bug. It only shows it.
