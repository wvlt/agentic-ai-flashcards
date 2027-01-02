# A trace is a tree of spans

![A trace is a tree of spans](36-scenario-compare.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 36 of 38 on the same lesson
**Angle:** scenario: compare

Read the diagram first, then the note under it.

## Front
Apply **A trace is a tree of spans** to this situation.

Customer 42 spent 250 and customer 7 (Bob) spent 80. The user asks how much more 42 spent. The gap is 170.

## Back
Today's rule: A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.

If you skip it: Decorators only, then missing the prompt on the model call.
