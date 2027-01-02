# A trace is a tree of spans

![A trace is a tree of spans](14-code.svg)

**Video 10 - Seeing inside the agent**
**Lesson 22 of 29** · Optional drill 14 of 38 on the same lesson
**Angle:** code shape

Read the diagram first, then the note under it.

## Front
What does the code look like?

## Back
```python
mlflow.openai.autolog()

@mlflow.trace(span_type='TOOL')
def get_order_total(customer_id: int):
    ...

@mlflow.trace(span_type='AGENT')
def run_agent(question):
    ...
```
