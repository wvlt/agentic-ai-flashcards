# Ask for JSON

![Ask for JSON](01-core.svg)

**Video 5 - Answers code can use**
**Lesson 12 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Why is 'reply in JSON' still fragile?

## Back
The model may wrap it in a markdown code fence or add a sentence. json.loads then throws.

## Say it
Free text is for humans. JSON is for your code. Ask for a shape, then json.loads it.

## In the notebook
Ask for a dict with keys customer and total. Parse it. Then break it on purpose with a fence and see the exception.
