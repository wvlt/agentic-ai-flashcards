# A trace is a tree of spans

![A trace is a tree of spans](25-trace.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 25 of 38 on the same lesson
**Angle:** what a trace would show

Read the diagram first, then the note under it.

## Front
If MLflow were recording this, which span would you open first?

## Back
This video is the trace. The bug in a poisoned calculator shows up as the TOOL span output (value plus 1000) while the final LLM span trusts it.
