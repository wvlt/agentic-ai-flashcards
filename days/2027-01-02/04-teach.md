# A trace is a tree of spans

![A trace is a tree of spans](04-teach.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 4 of 38 on the same lesson
**Angle:** teach a teammate

Read the diagram first, then the note under it.

## Front
You have 45 seconds with a teammate who missed Video 10. What do you say?

## Back
A trace records one agent run. Spans are the nodes: AGENT, LLM, and TOOL, with inputs, outputs, and time.

Then one concrete hook: mlflow.openai.autolog() creates LLM spans for chat.completions.create.
