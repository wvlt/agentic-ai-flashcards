# Names and descriptions

![Names and descriptions](14-code.svg)

**Video 6 - Giving the model hands**
**Lesson 15 of 29** · Optional drill 14 of 29 on the same lesson
**Angle:** code shape

Read the diagram first, then the note under it.

## Front
What does the code look like?

## Back
```python
multiply_tool = {"type": "function", "function": {
  "name": "multiply",
  "description": "Multiply two numbers exactly. Use this for any multiplication.",
  "parameters": {"type": "object", "properties": {"a": {"type": "number"}, "b": {"type": "number"}}, "required": ["a", "b"]}
}}
```
