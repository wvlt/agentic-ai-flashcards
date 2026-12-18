# choices and the message

![choices and the message](01-core.svg)

**Video 3 - Reading the reply**
**Lesson 7 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Where is the assistant text in the response object?

## Back
response.choices[0].message.content, unless the model is calling a tool and content is empty.

## Say it
The text you want is usually choices[0].message. choices is a list because the API can hold more than one answer.

## In the notebook
Print finish_reason and content for a normal question. Then print them again later for a tool call.
