# A trace is a tree of spans

![A trace is a tree of spans](37-scenario-unknown-customer.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 37 of 38 on the same lesson
**Angle:** scenario: unknown-customer

Read the diagram first, then the note under it.

## Front
Apply **A trace is a tree of spans** to this situation.

The user asks for the order total of customer 999. That id is not in the table. A strict tool raises; a safe tool returns an error string.

## Back
Today's rule: A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.

If you skip it: Assuming a trace fixes a bug. It only shows it.
