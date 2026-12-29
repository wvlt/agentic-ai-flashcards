# Keep going until the model is done

![Keep going until the model is done](14-code.svg)

**Video 8 - The agent loop**
**Lesson 18 of 29** · Optional drill 14 of 18 on the same lesson
**Angle:** code shape

Read the diagram first, then the note under it.

## Front
What does the code look like?

## Back
```python
for step in range(1, max_steps + 1):
    msg = client.chat.completions.create(...).choices[0].message
    if not msg.tool_calls:
        return msg.content
    add_tool_results(messages, msg, TOOLS)
```
