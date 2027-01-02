# A trace is a tree of spans

![A trace is a tree of spans](33-scenario-multiply.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 33 of 38 on the same lesson
**Angle:** scenario: multiply

Read the diagram first, then the note under it.

## Front
Apply **A trace is a tree of spans** to this situation.

The user asks what 48729 * 3817 is. The true product is 185998593. Without help, the model invents a different number each time.

## Back
Today's rule: A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.

If you skip it: Decorators only, then missing the prompt on the model call.
