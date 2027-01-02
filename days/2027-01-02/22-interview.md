# A trace is a tree of spans

![A trace is a tree of spans](22-interview.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 22 of 38 on the same lesson
**Angle:** interview answer

Read the diagram first, then the note under it.

## Front
Interview prompt: explain **A trace is a tree of spans** without slides.

## Back
A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time. Detail worth adding: @mlflow.trace(span_type='TOOL') records your function. Autolog cannot see it.
