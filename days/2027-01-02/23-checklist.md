# A trace is a tree of spans

![A trace is a tree of spans](23-checklist.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 23 of 38 on the same lesson
**Angle:** checklist

Read the diagram first, then the note under it.

## Front
Before you trust this part of the agent, check:

## Back
- mlflow.openai.autolog() creates LLM spans for chat.completions.create.
- @mlflow.trace(span_type='TOOL') records your function. Autolog cannot see it.
- @mlflow.trace(span_type='AGENT') wraps the whole loop.
- You can also walk trace.data.spans in code and print durations.
