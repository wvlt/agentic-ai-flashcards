# A trace is a tree of spans

![A trace is a tree of spans](35-scenario-percent.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 35 of 38 on the same lesson
**Angle:** scenario: percent

Read the diagram first, then the note under it.

## Front
Apply **A trace is a tree of spans** to this situation.

Customer 42 (Alice) has an order total of 250. The user asks for 15 percent of that total. 15 percent of 250 is 37.50.

## Back
Today's rule: A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.

If you skip it: Autolog only, then wondering why tool return values have no span.
