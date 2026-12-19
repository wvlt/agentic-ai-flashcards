# finish_reason

![finish_reason](14-code.svg)

**Video 3 - Reading the reply**
**Lesson 8 of 29** · Optional drill 14 of 22 on the same lesson
**Angle:** code shape

Read the diagram first, then the note under it.

## Front
What does the code look like?

## Back
```python
if response.choices[0].finish_reason == "length":
    return "Stopped: reply was truncated."
```
